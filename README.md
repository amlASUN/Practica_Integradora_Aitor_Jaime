# Reto «Elx Digital» — Cierre del Sprint 1

**Equipo:** Aitor Manzano López y Jaime Martínez Guzmán · **1.º CFGS Desarrollo de Aplicaciones Web (DAW)**  
**Módulo:** 0616 · Proyecto Intermodular 1 (Curso 2026-2027)

Esta entrega cierra el **Sprint 1 (sesiones S10–S13)** del reto **«Elx Digital»** y aporta evidencia documental y de seguimiento individual para los criterios de evaluación **RA2.c** y **RA3.a**.

---

## 1. Tablero en GitHub Projects y repositorio

- **Repositorio del equipo:** [https://github.com/amlASUN/Practica_Integradora_Aitor_Jaime](https://github.com/amlASUN/Practica_Integradora_Aitor_Jaime)
- **Tablero de seguimiento (GitHub Projects):** [https://github.com/users/amlASUN/projects/1](https://github.com/users/amlASUN/projects/1)

### Estructura de columnas y límites WIP (apartado 2.9.3)

| Columna | Qué contiene | Límite WIP |
| :--- | :--- | :---: |
| **Backlog** | Todo lo pendiente del anteproyecto ordenado por prioridad y dependencias | Sin límite |
| **Este sprint** | Trabajo comprometido para ejecutar en el sprint activo | Sin límite |
| **En curso** | Tareas que un miembro del equipo está desarrollando en este momento | 1 por persona (máx. 2) |
| **En revisión** | Tareas terminadas pendientes de revisión cruzada por el otro compañero | 2 tarjetas |
| **Hecho** | Tareas validadas que cumplen íntegramente la Definición de Hecho (DoD) | Sin límite |

Cada tarjeta del tablero incorpora **persona responsable**, **sprint asignado** y **estimación en horas**. El historial de movimientos del tablero, las revisiones y los *commits* del repositorio constituyen la evidencia de aportación individual.

---

## 2. Backlog inicial del proyecto (hasta la defensa de junio)

El *backlog* cubre todo el ciclo de planificación y anteproyecto desde el Sprint 1 hasta la defensa final en junio (`S36`):

| ID | Tarjeta / Entregable | Responsable | Sprint | Estimación | Estado actual |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **T01** | Crear repositorio, estructura inicial y `README.md` con enlaces | Jaime | S1 (S10–S13) | 3 h | **Hecho** |
| **T02** | Configurar tablero en GitHub Projects con 5 columnas, límites WIP y roles | Aitor | S1 (S10–S13) | 3 h | **Hecho** |
| **T03** | Preparar guion de entrevista y contactar con la entidad colaboradora | Jaime | S2 (S14–S17) | 3 h | **Este sprint** |
| **T04** | Realizar entrevista con la entidad y redactar acta de la sesión | Aitor | S2 (S14–S17) | 3 h | **Este sprint** |
| **T05** | Redactar listado priorizado de requisitos y primeras historias de usuario | Jaime | S2 (S14–S17) | 5 h | **Backlog** |
| **T06** | Elaborar estudio de viabilidad (técnica, económica y operativa) y alcance | Aitor | S3 (S18–S21) | 6 h | **Backlog** |
| **T07** | Estimar esfuerzo y elaborar presupuesto y plan de financiación | Jaime | S4 (S22–S26) | 6 h | **Backlog** |
| **T08** | Diseñar arquitectura, modelo E/R y esquemas de pantallas / maqueta inicial | Aitor | S4 (S22–S26) | 6 h | **Backlog** |
| **T09** | Definir EDT, diagrama de red, cronograma Gantt y matriz RACI | Jaime | S5 (S27–S30) | 5 h | **Backlog** |
| **T10** | Elaborar registro de riesgos y plan de mitigación y seguimiento | Aitor | S5 (S27–S30) | 4 h | **Backlog** |
| **T11** | Consolidar memoria/anteproyecto, revisar `README.md` y maqueta final | Jaime | S6 (S31–S34) | 6 h | **Backlog** |
| **T12** | Preparar presentación oral, guion de defensa y ensayo ante el tribunal | Aitor | S7 (S35–S37) | 5 h | **Backlog** |

### Criterio de ordenación y dependencias
La secuencia responde estrictamente a las dependencias técnicas y a los hitos de entrega del reto: no es posible redactar los requisitos ni las historias de usuario (`T05`) sin haber preparado y realizado antes la entrevista con la entidad (`T03`–`T04`); del mismo modo, el estudio de viabilidad (`T06`, entrega `11/02`) precede a la estimación económica y al presupuesto (`T07`, entrega `18/03`), y estos sirven de base para la planificación temporal con EDT, Gantt y riesgos (`T09`–`T10`) antes de consolidar el anteproyecto (`T11`, entrega `27/05`) y defenderlo (`T12`, `10/06`).

---

## 3. Roles del equipo y rotación prevista hasta S36

Para garantizar que ambos integrantes asuman todas las responsabilidades de gestión y ejecución, se establece una rotación equilibrada por sprint siguiendo la adaptación del módulo (con acompañamiento docente en el rol de *Scrum Master* durante el Sprint 1):

| Sprint | Sesiones | Product Owner (priorización) | Scrum Master (flujo y bloqueos) | Equipo de Desarrollo / QA |
| :--- | :---: | :--- | :--- | :--- |
| **Sprint 1** | S10 – S13 | Aitor | Profesorado (acompañamiento) / Jaime | Aitor y Jaime |
| **Sprint 2** | S14 – S17 | Jaime | Aitor | Aitor y Jaime |
| **Sprint 3** | S18 – S21 | Aitor | Jaime | Aitor y Jaime |
| **Sprint 4** | S22 – S26 | Jaime | Aitor | Aitor y Jaime |
| **Sprint 5** | S27 – S30 | Aitor | Jaime | Aitor y Jaime |
| **Sprint 6** | S31 – S34 | Jaime | Aitor | Aitor y Jaime |
| **Sprint 7** | S35 – S37 (Defensa S36) | Aitor | Jaime | Aitor y Jaime |

---

## 4. Definición de Hecho — DoD (apartado 2.9.4)

Ninguna tarjeta puede pasar a la columna **Hecho** si no cumple simultáneamente estas cinco condiciones verificables:

- [x] **Repositorio actualizado:** el documento, esquema o código resultante está subido al repositorio del equipo (`Practica_Integradora_Aitor_Jaime`) en su carpeta correspondiente.
- [x] **Revisión cruzada:** el otro miembro del equipo ha revisado el entregable, ha comprobado su ortografía y formato Markdown, y ha aprobado su paso desde **En revisión**.
- [x] **Fuentes documentadas:** toda información externa, normativa o recurso consultado incluye su enlace y fecha de consulta.
- [x] **Trazabilidad en el README:** el entregable está correctamente referenciado o enlazado desde el `README.md` principal.
- [x] **Cierre en el tablero:** la tarjeta en GitHub Projects está movida a **Hecho** e incluye un comentario breve resumiendo qué se ha realizado.

---

## 5. Justificación de la metodología (apartado 2.8.2)

Para el desarrollo del reto *Elx Digital* adoptamos **Scrumban**, un enfoque ágil iterativo e incremental que combina los ciclos cortos y roles de **Scrum** con la gestión visual y los límites de trabajo en curso de **Kanban**. Esta elección se fundamenta en tres factores clave del proyecto: en primer lugar, la **estabilidad media-baja de los requisitos iniciales**, ya que las necesidades concretas de la entidad colaboradora se irán perfilando tras la entrevista y las validaciones sucesivas; en segundo lugar, la **disponibilidad periódica del cliente y del profesorado** en las sesiones de tutoría y revisión de sprint, lo que permite validar cada avance antes de comprometer fases posteriores; y en tercer lugar, el **tamaño reducido del equipo (2 personas)**, que facilita la comunicación directa y la revisión cruzada continua.

Dado que el módulo cuenta con una sesión presencial semanal, adaptamos Scrum puro mediante sprints de cuatro sesiones (cuatro semanas), sustituyendo el *Daily Scrum* diario por una **puesta en común de 10 minutos al inicio de cada clase** para detectar impedimentos, además de establecer la rotación de roles entre sprints y fijar límites WIP estrictos (**1 tarjeta por persona en curso** y **2 en revisión**) para evitar la acumulación de tareas a medias. Asimismo, **descartamos el modelo en cascada** porque exigiría cerrar todos los requisitos y el diseño desde el inicio sin margen de rectificación, retrasando cualquier validación real hasta el final del curso, cuando el coste de corregir un error de análisis o alcance sería demasiado alto.

---

## 6. Acta del Sprint 1 (Sesiones S10 – S13)

- **Objetivo del Sprint 1:** organizar el equipo de trabajo, definir las normas de calidad (Definición de Hecho y rotación de roles) y dejar operativo el tablero Kanban en GitHub Projects con el *backlog* inicial secuenciado hasta junio.
- **Trabajo terminado:**
  - **T01 (Jaime, 3 h):** creación del repositorio oficial (`Practica_Integradora_Aitor_Jaime`), estructura documental y redacción del `README.md` con todos los enlaces operativos.
  - **T02 (Aitor, 3 h):** configuración del tablero en GitHub Projects (`Proyecto_Aitor_Jaime`) con las cinco columnas oficiales, definición de límites WIP, carga de las 12 tarjetas del *backlog* y planificación de roles hasta `S36`.
- **Trabajo no terminado (pasa al Sprint 2):**
  - **T03 (Jaime, 3 h)** y **T04 (Aitor, 3 h)** quedan planificadas en la columna **Este sprint** para ejecutarse en el arranque del Sprint 2 (S14–S17), al corresponder a la fase de entrevista con la entidad colaboradora.
- **Compromiso de mejora verificable para el Sprint 2:**
  - Ningún miembro del equipo iniciará una segunda tarjeta en **En curso** mientras tenga otra abierta o mientras la columna **En revisión** alcance su límite de 2 tarjetas, verificando en cada puesta en común semanal de 10 minutos que todas las tarjetas cerradas incluyen su comentario resumen y enlace en el repositorio.
