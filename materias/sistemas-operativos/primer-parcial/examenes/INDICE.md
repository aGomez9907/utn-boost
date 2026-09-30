# Índice de parciales — Primer Parcial SO

> **Para qué sirve:** este archivo es la **única representación textual** de los primeros
> parciales de Sistemas Operativos (39 exámenes, 2017 → 2026). Los PDFs tienen capa de texto,
> pero los GANTT, grafos y tablas no se extraen bien: acá quedan los enunciados curados, con
> los datos de las tablas cuando se pudieron leer. Para cualquier análisis (frecuencias,
> simulacros, plan) se grepea **este archivo**, nunca se re-leen los PDFs.
>
> **Cómo buscar** (desde esta carpeta, `examenes/`):
> ```bash
> grep -n "#SincronizarSemaforos" INDICE.md   # todos los ejercicios de sincronizar con semáforos
> grep -n "#GanttInverso" INDICE.md           # "dado este GANTT, ¿qué algoritmo usa?"
> grep -n "#Banquero" INDICE.md               # evasión con matrices (estado seguro, peticiones)
> grep -n "#PrevencionDeadlock" INDICE.md     # la pregunta teórica más repetida
> grep -n "^## " INDICE.md                    # listar los 39 exámenes por fecha
> grep -n "RECICLADO" INDICE.md               # ítems repetidos entre fechas
> ```
> **Mantenimiento:** al agregar un parcial nuevo, sumá su sección con los mismos tags y
> regenerá el índice inverso del final (se calcula desde las secciones).

## Estructura del examen (cómo evolucionó)

| Período | Teoría | Práctica | Aprobación |
|---|---|---|---|
| **2017 → 1C2025** | 5 preguntas «responda brevemente, justifique» (varias son V/F A/B) | **3 ejercicios** | 3 preguntas + 1,5 ejercicios |
| **2C2025** | 7–8 **multiple choice** + 3 a desarrollar | **5 ejercicios** a desarrollar | _(no figura en el texto extraído)_ |
| **1C2026** | **Parte 1** (sin justificar): 1 pregunta de 4 respuestas cortas + 1 de 4 multiple choice · **Parte 2**: 3 a desarrollar | **Parte 1** (sin justificar): 2 ejercicios · **Parte 2**: 3 a desarrollar | **3 puntos teóricos + 3 prácticos** |

- **Orden temático de la teoría** (estable 2022–2024): 1 arquitectura (interrupciones, modos,
  syscalls) → 2 procesos e hilos → 3 planificación → 4 sincronización → 5 deadlock.
- **Orden temático de la práctica** (3 ejercicios, 2022–1C2025): casi siempre **Ej1
  planificación** (GANTT con ULTs/KLTs, jacketing, o deducir el algoritmo de un GANTT) →
  **Ej2 sincronización** (sincronizar pseudocódigo con semáforos) → **Ej3 deadlock**
  (banquero / detección con matrices / pseudocódigo que se traba). Desde 2C2025, con 5
  ejercicios, entran 2 de planificación, 2 de sincronización y 1 de deadlock (a veces mezclado
  con planificación).
- **2017:** el 1P incluía **filesystem** (FAT/UFS). Ya no entra: esos ítems se marcan
  `#Filesystem` y quedan fuera del análisis.
- La teoría de 2023–2025 coincide con el Notion público
  (<https://s4n7i29.notion.site/Primer-Parcial-e88b16453e25830a8ed2819db776305a>), que usa
  códigos tipo `P1-1C2023TM-3T`. Resoluciones de cátedra de cada examen en `resueltos/`.

## Leyenda de tags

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

**Transversales (forma de la consigna):** `#VoF` `#MultipleChoice` `#RespuestaCorta`
`#Diseno` (proponer algoritmo/arquitectura) `#Pseudocodigo` `#CuadroComparativo`

> Convención: teoría `- **Tn)**` (V/F partidos `**TnA)**`/`**TnB)**`; multiple choice
> `**MCn)**` con opciones separadas por « · »; desarrollo `**Dn)**`); práctica `- **Pn)**`.
> «≈» = dato leído de un texto mal extraído; `(tabla/GANTT en el PDF)` = el diagrama no se
> pudo transcribir.

---

## 2017-05-13 · `2017-05-13_Parcial-TM.pdf`

- **T1)** Explique por qué las syscalls deben realizar un cambio a modo kernel. ¿Qué sucedería si la llamada se mantuviera en modo usuario durante toda su ejecución? → #Syscalls #ModosEjecucion
- **T2)** Explique por qué un proceso suspendido no siempre está a la espera de un evento. → #EstadosProceso
- **T3)** SO bancario: procesos financieros a primera hora que deben terminar lo antes posible + procesos que atienden clientes virtualmente con pequeñas E/S durante la jornada. Algoritmo de planificación (configuración de colas, transiciones y al menos dos criterios para evaluarlo). → #ColasMultinivel #Diseno
- **T4)** Cómo funcionan los semáforos bloqueantes (ventajas y desventajas). ¿Cómo implementa el SO la mutua exclusión sobre la «variable semáforo»? → #Semaforos #EsperaActiva
- **T5)** Describa la estrategia de detección y recupero de deadlock y mencione al menos dos desventajas. → #DeteccionDeadlock
- **P1)** 4 procesos (P1 y P4 en t=0, P2 en t=2, P3 en t=3); un proceso que toma un procesador sigue en él. Del GANTT: cuántos procesadores hay, qué algoritmo usan, qué tipos de hilos tiene cada proceso, qué algoritmo usa cada biblioteca de ULTs, si las E/S pasan por la biblioteca, cuántos dispositivos de E/S hay, si hay simultaneidad de eventos (GANTT en el PDF). → #GanttInverso #Multiprocesador #Hilos
- **P2)** Proceso que crea hilos `f_roles` / `f_usuarios` y tres servicios (Usuarios, Roles, Transacciones) que comparten `usuario`, `roles`, `rol_autorizado`, `transacciones`: sincronizar para que las variables compartidas estén cargadas antes de que cada hilo las use. → #SincronizarSemaforos #Hilos
- **P3)** Evasión: peticiones máximas y asignaciones de P1–P4 sobre R1–R4; si P1 pide 1 R1 + 1 R2 y se le asigna: (1) vector mínimo de recursos totales; (2) proponer una petición que el SO no otorgaría aunque haya recursos. → #Banquero #EvasionDeadlock **[RECICLADO — mismas matrices en 2017-05-13 TT P3; misma consigna en 2022-10-15 TM P3]**

## 2017-05-13 · `2017-05-13_Parcial-TT.pdf`

- **T1)** Defina syscall. ¿Qué relación tiene con los modos de ejecución y las instrucciones privilegiadas? → #Syscalls #ModosEjecucion
- **T2)** ¿En qué situaciones convendría usar ULTs en lugar de KLTs? Mencione dos atributos propios del TCB. → #Hilos #ProcesosVsHilos
- **T3)** Implicancias de usar un planificador de corto plazo sin desalojo en sistemas de tiempo compartido. → #Desalojo
- **T4)** Cómo funcionan los semáforos con espera activa (ventajas y desventajas). → #Semaforos #EsperaActiva
- **T5)** En evasión (banquero), ¿qué significa estado seguro? ¿Podría el sistema quedar en estado inseguro? → #EvasionDeadlock
- **P1)** SJF sin desalojo con estimación α = 0,4; P1 (KLT A, KLT B en Ready) y P2 (KLT C llega 8, KLT D llega 17), con estimados/reales anteriores; tras la E/S de KLT C el SO finaliza P2. GANTT con interrupciones; ¿fueron adecuadas las decisiones del planificador? (tabla en el PDF). → #Gantt #Estimacion #AlgoritmosPlanificacion
- **P2)** «Chano» maneja: cuatro procesos (pies y manos) con frenar/embrague/acelerador/cambio/anteojos/volante; no frenar con ambos pies ni acomodarse los anteojos con ambas manos; orden embrague → cambio → volante (izq.) → soltar embrague → acelerador. Sincronizar sin deadlock ni starvation. → #SincronizarSemaforos
- **P3)** Evasión con las mismas matrices que el TM y totales (2,2,4,5): (1) ¿se asigna 1 R1 + 1 R2 a P1? (2) sin evasión y tomando las máximas como peticiones actuales, ¿hay deadlock? → #Banquero #EvasionDeadlock #DeteccionDeadlock **[RECICLADO]**

## 2017-05-27 · `2017-05-27_Recuperatorio-TM.pdf`

- **T1)** Todos los pasos cuando, ejecutando un proceso, llega una interrupción de fin de E/S de otro proceso bloqueado. → #Interrupciones #CambioContexto #EstadosProceso
- **T2A)** V/F: Usar KLTs en lugar de procesos, a pesar de su switcheo más rápido, puede generar problemas de memory leaks. → #ProcesosVsHilos #VoF
- **T2B)** V/F: Con jacketing en la biblioteca de ULTs, es lo mismo usar ULTs que KLTs. → #Jacketing #Hilos #VoF
- **T3)** Ejemplos para las transiciones Running→Ready, Suspended/Ready→Ready, Ready→Exit, Ready→Blocked. → #EstadosProceso #Planificadores **[RECICLADO — vuelve en 2026-07-04 R1 TM T3]**
- **T4)** ¿Qué problema resuelve la mutua exclusión? Ejemplo en pseudocódigo y sincronizarlo con dos estrategias distintas. → #CondicionCarrera #SeccionCritica #Pseudocodigo
- **T5)** Explique en detalle la prevención del interbloqueo. → #PrevencionDeadlock
- **P1)** SO con FIFO + biblioteca ULT con SJF sin desalojo (E/S de P1 vía biblioteca); en t=10 KLT D finaliza sin liberar recursos. GANTT, instantes de fin (justificar si alguno no termina), simultaneidad de eventos (tabla en el PDF). → #Gantt #Hilos
- **P2)** Peter y amigos cuentan palabras en libros: Peter+amigos (5), Distribuidor de búsquedas (M), Contador (N); hasta 10 búsquedas a la vez; resultados parciales sólo cuando están todos. Sincronizar. → #SincronizarSemaforos #ProductorConsumidor
- **P3)** Banquero con Máx/Asig de P1–P5 y recursos máximos (6, 8, 12, 12): ¿estado seguro? ¿se acepta que P2 pida 2 R2? secuencias / ¿otorgarlo produce deadlock? → #Banquero #EvasionDeadlock

## 2017-05-27 · `2017-05-27_Recuperatorio-TT.pdf`

- **T1)** ¿En qué consiste el ciclo de instrucción? ¿Puede surgir una interrupción como consecuencia de dicho ciclo? Ejemplo. → #Interrupciones
- **T2)** ¿Qué comparten un proceso padre y un hijo? ¿Y dos hilos del mismo proceso? → #Procesos #Hilos #ImagenProceso
- **T3)** Compare FIFO, RR y SJF en equidad, overhead y starvation. → #AlgoritmosPlanificacion #Starvation #CuadroComparativo
- **T4)** Requisitos mínimos y deseables de la mutua exclusión; dos ventajas de los semáforos sobre soluciones de software. → #SeccionCritica #Semaforos #EsperaActiva
- **T5)** Condiciones necesarias y suficientes del interbloqueo. → #CondicionesDeadlock
- **P1)** Biblioteca ULT con RR q=2 + SO con SJF con desalojo; P1–P4 (llegadas 0, 2, 3, 6). GANTT; instantes en que interviene el planificador de corto y/o largo plazo; qué estados del diagrama de 7 se usaron y cuáles no. → #Gantt #Planificadores #EstadosProceso
- **P2)** Escribir en pseudocódigo `wait(sem, qty)`, `signal(sem, qty)` y `try_wait(sem, qty)` (no bloqueante), evitando condiciones de carrera sobre el propio semáforo. → #Semaforos #Pseudocodigo **[RECICLADO — idea que vuelve en 2026-07-04 R1 TM T4]**
- **P3)** Detección con matrices (en el PDF): qué procesos están en deadlock; con P3 de alta prioridad, mejor y peor orden de finalización para recuperarse. → #DeteccionDeadlock

## 2017-10-07 · `2017-10-07_Parcial-TM.pdf`

- **T1)** Diferencias entre algoritmos con y sin desalojo; en qué sistemas usaría cada uno. → #Desalojo #AlgoritmosPlanificacion
- **T2A)** V/F: Si se estaba ejecutando una syscall y ocurre una interrupción se esperará a que finalice para atenderla, por ser código del SO. → #Interrupciones #Syscalls #VoF **[RECICLADO — idéntico a 2025-06-14 R1 TM T1A]**
- **T2B)** V/F: Una de las mayores desventajas de los microkernels es su problema de performance. → #ArquitecturaSO #VoF
- **T3)** Operaciones y estructuras a modificar al crear un archivo y un hardlink (UFS); qué más cambia si un proceso lo abre en lectura. → #Filesystem
- **T4)** Por qué los semáforos cumplen las condiciones de una buena solución a la sección crítica; cómo logra el SO que wait y signal sean atómicas. → #Semaforos #SeccionCritica **[RECICLADO — vuelve en 2025-05-24 TM T3 y 2026-05-16 TM T4]**
- **T5)** Operaciones asociadas al cambio de un KLT a otro del mismo proceso. → #Hilos #CambioContexto
- **P1)** RR Q=2 + ULTs con SJF sin desalojo; KLT1 (ULTA 0/4/1/2, ULTB 0/2/2/4, ULTC 0/3/2/2), KLT2-ULTD 2/5/3/2, KLT3-ULTE 4/3/1/3 (arribo/CPU/IO/CPU); E/S vía biblioteca. GANTT; ¿desde cuándo cambia con jacketing? → #Gantt #Hilos #Jacketing
- **P2)** FAT32 de 8 GiB y UFS (256 punteros por bloque, bloques de 8 KiB, 10 directos + 1 indirecto simple + 1 doble): bloques de un archivo de 15 MiB, accesos, si entra otro archivo de 8.574.205.940 bytes. → #Filesystem
- **P3)** Cajero automático de cheques: Usuario (N), Cajero (1), Lector de cheques (1), Contadora de billetes (1), variables globales `lectura` y `rta`. Sincronizar. → #SincronizarSemaforos

## 2017-10-07 · `2017-10-07_Parcial-TT.pdf`

- **T1)** ¿Qué es starvation en planificación? Dos algoritmos con desalojo que la sufran y cómo solucionarla. → #Starvation #AlgoritmosPlanificacion
- **T2A)** V/F: Los wrappers de las syscalls permiten que se realice el cambio de modo de user a kernel. → #Syscalls #ModosEjecucion #VoF
- **T2B)** V/F: Nunca puede ocurrir un cambio de contexto sin realizar cambio de proceso. → #CambioContexto #VoF
- **T3)** ¿Sería eficiente intentar detectar un bug de condición de carrera debugueando? → #CondicionCarrera
- **T4)** Ventajas y desventajas de ULTs frente a KLTs. → #Hilos
- **T5)** Formas de administración de bloques libres en un filesystem. → #Filesystem
- **P1)** FAT16 (clusters de 4 KiB) y UFS (direcciones de 64 bits, bloques de 1 KiB, 2 directos + indirecto simple, doble y triple); archivo con bloques 5-4-8: tabla FAT/inodo, expansión a 1 MiB, tamaño máximo real con partición de 512 MiB. → #Filesystem
- **P2)** RR Q=3 + ULTs con SJF con desalojo; KLT1-ULT1 0/4/2/3, KLT2-ULT2 1/2/1/4, KLT3-ULT3.1 2/4/1/1, KLT3-ULT3.2 3/2/2/2; en t=14 el SO finaliza KLT3; syscalls directas al SO. GANTT; instantes de process/context switch. → #Gantt #Hilos #CambioContexto
- **P3)** Banda: Saxo (5), Bajo, Guitarra, Piano; primero un saxo, el bajo responde cada melodía, luego guitarra o piano alternándose; los saxos no más de tres melodías seguidas sin bajo. Sincronizar sólo con semáforos. → #SincronizarSemaforos #SecuenciaImpresion

## 2018-05-19 · `2018-05-19_Parcial-TM.pdf`

- **T1)** ¿Es consciente el proceso de quedar bloqueado o continuar? Explique. → #EstadosProceso #Syscalls
- **T2)** Dos formas de prevenir deadlock atacando: a) retención y espera; b) sin desalojo. → #PrevencionDeadlock #CondicionesDeadlock
- **T3)** ¿Qué problema resuelve un semáforo mutex? ¿Otra forma de resolverlo? Si su valor es negativo, ¿qué implica? → #Semaforos #SeccionCritica **[RECICLADO — «valor −2» vuelve en 2026-07-04 R1 TM T1d]**
- **T4A)** V/F: Los semáforos, aún bien usados, pueden generar problemas con planificadores por prioridades. → #InversionPrioridades #Semaforos #VoF **[RECICLADO — vuelve como MC en 2026-07-04 R1 TM]**
- **T4B)** V/F: Tanto prevención como detección y recuperación podrían generar starvation. → #PrevencionDeadlock #DeteccionDeadlock #Starvation #VoF
- **T5)** Cómo afecta el tamaño del quantum; ¿igual en RR que en VRR? → #AlgoritmosPlanificacion
- **P1)** Procesos que imprimen R, B, A, L: generar infinitamente «ALABAR» sólo con semáforos. → #SecuenciaImpresion #SincronizarSemaforos
- **P2)** Tres colas de Ready: nuevos a la intermedia (RR Q=2), fin de quantum → FIFO (menor), FIFO desalojable, quien no consumió su quantum vuelve de E/S a la de mayor prioridad con el quantum restante (tipo VRR); biblioteca FIFO. GANTT; cambios con SJF en la biblioteca o con todos KLT (tabla en el PDF). → #ColasMultinivel #Gantt #Hilos
- **P3)** «Estás de guardia»: peticiones actuales y asignaciones de P1–P6 sobre R1–R5, totales [4, 4, 2, 3, 4]: qué procesos no están en el problema a simple vista, algoritmo de detección, decisión de recupero, mínimos recursos a agregar. → #DeteccionDeadlock

## 2018-05-19 · `2018-05-19_Parcial-TT.pdf`

- **T1)** Compare RR, VRR y HRRN en overhead, monopolización de CPU y starvation. → #AlgoritmosPlanificacion #Starvation #CuadroComparativo **[RECICLADO — es el cuadro comparativo del Notion]**
- **T2)** ¿Quiénes pueden crear o finalizar procesos y cómo? ¿Qué le pasa al hijo si el padre finaliza inesperadamente? → #Procesos
- **T3)** Condiciones necesarias y suficientes de deadlock; desventajas de detección y recupero. → #CondicionesDeadlock #DeteccionDeadlock
- **T4A)** V/F: Utilizar un semáforo implica un cambio de modo. → #Semaforos #ModosEjecucion #VoF
- **T4B)** V/F: El planificador de corto plazo modifica el grado de multiprogramación. → #Planificadores #VoF
- **T5)** Qué ocurre cuando se invoca una syscall desde modo usuario y cómo se atiende. → #Syscalls #ModosEjecucion
- **P1)** Dos instancias del mismo proceso, RR Q=2; biblioteca SJF sin desalojo que replanifica tras E/S. GANTT con ULTs (instancias en t=0 y t=1); cambios con FIFO en la biblioteca o con jacketing (tabla en el PDF). → #Gantt #Hilos #Jacketing
- **P2)** Melodía RE#×4, DO#×2, SOL, SOL# con 4 hilos saxo; b) hasta 3 procesos tocando a la vez, ajustable por un proceso extra. → #SecuenciaImpresion #SincronizarSemaforos **[RECICLADO — textual en 2026-07-04 R1 TT P4]**
- **P3)** Tres procesos piden A, B, C en órdenes distintos: secuencia con deadlock de los tres + grafo; dos soluciones por prevención. → #Deadlock #PrevencionDeadlock #GrafoAsignacion

## 2019-05-11 · `2019-05-11_Parcial-TM.pdf`

- **T1)** Compare HRRN, SJF con y sin desalojo: criterio de selección, desalojo, penalización cortos/largos, overhead, starvation. → #AlgoritmosPlanificacion #Starvation #CuadroComparativo
- **T2)** Tipos de semáforos y qué resuelve cada uno; productor/consumidor con buffer infinito. → #Semaforos #ProductorConsumidor
- **T3)** Con modos de ejecución: a) forma correcta de operar sobre el HW; b) forma incorrecta y por qué no se permite. → #ModosEjecucion #Syscalls **[RECICLADO — textual en 2025-05-24 TM T1]**
- **T4A)** V/F: Ante un deadlock suele ser buena solución matar a todos los procesos involucrados. → #DeteccionDeadlock #VoF
- **T4B)** V/F: Con evasión podría ocurrir deadlock si todos piden lo máximo. → #EvasionDeadlock #VoF
- **T5)** Cómo el planificador de corto plazo puede generar una condición de carrera; solución sin soporte del SO para multiprocesador. → #CondicionCarrera #EsperaActiva
- **P1)** VRR Q=3 + biblioteca SJF sin desalojo; KLT1-ULT1 3/7, KLT2-ULT2 1/3/3/3, KLT3-ULT3.1 0/1/2/2, ULT3.2 1/1/2/2. GANTT; cambios con RR (mismo Q) y con jacketing. → #Gantt #Hilos #Jacketing
- **P2)** Evasión: matrices de necesidad y asignación P1–P4: vector mínimo de recursos totales; con peticiones P1 1R1, P4 1R2, P4 1R3 (la 3ª no se asigna), ¿cambia? → #Banquero #EvasionDeadlock
- **P3)** Supermercado: 20 canastos, 2 cajeros, caja fuerte compartida, `saldo_actual`. Sincronizar sólo con semáforos. → #SincronizarSemaforos

## 2019-05-11 · `2019-05-11_Parcial-TT.pdf`

- **T1)** Diferencia entre syscall y función wrapper; cuándo usar cada una. → #Syscalls **[RECICLADO — vuelve en 2024-05-18 TM T1]**
- **T2)** Diferencias entre prevención y detección de deadlock; cuándo usar cada una. → #PrevencionDeadlock #DeteccionDeadlock
- **T3)** Defina sección crítica y sus condiciones; ejemplo de soluciones hardware dentro de wait/signal. → #SeccionCritica #EsperaActiva #Semaforos
- **T4A)** V/F: Con semáforos en ULTs no hace falta cambio de modo para wait/signal. → #Semaforos #Hilos #ModosEjecucion #VoF
- **T4B)** V/F: Compartir memoria entre procesos o KLTs necesita al SO; entre ULTs no. → #Hilos #ImagenProceso #VoF
- **T5)** Eventos que tienen en cuenta los algoritmos con desalojo para re-planificar; por qué los sin desalojo no. → #Desalojo **[RECICLADO — textual en 2023-07-25 R1 T2]**
- **P1)** Mate: Peter (frasco premium propio), N compañeros (frasco compartido), despolvillador compartido, Llenador que llena ambos frascos cuando se vacían (20 recargas cada uno). Sincronizar. → #SincronizarSemaforos #ProductorConsumidor
- **P2)** P1 (KLT1, KLT2) llega en 0 y P2 (KLT3) en 1; del GANTT: algoritmos posibles, instantes de context/mode switch; agregar un proceso en t=2 (CPU 1, IO 1, CPU 2) y rehacer (GANTT en el PDF). → #GanttInverso #CambioContexto
- **P3)** Detección: disponibles RA=RB=RD=0, RC=RE=1; asignados y solicitudes de P1–P6: deadlock y procesos, grafo, recupero eliminando uno por prioridad. → #DeteccionDeadlock #GrafoAsignacion

## 2022-05-21 · `2022-05-21_Parcial-TM.pdf`

- **T1A)** V/F: La atención de una interrupción implica al menos un cambio de modo y un cambio de contexto, independientemente de qué se esté ejecutando. → #Interrupciones #ModosEjecucion #CambioContexto #VoF **[RECICLADO]**
- **T1B)** V/F: Una syscall implica al menos un cambio de modo y un cambio de contexto. → #Syscalls #ModosEjecucion #VoF **[RECICLADO]**
- **T2)** Ventajas de combinar KLTs con ULTs en un proceso; ¿puede el SO forzar jacketing en todos los ULTs? → #Hilos #Jacketing
- **T3)** Por qué un proceso suspendido puede no esperar un evento; cómo un bloqueado llega a suspendido. → #EstadosProceso #Planificadores **[RECICLADO — 2017-05-13 TM T2]**
- **T4)** ¿Conviene un mutex para acceder a una constante global en un proceso multihilo? → #SeccionCritica #Semaforos
- **T5)** Con detección, al pedir 2 recursos en orden estricto bajan los deadlocks: ¿por qué? ¿Se puede aplicar fácil a todo el sistema? → #PrevencionDeadlock #DeteccionDeadlock
- **P1)** SJF con desalojo (α = 0,5); K1 con biblioteca FIFO (UA t0, UB t1, UC t6), K2 t1, K3 t2; estimados iniciales K1=5, K2=3, K3=1. Indicar 4 errores del GANTT dado (GANTT en el PDF). → #GanttInverso #Estimacion #Hilos
- **P2)** Censo: Habitantes (N), Censistas (4), Web INDEC (1); `llenarFormulario()` no es thread-safe; el censista visita a un habitante puntual y le pide el código. Sincronizar. → #SincronizarSemaforos
- **P3)** Banquero: máximos y asignados P1–P5, totales [12, 12, 8, 6]; ¿estado seguro? ¿se aceptan P3: 2 R4 y P2: 1 R4? ¿rechazar implica deadlock? → #Banquero #EvasionDeadlock

## 2022-05-21 · `2022-05-21_Parcial-TT.pdf`

- **T1)** Paso a paso: un proceso escribe por error una variable de otro proceso; ¿y si lo hace el SO? → #ModosEjecucion #Interrupciones #ImagenProceso
- **T2)** Compare prevención, evasión y detección en posibilidad de deadlock, overhead y limitaciones de solicitud/asignación. → #PrevencionDeadlock #EvasionDeadlock #DeteccionDeadlock #CuadroComparativo **[RECICLADO]**
- **T3)** Procesos con mutua exclusión bien hecha con un semáforo: ¿pueden sufrir deadlock? ¿inanición si el orden de desbloqueo no está garantizado? → #Semaforos #Starvation #Deadlock
- **T4A)** V/F: Un ULT podría estar «Running» mientras su proceso está «Ready». → #Hilos #EstadosProceso #VoF **[RECICLADO]**
- **T4B)** V/F: Un microkernel permite agregar funcionalidades sin recompilar, pero es menos tolerante a fallos. → #ArquitecturaSO #VoF
- **T5)** Compare SJF sin desalojo, HRRN y VRR en aging, starvation y prioridad a CPU bound / E/S bound. → #AlgoritmosPlanificacion #Starvation #CuadroComparativo
- **P1)** 2 KLTs de 2 procesos con 2 ULTs cada uno, ráfagas de CPU y E/S a «COMPR» y «ROUTER»; ULTs y E/S FIFO; VRR q=2; un procesador. GANTT con las E/S pasando y sin pasar por la biblioteca (tabla en el PDF). → #Gantt #Hilos #Jacketing
- **P2)** Traders UST/LUNA (varios) y dos Arbitradores que se turnan; máximo 20 operaciones pendientes. Sincronizar. → #SincronizarSemaforos #ProductorConsumidor
- **P3)** Detección: solicitudes y asignados de 5 procesos, totales 3-3-3-3; procesos en deadlock, recupero terminando los que menos tiempo ejecutaron, otro criterio de orden. → #DeteccionDeadlock

## 2022-07-18 · `2022-07-18_Recuperatorio.pdf`

- **T1)** Peter reemplaza funciones del lenguaje por syscalls: corre más rápido pero no funciona en otra PC. ¿Por qué? ¿Más, menos o igual cambios de modo? → #Syscalls #ModosEjecucion **[RECICLADO — vuelve en 2025-06-14 R1 TT T1]**
- **T2)** Varias instancias con recursos compartidos: primero nada, luego mutua exclusión por software, luego semáforos. ¿Qué se solucionó y mejoró en cada cambio? → #CondicionCarrera #EsperaActiva #Semaforos
- **T3)** Colas multinivel para un teléfono: apps abiertas sobre background, llamadas siempre en primer plano, minería en tiempo ocioso. → #ColasMultinivel #Diseno
- **T4A)** V/F: Los procesos hijos comparten el heap con su padre. → #Procesos #ImagenProceso #VoF
- **T4B)** V/F: Un proceso con ULTs aprovecha mejor el quantum que con KLTs. → #Hilos #VoF
- **T5)** En el banquero, ¿qué es estado seguro? ¿Existe en detección? → #EvasionDeadlock #DeteccionDeadlock
- **P1)** RR Q=2; P1 con KLT1.1 (0/3/1/5) y KLT1.2 (1/1/2/1); P2 con biblioteca FIFO: ULT2.1 sin jacketing (2/3/1/2), ULT2.2 con jacketing (3/1/1/1). GANTT; cambios si los hilos de P2 fueran KLT o los de P1 ULT. → #Gantt #Hilos #Jacketing
- **P2)** Batería: bombo, 3 golpes de hi-hat, cerrar hi-hat, 8 golpes, abrir; nunca golpear con ambas manos a la vez. Sincronizar; ¿convienen semáforos con espera activa en multiprocesador? → #SecuenciaImpresion #SincronizarSemaforos #EsperaActiva
- **P3)** Banquero: máximas y asignados P1–P4, totales 4-3-4-3, disponibles 2-1-1-0: ¿estado seguro? ¿se asigna 1 R1 a P2? → #Banquero #EvasionDeadlock

## 2022-10-15 · `2022-10-15_Parcial-TM.pdf`

- **T1)** ¿Cuántos cambios de modo implica como mínimo un wrapper? ¿De qué depende el total? → #Syscalls #ModosEjecucion
- **T2)** V/F: Atender una interrupción anidada implica un cambio de contexto y un cambio de modo. → #Interrupciones #CambioContexto #ModosEjecucion #VoF
- **T3)** Tres algoritmos que prioricen ráfagas cortas; ¿cómo conoce el SO la próxima ráfaga? → #AlgoritmosPlanificacion #Estimacion
- **T4)** Estrategias para lograr la mutua exclusión, indicando cuáles generan espera activa. → #SeccionCritica #EsperaActiva
- **T5)** Respirador artificial: estrategias válidas y no válidas para deadlock; ¿influye no tolerar overhead? → #PrevencionDeadlock #EvasionDeadlock #DeteccionDeadlock #Diseno **[RECICLADO — textual en 2023-12-19 R2 T5]**
- **P1)** RR Q=4, 2 procesos, uno con biblioteca SJF con desalojo que maneja sus E/S. GANTT; ¿cuándo cambia con jacketing? ¿y si ambos usaran ULTs? (tabla en el PDF). → #Gantt #Hilos #Jacketing
- **P2)** Despacho de cajas: robots de almacén (N), robots distribuidores (M), camiones (4); plataforma de 5 cajas; 25 cajas por destino y cada camión sale cuando tiene todas. Sincronizar. → #SincronizarSemaforos #ProductorConsumidor
- **P3)** Evasión: vector mínimo de recursos totales para satisfacer la nueva petición de P1 (1,1,0,0) (no menor a (2,2,4,4)); petición de P3 que el SO no otorgaría aunque haya recursos (matrices en el PDF). → #Banquero #EvasionDeadlock **[RECICLADO — consigna de 2017-05-13 TM P3]**

## 2022-10-15 · `2022-10-15_Parcial-TT.pdf`

- **T1)** Modos de ejecución; eventos que generan un cambio a modo kernel. → #ModosEjecucion #Interrupciones #Syscalls
- **T2)** Con KLTs nativos: qué atributos van sólo en el PCB y cuáles en el TCB (2 ejemplos c/u); ¿puede un hilo leer su TCB? → #Hilos #Procesos
- **T3A)** V/F: Si una biblioteca de ULTs usa un algoritmo sin desalojo y las E/S llaman directo a syscalls, es imposible un thread switch sin que un hilo finalice. → #Hilos #Syscalls #VoF **[RECICLADO — textual en 2023-12-19 R2 T3B]**
- **T3B)** V/F: Un semáforo con espera activa es menos performante en todos los casos. → #EsperaActiva #VoF **[RECICLADO]**
- **T4)** En detección y recuperación, acciones para solucionar un deadlock y criterios para elegir víctimas. → #DeteccionDeadlock **[RECICLADO — vuelve en 2025-12-02 R1 D3]**
- **T5)** ¿Por qué los semáforos necesitan soporte del SO? ¿Qué los diferencia de una solución de software? → #Semaforos #EsperaActiva **[RECICLADO — vuelve en 2026-07-04 R1 TT T5]**
- **P1)** RR Q=4; PA con biblioteca SJF con desalojo y E/S por wrappers; PB con biblioteca FIFO y jacketing. GANTT; cambio si PA no usa wrappers; cambio con VRR Q=3 (tabla en el PDF). → #Gantt #Hilos #Jacketing
- **P2)** Máquina de peluches: mano derecha, mano izquierda, máquina, botón (5 pulsaciones, «Ready!», palanca, pinza); hueco compartido con otras máquinas. Sincronizar. → #SecuenciaImpresion #SincronizarSemaforos
- **P3)** Banquero: máximas y asignados P1–P4, totales 3-4-4-4: ¿estado seguro? ¿se satisface 1 R3 para P3? ¿y si P4 hubiera terminado antes? ¿por qué evasión es pesimista? → #Banquero #EvasionDeadlock

## 2022-12-06 · `2022-12-06_Recuperatorio.pdf`

- **T1)** Relación entre condición de carrera, sección crítica y exclusión mutua; dos técnicas para la exclusión mutua. → #CondicionCarrera #SeccionCritica
- **T2A)** V/F: Detección evita el deadlock analizando cada solicitud antes de asignar. → #DeteccionDeadlock #VoF
- **T2B)** V/F: Evitar la retención y espera puede producir baja utilización de recursos. → #PrevencionDeadlock #VoF
- **T3)** Ejemplo de syscall que termina bloqueando al proceso; ¿y si fuera no bloqueante? → #Syscalls #EstadosProceso
- **T4)** Utilidad de un máximo nivel de multiprogramación; consecuencias de valores muy bajos o muy altos. → #Planificadores
- **T5)** Por qué deshabilitar temporalmente interrupciones enmascarables; ¿debe ser sólo el SO? → #Interrupciones #EsperaActiva
- **P1)** RR q=3; P1 0/2/5/2/4/1, P2 1/8/1/5, P3 2/8. GANTT; NTT (normalized turnaround time) por proceso y cuál fue el más perjudicado; otro algoritmo que lo priorice. → #Gantt #Metricas #AlgoritmosPlanificacion
- **P2)** Banquero: asignaciones y máximas P1–P5, disponibles [1, X, 9, 4]: mínimo X para estado seguro; con ese X, ¿qué hace el SO si P2 pide 2 R2? → #Banquero #EvasionDeadlock
- **P3)** Guardia de hospital: Paciente (N), Recepción (1), Médico clínico (1), `atendido[20]`, ids 0–19. Completar la sincronización con valores iniciales. → #SincronizarSemaforos #ErroresSincronizacion

## 2023-05-20 · `2023-05-20_Parcial-TM.pdf`

- **T1)** Qué ocurre cuando un proceso ejecuta una syscall; ¿y si llega una interrupción durante la rutina? → #Syscalls #Interrupciones #ModosEjecucion #CambioContexto
- **T2A)** V/F: Un cambio de proceso entre procesos con ULTs no requiere modo kernel porque el cambio entre ULTs es en modo usuario. → #Hilos #CambioContexto #ModosEjecucion #VoF
- **T2B)** V/F: En multiprocesador es más performante usar KLTs que ULTs. → #Hilos #VoF
- **T3)** Proponer un algoritmo de corto plazo que optimice la espera promedio de los ordinarios (I/O bound, algunos con espera activa por un bug) y ejecute lo antes posible a los críticos; una CPU. → #ColasMultinivel #AlgoritmosPlanificacion #Diseno
- **T4)** Condición de carrera: concepto, ejemplo en pseudocódigo y por qué es difícil detectarla observando la ejecución. → #CondicionCarrera #Pseudocodigo **[RECICLADO]**
- **T5)** Compare evasión y detección y recupero en posibilidad de deadlock, overhead y flexibilidad de petición/asignación. → #EvasionDeadlock #DeteccionDeadlock #CuadroComparativo **[RECICLADO]**
- **P1)** Arribos K1→1, K2→0, K3→2: algoritmo del SO (dos instantes), dos desventajas, algoritmos posibles de la biblioteca de K3 (GANTT en el PDF). → #GanttInverso #Hilos
- **P2)** Biblioteca Medrano: 5 títulos × 20 copias; Cliente (N), Reservas (2), Devoluciones (2) con `contFestejo` cada 100 devoluciones. Sincronizar. → #SincronizarSemaforos #ProductorConsumidor
- **P3)** Grafo de peticiones y asignaciones con 2 instancias por recurso: ¿deadlock? ¿se soluciona agregando una instancia? ¿y con R3 y R4 de tres instancias? (grafo en el PDF). → #DeteccionDeadlock #GrafoAsignacion

## 2023-05-20 · `2023-05-20_Parcial-TT.pdf`

- **T1)** Ciclo de ejecución, en qué etapa se atienden las interrupciones y dos ejemplos (al menos una del procesador). → #Interrupciones **[RECICLADO]**
- **T2)** ¿Puede un ULT de un KLT crear otro ULT, un KLT y un proceso? Diagrama de entidades (con una variable global). → #Hilos #Procesos
- **T3)** Qué planificadores inciden en el grado de multiprogramación y cómo; en cuál importa más minimizar el overhead. → #Planificadores **[RECICLADO]**
- **T4A)** V/F: Toda variable compartida con al menos un escritor debe considerarse sección crítica. → #SeccionCritica #CondicionCarrera #VoF
- **T4B)** V/F: Usar KLTs previene la condición de carrera por ser provistos por el SO. → #CondicionCarrera #Hilos #VoF
- **T5)** Las cuatro condiciones de deadlock; prevenir dos de ellas con un ejemplo cada una. → #CondicionesDeadlock #PrevencionDeadlock **[RECICLADO]**
- **P1)** RR Q=3; proceso A con 2 ULTs (biblioteca SJF sin desalojo), proceso B con KLTB1 (3/4/2/2) y KLTB2 (16/5); en t=19 el que ejecuta llama a YIELD. GANTT, interrupciones, ¿cuándo empieza KLTB1 con jacketing? → #Gantt #Hilos #Jacketing
- **P2)** Preguntas y respuestas: Alumno (N), Validador (N), Ranking A y B que alternan rankings de 20; lista máxima de 30. Sincronizar. → #SincronizarSemaforos #ProductorConsumidor
- **P3)** Evasión: tres pedidos sucesivos P2 (0,1,1,0), P1 (0,1,1,0), P5 (1,0,0,0): decisión en cada uno; evento que permita satisfacer el rechazado (matrices en el PDF). → #Banquero #EvasionDeadlock

## 2023-07-25 · `2023-07-25_Recuperatorio.pdf`

- **T1A)** V/F: Un programa compilado como proceso estándar con instrucciones privilegiadas nunca podría ejecutarlas. → #ModosEjecucion #VoF
- **T1B)** V/F: Modificando el PC malintencionadamente, un proceso podría ejecutar instrucciones no privilegiadas fuera de su espacio de direcciones. → #ModosEjecucion #VoF
- **T2)** Eventos que tienen en cuenta los algoritmos con desalojo al re-planificar; por qué los sin desalojo no. → #Desalojo #AlgoritmosPlanificacion **[RECICLADO — textual de 2019-05-11 TT T5]**
- **T3)** Dos algoritmos que eviten starvation y minimicen overhead; instantes en que interviene el SO. → #AlgoritmosPlanificacion #Starvation #Diseno
- **T4)** Mutua exclusión entre ULTs del mismo proceso con mutex del SO: ¿problemas? → #Semaforos #Hilos
- **T5)** Para prevención, evasión y detección: qué acciones generan overhead y cómo limita cada una los pedidos de recursos. → #PrevencionDeadlock #EvasionDeadlock #DeteccionDeadlock #CuadroComparativo **[RECICLADO]**
- **P1)** HRRN con grado máximo de multiprogramación 3; A (1: 3/2/3), B (0: 2/4/2/2/2), C (2: 2/2/1), D (9: 1). GANTT; ¿cambia con grado 4? → #Gantt #Planificadores #AlgoritmosPlanificacion
- **P2)** Evaluación de vulnerabilidades: Conexiones nuevas (1), Evaluador (N), Generador de informe (1); hasta 20 conexiones. Sincronizar. → #SincronizarSemaforos #ProductorConsumidor
- **P3)** Detección: asignados y solicitudes de P1–P4, totales 4-1-1-2, sin expropiar: deadlock y solución; grafo (¿qué pasa con P4?); qué instancia agregar. → #DeteccionDeadlock #GrafoAsignacion

## 2023-10-07 · `2023-10-07_Parcial-TM.pdf`

- **T1)** Relación entre interrupciones, cambios de contexto y cambios de modo; ¿cambio de contexto sin cambio de modo? → #Interrupciones #CambioContexto #ModosEjecucion
- **T2)** Servidor de consultas con 8 CPUs, concurrente y tolerante a fallas: ¿procesos, hilos (qué tipo) o combinación? Desventaja. → #ProcesosVsHilos #Diseno **[RECICLADO]**
- **T3)** Compare FIFO, Prioridades con desalojo y RR en overhead, starvation y monopolización de la CPU. → #AlgoritmosPlanificacion #Starvation #CuadroComparativo **[RECICLADO]**
- **T4A)** V/F: Dos o más procesos accediendo concurrentemente a un recurso común es región crítica y hay que sincronizar. → #SeccionCritica #VoF
- **T4B)** V/F: Con región crítica muy corta puede convenir espera activa sobre bloqueo. → #EsperaActiva #Semaforos #VoF **[RECICLADO]**
- **T5)** Pseudocódigo con posible deadlock: un orden que lo genere y otro que no. → #Deadlock #Pseudocodigo
- **P1)** VRR Q=3, 2 KLTs con 2 ULTs c/u y dos dispositivos (Router y Disco); KLT A usa la biblioteca para E/S, KLT B syscalls directas; bibliotecas FIFO. GANTT, intervenciones del SO, cambio con jacketing (tabla: A1 1/4/4/1/1/1, A2 0/2/1/3/3/1, B1 3/2/1/2/2/1, B2 4/3/1/4/2/1). → #Gantt #Hilos #Jacketing
- **P2)** Hilos creados en orden 1→4, `contador` llega exactamente a 100, se imprime «Contador llegó a 100» y termina el programa. Sincronizar sin condiciones de carrera. → #SincronizarSemaforos #CondicionCarrera #Hilos
- **P3)** Detección: asignados, solicitudes P1–P5, totales 6-6-6-6: deadlock y procesos; recuperar finalizando al de más recursos; ¿y con una instancia más de R1 y R3? → #DeteccionDeadlock **[RECICLADO — textual en 2023-12-19 R2 P1]**

## 2023-10-07 · `2023-10-07_Parcial-TT.pdf`

- **T1)** Dos interrupciones enmascarables sucesivas, la segunda más prioritaria; ¿cambio de proceso inmediatamente después? → #Interrupciones #CambioContexto
- **T2)** Estructuras creadas al crear un proceso y luego un hilo; ¿puede ese hilo crear otro? → #Procesos #Hilos
- **T3)** Ventajas y desventajas de algoritmos con desalojo; ¿puede uno con desalojo producir inanición? → #Desalojo #Starvation **[RECICLADO]**
- **T4A)** V/F: Los semáforos que protegen una variable global pueden generar problemas a pesar de ello. → #Semaforos #VoF
- **T4B)** V/F: Un recurso compartido entre N hilos sólo en lectura debe protegerse. → #SeccionCritica #CondicionCarrera #VoF
- **T5)** Livelock vs deadlock; criterios para elegir cada mecanismo de tratamiento. → #Livelock #PrevencionDeadlock #EvasionDeadlock #DeteccionDeadlock **[RECICLADO]**
- **P1)** RR q=3; biblioteca SJF sin desalojo sin jacketing que invoca las syscalls; P1 (ULTA 1/4/2/2/1/1, ULTB 1/5), P2 (ULTC 0/1/2/2/1/3, ULTD 8/3/3/1). GANTT; interrupciones de reloj; ¿inanición? ¿cambia con jacketing? → #Gantt #Hilos #Starvation #Jacketing
- **P2)** Productores (N) que piden un recurso al azar (N recursos × 2 instancias, archivo global con condición de carrera) y depositan; un consumidor imprime. a) minimizar tiempo en regiones críticas; b) mínima cantidad de semáforos. → #SincronizarSemaforos #ProductorConsumidor
- **P3)** Detección: disponibles {0,0,1,1,1}, asignados y solicitudes P1–P5: deadlock, grafo, recupero más eficiente (RB y RC no desalojables). → #DeteccionDeadlock #GrafoAsignacion

## 2023-12-05 · `2023-12-05_Recuperatorio.pdf`

- **T1)** ¿Puede una interrupción llegar antes de EXECUTE y atenderse en ese instante? → #Interrupciones **[RECICLADO]**
- **T2)** ¿El planificador de mediano plazo controla el nivel de multiprogramación? → #Planificadores **[RECICLADO]**
- **T3)** Proceso con 3 hilos (Bloqueado, Listo, En ejecución): (a) con ULTs el proceso está En Ejecución; (b) con KLTs está Bloqueado. → #Hilos #EstadosProceso #VoF
- **T4A)** V/F: Al crear un proceso, ambos comparten la memoria dinámica pero no la estática. → #Procesos #ImagenProceso #VoF
- **T4B)** V/F: Todo cambio de proceso implica al menos dos cambios de modo. → #CambioContexto #ModosEjecucion #VoF
- **T5)** Un proceso con un único hilo y recursos limitados: ¿interbloqueo? ¿inanición? → #Deadlock #Starvation #VoF
- **P1)** Del GANTT (U1, U2 del proceso A en t=0; K1, K2 del proceso B en t=1): qué algoritmos usan el SO y la biblioteca, con los instantes que lo demuestran (GANTT en el PDF). → #GanttInverso #Hilos
- **P2)** Bachata: Pisada, Pie izquierdo, Pie derecho; pie dominante inicial derecho, ida-toque-vuelta-cambio de sentido, dos toques y se cambia el pie; vector `pies[2]`. Sincronizar. → #SecuenciaImpresion #SincronizarSemaforos
- **P3)** Banquero: máximas y asignados P1–P5, totales 5-4-2-5: ¿estado seguro y secuencia? ¿se conceden 2 R4 a P4? → #Banquero #EvasionDeadlock

## 2023-12-19 · `2023-12-19_Recuperatorio2.pdf`  ·  ≡ reúne ítems de 2022-10-15 y 2023-10-07

- **T1A)** V/F: La atención de una interrupción implica al menos un cambio de modo, independientemente de qué se esté ejecutando. → #Interrupciones #ModosEjecucion #VoF **[RECICLADO]**
- **T1B)** V/F: Una syscall implica únicamente dos cambios de modo. → #Syscalls #ModosEjecucion #VoF **[RECICLADO]**
- **T2)** ¿Puede haber starvation con un algoritmo sin desalojo? → #Starvation #Desalojo **[RECICLADO]**
- **T3A)** V/F: Un ULT podría estar «Running» mientras su proceso está «Ready». → #Hilos #EstadosProceso #VoF **[RECICLADO]**
- **T3B)** V/F: Biblioteca de ULTs sin desalojo + E/S por syscalls directas ⇒ imposible un thread switch sin que un hilo finalice. → #Hilos #Syscalls #VoF **[RECICLADO — textual de 2022-10-15 TT T3A]**
- **T4)** Por qué proteger recursos compartidos modificados por varios hilos; cómo; ejemplo. → #CondicionCarrera #SeccionCritica **[RECICLADO]**
- **T5)** Respirador artificial: estrategias válidas y no válidas de deadlock; ¿influye el overhead? → #PrevencionDeadlock #EvasionDeadlock #DeteccionDeadlock #Diseno **[RECICLADO — textual de 2022-10-15 TM T5]**
- **P1)** Detección con las mismas matrices que 2023-10-07 TM P3 (totales 6-6-6-6): deadlock, procesos y solución finalizando al de más recursos. → #DeteccionDeadlock **[RECICLADO — textual de 2023-10-07 TM P3]**
- **P2)** Del GANTT de 4 procesos: qué algoritmo de corto plazo usa, con 2 instantes (GANTT en el PDF). → #GanttInverso
- **P3)** Los Palmeras: A (imprime «A» dos veces), E, Sabale; repetir «A E E A Yo soy Sabalero. A E E A Sabalero, Sabalero». Sincronizar. → #SecuenciaImpresion #SincronizarSemaforos

## 2024-05-18 · `2024-05-18_Parcial-TM.pdf`

- **T1)** Diferencia entre una syscall y su wrapper; ejemplo y cuándo conviene cada uno. → #Syscalls **[RECICLADO — 2019-05-11 TT T1]**
- **T2)** Servidor con 16 procesadores, 4 tipos de peticiones con algoritmo propio por tipo, un error de un tipo no afecta al resto: combinación de procesos e hilos. → #ProcesosVsHilos #Hilos #Diseno **[RECICLADO — vuelve en 2026-05-16 TM T3]**
- **T3)** Compare FIFO, RR y VRR en priorizar I/O bound, cambios de contexto y starvation. → #AlgoritmosPlanificacion #CambioContexto #CuadroComparativo **[RECICLADO]**
- **T4A)** V/F: Siempre es más performante un semáforo con bloqueo que testAndSet o swapAndExchange. → #EsperaActiva #Semaforos #VoF **[RECICLADO]**
- **T4B)** V/F: Con dos hilos accediendo a una global, no hace falta que ambos la modifiquen para que haya condición de carrera. → #CondicionCarrera #VoF
- **T5A)** V/F: Si los procesos declaran sus máximas al iniciar, se usa algún mecanismo de prevención. → #EvasionDeadlock #PrevencionDeadlock #VoF
- **T5B)** V/F: Un deadlock detectado siempre puede resolverse finalizando un solo proceso. → #DeteccionDeadlock #VoF
- **P1)** VRR Q=3; bibliotecas FIFO con E/S por wrappers, PB además con jacketing; PA (ULTA1 0/2/2/3, ULTA2 1/2/1/1), PB (ULTB1 2/2/2/2, ULTB2 3/3/1/1), PC KLTC 6/1/1/3. GANTT; ¿desde cuándo cambia si PB llama syscalls directo? → #Gantt #Hilos #Jacketing
- **P2)** «Vault Tec Ammo»: Fábrica (1), Distribuidores (5), Asentamientos (10); túnel de a 2, almacén de 33 cajas, no cruzarse en el mismo asentamiento. Sincronizar. → #SincronizarSemaforos #ProductorConsumidor
- **P3)** RR Q=3, mutex con bloqueo, P1 (mutexA→mutexB) y P2 (mutexB→mutexA), 2 ut por línea: GANTT que muestre el deadlock; cambio en el planificador que lo evite; cambio en el código que lo evite siempre. → #Deadlock #Gantt #PrevencionDeadlock

## 2024-05-18 · `2024-05-18_Parcial-TT.pdf`

- **T1)** Relación entre instrucciones privilegiadas/no privilegiadas y modos de ejecución. → #ModosEjecucion
- **T2)** Ventajas y una desventaja de usar procesos en lugar de KLTs; para minimizar cambios de modo, ¿qué hilos? → #ProcesosVsHilos #Hilos #ModosEjecucion
- **T3)** Algoritmos con y sin desalojo; para evitar monopolización de CPU, ¿cuál? → #Desalojo #AlgoritmosPlanificacion **[RECICLADO]**
- **T4A)** V/F: Si los procesos compiten por recursos hay que protegerlos con mutua exclusión. → #SeccionCritica #VoF
- **T4B)** V/F: Las soluciones de software no son performantes por la espera activa. → #EsperaActiva #VoF
- **T5)** Para distinguir deadlock de livelock, ¿qué métricas del SO y la computadora mirar? → #Livelock #Deadlock **[RECICLADO]**
- **P1)** RR Q=3 + biblioteca SJF con desalojo; PA (KLT1 0/3/2/4, KLT2 con ULTA1 1/6/1/1, ULTA2 4/2/2/1, ULTA3 13/3/3/2), PB KLT3 15/1/4/4. GANTT, interrupciones, cambio con jacketing. → #Gantt #Hilos #Jacketing
- **P2)** Centro de reparación: Cliente (N), Administrador (1), Técnico (5); 50 trabajos pendientes, 10 por sección (5 secciones). Sincronizar. → #SincronizarSemaforos #ProductorConsumidor
- **P3)** «CASACASA…» con C, A, S (N instancias cada uno), semáforos CS, C=1, A, S=0, RR Q=2: ¿deadlock? secuencia + GANTT (u otro algoritmo con el que ocurra); cambio de código que lo evite siempre. → #Deadlock #SecuenciaImpresion #Gantt

## 2024-07-23 · `2024-07-23_Recuperatorio.pdf`

- **T1A)** V/F: La atención de una interrupción implica al menos un cambio de modo, independientemente de qué se esté ejecutando. → #Interrupciones #ModosEjecucion #VoF **[RECICLADO — textual de 2023-12-19 R2 T1A]**
- **T1B)** V/F: Una syscall implica únicamente dos cambios de modo. → #Syscalls #ModosEjecucion #VoF **[RECICLADO — textual de 2023-12-19 R2 T1B]**
- **T2)** Agregar una función externa con memory leaks: ¿nuevo proceso o nuevo hilo cada vez? Desventaja. → #ProcesosVsHilos #Diseno **[RECICLADO]**
- **T3)** RR con ULTs y ráfagas de E/S cortas: ¿aprovechan jacketing con quantum chico? ¿ULT «Running» con proceso «Ready»? → #Jacketing #Hilos #EstadosProceso **[RECICLADO]**
- **T4)** Problemas de que dos hilos accedan a una variable compartida; condiciones para que ocurra. → #CondicionCarrera #SeccionCritica **[RECICLADO]**
- **T5)** ≈ Compare las estrategias de tratamiento de deadlock (prevención, evasión y detección) [resto del enunciado mal extraído; en el Notion figura remitida al cuadro comparativo]. → #PrevencionDeadlock #EvasionDeadlock #DeteccionDeadlock #CuadroComparativo
- **P1)** Dos procesadores, FIFO, semáforos atómicos (2 ut cada operación); P1, P2, P3 con S1=S2=S3=1 (pseudocódigo en el PDF): ¿deadlock? (GANTT y grafo); cambio de orden o de inicialización de un semáforo que lo evite. → #Deadlock #Multiprocesador #GrafoAsignacion
- **P2)** Penales: Árbitro (1), Pateador (5), Dibu (1), orden turno → posicionarse → estudiar → silbato → patear → atajar → validar → reacciones. Sincronizar sin esperas innecesarias. → #SecuenciaImpresion #SincronizarSemaforos
- **P3)** Arribos K1→0, U1, U2→4, U3→13, U4→17: algoritmos posibles del SO y de la biblioteca (la misma en ambos KLTs); ¿usa jacketing? (GANTT en el PDF). → #GanttInverso #Hilos #Jacketing

## 2024-10-05 · `2024-10-05_Parcial-TM.pdf`

- **T1)** ¿Qué pasa si un proceso de usuario ejecuta una instrucción privilegiada (p. ej. «cli»)? ¿Interrupción? ¿De qué tipo? → #ModosEjecucion #Interrupciones
- **T2)** Criterios para elegir entre varios hilos en un proceso o varios procesos cooperativos. → #ProcesosVsHilos **[RECICLADO]**
- **T3)** Colas multinivel con 3 colas por RR: a) qué otra información hace falta; b) ¿starvation? → #ColasMultinivel #Starvation **[RECICLADO]**
- **T4)** Semáforos con espera activa, V/F: a) pueden tomar valores negativos indicando cuántos esperan; b) no pueden generar deadlock. → #Semaforos #EsperaActiva #VoF
- **T5)** Mecanismo de prevención para que no se cumpla «retención y espera». → #PrevencionDeadlock #CondicionesDeadlock **[RECICLADO]**
- **P1)** VRR Q=4 + biblioteca SRT con estimaciones (α = 0,5, estimados iniciales ULTA1 4, ULTA2 4, ULTA3 7) y jacketing; KLT1 0/10/4/4, ULTA1 7/3/2/4, ULTA2 1/2/3/5, ULTA3 1/4/1/1. GANTT hasta t=26 e interrupciones. → #Gantt #Hilos #Jacketing #Estimacion
- **P2)** Lanzamiento del iPhone 16: Cliente (N), Vendedor (1), Camión distribuidor (1), 3 colores, stock inicial 0, 100 unidades por color por visita. Sincronizar. → #SincronizarSemaforos #ProductorConsumidor
- **P3)** Tres procesos con recursos A, B, C = 1 (P1: B, C y A si `cond`; P2: A, C; P3: A, B, C): a) ¿deadlock sólo con P2 y P3? b) ¿por qué el SO bloquea a P1 al pedir B o C aunque estén libres? → #Deadlock #EvasionDeadlock **[RECICLADO — textual en 2026-05-16 TM P5]**

## 2024-12-03 · `2024-12-03_Recuperatorio.pdf`

- **T1)** Cuándo y por qué usar syscalls; relación con los cambios de modo. → #Syscalls #ModosEjecucion
- **T2)** Ejemplo en pseudocódigo indicando en qué parte de la imagen del proceso está cada elemento. → #ImagenProceso #Pseudocodigo **[RECICLADO]**
- **T3)** Fin de quantum y fin de E/S en el mismo instante: estados y a quién elige el planificador, con RR y con VRR. → #AlgoritmosPlanificacion #Interrupciones #EstadosProceso
- **T4A)** V/F: Por Bernstein, dos procesos/hilos deben acceder concurrentemente a un recurso común y al menos uno modificarlo para que haya que sincronizar. → #SeccionCritica #CondicionCarrera #VoF
- **T4B)** V/F: La inversión de prioridades se resuelve sincronizando con soluciones de hardware en lugar de semáforos. → #InversionPrioridades #EsperaActiva #VoF
- **T5)** Diferencias entre prevención y evasión; situación donde convenga prevención. → #PrevencionDeadlock #EvasionDeadlock #Diseno **[RECICLADO]**
- **P1)** SO con SRT y biblioteca FIFO (E/S sin jacketing), α = 0,5, estimados PA=2, PB=3, PC=1, PD=2,5; `Est[n+1] = Est[n]·(1−α) + R[n]·α`. GANTT (tabla en el PDF). → #Gantt #Estimacion #Hilos
- **P2)** Tres procesadores, FIFO, semáforos atómicos de 2 ut; P1, P2, P3 fijos a un procesador con A=B=C=1: ¿deadlock u orden de fin? ¿con N instancias de cada uno? → #Deadlock #Multiprocesador
- **P3)** Streamer, Conversor (100), Suscriptor (M): máximo 10 videos en cola, 5 procesándose, 20 renovando suscripción; `notif[]` por suscriptor. Sincronizar. → #SincronizarSemaforos #ProductorConsumidor

## 2025-05-24 · `2025-05-24_Parcial-TM.pdf`

- **T1)** Con modos de ejecución: (a) forma correcta de operar sobre el HW; (b) forma incorrecta y qué ocurre. → #ModosEjecucion #Syscalls #Interrupciones **[RECICLADO — textual de 2019-05-11 TM T3]**
- **T2)** Condiciones necesarias de deadlock; qué es la prevención y cómo se relaciona. → #CondicionesDeadlock #PrevencionDeadlock **[RECICLADO]**
- **T3)** Cómo los semáforos cumplen las condiciones de buena solución a la race condition; cómo hace el SO atómicas a wait y signal. → #Semaforos #SeccionCritica **[RECICLADO — 2017-10-07 TM T4]**
- **T4A)** V/F: Al matar un proceso, sus hilos e hijos deben finalizar obligatoriamente. → #Procesos #Hilos #VoF
- **T4B)** V/F: Tras fork(), el hijo tiene una imagen completamente idéntica a la del padre. → #Procesos #ImagenProceso #VoF
- **T5A)** V/F: Running→Ready sólo es posible con RR o variantes. → #EstadosProceso #Desalojo #VoF
- **T5B)** V/F: VRR usa colas con distintas prioridades y por eso puede generar starvation. → #AlgoritmosPlanificacion #Starvation #VoF
- **P1)** GANTT de KA, KB, KC (arribo en t=0 en ese orden) con ULTs UA1–UA3, UB1–UB2: qué algoritmo usa el SO y cada biblioteca, y si implementan jacketing (GANTT en el PDF). → #GanttInverso #Hilos #Jacketing **[RECICLADO — mismo GANTT en 2026-05-16 TM P2 y TT P2]**
- **P2)** Impresión 3D «LyL»: Usuario (N), WEB (1), Luciano (1), Leonardo (1); máximo 10 pedidos a validar; imprimen 3 de Luciano y 1 de Leonardo. Sincronizar. → #SincronizarSemaforos #ProductorConsumidor
- **P3)** Prioridades con desalojo (menor número = más prioridad), P1 (10), P2 (5), P3 (1) con A=B=C=1, 2 ut por línea, llegadas P1→0, P3→3, P2→5: GANTT; si hay deadlock, grafo; si no, cambio que lo produzca. → #Deadlock #Gantt #GrafoAsignacion

## 2025-05-24 · `2025-05-24_Parcial-TT.pdf`

- **T1)** Cómo la prevención impide el deadlock; compararla con evasión en overhead y flexibilidad. → #PrevencionDeadlock #EvasionDeadlock #CuadroComparativo **[RECICLADO]**
- **T2)** Compare procesos, KLTs y ULTs en multiprocesamiento, overhead de creación y seguridad. → #ProcesosVsHilos #Hilos #CuadroComparativo
- **T3)** Qué sucede con una interrupción por fin de quantum; ¿puede causar un cambio de proceso? → #Interrupciones #CambioContexto #AlgoritmosPlanificacion
- **T4)** CPU alta y condiciones de carrera muy frecuentes: ¿semáforos con bloqueo o test and set? → #EsperaActiva #Semaforos **[RECICLADO]**
- **T5A)** V/F: El planificador de largo plazo es el único que influye en el grado de multiprogramación. → #Planificadores #VoF **[RECICLADO]**
- **T5B)** V/F: HRRN es sin desalojo y evita la inanición. → #AlgoritmosPlanificacion #Starvation #Desalojo #VoF
- **P1)** Dos procesos con 1 teclado, 1 mouse y 2 monitores, biblioteca con `recursos_disponibles` (lee la global `RECURSOS_ACTUALES`), `usar_recurso` (bloqueante) y `liberar_recursos`: ¿ejecutan sin problemas? Problemas posibles y 2 soluciones; ¿no determinismo? → #Deadlock #CondicionCarrera
- **P2)** Laboratorio: Recolectores (N), repositorio de 20 muestras, Bioquímica (1) que publica reportes, 3 Analistas que deben revisar todos cada reporte. Sincronizar. → #SincronizarSemaforos #ProductorConsumidor
- **P3)** RR q=3, ULTs con SJF sin desalojo; multiprogramación máxima 2 con suspensión del de menor prioridad si llega uno más prioritario; PA (KLT1, KLT2 con ULT1/ULT2), PB, PC (ULT3/ULT4), PD (tabla en el PDF). GANTT y syscalls con motivo. → #Gantt #Planificadores #Hilos

## 2025-06-14 · `2025-06-14_Recuperatorio-TM.pdf`

- **T1A)** V/F: Si se estaba ejecutando una syscall y ocurre una interrupción se espera a que finalice por ser código del SO. → #Interrupciones #Syscalls #VoF **[RECICLADO — textual de 2017-10-07 TM T2A]**
- **T1B)** V/F: Las interrupciones sincrónicas (excepciones) son las que genera el mismo SO. → #Interrupciones #VoF
- **T2A)** V/F: El SO no permite que un KLT acceda al stack de otro KLT del mismo proceso porque cada TCB tiene su stack. → #Hilos #ImagenProceso #VoF
- **T2B)** V/F: Los ULTs de un proceso no se ejecutan en paralelo, pero eso se soluciona con jacketing. → #Jacketing #Hilos #VoF
- **T3)** Colas multinivel (retroalimentadas o no) con prioridades cambiantes, sin starvation y con espera previsible. → #ColasMultinivel #Starvation #Diseno **[RECICLADO]**
- **T4)** Qué debe cumplirse para una condición de carrera; ¿puede un proceso de usuario solucionarla deshabilitando interrupciones? → #CondicionCarrera #EsperaActiva #ModosEjecucion **[RECICLADO]**
- **T5)** Evasión vs detección; sistema donde convenga uno sobre el otro (dos motivos). → #EvasionDeadlock #DeteccionDeadlock #Diseno
- **P1)** SRT con α = 0,5 y `Est(n+1) = (1−α)·Est(n) + α·R(n)`; PA (t0, est 5: 4), PB (t1, est 3: 5/2/1), PC (t3, est 1: 3/2/1), PD (t10, est 2: 2/2/2). GANTT; significado de α=0 y α=1; ¿cuándo cambia con α=1? → #Gantt #Estimacion
- **P2)** Paletas «Parranui»: Cliente (N), Cajero (1), Heladero (1), Fábrica (3) que entrega 50 paletas por sabor cada dos horas (3 sabores, sin stock inicial). Sincronizar. → #SincronizarSemaforos #ProductorConsumidor
- **P3)** A, B, C con `mutexAcum=1, valorGenerado=0, valorLeido=2`: orden línea por línea que genere deadlock y otro con condición de carrera. → #Deadlock #CondicionCarrera #ErroresSincronizacion **[RECICLADO — mismo esqueleto en 2026-05-16 TM P1]**

## 2025-06-14 · `2025-06-14_Recuperatorio-TT.pdf`

- **T1)** Cómo hacer portable un proceso escrito con syscalls; desventajas. → #Syscalls **[RECICLADO — 2022-07-18 R1 T1]**
- **T2A)** V/F: Los KLTs requieren menos cambios de modo porque su código se ejecuta en modo kernel. → #Hilos #ModosEjecucion #VoF
- **T2B)** V/F: Un proceso con sólo ULTs genera menos overhead al crear, finalizar o cambiar hilos que uno con KLTs. → #Hilos #VoF
- **T3)** Por qué algunos algoritmos priorizan a los I/O bound. → #AlgoritmosPlanificacion
- **T4)** Monoprocesador: cómo se genera una inconsistencia al modificar concurrentemente una variable; ¿algún algoritmo la impide? → #CondicionCarrera #Desalojo **[RECICLADO]**
- **T5A)** V/F: Detección analiza el estado cada vez que un proceso pide un recurso. → #DeteccionDeadlock #VoF
- **T5B)** V/F: Prevención asegura que no habrá deadlock pero puede bajar la tasa de uso de recursos. → #PrevencionDeadlock #VoF
- **P1)** Grafo de asignación (corrección de parciales: P2, P3 corrigen con R1–R3; P1 pregunta notas en bucle con una función no bloqueante): ¿deadlock? ¿inanición? ¿espera activa? (grafo en el PDF). → #DeteccionDeadlock #GrafoAsignacion #Starvation #EsperaActiva
- **P2)** Supermercado «Concurren CIA»: Cliente (N), Organizador (1), Cajero (6), `SISTEMA_EXTERNO` de a una compra. Sincronizar sin deadlock. → #SincronizarSemaforos
- **P3)** HRRN; Proceso 1 (KLTA 0/4/3/2, KLTB 2/5), Proceso 2 (KLTC 3/2/3/1, KLTD 5/1). GANTT; tasa de procesamiento y espera promedio; cuál sirve para batch bancario y cuál para interactivo. → #Gantt #Metricas #AlgoritmosPlanificacion

## 2025-10-04 · `2025-10-04_Parcial-TM.pdf`  ·  ⚠ **formato nuevo**: multiple choice + 5 ejercicios

- **MC1)** ¿Qué sistema de gestión de E/S requiere menor consumo de ciclos de CPU? — E/S por interrupciones · E/S programada · E/S por DMA · No hay grandes diferencias → #EntradaSalida #MultipleChoice
- **MC2)** Las llamadas al sistema permiten a los procesos de usuario: — Ejecutar cualquier instrucción privilegiada · Evitar el cambio a modo kernel · Interactuar con el hardware sin protección · Ninguna de las anteriores → #Syscalls #ModosEjecucion #MultipleChoice
- **MC3)** Desventaja de los ULTs: — Mayor overhead para su creación · Mayor overhead en cambio de contexto · No permiten paralelismo entre hilos pares · Ninguna es correcta → #Hilos #MultipleChoice
- **MC4)** Un cambio de proceso implica: — Sólo cambio de modo · Sólo cambio de contexto · Cambio de modo y de contexto · Ninguno → #CambioContexto #ModosEjecucion #MultipleChoice
- **MC5)** Favorece a I/O bound y no genera starvation: — SJF sin desalojo · VRR · FEEDBACK (C1: RR y C2: FIFO) · Prioridades con desalojo → #AlgoritmosPlanificacion #Starvation #MultipleChoice
- **MC6)** La espera activa puede superar al bloqueo si: — Sección crítica larga y hay concurrencia · Sección crítica corta y hay paralelismo · Se accede a pocos recursos · Ninguna → #EsperaActiva #MultipleChoice **[RECICLADO]**
- **MC7)** No es condición necesaria de deadlock: — Mutua exclusión · Espera limitada · Sin desalojo · Ninguna → #CondicionesDeadlock #MultipleChoice **[RECICLADO]**
- **D1)** Planificadores: transiciones que administran, un criterio de decisión y si modifican el grado de multiprogramación. → #Planificadores #EstadosProceso **[RECICLADO]**
- **D2)** Condición de carrera con ejemplo en pseudocódigo, resuelta con (a) semáforos y (b) deshabilitación de interrupciones; desventajas de la segunda. → #CondicionCarrera #Semaforos #EsperaActiva #Pseudocodigo **[RECICLADO]**
- **D3)** Prevención con dos formas de implementarla; comparación con evasión en flexibilidad. → #PrevencionDeadlock #EvasionDeadlock **[RECICLADO]**
- **P1)** P1 (0: 6/2/4), P2 (1: 6/3/1), P3 (3: 3/1/1) y el GANTT resultante: ¿qué algoritmo de corto plazo usa? (GANTT en el PDF). → #GanttInverso
- **P2)** Monoprocesador VRR Q=3; P1/KLT1 con ULT1.1 (0/4/2/2) y ULT1.2 (1/3), FIFO y E/S por biblioteca; P2/KLT2 con ULT2.1 (3/5) y ULT2.2 (5/1/1/2), SJF con desalojo y jacketing. GANTT. → #Gantt #Hilos #Jacketing
- **P3)** Inicializar los semáforos para que los hilos A, M, C, R, E, N impriman «MACARENA» (pseudocódigo dado, con `wait(...) x3`). → #SecuenciaImpresion #ErroresSincronizacion
- **P4)** Cafetería de robots: Cliente (N), Procesador (1) con máximo 50 pendientes, 3 Robots baristas que avisan a su cliente (`cafe.idCliente`). Sincronizar. → #SincronizarSemaforos #ProductorConsumidor
- **P5)** Estado de mutex (mutex_a −2 con [P1, P4]; mutex_b −1 con [P2]; mutex_c 0; mutex_d −2 con [P3, P5]) y asignaciones (P1: b, c; P2: a, d): grafo de asignación y procesos en deadlock. → #DeteccionDeadlock #GrafoAsignacion #Semaforos

## 2025-10-04 · `2025-10-04_Parcial-TT.pdf`  ·  formato nuevo

- **MC1)** Una instrucción privilegiada puede ejecutarse: — En modo usuario · En modo kernel · En ambos · No se puede → #ModosEjecucion #MultipleChoice
- **MC2)** Para crear otro proceso hace falta: — Disparar una interrupción · Ejecutar una instrucción privilegiada · Ejecutar una syscall · No puede → #Procesos #Syscalls #MultipleChoice
- **MC3)** ¿Desde qué estado NO se pasa a ready? — New · Run · Bloqueado · Bloqueado/Suspendido → #EstadosProceso #MultipleChoice
- **MC4)** Los hilos de un mismo proceso comparten: — Heap · Stack · Registros · Ninguna → #Hilos #ImagenProceso #MultipleChoice
- **MC5)** Impide la monopolización de la CPU: — HRRN · Prioridades sin desalojo · FIFO · VRR → #AlgoritmosPlanificacion #Desalojo #MultipleChoice
- **MC6)** Mutua exclusión sin espera activa: — test_and_set · Deshabilitando interrupciones · Software/Peterson · No es posible → #EsperaActiva #Semaforos #MultipleChoice
- **MC7)** No ocurrencia de deadlock con bajo overhead y alta flexibilidad: — Evasión · Detección y recupero · Prevención · Ninguna → #PrevencionDeadlock #EvasionDeadlock #DeteccionDeadlock #MultipleChoice
- **D1)** Monolítico vs microkernel en mantenibilidad, overhead y tolerancia a fallas. → #ArquitecturaSO #CuadroComparativo
- **D2)** Dos hilos manipulan la misma variable: qué problema puede ocurrir, con pseudocódigo. → #CondicionCarrera #Pseudocodigo **[RECICLADO]**
- **D3)** Prevención: en qué consiste, tres maneras de implementarla, ventajas/desventajas frente a otras estrategias en uso de recursos. → #PrevencionDeadlock #CondicionesDeadlock **[RECICLADO]**
- **P1)** RR Q=3; PA inicia en t=10 una ráfaga de 4, PB inició E/S de 4 en t=9, PC llega en t=13: en t=13, quién sigue, cola de Ready, interrupciones/syscalls; ¿igual con VRR? → #AlgoritmosPlanificacion #Interrupciones #EstadosProceso
- **P2)** 2 CPUs, SO FIFO, ULTs con SJF sin desalojo; KLTA (ULT1 0/3, ULT2 0/2), KLTB (ULT3 2/1/2, ULT4 2/2). GANTT. → #Gantt #Multiprocesador #Hilos
- **P3)** Productor/consumidor con lista de 10 mensajes (Proceso 1: wait(C), wait(B), enviar, signal(B), signal(A); Proceso 2 simétrico): inicializar semáforos. → #ProductorConsumidor #ErroresSincronizacion
- **P4)** Detección y recuperación como proceso más (2 ut de `deadlock_detect`, se bloquea 5 ut), RR Q=3, KLTA y KLTB con get/release de recursos A y B; recupera matando al de mayor tiempo restante. GANTT hasta t=25 e instante de fin de cada KLT. → #DeteccionDeadlock #Gantt
- **P5)** RR q=2, semáforos por deshabilitación de interrupciones, S=1; KLTA, KLTB, KLTC con wait/CONT++/signal: GANTT, grado de multiprogramación y lista de Blocked en t=1, 4, 8, grafo en t=4. → #Gantt #Semaforos #GrafoAsignacion #Planificadores

## 2025-12-02 · `2025-12-02_Recuperatorio.pdf`  ·  formato nuevo

- **MC1)** Con interrupciones habilitadas, se atienden: — Al finalizar la instrucción en curso · En cuanto ocurren · Cuando el planificador elija otro proceso · Luego de desalojar al actual → #Interrupciones #MultipleChoice **[RECICLADO]**
- **MC2)** Interrupción sincrónica: — Fin de quantum · Fin de E/S · Error en un dispositivo · División por cero → #Interrupciones #MultipleChoice
- **MC3)** Frente a múltiples KLTs, múltiples procesos cooperativos permiten: — Mayor paralelismo · Comunicación más eficiente · Cambios de contexto más rápidos · Ninguna → #ProcesosVsHilos #MultipleChoice
- **MC4)** Falso sobre FIFO: — Puede permitir monopolizar la CPU · Minimiza cambios de contexto · Útil para procesos secuenciales · Perjudica a los CPU bound → #AlgoritmosPlanificacion #MultipleChoice
- **MC5)** Transiciones del planificador de mediano plazo: — susp/blocked→blocked · ready→susp/ready · susp/ready→ready · Todas → #Planificadores #EstadosProceso #MultipleChoice
- **MC6)** No es requisito de buena solución a la condición de carrera: — No desalojo · Progreso · Espera limitada · Mutua exclusión → #SeccionCritica #CondicionCarrera #MultipleChoice
- **MC7)** La evasión: — Alta flexibilidad · Overhead bajo según frecuencia · Requiere peticiones máximas · Todas → #EvasionDeadlock #MultipleChoice
- **MC8)** Deadlock vs livelock: — Livelock más difícil de detectar · Deadlock retiene recursos y livelock no · Deadlock más difícil de detectar · Ninguna → #Livelock #Deadlock #MultipleChoice **[RECICLADO]**
- **D1)** Pseudocódigo que use stack, heap y sección de datos, indicando dónde. → #ImagenProceso #Pseudocodigo **[RECICLADO]**
- **D2)** Compare VRR, RR y FIFO en atención de I/O bound, inanición y tiempo de respuesta promedio. → #AlgoritmosPlanificacion #Starvation #CuadroComparativo **[RECICLADO]**
- **D3)** Medidas del SO al detectar un deadlock, con una ventaja y una desventaja de cada una. → #DeteccionDeadlock **[RECICLADO — 2022-10-15 TT T4]**
- **P1)** SRT con media exponencial `Est(N+1) = Est(N)·α + CPU(N)·(1−α)`, α = 0,5; P1–P4 con estimado y CPU anteriores (tabla en el PDF). GANTT. → #Gantt #Estimacion
- **P2)** GANTT de P1–P4 (listos en orden): ¿qué algoritmo de corto plazo usa? (GANTT en el PDF). → #GanttInverso
- **P3)** Maratón: Corredor (100), Terminal de tickets (1), Empleado (3), `turnos[3]`; `leerInput()` falla si no hay nada escrito. Sincronizar. → #SincronizarSemaforos #ProductorConsumidor
- **P4)** Red social «Z»: Usuario (N) y Analizador (1) con `hayPosts` y `mutexPosts`; anda lento y se cuelga: marcar y explicar errores (sin re-sincronizar). → #ErroresSincronizacion #Deadlock
- **P5)** N procesos con recursos de una instancia pedidos al azar con `get_resource()` bloqueante: a) demostrar que puede haber deadlock; b) prevenirlo sin semáforos. → #Deadlock #PrevencionDeadlock #CondicionesDeadlock

## 2026-05-16 · `2026-05-16_Parcial-TM.pdf`  ·  ⚠ **formato 2026**: teoría y práctica en dos partes

- **T1)** Respuesta corta: a) nombre del número de procesos en memoria principal; b) mínimo de cambios de modo en un cambio de proceso; c) algoritmo que minimiza el tiempo de espera promedio; d) condiciones necesarias de deadlock. → #Planificadores #CambioContexto #ModosEjecucion #AlgoritmosPlanificacion #CondicionesDeadlock #RespuestaCorta
- **MC1)** Problema típico de un algoritmo por prioridades: — Aging · Starvation · Deadlock · Espera activa → #Starvation #MultipleChoice
- **MC2)** Evento que siempre consideran los algoritmos sin desalojo: — El proceso en ejecución finaliza · Un nuevo proceso pasa a ready · Un proceso se desbloquea · Ninguna → #Desalojo #MultipleChoice
- **MC3)** Desventaja típica de los ULTs: — No permiten concurrencia entre pares · No permiten paralelismo entre pares · No comparten memoria · Requieren múltiples CPUs → #Hilos #MultipleChoice
- **MC4)** El algoritmo del banquero: — Se usa en prevención · Se ejecuta periódicamente · Se usa en evasión · No aporta overhead significativo → #EvasionDeadlock #MultipleChoice
- **D1)** Servidor con 32 procesadores, algoritmo propietario de atención, máximo paralelismo y tolerancia a errores fatales: combinación de procesos e hilos (cuántos procesos, qué hilos). → #ProcesosVsHilos #Hilos #Diseno **[RECICLADO — 2024-05-18 TM T2]**
- **D2)** Cómo los semáforos cumplen las condiciones de buena solución a la condición de carrera; ejemplo de una solución que no las cumpla. → #Semaforos #SeccionCritica **[RECICLADO]**
- **D3)** Inversión de prioridades: qué es y cómo se soluciona, con traza o GANTT. → #InversionPrioridades #Gantt
- **P1)** A, B, C con `valor` y `acum`, orden B, A, C, B, A, C… (semáforos `valorGenerado`, `mutexAcum`, `acumulado`, `generar`): a) valores iniciales; b) ¿se puede quitar algún semáforo? → #SecuenciaImpresion #ErroresSincronizacion **[RECICLADO — 2025-06-14 R1 TM P3]**
- **P2)** Mismo GANTT de KA, KB, KC con ULTs: a) con VRR, ¿qué hilo se benefició frente a RR? b) ¿cuándo termina KB con jacketing? c) algoritmo de la biblioteca de KA, ¿con o sin desalojo? d) variante para no perjudicar a UA3. → #GanttInverso #Hilos #Jacketing **[RECICLADO — 2025-05-24 TM P1]**
- **P3)** Colas multinivel retroalimentadas: RR Q=3 (más prioritaria) y FIFO; fin de quantum degrada, desbloqueo vuelve arriba, desalojo entre colas; P1 (0: 2/1/2), P2 (1: 5), P3 (5: 1/1/1). GANTT. → #ColasMultinivel #Gantt
- **P4)** «Claudio Code»: Pedro, 10 Agentes que generan PRs y corrigen issues, Code Quality Bot que publica issues por agente (`id()`, `id_agente(pr)`). Sincronizar sin deadlock ni starvation. → #SincronizarSemaforos #ProductorConsumidor
- **P5)** Tres procesos con recursos A, B, C = 1 (P1: B, C y A si `cond`; P2: A, C; P3: A, B, C): a) ¿deadlock sólo con P2 y P3? b) ¿por qué el SO bloquea a P1 aunque B y C estén libres? → #Deadlock #EvasionDeadlock **[RECICLADO — textual de 2024-10-05 TM P3]**

## 2026-05-16 · `2026-05-16_Parcial-TT.pdf`  ·  formato 2026

- **T1)** Respuesta corta: a) interrupciones cuya atención puede postergarse; b) cambios de modo y de contexto tras una interrupción anidada de mayor prioridad; c) elementos de la imagen del proceso además de código y datos; d) bloqueo permanente en el que los procesos usan CPU sin progresar. → #Interrupciones #CambioContexto #ModosEjecucion #ImagenProceso #Livelock #RespuestaCorta
- **MC1)** Hilos de un mismo proceso NO comparten: — Variables del heap · Código · Archivos abiertos · Variables en la pila → #Hilos #ImagenProceso #MultipleChoice
- **MC2)** Verdadero sobre HRRN: — Impide monopolización · Nunca produce starvation · Quantum dinámico · Menos overhead que FIFO → #AlgoritmosPlanificacion #Starvation #MultipleChoice
- **MC3)** Las operaciones sobre semáforos son: — Funciones en modo usuario · Instrucciones especiales · Syscalls no bloqueantes · Syscalls potencialmente bloqueantes → #Semaforos #Syscalls #MultipleChoice
- **MC4)** Detección y recupero permite: — Detectar sólo deadlocks actuales · Detectar sólo deadlocks próximos · Resolver evitando alguna condición · Ninguna → #DeteccionDeadlock #MultipleChoice
- **D1)** Cómo sabe el SO dónde están el código, datos, contexto y estado de un proceso; ¿cambia con KLTs nativos? → #Procesos #Hilos #ImagenProceso
- **D2)** Métrica de carga del SO (grado de multiprogramación); qué planificadores la suben o bajan; para qué sirve el estado Exit. → #Planificadores #EstadosProceso
- **D3)** Evasión vs prevención en overhead y flexibilidad; grafo de asignación con deadlock de dos procesos y dos recursos (uno con dos instancias). → #PrevencionDeadlock #EvasionDeadlock #GrafoAsignacion **[RECICLADO]**
- **P1)** Productor/consumidor con lista de hasta 5 elementos (A y B con N instancias): completar X1 y X2 e inicializar los semáforos. → #ProductorConsumidor #ErroresSincronizacion
- **P2)** Mismo GANTT de KA, KB, KC: a) algoritmo del SO; b) algoritmo de cada biblioteca y si implementan jacketing. → #GanttInverso #Hilos #Jacketing **[RECICLADO — textual de 2025-05-24 TM P1]**
- **P3)** Dos CPUs, dos procesos con dos ULTs cada uno, biblioteca RR Q=3 (syscalls por la biblioteca), el SO usa 2 ut por intervención: GANTT con el uso del SO e instantes de syscalls y de intervención de la biblioteca (PA: ULT1 0/2/3/2, ULT2 1/2/2/3; PB: ULT3 0/6, ULT4 2/7/−/4 ≈). → #Gantt #Multiprocesador #Hilos
- **P4)** Imprimir «Málaga» infinitamente, un proceso por letra y sin repetir letras; cuántos semáforos generales y mutex. → #SecuenciaImpresion #SincronizarSemaforos
- **P5)** Prioridades fijas con desalojo: A (prio 0, llega 4: tarea1, wait(S), tarea2, signal(S)), B (prio 1, llega 8: monitoreo 2 ut + sleep 2 ut en bucle), C (prio 2, llega 0: tarea3, wait(S), tarea4 de 6 ut, signal(S)), S=1. GANTT hasta que terminan A y C; qué problema se observa y cómo solucionarlo. → #InversionPrioridades #Gantt #Semaforos

## 2026-07-04 · `2026-07-04_Recuperatorio-TM.pdf`  ·  formato 2026

- **T1)** Respuesta corta: a) planificadores que controlan el grado de multiprogramación; b) partes de la imagen que comparten los hilos; c) condición de deadlock que se elimina con recursos read-only; d) qué representa un semáforo en −2. → #Planificadores #ImagenProceso #CondicionesDeadlock #Semaforos #RespuestaCorta
- **MC1)** Los semáforos, aún bien usados, traen problemas con: — RR · FIFO · Prioridades · SJF → #InversionPrioridades #MultipleChoice **[RECICLADO — 2018-05-19 TM T4A]**
- **MC2)** Estrategia que requiere conocer las peticiones máximas: — Prevención · Evasión (banquero) · Detección y recuperación · Ninguna → #EvasionDeadlock #MultipleChoice
- **MC3)** NO sufre espera activa en ningún caso: — Peterson · Semáforos · Test and set · Deshabilitar interrupciones → #EsperaActiva #MultipleChoice
- **MC4)** Interrupción asincrónica: — Fin de quantum · Solicitud de E/S · Page fault · División por cero → #Interrupciones #MultipleChoice
- **D1)** Para Running→Ready, Suspended/Ready→Ready, Running→Blocked, Ready→Blocked: ¿es posible? ¿qué planificador decide? ejemplo. → #EstadosProceso #Planificadores **[RECICLADO — 2017-05-27 R1 TM T3]**
- **D2)** Pseudocódigo de wait y signal bloqueantes de un semáforo del SO, con sus estructuras de datos. → #Semaforos #Pseudocodigo **[RECICLADO — 2017-05-27 R1 TT P2]**
- **D3)** Condiciones necesarias de deadlock y su relación con la prevención. → #CondicionesDeadlock #PrevencionDeadlock **[RECICLADO]**
- **P1)** Pizzería «La Nonna»: Maestro pizzero (M), Moto delivery (N), Cliente (K), mostrador de 50 cajas, `timbre[]`: a) errores de sincronización; b) inicialización correcta. → #ErroresSincronizacion #ProductorConsumidor
- **P2)** GANTT con KA=0, KB=1, KC=2 y ULTs U1, U3, U2: algoritmo del SO (¿con desalojo?), de la biblioteca de KA (Q, estimaciones…), desde cuándo y cuándo termina KA con jacketing. → #GanttInverso #Hilos #Jacketing
- **P3)** Imprimir «CANADA CAMPEON» con procesos A, C, N, D, CAMPEÓN, sólo con semáforos. → #SecuenciaImpresion #SincronizarSemaforos
- **P4)** GANTT de un estudiante (RR Q=3 para KLTs, SJF con desalojo con estimaciones para ULTs): ¿error y desde qué instante? ¿a qué tiende α si K2U1 desaloja a K2U2 en t=13? (tabla en el PDF). → #GanttInverso #Estimacion #Hilos
- **P5)** Proceso con 3 KLTs (RR Q=2, único proceso) que hacen wait/signal sobre a y b (2 ut no interrumpibles) y `sinopsisByLLM` (3 ut): GANTT con syscalls y desalojos; ¿hay deadlock? ¿cómo evitarlo? → #Deadlock #Gantt #Semaforos

## 2026-07-04 · `2026-07-04_Recuperatorio-TT.pdf`  ·  formato 2026

- **T1)** Respuesta corta: a) arquitectura que deja en kernel sólo lo esencial (microkernel); b) algoritmos que sólo deciden con la CPU libre (sin desalojo); c) primera etapa del ciclo de instrucción; d) interrupciones que no pueden postergarse. → #ArquitecturaSO #Desalojo #Interrupciones #RespuestaCorta
- **T2)** Respuesta corta: a) comportamiento de soluciones de software/hardware ante un recurso no disponible (espera activa); b) problema al modificar un recurso compartido a la vez; c) estrategia de deadlock que baja la utilización de recursos; d) condición que verifica el banquero antes de asignar. → #EsperaActiva #CondicionCarrera #PrevencionDeadlock #EvasionDeadlock #RespuestaCorta
- **D1)** Cómo influyen las interrupciones en los cambios de estado y qué consecuencias traen en la planificación con desalojo. → #Interrupciones #EstadosProceso #Desalojo
- **D2)** Por qué SJF con desalojo da siempre menor espera promedio que FIFO (con ejemplo); dos desventajas. → #AlgoritmosPlanificacion #Estimacion
- **D3)** Dos motivos por los que wait/signal necesitan soporte del SO y no pueden ser funciones de usuario. → #Semaforos #Syscalls **[RECICLADO — 2022-10-15 TT T5]**
- **P1)** Ejecución de A, B, C, D en 0–7 (ráfagas completas): con 4 procesos, instantes de interrupción y estado de A en t=5 si pasa a swapping en t=3; con A y B ULTs del mismo proceso, por qué B ejecuta en t=2 y si podrían ejecutar ambos con 4 procesadores (diagrama en el PDF). → #GanttInverso #Interrupciones #EstadosProceso #Hilos
- **P2)** T, O, R (múltiples instancias) para producir «TOROTORO…»: completar tres semáforos, valores iniciales de SEM_X/Y/Z/W, ¿hacen falta mutex? → #SecuenciaImpresion #ErroresSincronizacion
- **P3)** Proceso con 2 KLTs, VRR Q=3, bibliotecas SJF sin desalojo: ¿cada KLT usa wrappers? completar el GANTT (tabla en el PDF). → #GanttInverso #Hilos #Jacketing
- **P4)** Melodía RE#×4, DO#×2, SOL, SOL# con 4 hilos saxo: sincronizar sólo con semáforos, sin deadlock ni starvation. → #SecuenciaImpresion #SincronizarSemaforos **[RECICLADO — textual de 2018-05-19 TT P2a]**
- **P5)** 3 procesos con wait sobre sem_a…sem_d en órdenes distintos; reescribir waits/signals para que no haya deadlock, liberar lo que no se usa en la siguiente sentencia y no liberar lo que se usa enseguida. → #PrevencionDeadlock #Deadlock #ErroresSincronizacion

---

## Índice inverso: tema → exámenes

Calculado desde las secciones de arriba (un examen cuenta una vez por tag, separando si el tag
aparece en la teoría o en la práctica).

### Por bloque, desde 2022

| Bloque | Exámenes con teoría del bloque | Exámenes con práctica del bloque |
|---|---|---|
| Arquitectura | 29/29 | 2/29 |
| Procesos e hilos | 28/29 | 23/29 |
| Planificación | 27/29 | 29/29 |
| Sincronización | 28/29 | 29/29 |
| Deadlock | 29/29 | 28/29 |

### Desde 2022 (el temario actual) — 29 exámenes

| Tag | Exámenes (teoría) | Exámenes (práctica) | Total | Últimos |
|---|---|---|---|---|
| `#SincronizarSemaforos` | 0 | 28 | **28/29** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#Hilos` | 21 | 23 | **27/29** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#EvasionDeadlock` | 19 | 9 | **25/29** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#Gantt` | 1 | 23 | **23/29** | 2026-05-16 TM · 2026-05-16 TT · 2026-07-04 R1 TM |
| `#Interrupciones` | 21 | 2 | **22/29** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#VoF` | 22 | 0 | **22/29** | 2025-05-24 TT · 2025-06-14 R1 TM · 2025-06-14 R1 TT |
| `#ModosEjecucion` | 21 | 0 | **21/29** | 2025-10-04 TT · 2026-05-16 TM · 2026-05-16 TT |
| `#PrevencionDeadlock` | 20 | 3 | **21/29** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#DeteccionDeadlock` | 17 | 9 | **19/29** | 2025-10-04 TT · 2025-12-02 R1 · 2026-05-16 TT |
| `#Jacketing` | 3 | 17 | **19/29** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#ProductorConsumidor` | 0 | 19 | **19/29** | 2026-05-16 TM · 2026-05-16 TT · 2026-07-04 R1 TM |
| `#AlgoritmosPlanificacion` | 17 | 4 | **18/29** | 2026-05-16 TM · 2026-05-16 TT · 2026-07-04 R1 TT |
| `#CondicionCarrera` | 15 | 3 | **17/29** | 2025-10-04 TT · 2025-12-02 R1 · 2026-07-04 R1 TT |
| `#Semaforos` | 17 | 4 | **17/29** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#Syscalls` | 17 | 0 | **17/29** | 2025-10-04 TT · 2026-05-16 TT · 2026-07-04 R1 TT |
| `#EsperaActiva` | 15 | 2 | **16/29** | 2025-10-04 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#Deadlock` | 5 | 12 | **15/29** | 2026-05-16 TM · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#Starvation` | 14 | 2 | **15/29** | 2025-12-02 R1 · 2026-05-16 TM · 2026-05-16 TT |
| `#EstadosProceso` | 14 | 2 | **14/29** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#SeccionCritica` | 13 | 0 | **13/29** | 2025-05-24 TM · 2025-12-02 R1 · 2026-05-16 TM |
| `#GanttInverso` | 0 | 12 | **12/29** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#Planificadores` | 10 | 3 | **12/29** | 2026-05-16 TM · 2026-05-16 TT · 2026-07-04 R1 TM |
| `#CambioContexto` | 11 | 0 | **11/29** | 2025-10-04 TM · 2026-05-16 TM · 2026-05-16 TT |
| `#Diseno` | 11 | 0 | **11/29** | 2024-12-03 R1 · 2025-06-14 R1 TM · 2026-05-16 TM |
| `#SecuenciaImpresion` | 0 | 11 | **11/29** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#Desalojo` | 10 | 0 | **10/29** | 2025-10-04 TT · 2026-05-16 TM · 2026-07-04 R1 TT |
| `#ImagenProceso` | 10 | 0 | **10/29** | 2025-12-02 R1 · 2026-05-16 TT · 2026-07-04 R1 TM |
| `#CuadroComparativo` | 9 | 0 | **9/29** | 2025-05-24 TT · 2025-10-04 TT · 2025-12-02 R1 |
| `#ErroresSincronizacion` | 0 | 9 | **9/29** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#GrafoAsignacion` | 1 | 8 | **9/29** | 2025-10-04 TM · 2025-10-04 TT · 2026-05-16 TT |
| `#CondicionesDeadlock` | 7 | 1 | **8/29** | 2025-12-02 R1 · 2026-05-16 TM · 2026-07-04 R1 TM |
| `#Estimacion` | 2 | 6 | **8/29** | 2025-12-02 R1 · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#Procesos` | 8 | 0 | **8/29** | 2025-05-24 TM · 2025-10-04 TT · 2026-05-16 TT |
| `#ProcesosVsHilos` | 8 | 0 | **8/29** | 2025-05-24 TT · 2025-12-02 R1 · 2026-05-16 TM |
| `#Banquero` | 0 | 7 | **7/29** | 2022-12-06 R1 · 2023-05-20 TT · 2023-12-05 R1 |
| `#Pseudocodigo` | 7 | 0 | **7/29** | 2025-10-04 TT · 2025-12-02 R1 · 2026-07-04 R1 TM |
| `#MultipleChoice` | 6 | 0 | **6/29** | 2026-05-16 TM · 2026-05-16 TT · 2026-07-04 R1 TM |
| `#ColasMultinivel` | 4 | 1 | **5/29** | 2024-10-05 TM · 2025-06-14 R1 TM · 2026-05-16 TM |
| `#InversionPrioridades` | 3 | 1 | **4/29** | 2026-05-16 TM · 2026-05-16 TT · 2026-07-04 R1 TM |
| `#Livelock` | 4 | 0 | **4/29** | 2024-05-18 TT · 2025-12-02 R1 · 2026-05-16 TT |
| `#Multiprocesador` | 0 | 4 | **4/29** | 2024-12-03 R1 · 2025-10-04 TT · 2026-05-16 TT |
| `#RespuestaCorta` | 4 | 0 | **4/29** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#ArquitecturaSO` | 3 | 0 | **3/29** | 2022-05-21 TT · 2025-10-04 TT · 2026-07-04 R1 TT |
| `#Metricas` | 0 | 2 | **2/29** | 2022-12-06 R1 · 2025-06-14 R1 TT |
| `#EntradaSalida` | 1 | 0 | **1/29** | 2025-10-04 TM |

### Todo el dataset — 39 exámenes (incluye `#Filesystem` de 2017, fuera de temario)

| Tag | Exámenes (teoría) | Exámenes (práctica) | Total | Últimos |
|---|---|---|---|---|
| `#Hilos` | 27 | 30 | **37/39** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#SincronizarSemaforos` | 0 | 37 | **37/39** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#Gantt` | 1 | 31 | **31/39** | 2026-05-16 TM · 2026-05-16 TT · 2026-07-04 R1 TM |
| `#EvasionDeadlock` | 21 | 13 | **29/39** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#VoF` | 29 | 0 | **29/39** | 2025-05-24 TT · 2025-06-14 R1 TM · 2025-06-14 R1 TT |
| `#ModosEjecucion` | 27 | 0 | **27/39** | 2025-10-04 TT · 2026-05-16 TM · 2026-05-16 TT |
| `#DeteccionDeadlock` | 22 | 13 | **26/39** | 2025-10-04 TT · 2025-12-02 R1 · 2026-05-16 TT |
| `#AlgoritmosPlanificacion` | 23 | 5 | **25/39** | 2026-05-16 TM · 2026-05-16 TT · 2026-07-04 R1 TT |
| `#Interrupciones` | 24 | 2 | **25/39** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#PrevencionDeadlock` | 23 | 4 | **25/39** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#Semaforos` | 25 | 5 | **25/39** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#Syscalls` | 25 | 0 | **25/39** | 2025-10-04 TT · 2026-05-16 TT · 2026-07-04 R1 TT |
| `#Jacketing` | 4 | 20 | **23/39** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#ProductorConsumidor` | 1 | 21 | **22/39** | 2026-05-16 TM · 2026-05-16 TT · 2026-07-04 R1 TM |
| `#EsperaActiva` | 20 | 2 | **21/39** | 2025-10-04 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#CondicionCarrera` | 18 | 3 | **20/39** | 2025-10-04 TT · 2025-12-02 R1 · 2026-07-04 R1 TT |
| `#Starvation` | 19 | 2 | **20/39** | 2025-12-02 R1 · 2026-05-16 TM · 2026-05-16 TT |
| `#EstadosProceso` | 17 | 3 | **18/39** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#SeccionCritica` | 18 | 0 | **18/39** | 2025-05-24 TM · 2025-12-02 R1 · 2026-05-16 TM |
| `#Deadlock` | 5 | 13 | **16/39** | 2026-05-16 TM · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#CambioContexto` | 14 | 2 | **15/39** | 2025-10-04 TM · 2026-05-16 TM · 2026-05-16 TT |
| `#Planificadores` | 12 | 4 | **15/39** | 2026-05-16 TM · 2026-05-16 TT · 2026-07-04 R1 TM |
| `#GanttInverso` | 0 | 14 | **14/39** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#SecuenciaImpresion` | 0 | 14 | **14/39** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#Desalojo` | 13 | 0 | **13/39** | 2025-10-04 TT · 2026-05-16 TM · 2026-07-04 R1 TT |
| `#CuadroComparativo` | 12 | 0 | **12/39** | 2025-05-24 TT · 2025-10-04 TT · 2025-12-02 R1 |
| `#Diseno` | 12 | 0 | **12/39** | 2024-12-03 R1 · 2025-06-14 R1 TM · 2026-05-16 TM |
| `#ImagenProceso` | 12 | 0 | **12/39** | 2025-12-02 R1 · 2026-05-16 TT · 2026-07-04 R1 TM |
| `#Banquero` | 0 | 11 | **11/39** | 2022-12-06 R1 · 2023-05-20 TT · 2023-12-05 R1 |
| `#CondicionesDeadlock` | 10 | 1 | **11/39** | 2025-12-02 R1 · 2026-05-16 TM · 2026-07-04 R1 TM |
| `#GrafoAsignacion` | 1 | 10 | **11/39** | 2025-10-04 TM · 2025-10-04 TT · 2026-05-16 TT |
| `#Procesos` | 10 | 0 | **10/39** | 2025-05-24 TM · 2025-10-04 TT · 2026-05-16 TT |
| `#ProcesosVsHilos` | 10 | 0 | **10/39** | 2025-05-24 TT · 2025-12-02 R1 · 2026-05-16 TM |
| `#ErroresSincronizacion` | 0 | 9 | **9/39** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#Estimacion` | 2 | 7 | **9/39** | 2025-12-02 R1 · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#Pseudocodigo` | 8 | 1 | **9/39** | 2025-10-04 TT · 2025-12-02 R1 · 2026-07-04 R1 TM |
| `#ColasMultinivel` | 5 | 2 | **7/39** | 2024-10-05 TM · 2025-06-14 R1 TM · 2026-05-16 TM |
| `#MultipleChoice` | 6 | 0 | **6/39** | 2026-05-16 TM · 2026-05-16 TT · 2026-07-04 R1 TM |
| `#InversionPrioridades` | 4 | 1 | **5/39** | 2026-05-16 TM · 2026-05-16 TT · 2026-07-04 R1 TM |
| `#Multiprocesador` | 0 | 5 | **5/39** | 2024-12-03 R1 · 2025-10-04 TT · 2026-05-16 TT |
| `#ArquitecturaSO` | 4 | 0 | **4/39** | 2022-05-21 TT · 2025-10-04 TT · 2026-07-04 R1 TT |
| `#Livelock` | 4 | 0 | **4/39** | 2024-05-18 TT · 2025-12-02 R1 · 2026-05-16 TT |
| `#RespuestaCorta` | 4 | 0 | **4/39** | 2026-05-16 TT · 2026-07-04 R1 TM · 2026-07-04 R1 TT |
| `#Filesystem` | 2 | 2 | **2/39** | 2017-10-07 TM · 2017-10-07 TT |
| `#Metricas` | 0 | 2 | **2/39** | 2022-12-06 R1 · 2025-06-14 R1 TT |
| `#EntradaSalida` | 1 | 0 | **1/39** | 2025-10-04 TM |

## Problemas reciclados

Practicar uno sirve por todos los de su grupo:

**Práctica**
- **GANTT de KA/KB/KC con ULTs (deducir algoritmos, jacketing):** `2025-05-24 TM P1` ≡ `2026-05-16 TM P2` ≡ `2026-05-16 TT P2`. **Cayó en los dos turnos del último parcial.**
- **Tres procesos con recursos A, B, C = 1 (P1 con `cond`), «¿por qué el SO bloquea a P1?» (evasión):** `2024-10-05 TM P3` ≡ `2026-05-16 TM P5` (textual).
- **Melodía de saxos RE#×4, DO#×2, SOL, SOL#:** `2018-05-19 TT P2` ≡ `2026-07-04 R1 TT P4` (textual).
- **A/B/C con `valorGenerado`, `mutexAcum`, `acum`:** `2025-06-14 R1 TM P3` ≈ `2026-05-16 TM P1`.
- **Detección con matrices, totales 6-6-6-6:** `2023-10-07 TM P3` ≡ `2023-12-19 R2 P1` (textual).
- **Evasión: «vector mínimo de recursos totales» + «petición que el SO no otorgaría»:** `2017-05-13 TM P3` ≈ `2017-05-13 TT P3` ≈ `2019-05-11 TM P2` ≈ `2022-10-15 TM P3`.
- **Secuencias de impresión con semáforos:** ALABAR (2018), CASACASA (2024), MACARENA (2025), Sabalero (2023), Málaga (2026), CANADA CAMPEON (2026), TORO (2026), saxos (2018, 2026). Es el formato de sincronización más repetido de los últimos años.
- **Deadlock por orden de pedido entre dos mutex (A→B vs B→A) con GANTT:** `2024-05-18 TM P3` ≈ `2025-05-24 TM P3` ≈ `2026-07-04 R1 TM P5`.

**Teoría**
- **Prevención (y vs. evasión):** aparece casi en cada examen — ver `#PrevencionDeadlock`.
- **«Interrupción ⇒ al menos un cambio de modo» / «syscall ⇒ sólo dos cambios de modo»:** `2022-05-21 TM T1` ≈ `2023-12-19 R2 T1` ≡ `2024-07-23 R1 T1`.
- **Syscall en curso + interrupción: «se espera a que termine por ser código del SO»:** `2017-10-07 TM T2A` ≡ `2025-06-14 R1 TM T1A`.
- **Forma correcta/incorrecta de operar sobre el HW:** `2019-05-11 TM T3` ≡ `2025-05-24 TM T1`.
- **Semáforos como buena solución + atomicidad de wait/signal:** `2017-10-07 TM T4` ≈ `2025-05-24 TM T3` ≈ `2026-05-16 TM D2`.
- **Por qué los semáforos necesitan soporte del SO:** `2022-10-15 TT T5` ≈ `2026-07-04 R1 TT D3`.
- **Eventos de re-planificación con desalojo:** `2019-05-11 TT T5` ≡ `2023-07-25 R1 T2`.
- **Respirador artificial y estrategias de deadlock:** `2022-10-15 TM T5` ≡ `2023-12-19 R2 T5`.
- **ULT «Running» con proceso «Ready»:** `2022-05-21 TT T4A` ≡ `2023-12-19 R2 T3A` ≈ `2024-07-23 R1 T3`.
- **Biblioteca sin desalojo + syscalls directas ⇒ no hay thread switch:** `2022-10-15 TT T3A` ≡ `2023-12-19 R2 T3B`.
- **Transiciones de estado con ejemplos:** `2017-05-27 R1 TM T3` ≈ `2026-07-04 R1 TM D1`.
- **Implementar wait/signal en pseudocódigo:** `2017-05-27 R1 TT P2` ≈ `2026-07-04 R1 TM D2`.
- **Servidor multiprocesador: combinación de procesos e hilos:** `2023-10-07 TM T2` ≈ `2024-05-18 TM T2` ≈ `2026-05-16 TM D1`.
- **Syscall vs wrapper / portabilidad:** `2019-05-11 TT T1` ≈ `2024-05-18 TM T1`; `2022-07-18 R1 T1` ≈ `2025-06-14 R1 TT T1`.

## Equivalencias

- **`2023-12-19_Recuperatorio2`** no es un examen nuevo: reúne ítems textuales de
  `2022-10-15` (TM T5, TT T3A) y `2023-10-07` (TM P3). Practicarlo aparte suma poco.

## Fuera de dataset

- Los ítems `#Filesystem` de 2017 (FAT, UFS, hardlinks, bloques libres) corresponden a un
  temario viejo del 1P: hoy filesystem va en el 2P. No cuentan para las frecuencias.
- Las **resoluciones** de cátedra están en `resueltos/` (una por examen, mismo nombre +
  `_resolucion`). No se indexan: se usan para corregirse al practicar.
- Los cuadros comparativos del Notion y los de cátedra (`../../fuentes/cuadro-*.pdf`) son
  material de estudio, no exámenes.

---

_Índice generado el 2026-09-30: primero con la teoría de 19 instancias 2023–2025 del Notion
público y ampliado el mismo día con la capa de texto de los **39 PDFs** de
`F:\Descargas\Parciales-20260930` (2017-05-13 → 2026-07-04, teoría + práctica), renombrados
a `AAAA-MM-DD_<Parcial|Recuperatorio>[-TM|-TT].pdf`._
