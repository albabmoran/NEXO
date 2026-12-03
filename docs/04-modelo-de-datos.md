# Modelo de datos

> Este documento define **qué se guarda y cómo se relaciona**. Es la pieza más importante: si el modelo está bien, la API y la UI salen casi solas.

## 1. Principios

1. **Todo pertenece a un caso.** Entidades, relaciones, fuentes, eventos y documentos cuelgan de un `case_id`. Esto simplifica permisos y aislamiento.
2. **Nada se borra sin rastro (deseable).** Para el MVP se permite borrado en cascada; el historial (`audit_log`) es "should".
3. **La procedencia es de primera clase.** Fuente y contexto no son un campo de texto suelto: son datos consultables.
4. **Dirección e intensidad son semánticas, no decorativas.** Deben validarse y representarse.
5. **IDs UUID** para no filtrar orden ni volumen y facilitar integraciones.
6. **Fechas con zona horaria** (`timestamptz`).

## 2. Diagrama entidad-relación

```mermaid
erDiagram
  users ||--o{ cases : owns
  cases ||--o{ entities : contains
  cases ||--o{ relationships : contains
  cases ||--o{ sources : contains
  cases ||--o{ events : contains
  cases ||--o{ context_documents : contains
  cases ||--o{ suggestions : contains

  entities ||--o{ relationships : "source (from)"
  entities ||--o{ relationships : "target (to)"
  entities ||--o{ entity_sources : cited_by
  sources ||--o{ entity_sources : supports
  relationships ||--o{ relationship_sources : cited_by
  sources ||--o{ relationship_sources : supports
  entities ||--o{ events : involved_in
  context_documents ||--o{ context_chunks : split_into
  suggestions ||--o{ relationships : "may become"
```

## 3. Enumeraciones

```sql
CREATE TYPE entity_type AS ENUM (
  'person', 'organization', 'location',
  'event', 'document', 'account',
  'phone', 'vehicle', 'other'
);

CREATE TYPE relationship_direction AS ENUM (
  'unidirectional', 'bidirectional'
);

CREATE TYPE source_type AS ENUM (
  'web', 'document', 'social_media', 'database',
  'interview', 'news', 'other'
);

CREATE TYPE reliability_level AS ENUM (
  'unknown', 'low', 'medium', 'high'
);

CREATE TYPE suggestion_status AS ENUM (
  'pending', 'accepted', 'rejected', 'edited'
);
```

## 4. Tablas

### 4.1 `users`

| Columna | Tipo | Restricciones | Notas |
|---------|------|---------------|-------|
| `id` | `uuid` | PK, default `gen_random_uuid()` | |
| `email` | `citext` / `text` | UNIQUE, NOT NULL | Normalizado a minúsculas. |
| `password_hash` | `text` | NOT NULL | Argon2id (nunca texto plano). |
| `display_name` | `text` | | |
| `role` | `text` | NOT NULL, default `'user'` | `user` / `admin`. |
| `is_active` | `boolean` | NOT NULL, default `true` | |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | |
| `updated_at` | `timestamptz` | NOT NULL, default `now()` | |

### 4.2 `cases`

| Columna | Tipo | Restricciones | Notas |
|---------|------|---------------|-------|
| `id` | `uuid` | PK | |
| `user_id` | `uuid` | FK → `users.id`, NOT NULL | Propietario. |
| `title` | `text` | NOT NULL | |
| `description` | `text` | | |
| `status` | `text` | NOT NULL, default `'open'` | `open` / `archived`. |
| `created_at` | `timestamptz` | NOT NULL | |
| `updated_at` | `timestamptz` | NOT NULL | |

Índice: `(user_id, created_at DESC)`.

### 4.3 `sources`

| Columna | Tipo | Restricciones | Notas |
|---------|------|---------------|-------|
| `id` | `uuid` | PK | |
| `case_id` | `uuid` | FK → `cases.id`, ON DELETE CASCADE | |
| `name` | `text` | NOT NULL | Título de la fuente. |
| `url` | `text` | | |
| `type` | `source_type` | NOT NULL, default `'other'` | |
| `reliability` | `reliability_level` | NOT NULL, default `'unknown'` | |
| `accessed_at` | `timestamptz` | | Fecha de consulta. |
| `archived_url` | `text` | | Enlace archivado (p. ej. Wayback Machine) para evitar la volatilidad. |
| `content_hash` | `text` | | Hash del contenido capturado (integridad). |
| `captured_at` | `timestamptz` | | Fecha de captura de la evidencia. |
| `notes` | `text` | | |
| `created_at` | `timestamptz` | NOT NULL | |

### 4.4 `entities`

| Columna | Tipo | Restricciones | Notas |
|---------|------|---------------|-------|
| `id` | `uuid` | PK | |
| `case_id` | `uuid` | FK → `cases.id`, ON DELETE CASCADE | |
| `type` | `entity_type` | NOT NULL | |
| `name` | `text` | NOT NULL | |
| `description` | `text` | | |
| `attributes` | `jsonb` | NOT NULL, default `'{}'` | Datos flexibles (alias, teléfono, rol…). |
| `context` | `text` | | Contexto narrativo del dato. |
| `created_at` | `timestamptz` | NOT NULL | |
| `updated_at` | `timestamptz` | NOT NULL | |

Índices: `(case_id)`, `(case_id, type)`, GIN sobre `attributes`.

> **¿Por qué `attributes` JSONB?** Cada tipo de entidad tiene campos distintos (una persona tiene alias; una organización, sector). JSONB evita 10 tablas para el MVP sin perder la posibilidad de indexar.

### 4.5 `entity_sources` (N:M)

| Columna | Tipo | Restricciones |
|---------|------|---------------|
| `entity_id` | `uuid` | FK → `entities.id`, ON DELETE CASCADE |
| `source_id` | `uuid` | FK → `sources.id`, ON DELETE CASCADE |
| `note` | `text` | |
| PK | `(entity_id, source_id)` | |

### 4.6 `relationships`

| Columna | Tipo | Restricciones | Notas |
|---------|------|---------------|-------|
| `id` | `uuid` | PK | |
| `case_id` | `uuid` | FK → `cases.id`, ON DELETE CASCADE | |
| `source_entity_id` | `uuid` | FK → `entities.id`, NOT NULL | Origen (A). |
| `target_entity_id` | `uuid` | FK → `entities.id`, NOT NULL | Destino (B). |
| `type` | `text` | NOT NULL | "trabaja en", "hermano de", "reside en"… |
| `direction` | `relationship_direction` | NOT NULL | |
| `intensity` | `smallint` | NOT NULL, CHECK 1–5 | |
| `description` | `text` | | |
| `context` | `text` | | Por qué se cree que existe el vínculo. |
| `valid_from` | `timestamptz` | | Inicio del periodo en que el vínculo está activo (opcional). |
| `valid_to` | `timestamptz` | | Fin del periodo (opcional; `NULL` = sigue activo). |
| `created_at` | `timestamptz` | NOT NULL | |
| `updated_at` | `timestamptz` | NOT NULL | |

**Restricciones de integridad**

```sql
-- No autorrelación
CHECK (source_entity_id <> target_entity_id)
-- Intensidad válida
CHECK (intensity BETWEEN 1 AND 5)
-- Vigencia coherente (si ambos existen)
CHECK (valid_to IS NULL OR valid_from IS NULL OR valid_to >= valid_from)
```

Además, en la capa de servicio se valida que `source_entity_id`, `target_entity_id` y `case_id` **coincidan** (no se pueden relacionar entidades de casos distintos). PostgreSQL puede reforzarlo con una FK compuesta o un trigger; para el MVP, validación en servicio + test.

Índices: `(case_id)`, `(source_entity_id)`, `(target_entity_id)`.

### 4.7 `relationship_sources` (N:M)

Igual que `entity_sources`, con `relationship_id`.

### 4.8 `events` (línea temporal)

| Columna | Tipo | Restricciones | Notas |
|---------|------|---------------|-------|
| `id` | `uuid` | PK | |
| `case_id` | `uuid` | FK → `cases.id`, ON DELETE CASCADE | |
| `entity_id` | `uuid` | FK → `entities.id`, ON DELETE SET NULL | Entidad implicada (opcional). |
| `relationship_id` | `uuid` | FK → `relationships.id`, ON DELETE SET NULL | Relación implicada (opcional). |
| `occurred_at` | `timestamptz` | NOT NULL | Cuándo ocurrió. |
| `title` | `text` | NOT NULL | |
| `description` | `text` | | |
| `source_id` | `uuid` | FK → `sources.id`, ON DELETE SET NULL | |
| `created_at` | `timestamptz` | NOT NULL | |

Índice: `(case_id, occurred_at)`.

> `occurred_at` (hecho) ≠ `created_at` (registro). No los confundas.

### 4.9 `context_documents` (para RAG)

| Columna | Tipo | Restricciones | Notas |
|---------|------|---------------|-------|
| `id` | `uuid` | PK | |
| `case_id` | `uuid` | FK → `cases.id`, ON DELETE CASCADE | |
| `filename` | `text` | NOT NULL | |
| `mime_type` | `text` | | |
| `content` | `text` | | Texto extraído. |
| `created_at` | `timestamptz` | NOT NULL | |

### 4.10 `context_chunks` (para RAG)

| Columna | Tipo | Restricciones | Notas |
|---------|------|---------------|-------|
| `id` | `uuid` | PK | |
| `case_id` | `uuid` | FK → `cases.id`, ON DELETE CASCADE | |
| `document_id` | `uuid` | FK → `context_documents.id`, ON DELETE CASCADE | |
| `chunk_index` | `integer` | NOT NULL | Orden dentro del documento. |
| `content` | `text` | NOT NULL | |
| `embedding` | `vector(384)` | NOT NULL | Dimensión según modelo. |
| `metadata` | `jsonb` | default `'{}'` | Página, sección, etc. |
| `created_at` | `timestamptz` | NOT NULL | |

Índice HNSW sobre `embedding` (`vector_cosine_ops`) y `(case_id)`.

### 4.11 `suggestions` (RAG)

| Columna | Tipo | Restricciones | Notas |
|---------|------|---------------|-------|
| `id` | `uuid` | PK | |
| `case_id` | `uuid` | FK → `cases.id`, ON DELETE CASCADE | |
| `source_entity_id` | `uuid` | FK → `entities.id` | Propuesta A→B. |
| `target_entity_id` | `uuid` | FK → `entities.id` | |
| `suggested_type` | `text` | NOT NULL | Tipo de relación propuesto. |
| `suggested_direction` | `relationship_direction` | NOT NULL | |
| `suggested_intensity` | `smallint` | CHECK 1–5 | |
| `rationale` | `text` | NOT NULL | Justificación. |
| `confidence` | `numeric(3,2)` | CHECK 0–1 | |
| `evidence_chunk_ids` | `uuid[]` / `jsonb` | | Fragmentos citados. |
| `status` | `suggestion_status` | NOT NULL, default `'pending'` | |
| `created_relationship_id` | `uuid` | FK → `relationships.id`, NULL | Si se aceptó. |
| `created_at` | `timestamptz` | NOT NULL | |
| `reviewed_at` | `timestamptz` | | |

### 4.12 `audit_log` (should)

| Columna | Tipo | Notas |
|---------|------|-------|
| `id` | `uuid` PK | |
| `case_id` | `uuid` | |
| `user_id` | `uuid` | |
| `action` | `text` | `create` / `update` / `delete` / `accept_suggestion`… |
| `entity_table` | `text` | Tabla afectada. |
| `entity_id` | `uuid` | |
| `diff` | `jsonb` | Antes/después. |
| `created_at` | `timestamptz` | |

## 5. Semántica de dirección e intensidad

### 5.1 Direccionalidad

| Valor | Significado | Ejemplo | Representación |
|-------|-------------|---------|----------------|
| `unidirectional` | El vínculo tiene sentido A→B. | "Ana **trabaja para** Org. X" | Flecha simple. |
| `bidirectional` | El vínculo es mutuo/simétrico. | "Ana **es hermana de** Luis" | Doble flecha o línea sin flechas con etiqueta. |

> La dirección describe **el significado de la relación**, no la dirección de la flecha en pantalla. "Trabaja para" apunta de la persona a la organización; "hermano de" es simétrico.

### 5.2 Intensidad

Escala **1–5** (entero) con esta guía, que debe mostrarse en la UI:

| Valor | Etiqueta | Significado |
|-------|----------|-------------|
| 1 | Hipotética | Vínculo posible, sin evidencia sólida. |
| 2 | Débil | Alguna evidencia, baja confianza. |
| 3 | Moderada | Evidencia razonable. |
| 4 | Fuerte | Evidencia clara y contrastada. |
| 5 | Confirmada | Vínculo documentado y verificado. |

Representación visual sugerida:

| Intensidad | Grosor | Opacidad |
|-----------|--------|----------|
| 1 | 1 px | 0.5 |
| 2 | 2 px | 0.6 |
| 3 | 3 px | 0.75 |
| 4 | 4 px | 0.9 |
| 5 | 5 px | 1.0 |

> Guarda la intensidad como **entero** y no como texto: permite ordenar, filtrar y calcular métricas. La etiqueta se deriva en la UI.

## 6. Procedencia, evidencia y trazabilidad

La trazabilidad se compone de:

1. **Fuente** (`sources`): de dónde sale el dato.
2. **Contexto** (`context` en entidad/relación): por qué se interpreta así.
3. **Evidencia** (`entity_sources` / `relationship_sources`): varias fuentes pueden apoyar un mismo dato.
4. **Conservación digital** (`archived_url`, `content_hash`, `captured_at`): permite auditar el origen aunque la web cambie o desaparezca.
5. **Eventos** (`events`): cuándo ocurrió y con qué fuente.
6. **Sugerencias** (`suggestions`): si un dato nació de la IA, queda registrado y revisado.

Esto permite responder: **¿qué sé, de dónde lo sé, cuándo ocurrió y con qué confianza?**

> **Aviso semántico:** un vínculo documentado es un **indicio**, no una prueba automática de delito ni de responsabilidad penal. El modelo separa lo que es **hecho** (dato con fuente) de la **interpretación** (contexto) y de la **hipótesis** (intensidad baja / sugerencia pendiente).

## 7. Ejemplos de payloads

### Entidad (persona)
```json
{
  "id": "3f2b...",
  "case_id": "a1c9...",
  "type": "person",
  "name": "Ana Pérez",
  "description": "Persona de interés en el caso",
  "attributes": {
    "aliases": ["A.P.", "Ana P."],
    "role": "testigo"
  },
  "context": "Aparece mencionada en dos informes y en una noticia local.",
  "created_at": "2026-12-10T09:30:00Z"
}
```

### Entidad (teléfono) y entidad (vehículo)
```json
{
  "type": "phone",
  "name": "+34 600 000 000",
  "attributes": { "operator": "desconocido", "status": "activo" }
}
```

```json
{
  "type": "vehicle",
  "name": "1234 ABC",
  "attributes": { "brand": "Seat", "model": "León", "color": "gris" }
}
```

> Los teléfonos y vehículos se modelan como **entidades** (no como atributos de una persona) para poder relacionarlos con varias personas, lugares o eventos y conservar su propia fuente.

### Relación
```json
{
  "id": "b7e1...",
  "case_id": "a1c9...",
  "source_entity_id": "3f2b...",
  "target_entity_id": "9d4a...",
  "type": "trabaja en",
  "direction": "unidirectional",
  "intensity": 4,
  "description": "Contrato laboral citado en el informe pericial.",
  "context": "La relación se sostiene en documentación laboral y en una entrevista.",
  "valid_from": "2024-01-01T00:00:00Z",
  "valid_to": null,
  "created_at": "2026-12-10T10:00:00Z"
}
```

### Relación bidireccional
```json
{
  "type": "está asociado con",
  "direction": "bidirectional",
  "intensity": 3,
  "context": "Coinciden en dos eventos y comparten un teléfono de contacto."
}
```

### Fuente
```json
{
  "id": "c2f7...",
  "case_id": "a1c9...",
  "name": "Informe pericial",
  "url": "https://ejemplo.org/informe.pdf",
  "type": "document",
  "reliability": "high",
  "accessed_at": "2026-12-01T12:00:00Z",
  "archived_url": "https://web.archive.org/web/2026/https://ejemplo.org/informe.pdf",
  "content_hash": "sha256:9f2c...",
  "captured_at": "2026-12-01T12:05:00Z",
  "notes": "Documento oficial de 42 páginas."
}
```

### Sugerencia
```json
{
  "id": "d8a3...",
  "case_id": "a1c9...",
  "source_entity_id": "3f2b...",
  "target_entity_id": "9d4a...",
  "suggested_type": "trabaja en",
  "suggested_direction": "unidirectional",
  "suggested_intensity": 4,
  "rationale": "El fragmento 3 del informe menciona un contrato entre ambas partes.",
  "confidence": 0.82,
  "evidence_chunk_ids": ["chunk-123"],
  "status": "pending"
}
```

## 8. Migraciones (Alembic)

Flujo recomendado:

```bash
# dentro de backend/
alembic revision --autogenerate -m "create core tables"
alembic upgrade head
```

Reglas:
- **Nunca** edites una migración ya aplicada en producción.
- Revisa siempre el autogenerate (no detecta enums ni índices especiales).
- Para pgvector, añade `CREATE EXTENSION vector;` en la primera migración.
- Mantén un `seed` para datos de demo.

## 9. Datos de ejemplo y caso ficticio (seed)

Para la demo y los tests, crea un **caso ficticio** (ver [`09-memoria-y-marco-teorico.md`](09-memoria-y-marco-teorico.md)) con:

- **10–15 entidades** de tipos variados: 4–6 personas, 2–3 empresas/organizaciones, 2 lugares, 1–2 teléfonos, 1–2 eventos, 1–2 documentos.
- **12–20 relaciones** con direcciones e intensidades distintas ("trabaja en", "está asociado con", "es hermano de", "reside en", "titular de"…).
- **4–6 fuentes** con fiabilidad distinta (noticia, registro público, red social, documento).
- **5–8 eventos** fechados y enlazados a entidades/relaciones y fuentes.
- **2–3 documentos de contexto** si se implementa el RAG (opcional).

Un buen seed **vende** el TFG en la defensa: debe ser verosímil, anonimizado y suficientemente rico para que el grafo y la línea temporal cuenten una historia.

## 10. Checklist del modelo

- [ ] Todas las tablas tienen PK y `created_at`.
- [ ] Todas las FK tienen índice.
- [ ] `intensity` validada 1–5.
- [ ] Relaciones sin autorreferencia y dentro del mismo caso.
- [ ] `valid_from` / `valid_to` coherentes.
- [ ] `email` único y normalizado.
- [ ] `embedding` con dimensión coherente con el modelo.
- [ ] Índice HNSW creado.
- [ ] Campos de evidencia (`archived_url`, `content_hash`, `captured_at`) previstos.
- [ ] Borrado en cascada probado.
- [ ] Seed del caso ficticio reproducible.
