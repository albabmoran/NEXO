# Visión, alcance y requisitos

> Este documento responde a: **¿qué problema resolvemos, para quién, qué entra y qué no, y cómo sabremos que está bien hecho?**

## 0. Contexto académico

| Campo | Valor |
|-------|-------|
| Autora | Alba Ben-Amed Morán |
| Director | Francisco José López Rodríguez |
| Título | *Fuentes abiertas aplicadas a la investigación criminológica: diseño y desarrollo de un prototipo para la estructuración y análisis de información OSINT* |
| Facultad / curso | Ciencias Humanas y Sociales · Madrid · 2026/2027 |

**Pregunta de investigación**

> ¿Cómo estructurar y representar la información procedente de fuentes abiertas para apoyar el análisis criminológico mediante un prototipo que integre entidades, relaciones, fuentes y dimensión temporal?

**Enfoque metodológico**

1. Revisión bibliográfica y criterios de búsqueda.
2. Revisión y comparación de herramientas (Maltego, SpiderFoot, Linkurious).
3. Diseño y desarrollo del modelo y del prototipo.
4. Aplicación a un caso ficticio y procedimiento de análisis.

> El detalle del marco teórico, la comparativa de herramientas, el marco legal y el caso ficticio está en [`09-memoria-y-marco-teorico.md`](09-memoria-y-marco-teorico.md).

## 1. Visión

Convertir el análisis OSINT en criminología en un proceso **estructurado, visual, trazable y defendible**. NEXO no compite con las herramientas de búsqueda: se sitúa **después** de la recolección y **antes** de las conclusiones del criminólogo.

La hipótesis de valor es sencilla:

> Si el criminólogo puede ver **entidades, relaciones, dirección, intensidad, tiempo y origen** en un mismo sitio, su análisis gana profundidad, velocidad y rigor.

## 2. Problema y oportunidad

**Situación actual típica**

- Datos repartidos entre notas, hojas de cálculo, PDFs, enlaces y capturas.
- Relaciones entre personas/organizaciones/lugares que solo existen "en la cabeza" del analista.
- Pérdida de la **procedencia**: no queda claro de qué fuente salió cada dato.
- Dificultad para ver la **evolución temporal** de un caso.
- Informes manuales, difíciles de reproducir y de auditar.

**Oportunidad**

Una herramienta específica de **análisis y representación** reduce el trabajo mecánico, mejora la detección de patrones y deja un rastro claro de **qué se sabe, de dónde se sabe y con qué confianza**.

## 3. Objetivos

### 3.1 Objetivo general

Diseñar y desarrollar una aplicación web que permita al criminólogo **modelar, consultar, explorar y exportar** información OSINT estructurada como una red de entidades y relaciones con contexto y dimensión temporal.

### 3.2 Objetivos específicos

| ID | Objetivo |
|----|----------|
| OE-1 | Definir un modelo de datos que represente entidades, relaciones, direccionalidad, intensidad, fuentes y eventos temporales. |
| OE-2 | Implementar una API segura (autenticación, validación y control de acceso) para gestionar casos, entidades, relaciones y fuentes. |
| OE-3 | Construir una interfaz que permita crear y editar el modelo sin fricción. |
| OE-4 | Visualizar el caso como grafo interactivo, codificando tipo, dirección e intensidad. |
| OE-5 | Visualizar la dimensión temporal mediante una línea de tiempo. |
| OE-6 | Mantener la trazabilidad: cada entidad/relación enlaza con su fuente y contexto. |
| OE-7 | Generar un informe PDF del análisis. |
| OE-8 | Integrar, si el tiempo lo permite, un asistente RAG que **sugiera** relaciones, con revisión humana obligatoria (no infiere vínculos ocultos). |
| OE-9 | Empaquetar todo con Docker Compose para que sea reproducible. |
| OE-10 | Documentar el sistema (memoria, manual, API y esta documentación técnica). |
| OE-11 | Revisar y comparar herramientas existentes (Maltego, SpiderFoot, Linkurious) para delimitar el alcance del prototipo. |
| OE-12 | Aplicar el prototipo a un caso ficticio y documentar el proceso y los resultados. |

## 4. Alcance

### 4.1 Dentro del alcance (MoSCoW)

**Must (imprescindible para el MVP)**

- Autenticación de usuarios (registro, login, sesión).
- Casos/investigaciones: crear, listar, abrir, editar, archivar/eliminar.
- Entidades tipadas con atributos y fuente.
- Relaciones con tipo, dirección e intensidad.
- Fuentes/procedencia y contexto asociados.
- Grafo interactivo con filtros y búsqueda.
- Línea temporal de eventos.
- Exportación a PDF.
- Despliegue local con Docker Compose.
- Validación con un **caso ficticio** documentado.

**Should (deseable)**

- Sugerencias RAG con aceptar/rechazar/editar (opcional: el núcleo del TFG no depende de ella).
- Búsqueda global y filtros avanzados.
- Métricas básicas del grafo (grado, centralidad, número de conexiones).
- Historial de cambios / auditoría.
- Importación/exportación CSV o JSON.
- Modo oscuro y mejoras de accesibilidad.
- Preservación de evidencia digital: URL archivada, hash y fecha de captura de la fuente.

**Could (si sobra tiempo)**

- Caché con Redis (sesiones, rate limiting, resultados de RAG).
- Varios layouts de grafo y guardado de vistas.
- Colaboración multiusuario por caso con roles.
- Etiquetas, notas enriquecidas y adjuntos.

**Won't (fuera de este TFG)**

- Búsqueda o scraping automatizado de Internet (no es el objeto del TFG).
- Verificación automática de la veracidad de las fuentes.
- Inferencia de vínculos ocultos o de responsabilidad penal.
- Competir con herramientas OSINT profesionales (Maltego, SpiderFoot, Linkurious).
- Perfilado automático de personas o scoring de peligrosidad.
- Vigilancia, monitorización o geolocalización en tiempo real.
- Colaboración en tiempo real (websockets) y app móvil nativa.
- Entrenamiento de modelos de IA propios.

### 4.2 Principio de alcance

El proyecto se construye **en vertical**: cada fase entrega una funcionalidad completa (base de datos → API → UI). Si el tiempo aprieta, se recorta por la cola (`Could` → `Should`) **nunca por el MVP**.

## 5. Actores y personas

| Actor | Descripción | Necesidad principal |
|-------|-------------|---------------------|
| **Criminólogo/a (usuario principal)** | Analista que incorpora y explora datos de un caso. | Organizar, ver relaciones y justificar conclusiones. |
| **Investigador/a o docente (usuario secundario)** | Revisa o evalúa un caso. | Consultar el análisis y su trazabilidad. |
| **Administrador (opcional)** | Gestiona usuarios y configuración. | Control y mantenimiento. |
| **Sistema / IA** | Sugiere relaciones a partir del contexto. | Proponer, nunca decidir. |

## 6. Casos de uso principales

```mermaid
flowchart LR
  A((Criminólogo)) --> UC1[Crear caso]
  A --> UC2[Registrar entidades]
  A --> UC3[Registrar relaciones]
  A --> UC4[Asociar fuentes y contexto]
  A --> UC5[Explorar grafo]
  A --> UC6[Explorar línea temporal]
  A --> UC7[Revisar sugerencias IA]
  A --> UC8[Exportar PDF]
```

| ID | Caso de uso | Resultado |
|----|-------------|-----------|
| CU-01 | Autenticarse | Acceso seguro al espacio de trabajo. |
| CU-02 | Gestionar caso | Un contenedor de todo el análisis. |
| CU-03 | Gestionar entidades | Nodos del grafo con tipo, atributos y fuente. |
| CU-04 | Gestionar relaciones | Aristas con dirección, intensidad y fuente. |
| CU-05 | Gestionar fuentes/contexto | Trazabilidad del dato. |
| CU-06 | Explorar el grafo | Comprensión visual de la red. |
| CU-07 | Explorar la línea temporal | Comprensión de la evolución del caso. |
| CU-08 | Pedir y revisar sugerencias | Relaciones propuestas por RAG y validadas por el humano. |
| CU-09 | Exportar informe | PDF con grafo, timeline y fichas. |

## 7. Requisitos funcionales

| ID | Requisito | Prioridad |
|----|-----------|-----------|
| FR-01 | El sistema permite registrarse con email y contraseña. | Must |
| FR-02 | El sistema permite iniciar y cerrar sesión de forma segura. | Must |
| FR-03 | El usuario puede crear, listar, abrir, editar y eliminar casos. | Must |
| FR-04 | El usuario puede crear, editar y eliminar entidades de un caso, con tipo y atributos. | Must |
| FR-05 | El usuario puede crear, editar y eliminar relaciones entre entidades. | Must |
| FR-06 | Toda relación define **dirección** (unidireccional/bidireccional) e **intensidad** (escala 1–5). | Must |
| FR-07 | El usuario puede registrar fuentes (nombre, URL, tipo, fiabilidad, fecha de acceso, notas). | Must |
| FR-08 | Entidades y relaciones pueden vincularse a una o varias fuentes y a un contexto. | Must |
| FR-09 | El sistema muestra el caso como grafo interactivo. | Must |
| FR-10 | El grafo codifica visualmente tipo de entidad, dirección e intensidad. | Must |
| FR-11 | El usuario puede filtrar y buscar nodos/relaciones en el grafo. | Must |
| FR-12 | El sistema muestra una línea temporal de eventos del caso. | Must |
| FR-13 | El usuario puede exportar un informe PDF del análisis. | Must |
| FR-14 | El sistema permite subir documentos/texto de contexto para RAG (opcional). | Should |
| FR-15 | El sistema genera sugerencias de relaciones con justificación y confianza (opcional). | Should |
| FR-16 | El usuario puede aceptar, editar o rechazar cada sugerencia. | Should |
| FR-17 | El sistema registra la fecha de creación/actualización de los datos. | Must |
| FR-18 | El usuario puede buscar en todo el caso (entidades, relaciones, fuentes). | Should |
| FR-19 | El sistema ofrece métricas básicas del grafo. | Should |
| FR-20 | El sistema mantiene un historial de cambios por caso. | Should |
| FR-21 | El usuario puede importar/exportar datos en CSV/JSON. | Could |
| FR-22 | El sistema soporta varios layouts de grafo y vistas guardadas. | Could |
| FR-23 | El prototipo se aplica a un **caso ficticio** verosímil y se documenta (incorporación, representación y análisis). | Must |
| FR-24 | El sistema permite conservar **evidencia digital**: URL archivada, hash y fecha de captura de la fuente. | Should |
| FR-25 | El usuario puede indicar el **periodo de vigencia** de una relación (`valid_from` / `valid_to`). | Should |

## 8. Requisitos no funcionales

| ID | Requisito | Criterio medible |
|----|-----------|------------------|
| NFR-01 | **Usabilidad** | Un usuario nuevo crea un caso con 5 entidades y 4 relaciones en < 10 min sin manual. |
| NFR-02 | **Rendimiento** | El grafo con 200 nodos / 500 aristas interactúa a ≥ 30 fps en un portátil estándar. |
| NFR-03 | **Seguridad** | Contraseñas con Argon2id; JWT con expiración; HTTPS en producción; sin secretos en el repo. |
| NFR-04 | **Privacidad** | Los datos no salen del entorno local salvo que se configure un LLM externo de forma explícita. |
| NFR-05 | **Mantenibilidad** | Estructura por capas, linting, tipado y tests en los flujos críticos. |
| NFR-06 | **Portabilidad** | `docker compose up` levanta el sistema completo en una máquina limpia. |
| NFR-07 | **Escalabilidad** | La API es asíncrona y stateless; el estado vive en PostgreSQL. |
| NFR-08 | **Accesibilidad** | Contraste suficiente, navegación por teclado y textos alternativos (WCAG AA básico). |
| NFR-09 | **Trazabilidad** | Todo dato relevante enlaza con su fuente y contexto. |
| NFR-10 | **Documentación** | API en `/docs` (OpenAPI), README y esta carpeta `docs/`. |

## 9. Historias de usuario y criterios de aceptación

Formato **Como… quiero… para…**, con criterios **Dado / Cuando / Entonces**.

### HU-01 · Registro e inicio de sesión

**Como** criminólogo, **quiero** crear una cuenta e iniciar sesión, **para** que mis casos sean privados.

- **Dado** un email no registrado, **cuando** me registro con una contraseña válida, **entonces** se crea el usuario y puedo iniciar sesión.
- **Dado** un email ya registrado, **cuando** intento registrarme, **entonces** recibo un error claro.
- **Dado** credenciales incorrectas, **cuando** inicio sesión, **entonces** recibo un 401 sin filtrar si el email existe.
- **Dado** un usuario autenticado, **cuando** cierro sesión, **entonces** el token deja de ser válido.

### HU-02 · Crear un caso y sus entidades

**Como** criminólogo, **quiero** crear un caso y añadir entidades, **para** empezar a estructurar la información.

- **Dado** un usuario autenticado, **cuando** creo un caso con título, **entonces** aparece en mi listado y solo yo puedo verlo.
- **Dado** un caso abierto, **cuando** añado una entidad con tipo y nombre, **entonces** aparece en la lista y en el grafo.

### HU-03 · Relacionar entidades con dirección e intensidad

**Como** criminólogo, **quiero** relacionar dos entidades indicando dirección e intensidad, **para** reflejar la fuerza y el sentido del vínculo.

- **Dado** dos entidades del mismo caso, **cuando** creo una relación unidireccional de intensidad 4, **entonces** el grafo muestra una flecha en un sentido y un grosor acorde.
- **Cuando** marco la relación como bidireccional, **entonces** el grafo la representa con doble sentido.
- **Cuando** intento relacionar entidades de casos distintos, **entonces** el sistema lo impide.

### HU-04 · Ver el grafo

**Como** criminólogo, **quiero** ver el caso como grafo, **para** detectar patrones y conexiones.

- **Dado** un caso con entidades y relaciones, **cuando** abro la vista de grafo, **entonces** veo nodos y aristas diferenciados por tipo, dirección e intensidad.
- **Cuando** filtro por tipo "persona", **entonces** solo se resaltan/ muestran los nodos correspondientes.

### HU-05 · Línea temporal

**Como** criminólogo, **quiero** ver los eventos en el tiempo, **para** entender la evolución del caso.

- **Dado** un caso con eventos fechados, **cuando** abro la línea temporal, **entonces** se ordenan cronológicamente y puedo seleccionar un evento para ver su detalle y fuente.

### HU-06 · Trazabilidad

**Como** criminólogo, **quiero** ver de qué fuente sale cada dato, **para** poder justificar mi análisis.

- **Dado** un nodo o arista, **cuando** lo selecciono, **entonces** veo su fuente, URL, fiabilidad, contexto y fecha.

### HU-07 · Sugerencias de IA (opcional)

**Como** criminólogo, **quiero** que el sistema me sugiera relaciones basadas en el contexto, **para** no pasar por alto conexiones.

- **Dado** un caso con documentos de contexto, **cuando** pido sugerencias, **entonces** recibo propuestas con justificación y nivel de confianza.
- **Cuando** acepto una sugerencia, **entonces** se crea la relación (previa confirmación de dirección e intensidad).
- **Cuando** la rechazo, **entonces** no se crea nada y queda registrada la decisión.
- **Dado** que no hay LLM disponible, **cuando** abro el caso, **entonces** la app sigue funcionando y las sugerencias se muestran deshabilitadas con un aviso.

### HU-08 · Exportar el análisis

**Como** criminólogo, **quiero** descargar un PDF, **para** compartir o entregar el análisis.

- **Dado** un caso con datos, **cuando** exporto, **entonces** obtengo un PDF con portada, resumen, grafo, línea temporal y fichas con fuentes.

### HU-09 · Validar el modelo con un caso ficticio

**Como** autor/a del TFG, **quiero** aplicar el prototipo a un caso ficticio, **para** demostrar que el modelo estructura, representa y permite analizar información OSINT de forma coherente.

- **Dado** un caso ficticio con entidades, relaciones, fuentes y eventos, **cuando** lo cargo en el prototipo, **entonces** puedo verlo como grafo y como línea temporal.
- **Cuando** exploro el grafo, **entonces** puedo identificar nodos centrales, intermediarios y cambios en el tiempo.
- **Cuando** documento el análisis, **entonces** distingo hechos, interpretaciones e hipótesis y señalo los límites de los datos.

## 10. Glosario

| Término | Significado |
|---------|-------------|
| **OSINT** | *Open Source Intelligence*: inteligencia obtenida de fuentes de acceso público. |
| **Entidad** | Nodo del modelo: persona, organización, lugar, evento, documento, cuenta, teléfono, vehículo… |
| **Relación** | Vínculo entre dos entidades (arista del grafo). |
| **Direccionalidad** | Sentido del vínculo: unidireccional (A→B) o bidireccional (A↔B). |
| **Intensidad** | Fuerza o grado de confianza del vínculo (escala 1–5). |
| **Procedencia** | Origen del dato: fuente, URL, fecha, fiabilidad y contexto. |
| **Evidencia digital** | Registro conservado con metadatos (URL archivada, hash, fecha de captura) que permite auditar su origen e integridad. |
| **Análisis de vínculos** | *Link analysis*: técnica que representa gráficamente relaciones entre entidades para detectar asociaciones y estructuras. |
| **Berkeley Protocol** | Estándar internacional para investigaciones digitales de fuentes abiertas (dignidad, minimización, preservación y análisis riguroso). |
| **Grafo** | Representación de entidades (nodos) y relaciones (aristas). |
| **Línea temporal** | Representación cronológica de eventos del caso. |
| **RAG** | *Retrieval-Augmented Generation*: generación asistida por recuperación de contexto. |
| **Embedding** | Vector numérico que representa el significado de un texto. |
| **Human-in-the-loop** | El humano valida o corrige lo que propone la IA. |
| **MVP** | *Minimum Viable Product*: versión mínima que ya aporta valor. |
