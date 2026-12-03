# IA / RAG y sugerencias

> Este documento define **cómo la IA ayuda sin decidir**. La regla de oro: **el sistema sugiere, el criminólogo valida.**

## 0. Encaje con el planteamiento del TFG

La propuesta del TFG (`TFG Crimi Alba Ben Amed.docx`) sitúa el prototipo como una herramienta que **organiza, consulta y visualiza información previamente incorporada**. No automatiza la búsqueda en Internet, no verifica la veracidad de las fuentes y **no infiere vínculos ocultos ni responsabilidad penal**. Por eso:

- El **núcleo del TFG** es el modelo de entidades/relaciones, el grafo, la línea temporal, la procedencia y el PDF.
- El **RAG es opcional**: una ayuda para proponer relaciones a partir del contexto subido, no un requisito del producto mínimo.
- Si se implementa, se presenta como **asistencia con revisión humana**, nunca como descubrimiento automático de conexiones.
- La validación científica se hace con un **caso ficticio** (ver [`09-memoria-y-marco-teorico.md`](09-memoria-y-marco-teorico.md)), no con un benchmark de IA.

> En la memoria, el RAG debe aparecer como **línea de apoyo o trabajo futuro** si no llega a implementarse por completo. Es perfectamente defendible: el valor está en el modelo y en la representación, no en el LLM.

## 1. Objetivo

Dado el contexto que el criminólogo ha subido a un caso (informes, notas, noticias, documentos), el sistema:

1. Recupera los fragmentos más relevantes.
2. Propone **relaciones candidatas** entre entidades existentes.
3. Explica **por qué** (justificación + evidencia citada).
4. Estima una **confianza**.
5. Deja que el humano **acepte, edite o rechace**.

La IA **nunca** crea entidades, relaciones ni conclusiones por su cuenta. Nunca decide culpabilidad, peligrosidad ni perfilado.

## 2. Principios

| Principio | Implicación |
|-----------|-------------|
| **Human-in-the-loop** | Toda sugerencia requiere revisión. Nada se persiste como verdad sin aceptación. |
| **Trazabilidad** | Cada sugerencia cita los fragmentos de contexto que la sostienen. |
| **Privacidad** | Modelo local por defecto; los datos no salen del entorno sin consentimiento explícito. |
| **Degradación elegante** | Si no hay LLM, la app funciona y avisa; las sugerencias se deshabilitan. |
| **No alucinación como verdad** | La salida se muestra como propuesta con confianza, no como hecho. |
| **Coste controlado** | Limitar top-k, longitud de contexto y frecuencia de llamadas. |

## 3. Pipeline RAG

```mermaid
flowchart LR
  subgraph Ingesta
    D[Documentos / texto] --> C[Chunking]
    C --> E[Embeddings]
    E --> V[(pgvector)]
  end

  subgraph Consulta
    Q[Contexto del caso<br/>entidades + petición] --> EQ[Embedding de consulta]
    EQ --> S[Búsqueda top-k<br/>filtrada por case_id]
    V --> S
    S --> P[Prompt<br/>contexto + tarea]
    P --> LLM[LLM]
    LLM --> G[Sugerencias<br/>tipo · dirección · intensidad · razón · confianza]
    G --> H[Revisión humana]
    H -->|aceptar/editar| R[Relación real]
    H -->|rechazar| X[Descartada + registro]
  end
```

## 4. Componentes

### 4.1 Ingesta de documentos

- El usuario sube un documento (`POST /cases/{id}/context/documents`).
- Se extrae el texto (PDF, TXT, DOCX; para el MVP, TXT y PDF).
- Se guarda `context_documents.content`.
- Se dispara (síncrono o en background) el chunking + embeddings.

**Formatos MVP:** `.txt`, `.md`, `.pdf` (texto). Evita OCR en el MVP (complejidad alta); si un PDF es escaneado, avisa de que no se puede procesar.

### 4.2 Chunking

Estrategia simple y defendible:

| Parámetro | Valor sugerido |
|-----------|----------------|
| Tamaño de fragmento | 400–800 caracteres (o ~150–250 tokens) |
| Solapamiento | 10–20 % |
| Corte | Por párrafos/frases, no a mitad de palabra |
| Metadatos | `document_id`, `chunk_index`, página/sección si existe |

No hace falta un chunker sofisticado. Un split por párrafos con solapamiento funciona para un TFG.

### 4.3 Embeddings

| Opción | Modelo | Dimensión | Ventaja | Inconveniente |
|--------|--------|-----------|---------|---------------|
| **Local (recomendado)** | `sentence-transformers/all-MiniLM-L6-v2` | 384 | Gratis, privado, sin red | Calidad menor en español |
| Local (mejor español) | `BAAI/bge-m3` / `paraphrase-multilingual-MiniLM-L12-v2` | 384/1024 | Buen multilingüe | Más pesado |
| API | `text-embedding-3-small` (OpenAI) | 1536 | Calidad alta | Coste + datos fuera |

> Si cambias el modelo, **cambia la dimensión** de `vector(N)` y **reindexa**. No mezcles embeddings de modelos distintos.

```python
from sentence_transformers import SentenceTransformer

_model = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")

def embed(texts: list[str]) -> list[list[float]]:
    return _model.encode(texts, normalize_embeddings=True).tolist()
```

Cachea el modelo a nivel de proceso (no lo cargues por petición).

### 4.4 Almacenamiento (pgvector)

Ver tabla `context_chunks` en [04-modelo-de-datos.md](04-modelo-de-datos.md).

```sql
CREATE INDEX idx_chunks_embedding ON context_chunks
  USING hnsw (embedding vector_cosine_ops);
```

Búsqueda:
```sql
SELECT id, content, 1 - (embedding <=> :query_embedding) AS similarity
FROM context_chunks
WHERE case_id = :case_id
ORDER BY embedding <=> :query_embedding
LIMIT :k;
```

`k` sugerido: **5–8**. Más contexto no siempre es mejor: diluye y encarece.

### 4.5 Recuperación

La consulta no es solo texto libre. Para sugerir relaciones, construimos una consulta con:

- Nombres y tipos de las entidades candidatas.
- Descripciones/atributos relevantes.
- Opcionalmente, el tipo de relación buscado.

Ejemplo de consulta:
```text
Ana Pérez (persona, testigo) — Organización X (organización)
¿Qué relación existe entre ambas según el contexto?
```

Y se recuperan los `k` fragmentos más similares **del mismo caso**.

### 4.6 Prompt

Plantilla recomendada (system + user), en español, con instrucciones estrictas:

```text
SYSTEM:
Eres un asistente de análisis criminológico. Tu tarea es PROPONER relaciones
entre entidades basándote ÚNICAMENTE en el contexto proporcionado.
No inventes datos. Si el contexto no basta, devuelve una lista vacía.
Devuelve SOLO JSON válido con este esquema:
{
  "suggestions": [
    {
      "source_entity_id": "string",
      "target_entity_id": "string",
      "type": "string",
      "direction": "unidirectional" | "bidirectional",
      "intensity": 1..5,
      "rationale": "string",
      "confidence": 0.0..1.0,
      "evidence_chunk_ids": ["string"]
    }
  ]
}

USER:
Entidades candidatas:
- {id}: {nombre} ({tipo}) — {descripción}
- ...

Contexto recuperado:
[chunk_id=...] {texto}
[chunk_id=...] {texto}

Propón relaciones solo si el contexto las sostiene. Cita los chunk_id usados.
```

**Consejos**
- Fuerza salida JSON (temperature baja, 0–0.3).
- Valida el JSON con Pydantic y descarta lo inválido.
- Comprueba que los IDs existan y pertenezcan al caso.
- Limita a N sugerencias por petición (p. ej. 10).

### 4.7 LLM

| Opción | Ventaja | Inconveniente |
|--------|---------|---------------|
| **Ollama (local)** | Privado, gratis, offline | Requiere recursos; calidad variable |
| OpenAI / Anthropic / Gemini | Calidad alta | Coste y envío de datos |
| Modelo mock/reglas | Sin dependencias | No es IA real; solo para tests |

**Recomendación TFG:** soportar **Ollama** y un **modo `none`**. Documenta que el modo local es el predeterminado por privacidad.

```python
import httpx

async def generate(prompt: str, model: str = "llama3.1") -> str:
    async with httpx.AsyncClient(timeout=60) as client:
        res = await client.post(
            "http://host.docker.internal:11434/api/generate",
            json={"model": model, "prompt": prompt, "stream": False, "temperature": 0.2},
        )
        res.raise_for_status()
        return res.json()["response"]
```

## 5. Flujo de una sugerencia (end-to-end)

```mermaid
sequenceDiagram
  participant U as Criminólogo
  participant F as Frontend
  participant A as API
  participant DB as PostgreSQL+pgvector
  participant L as LLM

  U->>F: Pide sugerencias para el caso
  F->>A: POST /cases/{id}/suggestions
  A->>DB: Carga entidades y chunks del caso
  A->>A: Construye consulta y embedding
  A->>DB: Búsqueda top-k (coseno)
  DB-->>A: Fragmentos relevantes
  A->>L: Prompt (contexto + tarea)
  L-->>A: JSON de sugerencias
  A->>A: Valida (Pydantic + IDs + rangos)
  A->>DB: INSERT suggestions (status=pending)
  A-->>F: Lista de sugerencias
  U->>F: Acepta / edita / rechaza
  F->>A: PATCH /suggestions/{id}
  A->>DB: Actualiza estado (+ crea relación si acepta)
  A-->>F: Confirmación
```

## 6. Revisión humana (UX)

Cada sugerencia se muestra como una **tarjeta**:

```text
┌─────────────────────────────────────────────┐
│ Ana Pérez  ──trabaja en──▶  Organización X   │
│ Dirección: unidireccional · Intensidad: 4    │
│ Confianza: 82 %                              │
│                                              │
│ Por qué: el informe menciona un contrato     │
│ entre ambas partes.                          │
│ Evidencia: [Informe pericial, pág. 12]       │
│                                              │
│ [Aceptar]  [Editar]  [Rechazar]              │
└─────────────────────────────────────────────┘
```

Reglas:
- **Aceptar** abre confirmación con tipo/dirección/intensidad editables y crea la relación.
- **Editar** permite ajustar antes de crear.
- **Rechazar** archiva la sugerencia (`status=rejected`) para no repetirla.
- Nunca se crea una relación sin un clic explícito.

## 7. Persistencia de sugerencias

Ver `suggestions` en [04-modelo-de-datos.md](04-modelo-de-datos.md). Campos clave:

- `rationale`: obligatorio (sin justificación, no se muestra).
- `confidence`: 0–1.
- `evidence_chunk_ids`: permite auditar la recomendación.
- `status`: `pending` → `accepted` / `edited` / `rejected`.
- `created_relationship_id`: enlace a la relación si se aceptó.

Esto convierte la IA en un **ciudadano de primera clase auditable**: se puede demostrar qué propuso, con qué evidencia y qué decidió el humano.

## 8. Privacidad, ética y legalidad

| Riesgo | Medida |
|--------|--------|
| Enviar datos sensibles a un LLM externo | Modelo local por defecto; aviso y consentimiento explícito si se usa API. |
| Alucinaciones | Prompt estricto, citas obligatorias, confianza y revisión humana. |
| Perfilado o conclusiones automáticas | Prohibido: la IA solo propone relaciones entre entidades existentes. |
| Datos personales | Minimización, acceso por propietario, borrado, no entrenar con los datos. |
| Sesgo | Mostrar confianza y evidencia; el humano decide. |
| Reproducibilidad | Guardar modelo, versión, prompt y parámetros usados. |

> En la memoria, dedica un apartado a **límites éticos de la IA** y a la **trazabilidad**. Es un punto que suele valorarse mucho en TFG de criminología.

## 9. Evaluación

Métricas sencillas y honestas:

| Métrica | Cómo medirla |
|---------|--------------|
| **Precisión de sugerencias** | % de sugerencias aceptadas sobre mostradas (en un caso de prueba). |
| **Cobertura** | % de relaciones reales del caso que la IA propuso. |
| **Utilidad percibida** | Valoración cualitativa (1–5) del usuario. |
| **Latencia** | Tiempo medio de generar sugerencias. |
| **Fallos** | % de salidas inválidas descartadas. |

Crea un **caso de evaluación** con relaciones "verdad" y mide. No necesitas un benchmark académico; necesitas demostrar que funciona y reconocer sus límites.

## 10. Plan de implementación (opcional, para el planning)

> Solo se ejecuta si el núcleo (F0–F4) está cerrado y queda tiempo en F5. En caso contrario, se documenta como trabajo futuro.

1. **Semana A:** subida de documentos + chunking + embeddings + tabla `context_chunks`.
2. **Semana A:** endpoint de búsqueda semántica (sin LLM) y test.
3. **Semana B:** cliente LLM + prompt + validación + endpoint de sugerencias.
4. **Semana B:** tarjetas de revisión y aceptar/rechazar.
5. **Cierre:** modo `none`, evaluación con el caso ficticio y documentación.

## 11. Fallback si no hay tiempo o LLM

- **Sin LLM:** mostrar un panel "Sugerencias no disponibles" y permitir crear relaciones manualmente.
- **Sin embeddings:** ofrecer búsqueda por texto (`pg_trgm`/`ILIKE`) sobre el contexto.
- **Sin documentos:** deshabilitar el botón de sugerencias con un tooltip explicativo.
- **Sin tiempo para RAG:** declararlo como **trabajo futuro** en la memoria y centrar F5 en el caso ficticio y el PDF.

Esto garantiza que el TFG **siempre** se pueda demostrar.

## 12. Checklist RAG

- [ ] Modelo de embeddings fijado y dimensión coherente.
- [ ] Chunking con solapamiento y metadatos.
- [ ] Índice HNSW creado.
- [ ] Búsqueda filtrada por `case_id`.
- [ ] Prompt con salida JSON y validación Pydantic.
- [ ] IDs validados contra el caso.
- [ ] Sugerencias persistidas con evidencia y estado.
- [ ] Revisión humana obligatoria.
- [ ] Modo `none` probado.
- [ ] Caso de evaluación y métricas básicas.
- [ ] Aviso de privacidad si se usa un LLM externo.
