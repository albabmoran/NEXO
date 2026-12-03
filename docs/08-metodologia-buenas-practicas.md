# Metodología y buenas prácticas

> Cómo trabajar día a día para llegar al 15 de febrero sin caos: Git, calidad, tests, estudio y entrega.

## 1. Flujo de trabajo con Git

### Ramas

| Rama | Uso |
|------|-----|
| `main` | Siempre estable y desplegable. |
| `feat/*` | Nueva funcionalidad (`feat/graph-view`). |
| `fix/*` | Corrección (`fix/login-redirect`). |
| `docs/*` | Documentación. |

Para un TFG individual puedes trabajar en `main` con commits pequeños, pero **usa ramas para features grandes**. Te obliga a pensar en PRs (aunque seas tú) y deja historial limpio.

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
- Mensaje en imperativo, en inglés o español (elige uno).
- **Commitea al terminar algo que funciona**, no al final del día.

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

### Regla de oro

> Si no está en Git, no existe. Haz `push` **a diario**.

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

> No persigas el 100 %. Persigue que **lo crítico** esté cubierto y que puedas refactorizar sin miedo.

## 4. Documentación

- **README raíz:** visión general (panorámica).
- **`docs/`:** documentación técnica (esta carpeta).
- **Swagger (`/docs`):** contrato de la API.
- **Memoria:** se escribe **en paralelo**, una sección por fase. La estructura y el reparto de páginas están en [`09-memoria-y-marco-teorico.md`](09-memoria-y-marco-teorico.md).
- **Decisiones (ADR):** por qué elegiste X, con fecha.
- **Referencias:** gestor bibliográfico (**Zotero** recomendado) y estilo **APA 7**. Empieza a meter referencias desde el primer día.

Consejo: al terminar cada fase, escribe 1–2 párrafos en la memoria con:
- Qué se hizo.
- Qué problemas surgieron.
- Qué decisiones se tomaron.
- Qué queda pendiente.

Eso te ahorra semanas al final.

### 4.1 Correspondencia fase → capítulo

| Fase | Capítulo de la memoria |
|------|------------------------|
| F0–F1 | Metodología + propuesta de modelo |
| F2–F4 | Desarrollo del prototipo |
| F5 | Aplicación al caso ficticio |
| F6 | Discusión y conclusiones |

> No redactes la memoria como un diario: redacta por capítulos y ve rellenándolos. El código y la memoria deben contar la misma historia.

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

**Regla:** estudia **lo justo para la fase actual**, no todo de golpe. Aprender sobre la marcha es parte del TFG; documenta lo aprendido.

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

## 7. Gestión del tiempo y del alcance

- **Timebox** por tarea: si supera el doble de lo estimado, para y replantea.
- **Regla del 80 %:** una feature al 80 % bien hecha vale más que tres al 40 %.
- **Di no a nuevas ideas** durante el MVP: apúntalas en `backlog.md`.
- **Protege el sueño:** un TFG no se saca con noches sin dormir; se saca con constancia.
- **Si te bloqueas > 2 h:** pide ayuda, busca otra fuente o cambia de tarea.

## 8. Recursos recomendados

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

### Criminología / OSINT (para la memoria)

- Documentación y guías de OSINT ético y fuentes abiertas.
- Legislación aplicable (GDPR/LOPDGDD) y principios de minimización.
- Bibliografía sobre análisis de redes (social network analysis).

> Cita siempre las fuentes en la memoria. Un TFG se sostiene en referencias.

## 9. Entregables y checklist de TFG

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

### Estructura de la memoria (según el `.docx`)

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

## 10. Cómo pedir ayuda (a tu tutor o a un agente)

Un buen mensaje incluye:

- **Contexto:** qué intentas y por qué.
- **Qué esperabas** y **qué ocurre**.
- **Comandos/errores exactos** (texto, no captura borrosa).
- **Qué has probado**.
- **Fragmento mínimo** de código relevante.

Ejemplo:
```text
Contexto: FastAPI + SQLAlchemy async, PostgreSQL en Docker.
Esperaba: que POST /cases/{id}/entities cree una entidad.
Ocurre: 500 con "MissingGreenlet".
Probado: revisar la sesión y el commit.
Código:
  ...
```

## 11. Anti-patrones a evitar

| Anti-patrón | Por qué duele |
|-------------|---------------|
| "Ya lo arreglaré al final" | La deuda se acumula y explota en la entrega. |
| Reescribir todo a mitad | Pierdes tiempo y motivación. |
| Copiar código sin entender | No lo puedes defender ni mantener. |
| Sobre-ingeniería (microservicios, k8s) | No aporta nota y consume semanas. |
| Ignorar los tests | Cada cambio rompe algo distinto. |
| Documentar al final | No te acordarás de las decisiones. |
| Trabajar sin commitear | Un error borra días de trabajo. |
| Compararte con proyectos enormes | Tu TFG es acotado; hazlo bien, no grande. |

## 12. Mentalidad

- **Hecho > perfecto.** Un MVP sólido y bien documentado puntúa más que una idea ambiciosa a medias.
- **Documenta el camino**, no solo el resultado: los problemas y decisiones son parte del TFG.
- **Cuida la demo:** es lo que el tribunal recuerda.
- **Descansa:** la constancia gana a los atracones.
