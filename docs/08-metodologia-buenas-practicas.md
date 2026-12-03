# Metodología y buenas prácticas

## 1. Flujo de trabajo con Git

### Ramas

| Rama | Uso |
|------|-----|
| `main` | Siempre estable y desplegable. |
| `feat/*` | Nueva funcionalidad (`feat/graph-view`). |
| `fix/*` | Corrección (`fix/login-redirect`). |
| `docs/*` | Documentación. |

Se puede trabajar en `main` con commits pequeños, pero **usa ramas para features grandes**. Te obliga a pensar en PRs y deja historial limpio.

### Commits (Conventional Commits)

```text
feat(api): add relationship CRUD with intensity validation
fix(ui): keep graph selection after refetch
docs(planning): update phase 3 dates
refactor(backend): extract ownership check
test(auth): cover refresh rotation
chore(docker): add healthcheck to db service
```

- Un commit = un cambio coherente.
- **Commit por cada cosa que funcione**

### `.gitignore` mínimo

```gitignore
# Python
__pycache__/
*.pyc
.venv/
.pytest_cache/
.ruff_cache/
.coverage
htmlcov/

# Node
node_modules/
.next/
dist/
coverage/

# Entorno
.env
.env.local
*.local

# Datos
*.sqlite
pg_data/
backups/

# Editores
.vscode/
.idea/
.DS_Store
```

## 2. Calidad de código

### Backend (Python)

- **Ruff** para lint + format (rápido, reemplaza Black/isort/Flake8).
- **mypy** opcional pero recomendable en servicios críticos.
- **pre-commit** para ejecutar antes de cada commit.

```toml
# pyproject.toml
[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "ASYNC"]
ignore = ["E501"]

[tool.mypy]
python_version = "3.12"
strict = true
```

Comandos:
```bash
ruff check . && ruff format --check .
pytest -q
pre-commit run --all-files
```

### Frontend (TS/React)

- **ESLint** + **Prettier**.
- **TypeScript strict**.
- Nombres claros, componentes pequeños, sin lógica de negocio en la UI.

```bash
npm run lint
npm run typecheck
npm run build
npm test
```

### Reglas de estilo

- Funciones cortas (una responsabilidad).
- Nombres en el idioma del dominio (`entity`, `relationship`, `intensity`), no genéricos (`data`, `item`).
- Comentarios solo para el **por qué**, no el **qué**.
- Sin código muerto ni `TODO` sin dueño/fecha.

## 3. Estrategia de tests (pirámide pragmática)

```text
        ▲  E2E (Playwright)        pocos, flujo crítico
       ╱ ╲
      ╱   ╲  Integración (API+BD)   algunos, endpoints clave
     ╱─────╲
    ╱       ╲ Unitarios (servicios)  muchos, reglas de negocio
   ╱─────────╲
```

### Qué probar sí o sí

1. **Auth:** registro, login, token inválido, refresh, logout.
2. **Permisos:** usuario A no accede a recursos de B (IDOR).
3. **Validaciones:** intensidad 1–5, sin autorrelación, entidades del mismo caso.
4. **Flujo E2E:** login → caso → entidades → relación → grafo → PDF.
5. **RAG:** modo sin LLM no rompe.

### Backend

```bash
pytest -q
pytest -q --cov=app --cov-report=term-missing
```

### Frontend

```bash
npm test            # Vitest
npx playwright test # E2E
```

## 4. Documentación

- **README raíz:** visión general (panorámica).
- **`docs/`:** documentación técnica (esta carpeta).
- **Swagger (`/docs`):** contrato de la API.
- **Memoria:** escribir en paralelo. La estructura y el reparto de páginas están en [`09-memoria-y-marco-teorico.md`](09-memoria-y-marco-teorico.md).
- **Decisiones (ADR):** por qué elegiste X, con fecha.
- **Referencias:** gestor bibliográfico (**Zotero** recomendado) y estilo **APA 7**. Empieza a meter referencias desde el primer día.

### 4.1 Correspondencia fase → capítulo

| Fase | Capítulo de la memoria |
|------|------------------------|
| F0–F1 | Metodología + propuesta de modelo |
| F2–F4 | Desarrollo del prototipo |
| F5 | Aplicación al caso ficticio |
| F6 | Discusión y conclusiones |

## 5. Plan de estudio (qué aprender y cuándo)

| Semana | Estudio (2–4 h) | Recurso |
|--------|-----------------|---------|
| 1–2 | FastAPI + Pydantic + async basics | Docs oficiales, tutorial |
| 2–3 | SQLAlchemy async + Alembic | Docs SQLAlchemy 2.0 |
| 3–4 | JWT + Argon2 + seguridad | OWASP Cheat Sheets |
| 4–6 | React + Next App Router + TanStack Query | react.dev, nextjs.org |
| 6–7 | Tailwind/estilos + formularios (RHF + Zod) | Docs |
| 7–8 | React Flow | Ejemplos oficiales |
| 8–9 | PostgreSQL + pgvector + embeddings | pgvector README |
| 9–10 | RAG + prompting + Ollama | Guías de RAG |
| 10–11 | PDF (print CSS / WeasyPrint) + tests E2E | Docs Playwright |

## 6. Rutina diaria/semanal

### Día típico (3–5 h)

1. **10 min:** revisar tablero y elegir 1 tarea.
2. **Bloque 1 (90 min):** implementar.
3. **Descanso (15 min).**
4. **Bloque 2 (90 min):** tests + ajustes.
5. **15 min:** commit, actualizar tablero, anotar bloqueos.

### Semana típica

- **Lunes:** planificación (30 min).
- **Martes–jueves:** implementación profunda.
- **Viernes:** tests, demo interna, cierre de semana.
- **Fin de semana:** descanso o estudio ligero.

## 7. Recursos

### Documentación oficial (prioridad)

| Tema | Enlace |
|------|--------|
| FastAPI | <https://fastapi.tiangolo.com/> |
| Pydantic | <https://docs.pydantic.dev/> |
| SQLAlchemy 2.0 | <https://docs.sqlalchemy.org/> |
| Alembic | <https://alembic.sqlalchemy.org/> |
| PostgreSQL | <https://www.postgresql.org/docs/> |
| pgvector | <https://github.com/pgvector/pgvector> |
| React | <https://react.dev/> |
| Next.js | <https://nextjs.org/docs> |
| React Flow | <https://reactflow.dev/> |
| TanStack Query | <https://tanstack.com/query> |
| Tailwind | <https://tailwindcss.com/docs> |
| Docker Compose | <https://docs.docker.com/compose/> |
| Playwright | <https://playwright.dev/> |
| Ollama | <https://ollama.com/> |

### Seguridad

- OWASP Top 10 — <https://owasp.org/Top10/>
- OWASP Cheat Sheet Series — <https://cheatsheetseries.owasp.org/>

### Criminología / OSINT

- Documentación y guías de OSINT ético y fuentes abiertas.
- Legislación aplicable (GDPR/LOPDGDD) y principios de minimización.
- Bibliografía sobre análisis de redes (social network analysis).

## 8. Entregables y checklist de TFG

### Antes de la entrega

- [ ] Memoria completa (introducción, estado del arte, objetivos, metodología, desarrollo, resultados, conclusiones, bibliografía).
- [ ] Manual de usuario.
- [ ] Manual técnico (esta documentación).
- [ ] Código en repositorio con README claro.
- [ ] `docker compose up --build` funciona en limpio.
- [ ] Seed de datos del caso ficticio.
- [ ] Tests verdes.
- [ ] Presentación (10–15 diapositivas).
- [ ] Demo ensayada (5–10 min).
- [ ] Backup del repositorio y de la BD.

### Estructura de la memoria

1. Resumen / Abstract.
2. Introducción.
3. Estado de la cuestión y marco teórico (OSINT, investigación criminal, retos, análisis de vínculos, herramientas, ética/legal).
4. Metodología.
5. Propuesta de modelo de estructuración y representación.
6. Desarrollo del prototipo.
7. Aplicación del prototipo a un caso ficticio.
8. Discusión.
9. Conclusiones.
10. Referencias (APA 7).
11. Anexos.

> El reparto de páginas y el contenido de cada sección están detallados en [`09-memoria-y-marco-teorico.md`](09-memoria-y-marco-teorico.md).
