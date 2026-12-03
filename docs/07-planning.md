# Planning por fases (3 dic 2026 → 15 feb 2027)

> Plan realista para un TFG individual. Asume **~20–30 h/semana** (~240 h totales), con margen para imprevistos. Si tu disponibilidad es menor, recorta por la cola (ver §6), nunca el MVP.

## 1. Supuestos

| Supuesto | Valor |
|----------|-------|
| Inicio | Jueves **3 de diciembre de 2026** |
| Entrega | Lunes **15 de febrero de 2027** |
| Duración | **75 días** (~10,5 semanas) |
| Dedicación | 20–30 h/semana (~240 h) |
| Festivos | 24–25 dic, 31 dic–1 ene, 6 ene (carga reducida) |
| Equipo | 1 persona (tú) |
| Alcance | MoSCoW congelado en [01](01-vision-alcance-requisitos.md) |

## 2. Vista general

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

| Fase | Fechas | Días | Horas est. | Entregable principal |
|------|--------|------|-----------|----------------------|
| **F0** Fundamentos | 3–13 dic | 11 | 14 h | Repo + Docker + modelo en papel |
| **F1** Backend core | 14 dic–3 ene | 21 | 55 h | API auth + CRUD + migraciones |
| **F2** Frontend base | 4–17 ene | 14 | 45 h | UI para crear caso/entidades/relaciones |
| **F3** Grafo | 18–28 ene | 11 | 35 h | Grafo interactivo |
| **F4** Timeline + procedencia | 29 ene–4 feb | 7 | 20 h | Línea temporal y trazabilidad |
| **F5** Caso ficticio + PDF (+ RAG) | 5–11 feb | 7 | 45 h | Caso documentado, informe PDF y sugerencias si da tiempo |
| **F6** Cierre, memoria y entrega | 12–15 feb | 4 | 25 h | Memoria integrada, tests y demo |
| **Total** | | **75** | **~239 h** | |

## 3. Hitos (milestones)

| Hito | Fecha | Criterio de consecución |
|------|-------|------------------------|
| **M0** | 13 dic | `docker compose up` levanta frontend, backend y BD; `/health` responde; modelo de datos aprobado. |
| **M1** | 3 ene | Registro/login funcionan; CRUD de casos, entidades, relaciones y fuentes; tests verdes. |
| **M2** | 17 ene | Desde la UI se crea un caso con entidades y relaciones y se ve en tablas. |
| **M3** | 28 ene | El caso se visualiza como grafo con dirección e intensidad. |
| **M4** | 4 feb | Línea temporal y panel de fuente/contexto funcionando. |
| **M5** | 11 feb | Caso ficticio representado y documentado + exportación PDF (+ RAG opcional). |
| **M6** | 15 feb | Memoria integrada, todo verde y demo ensayada. |

> **Si fallas un hito, no arrastres la deuda al siguiente sin decidir qué recortas.** Revisa §6 el mismo día.

---

## 4. Fases detalladas

### Fase 0 · Fundamentos y esqueleto (3–13 dic · 14 h)

**Objetivo:** tener el "walking skeleton" y las decisiones cerradas.

**Tareas**
- [ ] Congelar alcance (MoSCoW) y leer `docs/01`–`docs/04`.
- [ ] Crear repositorio, `.gitignore`, `.env.example`, `README`.
- [ ] `docker-compose.yml` con `db` (pgvector), `backend`, `frontend`.
- [ ] Backend "hola mundo" + `/health` + docs en `/docs`.
- [ ] Frontend "hola mundo" que llama a `/health`.
- [ ] Configurar Ruff/ESLint/Prettier y pre-commit.
- [ ] Dibujar el **modelo de datos** (ER) y validarlo.
- [ ] Wireframes rápidos: login, lista de casos, detalle, grafo, timeline.
- [ ] Plan de estudio personal (ver `docs/08`).

**Entregable:** repo reproducible con los tres servicios y el modelo aprobado.

**Definition of Done**
- `docker compose up --build` funciona en una máquina limpia.
- `/health` devuelve 200 y el frontend lo muestra.
- El modelo ER está en `docs/04` y no tiene dudas abiertas.

**Riesgo:** perder días configurando Docker. **Timebox:** 2 días; si falla, usa SQLite local temporalmente y sigue.

---

### Fase 1 · Backend: modelo, auth y CRUD (14 dic–3 ene · 55 h)

**Objetivo:** API completa y segura del dominio.

**Tareas**
- [ ] SQLAlchemy async + `asyncpg` + Alembic.
- [ ] Migración inicial: `users`, `cases`, `sources`, `entities`, `relationships`, `entity_sources`, `relationship_sources`, `events`.
- [ ] Argon2id + JWT (registro, login, refresh, logout).
- [ ] `get_current_user` y comprobación de propiedad (IDOR).
- [ ] CRUD de casos.
- [ ] CRUD de entidades (tipo, atributos JSONB).
- [ ] CRUD de relaciones con validaciones: 1–5, sin autorrelación, mismo caso.
- [ ] CRUD de fuentes + asociaciones N:M.
- [ ] CRUD de eventos (timeline).
- [ ] Seed de un caso demo.
- [ ] Tests: auth, permisos, validaciones, CRUD.
- [ ] Revisar Swagger y `response_model`.

**Entregable:** API usable y documentada, con tests.

**DoD**
- `pytest` verde.
- Un usuario no puede ver ni modificar recursos de otro (test explícito).
- Swagger permite el flujo completo de auth + CRUD.

**Consejo:** haz primero **auth** y **casos**; luego entidades/relaciones. No empieces por el RAG.

---

### Fase 2 · Frontend base + CRUD (4–17 ene · 45 h)

**Objetivo:** poder construir un caso desde la interfaz.

**Tareas**
- [ ] Cliente API tipado + TanStack Query.
- [ ] Pantallas de registro y login.
- [ ] Layout protegido, navegación y cierre de sesión.
- [ ] Lista/crear/abrir caso.
- [ ] Lista/crear/editar/borrar entidades (React Hook Form + Zod).
- [ ] Lista/crear/editar relaciones (tipo, dirección, intensidad).
- [ ] Fuentes + asociación a entidades/relaciones.
- [ ] Estados de carga, error y vacío.
- [ ] Feedback al usuario (toasts/errores de validación).

**Entregable:** flujo completo caso → entidades → relaciones → fuentes.

**DoD**
- Se puede crear un caso con 5 entidades y 4 relaciones desde la UI.
- Los errores de la API se muestran de forma comprensible.
- Nada de `any` en el dominio.

**Consejo:** no diseñes un design system propio. Usa Tailwind/shadcn y componentes simples.

---

### Fase 3 · Grafo interactivo (18–28 ene · 35 h)

**Objetivo:** comprender la red de un vistazo.

**Tareas**
- [ ] Endpoint `GET /cases/{id}/graph` (nodos + aristas).
- [ ] Integrar React Flow.
- [ ] Mapear tipo → color/forma; intensidad → grosor; dirección → flecha(s).
- [ ] Layout automático y `fitView`.
- [ ] Selección de nodo/arista → panel de detalle.
- [ ] Filtros por tipo y búsqueda por nombre.
- [ ] (Opcional) crear/editar relación desde el grafo.
- [ ] (Opcional) guardar posiciones.
- [ ] Probar con 100–200 nodos.

**Entregable:** grafo navegable y legible.

**DoD**
- Se distinguen tipos, direcciones e intensidades.
- El grafo no bloquea la UI con 200 nodos.
- El panel de detalle muestra fuente y contexto.

**Consejo:** si React Flow se atasca, limita nodos visibles y filtra por defecto.

---

### Fase 4 · Timeline + procedencia (29 ene–4 feb · 20 h)

**Objetivo:** ver la evolución y justificar cada dato.

**Tareas**
- [ ] Endpoint `GET /cases/{id}/timeline` ordenado.
- [ ] Vista cronológica (lista agrupada + eje visual).
- [ ] Crear/editar eventos (fecha, título, entidad/relación, fuente).
- [ ] Panel de fuente/contexto reutilizable.
- [ ] Enlaces desde entidad/relación/evento a su fuente.
- [ ] Filtros por fecha y tipo.

**Entregable:** línea temporal funcional y trazabilidad visible.

**DoD**
- Un evento muestra cuándo ocurrió y de qué fuente sale.
- Se distingue `occurred_at` de `created_at`.

---

### Fase 5 · Caso ficticio + PDF (+ RAG opcional) (5–11 feb · 45 h)

**Objetivo:** demostrar el modelo con un caso realista y entregar un informe descargable.

**Tareas**
- [ ] Diseñar el **caso ficticio**: 10–15 entidades, 12–20 relaciones, 4–6 fuentes, 5–8 eventos.
- [ ] Cargar el caso en el prototipo (seed reproducible).
- [ ] Representarlo en **grafo** y **línea temporal**.
- [ ] Analizarlo: nodos centrales, intermediarios, evolución y límites.
- [ ] Redactar el capítulo de aplicación al caso ficticio.
- [ ] Generación de PDF (empezar por **print CSS**; luego WeasyPrint).
- [ ] Exportar grafo a imagen para el informe.
- [ ] *(Opcional)* Subida de documentos de contexto (TXT/PDF) + extracción de texto.
- [ ] *(Opcional)* Chunking + embeddings + `context_chunks` con pgvector.
- [ ] *(Opcional)* Búsqueda semántica filtrada por caso.
- [ ] *(Opcional)* Cliente LLM (Ollama) + prompt + validación Pydantic.
- [ ] *(Opcional)* Endpoint de sugerencias + persistencia + UI aceptar/editar/rechazar.
- [ ] Modo `none`/fallback sin LLM.

**Entregable:** caso ficticio documentado + informe PDF (+ sugerencias RAG si da tiempo).

**DoD**
- El caso ficticio se carga desde cero y se ve en grafo y timeline.
- El análisis distingue hechos, interpretaciones e hipótesis y declara límites.
- El PDF incluye portada, grafo, timeline y fichas con fuentes.
- Sin LLM, la app sigue funcionando.

**Consejo:** el PDF más simple que funcione (print CSS) ya cumple; mejóralo solo si sobra tiempo. El caso ficticio vale más para la nota que un RAG a medias.

---

### Fase 6 · Cierre, memoria y entrega (12–15 feb · 25 h)

**Objetivo:** entregar algo que funcione, se defienda y esté bien escrito.

**Tareas**
- [ ] Tests E2E del flujo principal (Playwright).
- [ ] Revisión de seguridad (IDOR, rate limit, cabeceras, secretos).
- [ ] Seed final y datos del caso ficticio.
- [ ] Redactar **discusión y conclusiones**.
- [ ] Integrar todos los capítulos de la memoria (estructura del `.docx`).
- [ ] Revisar referencias (APA 7) y anexos.
- [ ] Manual de usuario breve.
- [ ] Guion de demo (5–10 min) con el caso ficticio y ensayo.
- [ ] Probar `docker compose` desde cero.
- [ ] Backup del repositorio y de la BD.
- [ ] Checklist de entrega (`docs/08`).

**DoD**
- `docker compose up --build` en limpio + flujo demo completo.
- Memoria y código entregados.
- Demo ensayada al menos una vez cronometrada.

---

## 5. Calendario semanal y redacción de la memoria

| Semana | Fechas | Foco | Notas |
|--------|--------|------|-------|
| 1 | 3–6 dic | F0 arranque | Repo, Docker, decisiones. |
| 2 | 7–13 dic | F0 cierre | Modelo ER + esqueleto. **M0** |
| 3 | 14–20 dic | F1 modelo + auth | Migraciones, Argon2, JWT. |
| 4 | 21–27 dic | F1 CRUD | Navidad: carga reducida. |
| 5 | 28 dic–3 ene | F1 cierre + tests | Año Nuevo: carga reducida. **M1** |
| 6 | 4–10 ene | F2 auth UI + casos | Login, layout, casos. |
| 7 | 11–17 ene | F2 entidades + relaciones | Formularios y tablas. **M2** |
| 8 | 18–24 ene | F3 grafo | React Flow, estilos. |
| 9 | 25–31 ene | F3 cierre + F4 inicio | Filtros, panel detalle. **M3** |
| 10 | 1–7 feb | F4 + F5 inicio | Timeline, diseño del caso ficticio. **M4** |
| 11 | 8–14 feb | F5 cierre + F6 | Caso, PDF, RAG opcional, tests. **M5** |
| 12 | 15 feb | Entrega | Memoria integrada + demo. **M6** |

### 5.1 Redacción de la memoria en paralelo

No dejes la memoria para el final. Cada fase del código alimenta un capítulo:

| Semana | Capítulo a redactar | Apóyate en |
|--------|---------------------|------------|
| 1–2 | Introducción y resumen | `docs/00`, `docs/01` |
| 2–4 | Estado de la cuestión (OSINT, retos, link analysis) | `docs/09` §3.1–3.4 |
| 4–5 | Herramientas y marco ético/legal | `docs/09` §3.5–3.6 |
| 5–6 | Metodología y propuesta de modelo | `docs/09` §4, `docs/04` |
| 7–9 | Desarrollo del prototipo | `docs/03`, `docs/05`, `docs/06` |
| 10–11 | Aplicación al caso ficticio | `docs/09` §5 + capturas reales |
| 11–12 | Discusión y conclusiones | Resultados y límites |
| 12 | Revisión, referencias y anexos | Zotero + checklist de `docs/08` |

> Regla: al cerrar cada fase, escribe 1–2 páginas con qué se hizo, qué problemas surgieron, qué decisiones se tomaron y qué queda pendiente. Eso se convierte directamente en el capítulo de desarrollo.

## 6. Plan de contingencia (qué recortar y en qué orden)

Si vas retrasado, **recorta por la cola**, nunca el núcleo:

**Orden de recorte (de primero a último)**

1. `Could`: Redis, layouts múltiples, modo oscuro, importación CSV.
2. RAG completo (dejarlo como extensión o línea futura).
3. Métricas del grafo y audit log.
4. Filtros avanzados del grafo (deja búsqueda simple).
5. Edición de relaciones desde el grafo (hazlo desde formulario).
6. Timeline con zoom (deja lista cronológica con eje simple).
7. PDF con WeasyPrint (deja print CSS).

**Nunca recortes**

- Autenticación y permisos.
- CRUD de casos, entidades, relaciones, fuentes.
- Dirección e intensidad.
- Grafo básico.
- Timeline básico.
- Procedencia (fuente/contexto).
- Caso ficticio documentado.
- Memoria.
- Exportación PDF (aunque sea print CSS).
- Docker reproducible.

**Disparadores de decisión**

| Fecha | Si… | Entonces… |
|-------|-----|-----------|
| 17 ene | No hay CRUD UI completo | Congela features y termina el flujo mínimo; elimina filtros avanzados. |
| 28 ene | El grafo no funciona | Usa una visualización simple (lista de vecinos + SVG básico) y sigue. |
| 4 feb | Faltan timeline o procedencia | Timeline como lista simple; procedencia en panel de detalle. |
| 8 feb | RAG no arranca | Activa modo `none`, deja el RAG como trabajo futuro y prioriza caso ficticio + PDF + tests. |
| 12 feb | Falta memoria | Congela código, escribe memoria y prepara demo. **La memoria es obligatoria.** |

## 7. Ritual semanal (recomendado)

- **Lunes (30 min):** revisar hitos, elegir 3 objetivos de la semana, actualizar tablero.
- **Cada día (5 min):** anotar qué hiciste y qué bloquea.
- **Viernes (30 min):** demo interna de lo hecho, tests, commit de cierre, ajustar plan.
- **Domingo:** descanso o estudio ligero (no código nuevo).

## 8. Definition of Done (por funcionalidad)

Una funcionalidad está "hecha" cuando:

- [ ] Cumple su criterio de aceptación.
- [ ] Tiene test (unitario o E2E) del camino feliz y de un error.
- [ ] Pasa lint y build.
- [ ] Funciona en `docker compose` desde limpio.
- [ ] La UI cubre carga, error y vacío.
- [ ] Está documentada (README/memoria).
- [ ] Está commiteada en `main`.
- [ ] No introduce secretos ni `console.log`/`print` de depuración.

## 9. Seguimiento

- **Tablero Kanban:** `Backlog → Doing → Review → Done`.
- **Un WIP limit:** máximo 1–2 tareas en `Doing`.
- **Burn-down simple:** tareas del MVP cerradas / total.
- **Registro de decisiones:** cada cambio de alcance, con fecha y motivo (útil para la memoria).

## 10. Entregables del TFG

| Entregable | Cuándo | Estado |
|-----------|--------|--------|
| Código en repositorio | 15 feb | |
| Memoria (PDF) con la estructura del `.docx` | 15 feb | |
| Caso ficticio documentado (capítulo + seed) | 15 feb | |
| Manual de usuario | 15 feb | |
| Manual técnico (esta documentación) | 15 feb | |
| Presentación | 15 feb | |
| Demo funcional | 15 feb | |
| Seed de datos | 15 feb | |

## 11. Checklist final (15 feb)

- [ ] `docker compose up --build` en máquina limpia.
- [ ] Flujo demo completo sin errores.
- [ ] Tests verdes (backend + E2E).
- [ ] Sin secretos en el repo.
- [ ] Memoria revisada y exportada.
- [ ] Caso ficticio cargado y documentado.
- [ ] Presentación y demo ensayadas.
- [ ] Backup del repositorio y de la BD.
- [ ] Enlaces de la documentación correctos.
- [ ] Entrega subida antes de la hora límite.
