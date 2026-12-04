# Resumen del proyecto (versión corta)

> Documento de una página para entender **qué se quiere desarrollar** sin leer el resto de la documentación.

## Datos académicos

- **Autora:** Alba Ben-Amed Morán
- **Director:** Francisco José López Rodríguez
- **Título:** *Fuentes abiertas aplicadas a la investigación criminológica: diseño y desarrollo de un prototipo para la estructuración y análisis de información OSINT*
- **Facultad:** Comillas, Facultad de Ciencias Humanas y Sociales · Madrid · curso 2026/2027
- **Entrega:** 12 de marzo de 2027

## En una frase

**NEXO** es un prototipo web que ayuda al criminólogo a **estructurar, consultar, explorar y visualizar** información obtenida de fuentes abiertas (OSINT), modelando **entidades, relaciones, dirección e intensidad**, con **grafo interactivo**, **línea temporal**, **trazabilidad de fuentes** y **exportación a PDF**.

## El problema

El criminólogo que trabaja con OSINT acumula información dispersa (personas, empresas, teléfonos, lugares, documentos, fechas, enlaces). Las herramientas habituales **no muestran relaciones**, **pierden la procedencia** y **no permiten analizar la evolución temporal**. El análisis se vuelve lento, difícil de justificar y propenso a perder contexto.

## La propuesta

Una herramienta centrada en el **análisis**, no en la búsqueda:

- **Modelo de datos claro:** entidades, relaciones, dirección e intensidad.
- **Grafo interactivo** para ver la red de conexiones.
- **Línea temporal** para ver la evolución de los hechos.
- **Procedencia** siempre visible: de dónde sale cada dato y en qué contexto.
- **Sugerencias con IA (RAG), opcionales:** el sistema propone relaciones a partir del contexto subido, pero **el criminólogo acepta, edita o rechaza**. La IA nunca decide ni infiere vínculos ocultos.
- **Informe PDF** descargable con el análisis.
- **Caso ficticio** de validación que demuestra el modelo en la memoria.

## Pregunta de investigación

> ¿Cómo estructurar y representar la información procedente de fuentes abiertas para apoyar el análisis criminológico mediante un prototipo que integre entidades, relaciones, fuentes y dimensión temporal?

## Metodología

1. Revisión bibliográfica (OSINT, análisis de vínculos, ética/legal).
2. Comparación de herramientas (Maltego, SpiderFoot, Linkurious).
3. Diseño del modelo de información.
4. Desarrollo del prototipo.
5. Aplicación a un **caso ficticio**.
6. Discusión y conclusiones.

## Usuario principal

Criminólogo/a o analista que ya ha recopilado datos de fuentes abiertas y necesita **organizarlos y extraer valor analítico**. Como usuario secundario, un investigador o docente que quiera revisar un caso.

## Funcionalidades clave (MVP)

1. Registro e inicio de sesión.
2. Crear y gestionar **casos/investigaciones**.
3. Crear **entidades** tipadas (persona, empresa, teléfono, lugar, evento, documento…).
4. Crear **relaciones** con dirección e intensidad.
5. Asociar **fuentes, evidencias y contexto** a cada dato.
6. **Grafo interactivo** con filtros y búsqueda.
7. **Línea temporal** de eventos.
8. **Exportación a PDF**.
9. **Caso ficticio** documentado.
10. *(Opcional, si da tiempo)* **Sugerencias RAG** con revisión humana.

## Stack tecnológico

| Capa | Tecnología |
|------|-----------|
| Frontend | TypeScript + React + Next.js + CSS |
| Backend | Python + FastAPI (async/await) |
| Base de datos | PostgreSQL (+ `pgvector` para RAG; Redis opcional) |
| IA (opcional) | RAG con embeddings + LLM (local u online) |
| Seguridad | Argon2id + JWT |
| Infraestructura | Docker + Docker Compose |

## Alcance y límites

- **Sí:** análisis de datos ya incorporados, visualización, trazabilidad, exportación, caso ficticio, sugerencias asistidas opcionales.
- **No:** scraping/búsqueda automatizada, verificación automática de fuentes, inferencia de vínculos ocultos o responsabilidad penal, perfilado, vigilancia, colaboración en tiempo real ni app móvil. **No compite** con Maltego, SpiderFoot o Linkurious.

## Plazo

Del **3 de diciembre de 2026** al **15 de febrero de 2027** (~10,5 semanas). El plan completo está en [07-planning.md](07-planning.md).

## Resultado esperado

Un **TFG funcional y desplegable con Docker**, con un prototipo que permita cargar un caso ficticio, construir su red de entidades y relaciones, explorarla visual y temporalmente, revisar fuentes y contexto, exportar un informe PDF y defender el conjunto con una memoria y una demo.
