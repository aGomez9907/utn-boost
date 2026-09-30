# Sistemas Operativos (SO)

- **Slug:** `sistemas-operativos`
- **Estado:** cursando
- **Año/cuatrimestre:** 2026 · 2do cuatrimestre (clases miércoles 18:30 y algunos sábados 14:00, según el calendario de la cátedra)
- **Carrera/facultad:** Ingeniería en Sistemas de Información · UTN.BA (plan K23, nivel 2)

## Evaluaciones

| Evaluación | Carpeta | Fecha | Estado |
|---|---|---|---|
| Primer parcial | `primer-parcial/` | **2026-10-03** | **próximo** |
| Segundo parcial | `segundo-parcial/` | 2026-11-21 | pendiente |
| Recuperatorios | carpeta del parcial | _(a definir)_ | pendiente |
| Final | `final/` | _(a definir)_ | pendiente |

> Conviven varias materias `cursando` (SO y Sintaxis y Semántica de los Lenguajes): las
> skills van a preguntar cuál usar cuando no se dé la ruta explícita. Historial: la
> regularidad de 2024 y 2025 quedó «ausente»; esta es la cursada vigente.

## Estructura del examen

- **Primer parcial — teoría** (según 19 instancias 2023–2025 indexadas en
  `primer-parcial/examenes/INDICE.md`): **5 preguntas** `1T…5T`, algunas partidas en dos V/F
  justificados (`A`/`B`). Orden estable en 2023–2024: **1 arquitectura** (interrupciones,
  modos, syscalls) → **2 procesos e hilos** → **3 planificación** → **4 sincronización** →
  **5 deadlock**; en 1C2025 el orden se mezcla pero entran los 5 bloques. **Desde 2C2025:
  7–8 multiple choice + 3 preguntas a desarrollar** (planificación/arquitectura,
  sincronización y deadlock).
- **Primer parcial — práctica:** _(completar: la fuente indexada no trae los ejercicios
  prácticos — planificación con diagrama, semáforos, banquero…)_
- **Segundo parcial:** _(completar cuando se indexen los exámenes de `segundo-parcial/examenes/`)_
- **Final:** _(completar)_

## Temario por evaluación

Según el calendario público de la cátedra (clases 2026-08-12 → 2026-11-28):

- **Primer parcial:** arquitectura de computadoras + introducción a SO, procesos e hilos,
  planificación (inicial y avanzada), sincronización (inicial y avanzada) y **deadlock**
  (unidad 6: entra en los 19 teóricos indexados).
- **Segundo parcial:** memoria real, memoria virtual, file system.

## Fuentes

- **Videos:** _(completar; o "no hay")_. Transcripciones cacheadas en `<eval>/apuntes/transcripts/`.
- **Documentos:** teoría de cátedra en `fuentes/` — unidades 1 y 2 (intro y arquitectura),
  3 (procesos e hilos), 4 (planificación), 5 (sincronización), 6 (deadlock) y cuadros
  comparativos (procesos vs. hilos, algoritmos de planificación, soluciones de sincro,
  tratamiento de deadlock). Calendario público de la cátedra
  (<https://calendar.google.com/calendar/embed?src=b7418500d5b3cd7ac4cdbc0bfef484ac9de73c6c2d4e6086e7e1ef1b3a41d6db%40group.calendar.google.com>);
  _(completar: PDFs de cátedra, libros, fotos en `fuentes/`)_.
- **Exámenes reales:** 1P — parte teórica de 19 instancias (2023–2025) desde el Notion público
  <https://s4n7i29.notion.site/Primer-Parcial-e88b16453e25830a8ed2819db776305a>, en
  `primer-parcial/examenes/INDICE.md`. Falta la parte práctica.

## Leyenda de tags (para `examenes/INDICE.md`)

**Arquitectura y SO:** `#Interrupciones` `#ModosEjecucion` `#Syscalls` `#CambioContexto`
`#EntradaSalida` `#ArquitecturaSO`

**Procesos e hilos:** `#Procesos` `#EstadosProceso` `#ImagenProceso` `#Hilos`
`#ProcesosVsHilos` `#Jacketing`

**Planificación:** `#Planificadores` `#AlgoritmosPlanificacion` `#Desalojo` `#Starvation`
`#ColasMultinivel`

**Sincronización:** `#CondicionCarrera` `#SeccionCritica` `#Semaforos` `#EsperaActiva`
`#InversionPrioridades`

**Deadlock:** `#Deadlock` `#CondicionesDeadlock` `#PrevencionDeadlock` `#EvasionDeadlock`
`#DeteccionDeadlock` `#Livelock`

**Transversales (forma de la consigna):** `#VoF` `#MultipleChoice` `#Diseno`
`#Pseudocodigo` `#CuadroComparativo`

## Estado del material

| Evaluación | Apuntes | INDICE | Estrategia | Poda | Plan | Registro | Flashcards | Machete | Simulacros |
|---|---|---|---|---|---|---|---|---|---|
| **Primer parcial (2026-10-03)** | — | ✅ 19 instancias (solo teoría) | — | — | — | ✅ (vacío) | — | — | — |
| Segundo parcial | — | pendiente | — | — | — | ✅ (vacío) | — | — | — |
| Final | — | pendiente | — | — | — | ✅ (vacío) | — | — | — |
