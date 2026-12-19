# Sistemas Operativos (SO)

- **Slug:** `sistemas-operativos`
- **Estado:** cursando
- **Año/cuatrimestre:** 2026 · 2do cuatrimestre (clases miércoles 18:30 y algunos sábados 14:00, según el calendario de la cátedra)
- **Carrera/facultad:** Ingeniería en Sistemas de Información · UTN.BA (plan K23, nivel 2)

## Evaluaciones

| Evaluación | Carpeta | Fecha | Estado |
|---|---|---|---|
| Primer parcial | `primer-parcial/` | 2026-10-03 | rendido · **aprobado con 7** |
| Segundo parcial | `segundo-parcial/` | 2026-11-21 | **no rendido** |
| 1er recuperatorio del 2º parcial | `segundo-parcial/` | 2026-12-15 | **desaprobado** |
| 2º recuperatorio del 2º parcial | `segundo-parcial/` | **febrero 2027** _(fecha a definir)_ | **próximo** |
| Final | `final/` | _(a definir)_ | pendiente |

> Conviven varias materias `cursando` (SO y Sintaxis y Semántica de los Lenguajes): las
> skills van a preguntar cuál usar cuando no se dé la ruta explícita. Historial: la
> regularidad de 2024 y 2025 quedó «ausente»; esta es la cursada vigente.

## Estructura del examen

- **Primer parcial** (39 exámenes 2017–2026 indexados en `primer-parcial/examenes/INDICE.md`):
  - **2017 → 1C2025:** teoría de **5 preguntas** (varias V/F A/B, justificando) + **3
    ejercicios** prácticos. Aprobación: 3 preguntas + 1,5 ejercicios.
  - **2C2025:** 7–8 multiple choice + 3 preguntas a desarrollar + 5 ejercicios.
  - **1C2026 (el formato vigente):** teoría parte 1 sin justificar (4 respuestas cortas + 4
    multiple choice) y parte 2 con **3 preguntas a desarrollar**; práctica parte 1 sin
    justificar (**2 ejercicios**) y parte 2 con **3 ejercicios a desarrollar**. Aprobación:
    **3 puntos teóricos + 3 prácticos**.
  - Orden temático de la teoría: arquitectura → procesos e hilos → planificación →
    sincronización → deadlock. Práctica: **planificación** (GANTT con ULTs/KLTs y jacketing,
    o deducir el algoritmo de un GANTT dado) + **sincronización con semáforos** (casi siempre
    un productor/consumidor «de la vida real» o una secuencia de impresión) + **deadlock**
    (banquero / detección con matrices / pseudocódigo que se traba).
- **Segundo parcial** (41 exámenes 2017–2026 indexados en `segundo-parcial/examenes/INDICE.md`):
  - **2017 → 1C2025:** 5 preguntas de teoría (1 o 2 son V/F) + 3 ejercicios. Aprobación: 3
    preguntas + 1,5 ejercicios.
  - **2C2025:** 7–8 single choice + 3 a desarrollar + 5 ejercicios.
  - **1C2026 (vigente):** teoría parte 1 sin justificar (2 preguntas de 4 ítems) y parte 2 con
    3 a desarrollar; práctica parte 1 sin justificar (1–2 ejercicios de 4 ítems) y parte 2 con
    3 a desarrollar. Aprobación: **3 puntos teóricos + 3 prácticos**.
  - Práctica típica: 1 de **EXT2** (tamaños máximos + accesos a bloques), 1 de **FAT** (cadena,
    tamaño de la tabla), 1 de **memoria virtual** (traza con Clock modificado / LRU o deducir
    el algoritmo) y 1 de **segmentación / segmentación paginada** (traducir direcciones). Muchos
    ejercicios integran memoria y FS. Planificación de disco, RAID y E/S (2017–2019) ya no entran.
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
- **Teoría del 2P** (Drive público de la cátedra,
  <https://drive.google.com/drive/folders/1gEY_yd0vze0LN7uEFe2njS74hfBPlgbW>, carpeta
  «Resúmenes», bajado el 2026-11-18): `unidad-7-memoria.pdf`, `unidad-7-2-buddy-system.pdf`,
  `unidad-8-memoria-virtual.pdf`, `unidad-9-file-system.pdf`, `unidad-9-2-implementaciones-fs.pdf`
  y los cuadros `cuadro-memoria`, `cuadro-algoritmos-de-sustitucion`, `cuadro-asignacion-de-bloques`,
  `cuadro-fat-ext`, `cuadro-softlinks-hardlinks`. Práctica de la cátedra: `ejercicios-fs-parcial.pdf`
  (resueltos de FS), `practica-avanzada-2do-parcial.pdf`, `practica-avanzada-memoria.pdf` y
  `preguntas-generales-2do-parcial.pdf` (dudas de alumnos). En el Drive también están las
  diapositivas (.pptx) de las clases 8 a 13 y planillas de práctica de FS.
- **Exámenes reales:** 1P — **39 PDFs** (2017-05-13 → 2026-07-04, teoría + práctica) en
  `primer-parcial/examenes/` con sus resoluciones de cátedra en `primer-parcial/examenes/resueltos/`,
  indexados en `primer-parcial/examenes/INDICE.md` (la teoría 2023–2025 también está en el Notion
  <https://s4n7i29.notion.site/Primer-Parcial-e88b16453e25830a8ed2819db776305a>). 2P — **41 PDFs**
  (2017-07-01 → 2026-07-14) en `segundo-parcial/examenes/` con sus resoluciones en `resueltos/`,
  indexados en `segundo-parcial/examenes/INDICE.md`. Teoría de memoria y FS en `fuentes/`
  (ver abajo).

## Leyenda de tags (para `examenes/INDICE.md`)

**Arquitectura y SO:** `#Interrupciones` `#ModosEjecucion` `#Syscalls` `#CambioContexto`
`#EntradaSalida` `#ArquitecturaSO`

**Procesos e hilos:** `#Procesos` `#EstadosProceso` `#ImagenProceso` `#Hilos`
`#ProcesosVsHilos` `#Jacketing`

**Planificación:** `#Planificadores` `#AlgoritmosPlanificacion` `#Desalojo` `#Starvation`
`#ColasMultinivel` `#Estimacion` (SJF/SRT con α) `#Gantt` (armar el diagrama)
`#GanttInverso` (deducir algoritmos / errores de un GANTT dado) `#Multiprocesador`
`#Metricas`

**Sincronización:** `#CondicionCarrera` `#SeccionCritica` `#Semaforos` `#EsperaActiva`
`#InversionPrioridades` `#SincronizarSemaforos` (sincronizar un pseudocódigo con semáforos)
`#SecuenciaImpresion` (forzar un orden: «MACARENA», «ALABAR»…) `#ProductorConsumidor`
`#ErroresSincronizacion` (encontrar errores / inicializar semáforos de una solución dada)

**Deadlock:** `#Deadlock` `#CondicionesDeadlock` `#PrevencionDeadlock` `#EvasionDeadlock`
`#Banquero` (matrices: estado seguro, peticiones) `#DeteccionDeadlock` `#GrafoAsignacion`
`#Livelock`

**Fuera de temario actual:** `#Filesystem` (sólo 2017)

### Tags del segundo parcial

**Memoria real:** `#Particiones` `#BuddySystem` `#Segmentacion` `#Paginacion`
`#SegmentacionPaginada` `#Fragmentacion` `#Compactacion` `#AlgoritmosUbicacion`
`#DireccionesLogicas` `#TraduccionDirecciones` `#PaginacionJerarquica` `#TablaInvertida` `#TLB`
`#CompartirMemoria` `#TamaniosMemoria`

**Memoria virtual:** `#MemoriaVirtual` `#PageFault` `#Thrashing` `#AsignacionSustitucion`
`#AlgoritmosReemplazo` `#ClockModificado` `#Clock` `#LRU` `#FIFO` `#DeducirAlgoritmo`
`#Localidad` `#BitsTablaPaginas`

**File systems:** `#FAT` `#EXT2` `#AccesosBloques` `#TamaniosFS` `#TablaFAT`
`#AsignacionBloques` `#Links` `#Permisos` `#ArchivosAbiertos` `#Locks` `#ArchivosMapeados`
`#EspacioLibre` `#FCB` `#Directorios` `#DisenoInodo` `#MigracionFS` `#Swap`

**Fuera de temario actual (2P):** `#PlanificacionDisco` `#RAID` `#EntradaSalida` `#Deadlock`

**Transversales extra:** `#Integrador` (mezcla memoria y FS)

**Transversales (forma de la consigna):** `#VoF` `#MultipleChoice` `#RespuestaCorta`
`#Diseno` (proponer algoritmo/arquitectura) `#Pseudocodigo` `#CuadroComparativo`

## Estado del material

| Evaluación | Apuntes | INDICE | Estrategia | Poda | Plan | Registro | Flashcards | Machete | Simulacros |
|---|---|---|---|---|---|---|---|---|---|
| **Primer parcial (2026-10-03)** | — | ✅ 39 exámenes (2017–2026) | ✅ (2026-09-30) | — | — | ✅ (vacío) | — | — | — |
| **Segundo parcial (recuperatorio 2026-12-15)** | — | ✅ 41 exámenes (2017–2026) | ✅ (2026-11-16) | — | ✅ (2026-12-09) | ✅ (vacío) | — | — | — |
| Final | — | pendiente | — | — | — | ✅ (vacío) | — | — | — |

## Trabajo práctico 2C2026 (EntrenadOS)

Fuente: enunciado v1.0 (publicado 2026-08-25), Google Doc de la cátedra. Inicio 2026-08-25.
Inscripción de grupos cerró 2026-09-05; cambios de grupo 2026-09-13 a 2026-10-24 (un solo cambio por alumno).

| Hito | Fecha |
|---|---|
| Check de control 1: conexiones y serialización | 2026-09-12 |
| Check de control 2: planificación y ejecución básica | 2026-10-10 |
| Check de control 3: memoria, paginación, servicios y storage | 2026-10-31 |
| Check de control 4: storage, filesystem y persistencia | 2026-11-14 |
| Entrega final 1 | 2026-11-28 |
| Entrega final 2 | 2026-12-12 |
| Entrega final 3 | 2026-12-19 — ✅ TP aprobado; falta rendir el coloquio individual (fecha sin informar) |
