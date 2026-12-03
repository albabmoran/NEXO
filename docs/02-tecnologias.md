# Tecnologías explicadas

> Guía de estudio y referencia. Para cada tecnología: **qué es**, **por qué se usa aquí**, **cómo se usa**, **alternativas**, **errores comunes** y **recursos**.
>
> Las versiones son orientativas (dic-2026). Fija siempre las versiones exactas al crear el proyecto (`package.json`, `pyproject.toml`, imágenes Docker).

## 0. Stack de un vistazo

| Capa | Tecnología | Rol en NEXO |
|------|------------|-------------|
| Lenguaje frontend | **TypeScript** | Tipado estático de todo el modelo y la UI. |
| UI | **React** | Componentes reutilizables y estado de la interfaz. |
| Framework frontend | **Next.js** | Rutas, layouts, renderizado y build. |
| Estilos | **CSS** (Tailwind o CSS Modules) | Diseño, accesibilidad y responsive. |
| Lenguaje backend | **Python 3.12+** | Lógica de negocio, API e IA. |
| Framework backend | **FastAPI** | API REST asíncrona, validación y OpenAPI. |
| ORM | **SQLAlchemy 2.x + Alembic** | Acceso a datos y migraciones. |
| Base de datos | **PostgreSQL 16+** | Persistencia relacional y consultas de grafo. |
| Vector DB | **pgvector** | Embeddings para el RAG. |
| Caché (opcional) | **Redis 7+** | Caché, rate limiting, sesiones/tokens temporales. |
| Seguridad | **Argon2id + JWT** | Hash de contraseñas y sesiones. |
| IA (opcional) | **RAG** (embeddings + LLM) | Sugerencias de relaciones con revisión humana; no es requisito del núcleo. |
| Infraestructura | **Docker + Docker Compose** | Entorno reproducible. |
| Tests | **pytest + Vitest + Playwright** | Calidad en backend, frontend y E2E. |

> **Prioridad real:** el TFG se sostiene sobre el modelo de datos, el grafo, la línea temporal, la procedencia y el PDF. El RAG es una **capa opcional** que se implementa solo si el núcleo está cerrado; si no, se documenta como trabajo futuro. Ver [`09-memoria-y-marco-teorico.md`](09-memoria-y-marco-teorico.md).

---

## 1. TypeScript

### Qué es
Superset de JavaScript que añade **tipos estáticos**. El código se compila a JavaScript antes de ejecutarse. Los tipos **no existen en tiempo de ejecución**: sirven para detectar errores mientras programas y para documentar la forma de los datos.

### Por qué en NEXO
El dominio tiene muchas estructuras (entidades, relaciones, fuentes, sugerencias). Tiparlas evita errores tontos, mejora el autocompletado y hace que el contrato con la API sea explícito.

### Cómo se usa
```ts
export type EntityType =
  | "person" | "organization" | "location"
  | "event" | "document" | "account" | "other";

export type Direction = "unidirectional" | "bidirectional";

export interface Entity {
  id: string;
  caseId: string;
  type: EntityType;
  name: string;
  description?: string;
  attributes: Record<string, unknown>;
  sourceId?: string;
  createdAt: string; // ISO 8601
}

export interface Relationship {
  id: string;
  caseId: string;
  sourceEntityId: string;
  targetEntityId: string;
  type: string;
  direction: Direction;
  intensity: 1 | 2 | 3 | 4 | 5;
  description?: string;
  sourceId?: string;
}
```

Activa el modo estricto en `tsconfig.json`:
```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "jsx": "preserve",
    "moduleResolution": "bundler",
    "paths": { "@/*": ["./src/*"] }
  }
}
```

### Buenas prácticas
- Evita `any`; usa `unknown` y estrecha tipos.
- Define los tipos del dominio en `src/types/`.
- Genera tipos de la API automáticamente si es posible (ver OpenAPI → `openapi-typescript`).
- Valida en runtime en los bordes (respuestas HTTP) aunque tengas tipos; los tipos no validan JSON.

### Alternativas
JavaScript puro (peor mantenibilidad), Flow (en declive), Zod para validación en runtime (complementa, no sustituye).

### Recursos
- TypeScript Handbook — <https://www.typescriptlang.org/docs/handbook/>
- `total-typescript` (ejercicios y guías).

---

## 2. React

### Qué es
Biblioteca para construir interfaces basadas en **componentes** y **estado**. React calcula el mínimo de cambios necesarios en el DOM (virtual DOM) y vuelve a renderizar cuando cambia el estado.

### Por qué en NEXO
La app es muy interactiva (formularios, grafo, timeline, paneles de detalle). React permite componer esa complejidad en piezas pequeñas y reutilizables.

### Conceptos que necesitas dominar
| Concepto | Para qué |
|----------|----------|
| Componentes y props | Dividir la UI. |
| `useState` | Estado local (formularios, selección). |
| `useEffect` | Efectos (fetch, suscripciones). |
| `useMemo` / `useCallback` | Evitar cálculos/re-renders costosos. |
| Context | Estado compartido global (sesión, tema). |
| Renderizado condicional y listas (`key`) | UI dinámica. |
| Formularios controlados | Entidades/relaciones. |

### Cómo se usa
```tsx
"use client";

import { useState } from "react";
import type { Entity } from "@/types/domain";

export function EntityForm({ onCreate }: { onCreate: (e: Entity) => void }) {
  const [name, setName] = useState("");
  const [type, setType] = useState<Entity["type"]>("person");

  function handleSubmit(event: React.FormEvent) {
    event.preventDefault();
    if (!name.trim()) return;
    onCreate({
      id: crypto.randomUUID(),
      caseId: "demo",
      type,
      name: name.trim(),
      attributes: {},
      createdAt: new Date().toISOString(),
    });
    setName("");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={name} onChange={(e) => setName(e.target.value)} aria-label="Nombre" />
      <select value={type} onChange={(e) => setType(e.target.value as Entity["type"])}>
        <option value="person">Persona</option>
        <option value="organization">Organización</option>
        <option value="location">Lugar</option>
      </select>
      <button type="submit">Añadir entidad</button>
    </form>
  );
}
```

### Gestión de estado recomendada
- **Local:** `useState`.
- **Servidor (fetch de datos):** **TanStack Query** (`@tanstack/react-query`) para caché, reintentos, invalidación y estados de carga/error.
- **Global de UI:** Zustand o Context (solo lo imprescindible).

### Errores comunes
- Meter todo en un contexto global (re-renders masivos).
- `useEffect` para derivar estado que podría calcularse en render.
- Listas sin `key` estable.
- Mutar el estado directamente.

### Recursos
- React docs — <https://react.dev/>
- TanStack Query — <https://tanstack.com/query>

---

## 3. Next.js

### Qué es
Framework sobre React que aporta **enrutado por ficheros**, layouts, renderizado en servidor (SSR/SSG), optimizaciones (imágenes, fuentes) y una estructura de proyecto. Con el **App Router**, las rutas viven en `app/` y los componentes son **Server Components por defecto** salvo que declares `"use client"`.

### Por qué en NEXO
- Estructura clara de páginas: `/login`, `/cases`, `/cases/[id]/graph`, `/cases/[id]/timeline`.
- Layouts compartidos (barra lateral, cabecera).
- Build y despliegue sencillos.
- Se integra bien con un backend FastAPI (que sigue siendo el dueño de la API).

> **Importante:** en NEXO **FastAPI es el backend**. Next.js se usa como frontend. Las *API Routes* de Next son opcionales; no dupliques lógica de negocio en ellas.

### Estructura de rutas
```text
frontend/src/app/
├── layout.tsx
├── page.tsx                    # landing / redirect
├── (auth)/
│   ├── login/page.tsx
│   └── register/page.tsx
└── (app)/
    ├── layout.tsx              # protegido: sidebar + sesión
    ├── cases/page.tsx
    └── cases/[id]/
        ├── page.tsx            # resumen del caso
        ├── entities/page.tsx
        ├── graph/page.tsx
        ├── timeline/page.tsx
        └── sources/page.tsx
```

### Cómo consumir la API
Opción recomendada: componentes cliente con TanStack Query.
```ts
// src/lib/api.ts
const API_URL = process.env.NEXT_PUBLIC_API_URL ?? "http://localhost:8000";

export async function apiFetch<T>(path: string, init?: RequestInit): Promise<T> {
  const token = localStorage.getItem("access_token");
  const res = await fetch(`${API_URL}/api/v1${path}`, {
    ...init,
    headers: {
      "Content-Type": "application/json",
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      ...init?.headers,
    },
  });
  if (!res.ok) throw new Error(`API ${res.status}`);
  return res.json() as Promise<T>;
}
```

### Server vs Client Components
- **Server:** páginas que solo leen datos y no necesitan interactividad (si usas cookies para auth).
- **Client (`"use client"`):** formularios, grafo, timeline, cualquier cosa con estado/eventos.

Si el token vive en `localStorage`, el fetch es en cliente. Si usas cookies `HttpOnly`, puedes hacer fetch en el servidor. **Elige una estrategia y sé consistente.**

### Alternativas
- **Vite + React**: más simple, sin SSR. Perfectamente válido para esta app. Next.js aporta estructura y despliegue, pero añade complejidad.
- **Remix**, **Astro** (menos adecuado para app muy interactiva).

### Recursos
- Next.js docs — <https://nextjs.org/docs>
- App Router: Server vs Client Components.

---

## 4. CSS

### Qué es
Lenguaje de estilos. En un proyecto React/Next se puede usar de varias formas: CSS global, **CSS Modules** (estilos con ámbito local) o utilidades como **Tailwind CSS**.

### Por qué en NEXO
La app necesita un diseño claro: formularios, tablas, paneles, grafo, timeline, estados de error/carga. Un sistema de estilos consistente acelera el desarrollo y mejora la accesibilidad.

### Opciones y recomendación

| Enfoque | Ventaja | Inconveniente |
|---------|---------|----------------|
| CSS global | Simple | Colisiones y difícil de escalar. |
| **CSS Modules** | Ámbito local, CSS "de verdad" | Más ficheros y nombres. |
| **Tailwind CSS** | Rápido, consistente, responsive | Markup verboso; curva inicial. |
| Librería de componentes (shadcn/ui, Radix) | Accesible y rápida | Dependencia de su API. |

**Recomendación pragmática:** **Tailwind CSS + componentes accesibles** (por ejemplo shadcn/ui sobre Radix) para el día a día, y **CSS Modules** si necesitas estilos muy específicos (por ejemplo, el grafo). Si prefieres "buena base de CSS", usa **CSS Modules + variables CSS** y evita frameworks. Lo importante es **elegir una y no mezclar tres**.

### Conceptos imprescindibles
- Box model, `flexbox` y `grid`.
- Variables CSS (`--color-primary`) para temas.
- Media queries / breakpoints.
- Estados `:hover`, `:focus-visible`, `:disabled`.
- Accesibilidad: contraste, foco visible, tamaños táctiles.

### Ejemplo (Tailwind)
```tsx
<button className="rounded-md bg-slate-900 px-4 py-2 text-white hover:bg-slate-700 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2">
  Guardar
</button>
```

### Errores comunes
- Mezclar Tailwind, styled-components y CSS Modules sin criterio.
- Olvidar `focus-visible` (mala accesibilidad).
- Diseñar solo para escritorio.

### Recursos
- MDN CSS — <https://developer.mozilla.org/es/docs/Web/CSS>
- Tailwind — <https://tailwindcss.com/docs>
- shadcn/ui — <https://ui.shadcn.com/>

---

## 5. FastAPI

### Qué es
Framework web de Python, moderno y **asíncrono**, basado en **Starlette** (ASGI) y **Pydantic** (validación). Genera documentación **OpenAPI/Swagger** automáticamente.

### Por qué en NEXO
- API REST rápida de escribir y de documentar.
- Validación de entrada robusta con Pydantic (clave para seguridad).
- Soporte nativo de `async/await` (I/O concurrente con PostgreSQL y LLM).
- Inyección de dependencias para auth, sesión de BD y configuración.
- `/docs` listo para probar y para la memoria.

### Cómo se usa
```python
# app/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.api.v1.router import api_router
from app.core.config import settings

app = FastAPI(title="NEXO API", version="0.1.0")

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.include_router(api_router, prefix="/api/v1")

@app.get("/health")
async def health() -> dict[str, str]:
    return {"status": "ok"}
```

```python
# app/api/v1/routers/entities.py
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.ext.asyncio import AsyncSession
from app.api.deps import get_current_user, get_db
from app.schemas.entity import EntityCreate, EntityRead
from app.services import entity_service

router = APIRouter(prefix="/cases/{case_id}/entities", tags=["entities"])

@router.post("", response_model=EntityRead, status_code=status.HTTP_201_CREATED)
async def create_entity(
    case_id: str,
    payload: EntityCreate,
    db: AsyncSession = Depends(get_db),
    user=Depends(get_current_user),
):
    entity = await entity_service.create(db, case_id, payload, user.id)
    if entity is None:
        raise HTTPException(status_code=404, detail="Caso no encontrado")
    return entity
```

### Componentes clave
| Pieza | Uso |
|-------|-----|
| **Routers** | Agrupar endpoints por recurso. |
| **Pydantic schemas** | Validar entrada y serializar salida. |
| **Dependencies** | Auth, BD, paginación, permisos. |
| **`response_model`** | Contrato de salida y filtrado de campos. |
| **`lifespan`** | Inicializar/cerrar recursos (pool de BD, cliente LLM). |
| **`HTTPException`** | Errores HTTP claros y consistentes. |

### Errores comunes
- Hacer trabajo pesado (CPU, LLM) bloqueando el event loop.
- Devolver el modelo ORM directamente sin `response_model` (filtra datos sensibles).
- No versionar la API (`/api/v1`).
- No cerrar la sesión de BD.

### Recursos
- FastAPI docs — <https://fastapi.tiangolo.com/>
- Pydantic v2 — <https://docs.pydantic.dev/>

---

## 6. Python `async` / `await`

### Qué es
Modelo de **concurrencia cooperativa** sobre un *event loop*. `async def` define una corrutina; `await` cede el control mientras espera E/S (red, disco, BD), permitiendo atender otras tareas. **No crea hilos**: es concurrencia, no paralelismo.

### Por qué en NEXO
El backend pasa mucho tiempo esperando: consultas a PostgreSQL, llamadas al LLM, generación de PDF. Con `async`, una sola instancia atiende muchas peticiones sin bloquearse.

### Regla de oro
> **Todo lo que toque E/S debe ser asíncrono. Lo que sea CPU-bound debe ir a un worker/hilo/proceso.**

### Cómo se usa
```python
import asyncio

async def fetch_embedding(text: str) -> list[float]:
    await asyncio.sleep(0.1)  # simula llamada a un servicio
    return [0.0] * 384

async def build_suggestions(texts: list[str]) -> list[list[float]]:
    return await asyncio.gather(*(fetch_embedding(t) for t in texts))
```

Con SQLAlchemy asíncrono:
```python
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine, async_sessionmaker

engine = create_async_engine("postgresql+asyncpg://user:pass@db:5432/nexo", echo=False)
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)

async def get_db() -> AsyncSession:
    async with SessionLocal() as session:
        yield session
```

### Errores comunes
- Llamar a `requests` o `psycopg2` (síncronos) dentro de `async def` → bloquea el loop.
- Usar `time.sleep` en vez de `asyncio.sleep`.
- Crear el engine por petición.
- Olvidar `await` en una corrutina (devuelve un objeto, no el resultado).
- Mezclar ORM síncrono y asíncrono.

### Alternativas
Django (síncrono con soporte async parcial), Flask (síncrono). FastAPI + async encaja mejor con IA y muchas conexiones.

### Recursos
- Documentación de `asyncio`.
- SQLAlchemy 2.0 async — <https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html>

---

## 7. `assert` en Python (y por qué **no** para validar entrada)

### Qué es
`assert condición, mensaje` lanza `AssertionError` si la condición es falsa. Es una herramienta de **depuración** y de **invariantes internos**.

### El detalle crítico
Python **elimina** los `assert` cuando se ejecuta con optimizaciones (`python -O`). Por tanto:

> ❌ **Nunca** uses `assert` para validar datos de usuario, permisos o reglas de negocio.
> ✅ **Sí** úsalo en tests y para invariantes que "jamás deberían fallar".

### Cómo se usa bien
```python
# Test: correcto
def test_intensity_range():
    rel = make_relationship(intensity=3)
    assert 1 <= rel.intensity <= 5

# Invariante interno: correcto
def calculate_degree(edges: list[tuple[str, str]], node: str) -> int:
    degree = sum(1 for a, b in edges if node in (a, b))
    assert degree >= 0
    return degree
```

### Validación correcta (Pydantic)
```python
from pydantic import BaseModel, Field, field_validator

class RelationshipCreate(BaseModel):
    source_entity_id: str
    target_entity_id: str
    type: str = Field(min_length=1, max_length=100)
    direction: str  # "unidirectional" | "bidirectional"
    intensity: int = Field(ge=1, le=5)

    @field_validator("target_entity_id")
    @classmethod
    def not_self_loop(cls, v: str, info):
        if v == info.data.get("source_entity_id"):
            raise ValueError("Una entidad no puede relacionarse consigo misma")
        return v
```

### Resumen
| Uso | Herramienta |
|-----|-------------|
| Validar entrada de API | Pydantic / FastAPI |
| Reglas de negocio | Código explícito + excepciones propias |
| Tests | `assert` (pytest) |
| Invariantes internas | `assert` (aceptable) |
| Seguridad/permisos | Comprobación explícita, **nunca** `assert` |

### Recursos
- `python -O` y `__debug__`.
- Pydantic validators.

---

## 8. PostgreSQL

### Qué es
Sistema de bases de datos **relacional** (SQL) con transacciones **ACID**, integridad referencial, índices avanzados y tipos ricos (`JSONB`, arrays, rangos, `uuid`, `timestamptz`). Es la opción "aburrida y sólida" para datos estructurados.

### Por qué en NEXO
El dominio es relacional por naturaleza: un caso tiene entidades; una relación conecta dos entidades; una fuente se asocia a datos. Además, PostgreSQL permite consultas de grafo con **CTEs recursivas** y búsqueda con **`JSONB`** y texto completo.

### Cómo se modela (resumen; detalle en `04-modelo-de-datos.md`)
```sql
CREATE TYPE entity_type AS ENUM
  ('person','organization','location','event','document','account','other');

CREATE TABLE entities (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  case_id      uuid NOT NULL REFERENCES cases(id) ON DELETE CASCADE,
  type         entity_type NOT NULL,
  name         text NOT NULL,
  description  text,
  attributes   jsonb NOT NULL DEFAULT '{}'::jsonb,
  source_id    uuid REFERENCES sources(id) ON DELETE SET NULL,
  created_at   timestamptz NOT NULL DEFAULT now(),
  updated_at   timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX idx_entities_case ON entities(case_id);
CREATE INDEX idx_entities_attrs ON entities USING gin(attributes);
```

### Consultas útiles
- Entidades de un caso: `WHERE case_id = $1`.
- Vecinos de un nodo:
```sql
SELECT e.* FROM entities e
JOIN relationships r ON e.id IN (r.source_entity_id, r.target_entity_id)
WHERE r.case_id = $1 AND $2 IN (r.source_entity_id, r.target_entity_id);
```
- Camino entre dos entidades (CTE recursiva): útil para "¿cómo se conectan A y B?".
- Búsqueda por nombre: índice `pg_trgm` + `ILIKE`/similitud.

### Ventajas frente a alternativas
| Opción | Cuándo |
|--------|--------|
| **PostgreSQL** | Datos estructurados + relaciones + JSONB + extensiones (pgvector). **Elegida.** |
| MongoDB | Documentos sin esquema claro (aquí el esquema sí importa). |
| Neo4j | Grafos nativos y consultas Cypher; sobredimensionado para este TFG. |
| SQLite | Prototipos; poco adecuado para concurrencia y pgvector. |

### Errores comunes
- Guardar todo en un `JSONB` gigante (pierdes integridad).
- No indexar claves foráneas usadas en filtros.
- No usar transacciones en operaciones de varios pasos.
- Fechas sin zona horaria (`timestamptz`, siempre).

### Recursos
- PostgreSQL docs — <https://www.postgresql.org/docs/>
- `pg_trgm`, CTEs recursivas, `JSONB`.

---

## 9. pgvector

### Qué es
Extensión de PostgreSQL que añade un tipo `vector` y operadores de distancia (coseno, L2, producto interno) con índices **HNSW** o **IVFFlat**. Permite hacer **búsqueda semántica** dentro de la propia base de datos.

### Por qué en NEXO
El RAG necesita recuperar los fragmentos de contexto más parecidos a una consulta. Con `pgvector` no hace falta un servicio extra (Pinecone, Weaviate, Qdrant): todo vive en PostgreSQL.

### Cómo se usa
```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE context_chunks (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  case_id    uuid NOT NULL REFERENCES cases(id) ON DELETE CASCADE,
  document_id uuid REFERENCES context_documents(id) ON DELETE CASCADE,
  content    text NOT NULL,
  embedding  vector(384) NOT NULL,       -- dimensión según modelo
  metadata   jsonb NOT NULL DEFAULT '{}'::jsonb,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX idx_chunks_embedding ON context_chunks
  USING hnsw (embedding vector_cosine_ops);
```

Búsqueda:
```sql
SELECT content, 1 - (embedding <=> $1) AS similarity
FROM context_chunks
WHERE case_id = $2
ORDER BY embedding <=> $1
LIMIT 5;
```

### Consejos
- La **dimensión** del vector debe coincidir con el modelo de embeddings (384 para `all-MiniLM-L6-v2`, 1536 para modelos de OpenAI).
- Normaliza si usas distancia coseno según el modelo.
- Filtra siempre por `case_id` para no mezclar contextos.
- Guarda también el texto original y metadatos (documento, página).

### Recursos
- pgvector — <https://github.com/pgvector/pgvector>

---

## 10. Redis (opcional)

### Qué es
Almacén **clave-valor en memoria**, muy rápido, con estructuras (strings, listas, sets, hashes) y TTL.

### Por qué (y cuándo) en NEXO
No es imprescindible. Aporta valor si necesitas:
- **Caché** de consultas costosas o resultados de RAG.
- **Rate limiting** (límite de intentos de login, de llamadas al LLM).
- **Colas** ligeras para tareas en segundo plano (generar PDF, calcular embeddings).
- **Tokens de refresco** o bloqueo de sesión.

**Recomendación:** empieza **sin Redis**. Añádelo en la fase de mejoras si el rendimiento o la seguridad lo justifican. Documenta la decisión.

### Cómo se usa (ejemplo rate limiting)
```python
import redis.asyncio as redis

r = redis.from_url("redis://redis:6379/0")

async def allow_request(key: str, limit: int = 10, window: int = 60) -> bool:
    current = await r.incr(key)
    if current == 1:
        await r.expire(key, window)
    return current <= limit
```

### Alternativas
Memcached (solo caché), RabbitMQ/Celery (colas más serias), o ninguna.

---

## 11. Docker y Docker Compose

### Qué es
- **Docker**: empaqueta una aplicación y sus dependencias en una **imagen**; al ejecutarla se crea un **contenedor** aislado.
- **Docker Compose**: define y ejecuta **varios contenedores** (frontend, backend, BD, Redis) como un conjunto, con redes y volúmenes.

### Por qué en NEXO
Reproducibilidad total: el tribunal (y tú en otro ordenador) puede levantar el proyecto con un comando. Evita el clásico "en mi máquina funciona".

### Servicios del proyecto
```yaml
services:
  db:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_DB: nexo
      POSTGRES_USER: nexo
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - db_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U nexo -d nexo"]
      interval: 5s
      timeout: 5s
      retries: 10

  backend:
    build: ./backend
    environment:
      DATABASE_URL: postgresql+asyncpg://nexo:${POSTGRES_PASSWORD}@db:5432/nexo
      JWT_SECRET: ${JWT_SECRET}
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "8000:8000"

  frontend:
    build: ./frontend
    environment:
      NEXT_PUBLIC_API_URL: http://localhost:8000
    depends_on:
      - backend
    ports:
      - "3000:3000"

volumes:
  db_data:
```

### Conceptos imprescindibles
- **Dockerfile multi-stage**: una etapa de build y otra de runtime (imágenes más pequeñas).
- **`.dockerignore`**: no copies `node_modules`, `.venv`, `.git`.
- **Volúmenes**: persistir la BD.
- **Redes**: los servicios se resuelven por nombre (`db`, `backend`).
- **Variables de entorno**: nunca secretos en la imagen; usa `.env` (no versionado).
- **Healthchecks**: esperar a que la BD esté lista.

### Errores comunes
- `depends_on` sin healthcheck (el backend arranca antes que la BD).
- Copiar `.env` dentro de la imagen.
- Reconstruir la imagen por cada cambio sin usar volúmenes de desarrollo.
- Ejecutar como root en producción.

### Recursos
- Docker docs — <https://docs.docker.com/>
- Docker Compose — <https://docs.docker.com/compose/>

---

## 12. Argon2 y JWT (seguridad)

### Argon2
Función de **hash de contraseñas** ganadora del Password Hashing Competition. La variante **Argon2id** es la recomendada. Es **memory-hard**: encarece los ataques con GPU.

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher(time_cost=3, memory_cost=65536, parallelism=4)

def hash_password(password: str) -> str:
    return ph.hash(password)

def verify_password(password: str, hashed: str) -> bool:
    try:
        return ph.verify(hashed, password)
    except VerifyMismatchError:
        return False
```

> Nunca guardes contraseñas en claro ni uses MD5/SHA1. Argon2 genera **salt** automáticamente y lo incluye en el hash.

### JWT
Token firmado con claims (`sub`, `exp`, `iat`). Permite autenticación **stateless**: el servidor valida la firma sin consultar sesión.

```python
from datetime import datetime, timedelta, timezone
from jose import jwt, JWTError

def create_access_token(subject: str, secret: str) -> str:
    now = datetime.now(timezone.utc)
    payload = {"sub": subject, "iat": now, "exp": now + timedelta(minutes=30)}
    return jwt.encode(payload, secret, algorithm="HS256")
```

- **Access token** corto (15–30 min).
- **Refresh token** más largo, revocable (BD/Redis).
- Guarda el token en **cookie `HttpOnly` + `Secure` + `SameSite`** (mejor) o en memoria; evita `localStorage` si puedes.
- En producción, **HTTPS** obligatorio.

### En FastAPI
`OAuth2PasswordBearer` + dependencia `get_current_user`. Documentado en `06-seguridad.md`.

### Errores comunes
- Firmar con una clave débil o versionada.
- Tokens sin expiración.
- Mensajes de error que revelan si el email existe.
- No limitar intentos de login.

### Recursos
- OWASP ASVS y Cheat Sheets.
- `argon2-cffi`, `python-jose` / `PyJWT`.

---

## 13. RAG (Retrieval-Augmented Generation)

### Qué es
Técnica que combina **recuperación de información** con **generación por LLM**:

1. Se trocea el contexto (documentos) en fragmentos.
2. Se convierten en **embeddings** (vectores) y se guardan.
3. Ante una consulta, se recuperan los fragmentos más similares.
4. Se pasan al LLM junto con la pregunta para que genere una respuesta **fundamentada**.

### Por qué en NEXO (opcional)
El criminólogo sube contexto (informes, notas, noticias). El sistema **sugiere relaciones** citando el contexto, en lugar de inventar. La decisión final es humana. **No es un requisito del MVP**: se implementa solo si el núcleo (modelo, grafo, timeline, PDF) está cerrado. Si no, queda documentado como trabajo futuro.

### Cómo se usa (resumen; detalle en `05-ia-rag-sugerencias.md`)
```text
Documentos → chunking → embeddings → pgvector
                                      │
Pregunta/contexto del caso → embedding → búsqueda top-k
                                      │
                    prompt (contexto + tarea) → LLM
                                      │
                    sugerencias con justificación y confianza
                                      │
                    revisión humana (aceptar/editar/rechazar)
```

### Piezas
| Pieza | Opciones |
|-------|----------|
| Embeddings | `sentence-transformers` (local), OpenAI, Cohere. |
| LLM | Ollama (local), OpenAI, Anthropic, Gemini. |
| Vector store | **pgvector** (elegido), Qdrant, Pinecone. |
| Orquestación | Código propio (recomendado para aprender) o LangChain/LlamaIndex. |

### Ética y privacidad
- Datos sensibles: prefiere **modelo local** (Ollama) o un proveedor con garantías.
- **Cita siempre** la fuente del fragmento.
- La IA **sugiere**, no afirma; muestra confianza y permite revisar.
- Registra las decisiones del usuario (aceptada/rechazada).

### Recursos
- Documentación de pgvector + sentence-transformers.
- Ollama — <https://ollama.com/>
- Guías de RAG (Anthropic, OpenAI).

---

## 14. Visualización de grafos

### Qué se necesita en NEXO
- Nodos (entidades) con tipo/color/icono.
- Aristas (relaciones) con **dirección** (flecha o doble flecha) e **intensidad** (grosor/color).
- Interacción: seleccionar, arrastrar, hacer zoom, editar, filtrar.
- Un layout legible (force-directed, jerárquico, circular).

### Opciones

| Librería | Ventaja | Inconveniente | ¿Recomendada? |
|----------|---------|---------------|----------------|
| **React Flow** (`@xyflow/react`) | React nativo, interactivo, editable, custom nodes/edges | Grafos muy grandes pueden sufrir | ✅ **Sí**, para edición y MVP |
| **Cytoscape.js** | Muy potente, layouts y algoritmos | API imperativa, integración manual con React | ✅ Alternativa para análisis |
| **D3.js** | Control total | Mucho código, curva alta | Solo si quieres aprender D3 |
| **vis-network** | Sencillo, force-directed | Menos "React", estilos limitados | Prototipos |
| **Sigma.js** | Rendimiento con miles de nodos | WebGL, más complejo | Escala grande |

### Ejemplo mínimo con React Flow
```tsx
"use client";
import ReactFlow, { Background, Controls, type Edge, type Node } from "@xyflow/react";
import "@xyflow/react/dist/style.css";

const nodes: Node[] = [
  { id: "1", position: { x: 0, y: 0 }, data: { label: "Ana" }, type: "default" },
  { id: "2", position: { x: 250, y: 120 }, data: { label: "Org. X" } },
];

const edges: Edge[] = [
  {
    id: "e1-2", source: "1", target: "2",
    label: "trabaja en", animated: false,
    style: { strokeWidth: 4 },          // intensidad
    markerEnd: { type: "arrowclosed" }, // dirección
  },
];

export function GraphView() {
  return (
    <div style={{ height: 600 }}>
      <ReactFlow nodes={nodes} edges={edges} fitView>
        <Background />
        <Controls />
      </ReactFlow>
    </div>
  );
}
```

### Cómo mapear el dominio
| Dato | Representación |
|------|----------------|
| Tipo de entidad | Color/forma del nodo. |
| Nombre | Etiqueta del nodo. |
| Dirección | `markerEnd` (unidireccional) o marcadores en ambos extremos (bidireccional). |
| Intensidad | `strokeWidth` (1→1px … 5→5px) y/o opacidad. |
| Tipo de relación | Etiqueta de la arista. |

### Consejos
- Con muchos nodos, agrupa o filtra antes de renderizar.
- Guarda posiciones si el usuario reorganiza el grafo (campo `position` en BD o `localStorage`).
- Ofrece un botón "recalcular layout".

---

## 15. Línea temporal (timeline)

### Necesidades
- Mostrar eventos ordenados por fecha.
- Zoom por día/mes/año.
- Seleccionar evento → ver detalle y fuente.
- Agrupar por entidad o tipo.

### Opciones

| Librería | Ventaja | Inconveniente |
|----------|---------|---------------|
| **vis-timeline** | Potente, zoom y rangos | DOM pesado, API antigua |
| **Recharts** | Reactivo y simple | No es un timeline nativo; hay que construirlo |
| **MUI X Charts** | Integración y estilos | Menos específico |
| **D3** | Control total | Más trabajo |
| **Custom** (lista + eje) | Ligero, control total | Menos "features" |

**Recomendación:** para el MVP, una **lista cronológica agrupada por fecha** con un eje visual simple (o `vis-timeline` si necesitas zoom). No sobre-ingenierices: el valor está en ver la secuencia y la fuente.

---

## 16. Exportación a PDF

### Opciones

| Enfoque | Ventaja | Inconveniente |
|---------|---------|---------------|
| **CSS `@media print` + imprimir** | Trivial, sin dependencias | Poco control, depende del navegador |
| **html2canvas + jsPDF** (cliente) | Captura el DOM | Calidad y fuentes variables |
| **react-pdf** (cliente) | Componentes PDF | Curva y maquetación manual |
| **WeasyPrint** (servidor) | HTML/CSS → PDF de calidad | Dependencias del sistema |
| **Playwright/Puppeteer** (servidor) | Renderiza la web real | Más pesado |
| **ReportLab** (servidor) | Control total | Verboso |

**Recomendación:** genera un **informe HTML** en el backend con Jinja2 y conviértelo con **WeasyPrint**; para el grafo, exporta la vista como **imagen** (`html-to-image` en el cliente) y insértala. Alternativa rápida para el MVP: **print CSS**.

### Contenido del informe
1. Portada (caso, autor, fecha).
2. Resumen ejecutivo.
3. Grafo (imagen).
4. Línea temporal.
5. Fichas de entidades y relaciones con **fuente y contexto**.
6. Anexo de fuentes.

---

## 17. Testing y calidad

### Backend
- **pytest** + **pytest-asyncio**.
- **httpx.AsyncClient** para probar la API.
- Base de datos de test: PostgreSQL en Docker (recomendado) o transacciones con rollback.
- Cobertura de auth, permisos, validación y CRUD.

```python
import pytest
from httpx import AsyncClient, ASGITransport
from app.main import app

@pytest.mark.asyncio
async def test_health():
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as client:
        res = await client.get("/health")
    assert res.status_code == 200
```

### Frontend
- **Vitest** + **React Testing Library** para componentes.
- **Playwright** para E2E (login → crear caso → crear relación → ver grafo → exportar).

### Calidad de código
- Python: **Ruff** (lint + format) y/o **Black**, **mypy** opcional.
- TS/JS: **ESLint** + **Prettier**.
- **pre-commit** para ejecutar todo antes de commitear.

### Recursos
- pytest, Vitest, Playwright, Ruff.

---

## 18. Git y CI

### Git
- Repositorio con ramas: `main` (estable) y `feat/*`, `fix/*`.
- Commits pequeños y descriptivos (**Conventional Commits**: `feat(api): ...`, `fix(ui): ...`).
- `.gitignore` para `node_modules`, `.venv`, `.env`, `__pycache__`, `dist`, `.next`.

### CI (GitHub Actions)
Pipeline mínimo:
1. Backend: instalar, lint, tests.
2. Frontend: instalar, lint, build, tests.
3. (Opcional) build de imágenes Docker.

```yaml
name: ci
on: [push, pull_request]
jobs:
  backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install -e ".[dev]"
        working-directory: backend
      - run: ruff check . && pytest
        working-directory: backend
  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: "22" }
      - run: npm ci && npm run lint && npm run build
        working-directory: frontend
```

---

## 19. Tabla de dependencias de referencia

> Ajusta a las versiones estables del momento de crear el proyecto.

### Backend (`pyproject.toml`)
| Paquete | Uso |
|---------|-----|
| `fastapi` | API |
| `uvicorn[standard]` | Servidor ASGI |
| `pydantic`, `pydantic-settings` | Validación y configuración |
| `sqlalchemy[asyncio]` | ORM async |
| `asyncpg` | Driver PostgreSQL async |
| `alembic` | Migraciones |
| `pgvector` | Tipo vector en SQLAlchemy |
| `argon2-cffi` | Hash de contraseñas |
| `python-jose[cryptography]` o `pyjwt` | JWT |
| `python-multipart` | Formularios/subidas |
| `sentence-transformers` | Embeddings locales |
| `httpx` | Cliente HTTP (LLM) |
| `jinja2` + `weasyprint` | Informe PDF |
| `pytest`, `pytest-asyncio`, `ruff` | Desarrollo |

### Frontend (`package.json`)
| Paquete | Uso |
|---------|-----|
| `next`, `react`, `react-dom` | Framework y UI |
| `typescript` | Tipado |
| `@tanstack/react-query` | Datos del servidor |
| `@xyflow/react` | Grafo |
| `zod` | Validación de formularios |
| `react-hook-form` | Formularios |
| `tailwindcss` (o CSS Modules) | Estilos |
| `html-to-image` | Exportar grafo a imagen |
| `vitest`, `@testing-library/react`, `playwright` | Tests |
| `eslint`, `prettier` | Calidad |

---

## 20. Criterios para elegir (y no sobre-ingeniería)

1. **¿Resuelve el problema con el mínimo coste?** Si `print CSS` basta para el PDF, no montes un servicio de renderizado.
2. **¿Lo entiendes y lo puedes mantener tú solo?** Es un TFG: prioriza claridad sobre "lo último".
3. **¿Añade una dependencia que puedes justificar en la memoria?** Cada tecnología debe tener un "por qué".
4. **¿Es reversible?** Empieza simple; si necesitas Redis o un vector DB dedicado, añádelo después.
5. **¿Cabe en el planning?** Una tecnología nueva = tiempo de aprendizaje. Mide el riesgo.

**Decisiones ya tomadas y su justificación**

| Decisión | Motivo |
|----------|--------|
| FastAPI (no Django) | Async nativo, OpenAPI, ideal para IA. |
| PostgreSQL + pgvector (no Neo4j) | Un solo motor para relacional + vectores; menos infraestructura. |
| Next.js (o Vite) + React | Ecosistema y velocidad de UI. |
| React Flow | Edición de grafos en React sin reinventing the wheel. |
| RAG con revisión humana | Ética y control del criminólogo. |
| Docker Compose | Reproducibilidad y defensa del TFG. |
