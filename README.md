<p align="center">
  <img alt="TFG: Criminología + OSINT" src="https://img.shields.io/badge/TFG-Criminolog%C3%ADa%20%2B%20OSINT-B4533C?style=flat-square">
  <img alt="Frontend: Next.js + TypeScript" src="https://img.shields.io/badge/frontend-Next.js%20%2B%20TypeScript-000000?style=flat-square">
  <img alt="Backend: FastAPI" src="https://img.shields.io/badge/backend-FastAPI-009688?style=flat-square">
  <img alt="DB: PostgreSQL + pgvector" src="https://img.shields.io/badge/db-PostgreSQL%20%2B%20pgvector-336791?style=flat-square">
  <img alt="IA: RAG opcional + LLM" src="https://img.shields.io/badge/ia-RAG%20opcional-6E4AFF?style=flat-square">
  <img alt="Deploy: Docker Compose" src="https://img.shields.io/badge/deploy-Docker%20Compose-2496ED?style=flat-square">
  <img alt="Entrega: 15 feb 2027" src="https://img.shields.io/badge/entrega-15%20feb%202027-2E7D32?style=flat-square">
</p>

# NEXO — Herramienta de apoyo al análisis OSINT en criminología

> **La red del caso, en una sola pantalla.** NEXO es una aplicación web que ayuda al criminólogo a transformar información dispersa de fuentes abiertas (OSINT) en un modelo estructurado de **entidades, relaciones, dirección e intensidad**, con **grafo interactivo**, **línea temporal**, **trazabilidad de cada fuente** y **exportación a PDF**. La IA **sugiere** relaciones; el criminólogo **decide**.

| Dato académico | Valor |
| --- | --- |
| **Autora** | Alba Ben-Amed Morán |
| **Director** | Francisco José López Rodríguez |
| **Título** | *Fuentes abiertas aplicadas a la investigación criminológica: diseño y desarrollo de un prototipo para la estructuración y análisis de información OSINT* |
| **Facultad / curso** | Ciencias Humanas y Sociales · Madrid · 2026/2027 |
| **Entrega** | 15 de febrero de 2027 |

> **Pregunta de investigación:** ¿cómo estructurar y representar la información de fuentes abiertas para apoyar el análisis criminológico mediante un prototipo que integre entidades, relaciones, fuentes y dimensión temporal?

---

## Índice

1. [Qué es NEXO](#1-qué-es-nexo)
2. [El problema y la propuesta](#2-el-problema-y-la-propuesta)
3. [Tecnologías empleadas](#3-tecnologías-empleadas)
4. [Arquitectura global](#4-arquitectura-global)
5. [Flujos principales](#5-flujos-principales)
6. [Modelo de datos](#6-modelo-de-datos)
7. [Funcionalidades del MVP](#7-funcionalidades-del-mvp)
8. [Estructura del repositorio](#8-estructura-del-repositorio)
9. [Puesta en marcha](#9-puesta-en-marcha)
10. [Seguridad, privacidad y ética](#10-seguridad-privacidad-y-ética)
11. [IA / RAG: la IA sugiere, el humano decide](#11-ia--rag-la-ia-sugiere-el-humano-decide)
12. [Planning y hitos](#12-planning-y-hitos)
13. [Pruebas y calidad](#13-pruebas-y-calidad)
14. [Documentación](#14-documentación)
15. [Próximos pasos](#15-próximos-pasos)

---

## 1. Qué es NEXO

NEXO **no busca en Internet**. Se sitúa **después** de la recopilación de fuentes abiertas y **antes** de las conclusiones del criminólogo. Su trabajo es dar forma y valor analítico a lo que ya se ha reunido.

| Capacidad | Qué hace |
| --- | --- |
| **Entidades** | Personas, organizaciones, lugares, eventos, documentos, cuentas, **teléfonos**, **vehículos**… con tipo, atributos y contexto. |
| **Relaciones** | Vínculos entre entidades, con **dirección** (unidireccional/bidireccional), **intensidad** (1–5) y vigencia temporal opcional. |
| **Grafo interactivo** | Nodos y aristas navegables; color por tipo, flecha por dirección, grosor por intensidad. |
| **Línea temporal** | Eventos ordenados cronológicamente, enlazados a sus entidades y fuentes. |
| **Procedencia** | Cada dato conserva fuente, URL, fiabilidad, fecha, contexto y evidencia (URL archivada/hash). |
| **Sugerencias RAG** *(opcional)* | La IA propone relaciones con justificación y confianza; el humano acepta, edita o rechaza. |
| **Informe PDF** | Portada, resumen, grafo, timeline y fichas con fuentes. |

**Principio rector:** el cliente pinta, el servidor decide. La autorización, las reglas de negocio y la validación viven en **FastAPI**; el frontend no inventa permisos.

---

## 2. El problema y la propuesta

### El problema

El criminólogo que trabaja con OSINT acumula datos dispersos: nombres, organizaciones, lugares, fechas, documentos y enlaces. Las herramientas habituales (hojas de cálculo, notas, capturas) **no muestran relaciones**, **pierden la procedencia** y **no permiten analizar la evolución temporal**. El análisis se vuelve lento, difícil de justificar y propenso a perder contexto.

### La propuesta

```text
Datos dispersos  →  Modelo estructurado  →  Grafo + Timeline  →  Informe PDF
                        (entidades,            (patrones,            (defendible,
                         relaciones,            evolución,            reproducible)
                         fuentes)               contexto)
```

Si el criminólogo ve **qué sabe, de dónde lo sabe, cuándo ocurrió y con qué confianza**, su análisis gana profundidad, velocidad y rigor. Ese es el valor del TFG.

---

## 3. Tecnologías empleadas

### Frontend

| Tecnología | Uso en el proyecto |
| --- | --- |
| **TypeScript** | Tipado del dominio (entidades, relaciones, sugerencias) y de la API. |
| **React** | Componentes de UI, formularios, paneles y estado local. |
| **Next.js (App Router)** | Rutas, layouts, build y estructura de la aplicación. |
| **CSS (Tailwind o CSS Modules)** | Diseño consistente, responsive y accesible. |
| **TanStack Query** | Caché y estado del servidor (loading/error/refetch). |
| **React Flow** | Grafo interactivo: nodos, aristas, zoom, arrastre y selección. |
| **React Hook Form + Zod** | Formularios y validación en cliente. |
| **Vitest · Testing Library · Playwright** | Tests de componentes y E2E. |

### Backend

| Tecnología | Uso en el proyecto |
| --- | --- |
| **Python 3.12+** | Lenguaje del servidor. |
| **FastAPI** | API REST `/api/v1`, validación y OpenAPI en `/docs`. |
| **Pydantic v2** | Contratos de entrada/salida y validación. |
| **SQLAlchemy 2.x async + asyncpg** | ORM y acceso asíncrono a PostgreSQL. |
| **Alembic** | Migraciones versionadas. |
| **Argon2id + JWT** | Hash de contraseñas y sesiones access/refresh. |
| **sentence-transformers** | Embeddings locales para el RAG. |
| **Ollama / LLM** | Generación de sugerencias; modo `none` como fallback. |
| **WeasyPrint** (o print CSS) | Informe PDF. |
| **pytest · pytest-asyncio · httpx** | Tests de API y servicios. |

### Datos e infraestructura

| Tecnología | Uso en el proyecto |
| --- | --- |
| **PostgreSQL 16+** | Persistencia relacional, `JSONB`, integridad y consultas de grafo. |
| **pgvector** | Embeddings y búsqueda semántica dentro de PostgreSQL. |
| **Redis 7+ (opcional)** | Caché, rate limiting y tareas ligeras. |
| **Docker + Docker Compose** | Entorno reproducible con `db`, `backend` y `frontend`. |
| **GitHub Actions** | CI de lint, tests y build. |

> El detalle de cada tecnología —qué es, por qué, cómo se usa y alternativas— está en [`docs/02-tecnologias.md`](docs/02-tecnologias.md).

---

## 4. Arquitectura global

```mermaid
flowchart LR
    subgraph Cliente["Cliente"]
        U["Criminólogo/a<br/>navegador"]
        FE["Next.js + React + TS<br/>grafo · timeline · formularios"]
    end

    subgraph Servidor["Servidor · Docker Compose"]
        API["FastAPI (async)<br/>/api/v1 · JWT · OpenAPI"]
        PDF["Generador PDF<br/>WeasyPrint / print CSS"]
        EMB["Embeddings<br/>sentence-transformers"]
    end

    subgraph Datos["Datos"]
        DB[("PostgreSQL 16<br/>+ pgvector")]
        R[("Redis 7<br/>opcional")]
    end

    LLM["LLM<br/>Ollama local / API"]

    U --> FE
    FE -->|"REST /api/v1<br/>Bearer JWT"| API
    API --> DB
    API -.->|"caché / rate limit"| R
    API --> EMB
    API --> PDF
    API -->|"prompt + contexto"| LLM

    classDef app fill:#009688,stroke:#00695C,color:#fff;
    classDef data fill:#336791,stroke:#1F405F,color:#fff;
    classDef ext fill:#6E4AFF,stroke:#4A2FB3,color:#fff;
    class FE,API,PDF,EMB app;
    class DB,R data;
    class LLM ext;
```

**Capas del backend:** routers → schemas (Pydantic) → services (reglas y permisos) → repositories → models (SQLAlchemy) → PostgreSQL. Los recursos siempre se filtran por el **usuario propietario** del caso.

**Capas del frontend:** `app/` (rutas) → `features/` (casos, entidades, relaciones, grafo, timeline, sugerencias) → `components/` (UI) → `lib/` (cliente API y caché) → `types/` (dominio).

**Aislamiento:** casi todas las tablas cuelgan de `case_id`; el servidor comprueba la propiedad en **cada** petición. El frontend nunca recibe datos de otro usuario.

**Detalle:** [`docs/03-arquitectura-y-enfoque.md`](docs/03-arquitectura-y-enfoque.md).

---

## 5. Flujos principales

### 5.1 Crear una relación (A → B con intensidad)

```mermaid
sequenceDiagram
    participant U as Criminólogo
    participant F as Frontend
    participant A as FastAPI
    participant D as PostgreSQL

    U->>F: Rellena relación (A→B, intensidad 4)
    F->>A: POST /cases/{id}/relationships + JWT
    A->>A: Valida token, propiedad y payload
    A->>A: Comprueba mismo caso, sin autorrelación, 1–5
    A->>D: INSERT (transacción)
    D-->>A: relación creada
    A-->>F: 201 + relación
    F->>F: Invalida caché y refresca grafo
    F-->>U: Arista visible con flecha y grosor
```

### 5.2 Sugerencia RAG (human-in-the-loop)

```mermaid
sequenceDiagram
    participant U as Criminólogo
    participant F as Frontend
    participant A as FastAPI
    participant D as PostgreSQL+pgvector
    participant L as LLM

    U->>F: "Sugerir relaciones"
    F->>A: POST /cases/{id}/suggestions
    A->>D: Entidades + chunks del caso
    A->>D: Búsqueda top-k por embedding
    D-->>A: Fragmentos relevantes
    A->>L: Prompt (contexto + tarea)
    L-->>A: JSON de sugerencias
    A->>A: Valida IDs, rangos y salida
    A->>D: INSERT suggestions (pending)
    A-->>F: Propuestas con razón y confianza
    U->>F: Acepta / edita / rechaza
    F->>A: PATCH /suggestions/{id}
    A->>D: Crea relación o archiva decisión
    A-->>F: Confirmación
```

### 5.3 Exportar el informe PDF

```text
Caso + grafo + timeline + fichas + fuentes
        │
        ├─ Grafo → imagen (html-to-image)
        └─ HTML (Jinja2) → WeasyPrint → PDF
                    (fallback: CSS @media print)
```

---

## 6. Modelo de datos

El dominio se organiza alrededor del **caso**: todo cuelga de él y se filtra por su propietario.

```mermaid
erDiagram
    users ||--o{ cases : owns
    cases ||--o{ entities : contains
    cases ||--o{ relationships : contains
    cases ||--o{ sources : contains
    cases ||--o{ events : contains
    cases ||--o{ context_documents : contains
    cases ||--o{ suggestions : contains

    entities ||--o{ relationships : "from (A)"
    entities ||--o{ relationships : "to (B)"
    entities ||--o{ entity_sources : "cited by"
    sources ||--o{ entity_sources : supports
    relationships ||--o{ relationship_sources : "cited by"
    sources ||--o{ relationship_sources : supports
    context_documents ||--o{ context_chunks : "split into"
    suggestions ||--o{ relationships : "may become"
```

| Tabla | Rol |
| --- | --- |
| `users` | Cuentas y credenciales (Argon2id). |
| `cases` | Contenedor de un análisis; propietario. |
| `entities` | Nodos: tipo (persona, empresa, teléfono, vehículo…), nombre, atributos `JSONB` y contexto. |
| `relationships` | Aristas: origen, destino, tipo, **dirección**, **intensidad 1–5** y vigencia (`valid_from`/`valid_to`). |
| `sources` | Fuentes: nombre, URL, tipo, fiabilidad, fecha y evidencia (`archived_url`, `content_hash`, `captured_at`). |
| `entity_sources` / `relationship_sources` | Trazabilidad N:M entre datos y fuentes. |
| `events` | Línea temporal (`occurred_at` ≠ `created_at`). |
| `context_documents` / `context_chunks` | Contexto para RAG + embeddings (`vector(384)`). |
| `suggestions` | Propuestas de la IA con razón, confianza, evidencia y estado. |
| `audit_log` *(should)* | Historial de cambios. |

**Dirección e intensidad**

| Dirección | Significado | Representación |
| --- | --- | --- |
| `unidirectional` | A→B (p. ej. "trabaja para") | Flecha simple |
| `bidirectional` | Vínculo mutuo (p. ej. "hermano de") | Doble sentido |

| Intensidad | Etiqueta | Grosor |
| --- | --- | --- |
| 1 | Hipotética | 1 px |
| 2 | Débil | 2 px |
| 3 | Moderada | 3 px |
| 4 | Fuerte | 4 px |
| 5 | Confirmada | 5 px |

**Detalle:** [`docs/04-modelo-de-datos.md`](docs/04-modelo-de-datos.md).

---

## 7. Funcionalidades del MVP

| Funcionalidad | Estado | Fase |
| --- | --- | --- |
| Registro, login y sesión | Especificado | F1 / F2 |
| Casos: crear, listar, editar, borrar | Especificado | F1 / F2 |
| Entidades tipadas con atributos | Especificado | F1 / F2 |
| Relaciones con dirección e intensidad | Especificado | F1 / F2 |
| Fuentes y contexto (trazabilidad) | Especificado | F1 / F2 |
| Grafo interactivo con filtros | Especificado | F3 |
| Línea temporal de eventos | Especificado | F4 |
| Caso ficticio de validación | Especificado | F5 |
| Exportación a PDF | Especificado | F5 |
| Sugerencias RAG revisables *(opcional)* | Especificado | F5 |
| Docker Compose reproducible | Especificado | F0 |

**Fuera de alcance:** búsqueda/scraping automatizado, verificación automática de fuentes, inferencia de vínculos ocultos o responsabilidad penal, perfilado o scoring de peligrosidad, vigilancia en tiempo real, colaboración en tiempo real y app móvil nativa.

### 7.1 Caso ficticio de validación

El TFG aplica el prototipo a un **caso ficticio verosímil y anonimizado**. El caso de demostración incluye:

- **10–15 entidades:** 4–6 personas, 2–3 empresas, 2 lugares, 1–2 teléfonos, 1–2 eventos, 1–2 documentos.
- **12–20 relaciones** con direcciones e intensidades variadas ("trabaja en", "está asociado con", "es hermano de", "reside en"…).
- **4–6 fuentes** con fiabilidad distinta y **5–8 eventos** fechados.
- **Contexto opcional** para probar sugerencias RAG.

El análisis debe distinguir **hecho, interpretación e hipótesis**, señalar nodos centrales e intermediarios y declarar los límites de los datos. Un vínculo **nunca** implica delito ni responsabilidad penal. Diseño completo en [`docs/09`](docs/09-memoria-y-marco-teorico.md).

---

## 8. Estructura del repositorio

| Ruta | Contenido |
| --- | --- |
| `README.md` | Este documento: visión general, diagramas y enlaces. |
| `docs/` | Documentación técnica completa (visión, tecnologías, arquitectura, modelo, RAG, seguridad, planning, metodología). |
| `project-spec.json` | Especificación en JSON. |
| `backend/` | *(a crear)* API FastAPI, modelos, migraciones, servicios, RAG y tests. |
| `frontend/` | *(a crear)* Next.js + React + TS, features, componentes y estilos. |
| `docker-compose.yml` | *(a crear)* `db` (pgvector), `backend`, `frontend`, `redis` opcional. |
| `.env.example` | *(a crear)* Plantilla de configuración sin secretos. |

Estructura objetivo:

```text
nexo/
├── README.md
├── project-spec.json
├── docs/
├── docker-compose.yml
├── .env.example
├── backend/
│   ├── app/{core,api,models,schemas,services,repositories,rag,db}
│   ├── alembic/
│   ├── tests/
│   └── Dockerfile
└── frontend/
    ├── src/{app,components,features,lib,hooks,types}
    └── Dockerfile
```

---

## 9. Puesta en marcha

> Objetivo de la **Fase 0**. Cuando el esqueleto esté creado, el flujo será:

```bash
# 1. Configuración
cp .env.example .env          # rellena POSTGRES_PASSWORD, JWT_SECRET, etc.

# 2. Levantar todo
docker compose up --build

# 3. Comprobar
curl http://localhost:8000/health
# → {"status":"ok"}

# 4. Abrir
# Frontend: http://localhost:3000
# API docs: http://localhost:8000/docs

# 5. Migraciones y seed (cuando existan)
docker compose exec backend alembic upgrade head
docker compose exec backend python -m app.scripts.seed
```

**Servicios previstos**

| Servicio | Puerto | Rol |
| --- | --- | --- |
| `frontend` | 3000 | Next.js. |
| `backend` | 8000 | FastAPI + `/docs`. |
| `db` | 5432 | PostgreSQL + pgvector. |
| `redis` | 6379 | Opcional (caché / rate limit). |

> No desplegar en cloud hasta que el MVP funcione en local. El despliegue es distracción hasta que hay algo que enseñar.

---

## 10. Seguridad, privacidad y ética

| Mecanismo | Detalle |
| --- | --- |
| Contraseñas | **Argon2id**, mínimo 12 caracteres, salt automático. |
| Sesión | Access token 30 min + refresh 7 días con rotación y detección de reúso. |
| Autorización | Comprobación de propiedad en **cada** recurso; 404 para no revelar recursos ajenos. |
| Validación | Pydantic en entrada; `response_model` en salida; sin `assert` para datos de usuario. |
| Inyección SQL | SQLAlchemy parametrizado; nunca SQL concatenado. |
| CORS | Lista explícita de orígenes; nunca `*` con credenciales. |
| Rate limiting | Login, registro, sugerencias y exportación. |
| Subidas | Validar tipo/tamaño, nombre UUID, no ejecutar. |
| Secretos | `.env` fuera de Git; `JWT_SECRET` aleatorio; uno por entorno. |
| Privacidad IA | **Modelo local por defecto**; aviso y consentimiento si se usa un LLM externo. |
| Ética | Sin perfilado, sin scoring de peligrosidad, sin vigilancia; la IA solo sugiere. |

**Compromiso OSINT:** datos de fuentes abiertas, finalidad académica/analítica, minimización, trazabilidad y posibilidad de borrado. La memoria incluirá un apartado de consideraciones éticas y legales (GDPR/LOPDGDD).

**Detalle:** [`docs/06-seguridad.md`](docs/06-seguridad.md).

---

## 11. IA / RAG: la IA sugiere, el humano decide

```mermaid
flowchart LR
    D["Documentos de contexto"] --> C["Chunking"]
    C --> E["Embeddings"]
    E --> V[("pgvector")]

    Q["Entidades candidatas"] --> EQ["Embedding"]
    EQ --> S["Top-k por caso"]
    V --> S
    S --> P["Prompt estricto"]
    P --> L["LLM"]
    L --> G["Sugerencias<br/>razón · confianza · evidencia"]
    G --> H{"Revisión humana"}
    H -->|Aceptar / editar| R["Relación real"]
    H -->|Rechazar| X["Archivada"]
```

- **Ingesta:** documentos TXT/PDF → fragmentos de 400–800 caracteres con solapamiento.
- **Recuperación:** `pgvector` con índice HNSW, filtrado siempre por `case_id`, `k = 5–8`.
- **Generación:** prompt que obliga a usar **solo** el contexto, devolver JSON válido y citar los fragmentos.
- **Validación:** los IDs deben existir y pertenecer al caso; la confianza va de 0 a 1.
- **Revisión:** cada sugerencia se muestra como tarjeta con **Aceptar / Editar / Rechazar**.
- **Fallback:** sin LLM, la app sigue funcionando; las sugerencias se deshabilitan con aviso.

**Detalle:** [`docs/05-ia-rag-sugerencias.md`](docs/05-ia-rag-sugerencias.md).

---

## 12. Planning y hitos

Del **3 de diciembre de 2026** al **15 de febrero de 2027** (~10,5 semanas, ~240 h).

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    axisFormat  %d/%m
    title       Planning NEXO (TFG)
    section Preparación
    F0 · Fundamentos y esqueleto      :f0, 2026-12-03, 11d
    section Backend
    F1 · Modelo, auth y CRUD          :f1, 2026-12-14, 21d
    section Frontend
    F2 · UI base + CRUD               :f2, 2027-01-04, 14d
    F3 · Grafo interactivo            :f3, 2027-01-18, 11d
    section Valor
    F4 · Timeline + procedencia       :f4, 2027-01-29, 7d
    F5 · Caso ficticio + PDF (+RAG)    :f5, 2027-02-05, 7d
    section Cierre
    F6 · Tests, memoria y entrega     :f6, 2027-02-12, 4d
```

| Hito | Fecha | Criterio |
| --- | --- | --- |
| **M0** | 13 dic | Docker levanta los 3 servicios y `/health` responde. |
| **M1** | 3 ene | Auth + CRUD + tests verdes. |
| **M2** | 17 ene | Flujo completo desde la UI. |
| **M3** | 28 ene | Grafo con dirección e intensidad. |
| **M4** | 4 feb | Timeline + procedencia. |
| **M5** | 11 feb | Caso ficticio representado y documentado + PDF (+ RAG opcional). |
| **M6** | 15 feb | Memoria integrada, todo verde y demo. |

**Estrategia:** rebanadas verticales, MVP antes que perfección y riesgo primero (grafo y PDF se atacan pronto). El RAG es opcional y se recorta el primero. Si el tiempo aprieta, se recorta por la cola (`Could` → `Should`), nunca el núcleo.

**Detalle:** [`docs/07-planning.md`](docs/07-planning.md).

---

## 13. Pruebas y calidad

| Suite | Herramienta | Qué cubre |
| --- | --- | --- |
| Backend unit | `pytest`, `pytest-asyncio` | Servicios, validaciones y reglas de negocio. |
| Backend API | `httpx.AsyncClient` | Endpoints, auth y permisos (IDOR). |
| Frontend | `Vitest` + Testing Library | Componentes y formularios. |
| E2E | `Playwright` | login → caso → entidades → relación → grafo → PDF. |

**Prioridad de pruebas:** auth y permisos → validaciones del modelo → flujo E2E principal → caso ficticio → fallback del RAG.

**Calidad:** Ruff + mypy (backend), ESLint + Prettier + `tsc` (frontend), pre-commit y CI en GitHub Actions.

**Detalle:** [`docs/08-metodologia-buenas-practicas.md`](docs/08-metodologia-buenas-practicas.md).

---

## 14. Documentación

| Documento | Para qué |
| --- | --- |
| [`docs/00-resumen-proyecto.md`](docs/00-resumen-proyecto.md) | Versión corta del proyecto. |
| [`docs/01-vision-alcance-requisitos.md`](docs/01-vision-alcance-requisitos.md) | Objetivos, alcance, actores, requisitos e historias de usuario. |
| [`docs/02-tecnologias.md`](docs/02-tecnologias.md) | Cada tecnología explicada: qué es, por qué, cómo y alternativas. |
| [`docs/03-arquitectura-y-enfoque.md`](docs/03-arquitectura-y-enfoque.md) | Arquitectura, API, entornos y método de trabajo. |
| [`docs/04-modelo-de-datos.md`](docs/04-modelo-de-datos.md) | Tablas, enums, dirección, intensidad, procedencia y migraciones. |
| [`docs/05-ia-rag-sugerencias.md`](docs/05-ia-rag-sugerencias.md) | Pipeline RAG (opcional), prompts, evaluación y ética. |
| [`docs/06-seguridad.md`](docs/06-seguridad.md) | Argon2, JWT, OWASP, privacidad, GDPR y marco legal. |
| [`docs/07-planning.md`](docs/07-planning.md) | Plan por fases, hitos y contingencia. |
| [`docs/08-metodologia-buenas-practicas.md`](docs/08-metodologia-buenas-practicas.md) | Git, tests, estudio, recursos y entrega. |
| [`docs/09-memoria-y-marco-teorico.md`](docs/09-memoria-y-marco-teorico.md) | Estructura de la memoria, marco teórico, herramientas, ética/legal y caso ficticio. |
| [`project-spec.json`](project-spec.json) | Especificación en JSON. |

---

## 15. Próximos pasos

1. **Fase 0 (3–13 dic):** crear repo, Docker Compose y esqueleto vertical.
2. **Fase 1 (14 dic–3 ene):** modelo de datos, auth y CRUD.
3. **Fase 2 (4–17 ene):** UI base y CRUD.
4. **Fase 3 (18–28 ene):** grafo interactivo.
5. **Fase 4 (29 ene–4 feb):** timeline y procedencia.
6. **Fase 5 (5–11 feb):** caso ficticio, PDF y RAG opcional.
7. **Fase 6 (12–15 feb):** tests, memoria y entrega.
