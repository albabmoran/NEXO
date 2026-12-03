# Memoria, marco teórico y caso ficticio

> Este documento traduce la propuesta del `.docx` ("TFG Crimi Alba Ben Amed") a la documentación del proyecto: estructura de la memoria, fundamentos teóricos, comparativa de herramientas, marco legal/ético y diseño del caso ficticio de validación.

## 1. Datos académicos

| Campo | Valor |
|-------|-------|
| Autora | **Alba Ben-Amed Morán** |
| Director | **Francisco José López Rodríguez** |
| Facultad | Facultad de Ciencias Humanas y Sociales |
| Ciudad / curso | Madrid · 2026/2027 |
| Título | *Fuentes abiertas aplicadas a la investigación criminológica: diseño y desarrollo de un prototipo para la estructuración y análisis de información OSINT* |
| Tipo | TFG (Grado en Criminología) |

## 2. Estructura de la memoria

La memoria sigue la estructura del `.docx`. Las páginas son **orientativas** y sirven para repartir el esfuerzo de redacción.

| Capítulo | Págs. | Contenido |
|----------|-------|-----------|
| Resumen / Abstract | 4 | Síntesis, objetivos, método, resultados y conclusiones. |
| Introducción | 2,5 | Contexto digital, OSINT, problema de estructuración, objetivos y aportación. |
| Estado de la cuestión y marco teórico | 8 | OSINT, aplicación criminal, retos, análisis de vínculos, herramientas, ética/legal. |
| Metodología | 2,5 | Diseño, revisión bibliográfica, comparación de herramientas, desarrollo y caso. |
| Propuesta de modelo | 6 | Requisitos, modelo de información, entidades, relaciones, fuentes/trazabilidad, tiempo, grafos, flujo. |
| Desarrollo del prototipo | 4 | Requisitos funcionales, arquitectura, entidades/relaciones, fuentes/evidencias, timeline, representación gráfica. |
| Aplicación a un caso ficticio | 2–3 | Descripción, información, incorporación, timeline, grafo, exploración y análisis. |
| Discusión | 2 | Respuesta a objetivos, relación con la bibliografía, aportaciones, limitaciones. |
| Conclusiones | 2 | Hallazgos, respuesta global, líneas futuras. |
| Referencias | — | APA 7. |
| Anexos | — | Capturas, modelo de datos, guion de demo, tablas auxiliares. |

### Reparto interno del capítulo teórico

| Sección | Págs. |
|---------|-------|
| Fuentes abiertas e inteligencia (OSINT) | 1,25 |
| Aplicación de fuentes abiertas a la investigación criminal | 1 |
| Retos del uso de información de fuentes abiertas | 1,25 |
| Análisis de vínculos y representación de la información | 1,5 |
| Herramientas existentes | 1,25 |
| Consideraciones éticas y legales | 1 |
| Síntesis y fundamentos de la propuesta | 0,75 |

### Reparto interno de la propuesta de modelo

| Sección | Págs. |
|---------|-------|
| Requisitos y principios | 0,75 |
| Modelo de información | 0,75 |
| Entidades | 0,75 |
| Relaciones | 0,75 |
| Fuentes, evidencias y trazabilidad | 1 |
| Dimensión temporal | 0,5 |
| Representación mediante grafos | 0,75 |
| Flujo de trabajo propuesto | 0,75 |

## 3. Marco teórico (resumen para redactar)

### 3.1 OSINT: información vs. inteligencia

- **OSINT** = obtención y análisis de datos de acceso público para generar conocimiento útil.
- Un dato público **no es inteligencia por sí mismo**: debe seleccionarse, evaluarse y contextualizarse.
- Distinción clave (Atkin, 2011): la **información** es la materia prima; la **inteligencia** es el resultado de trabajarla y evaluarla según fiabilidad y procedencia.
- **Ciclo de inteligencia:** dirección/planificación → obtención → evaluación/organización → análisis → difusión. No es lineal: el análisis obliga a volver a las fuentes.
- Referencias: Yadav et al. (2023), Atkin (2011), Khan & Wallom (2022), Trottier (2015).

### 3.2 Aplicación a la investigación criminal

- Las fuentes abiertas permiten contextualizar hechos, identificar personas/entidades y orientar líneas de investigación.
- OSCE (2017): análisis **estratégico** (tendencias) vs. **operativo** (casos concretos).
- Redes sociales, medios, registros oficiales, foros y bases de datos abiertas.
- Un hallazgo o coincidencia **no demuestra** actividad delictiva: es un **indicio** a contrastar.
- Distinción entre uso para **inteligencia** y validez como **prueba** (Sampson, 2016): autenticidad, integridad, trazabilidad y legalidad.

### 3.3 Retos

| Reto | Implicación para el diseño |
|------|----------------------------|
| Volumen y heterogeneidad | Modelo flexible (`JSONB`) y tipado de entidades. |
| Fiabilidad | Campo de fiabilidad de la fuente y contexto. |
| Contextualización | `context` en entidades/relaciones; no datos aislados. |
| Trazabilidad | Fuentes N:M + evidencias + auditoría. |
| Volatilidad digital | URL archivada, hash y fecha de captura. |
| Sesgo de confirmación | Mostrar hipótesis vs. hechos; revisión humana. |

Referencias: Van Puyvelde & Tabárez Rienzi (2025), OHCHR & Human Rights Center (2022, Berkeley Protocol), Khan & Wallom (2022).

### 3.4 Análisis de vínculos (link analysis)

Cuatro componentes (Atkin, 2011):

1. **Entidades**: personas, organizaciones, lugares, vehículos, teléfonos, acontecimientos.
2. **Relaciones**: familiares, laborales, titularidad, comunicaciones, coincidencias.
3. **Direccionalidad**: uno o ambos sentidos.
4. **Intensidad**: relevancia del nexo según interacciones e información disponible.

- El grafo usa **nodos** (entidades) y **aristas** (relaciones) con naturaleza, dirección, periodo y fuente.
- Aporta: detectar intermediarios, grupos y patrones; integrar fuentes; formular hipótesis.
- Límites: un enlace **no** implica delito ni responsabilidad; el grafo refleja solo lo incorporado; es un soporte para el razonamiento, no sustituye al analista.
- El **tiempo** es crítico: las relaciones surgen, se mantienen o desaparecen.
- Referencias: Harper & Harris (1975), Berlusconi et al. (2016), Atkin (2011).

### 3.5 Herramientas existentes (comparativa)

| Herramienta | Enfoque | Fortalezas | Límites | Qué tomamos como referencia |
|-------------|---------|------------|---------|------------------------------|
| **Maltego** | OSINT + link analysis | Entidades tipadas, grafos, *transforms*, gestión de casos | Comercial; funciones avanzadas de pago; curva alta | Exploración visual de conexiones y entidades tipadas. |
| **SpiderFoot** | Automatización OSINT | Módulos, correlación, exportación CSV/JSON/GEXF, open source | Orientado a ciberseguridad/infraestructura; no análisis criminológico | Idea de exportación y correlación (no la automatización). |
| **Linkurious** | Visualización de grafos | Filtrado avanzado, detección de patrones, colaboración, Neo4j | Requiere datos ya estructurados; comercial | Exploración visual y filtrado sobre datos estructurados. |

**Conclusión de la comparativa:** NEXO **no compite** con estas herramientas ni replica su arquitectura. Se acota a un modelo de información criminológico (entidades, relaciones, fuentes, tiempo) y a un prototipo que organiza, consulta y visualiza datos **ya incorporados**.

### 3.6 Ética y marco legal

| Norma / principio | Relevancia |
|-------------------|------------|
| **Berkeley Protocol** (OHCHR & HRC, 2022) | Dignidad, minimización, prevención de daños, análisis de fuente/archivo/contenido, preservación de metadatos. |
| **RGPD** (UE 2016/679) | Licitud, transparencia, limitación de finalidad, minimización, exactitud. |
| **LOPDGDD** (LO 3/2018) | Desarrollo del RGPD en España; arts. 9 y 10 (categorías especiales y condenas/infracciones). |
| **LO 7/2021** | Tratamiento de datos por autoridades competentes en prevención/investigación/enjuiciamiento penal. |
| **Ley 5/2014** (Seguridad Privada) | Límites de la investigación privada; interés legítimo, razonabilidad, necesidad, idoneidad y proporcionalidad. |

**Principios de diseño derivados:** minimización, finalidad, trazabilidad, separación hecho/interpretación/hipótesis, consentimiento para IA externa, posibilidad de borrado/exportación.

## 4. Metodología

| Etapa | Actividades | Producto |
|-------|-------------|----------|
| 1. Revisión bibliográfica | Búsqueda y lectura de OSINT, link analysis, ética/legal. | Marco teórico (cap. 2). |
| 2. Comparación de herramientas | Maltego, SpiderFoot, Linkurious; criterios de funcionalidad, coste, curva. | Tabla comparativa y alcance del prototipo. |
| 3. Diseño del modelo | Requisitos, entidades, relaciones, fuentes, tiempo, grafos, flujo. | Cap. 4 + modelo de datos. |
| 4. Desarrollo del prototipo | Backend, frontend, grafo, timeline, PDF. | Cap. 5 + código. |
| 5. Caso ficticio | Carga, representación y análisis. | Cap. 6 + demo. |
| 6. Discusión y conclusiones | Resultados, límites, líneas futuras. | Caps. 7–8. |

## 5. Caso ficticio de validación

El `.docx` exige aplicar el prototipo a un **caso ficticio**. Debe ser verosímil, acotado y no basado en personas reales.

### 5.1 Diseño del caso

- **Tema:** por ejemplo, una red de empresas pantalla y contactos personales en torno a un evento; o una desaparición con testimonios contradictorios.
- **Entidades (10–15):** 4–6 personas, 2–3 empresas, 2 lugares, 1–2 teléfonos, 1–2 eventos, 1–2 documentos.
- **Relaciones (12–20):** laborales, familiares, titularidad, comunicaciones, presencia en un lugar, con direcciones e intensidades variadas.
- **Fuentes (4–6):** noticia, registro público, red social, documento, informe; con fiabilidad distinta.
- **Eventos (5–8):** fechados, enlazados a entidades/relaciones y fuentes.
- **Contexto para RAG (opcional):** 2–3 textos que permitan probar sugerencias.

### 5.2 Qué debe mostrar la aplicación (capítulo 6)

1. **Descripción del caso** y objetivo del análisis.
2. **Información disponible** y criterios de selección.
3. **Incorporación** al prototipo (entidades, relaciones, fuentes).
4. **Representación temporal** (línea de tiempo).
5. **Representación gráfica** (grafo con leyenda, dirección e intensidad).
6. **Exploración y análisis**: nodos centrales, intermediarios, cambios en el tiempo, límites de los datos.

### 5.3 Reglas

- Datos **ficticios** y anonimizados; nada de personas reales.
- Declarar explícitamente que un vínculo no implica delito.
- Documentar las limitaciones: datos incompletos, fuentes no verificadas automáticamente, interpretación humana.

## 6. Bibliografía inicial (APA 7)

> Verifica y completa cada referencia en Zotero antes de la entrega. Esta lista parte de las citas del `.docx`.

- Atkin, P. (2011). *Criminal intelligence manual for analysts*. United Nations Office on Drugs and Crime.
- Berlusconi, G., Calderoni, F., Parolini, N., Verani, M., & Piccardi, C. (2016). Link analysis for criminal networks. *Journal of Criminal Justice*.
- Harper, W. R., & Harris, D. H. (1975). The analysis of criminal intelligence. *Human Factors*.
- Khan, S., & Wallom, D. (2022). Data provenance and open-source intelligence. *(completar)*.
- OHCHR & Human Rights Center. (2022). *Berkeley Protocol on Digital Open Source Investigations*. United Nations.
- OSCE. (2017). *Criminal intelligence: A manual for practitioners*. Organization for Security and Co-operation in Europe.
- Sampson, F. (2016). Digital open source investigations and criminal justice. *(completar)*.
- Trottier, D. (2015). *Social media as surveillance*. Ashgate.
- Van Puyvelde, S., & Tabárez Rienzi, F. (2025). Open-source intelligence: Challenges and opportunities. *(completar)*.
- Yadav, S. et al. (2023). Open source intelligence: A review. *(completar)*.
- Maltego. (s. f.). *Maltego documentation*. https://www.maltego.com/
- SpiderFoot. (s. f.). *SpiderFoot documentation*. https://www.spiderfoot.net/
- Linkurious. (s. f.). *Linkurious documentation*. https://linkurious.com/
- Reglamento (UE) 2016/679 (RGPD).
- Ley Orgánica 3/2018 (LOPDGDD).
- Ley Orgánica 7/2021.
- Ley 5/2014, de Seguridad Privada.

## 7. Cómo escribir la memoria en paralelo

| Semana | Escribe… | Apóyate en… |
|--------|----------|-------------|
| 1–2 | Introducción y resumen | `docs/00`, `docs/01` |
| 2–4 | Estado de la cuestión (OSINT, retos, link analysis) | este documento §3.1–3.4 |
| 4–5 | Herramientas y ética/legal | §3.5–3.6 |
| 5–6 | Metodología y propuesta de modelo | §4, `docs/04` |
| 7–9 | Desarrollo del prototipo | `docs/03`, `docs/05`, `docs/06` |
| 10–11 | Caso ficticio | §5 + capturas reales |
| 11–12 | Discusión y conclusiones | resultados y límites |
| 12 | Revisión, referencias y anexos | Zotero + checklist |

> Regla: **cada fase del código genera una sección de la memoria**. No dejes la redacción para el final.
