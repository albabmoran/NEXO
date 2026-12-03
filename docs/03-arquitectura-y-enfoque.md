# Arquitectura y enfoque del proyecto

> Este documento responde a: **¿cómo se organiza el sistema y cómo se aborda un proyecto de este tamaño sin morir en el intento?**

## 1. Principios rectores

1. **Walking skeleton primero.** Antes de features, ten el esqueleto completo funcionando: frontend → API → BD → Docker. Un "hola mundo" de punta a punta vale más que 20 pantallas sin conectar.
2. **Rebanadas verticales.** Cada fase entrega una funcionalidad completa (tabla → endpoint → UI → test). Nada de "todo el backend y luego todo el frontend".
3. **MVP antes que perfección.** Primero que funcione, luego que sea bonito, luego que sea óptimo.
4. **Riesgo primero.** Las incógnitas (RAG, grafo, PDF) se atacan pronto, no al final.
5. **Una sola fuente de verdad.** La BD y la API mandan; el frontend no inventa reglas de negocio.
6. **Todo reproducible.** Si no se levanta con `docker compose up`, no está terminado.
7. **Documenta mientras construyes.** La memoria del TFG se escribe en paralelo, no en los últimos tres días.

## 2. Arquitectura general

```mermaid
flowchart LR
  U[Usuario] -->|HTTPS| FE["Frontend<br/>Next.js + React + TS"]
  FE -->|"REST /api/v1<br/>JWT"| API["Backend<br/>FastAPI (async)"]
  API --> DB[("PostgreSQL<br/>+ pgvector")]
  API -.->|opcional| R[("Redis<br/>caché / rate limit")]
  API --> LLM["LLM<br/>Ollama / API"]
  API --> PDF["Generador PDF<br/>WeasyPrint"]
  API --> EMB["Embeddings<br/>sentence-transformers"]
```

- **Cliente ligero:** el frontend pinta y captura intención; no decide permisos.
- **API stateless:** el estado vive en PostgreSQL; el token identifica al usuario.
- **PostgreSQL como único motor de persistencia:** relacional + vectores (pgvector).
- **Servicios externos opcionales:** LLM y embeddings. Si no hay LLM disponible, la app debe seguir funcionando (sugerencias deshabilitadas con aviso).

## 3. Estructura del repositorio (monorepo)

```text
tfg/
├── README.md
├── project-spec.json
├── docs/                     # esta documentación
├── docker-compose.yml
├── .env.example
├── .gitignore
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── core/             # config, seguridad, logging
│   │   ├── api/
│   │   │   ├── deps.py
│   │   │   └── v1/
│   │   │       ├── router.py
│   │   │       └── routers/  # auth, cases, entities, relationships...
│   │   ├── models/           # SQLAlchemy
│   │   ├── schemas/          # Pydantic
│   │   ├── services/         # reglas de negocio
│   │   ├── repositories/     # acceso a datos
│   │   ├── rag/              # embeddings, retrieval, prompts
│   │   └── db/               # engine, session, base
│   ├── alembic/              # migraciones
│   ├── tests/
│   ├── pyproject.toml
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── app/              # rutas Next.js
│   │   ├── components/       # UI reutilizable
│   │   ├── features/         # casos, entidades, relaciones, grafo...
│   │   ├── lib/              # api client, utils
│   │   ├── hooks/
│   │   └── types/
│   ├── public/
│   ├── package.json
│   └── Dockerfile
└── scripts/                  # seed, backups, utilidades
```

> **Monorepo vs repos separados:** para un TFG, monorepo. Todo junto, un `docker compose up`, una entrega.

## 4. Arquitectura del backend (capas)

```mermaid
flowchart TB
  R[Routers / HTTP] --> S[Services / negocio]
  S --> Repo[Repositories / datos]
  Repo --> M[Models / SQLAlchemy]
  R --> Sch[Schemas / Pydantic]
  S --> RAG[rag/]
  S --> PDF[reports/]
```

| Capa | Responsabilidad | No debe |
|------|-----------------|---------|
| **Routers** | Recibir HTTP, validar, delegar, devolver. | Contener reglas de negocio. |
| **Schemas** | Contrato de entrada/salida (Pydantic). | Acceder a BD. |
| **Services** | Reglas, permisos, transacciones, orquestación. | Conocer detalles HTTP. |
| **Repositories** | Consultas y persistencia. | Decidir permisos. |
| **Models** | Mapeo ORM. | Lógica de negocio. |

Esta separación es **pragmática**, no dogmática. Si un CRUD trivial no necesita repository, no lo crees solo por cumplir la tabla. La regla: **cuando la lógica se complica, baja de capa**.

## 5. Arquitectura del frontend

```text
src/
├── app/                    # rutas (App Router)
├── components/             # Button, Modal, Table, EmptyState...
├── features/
│   ├── auth/
│   ├── cases/
│   ├── entities/
│   ├── relationships/
│   ├── sources/
│   ├── graph/
│   ├── timeline/
│   └── suggestions/
├── lib/
│   ├── api.ts              # cliente HTTP
│   ├── queryClient.ts      # TanStack Query
│   └── format.ts
├── hooks/                  # useAuth, useCase...
└── types/                  # tipos del dominio
```

- **Estado del servidor:** TanStack Query (caché, loading, error, invalidación).
- **Estado de UI:** local o Zustand.
- **Formularios:** React Hook Form + Zod.
- **Autorización en UI:** ocultar/deshabilitar, pero **la seguridad real está en la API**.

## 6. Diseño de la API

### Convenciones

- Base: `/api/v1`.
- JSON en `camelCase` (el backend puede serializar con alias) o `snake_case` consistente. **Elige uno.** Aquí: **`snake_case` en JSON** (coincide con Pydantic/DB) y `camelCase` solo en TS si lo mapeas.
- Errores uniformes:
```json
{ "detail": "Mensaje legible", "code": "CASE_NOT_FOUND" }
```
- Paginación: `?limit=20&offset=0`, respuesta `{ items, total }`.
- Fechas ISO 8601 con zona (`2026-12-03T10:00:00Z`).
- IDs: `uuid` (v4).
- Autenticación: `Authorization: Bearer <jwt>`.

### Endpoints principales

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/auth/register` | Registro. |
| POST | `/auth/login` | Login (devuelve tokens). |
| POST | `/auth/refresh` | Renovar access token. |
| POST | `/auth/logout` | Cerrar sesión/revocar refresh. |
| GET | `/me` | Usuario actual. |
| GET/POST | `/cases` | Listar / crear casos. |
| GET/PATCH/DELETE | `/cases/{case_id}` | Detalle / editar / borrar. |
| GET/POST | `/cases/{case_id}/entities` | Listar / crear entidades. |
| GET/PATCH/DELETE | `/entities/{entity_id}` | Detalle / editar / borrar. |
| GET/POST | `/cases/{case_id}/relationships` | Listar / crear relaciones. |
| PATCH/DELETE | `/relationships/{relationship_id}` | Editar / borrar. |
| GET/POST | `/cases/{case_id}/sources` | Listar / crear fuentes. |
| PATCH/DELETE | `/sources/{source_id}` | Editar / borrar. |
| GET/POST | `/cases/{case_id}/events` | Timeline: listar / crear. |
| GET | `/cases/{case_id}/graph` | Nodos + aristas listos para pintar. |
| GET | `/cases/{case_id}/timeline` | Eventos ordenados. |
| POST | `/cases/{case_id}/context/documents` | Subir documento de contexto. |
| POST | `/cases/{case_id}/suggestions` | Generar sugerencias (RAG). |
| GET | `/cases/{case_id}/suggestions` | Listar sugerencias. |
| PATCH | `/suggestions/{suggestion_id}` | Aceptar/editar/rechazar. |
| POST | `/cases/{case_id}/export/pdf` | Generar informe PDF. |
| GET | `/health` | Estado del servicio. |

> Todos los recursos de un caso deben verificar que el caso pertenece al usuario autenticado. **Nunca** confíes en el `case_id` de la URL sin comprobar propiedad.

### Formato del grafo

`GET /cases/{id}/graph` devuelve algo directamente consumible por React Flow:

```json
{
  "nodes": [
    { "id": "uuid-1", "type": "person", "label": "Ana Pérez", "position": { "x": 0, "y": 0 } }
  ],
  "edges": [
    {
      "id": "uuid-r1",
      "source": "uuid-1",
      "target": "uuid-2",
      "label": "trabaja en",
      "direction": "unidirectional",
      "intensity": 4
    }
  ]
}
```

El frontend mapea `type` a color/forma y `intensity` a grosor. Mantener esta transformación en el frontend permite cambiar estilos sin tocar la API.

## 7. Flujo de datos típico

```mermaid
sequenceDiagram
  participant U as Usuario
  participant F as Frontend
  participant A as API
  participant D as PostgreSQL
  U->>F: Crea relación (A→B, intensidad 4)
  F->>A: POST /relationships + JWT
  A->>A: Valida token, propiedad y payload
  A->>D: INSERT (transacción)
  D-->>A: relación creada
  A-->>F: 201 + relación
  F->>F: Invalida caché y refresca grafo
```

## 8. Entornos y configuración

| Entorno | Frontend | Backend | BD | Uso |
|---------|----------|---------|----|-----|
| **Local** | `localhost:3000` | `localhost:8000` | Docker `5432` | Desarrollo. |
| **Test** | — | pytest | PostgreSQL efímero | CI. |
| **Demo/Entrega** | Docker | Docker | Docker | Defensa del TFG. |

- Configuración por **variables de entorno** (`pydantic-settings`).
- `.env.example` versionado; `.env` **nunca**.
- Secretos distintos por entorno.
- `NEXT_PUBLIC_API_URL` para el frontend.

Variables clave:

```env
# backend
DATABASE_URL=postgresql+asyncpg://nexo:change_me@db:5432/nexo
JWT_SECRET=change_me_long_random
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7
CORS_ORIGINS=http://localhost:3000

# IA (opcional)
EMBEDDINGS_PROVIDER=local            # local | openai
LLM_PROVIDER=ollama                  # ollama | openai | none
OLLAMA_BASE_URL=http://host.docker.internal:11434
LLM_MODEL=llama3.1

# frontend
NEXT_PUBLIC_API_URL=http://localhost:8000
```

## 9. Despliegue

### Opción A — Local (recomendada para el TFG)
`docker compose up --build`. Todo en la máquina. Es lo que se enseña en la defensa.

### Opción B — Servidor / cloud (opcional)
- VPS con Docker, o PaaS (Render, Railway, Fly.io).
- Frontend en Vercel (encaja con Next.js), backend + BD en un servicio.
- HTTPS obligatorio, secretos en el panel del proveedor.

**Consejo:** no despliegues en cloud hasta que el MVP funcione en local. El despliegue es una fuente de distracción y de problemas que no aportan nota.

## 10. Cómo abordar un proyecto de este tamaño (método real)

### 10.1 El orden correcto

1. **Entender y acotar** (1 semana): requisitos, alcance, modelo de datos en papel.
2. **Esqueleto vertical** (3–4 días): login de mentira → endpoint → BD → UI. Docker funcionando.
3. **Modelo + CRUD** (2–3 semanas): casos, entidades, relaciones, fuentes, auth real.
4. **Visualización** (2 semanas): grafo y timeline.
5. **Validación y entrega** (1–2 semanas): caso ficticio, PDF y, si da tiempo, RAG.
6. **Pulido y cierre** (1 semana): tests, seguridad, memoria y demo.

> El diseño del **caso ficticio** no es un extra: es el instrumento de validación del TFG. Conviene esbozarlo desde la fase de modelo de datos (ver [`09-memoria-y-marco-teorico.md`](09-memoria-y-marco-teorico.md)).

### 10.2 Reglas de supervivencia

- **Timeboxing:** si una tarea se desvía > 2 días, simplifica o cambia de enfoque. Anótalo como decisión.
- **No empieces dos features a la vez.** Termina una, testéala, commitéala.
- **Commits pequeños y frecuentes.** Un commit que funciona es tu red de seguridad.
- **La demo manda.** Si algo no se puede enseñar en 5 minutos, no es prioritario.
- **Escribe la memoria en paralelo:** cada fase → sección de la memoria.
- **Pide revisión** a tu tutor en hitos, no al final.
- **Ten siempre una versión "entregable".** Aunque sea incompleta, `main` debe funcionar.

### 10.3 Estrategia de pruebas realista

No intentes 100% de cobertura. Prioriza:
1. **Auth y permisos** (si falla, es grave).
2. **Validación del modelo** (dirección, intensidad, entidades del mismo caso).
3. **Flujo E2E principal** (login → caso → entidades → relación → grafo → PDF).
4. **Caso ficticio** (que se pueda cargar y representar sin pasos manuales frágiles).
5. **RAG** (que no rompa si el LLM no está disponible).

## 11. Riesgos y mitigaciones

| Riesgo | Prob. | Impacto | Mitigación |
|--------|-------|---------|------------|
| El RAG consume demasiado tiempo | Alta | Alto | Empezar con embeddings locales + prompt simple; fallback sin LLM; marcarlo como "should" si aprieta. |
| El grafo no rinde con muchos nodos | Media | Medio | Filtrar antes de renderizar; límite de nodos; React Flow. |
| El PDF queda feo/inestable | Media | Medio | Print CSS primero; WeasyPrint después; exportar grafo como imagen. |
| Bloqueos por `async` mal usado | Media | Alto | Driver async (`asyncpg`), no `requests` en `async def`, revisar código. |
| Se va el tiempo en el frontend | Alta | Alto | Componentes simples, sin design system propio; usar Tailwind/shadcn. |
| Problemas de Docker | Media | Medio | Healthchecks, `.dockerignore`, documentar comandos. |
| Datos sensibles enviados a un LLM externo | Media | Alto | Modelo local por defecto; aviso explícito; no enviar datos sin consentimiento. |
| Pérdida de trabajo | Baja | Alto | Git + push remoto diario + backup de BD. |
| Cambios de alcance ("y si añado…") | Alta | Alto | Lista MoSCoW congelada; nuevas ideas → backlog, no al MVP. |

## 12. Decisiones de arquitectura (ADR resumidos)

| ADR | Decisión | Justificación |
|-----|----------|---------------|
| ADR-01 | Monorepo | Simplicidad de entrega y despliegue. |
| ADR-02 | FastAPI + PostgreSQL | Async, tipado, OpenAPI, un solo motor con pgvector. |
| ADR-03 | Next.js como frontend (no API) | Estructura y build; la lógica vive en FastAPI. |
| ADR-04 | React Flow para el grafo | Interactivo y React-native; menor coste. |
| ADR-05 | RAG con revisión humana | Ética y control; la IA sugiere, no decide. |
| ADR-06 | Docker Compose | Reproducibilidad y defensa. |
| ADR-07 | Redis opcional | Evitar complejidad prematura. |

> Documenta estas decisiones en la memoria: los tribunales valoran que justifiques **por qué**, no solo el **qué**.
