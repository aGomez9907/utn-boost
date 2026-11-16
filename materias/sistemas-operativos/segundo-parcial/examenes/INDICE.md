# Índice de parciales — Segundo Parcial SO

> **Para qué sirve:** este archivo es la **única representación textual** de los segundos
> parciales de Sistemas Operativos (41 exámenes, 2017 → 2026). Los PDFs tienen capa de texto,
> pero varias tablas de páginas, TLB y estructuras de FS están como imagen: acá quedan los
> enunciados curados, con los datos de las tablas cuando se pudieron leer (lo que no, se marca
> `[tabla en imagen, ver PDF]`). Para cualquier análisis (frecuencias, simulacros, plan) se
> grepea **este archivo**, nunca se re-leen los PDFs.
>
> **Cómo buscar** (desde esta carpeta, `examenes/`):
> ```bash
> grep -n "#AccesosBloques" INDICE.md      # «¿cuántos accesos a bloques para leer…?» (EXT2/FAT)
> grep -n "#AlgoritmosReemplazo" INDICE.md # trazas de reemplazo de páginas (Clock-M, LRU…)
> grep -n "#TablaFAT" INDICE.md            # seguir cadenas y calcular el tamaño de la FAT
> grep -n "#Thrashing" INDICE.md           # la pregunta teórica más repetida de memoria virtual
> grep -n "^## " INDICE.md                 # listar los 41 exámenes por fecha
> grep -n "RECICLADO" INDICE.md            # ítems repetidos entre fechas
> ```
> **Mantenimiento:** al agregar un parcial nuevo, sumá su sección con los mismos tags y
> regenerá el índice inverso del final (se calcula desde las secciones).

## Estructura del examen (cómo evolucionó)

| Período | Teoría | Práctica | Aprobación |
|---|---|---|---|
| **2017 → 1C2025** | 5 preguntas «responda brevemente, justifique» (1 o 2 son V/F de dos incisos) | **3 ejercicios** | 3 preguntas + 1,5 ejercicios (2 ejercicios en 2017) |
| **2C2025** | 7–8 **single choice** + 3 a desarrollar | **5 ejercicios** a desarrollar | 4 SC + 1,5 a desarrollar + 3 ejercicios |
| **1C2026 (vigente)** | **Parte 1** (sin justificar): 2 preguntas de 4 ítems cada una (respuestas cortas o single choice) · **Parte 2**: 3 a desarrollar | **Parte 1** (sin justificar): 1–2 ejercicios de 4 ítems · **Parte 2**: 3 a desarrollar | **3 puntos teóricos + 3 prácticos** |

- **Temario estable desde 2022:** memoria real (particiones, segmentación, paginación,
  segmentación paginada, TLB, tablas multinivel/invertida), memoria virtual (page fault,
  asignación y sustitución, algoritmos de reemplazo, thrashing) y file systems (FAT, EXT2/UFS,
  asignación de bloques, links, permisos, archivos abiertos, locks, archivos mapeados).
- **2017–2019:** el 2P incluía **planificación de disco** (SCAN, SSTF, N-STEP-SCAN…), **RAID**,
  **E/S** y, en 2C2017, **deadlock**. Ya no entran: esos ítems se marcan con tags de «fuera de
  temario» y quedan fuera del análisis.
- **Práctica típica (2022 → 2026):** un ejercicio de **EXT2** (tamaños máximos + accesos a
  bloques), uno de **FAT** (cadena en la tabla, tamaño de la tabla, tamaños máximos), uno de
  **memoria virtual** (traza con Clock modificado o LRU, o deducir el algoritmo) y uno de
  **segmentación / segmentación paginada** (traducir direcciones, armar la tabla, best fit).
  Cada vez más ejercicios **integradores** que mezclan memoria y FS.
- Resoluciones de cátedra de cada examen en `resueltos/` (`<mismo nombre>_resolucion.pdf`).

## Leyenda de tags

**Memoria real:** `#Particiones` (fijas / dinámicas) `#BuddySystem` `#Segmentacion`
`#Paginacion` `#SegmentacionPaginada` `#Fragmentacion` `#Compactacion` `#AlgoritmosUbicacion`
(first / best / worst fit) `#DireccionesLogicas` (reubicación, binding, MMU, hardware)
`#TraduccionDirecciones` (ejercicio: pasar DL ↔ DF, reconstruir tablas) `#PaginacionJerarquica`
`#TablaInvertida` `#TLB` `#CompartirMemoria` `#TamaniosMemoria` (tamaño máximo de proceso,
bits, fragmentación máxima)

**Memoria virtual:** `#MemoriaVirtual` `#PageFault` `#Thrashing` `#AsignacionSustitucion`
(fija/dinámica, local/global) `#AlgoritmosReemplazo` (traza de reemplazo) `#ClockModificado`
`#Clock` `#LRU` `#FIFO` `#DeducirAlgoritmo` (¿qué algoritmo se usó?) `#Localidad`
`#BitsTablaPaginas` (presencia / uso / modificado, formato de la entrada)

**File systems:** `#FAT` `#EXT2` `#AccesosBloques` (cuántos accesos para leer/escribir)
`#TamaniosFS` (máximo teórico/real de FS y de archivo) `#TablaFAT` (seguir la cadena, tamaño de
la tabla) `#AsignacionBloques` (contigua / enlazada / indexada) `#Links` (hard / soft)
`#Permisos` (unix, ACL, matriz) `#ArchivosAbiertos` (tablas global y por proceso, open/close)
`#Locks` `#ArchivosMapeados` `#EspacioLibre` `#FCB` `#Directorios` `#DisenoInodo` (proponer
configuración de inodo / tamaño de bloque) `#MigracionFS` (copiar o mover entre FAT y EXT)
`#Swap`

**Fuera de temario actual:** `#PlanificacionDisco` `#RAID` `#EntradaSalida` `#Deadlock`

**Transversales (forma de la consigna):** `#VoF` `#MultipleChoice` `#RespuestaCorta`
`#CuadroComparativo` `#Diseno` `#Integrador` (mezcla memoria y FS en un mismo ejercicio)

> Cada ítem es una línea `- **Tn)** / **Pn)** enunciado → #Tag #Tag`. `SCn` = single choice,
> `Dn` = teórica a desarrollar (formato 2C2025). El primer tag es el tema principal.

---

## 2017-07-01 · `2017-07-01_Parcial-TM.pdf`

- **T1)** V/F: a) Buddy System sufre fragmentación interna y externa, igual que la segmentación paginada; b) la lectura de un dato dentro de una página puede implicar más de tres accesos a memoria. → #BuddySystem #Fragmentacion #PaginacionJerarquica #VoF
- **T2)** ¿Qué problema presenta la tabla de páginas invertida con memoria virtual? → #TablaInvertida #MemoriaVirtual
- **T3)** Ventaja y desventaja de N-STEP-SCAN sobre SCAN. → #PlanificacionDisco
- **T4)** Compare las estrategias de asignación de bloques de EXT2 y FAT32. Para un archivo de 1 MiB con igual tamaño de bloque, ¿puede diferir el tamaño asignado? → #AsignacionBloques #EXT2 #FAT
- **T5)** Pasos para acceder a un bloque de datos de un archivo a través de: a) un hardlink; b) un softlink. → #Links
- **P1)** Disco de 4 GiB con FAT32, clusters de 4 KiB, NSTEP-CSCAN con N=3: pedidos a pistas 10, 50, 30, 210 y luego 60, 220, 50; brazo en 70. → #PlanificacionDisco
- **P2)** Partición de 1 GiB con UFS: punteros de 32 bits, inodos con 10 directos, 2 IS y 1 ID, bloques de 1 KiB. Baja un archivo de 10 MiB pero no uno de 100 MiB. a) ¿Qué problema hubo? Proponer otra configuración. b) Migrar el archivo de 10 MiB a FAT32 con bloques de 2 KiB: accesos a bloques y estructuras modificadas. → #EXT2 #TamaniosFS #DisenoInodo #MigracionFS #AccesosBloques
- **P3)** Paginación bajo demanda, asignación variable y reemplazo global, 3 procesos, tabla de marcos (PB 3→ pág 11 U1 M1; PA 2 pág 3 U1 M0; PC 9 pág 4 U1 M0; PA 11 pág 6 U0 M0; PA 7 pág 5 U0 M1; PC 4 pág 1 U1 M1; PB 5 pág 0 U1 M1). La DL 300Ah referencia la página 3 (frame 2). Pedidos: PB A100h L, PA 2013h E, PA 5E12h L, PC 1AEFh E, PB B010h L. a) Estado final y fallos con Clock modificado (puntero en marco 3); b) páginas escritas a disco; c) DF de 2013h. → #AlgoritmosReemplazo #ClockModificado #TraduccionDirecciones

## 2017-07-01 · `2017-07-01_Parcial-TT.pdf`

- **T1)** Compare particionamiento fijo (particiones iguales) contra dinámico. → #Particiones #CuadroComparativo
- **T2)** Problema de la tabla de páginas invertida con memoria virtual. **[RECICLADO]** → #TablaInvertida #MemoriaVirtual
- **T3)** RAID 0+1 y RAID 5: ¿cuántos discos pueden fallar? → #RAID
- **T4)** Describa el área de swap. ¿Qué asignación de bloques es ideal para esa partición? → #Swap #AsignacionBloques
- **T5)** Funcionamiento de los archivos mapeados a memoria y cuándo conviene usarlos. → #ArchivosMapeados
- **P1)** Tabla de páginas invertida (frames de 4 KB, 10 frames, hash `MOD(Página + PID², 10)`): a) colisiones y cómo se resolvieron; b) DF de la DL 20B00h del proceso 5; c) DL de la DF 2CCAh. → #TablaInvertida #TraduccionDirecciones
- **P2)** Disco de 4 GiB con FAT16: a) tamaño mínimo de cluster; b) leer 70 KB: accesos a la FAT y a clusters; c) tamaño máximo teórico y real de un archivo; d) proponer un UFS con archivos del tamaño del disco y menos fragmentación interna. **[RECICLADO]** → #FAT #TamaniosFS #AccesosBloques #DisenoInodo
- **P3)** Disco de 100 cilindros: FSCAN y N-STEP-SCAN. → #PlanificacionDisco

## 2017-07-12 · `2017-07-12_Recuperatorio.pdf`

- **T1)** Cómo compartir memoria en paginación con tabla normal y con tabla invertida (graficar). → #CompartirMemoria #TablaInvertida
- **T2)** Operaciones internas del SO en open/close de un archivo. → #ArchivosAbiertos
- **T3)** V/F: a) E/S no bloqueante implica asincrónica; b) FSCAN es el que más respeta el orden de llegada salvo FIFO. → #EntradaSalida #PlanificacionDisco #VoF
- **T4)** Defina thrashing. ¿Aumenta si se incrementa la memoria física, el nivel de multiprogramación o el tamaño de página? → #Thrashing
- **T5)** Situación donde alcanza Propietario|Grupo|Resto; mostrarla en UFS; agregar un requerimiento que pida otra estrategia. → #Permisos
- **P1)** Paginación jerárquica de 2 niveles (DL de 32 bits, frames de 64 KiB), asignación fija de 2 frames y LRU local; PA usa frames 9 y 10, PB 5 y 7; TLB de 100 entradas sin campo de proceso. Accesos: PA AAAA1234h, PA AAAA2234h, PB AAAA0101h, PB AA102334h, PB AAAA4452h, PB 32544111h. Por acceso: PF, accesos a TLB y a tablas, DF, estado de la TLB. → #PaginacionJerarquica #TLB #LRU #AlgoritmosReemplazo #TraduccionDirecciones
- **P2)** EXT2 con bloques de 4 KiB, punteros de 4 bytes, inodos 10 PD + 1 IS + 1 ID. Listado `/home` (alumnos `drwxrwxr-x`, docente `drwxr-x---`) y `/home/docente/parcial.txt` (`-rw-r--r--`, 175K, 2 hl). a) Tamaño máximo teórico de archivo; b) accesos para leer parcial.txt; c) ¿qué pasa si un alumno accede a /home/docente?, ¿pueden acceder a parcial.txt con un softlink / un hardlink en /home/alumnos?, ¿y si el docente lo elimina? **[RECICLADO]** → #EXT2 #Permisos #Links #AccesosBloques #TamaniosFS
- **P3)** Disco de 100 cilindros: SSTF y C-SCAN. → #PlanificacionDisco

## 2017-11-18 · `2017-11-18_Parcial-TM.pdf`

- **T1)** Utilidad de la TLB, cuándo se lee y se escribe, por qué es importante en paginación jerárquica. → #TLB #PaginacionJerarquica
- **T2)** Evasión vs prevención de deadlocks. → #Deadlock
- **T3)** V/F sobre E/S no bloqueante y planificación de disco. → #EntradaSalida #PlanificacionDisco #VoF
- **T4)** Opciones al asignar frames en paginación por demanda (tipo de asignación y tipo de sustitución): combinaciones posibles e imposibles. **[RECICLADO]** → #AsignacionSustitucion
- **T5)** Compare Buddy System, segmentación y paginación: fragmentación interna, externa, asignación contigua y complejidad. → #BuddySystem #Segmentacion #Paginacion #CuadroComparativo
- **P1)** Banquero con matrices. → #Deadlock
- **P2)** Paginación bajo demanda, asignación fija de 3 frames y reemplazo local; `[tabla en imagen, ver PDF]`. 1) La DF B31Eh (frame 11) contiene una página del proceso X: ¿qué DL la generó? 2) Tras referenciar B1A0h L, C451h L, A11Eh L, B0E0h E, 3EA1h E, 5100h L se llega a un estado final: ¿qué algoritmos pudieron usarse y cuáles no? → #DeducirAlgoritmo #AlgoritmosReemplazo #TraduccionDirecciones
- **P3)** Disco CHS: SCAN, SSTF, N-STEP-SCAN. → #PlanificacionDisco

## 2017-11-18 · `2017-11-18_Parcial-TT.pdf`

- **T1)** Diferencias entre tabla de páginas de un nivel, multinivel e invertida: tamaño, accesos a memoria y accesos a disco en un reemplazo. **[RECICLADO]** → #PaginacionJerarquica #TablaInvertida #CuadroComparativo
- **T2)** V/F sobre deadlock y SSTF. → #Deadlock #PlanificacionDisco #VoF
- **T3)** E/S no bloqueantes. → #EntradaSalida
- **T4)** Principio de localidad y su relación con Clock modificado. → #Localidad #ClockModificado
- **T5)** Prevención de deadlock por condición. → #Deadlock
- **P1)** Detección de deadlock con matrices. → #Deadlock
- **P2)** Memoria virtual paginada con grado de multiprogramación 4. Mediciones: a) CPU 13 %, disco 97 %; b) CPU 87 %, disco 3 %; c) CPU 13 %, disco 3 %. ¿Qué pasa en cada caso? ¿Se puede aumentar el grado de multiprogramación? Ejemplificar con trazas y Clock. **[RECICLADO]** → #Thrashing #MemoriaVirtual
- **P3)** Disco: FSCAN y SCAN, inanición. → #PlanificacionDisco

## 2018-07-07 · `2018-07-07_Parcial-TM.pdf`

- **T1)** Políticas y estrategias a definir con paginación con memoria virtual; combinaciones posibles. **[RECICLADO]** → #AsignacionSustitucion #MemoriaVirtual
- **T2)** Al traducir una DL, ¿la MMU debe invocar al SO para validar los límites del proceso? → #DireccionesLogicas
- **T3)** Al eliminar un archivo en UFS, ¿alcanza con marcar el inodo como libre y borrar la entrada de directorio? → #EXT2 #EspacioLibre #Links
- **T4)** N-STEP-SCAN vs F-SCAN. → #PlanificacionDisco
- **T5)** V/F: a) Buddy System no puede generar fragmentación externa; b) la tabla FAT tiene tantas entradas como bloques pueda direccionar. → #BuddySystem #TablaFAT #VoF
- **P1)** Dos discos con FSCAN y SSTF. → #PlanificacionDisco
- **P2)** UFS con un archivo de texto; bloques con contenido `[tabla en imagen, ver PDF]`. a) Número de bloque leído si el contenido es «hola» y se consumieron 8 KiB; b) tamaño máximo teórico y real de un archivo (12 PD + IS + ID + IT; fragmentación interna máxima 2047 bytes; FS direcciona 32 ZiB; disco de 32 GiB en dos particiones de 16 GiB). → #EXT2 #AccesosBloques #TamaniosFS
- **P3)** Sistema de 16 bits sin MV, 64 KiB, segmentación paginada. PID1: S0 (RX) marcos 7, 6, 10; S1 (RW) marcos 5, 11. PID2: S0 (RX) marcos 14, 1, 2, 3, 4; S1 (RW) marcos 8, 9, 12. a) DL de las DF 5111h, B333h, 8111h y 7444h; b) ¿se puede cargar otra instancia del Programa 1 sin finalizar procesos?; c) tamaño máximo teórico y real de un proceso; d) fragmentación externa e interna máximas por proceso. **[RECICLADO]** → #SegmentacionPaginada #TraduccionDirecciones #CompartirMemoria #TamaniosMemoria

## 2018-07-07 · `2018-07-07_Parcial-TT.pdf`

- **T1)** V/F: el address binding en tiempo de ejecución transforma las referencias en físicas al usarlas y quedan así hasta que el proceso termina. → #DireccionesLogicas #VoF
- **T2)** V/F: en particionamiento dinámico, Best-fit tiene mejor performance que Worst-fit. → #AlgoritmosUbicacion #VoF
- **T3)** V/F: todos los algoritmos de disco pueden sufrir inanición. → #PlanificacionDisco #VoF
- **T4)** V/F: en UFS, si todos los bloques de datos están ocupados es imposible crear un archivo nuevo. → #EXT2 #EspacioLibre #VoF
- **T5)** V/F: con paginación virtual siempre conviene asignación enlazada para la partición de swap. → #Swap #AsignacionBloques #VoF
- **P1)** Disco con FAT32: N-Step-SCAN y SSTF. → #PlanificacionDisco
- **P2)** Cantidad máxima de archivos de tamaño mínimo: a) UFS con bloques de 4 KiB, punteros de 4 bytes, entradas de directorio de 64 bytes; b) FAT32 con clusters de 8 KiB y entradas de 32 bytes; c) máximo de hard links a un archivo en a); d) tamaño máximo teórico de la FAT en b). Inodo: 15 PD, 1 IS, 2 ID; todo en el directorio raíz. → #EXT2 #FAT #Directorios #TablaFAT #Links
- **P3)** 64 KB de memoria física, paginación por demanda, Clock modificado y sustitución global; todos los frames asignados a 4 procesos de 100 KB. P1: pág0 F5 UMP, pág1 F2 UP, pág2 F1 –, pág3 F7 –. P2: pág0 – –, pág1 F7 P, pág2 F4 UP, pág3 F1 –. P3: pág0 F3 MP, pág1 F1 –, pág2 F6 MP, pág3 F1 UP. P4: pág0 F1 –, pág1 F4 –, pág2 F1 –, pág3 F0 P. a) Traza de las lecturas P2-7800, P1-18010, P4-83045 (frames asignados en orden, puntero en el frame 5); b) tamaño de páginas y frames, y la referencia anterior sabiendo que fue `variable = 1`. **[RECICLADO]** → #AlgoritmosReemplazo #ClockModificado #TraduccionDirecciones #TamaniosMemoria

## 2018-07-18 · `2018-07-18_Recuperatorio.pdf`

- **T1)** V/F: a) un archivo original, dos hardlinks y un softlink usan 4 inodos; b) con asignación de direcciones en tiempo de compilación no se puede usar memoria virtual. → #Links #DireccionesLogicas #VoF
- **T2)** E/S asíncrona y síncrona no bloqueante. → #EntradaSalida
- **T3)** Con 3 procesos, ¿cuántas tablas de páginas hay con TP convencional y con TP invertida? ¿Cómo se accede a una DL en cada caso? → #TablaInvertida #Paginacion
- **T4)** Archivos de dos bloques: diferencia de accesos para llegar al 2.º bloque en UFS y en FAT. → #AccesosBloques #EXT2 #FAT
- **T5)** ¿Para qué sirve una ACL? ¿Sería útil en una partición de swap? → #Permisos #Swap
- **P1)** Salida de `ls -l` (inodo 4 `-rwxrw-r--` 3 refs «carlitos» 150 bloques; inodo 8 `lrwxrwxrwx` «luis -> miguel» 1 bloque; inodo 9 `drwxrwxw--` «the_dir» 10 bloques; inodo 4 «miguel»); partición de 2 TiB. 1) ¿Por cuántos lugares se accede al contenido de «carlitos»? ¿Un hardlink al inodo 9 incrementa las referencias? 2) ¿Qué configuración de inodo permite leer «the_dir» con 10 accesos y «miguel» con 153? 3) Tamaño de «luis». → #Links #EXT2 #DisenoInodo #AccesosBloques
- **P2)** Paginación bajo demanda, asignación fija y reemplazo local, 14 bits; `[tabla en imagen, ver PDF]`. Proceso A: 0A34h E, 3810h L, 07AEh E, 990Ah E, D61Bh E. Proceso B: 90A2h E, 8A10h E, 28A3h L. a) Bits de página y desplazamiento; b) estado tras cada referencia, PF y escrituras a disco con Clock modificado. → #AlgoritmosReemplazo #ClockModificado
- **P3)** Disco: N-STEP-SCAN y C-SCAN. → #PlanificacionDisco

## 2018-11-24 · `2018-11-24_Parcial-TM.pdf`

- **T1)** Diferencia de operaciones del FS al ejecutar `rm pepito` si pepito es hardlink o softlink. → #Links
- **T2)** ¿Qué estrategia de asignación de memoria usaría? a) mínimo overhead de traducción sin fragmentación interna; b) traducción sencilla minimizando ambas fragmentaciones. → #Particiones #Segmentacion #Paginacion #Diseno
- **T3)** TLB: para qué se usa, cuándo se lee y escribe, ventaja con paginación jerárquica. **[RECICLADO]** → #TLB #PaginacionJerarquica
- **T4)** FAT vs UFS: ¿puede haber un caso con igual cantidad de accesos a disco para buscar un bloque? ¿Y distinta? → #AccesosBloques #FAT #EXT2
- **T5)** V/F sobre E/S asíncrona y FSCAN/N-STEP-SCAN. → #EntradaSalida #PlanificacionDisco #VoF
- **P1)** Disco CHS: C-LOOK y SSTF. → #PlanificacionDisco
- **P2)** UFS con inodo de 10 PD, 1 IS y 2 ID; el IS accede a 256 bloques de datos; el FS direcciona 4G bloques, partición de 4 GiB. a) Tamaño máximo teórico y real de un archivo; b) dos modificaciones para que un archivo llegue a 256 MiB. → #EXT2 #TamaniosFS #DisenoInodo
- **P3)** Segmentación paginada con 5 segmentos por proceso, multiprogramación 8; tabla de páginas del segmento (marco, P, U, M, última referencia) `[datos parciales en el texto, ver PDF]`; fragmentación interna promedio 20 KiB. 1) La DL 0C02221h genera la DF 01221h: ¿qué segmento es?, ¿qué algoritmo pudo usarse y cuál no? 2) Máxima fragmentación externa y tamaño máximo de un proceso. → #SegmentacionPaginada #DeducirAlgoritmo #TraduccionDirecciones #TamaniosMemoria

## 2018-11-24 · `2018-11-24_Parcial-TT.pdf`

- **T1)** Traducción de DL a DF en paginación. Páginas grandes o chicas: fragmentación interna, externa y tamaño de la tabla. **[RECICLADO]** → #Paginacion #Fragmentacion
- **T2)** Opciones para dar permisos a un archivo; ¿cuál ocupa menos espacio? → #Permisos
- **T3)** Sistema de cálculo con paginación y MV: CPU al 10 %, disco al 80 %. ¿Sirve aumentar el grado de multiprogramación? **[RECICLADO]** → #Thrashing
- **T4)** V/F: a) leer un dato de una página puede implicar más de un acceso a disco; b) A, B (softlink de A) y C (softlink de B): si se elimina B, C queda inválido y A inaccesible. → #PageFault #Links #VoF
- **T5)** SSTF, FSCAN y N-step-SCAN. → #PlanificacionDisco
- **P1)** Disco de 2 TiB con Ext2 (bloques de 4 KiB, punteros de 8 bytes, 10 PD + IS + ID); lo formatea con FAT32 manteniendo el tamaño de bloque. a) ¿Qué problema tuvo y cómo se soluciona?; b) ¿obtuvo alguna ventaja?; c) ¿qué fragmentación quiere mantener baja? → #FAT #EXT2 #TamaniosFS #MigracionFS
- **P2)** Dos discos: SSTF vs SCAN. → #PlanificacionDisco
- **P3)** Paginación jerárquica con igual cantidad de bits por nivel, 3 marcos libres, bitmap de marcos (libres: 20, 25, 31). TP 1er nivel: pág0 M40 P1, pág1 M2 P0, pág2 M2 P0, pág3 M10 P0, pág4 M30 P0. TP 2.º nivel pág 3: 0→15 P0, 1→12 P0, 2→2 P1, 3→11 P1, 4→1 P0. TLB (hexa): 1020→11 A, A101→C A, 0301→AA B, 1111→10 A, 0022→4 C. Se desalojó PB y ejecuta PA. Traducir A1011111h, 030110ABh, 03030001h. **[RECICLADO]** → #PaginacionJerarquica #TLB #PageFault #TraduccionDirecciones

## 2019-07-06 · `2019-07-06_Parcial-TM.pdf`

- **T1)** Ventajas de la paginación jerárquica con memoria virtual; compararla con la tabla invertida (forma de acceso, tamaño). → #PaginacionJerarquica #TablaInvertida
- **T2)** Problemas de la asignación contigua y cómo los soluciona la indexada; ventajas de la contigua. → #AsignacionBloques
- **T3)** Páginas de 64 KiB y archivos mapeados siempre menores a 30 KiB: ¿qué problema hay y cómo se soluciona? → #ArchivosMapeados #Fragmentacion
- **T4)** V/F: a) al detectar thrashing, bajar el nivel de multiprogramación siempre lo soluciona; b) un hardlink a un archivo de otro FS de tipo UFS incrementa el contador de referencias. **[RECICLADO]** → #Thrashing #Links #VoF
- **T5)** Métrica que optimizan los algoritmos de disco. → #PlanificacionDisco
- **P1)** Disco de 1 TiB con Ext2: punteros de 32 bits, bloques de 1 KiB, 10 PD + IS + ID + IT. No se puede guardar un archivo de 32 GiB; en FAT32 con igual bloque sí. a) Tamaño teórico y real del FS; b) ¿qué problema hubo?; c) 2 cambios para resolverlo; d) entradas de la FAT modificadas en el segundo caso. → #EXT2 #TamaniosFS #DisenoInodo #TablaFAT
- **P2)** Disco: N-STEP-SCAN y C-LOOK. → #PlanificacionDisco
- **P3)** Paginación bajo demanda, DL de 32 bits; sin MV un proceso tendría como máximo 1024 páginas. a) ¿Cuántas páginas puede tener un proceso?, fragmentación interna promedio con máxima multiprogramación. b) TP de PB (pág1 F7 P1 U1 M1 ref 100; pág11 F20 P1 U0 M0 ref 10; pág33 F40 P1 U1 M0 ref 101; pág34 F3 P1 U1 M1 ref 200) y TLB (2→10, 12→30, 20→5, 33→100). PB referencia 00B12B10h → frame 20 y 00222ABCh → frame 7: i) ¿qué algoritmos pudieron usarse?; ii) estado final de la TLB. RAM de 1 GiB, 4 frames por proceso, sustitución local. → #DeducirAlgoritmo #TLB #TamaniosMemoria

## 2019-07-06 · `2019-07-06_Parcial-TT.pdf`

- **T1)** Dos maneras en que el hardware mejora la eficiencia de la gestión de memoria. → #DireccionesLogicas #TLB
- **T2)** V/F: a) la principal ventaja de la paginación jerárquica es usar más páginas que marcos; b) paginación y segmentación pueden requerir compactación, pero la segmentación paginada no. → #PaginacionJerarquica #Compactacion #VoF
- **T3)** Ventajas de tener punteros directos e indirectos en un inodo; ¿cuánta fragmentación sufre? → #EXT2 #AsignacionBloques
- **T4)** E/S síncronas y asíncronas, buffers. → #EntradaSalida
- **T5)** Propietario-Grupo-Universo vs matriz de accesos. → #Permisos #CuadroComparativo
- **P1)** Disco: SSTF, LOOK y F-SCAN. → #PlanificacionDisco
- **P2)** EXT2 con 12 PD + IS + ID + IT, punteros de 32 bits, archivos de 15 a 16 GB: a) tamaño de bloque ideal minimizando la fragmentación; b) capacidad máxima del volumen. **[RECICLADO]** → #EXT2 #DisenoInodo #TamaniosFS
- **P3)** Segmentación paginada con MV, páginas de 4 KiB, asignación fija y reemplazo local, memoria de 64 KiB. P1-S0: (F0 P0 U1), (F2 P0 U0), (F0 P1 U1), (F10 P1 U1). P1-S1: (F12 P1 U0), (F7 P0 U1), (F2 P1 U1), (F11 P1 U0). P2-S0: (F1 P1 U1), (F4 P1 U0), (F6 P1 U1), (F15 P0 U0). P2-S1: (F1 P0 U0), (F3 P1 U1), (F5 P1 U1), (F8 P1 U0). P2-S2: (F14 P1 U0), (F13 P1 U1), (F8 P0 U0), (F9 P1 U0). Traducir con Clock: P1 3111h, 1222h, 5333h (puntero en frame 10); P2 A444h, 4111h, 3222h (puntero en frame 1). **[RECICLADO]** → #SegmentacionPaginada #AlgoritmosReemplazo #Clock #TraduccionDirecciones

## 2019-07-17 · `2019-07-17_Recuperatorio.pdf`

- **T1)** Compare particionamiento fijo, dinámico y buddy system: multiprogramación, overhead y fragmentación. **[RECICLADO]** → #Particiones #BuddySystem #CuadroComparativo
- **T2)** Contenido de un directorio con dos hardlinks y un softlink que apuntan a «file.txt» del mismo directorio. **[RECICLADO]** → #Links #Directorios
- **T3)** ¿Qué información guarda un FCB para proteger el acceso? ¿Dónde se almacena? → #FCB #Permisos
- **T4)** V/F: a) con direcciones físicas definidas en compilación no se puede usar paginación bajo demanda; b) la paginación jerárquica penaliza mucho los accesos salvo que haya TLB. → #DireccionesLogicas #PaginacionJerarquica #TLB #VoF
- **T5)** RAID 0, 0+1 y 5. → #RAID
- **P1)** Disco: F-SCAN y LOOK. → #PlanificacionDisco
- **P2)** FS de referencia FAT32 con bloques de 1 KiB; archivos de 4 KiB a 1 MiB (y algunos muy grandes). Proponer un UFS con el mismo tamaño de puntero y comparar: tamaño máximo teórico del FS y del archivo, fragmentación interna, accesos para leer 1 MiB, pasos para crear un archivo. → #DisenoInodo #EXT2 #FAT #TamaniosFS #AccesosBloques
- **P3)** Segmentación paginada, asignación fija, sustitución local por segmento, FIFO, DL de 16 bits (16 segmentos, 4 páginas c/u). Tabla de segmentos: S0 base 0xF412 largo 1999 RW-; S1 base 0xB011 largo 3070 --X; S2 base 0x011 largo 1010 RW-. TP S0: pág0 M11 P1; TP S1: pág0 M10 P1 M, pág1 M22 P1 M; TP S2: pág0 M20 P1. Referencias: lectura 0x00E5, ejecución 0x1D61, lectura 0x1389, lectura 0x23AC, escritura 0x23FD. Accesos a tablas y disco, DF y estado final. → #SegmentacionPaginada #AlgoritmosReemplazo #FIFO #TraduccionDirecciones

## 2022-07-02 · `2022-07-02_Parcial-TM.pdf`

- **T1)** ¿Puede haber thrashing sin memoria virtual? Con MV, ¿puede haberlo si la sustitución es local? Dé un ejemplo. **[RECICLADO]** → #Thrashing #AsignacionSustitucion
- **T2)** ¿Se pueden mover archivos de un FS Unix a uno FAT? ¿Se pierde información? → #MigracionFS #Permisos
- **T3)** Paginación bajo demanda con una TLB de tantas entradas como marcos: ¿se puede afirmar que no habrá page faults? → #TLB #PageFault
- **T4)** V/F: con particiones fijas el grado de multiprogramación puede verse más limitado que con dinámicas. **[RECICLADO]** → #Particiones #VoF
- **T5)** ¿Qué esquemas de asignación de bloques permiten recuperar el resto de un archivo si falla un bloque intermedio? ¿Cuáles sufren fragmentación interna? → #AsignacionBloques #Fragmentacion
- **P1)** Disco de 1 TiB con EXT2: bloques de 2 KiB, punteros de 32 bits, 12 PD + 1 IS + 2 ID. a) Tamaño máximo teórico y real del FS; b) accesos para leer 760 bloques de datos desde el byte 20480; c) ¿entra un archivo de 32 GiB? Si no, proponer punteros. → #EXT2 #TamaniosFS #AccesosBloques #DisenoInodo
- **P2)** Paginación jerárquica de 2 niveles bajo demanda, DL de 32 bits, páginas de 8 KiB, 3 marcos fijos, sustitución local, LRU. Referencias (decimal): 625, 50852, 26542, 7854, 24500, 16542, 26551, 8529 (las tres primeras son escrituras). a) Fallos de página y accesos a disco; b) ¿habría menos fallos con más marcos?; c) accesos a memoria sin fallo y ayuda de una TLB. → #AlgoritmosReemplazo #LRU #PaginacionJerarquica #TLB
- **P3)** Diseño de un esquema de MV que persiste en swap con archivos FAT32: tablas lo más chicas posible; algoritmo con mínima información extra que evite reemplazar modificadas; TLB que no se borre en cada process switch; procesos de hasta 4 TB con páginas = clusters. Indicar: tipo de tabla, algoritmo, formato de la TLB, tamaño de cluster, fragmentación interna máxima. → #Diseno #TablaInvertida #ClockModificado #TLB #FAT #Integrador

## 2022-07-02 · `2022-07-02_Parcial-TT.pdf`

- **T1)** Dos ventajas de las direcciones lógicas sobre las físicas. ¿Puede un proceso obtener la DF asociada a una DL suya? → #DireccionesLogicas
- **T2)** Diseñar la entrada de la tabla de páginas (campos y tamaños) para procesos de hasta 16 páginas de 2 Kb, lectura/escritura, con clock mejorado. → #BitsTablaPaginas #ClockModificado #Diseno
- **T3)** V/F: a) la memoria virtual requiere traducir direcciones en tiempo de ejecución; b) en paginación jerárquica, una TLB puede reducir la cantidad de page faults. **[RECICLADO]** → #MemoriaVirtual #TLB #PageFault #VoF
- **T4)** Dos estructuras para administrar el espacio libre. Si se corrompe sin copias, ¿se puede reconstruir? **[RECICLADO]** → #EspacioLibre
- **T5)** ¿Puede pasar que tras `delete()` los bloques de datos sigan ocupados? ¿Hay alguna syscall de archivos que no acceda a disco? → #Links #ArchivosAbiertos
- **P1)** Copiar un archivo de 16 MiB a un Ext2 con 10 PD + IS + ID, punteros de 64 bits y bloques de 1 KiB. a) ¿Es posible? Bloques necesarios o proponer inodo; b) bloques a acceder para leer del byte 10.000 al 400.000; c) ¿qué link usar para referenciar la copia y por qué no el otro? → #EXT2 #TamaniosFS #AccesosBloques #Links
- **P2)** Segmentación paginada con MV, páginas de 4 KiB, 6 marcos fijos, reemplazo local; tablas de 4 segmentos `[tabla en imagen, ver PDF]`; última referencia 20CABh. a) Estado final tras 02FBEh, 60ABCh, 01EF1h, 82ABBh con Clock (puntero en marco 1); b) máxima fragmentación interna del proceso. → #SegmentacionPaginada #AlgoritmosReemplazo #Clock
- **P3)** MV con paginación sin TLB, páginas guardadas en archivos de un FAT; estructuras `[tabla en imagen, ver PDF]`; página = cluster, fragmentación interna máxima 1023 bytes. Accesos a memoria y a disco para leer la DL 0AC6h del proceso 1, desagregados por estructura. → #PageFault #FAT #Integrador #Swap

## 2022-07-21 · `2022-07-21_Recuperatorio.pdf`

- **T1)** Traducción de DL a DF en segmentación paginada sin MV. ¿Qué cambia con una TLB? → #SegmentacionPaginada #TLB
- **T2)** V/F: a) con paginación jerárquica y MV las tablas ocupan menos memoria que con paginación simple; b) disminuir los marcos asignados a cada proceso evita el thrashing. → #PaginacionJerarquica #Thrashing #VoF
- **T3)** Cómo funcionan los FCB en FAT, dónde se guardan y cómo afecta a los hardlinks. → #FCB #FAT #Links
- **T4)** Datos que se escriben en las tablas de archivos abiertos al abrir por primera vez y cuando lo abre otro proceso. **[RECICLADO]** → #ArchivosAbiertos
- **T5)** Archivos mapeados a memoria: funcionamiento y utilidad. ¿Sirve para alguna parte de la imagen del proceso con paginación bajo demanda? → #ArchivosMapeados
- **P1)** Migrar un UFS: actual (bloque de 1 KiB, 2 PD + 1 IS, máximo teórico de archivo ≈ 256 KiB) → nuevo (bloque de 4 KiB, 12 PD + IS + ID), mismo tamaño de puntero. a) Tamaño de puntero; b) nuevo máximo teórico de archivo; c) diferencias en fragmentación interna y accesos para leer 20 KiB. → #EXT2 #TamaniosFS #AccesosBloques #DisenoInodo
- **P2)** Paginación jerárquica (igual cantidad de bits por nivel), marcos libres 21, 24 y 30; se desalojó PB y ejecuta PA. TP 1er nivel: pág0 M40 P1, pág1 M2 P0, pág2 M2 P0, pág3 M10 P1, pág4 M30 P0. TP 2.º nivel pág 3: 0→15 P0, 1→12 P0, 2→2 P1, 3→11 P1, 4→1 P0. TLB (hexa): 1020→11 A, A101→A A, 0301→AA B, 1111→10 A, 0022→4 C (123 entradas libres). 1) DF y pasos para A1012222h, 030110A1h, 03030000h; 2) máxima fragmentación interna de un proceso, estado final de la TLB y qué cambiaría sin la columna de proceso. **[RECICLADO]** → #PaginacionJerarquica #TLB #PageFault #TraduccionDirecciones
- **P3)** Segmentación paginada con MV, asignación fija de 4 frames y sustitución local, DL de 32 bits, LRU; `[tabla en imagen, ver PDF]`; última referencia 40132124h. DF de 40004321h, 80144324h, 01009302h, con accesos a memoria y disco. → #SegmentacionPaginada #AlgoritmosReemplazo #LRU #TraduccionDirecciones

## 2022-11-19 · `2022-11-19_Parcial-TM.pdf`

- **T1)** En paginación, efecto de usar páginas más grandes: fragmentación interna, tamaño de las tablas y aprovechamiento de la TLB. **[RECICLADO]** → #Paginacion #Fragmentacion #TLB
- **T2)** Paginación bajo demanda con sustitución local: se sospecha que unos pocos procesos están en thrashing. ¿Se descarta si hay alto uso constante de CPU? → #Thrashing #AsignacionSustitucion
- **T3)** V/F: a) el bit de modificado es necesario sin importar el algoritmo de sustitución; b) se puede hacer un hardlink a un archivo de otro FS si es UFS, incrementando el contador. **[RECICLADO]** → #BitsTablaPaginas #Links #VoF
- **T4)** Datos que se escriben en las tablas de archivos abiertos al abrir por primera vez y al reabrir desde otro proceso. **[RECICLADO]** → #ArchivosAbiertos
- **T5)** Compare contigua, enlazada e indexada: fragmentación y recuperabilidad si se daña un bloque. → #AsignacionBloques #CuadroComparativo
- **P1)** EXT2 con 12 PD + IS + ID + IT, punteros de 32 bits, archivos de 16 GiB como máximo, minimizando la fragmentación. a) Tamaño de bloque ideal; b) capacidad máxima del volumen y accesos para leer un archivo de 300 KiB. **[RECICLADO]** → #EXT2 #DisenoInodo #TamaniosFS #AccesosBloques
- **P2)** Paginación bajo demanda, DL de 32 bits, páginas de 1 MiB, 3 frames fijos, sustitución local. TP de PA: pág0 F7 P1 U1 M1 acceso 120 carga 120; pág1 F7 P0 acceso 100 carga 50; pág19 F20 P1 U1 M1 acceso 121 carga 110; pág20 F5 P1 U1 M0 acceso 130 carga 105. TLB: B 0→10, C 18→30, A 19→20, A 20→5. a) Tamaño máximo de un proceso; b) PA accede a 01319B10h y 01222ABCh: PF, accesos a TP y DF con i) LRU, ii) Clock modificado. → #AlgoritmosReemplazo #LRU #ClockModificado #TLB #TamaniosMemoria
- **P3)** Sistema de 16 bits sin MV, 64 KiB, segmentación paginada; 16 segmentos como máximo y tablas de 16 entradas; volumen de 1 GiB en FAT16 con clusters de 8 KiB. Pid1: S0 marcos 7, 6, 255; S1 marcos 5, 11; S2 marcos 1, 31, 2, 3; S3 marcos 8, 9, 32. a) Fragmentación interna máxima de un proceso y de un archivo; b) tamaño máximo de un proceso y de un archivo; c) DL de las DF 0511h, 1F33h, 2011h, FF44h; d) tamaño de la tabla FAT. **[RECICLADO]** → #SegmentacionPaginada #TraduccionDirecciones #TamaniosMemoria #FAT #TablaFAT #Integrador

## 2022-11-19 · `2022-11-19_Parcial-TT.pdf`

- **T1)** Compare particionamiento fijo, dinámico y segmentación paginada: overhead y fragmentación. → #Particiones #SegmentacionPaginada #CuadroComparativo
- **T2)** ¿Para qué se usa el FCB? ¿Existe solo en disco, solo en memoria o en ambos? → #FCB
- **T3)** Explique en detalle qué ocurre luego de un page fault (referencia válida y frames libres). **[RECICLADO]** → #PageFault
- **T4)** Estrategias de gestión de bloques libres; ¿cuál conviene para optimizar espacio en disco? **[RECICLADO]** → #EspacioLibre
- **T5)** V/F: a) un softlink en EXT accede al archivo por path o por número de inodo según esté en el mismo grupo; b) la paginación jerárquica no da beneficio con segmentación paginada. → #Links #PaginacionJerarquica #VoF
- **P1)** Partición de 2 TiB con ext2 y punteros de 4 bytes; el máximo teórico resultó distinto al real. a) Entre bloques de 256 B, 512 B y 1 KiB, ¿cuál se eligió y por qué no los otros?; b) el disco es de 3 TiB y el resto se formatea con FAT32 y clusters de 8 KiB: tamaño de la tabla FAT. → #EXT2 #TamaniosFS #TablaFAT #FAT
- **P2)** DL de 32 bits, paginación jerárquica de 2 niveles sin TLB, páginas de 64 KiB, tablas con igual cantidad de entradas; 16 marcos fijos; solo la tabla de primer nivel está en memoria. Referencias: 01AAFFFEh, 01AAFFFFh, 01AB0000h, 01AB0001h. a) PF, accesos a tablas y a disco por referencia; b) ¿qué cambia con TLB?; c) ¿qué tipo de localidad se cumple? → #PaginacionJerarquica #PageFault #TLB #Localidad
- **P3)** Proceso de 1 MiB con paginación y MV que recupera un archivo dañado mapeado en memoria: 40 bloques de 1 MiB (legibles los primeros 10 y los últimos 10), FS contiguo, páginas de 1 MiB. Guarda lo recuperado en un ext2 con bloques de 8 KiB, punteros de 8 bytes, 5 PD + IS + ID. a) Con 8 marcos fijos (el primero con código y datos) y LRU local, ¿cuántos reemplazos hubo?; b) bloques del ext2 necesarios. → #ArchivosMapeados #AlgoritmosReemplazo #LRU #EXT2 #AccesosBloques #Integrador

## 2022-12-13 · `2022-12-13_Recuperatorio.pdf`

- **T1)** Mejoras de la TLB con paginación jerárquica frente a paginación simple, con MV. → #TLB #PaginacionJerarquica
- **T2)** Dos estrategias para manejar permisos; comparar espacio en disco y granularidad. **[RECICLADO]** → #Permisos #CuadroComparativo
- **T3)** ¿Qué es un lock sobre archivos? Sugerido vs obligatorio. **[RECICLADO]** → #Locks
- **T4)** First-fit, Best-fit y Worst-fit; dos estrategias de particionamiento donde se necesitan. → #AlgoritmosUbicacion #Particiones #Segmentacion
- **T5)** Ventajas de leer un archivo mapeado a memoria frente a las syscalls estándar. → #ArchivosMapeados
- **P1)** Disco de 4 GiB con FAT16: a) tamaño mínimo de cluster; b) tamaño máximo teórico y real de un archivo; c) leer 70 KiB: accesos a la FAT y a clusters; d) proponer un UFS con archivos ≥ disco y menos fragmentación interna. **[RECICLADO]** → #FAT #TamaniosFS #AccesosBloques #DisenoInodo
- **P2)** Segmentación paginada con MV, páginas de 4 KiB, asignación variable y reemplazo local, 64 KiB; bitmap de marcos `1111111011111110`. P1-S0: (F0 P0 TUR10), (F2 P0 15), (F0 P1 130), (F10 P1 140). P1-S1: (F12 P1 110), (F10 P0 20), (F2 P1 120), (F11 P1 100). P2-S0: (F1 P1 175), (F4 P1 105), (F6 P1 125), (F9 P0 50). P2-S1: (F1 P0 55), (F3 P1 145), (F5 P1 115), (F8 P1 135). P2-S2: (F14 P1 165), (F13 P1 155), (F8 P0 60), (F9 P1 185). Traducir con LRU: P1-3111h, P1-5333h, P2-A444h, P2-4111h. **[RECICLADO]** → #SegmentacionPaginada #AlgoritmosReemplazo #LRU #TraduccionDirecciones
- **P3)** Segmentación sin MV, 64 KiB. Proceso 1: (base 0, 8192), (34816, 8192), (12288, 14336). Proceso 2: (59392, 6144), (28672, 6144), (49152, 6144). FS EXT con punteros de 32 bits, bloques de 256 B, 12 PD + 1 puntero por nivel de indirección. a) DL de las DF 12538, 53152 y 65535; b) el proceso 1 lee un archivo de 4096 B a un segmento nuevo: i) bloques leídos; ii) tabla de segmentos con Best Fit. **[RECICLADO]** → #Segmentacion #TraduccionDirecciones #AlgoritmosUbicacion #EXT2 #AccesosBloques #Integrador

## 2023-07-08 · `2023-07-08_Parcial-TM.pdf`

- **T1)** Permisos «Unix» vs ACL: espacio en disco y granularidad. Impacto de copiar un archivo de EXT2 a FAT32 en permisos, y al revés. **[RECICLADO]** → #Permisos #MigracionFS #CuadroComparativo
- **T2)** ¿En qué medida sufren cada fragmentación la paginación y la segmentación paginada? → #Fragmentacion #Paginacion #SegmentacionPaginada
- **T3)** V/F: a) hardlink entre volúmenes distintos si ambos son UNIX; b) la ventaja de la paginación jerárquica es que los accesos son más rápidos con una función de hash. **[RECICLADO]** → #Links #PaginacionJerarquica #VoF
- **T4)** Accesos a memoria principal como máximo al acceder a una dirección en segmentación paginada sin MV. ¿Cambia con tabla de páginas jerárquica? → #SegmentacionPaginada #PaginacionJerarquica
- **T5)** En un FS con asignación enlazada pura, ¿tiene sentido compactar cada tanto? → #AsignacionBloques #Compactacion
- **P1)** FAT32 con «c:\carpeta1» (a.txt de 5002 bytes y b.txt de 140885 bytes). a) Leer del byte 10 al 5000 de a.txt y del 59023 al 140875 de b.txt: accesos a la FAT y a clusters; b) truncar ambos a 100 bytes: modificaciones en la FAT y en clusters. Notas: fragmentación interna máxima 4095 B; el directorio no está en memoria y ocupa 1536 B; hay buffer de clusters; la FAT está en memoria. → #FAT #AccesosBloques #TablaFAT #Directorios
- **P2)** Paginación jerárquica bajo demanda (igual cantidad de bits por nivel), TLB completa con LRU. Última referencia de PA: 02013333h. TPA 1er nivel: 0→1A P1, 1→1B P0, 2→1C P1, 3→1D P1, 4→1E P1. TPA 2.º nivel pág 2: 0→15 P0, 1→14 P1, 2→12 P1, 3→11 P1, 4→11 P0. TPA 2.º nivel pág 4: 0→13 P1, 1→15 P0, 2→15 P1, 3→13 P0, 4→16 P1. TLB: 0203→2C B, A110→3A C, 0402→15 A, 0201→14 A. a) PF, hit/miss y DF de 02031010h, 04021111h, 02002424h, 01044444h; b) estado final. Notas: últimas referencias a marcos 2C, 14, 15, 3A (3A el más viejo); frames libres 10, 1B y 1F. → #PaginacionJerarquica #TLB #PageFault #LRU #TraduccionDirecciones
- **P3)** 4 KiB de memoria, segmentación simple sin MV, 16 bits. Proceso A con 3 segmentos: la DL 0608h es la última válida del segmento 1; S0 y S1 son contiguos y de igual tamaño; S0 al comienzo y S2 al final; S2 tiene el máximo tamaño posible. a) Tabla de segmentos; b) ¿tiene sentido compactar? FS ext2 con punteros de 32 bits, bloque de 1 KiB, 12 PD + IS + ID, puntero del archivo en 15000: c) accesos para leer 1000 bytes; d) máximo teórico de un archivo. **[RECICLADO]** → #Segmentacion #TraduccionDirecciones #Compactacion #EXT2 #AccesosBloques #TamaniosFS #Integrador

## 2023-07-08 · `2023-07-08_Parcial-TT.pdf`

- **T1)** Segmentación pura vs segmentación paginada (sin MV): estructuras administrativas, accesos a memoria para leer y fragmentación. **[RECICLADO]** → #Segmentacion #SegmentacionPaginada #CuadroComparativo
- **T2)** Principal problema que resuelve la paginación jerárquica; desventaja y cómo minimizarla. **[RECICLADO]** → #PaginacionJerarquica #TLB
- **T3)** ¿Qué hacen internamente `open("a.txt", READONLY)` y `close(file)`? **[RECICLADO]** → #ArchivosAbiertos
- **T4)** Archivo regular con un hardlink y un softlink; se borra el archivo regular. ¿Qué pasa al acceder a cada link? **[RECICLADO]** → #Links
- **T5)** V/F: a) en segmentación con MV, una DF corresponde siempre al mismo proceso hasta que termina; b) con archivos mapeados conviene que el tamaño del archivo sea múltiplo del tamaño de página. → #MemoriaVirtual #ArchivosMapeados #VoF
- **P1)** EXT2 con 12 PD + IS + ID + IT y caché de 10240 bytes para bloques recientes. a) Leer los bytes 1073153, 537944061 y 1075198: bloques leídos de disco; b) escribir 2048 bytes desde el byte 24576: bloques accedidos (lecturas/escrituras). Notas: un archivo no vacío ocupa como mínimo 2048 bytes; el inodo ocupa 128 bytes, 68 de atributos. → #EXT2 #AccesosBloques
- **P2)** Paginación con MV, DL de 20 bits y DF de 18 bits (12 de offset), 3 frames fijos con reemplazo local y Clock mejorado; el proceso ocupa desde el frame 40. a) Estado inicial; b) accesos a disco de los pedidos de páginas 10 (escritura) y 6 (lectura). Notas: el puntero está en la página de la DL AC95h (lectura, U=0, frame 41); la DF 28FC2h tiene la página 8, recién escrita; la página 5, recién escrita, también está. → #AlgoritmosReemplazo #ClockModificado #TraduccionDirecciones
- **P3)** Disco de 128 GiB con FAT32 y bloques de 2 KiB; DL de 32 bits, marcos de 4 KiB, segmentación paginada con 8 segmentos por proceso; el segmento 0 del proceso FileSystem tiene solo la tabla FAT. a) ¿Qué porcentaje de entradas de la tabla de páginas tiene presencia 1?; b) límite del segmento. → #TablaFAT #SegmentacionPaginada #TamaniosMemoria #Integrador

## 2023-08-01 · `2023-08-01_Recuperatorio.pdf`

- **T1)** Segmentación pura vs segmentación paginada: multiprogramación, fragmentación y overhead. **[RECICLADO]** → #Segmentacion #SegmentacionPaginada #CuadroComparativo
- **T2)** Relación entre un archivo, un hard link nuevo y un soft link (graficar inodos). ¿Cuántos archivos hay que borrar para eliminarlo definitivamente? **[RECICLADO]** → #Links
- **T3)** ¿Puede la CPU tener un uso del 10 % y estar en thrashing? → #Thrashing
- **T4)** V/F: la mejor performance al asignar huecos se consigue con worst fit. → #AlgoritmosUbicacion #VoF
- **T5)** Método de asignación de bloques más apropiado para una partición swap. ¿Cuál se usaría si la persistencia fuera UFS o FAT? → #Swap #AsignacionBloques
- **P1)** FS Unix con bloque de 1 KiB y punteros de 32 bits; «mappa.bin»: tamaño 7100, PD [0, 1, 3], IS 8, ID null; bitmap `1 1 0 1 1 1 1 0 1 1 0 0…`. a) Contenido del bloque 8; b) modificaciones para truncar a 9000 bytes; c) ¿cambia si se trunca a 300 KiB? → #EXT2 #EspacioLibre #AccesosBloques
- **P2)** 1024 KiB de memoria; el SO ocupa 74 KiB; particiones estáticas de igual tamaño. Procesos (tamaño, llegada, duración): PA 175 KiB 3 15; PB 190 KiB 0 20; PC 185 KiB 4 30; PD 95 KiB 1 16; PE 155 KiB 6 9; PF 125 KiB 2 12; PG 135 KiB 5 7. a) Tamaño mínimo de partición; b) ¿se cargan todos?; c) fragmentación interna total; d) ¿y con particiones dinámicas? → #Particiones #Fragmentacion
- **P3)** Segmentación paginada con MV, 3 frames fijos por segmento, sustitución local, LRU, páginas de 1 KiB. Archivo mapeado con `mmap`: `if (p[1336]=='A') p[3073]='B'; if (p[2502]=='C') p[2047]='D'; if (p[7166]=='E') p[6147]='F';`. FAT32 con clusters = páginas. Estado de la memoria por referencia, fallos, clusters accedidos y referencias a estructuras administrativas. → #ArchivosMapeados #AlgoritmosReemplazo #LRU #FAT #AccesosBloques #Integrador

## 2023-11-25 · `2023-11-25_Parcial-TM.pdf`

- **T1)** Efecto de páginas más grandes: fragmentación interna, tamaño de las tablas y aprovechamiento de la TLB. **[RECICLADO]** → #Paginacion #Fragmentacion #TLB
- **T2)** V/F con paginación jerárquica y MV: a) una referencia puede provocar uno o más page faults; b) con una TLB de 4 entradas habría menos fallos de página. → #PaginacionJerarquica #PageFault #TLB #VoF
- **T3)** Describa una entrada de tabla de páginas con todos los atributos posibles e indique cuáles usa cada algoritmo de reemplazo. → #BitsTablaPaginas #AlgoritmosReemplazo
- **T4)** Esquema de permisos de Unix; ejemplo donde el propietario tiene todo, algunos leen y escriben, y el resto solo lee. → #Permisos
- **T5)** EXT con bloques de 1 KiB y punteros de 32 bits: proponer punteros (máximo 15) para que leer hasta 12500 bytes sea lo más rápido posible y soporte 30 GiB. → #DisenoInodo #EXT2
- **P1)** Paginación jerárquica de 2 niveles, DL de 32 bits, páginas de 4 KiB; EXT con bloques de 4 KiB, punteros de 32 bits, 12 PD + IS + ID + IT. a) Tamaño máximo teórico de un archivo, del FS y de un proceso; b) fragmentación interna por archivo y por proceso; c) leer el bloque 1500 de un archivo y guardarlo desde la DL ABCDE000h: accesos a disco y a memoria. → #EXT2 #TamaniosFS #TamaniosMemoria #AccesosBloques #PaginacionJerarquica #Integrador
- **P2)** FAT16 con bloque de 1 KiB sobre 16 MiB; directorio: «notas1.txt» (bloque inicial 7) y «export.sh» (bloque inicial 10). Primeras 12 entradas de la FAT: `Libre, 8, Libre, 15, EOF, EOF, 27, 1, 9, EOF, 11, 4`. a) Tamaño real del FS; b) tamaño de la tabla FAT; c) bloques de cada archivo; d) leer 4 bytes desde el byte 3500 de notas1.txt: accesos a la FAT y a bloques. → #FAT #TablaFAT #TamaniosFS #AccesosBloques
- **P3)** Segmentación paginada con páginas de 4 KiB, 5 marcos fijos, TLB de 4 entradas con LRU; `[tabla en imagen, ver PDF]`; última referencia 2A023h. a) Con Clock modificado local: PF, accesos a disco, accesos a TLB y DF de 0BFFBh (L), 11DDAh (E), 29EEAh (E), 0C001h (L); b) estado final; c) ¿se podría usar reemplazo global con esta asignación? Puntero en el marco C. → #SegmentacionPaginada #AlgoritmosReemplazo #ClockModificado #TLB #AsignacionSustitucion

## 2023-11-25 · `2023-11-25_Parcial-TT.pdf`

- **T1)** ¿Qué pasa con un archivo al moverlo de ext2 a fat32? Estructuras involucradas. **[RECICLADO]** → #MigracionFS #EXT2 #FAT
- **T2)** ¿Puede el particionamiento fijo usar direcciones lógicas? → #Particiones #DireccionesLogicas
- **T3)** Compare los métodos de asignación de bloques: fragmentación, crecimiento y accesos para leer un byte. **[RECICLADO]** → #AsignacionBloques #CuadroComparativo
- **T4)** V/F: a) pasar la asignación de páginas de fija a variable reduce ciertos problemas de thrashing; b) la paginación jerárquica tiende a reducir los page faults. → #AsignacionSustitucion #Thrashing #PaginacionJerarquica #VoF
- **T5)** Estructuras que se modifican al crear un softlink sobre un archivo regular; beneficios frente a un hardlink. **[RECICLADO]** → #Links
- **P1)** FAT32 en un disco de 240 GiB; la tabla FAT ocupa 16384 bloques de 4 KiB. a) Tamaño máximo real y teórico del FS; b) si fuera un EXT con 10 PD + IS + ID e igual puntero y bloque, ¿cuántos bloques ocupa un archivo de 4.236.000 bytes? → #FAT #TablaFAT #TamaniosFS #EXT2 #AccesosBloques
- **P2)** DL de 32 bits, RAM de 4 GiB, marcos de 4 KiB, con MV. a) ¿Convienen direcciones más grandes?; b) entradas máximas de cada tabla con paginación simple, problema y solución; c) bytes del bitmap de marcos libres. → #TamaniosMemoria #PaginacionJerarquica #MemoriaVirtual
- **P3)** MV con DL de 32 bits y segmentación paginada; el proceso mapea a memoria los bloques de «AndaPaYa.txt». 3 frames fijos con reemplazo local por segmento; páginas = bloques; inodos con 12 PD + 2 IS + ID + IT, punteros de 4 bytes. Estado: frame 54 pág 0, frame 55 pág 1, frame 56 libre. Referencias: escribir 64 bytes desde el byte 12300, leer BD 850, leer BD 1035, escribir BD 6, escribir BD 1036. Estado final con LRU y accesos a bloques. Fragmentación interna máxima de página: 2047 bytes. → #ArchivosMapeados #AlgoritmosReemplazo #LRU #EXT2 #AccesosBloques #Integrador

## 2023-12-12 · `2023-12-12_Recuperatorio.pdf`

- **T1)** V/F: a) la memoria virtual requiere traducir en tiempo de ejecución; b) en paginación jerárquica una TLB puede reducir los page faults. **[RECICLADO]** → #MemoriaVirtual #TLB #PageFault #VoF
- **T2)** Ejemplo de dos procesos que comparten memoria en paginación; ventajas y desventajas. → #CompartirMemoria #Paginacion
- **T3)** Dos datos de la lista de archivos abiertos por proceso y dos de la global; ejemplo con dos procesos que abrieron el mismo archivo. **[RECICLADO]** → #ArchivosAbiertos
- **T4)** Protección con ACL y con esquema UFS; ejemplo de ventaja del primero. **[RECICLADO]** → #Permisos
- **T5)** Gestión del espacio libre en FAT y EXT2. ¿Siempre que haya bloques libres se pueden crear archivos? → #EspacioLibre #FAT #EXT2
- **P1)** ext2 con bloques de 4 KiB, punteros de 8 bytes, 12 PD + IS + ID + IT. Accesos a bloques para leer: a) del byte 0 al 250180; b) el byte 134217738; c) el byte 550831707018; d) el byte 8000 a través de un symbolic link. → #EXT2 #AccesosBloques #Links
- **P2)** 4 procesos con referencias P1-E1A5h (L), P2-0301h (E), P3-10B2h (L), P4-5504h (E); `[tabla en imagen, ver PDF]`. a) PF, páginas escritas a disco y DF con Clock modificado; b) ¿mismas escrituras con Clock? Notas: última referencia de P1 B102h (escritura); puntero en el marco 8; asignación variable con reemplazo global. → #AlgoritmosReemplazo #ClockModificado #Clock #TraduccionDirecciones
- **P3)** Segmentación con DL de 16 bits y 16 segmentos por proceso; FAT32 con bloques de 1 KiB. a) Tamaño máximo teórico de un archivo, del FS y de un proceso; b) leer del byte 6000 al 7000 de un archivo de 8500 bytes: accesos a la FAT y a bloques; c) ¿puede un proceso cargar el archivo completo en un segmento? → #FAT #TamaniosFS #TamaniosMemoria #AccesosBloques #Segmentacion #Integrador

## 2023-12-19 · `2023-12-19_Recuperatorio2.pdf`

- **T1)** ¿Puede haber thrashing sin memoria virtual? ¿Y con sustitución local? **[RECICLADO]** → #Thrashing #AsignacionSustitucion
- **T2)** Segmentación paginada vs segmentación pura: formato de DL, accesos a memoria, estructuras y fragmentación. **[RECICLADO]** → #Segmentacion #SegmentacionPaginada #CuadroComparativo
- **T3)** V/F: a) hardlink entre volúmenes distintos si ambos son UNIX; b) el bit de modificado solo es necesario con clock modificado. **[RECICLADO]** → #Links #BitsTablaPaginas #VoF
- **T4)** ¿Qué es un lock sobre archivos? Sugerido vs obligatorio. **[RECICLADO]** → #Locks
- **T5)** Enlazado puro vs el esquema de FAT; ventajas de FAT. **[RECICLADO]** → #AsignacionBloques #FAT
- **P1)** Instalar FAT en un disco de 256 GiB: ¿FAT16 o FAT32 para aprovechar mejor el disco direccionándolo entero? → #FAT #TamaniosFS
- **P2)** DL de 32 bits, memoria de 32 MiB (8192 frames), 3 frames fijos y sustitución local. Estado: marco 2 pág 10 U1 M1 carga 29 ref 29; marco 6 (→ puntero) pág 17 U0 M0 carga 11 ref 11; marco 8 pág 19 U1 M0 carga 12 ref 12. Referencias: 8100 (E), 9000 (L), 40990 (E), 3500 (L). Estado tras cada una, PF y escrituras a disco con a) LRU; b) Clock modificado. → #AlgoritmosReemplazo #LRU #ClockModificado
- **P3)** Paginación con DL de 16 bits y 16 páginas por proceso; ext2 con bloques de 1 KiB, punteros de 4 bytes, 6 PD + IS + ID. a) Tamaño máximo teórico de un archivo, del FS y de un proceso; b) leer del byte 5600 al 10720 de un archivo de 32 MiB: accesos a bloques de datos y de punteros; c) ¿cuántos bloques se pueden cargar en memoria? → #EXT2 #TamaniosFS #TamaniosMemoria #AccesosBloques #Integrador

## 2024-07-06 · `2024-07-06_Parcial-TM.pdf`

- **T1)** ¿Puede un esquema sin MV y con DL más chicas que las físicas ocupar toda la RAM? Relación entre DL y reubicación. → #DireccionesLogicas #TamaniosMemoria
- **T2)** Multiprogramación de 10, paginación bajo demanda con asignación dinámica y sustitución local: un método para detectar sobrepaginación y una forma de solucionarla. ¿Cambia si no hay frames libres? → #Thrashing #AsignacionSustitucion
- **T3)** Permisos unix vs matriz de accesos: espacio y granularidad. ¿Dónde van los permisos unix, en el directorio o en el FCB? **[RECICLADO]** → #Permisos #FCB #CuadroComparativo
- **T4)** Estrategia de asignación de bloques de EXT; flexibilidad y eficiencia para distintos tamaños. → #EXT2 #AsignacionBloques
- **T5)** V/F: a) al crear un hardlink sobre un archivo de otro FS se crea una entrada de directorio y se incrementa el contador; b) acceder directo al último bloque en FAT es muy costoso porque hay que hacer un acceso a disco por cada bloque anterior. **[RECICLADO]** → #Links #FAT #VoF
- **P1)** 32 bits, paginación simple sin MV, páginas de 8 KiB. El proceso A tiene abierto «notas2doParcial.txt» en lectura con el puntero en el byte 8000. FS con asignación contigua, bloques = páginas, locks obligatorios, 10 bloques libres; el archivo empieza en el bloque 15. Pide leer 10 KiB y guardarlos desde la DL 8000h. a) Bloques accedidos y marcos modificados; b) i) ¿se puede extender el archivo 64 KiB de inmediato?; ii) ¿puede un proceso B operar sobre él de inmediato? → #AsignacionBloques #AccesosBloques #Locks #Paginacion #Integrador
- **P2)** UFS con 12 PD + IS + ID + IT, máximo teórico del FS 4 TiB, bloque de 1 KiB, disco de 4 TiB; archivo de 160 GiB. a) ¿Qué problema hubo al descomprimirlo? Proponer un cambio; b) con FAT32 e igual bloque, ¿mismo problema?, ¿aprovecha los 4 TiB?; c) accesos a bloques para leer un mp3 de 530 KiB. → #EXT2 #TamaniosFS #DisenoInodo #FAT #AccesosBloques
- **P3)** DL de 20 bits, paginación bajo demanda, 4 marcos fijos, LRU local; 18 bits de memoria real en 16 frames; TLB de 4 entradas con FIFO; `[tabla en imagen, ver PDF]`; el marco 3 está libre y asignado a PB. a) Para PB-2C010h, PA-2F022h, PA-19333h, PB-1E041h, PA-30000h: PF, accesos a TP, TLB hit/miss, DF y estado final; b) tamaño máximo de un proceso y máxima fragmentación interna. → #AlgoritmosReemplazo #LRU #TLB #TraduccionDirecciones #TamaniosMemoria

## 2024-07-06 · `2024-07-06_Parcial-TT.pdf`

- **T1)** Métricas del SO y de la computadora que permiten inferir thrashing; cómo solucionarlo. → #Thrashing
- **T2)** Poca RAM con 2 procesos muy grandes cuyas tablas de páginas ocupan mucho: ¿qué recomendaría sin penalizar mucho el tiempo de acceso? → #PaginacionJerarquica #TLB #Diseno
- **T3)** Operaciones para mover un archivo a otro directorio. ¿Y si está en otro filesystem? → #Directorios #MigracionFS
- **T4)** Datos de un inodo. Al crear un hard link, ¿hace falta un inodo nuevo? ¿Y un soft link? **[RECICLADO]** → #EXT2 #Links
- **T5)** Asignación contigua vs indexada: información para acceder a los bloques, fragmentación y limitaciones de creación/crecimiento. → #AsignacionBloques #CuadroComparativo
- **P1)** Primeras 12 entradas de una tabla FAT que ocupa 64 MiB (FAT32, bloques de 8 KiB): `0:0, 1:0, 2:4, 3:FIN, 4:7, 5:10, 6:8, 7:FIN, 8:3, 9:0, 10:6, 11:0`. a) Bloques del archivo que empieza en el 5; b) tamaño con la mayor fragmentación interna posible; c) bloque del byte 12.000 y bloques leídos para llegar; d) bloques del otro archivo; e) máximo teórico del FS; f) máximo real del FS. → #FAT #TablaFAT #TamaniosFS #AccesosBloques
- **P2)** Paginación jerárquica con igual cantidad de bits por nivel; bitmap `[tabla en imagen, ver PDF]`, asignación ascendente; TP de 1er nivel de 256 entradas. a) DF y pasos (PF, accesos a memoria, frame, TLB) para A1012222h, 030110A1h, 03030000h; b) ¿qué cambiaría sin la última columna de la TLB? **[RECICLADO]** → #PaginacionJerarquica #TLB #PageFault #TraduccionDirecciones
- **P3)** UFS: el usuario «U1» crea c.txt («hola») en «/usr/share» y un softlink d.txt; `[tabla en imagen, ver PDF]`. a) Actualizar estructuras y graficar inodos; b) ¿podría «U2» hacer lo mismo?; c) si las estructuras de cada volumen se cargan en segmentos paginados: formato de la DL con 17 bits, 15 volúmenes y fragmentación interna máxima de 1023 bytes. → #Links #Directorios #Permisos #EXT2 #SegmentacionPaginada #Integrador

## 2024-07-30 · `2024-07-30_Recuperatorio.pdf`

- **T1)** Paginación pura, segmentación paginada y particionamiento dinámico: fragmentación, estructuras y overhead. → #Paginacion #SegmentacionPaginada #Particiones #CuadroComparativo
- **T2)** V/F: a) el bit de modificado solo es necesario con clock mejorado; b) la memoria virtual permite mayor grado de multiprogramación. **[RECICLADO]** → #BitsTablaPaginas #MemoriaVirtual #VoF
- **T3)** Esquema de asignación de bloques de FAT y sus estructuras administrativas. → #FAT #AsignacionBloques
- **T4)** Hardlinks vs softlinks. ¿Se puede implementar un hard link en FAT? **[RECICLADO]** → #Links #FAT
- **T5)** Estrategias de gestión de bloques libres; ¿cuál optimiza espacio? **[RECICLADO]** → #EspacioLibre
- **P1)** Archivo nuevo «config_so» de 25123 bytes en «/etc/so» (EXT2, bloques de 4 KiB, punteros de 4 bytes, 5 PD + IS + ID) y un acceso directo en «/home/Escritorio», que está en otra partición. a) Máximo teórico del archivo y del FS; b) espacio en disco que ocupa; c) entradas de directorio e inodos utilizados. → #EXT2 #TamaniosFS #Links #Directorios
- **P2)** 16 bits sin MV, 32 KiB, segmentación paginada, 4 segmentos (Code, Data, Stack, Heap), páginas de 256 bytes. P1: S0 marcos 3, 18, 7 (RX); S1 marcos 11, 17 (RW); S2 marco 9 (RW); S3 marcos 10, 21, 24 (RW). a) DF de 02ABh, C110h, 8013h, 01FAh; b) tamaño máximo teórico y real de un proceso; c) con 6 marcos libres, ¿se puede cargar otra instancia del Programa X?; d) máximo de fragmentación interna. **[RECICLADO]** → #SegmentacionPaginada #TraduccionDirecciones #CompartirMemoria #TamaniosMemoria
- **P3)** Paginación pura sin MV, frames de 8 KiB; guardar un archivo nuevo de 1 MiB en FAT32 (volumen de 256 GiB, tabla FAT de 64 MiB). a) Clusters necesarios; b) accesos a memoria y a disco, indicando estructuras; c) los clusters 124, 332 y 446 están corruptos: ¿se perdió todo?, ¿se pueden recuperar? **[RECICLADO]** → #FAT #TablaFAT #AccesosBloques #Paginacion #Integrador

## 2024-11-23 · `2024-11-23_Parcial-TM.pdf`

- **T1)** Particiones fijas vs dinámicas: fragmentación, multiprogramación, tamaño máximo de proceso y overhead. **[RECICLADO]** → #Particiones #CuadroComparativo
- **T2)** Paginación con RAM de 1 GiB; la DL 8101FFFFh es válida. ¿El sistema usa memoria virtual? → #MemoriaVirtual #TamaniosMemoria
- **T3)** Mostrar las tablas de archivos abiertos cuando 2 procesos tienen abierto el mismo archivo. **[RECICLADO]** → #ArchivosAbiertos
- **T4)** UFS: eliminar por completo un archivo con 2 hard links y 1 soft link. ¿Cuántas entradas de directorio y cuántos inodos? **[RECICLADO]** → #Links
- **T5)** V/F: a) el bit de modificado solo sirve para clock modificado; b) un FS contiguo sufre fragmentación externa pero no interna. **[RECICLADO]** → #BitsTablaPaginas #AsignacionBloques #Fragmentacion #VoF
- **P1)** 1 GiB de memoria con particiones dinámicas; FS con asignación indexada simple, bloques de 1 KiB y punteros de 4 bytes. a) Graficar un estado de memoria donde: la DL 0FFFFFFFh de un proceso se traduce a la DF 0FFFFFFFh; la última DL válida de un proceso da la última DF; se podría asignar un proceso de 128 MiB solo si se compacta. b) ¿Se puede escribir un archivo con todo el contenido de una partición? Proponer un tamaño de bloque. → #Particiones #Compactacion #TraduccionDirecciones #AsignacionBloques #TamaniosFS #Integrador
- **P2)** Paginación con MV bajo demanda, 16 bits, todos los marcos asignados a tres procesos; `[tabla en imagen, ver PDF]`. Última referencia de PB: 20CAh; asignación variable con reemplazo global; puntero en el marco 3. Referencias: PA A015h (E), PB D122h (E), PC 2333h (L), PB 5111h (E). PF, accesos y escrituras a disco y DF con a) Clock modificado; b) LRU. → #AlgoritmosReemplazo #ClockModificado #LRU #TraduccionDirecciones
- **P3)** FAT limitado al directorio raíz, de 16 MiB fijos; entradas con nombre (18 bytes), tamaño (4), fechas (8) y puntero al primer cluster (2). Disco de 64 MiB, clusters de 512 bytes. a) Máximo de archivos regulares; b) tamaño máximo real de un archivo nuevo; c) tamaño de la tabla FAT. → #FAT #Directorios #TamaniosFS #TablaFAT

## 2024-11-23 · `2024-11-23_Parcial-TT.pdf`

- **T1)** Componentes de hardware que dan soporte a la traducción de direcciones; función, beneficios y qué pasaría sin ellos. → #DireccionesLogicas #TLB
- **T2)** Particionamiento fijo, dinámico y buddy system: overhead y fragmentación. **[RECICLADO]** → #Particiones #BuddySystem #CuadroComparativo
- **T3)** Defina thrashing. Relación con el nivel de multiprogramación. → #Thrashing
- **T4)** `write(file)` sobre un archivo con un lock obligatorio de otro proceso: ¿qué pasa?, ¿qué estructuras intervienen? → #Locks #ArchivosAbiertos
- **T5)** Utilidad de tener punteros de distintas indirecciones en un inodo. ¿Sería mejor solo indirectos triples? ¿Puede pasar que al eliminar un archivo de 2 KB (bloques de 1 KB) se liberen más de dos bloques? → #EXT2 #AsignacionBloques
- **P1)** 20 MiB de RAM, paginación con MV, DL de 20 bits (mitad para el número de página), PIDs de 0 a 255. a) Proponer estructuras de tamaño fijo, con el tamaño de cada atributo y el total; b) cómo se detecta un fallo de página; ejemplo de una lectura con 4 accesos a memoria. → #TablaInvertida #Diseno #TamaniosMemoria #PageFault
- **P2)** Disco de 32 TiB con EXT2, bloques de 4 KiB, punteros de 32 bits, 12 PD + IS + ID. a) Archivo con header de 48 KiB y main de 16 MiB: accesos para leerlo si ya está en el byte 34.816; b) con footer de 8 MiB y main de 4 GiB, ¿entra? Agregar los punteros mínimos; c) ¿eligió bien el formato para aprovechar el disco? → #EXT2 #AccesosBloques #TamaniosFS #DisenoInodo
- **P3)** Disco de 1 TiB con FAT32; cada entrada ocupa 4 bytes; contenido de los primeros 16 clusters `[tabla en imagen, ver PDF]`. Primeros 16 punteros de la FAT: `0, FIN, 9, 8, FIN, 11, 1, error, 13, FIN, FIN, 10, 14, 6, 4, 2`. a) «final.txt» tiene 20 bytes: primer cluster y contenido; b) tamaño máximo teórico y real de un archivo; c) tamaño máximo de la tabla FAT; d) ¿hay algo extraño en b y c? → #FAT #TablaFAT #TamaniosFS

## 2024-12-10 · `2024-12-10_Recuperatorio.pdf`

- **T1)** Compare los métodos de asignación de bloques: fragmentación, crecimiento y acceso directo. **[RECICLADO]** → #AsignacionBloques #CuadroComparativo
- **T2)** Cómo está formada la tabla de páginas con memoria real y con memoria virtual; diferencias. → #BitsTablaPaginas #MemoriaVirtual #Paginacion
- **T3)** Cómo solucionar el thrashing con reemplazo local y con reemplazo global. → #Thrashing #AsignacionSustitucion
- **T4)** V/F: a) pasar la asignación de fija a variable permite reemplazar páginas sin restricciones; b) la paginación jerárquica reduce los accesos a memoria frente a la simple. → #AsignacionSustitucion #PaginacionJerarquica #VoF
- **T5)** V/F: a) la matriz de accesos es la que más granularidad permite pero la de mayor costo de mantenimiento; b) en el inodo de un softlink los punteros apuntan a los bloques del archivo original. → #Permisos #Links #VoF
- **P1)** Paginación bajo demanda. TP de A: pág0 F2 P1 REF 101 U1 M1; pág1 F6 P0 REF 100; pág2 F6 P1 REF 77 U1 M1; pág3 –; pág4 F1 P0 REF 105; pág5 F6 P0 REF 50; pág6 F11 P1 REF 200 U1 M0; pág7 –. a) La DF 1AEF0h (frame 6) tiene una página de A: ¿qué DL la generó?; b) luego la DL C0FFh genera la DF 2C0FFh: ¿qué algoritmos pudieron usarse? → #DeducirAlgoritmo #TraduccionDirecciones
- **P2)** Disco de 1 TiB con tres particiones: 512 GiB con Ext2 (bloque de 2048 bytes, punteros de 32 bits, 5 PD + 2 IS + 1 ID), 256 GiB con FAT16 (bloques de 1024 bytes) y 256 GiB con FAT32 (bloques de 2048 bytes). a) Máximo teórico y real del FS en cada partición; b) ¿entra un archivo de 5.769.216 bytes en el UFS? Accesos para escribirlo; c) ¿se puede migrar a las otras dos particiones? → #EXT2 #FAT #TamaniosFS #AccesosBloques #MigracionFS
- **P3)** Segmentación pura con 1 MiB de memoria de usuario; FAT16 con bloques de 128 bytes en un disco de 8 MiB. PA: (base 0, 256 KiB), (768, 256). PB: (384, 128), (576, 128). Se crea un proceso C con dos segmentos de 100 KiB. a) Tablas de segmentos y espacio libre; b) ¿alcanza el espacio libre para cargar la tabla FAT? ¿Sirve pasar a bloques de 1 KiB? → #Segmentacion #AlgoritmosUbicacion #TablaFAT #Integrador

## 2025-07-05 · `2025-07-05_Parcial-TM.pdf`

- **T1)** Qué es la TLB y su utilidad; localidad temporal y su relación con la TLB. **[RECICLADO]** → #TLB #Localidad
- **T2)** Hard link vs soft link. Ejemplo de un directorio con dos HL y un SL a otro archivo del mismo directorio (inodo, tipo y contador). **[RECICLADO]** → #Links #Directorios
- **T3)** Políticas de asignación y sustitución de frames con paginación bajo demanda; qué combinación no es posible y por qué. **[RECICLADO]** → #AsignacionSustitucion
- **T4)** V/F: a) la paginación tiene fragmentación interna y la segmentación paginada, interna y externa; b) las particiones dinámicas no limitan el grado de multiprogramación y las fijas sí. **[RECICLADO]** → #Fragmentacion #SegmentacionPaginada #Particiones #VoF
- **T5)** V/F: a) en FAT la metadata de cada archivo se guarda en su FCB junto con los punteros a sus bloques; b) la estrategia más eficiente de permisos para muchos archivos es la matriz de acceso. → #FAT #FCB #Permisos #VoF
- **P1)** EXT2 sobre 1 TiB, punteros de 64 bits, bloques de 1 KiB, 10 PD + 2 IS + 2 ID + 2 IT. a) Máximo teórico y real del FS y de un archivo; b) bloques a leer para acceder al byte 415.000; c) bloques ocupados por un archivo de 1 MiB. → #EXT2 #TamaniosFS #AccesosBloques
- **P2)** 16 KiB de memoria física, paginación bajo demanda, Clock modificado y sustitución global; frames asignados a 3 procesos (columnas Frame, U, M, P por página 0–3). A: (2,0,1,0), (1,0,1,0), (2,0,0,0), (0,1,1,1). B: (0,0,0,0), (0,0,1,0), (1,1,0,1), (3,0,1,0). C: (2,0,1,1), (1,0,0,0), (3,0,0,1), (0,0,1,0). Frames asignados en orden ascendente, puntero en el frame 1. Accesos: PC 8197 (L), PA 6195 (E), PB 15419 (L), PC 4399 (L). a) DF generadas; b) estado final de las tablas. → #AlgoritmosReemplazo #ClockModificado #TraduccionDirecciones
- **P3)** Segmentación pura sin MV, 64 KiB; FAT16 con bloques de 256 B. Proceso 1: (0, 8192), (34816, 8192), (12288, 14336). Proceso 2: (59392, 6144), (28672, 6144), (49152, 6144). a) DL de las DF 12538, 53152 y 65535; b) el proceso 1 lee un archivo del byte 2048 al 4095 a un segmento nuevo: i) tabla de segmentos con Best Fit; ii) bloques de disco y entradas de la FAT leídas. **[RECICLADO]** → #Segmentacion #TraduccionDirecciones #AlgoritmosUbicacion #FAT #AccesosBloques #Integrador

## 2025-07-05 · `2025-07-05_Parcial-TT.pdf`

- **T1)** V/F: a) la segmentación paginada causa más fragmentación externa con segmentos pequeños; b) el thrashing se soluciona parcialmente aumentando el grado de multiprogramación. → #SegmentacionPaginada #Fragmentacion #Thrashing #VoF
- **T2)** Principal ventaja de la paginación invertida. ¿Qué pasa al traducir sin función de hash? → #TablaInvertida
- **T3)** Estructuras en memoria que se actualizan cuando un proceso abre un archivo; qué guarda cada una y cómo se relacionan. **[RECICLADO]** → #ArchivosAbiertos
- **T4)** Protección de archivos tipo UFS y su principal desventaja; con qué otro esquema se soluciona, con ejemplos. **[RECICLADO]** → #Permisos
- **T5)** ¿Cómo afecta la fragmentación a contiguo, enlazado e indexado? ¿Cuáles son mejores para el acceso directo? **[RECICLADO]** → #AsignacionBloques #Fragmentacion
- **P1)** EXT2 con bloques de 32 bytes; inodo con 3 PD, 1 IS y 1 ID: PD 3, PD 6, PD 8, IS 5, ID –; bloque 5: `7, 4, –, –`. a) Máximo teórico de un archivo y del FS; b) al copiarlo a un FAT32 vacío con los mismos números de bloque y orden, ¿cómo queda la tabla FAT? → #EXT2 #TamaniosFS #TablaFAT #MigracionFS
- **P2)** Un proceso lee las páginas 9 y 1 con MV; `[tabla en imagen, ver PDF]`; para reemplazar la página 3 el puntero dio tres vueltas completas. a) ¿Qué algoritmo se usa?; b) bits P, U y M en los 3 estados; c) lecturas y escrituras de disco; d) ¿qué debe pasar para que la próxima víctima sea la página 9? → #DeducirAlgoritmo #ClockModificado #AlgoritmosReemplazo
- **P3)** RR, 4 procesos en Ready (1, 2, 3, 4) sobre un mismo archivo. P1: `open(f, read); var='-'; lock(f); read(f, var); print(var); unlock(f)`. P2: `open(f, write); var='B'; lock(f); write(f, var); read(f, var); print(var); unlock(f)`. P3: igual que P1. P4: `open(f, read); var='-'; read(f, var); print(var)` (sin lock). Locks **obligatorios y compartidos**; el archivo contiene 'A'; interrupción de clock después de cada print. ¿Qué se imprime, quién, y qué procesos quedan bloqueados? **[RECICLADO]** → #Locks #ArchivosAbiertos

## 2025-07-15 · `2025-07-15_Recuperatorio.pdf`

- **T1)** Particionamiento fijo, dinámico y segmentación: necesidad y overhead de compactación, fragmentación interna y externa. → #Particiones #Segmentacion #Compactacion #CuadroComparativo
- **T2)** En ext2, ¿podría el SO reconstruir el bitmap de bloques si se corrompe? **[RECICLADO]** → #EspacioLibre #EXT2
- **T3)** Para los bits de Presencia, Uso y Modificación: un caso de lectura y uno de escritura de cada uno, indicando si lo hace el HW o el SO. → #BitsTablaPaginas
- **T4)** V/F: a) acceder a un archivo sin permisos produce una interrupción que atiende el SO; b) un soft link debe tener siempre los mismos permisos que el archivo destino. → #Permisos #Links #VoF
- **T5)** Si los procesos nunca fueran más grandes que la RAM, ¿tendría sentido la memoria virtual? → #MemoriaVirtual
- **P1)** FAT16 con clusters de 64 KiB en la primera partición de un disco de 16 GiB; la segunda tiene un EXT2 con máximo real de 8 GiB y otros 2 GiB no direccionables. Sobre la primera: a) máximo teórico y real de un archivo; b) máximo teórico y real del FS; c) tamaño de la tabla FAT; d) peor caso de accesos a memoria para buscar un cluster libre. → #FAT #TamaniosFS #TablaFAT #EspacioLibre
- **P2)** DL de 30 bits, hasta 65536 páginas por proceso; referencias a las páginas 0, 1, 7, 2, 3, 2, 7, 1, 0, 3, 0; asignación fija, alcance local, LRU; el SO no destina más de 48 KiB de RAM por proceso. Fallos de página y conjunto residente en cada referencia. → #AlgoritmosReemplazo #LRU #TamaniosMemoria
- **P3)** EXT2 con punteros de 32 bits, bloques de 1 KiB, 5 PD + IS + ID. Memoria de 16 MiB con particiones dinámicas: Proceso 1 8 MiB, libre 1 MiB, Proceso 2 4 MiB, libre 1 MiB, Proceso 3 2 MiB. El Proceso 2 lee 1538 KiB de un archivo accediendo a los últimos 3 punteros del inodo, y se agranda para alojarlos al final de sus DL. a) Accesos a bloques; b) cómo quedan las particiones y desde qué DF se escribe. → #EXT2 #AccesosBloques #Particiones #Compactacion #Integrador

## 2025-11-15 · `2025-11-15_Parcial-TM.pdf`

- **SC1)** ¿Qué esquema de memoria requiere eventualmente compactar? a) segmentación paginada; b) segmentación pura; c) particiones fijas; d) paginación jerárquica. → #Compactacion #Segmentacion #MultipleChoice
- **SC2)** En paginación simple, la TLB permite: a) reducir la memoria de las tablas; b) reducir los page faults; c) reducir el tiempo de traducción; d) todas. → #TLB #MultipleChoice
- **SC3)** Ventaja de la memoria virtual: a) reduce accesos a disco; b) previene el thrashing; c) reduce accesos a memoria; d) ninguna. → #MemoriaVirtual #MultipleChoice
- **SC4)** Combinación imposible: a) asignación fija y sustitución global; b) fija y local; c) dinámica y global; d) dinámica y local. **[RECICLADO]** → #AsignacionSustitucion #MultipleChoice
- **SC5)** ¿Qué esquema de asignación de bloques sufre fragmentación interna? a) indexada simple; b) indexada multinivel; c) contigua; d) todas. → #AsignacionBloques #Fragmentacion #MultipleChoice
- **SC6)** Ventaja de FAT sobre la enlazada pura: a) reduce fragmentación interna; b) accesos directos más eficientes; c) reduce el espacio de punteros; d) accesos secuenciales más eficientes. **[RECICLADO]** → #FAT #AsignacionBloques #MultipleChoice
- **SC7)** En EXT2 la metadata de cada archivo está en: a) la tabla FAT; b) su entrada de directorio; c) su inodo; d) el superbloque. → #EXT2 #FCB #MultipleChoice
- **SC8)** Válido para hardlinks: a) crear uno implica un inodo nuevo; b) puede referenciar un archivo de otro FS; c) implica una nueva entrada de directorio; d) todas. → #Links #MultipleChoice
- **D1)** Cómo gestiona el SO los archivos abiertos por varios procesos y qué estructuras usa. Ejemplo con dos procesos que abren el mismo archivo y qué cambia cuando uno lo cierra. **[RECICLADO]** → #ArchivosAbiertos
- **D2)** Atributos de la DL en segmentación paginada y estructuras que intervienen en la traducción. Ventajas para compartir memoria. → #SegmentacionPaginada #CompartirMemoria
- **D3)** Thrashing: causas, impacto, cómo detectarlo y mitigarlo con asignación dinámica y sustitución global. → #Thrashing #AsignacionSustitucion
- **P1)** MV con asignación fija y sustitución local, Clock modificado; proceso nuevo con 3 frames y páginas de 2 KiB. Referencias (decimal): 22639 (E), 27443 (L), 44241 (L), 15983 (L), 43010 (E), 20491 (L). Estado final de la tabla de páginas (U, M, P). → #AlgoritmosReemplazo #ClockModificado
- **P2)** EXT2 sobre 1 TiB, punteros de 64 bits, bloques de 1 KiB, 10 PD + 3 IS + 2 ID + 1 IT; archivo de 2 GiB. ¿Cuántos accesos a bloques para leerlo completo? → #EXT2 #AccesosBloques
- **P3)** FAT12 con bloques de 32 KiB sobre 128 MiB; 2 archivos de 32 MiB y 64 MiB y 1024 archivos de 10 KiB. Se migra a FAT16 con el mínimo bloque que direccione toda la partición. a) Espacio disponible antes y después; b) tamaño de la tabla FAT antes y después. → #FAT #TablaFAT #TamaniosFS #Fragmentacion #MigracionFS
- **P4)** Segmentación sin MV, 64 KiB. Proceso 1: (0, 8192), (34816, 8192), (12288, 14336). Proceso 2: (59392, 6144), (28672, 6144), (49152, 6144). Al proceso 1 se le asigna un segmento de 4096 B: tabla de segmentos con Best Fit. **[RECICLADO]** → #Segmentacion #AlgoritmosUbicacion
- **P5)** Paginación simple sin MV, frames de 1 KiB; guardar una novela de 1 MiB en un pendrive de 32 GiB con FAT32 (tabla FAT de 32 MiB). Accesos a memoria y a disco, indicando estructuras. **[RECICLADO]** → #FAT #TablaFAT #AccesosBloques #Paginacion #Integrador

## 2025-11-15 · `2025-11-15_Parcial-TT.pdf`

- **SC1)** Las DL son necesarias en un sistema que tenga: a) reubicación; b) protección; c) particionamiento fijo; d) particionamiento dinámico. → #DireccionesLogicas #MultipleChoice
- **SC2)** ¿Cuál no genera fragmentación interna? a) Buddy System; b) paginación; c) segmentación; d) segmentación paginada. → #Fragmentacion #Segmentacion #MultipleChoice
- **SC3)** La paginación por niveles: a) reduce el espacio ocupado en memoria; b) mejora el tiempo de traducción; c) reduce los page faults; d) la DL no tiene offset. → #PaginacionJerarquica #MultipleChoice
- **SC4)** Campo que no está en una entrada de la tabla de segmentos: a) base; b) límite; c) offset; d) permiso de ejecución. → #Segmentacion #MultipleChoice
- **SC5)** ¿Qué información no está en la lista global de archivos abiertos? a) modo de apertura; b) cantidad de aperturas; c) locks; d) ninguna. → #ArchivosAbiertos #MultipleChoice
- **SC6)** En FAT, la entrada de directorio de un archivo regular tiene: a) el último cluster; b) el primer cluster; c) el primero y el último; d) la cantidad total de clusters. → #FAT #Directorios #MultipleChoice
- **SC7)** En EXT, la entrada de directorio de un archivo tiene: a) el número de inodo; b) el dueño; c) los permisos; d) el tamaño total. → #EXT2 #Directorios #MultipleChoice
- **D1)** Particiones fijas vs dinámicas: fragmentación interna, compactación, límite a la multiprogramación y tamaño de proceso. **[RECICLADO]** → #Particiones #Compactacion #CuadroComparativo
- **D2)** Cómo ocurre un page fault al referenciar una DL: quién genera la interrupción, quién la atiende y qué estructuras se consultaron antes. **[RECICLADO]** → #PageFault
- **D3)** V/F: a) hace falta un inodo libre para crear un softlink; b) solo se puede hacer un hardlink a otro volumen si también es UFS. **[RECICLADO]** → #Links #VoF
- **P1)** Memoria de 16 KiB con el Proceso 1: S1 (0, 4096), S2 (14336, 2048), S3 (7168, 2048), S4 (10240, 2048). Se crea el Proceso 2 con un segmento de 2 KiB y otro de 1 KiB, ubicados en ese orden con Worst Fit. Tabla de segmentos del Proceso 2. → #Segmentacion #AlgoritmosUbicacion
- **P2)** RAM de 128 KiB, páginas de 16 KiB, sustitución global y asignación dinámica, DL de 20 bits. TP de PA, PB y PC con F, P, U, M y TS `[datos en el texto, verificar con el PDF]`. Última referencia: PC 045B6h (L) → DF 0C5B6h. Otras 4 referencias: PA 00AEFh (E) → 10AEFh; PC 17A1Ch (E) → 00A1Ch; PB 13778h (E) → 17778h; PA 095F1h (L) → 095F1h. a) ¿Qué algoritmo pudo usarse?; b) page faults y accesos a disco de esas 4 referencias. → #DeducirAlgoritmo #AlgoritmosReemplazo #TraduccionDirecciones
- **P3)** Disco de 1 TiB con FAT32 y bloques de 2 KiB; un único archivo con los bloques 4, 6, 8 y 10. a) Tamaño real del FS y del archivo, sabiendo que tiene 512 bytes de fragmentación interna; b) cómo queda la tabla FAT. → #FAT #TablaFAT #TamaniosFS
- **P4)** Ext2 con bloques de 8 KiB, punteros de 64 bits, 12 PD + 1 IS + 2 ID. Accesos a bloques para leer del byte 6.553.600 al 8.631.975.936, separando datos y punteros. → #EXT2 #AccesosBloques
- **P5)** DL de 32 bits, segmentación paginada, páginas de 4 KiB, 16 segmentos por proceso. El bloc de notas mapea «settings.txt» completo en el segmento 4 y al cerrar escribe solo los bloques modificados. Modificó el byte 4.300.801. EXT2 con bloques = páginas, 12 PD + IS + ID + IT, punteros de 4 bytes. a) DL de la escritura y estructuras consultadas; b) accesos a disco para persistir al cerrar; ¿cambió el inodo? → #ArchivosMapeados #SegmentacionPaginada #EXT2 #AccesosBloques #TraduccionDirecciones #Integrador

## 2025-12-09 · `2025-12-09_Recuperatorio.pdf`

- **SC1)** Paginación sin MV con espacio lógico mayor al físico: a) se desaprovecha RAM; b) algunos procesos no podrán ejecutar; c) habrá fragmentación externa; d) ninguna. → #Paginacion #TamaniosMemoria #MultipleChoice
- **SC2)** Clock mejorado requiere en la tabla de páginas: a) timestamp de carga; b) de último acceso; c) de última modificación; d) ninguna. → #ClockModificado #BitsTablaPaginas #MultipleChoice
- **SC3)** Con MV, el espacio lógico de un proceso puede ser: a) mayor que el área de swap; b) mayor que la RAM; c) menor que su conjunto residente; d) ninguna. → #MemoriaVirtual #MultipleChoice
- **SC4)** Estrategia de permisos que menos espacio ocupa: a) ACL; b) matriz de accesos; c) permisos «unix»; d) todas igual. → #Permisos #MultipleChoice
- **SC5)** ¿Qué no está en la lista local de archivos abiertos? a) modo de apertura; b) puntero de lectura/escritura; c) locks; d) ninguna. → #ArchivosAbiertos #MultipleChoice
- **SC6)** En EXT, el inodo de un archivo regular tiene: a) el nombre; b) la lista de inodos hard-link; c) el contenido de los primeros 12 bloques; d) ninguna. → #EXT2 #FCB #MultipleChoice
- **SC7)** En EXT, el bitmap de inodos tiene tantos elementos como: a) la cantidad máxima de archivos que se pueden crear; b) los archivos en uso; c) los bloques de datos; d) el tamaño del archivo. → #EXT2 #EspacioLibre #MultipleChoice
- **D1)** Con MV, políticas de ubicación en RAM al traer un elemento de disco, en paginación y en segmentación. → #AlgoritmosUbicacion #MemoriaVirtual
- **D2)** Qué ocurre cuando un proceso abre un archivo para escribir un byte al final (tamaño = espacio ocupado): syscalls, validaciones y estructuras. → #ArchivosAbiertos #EspacioLibre
- **D3)** V/F: a) mapear archivos a memoria es más eficiente si el bloque es igual a la página; b) con bajo uso de I/O se puede concluir que no hay thrashing. → #ArchivosMapeados #Thrashing #VoF
- **P1)** Segmentación paginada; tablas `[tabla en imagen, ver PDF]`. Traducir las DL (decimal) 135145, 405707, 270340 y 6032. Fragmentación interna máxima 1023 bytes, hasta 128 páginas por segmento, DL de 20 bits. → #SegmentacionPaginada #TraduccionDirecciones
- **P2)** Paginación con MV: conjunto residente de 3 páginas; 3 referencias generan fallos pero solo la última dispara el reemplazo, sacando una página del proceso; siempre hay frames libres. a) ¿Qué estrategia de asignación y sustitución se usa?; b) cantidad mínima de páginas que implicaría mala performance y qué principio no se cumple. → #AsignacionSustitucion #Localidad
- **P3)** Proponer un inodo EXT2: máximo 4 punteros; archivos de al menos 1730 MB; hasta 6100 bytes con la menor cantidad de accesos; leer el byte 7000 con no más de dos accesos; ningún byte con más de 3 accesos; bloques de 3072 bytes y FS teórico de 12 TiB. → #DisenoInodo #EXT2
- **P4)** Disco de 512 GiB con dos volúmenes, FAT16 y FAT32, de igual tamaño de cluster; el primero tiene máximo real de 2 GiB y su tabla ocupa 128 KiB. a) Tamaño de cluster; b) máximo real y teórico del volumen 2; c) tamaño de su tabla FAT; d) ¿qué cambio aprovecharía más el volumen 2? → #FAT #TablaFAT #TamaniosFS
- **P5)** Igual que el ejercicio de locks de 2025-07-05 TT, pero con locks **sugeridos y compartidos**, P2 escribe 'A' y el archivo contiene 'B'; lock/unlock son bloqueantes y el resto no. **[RECICLADO]** → #Locks #ArchivosAbiertos

## 2026-06-27 · `2026-06-27_Parcial-TM.pdf`

- **T1)** (sin justificar) a) ¿Qué fragmentación sufren «segmentación» y «segmentación paginada»?; b) ¿qué tipo de interrupción es un page fault?; c) ¿en qué estructura se guarda la metadata de un archivo en FAT?; d) un esquema de memoria y uno de asignación de bloques donde la compactación sea indispensable. → #Fragmentacion #PageFault #FAT #Compactacion #RespuestaCorta
- **T2)** (sin justificar) FS Unix, listado: `/home`: alumnos (inodo 274907, `drwxr-xr--`, dueño alumnos, grupo docente), docente (274903, `drwxr-x---`). `/home/alumnos`: notas1.txt (392584, `-rw-r--r--`, 3 hl, dueño docente, grupo alumnos), notas_parcial.txt → parcial.txt (495286, soft link), parcial.txt (392584). `/home/docente`: parcial.txt (392584). a) ¿Qué pasa si alguien del grupo alumnos accede a /home/docente?; b) reescribir los permisos de /home/alumnos para que un «docente» pueda eliminar parcial.txt; c) ¿qué archivo queda inutilizable al borrar /home/alumnos/parcial.txt?; d) ¿qué entradas hay que eliminar para borrar por completo parcial.txt? **[RECICLADO]** → #Permisos #Links #Directorios #RespuestaCorta
- **T3)** Paginación bajo demanda con multiprogramación variable. Para a) CPU 13 %, disco 97 %; b) CPU 87 %, disco 13 %; c) CPU 13 %, disco 3 %: ¿qué pasa?, ¿se puede aumentar el grado de multiprogramación? **[RECICLADO]** → #Thrashing #MemoriaVirtual
- **T4)** «Particiones fijas» vs «paginación»: grado máximo de multiprogramación y estructuras para el espacio libre. ¿Se usa hardware especial para la traducción? → #Particiones #Paginacion #TLB #CuadroComparativo
- **T5)** Disco de 1 TiB con pocos archivos de 90–100 GiB y muchos nuevos de 1–2 KiB; se leen varios pequeños completos y una sección chica de uno grande. Proponer tamaño de bloque y esquema de asignación: ventajas, desventajas, tamaño de punteros y estructuras. → #AsignacionBloques #Diseno #DisenoInodo
- **P1)** (sin justificar) FAT32 sobre 1 TiB con clusters de 4 KiB; archivo cuyo primer bloque es el 31. Tabla FAT (27 a 37): `27:5, 28:EOF, 29:16, 30:40, 31:32, 32:33, 33:36, 34:37, 35:EOF, 36:28, 37:35`. a) Bloque físico del tercer bloque lógico; b) espacio en disco asignado; c) tamaño de la porción de FAT mostrada; d) máximo direccionable por el FS. → #FAT #TablaFAT #TamaniosFS
- **P2)** Ext2 con bloques de 1 KiB, punteros de 32 bits, 10 PD + 1 IS + 1 ID. a) Tamaño máximo de archivo; b) accesos a bloques para leer del byte 10500 al 544767 (inodo en memoria). → #EXT2 #TamaniosFS #AccesosBloques
- **P3)** Paginación bajo demanda con asignación dinámica y sustitución global; frames de usuario 20, 30, 40 y 50; DL de 32 bits; fragmentación interna máxima por proceso de casi 1 MiB. Proceso A (F, P, TUR, TC, U, M): pág0 30 1 105 50 0 0; pág1 20 0 20 10 0 0; pág2 40 1 200 90 1 0; pág3 50 1 300 95 1 1. Proceso B: pág0 30 0 5 5 0 0; pág1 20 0 92 30 0 0; pág2 20 1 100 100 0 1; pág3 50 0 33 20 0 0. Luego A referencia la DL 00BB1233h y se genera la DF 14B1233h. ¿Qué algoritmo de sustitución pudo usarse? Justificar los que aplican y los descartados. → #DeducirAlgoritmo #AlgoritmosReemplazo #TraduccionDirecciones
- **P4)** Direcciones de 16 bits, memoria de 64 KiB, segmentación pura con best-fit. Proceso A con 3 segmentos: la DL 9FFFh es la última válida del segmento 2 y da la DF 1FFFh; la DL 0A98h da la DF 9A98h; el segmento 0 mide 8 KiB; la DL 51FAh da la DF E1FAh; el segmento 1 está al final de la memoria. a) Reconstruir la tabla de segmentos. Luego: se crea el proceso B con S0 de 16 KiB, S1 de 8 KiB y S2 de 12 KiB; A finaliza; B crea S3 de 16 KiB. b) Tablas de segmentos y huecos libres finales. **[RECICLADO]** → #Segmentacion #TraduccionDirecciones #AlgoritmosUbicacion

## 2026-06-27 · `2026-06-27_Parcial-TT.pdf`

- **T1)** (sin justificar) a) ¿Qué problema puede sufrir el particionamiento dinámico?; b) ¿qué esquema agrupa las partes de un proceso según su función?; c) ¿cómo se llama cuando los procesos pasan la mayor parte del tiempo intercambiando páginas?; d) ¿qué estructura usa la MMU para traducir en paginación simple? → #Particiones #Fragmentacion #Segmentacion #Thrashing #Paginacion #RespuestaCorta
- **T2)** (sin justificar) a) ¿Qué estrategias de asignación de bloques pueden sufrir fragmentación externa?; b) ¿qué link permite referenciar un archivo de otro volumen?; c) ¿qué link requiere más espacio en disco al crearlo?; d) ¿en qué estructura se guarda el modo de apertura de un archivo para un proceso? → #AsignacionBloques #Links #ArchivosAbiertos #RespuestaCorta
- **T3)** Tabla de páginas de un nivel, multinivel e invertida: consumo de memoria real (varios procesos grandes) y accesos para traducir. **[RECICLADO]** → #PaginacionJerarquica #TablaInvertida #CuadroComparativo
- **T4)** Paginación con MV: el proceso accede a una DL válida cuya página no está en memoria. Explicar todo el procedimiento: componentes, estructuras y estados del proceso. **[RECICLADO]** → #PageFault
- **T5)** a) Archivos mapeados a memoria, con un pseudocódigo que escriba el byte 1000 de un archivo; b) locks y qué ventaja tienen frente a un semáforo mutex. → #ArchivosMapeados #Locks
- **P1)** (sin justificar) Disco de 4 TiB en dos particiones iguales; la primera con FAT32 y clusters de 4 KiB. Leer el byte 5000 de `C:\System32\Win\lib.dll`: a) clusters leídos; b) accesos a la FAT; c) máximo teórico del FS; d) archivo más grande que entra en el volumen. Notas: se conoce el cluster del raíz; los directorios ocupan menos de 3000 bytes. → #FAT #AccesosBloques #Directorios #TamaniosFS
- **P2)** `/etc/fixture.txt`, con `/var/h-fixture.txt` (hard link) y `/temp/s-fixture.txt` (soft link). a) Graficar entradas de directorio e inodos; b) ¿qué archivo permite distinguir el original del link?; c) ¿qué pasa si se elimina /etc/fixture.txt?; d) ¿qué tiene que pasar para que el inodo quede libre? **[RECICLADO]** → #Links #Directorios
- **P3)** Paginación con MV, asignación local y fija de 4 frames, clock mejorado; DL de 20 bits y no más de 128 páginas por proceso. Conjunto residente (pág, U, M): 28 0 1; 16 0 1; 09 1 1 (← puntero); 12 1 0. Escrituras a 122881, 98427, 93112 y 156191 (decimal): accesos a disco y estado tras cada referencia. → #AlgoritmosReemplazo #ClockModificado
- **P4)** Copiar un archivo que empieza en el bloque 00000001h de un pendrive FAT32 a un EXT2 (primeros 100 bloques en uso, selección ascendente); tabla FAT y bloques `[tabla en imagen, ver PDF]`. a) Completar el inodo nuevo y el contenido de los últimos 2 bloques; ¿cuántos bloques de datos alcanza un bloque de punteros?; b) si el pendrive es de 2 GiB, tamaño de la tabla FAT y teórico del FS; c) ¿qué cambia en protección al copiarlo?; d) estructuras accedidas en ambos FS. → #MigracionFS #FAT #EXT2 #TablaFAT #Permisos

## 2026-07-14 · `2026-07-14_Recuperatorio.pdf`

- **T1)** (single choice) i) La traducción y validación de una DL en paginación sin MV la hace: a) el SO; b) el proceso; c) el HW; d) ninguna. ii) En particionamiento fijo: a) hay fragmentación externa; b) hay una tabla de particiones por proceso; c) las particiones son siempre iguales; d) ninguna. iii) Resolver un page fault involucra activamente a: a) HW y SO; b) HW, SO y proceso; c) HW; d) ninguna. iv) Las políticas de ubicación NO son necesarias en: a) segmentación; b) particionamiento dinámico; c) segmentación paginada; d) ninguna. → #DireccionesLogicas #Particiones #PageFault #AlgoritmosUbicacion #MultipleChoice
- **T2)** (single choice) i) Mayor problema de la enlazada pura con archivos grandes: a) fragmentación interna; b) accesos directos muy lentos; c) fragmentación externa; d) estructuras muy grandes. ii) Syscall que no requiere acceso a disco: a) open; b) seek; c) close; d) ninguna. iii) Un cerrojo exclusivo obligatorio implica: a) mayor overhead en syscalls; b) acceso compartido solo si es lectura; c) menor overhead; d) ninguna. iv) ¿Qué nunca se persiste en el volumen? a) el FCB; b) la tabla global de archivos abiertos; c) el directorio raíz; d) ninguna. → #AsignacionBloques #ArchivosAbiertos #Locks #FCB #MultipleChoice
- **T3)** Estructuras nuevas que se generan al crear un softlink y un hardlink; ¿se puede crear cada uno en un directorio distinto al del original? **[RECICLADO]** → #Links
- **T4)** Cómo la paginación multinivel reduce el uso de RAM para las tablas frente a la simple; principal desventaja. **[RECICLADO]** → #PaginacionJerarquica
- **T5)** Relación entre localidad temporal y TLB. Explicar el thrashing y si la TLB ayuda a mitigarlo. **[RECICLADO]** → #TLB #Localidad #Thrashing
- **P1)** (sin justificar) Paginación con MV, 64 páginas como máximo por proceso, peor fragmentación interna de 4095 bytes, DF de 17 bits. a) Tamaño de la memoria física en KiB; b) atributos de una entrada de la TLB (sin borrado en cada process switch); c) tamaño de RAM a partir del cual un proceso ya no puede usarla entera; d) con segmentación paginada, fragmentación interna máxima de un proceso de 4 segmentos. → #TamaniosMemoria #TLB #Fragmentacion
- **P2)** (sin justificar) Disco de 1 TiB con EXT2 y punteros de 32 bits; soportaría hasta 16 TiB. a) Tamaño de bloque; b) cantidad de bloques con el disco actual; c) máximo teórico de archivo con 12 PD + IS + ID + IT; d) nuevo máximo teórico del FS con punteros de 64 bits. → #EXT2 #TamaniosFS
- **P3)** FAT16 con bloques de 16 KiB sobre 1 GiB, con muchos archivos pequeños; se migra a FAT32 con bloques de 4 KiB. a) Beneficio sobre el espacio libre; b) tamaño de la FAT antes y después; c) ¿se aprovecharía una partición más grande, antes y después? → #FAT #TablaFAT #TamaniosFS #Fragmentacion #MigracionFS
- **P4)** 64 KiB de memoria física, paginación por demanda, Clock modificado y sustitución global; frames asignados a 4 procesos (mismas tablas que 2018-07-07 TT P3). a) Tamaño de páginas/frames y última referencia ejecutada, sabiendo que fue una escritura; b) lecturas P2-7800, P1-18010, P4-83045: ¿hubo PF? y accesos a disco (frames cargados en orden, puntero en el frame 5). **[RECICLADO]** → #AlgoritmosReemplazo #ClockModificado #TraduccionDirecciones #TamaniosMemoria
- **P5)** 16 bits sin MV, 64 KiB, segmentación paginada; un segmento read-only y otro modificable, hasta 8 páginas por segmento. PID1: S0 marcos 7, 6, 10; S1 marcos 5, 11. PID2: S0 marcos 14, 1, 2, 3, 4; S1 marcos 8, 9, 12. a) DL de las DF 5111h, B333h, 8111h y 7444h; b) se carga una copia de PID1 sin finalizar procesos: explicar cómo y mostrar sus tablas. **[RECICLADO]** → #SegmentacionPaginada #TraduccionDirecciones #CompartirMemoria

---

## Índice inverso: tema → exámenes

Exámenes totales: **41** · desde 2022 (temario vigente): **28**. «Ítems 2022+» cuenta ítems (no exámenes) de teoría / práctica desde 2022.

| Tag | Exámenes (de 41) | Desde 2022 (de 28) | Ítems 2022+ (teoría / práctica) | Fechas |
|---|---|---|---|---|
| `#Particiones` | 17 | 14 | 13 / 3 | 2017-07-01 TT, 2018-11-24 TM, 2019-07-17 R, 2022-07-02 TM, 2022-11-19 TT, 2022-12-13 R, 2023-08-01 R, 2023-11-25 TT, 2024-07-30 R, 2024-11-23 TM, 2024-11-23 TT, 2025-07-05 TM, 2025-07-15 R, 2025-11-15 TT, 2026-06-27 TM, 2026-06-27 TT, 2026-07-14 R |
| `#BuddySystem` | 5 | 1 | 1 / 0 | 2017-07-01 TM, 2017-11-18 TM, 2018-07-07 TM, 2019-07-17 R, 2024-11-23 TT |
| `#Segmentacion` | 15 | 13 | 9 / 8 | 2017-11-18 TM, 2018-11-24 TM, 2022-12-13 R, 2023-07-08 TM, 2023-07-08 TT, 2023-08-01 R, 2023-12-12 R, 2023-12-19 R2, 2024-12-10 R, 2025-07-05 TM, 2025-07-15 R, 2025-11-15 TM, 2025-11-15 TT, 2026-06-27 TM, 2026-06-27 TT |
| `#Paginacion` | 15 | 11 | 9 / 3 | 2017-11-18 TM, 2018-07-18 R, 2018-11-24 TM, 2018-11-24 TT, 2022-11-19 TM, 2023-07-08 TM, 2023-11-25 TM, 2023-12-12 R, 2024-07-06 TM, 2024-07-30 R, 2024-12-10 R, 2025-11-15 TM, 2025-12-09 R, 2026-06-27 TM, 2026-06-27 TT |
| `#SegmentacionPaginada` | 22 | 18 | 11 / 11 | 2018-07-07 TM, 2018-11-24 TM, 2019-07-06 TT, 2019-07-17 R, 2022-07-02 TT, 2022-07-21 R, 2022-11-19 TM, 2022-11-19 TT, 2022-12-13 R, 2023-07-08 TM, 2023-07-08 TT, 2023-08-01 R, 2023-11-25 TM, 2023-12-19 R2, 2024-07-06 TT, 2024-07-30 R, 2025-07-05 TM, 2025-07-05 TT, 2025-11-15 TM, 2025-11-15 TT, 2025-12-09 R, 2026-07-14 R |
| `#Fragmentacion` | 16 | 13 | 12 / 4 | 2017-07-01 TM, 2018-11-24 TT, 2019-07-06 TM, 2022-07-02 TM, 2022-11-19 TM, 2023-07-08 TM, 2023-08-01 R, 2023-11-25 TM, 2024-11-23 TM, 2025-07-05 TM, 2025-07-05 TT, 2025-11-15 TM, 2025-11-15 TT, 2026-06-27 TM, 2026-06-27 TT, 2026-07-14 R |
| `#Compactacion` | 7 | 6 | 5 / 3 | 2019-07-06 TT, 2023-07-08 TM, 2024-11-23 TM, 2025-07-15 R, 2025-11-15 TM, 2025-11-15 TT, 2026-06-27 TM |
| `#AlgoritmosUbicacion` | 10 | 9 | 4 / 6 | 2018-07-07 TT, 2022-12-13 R, 2023-08-01 R, 2024-12-10 R, 2025-07-05 TM, 2025-11-15 TM, 2025-11-15 TT, 2025-12-09 R, 2026-06-27 TM, 2026-07-14 R |
| `#DireccionesLogicas` | 11 | 6 | 6 / 0 | 2018-07-07 TM, 2018-07-07 TT, 2018-07-18 R, 2019-07-06 TT, 2019-07-17 R, 2022-07-02 TT, 2023-11-25 TT, 2024-07-06 TM, 2024-11-23 TT, 2025-11-15 TT, 2026-07-14 R |
| `#TraduccionDirecciones` | 26 | 16 | 0 / 24 | 2017-07-01 TM, 2017-07-01 TT, 2017-07-12 R, 2017-11-18 TM, 2018-07-07 TM, 2018-07-07 TT, 2018-11-24 TM, 2018-11-24 TT, 2019-07-06 TT, 2019-07-17 R, 2022-07-21 R, 2022-11-19 TM, 2022-12-13 R, 2023-07-08 TM, 2023-07-08 TT, 2023-12-12 R, 2024-07-06 TM, 2024-07-06 TT, 2024-07-30 R, 2024-11-23 TM, 2024-12-10 R, 2025-07-05 TM, 2025-11-15 TT, 2025-12-09 R, 2026-06-27 TM, 2026-07-14 R |
| `#PaginacionJerarquica` | 22 | 13 | 13 / 7 | 2017-07-01 TM, 2017-07-12 R, 2017-11-18 TM, 2017-11-18 TT, 2018-11-24 TM, 2018-11-24 TT, 2019-07-06 TM, 2019-07-06 TT, 2019-07-17 R, 2022-07-02 TM, 2022-07-21 R, 2022-11-19 TT, 2022-12-13 R, 2023-07-08 TM, 2023-07-08 TT, 2023-11-25 TM, 2023-11-25 TT, 2024-07-06 TT, 2024-12-10 R, 2025-11-15 TT, 2026-06-27 TT, 2026-07-14 R |
| `#TablaInvertida` | 10 | 4 | 2 / 2 | 2017-07-01 TM, 2017-07-01 TT, 2017-07-12 R, 2017-11-18 TT, 2018-07-18 R, 2019-07-06 TM, 2022-07-02 TM, 2024-11-23 TT, 2025-07-05 TT, 2026-06-27 TT |
| `#TLB` | 24 | 17 | 15 / 10 | 2017-07-12 R, 2017-11-18 TM, 2018-11-24 TM, 2018-11-24 TT, 2019-07-06 TM, 2019-07-06 TT, 2019-07-17 R, 2022-07-02 TM, 2022-07-02 TT, 2022-07-21 R, 2022-11-19 TM, 2022-11-19 TT, 2022-12-13 R, 2023-07-08 TM, 2023-07-08 TT, 2023-11-25 TM, 2023-12-12 R, 2024-07-06 TM, 2024-07-06 TT, 2024-11-23 TT, 2025-07-05 TM, 2025-11-15 TM, 2026-06-27 TM, 2026-07-14 R |
| `#CompartirMemoria` | 6 | 4 | 2 / 2 | 2017-07-12 R, 2018-07-07 TM, 2023-12-12 R, 2024-07-30 R, 2025-11-15 TM, 2026-07-14 R |
| `#TamaniosMemoria` | 17 | 13 | 3 / 13 | 2018-07-07 TM, 2018-07-07 TT, 2018-11-24 TM, 2019-07-06 TM, 2022-11-19 TM, 2023-07-08 TT, 2023-11-25 TM, 2023-11-25 TT, 2023-12-12 R, 2023-12-19 R2, 2024-07-06 TM, 2024-07-30 R, 2024-11-23 TM, 2024-11-23 TT, 2025-07-15 R, 2025-12-09 R, 2026-07-14 R |
| `#MemoriaVirtual` | 15 | 11 | 11 / 1 | 2017-07-01 TM, 2017-07-01 TT, 2017-11-18 TT, 2018-07-07 TM, 2022-07-02 TT, 2023-07-08 TT, 2023-11-25 TT, 2023-12-12 R, 2024-07-30 R, 2024-11-23 TM, 2024-12-10 R, 2025-07-15 R, 2025-11-15 TM, 2025-12-09 R, 2026-06-27 TM |
| `#PageFault` | 14 | 13 | 9 / 6 | 2018-11-24 TT, 2022-07-02 TM, 2022-07-02 TT, 2022-07-21 R, 2022-11-19 TT, 2023-07-08 TM, 2023-11-25 TM, 2023-12-12 R, 2024-07-06 TT, 2024-11-23 TT, 2025-11-15 TT, 2026-06-27 TM, 2026-06-27 TT, 2026-07-14 R |
| `#Thrashing` | 20 | 16 | 16 / 0 | 2017-07-12 R, 2017-11-18 TT, 2018-11-24 TT, 2019-07-06 TM, 2022-07-02 TM, 2022-07-21 R, 2022-11-19 TM, 2023-08-01 R, 2023-11-25 TT, 2023-12-19 R2, 2024-07-06 TM, 2024-07-06 TT, 2024-11-23 TT, 2024-12-10 R, 2025-07-05 TT, 2025-11-15 TM, 2025-12-09 R, 2026-06-27 TM, 2026-06-27 TT, 2026-07-14 R |
| `#AsignacionSustitucion` | 12 | 10 | 10 / 2 | 2017-11-18 TM, 2018-07-07 TM, 2022-07-02 TM, 2022-11-19 TM, 2023-11-25 TM, 2023-11-25 TT, 2023-12-19 R2, 2024-07-06 TM, 2024-12-10 R, 2025-07-05 TM, 2025-11-15 TM, 2025-12-09 R |
| `#AlgoritmosReemplazo` | 29 | 22 | 1 / 22 | 2017-07-01 TM, 2017-07-12 R, 2017-11-18 TM, 2018-07-07 TT, 2018-07-18 R, 2019-07-06 TT, 2019-07-17 R, 2022-07-02 TM, 2022-07-02 TT, 2022-07-21 R, 2022-11-19 TM, 2022-11-19 TT, 2022-12-13 R, 2023-07-08 TT, 2023-08-01 R, 2023-11-25 TM, 2023-11-25 TT, 2023-12-12 R, 2023-12-19 R2, 2024-07-06 TM, 2024-11-23 TM, 2025-07-05 TM, 2025-07-05 TT, 2025-07-15 R, 2025-11-15 TM, 2025-11-15 TT, 2026-06-27 TM, 2026-06-27 TT, 2026-07-14 R |
| `#ClockModificado` | 18 | 14 | 2 / 12 | 2017-07-01 TM, 2017-11-18 TT, 2018-07-07 TT, 2018-07-18 R, 2022-07-02 TM, 2022-07-02 TT, 2022-11-19 TM, 2023-07-08 TT, 2023-11-25 TM, 2023-12-12 R, 2023-12-19 R2, 2024-11-23 TM, 2025-07-05 TM, 2025-07-05 TT, 2025-11-15 TM, 2025-12-09 R, 2026-06-27 TT, 2026-07-14 R |
| `#Clock` | 3 | 2 | 0 / 2 | 2019-07-06 TT, 2022-07-02 TT, 2023-12-12 R |
| `#LRU` | 13 | 12 | 0 / 12 | 2017-07-12 R, 2022-07-02 TM, 2022-07-21 R, 2022-11-19 TM, 2022-11-19 TT, 2022-12-13 R, 2023-07-08 TM, 2023-08-01 R, 2023-11-25 TT, 2023-12-19 R2, 2024-07-06 TM, 2024-11-23 TM, 2025-07-15 R |
| `#FIFO` | 1 | 0 | 0 / 0 | 2019-07-17 R |
| `#DeducirAlgoritmo` | 7 | 4 | 0 / 4 | 2017-11-18 TM, 2018-11-24 TM, 2019-07-06 TM, 2024-12-10 R, 2025-07-05 TT, 2025-11-15 TT, 2026-06-27 TM |
| `#Localidad` | 5 | 4 | 2 / 2 | 2017-11-18 TT, 2022-11-19 TT, 2025-07-05 TM, 2025-12-09 R, 2026-07-14 R |
| `#BitsTablaPaginas` | 9 | 9 | 9 / 0 | 2022-07-02 TT, 2022-11-19 TM, 2023-11-25 TM, 2023-12-19 R2, 2024-07-30 R, 2024-11-23 TM, 2024-12-10 R, 2025-07-15 R, 2025-12-09 R |
| `#FAT` | 33 | 26 | 11 / 27 | 2017-07-01 TM, 2017-07-01 TT, 2018-07-07 TT, 2018-07-18 R, 2018-11-24 TM, 2018-11-24 TT, 2019-07-17 R, 2022-07-02 TM, 2022-07-02 TT, 2022-07-21 R, 2022-11-19 TM, 2022-11-19 TT, 2022-12-13 R, 2023-07-08 TM, 2023-08-01 R, 2023-11-25 TM, 2023-11-25 TT, 2023-12-12 R, 2023-12-19 R2, 2024-07-06 TM, 2024-07-06 TT, 2024-07-30 R, 2024-11-23 TM, 2024-11-23 TT, 2024-12-10 R, 2025-07-05 TM, 2025-07-15 R, 2025-11-15 TM, 2025-11-15 TT, 2025-12-09 R, 2026-06-27 TM, 2026-06-27 TT, 2026-07-14 R |
| `#EXT2` | 37 | 27 | 11 / 30 | 2017-07-01 TM, 2017-07-12 R, 2018-07-07 TM, 2018-07-07 TT, 2018-07-18 R, 2018-11-24 TM, 2018-11-24 TT, 2019-07-06 TM, 2019-07-06 TT, 2019-07-17 R, 2022-07-02 TM, 2022-07-02 TT, 2022-07-21 R, 2022-11-19 TM, 2022-11-19 TT, 2022-12-13 R, 2023-07-08 TM, 2023-07-08 TT, 2023-08-01 R, 2023-11-25 TM, 2023-11-25 TT, 2023-12-12 R, 2023-12-19 R2, 2024-07-06 TM, 2024-07-06 TT, 2024-07-30 R, 2024-11-23 TT, 2024-12-10 R, 2025-07-05 TM, 2025-07-05 TT, 2025-07-15 R, 2025-11-15 TM, 2025-11-15 TT, 2025-12-09 R, 2026-06-27 TM, 2026-06-27 TT, 2026-07-14 R |
| `#AccesosBloques` | 31 | 24 | 0 / 34 | 2017-07-01 TM, 2017-07-01 TT, 2017-07-12 R, 2018-07-07 TM, 2018-07-18 R, 2018-11-24 TM, 2019-07-17 R, 2022-07-02 TM, 2022-07-02 TT, 2022-07-21 R, 2022-11-19 TM, 2022-11-19 TT, 2022-12-13 R, 2023-07-08 TM, 2023-07-08 TT, 2023-08-01 R, 2023-11-25 TM, 2023-11-25 TT, 2023-12-12 R, 2023-12-19 R2, 2024-07-06 TM, 2024-07-06 TT, 2024-07-30 R, 2024-11-23 TT, 2024-12-10 R, 2025-07-05 TM, 2025-07-15 R, 2025-11-15 TM, 2025-11-15 TT, 2026-06-27 TM, 2026-06-27 TT |
| `#TamaniosFS` | 35 | 26 | 0 / 32 | 2017-07-01 TM, 2017-07-01 TT, 2017-07-12 R, 2018-07-07 TM, 2018-11-24 TM, 2018-11-24 TT, 2019-07-06 TM, 2019-07-06 TT, 2019-07-17 R, 2022-07-02 TM, 2022-07-02 TT, 2022-07-21 R, 2022-11-19 TM, 2022-11-19 TT, 2022-12-13 R, 2023-07-08 TM, 2023-11-25 TM, 2023-11-25 TT, 2023-12-12 R, 2023-12-19 R2, 2024-07-06 TM, 2024-07-06 TT, 2024-07-30 R, 2024-11-23 TM, 2024-11-23 TT, 2024-12-10 R, 2025-07-05 TM, 2025-07-05 TT, 2025-07-15 R, 2025-11-15 TM, 2025-11-15 TT, 2025-12-09 R, 2026-06-27 TM, 2026-06-27 TT, 2026-07-14 R |
| `#TablaFAT` | 22 | 19 | 0 / 20 | 2018-07-07 TM, 2018-07-07 TT, 2019-07-06 TM, 2022-11-19 TM, 2022-11-19 TT, 2023-07-08 TM, 2023-07-08 TT, 2023-11-25 TM, 2023-11-25 TT, 2024-07-06 TT, 2024-07-30 R, 2024-11-23 TM, 2024-11-23 TT, 2024-12-10 R, 2025-07-05 TT, 2025-07-15 R, 2025-11-15 TM, 2025-11-15 TT, 2025-12-09 R, 2026-06-27 TM, 2026-06-27 TT, 2026-07-14 R |
| `#AsignacionBloques` | 22 | 17 | 18 / 2 | 2017-07-01 TM, 2017-07-01 TT, 2018-07-07 TT, 2019-07-06 TM, 2019-07-06 TT, 2022-07-02 TM, 2022-11-19 TM, 2023-07-08 TM, 2023-08-01 R, 2023-11-25 TT, 2023-12-19 R2, 2024-07-06 TM, 2024-07-06 TT, 2024-07-30 R, 2024-11-23 TM, 2024-11-23 TT, 2024-12-10 R, 2025-07-05 TT, 2025-11-15 TM, 2026-06-27 TM, 2026-06-27 TT, 2026-07-14 R |
| `#Links` | 31 | 22 | 21 / 5 | 2017-07-01 TM, 2017-07-12 R, 2018-07-07 TM, 2018-07-07 TT, 2018-07-18 R, 2018-11-24 TM, 2018-11-24 TT, 2019-07-06 TM, 2019-07-17 R, 2022-07-02 TT, 2022-07-21 R, 2022-11-19 TM, 2022-11-19 TT, 2023-07-08 TM, 2023-07-08 TT, 2023-08-01 R, 2023-11-25 TT, 2023-12-12 R, 2023-12-19 R2, 2024-07-06 TM, 2024-07-06 TT, 2024-07-30 R, 2024-11-23 TM, 2024-12-10 R, 2025-07-05 TM, 2025-07-15 R, 2025-11-15 TM, 2025-11-15 TT, 2026-06-27 TM, 2026-06-27 TT, 2026-07-14 R |
| `#Permisos` | 19 | 14 | 12 / 2 | 2017-07-12 R, 2018-07-18 R, 2018-11-24 TT, 2019-07-06 TT, 2019-07-17 R, 2022-07-02 TM, 2022-12-13 R, 2023-07-08 TM, 2023-11-25 TM, 2023-12-12 R, 2024-07-06 TM, 2024-07-06 TT, 2024-12-10 R, 2025-07-05 TM, 2025-07-05 TT, 2025-07-15 R, 2025-12-09 R, 2026-06-27 TM, 2026-06-27 TT |
| `#ArchivosAbiertos` | 14 | 13 | 14 / 2 | 2017-07-12 R, 2022-07-02 TT, 2022-07-21 R, 2022-11-19 TM, 2023-07-08 TT, 2023-12-12 R, 2024-11-23 TM, 2024-11-23 TT, 2025-07-05 TT, 2025-11-15 TM, 2025-11-15 TT, 2025-12-09 R, 2026-06-27 TT, 2026-07-14 R |
| `#Locks` | 8 | 8 | 5 / 3 | 2022-12-13 R, 2023-12-19 R2, 2024-07-06 TM, 2024-11-23 TT, 2025-07-05 TT, 2025-12-09 R, 2026-06-27 TT, 2026-07-14 R |
| `#ArchivosMapeados` | 11 | 9 | 5 / 4 | 2017-07-01 TT, 2019-07-06 TM, 2022-07-21 R, 2022-11-19 TT, 2022-12-13 R, 2023-07-08 TT, 2023-08-01 R, 2023-11-25 TT, 2025-11-15 TT, 2025-12-09 R, 2026-06-27 TT |
| `#EspacioLibre` | 9 | 7 | 7 / 2 | 2018-07-07 TM, 2018-07-07 TT, 2022-07-02 TT, 2022-11-19 TT, 2023-08-01 R, 2023-12-12 R, 2024-07-30 R, 2025-07-15 R, 2025-12-09 R |
| `#FCB` | 8 | 7 | 7 / 0 | 2019-07-17 R, 2022-07-21 R, 2022-11-19 TT, 2024-07-06 TM, 2025-07-05 TM, 2025-11-15 TM, 2025-12-09 R, 2026-07-14 R |
| `#Directorios` | 10 | 8 | 5 / 6 | 2018-07-07 TT, 2019-07-17 R, 2023-07-08 TM, 2024-07-06 TT, 2024-07-30 R, 2024-11-23 TM, 2025-07-05 TM, 2025-11-15 TT, 2026-06-27 TM, 2026-06-27 TT |
| `#DisenoInodo` | 16 | 9 | 2 / 7 | 2017-07-01 TM, 2017-07-01 TT, 2018-07-18 R, 2018-11-24 TM, 2019-07-06 TM, 2019-07-06 TT, 2019-07-17 R, 2022-07-02 TM, 2022-07-21 R, 2022-11-19 TM, 2022-12-13 R, 2023-11-25 TM, 2024-07-06 TM, 2024-11-23 TT, 2025-12-09 R, 2026-06-27 TM |
| `#MigracionFS` | 11 | 9 | 4 / 5 | 2017-07-01 TM, 2018-11-24 TT, 2022-07-02 TM, 2023-07-08 TM, 2023-11-25 TT, 2024-07-06 TT, 2024-12-10 R, 2025-07-05 TT, 2025-11-15 TM, 2026-06-27 TT, 2026-07-14 R |
| `#Swap` | 5 | 2 | 1 / 1 | 2017-07-01 TT, 2018-07-07 TT, 2018-07-18 R, 2022-07-02 TT, 2023-08-01 R |
| `#PlanificacionDisco` | 13 | 0 | 0 / 0 | 2017-07-01 TM, 2017-07-01 TT, 2017-07-12 R, 2017-11-18 TM, 2017-11-18 TT, 2018-07-07 TM, 2018-07-07 TT, 2018-07-18 R, 2018-11-24 TM, 2018-11-24 TT, 2019-07-06 TM, 2019-07-06 TT, 2019-07-17 R |
| `#RAID` | 2 | 0 | 0 / 0 | 2017-07-01 TT, 2019-07-17 R |
| `#EntradaSalida` | 6 | 0 | 0 / 0 | 2017-07-12 R, 2017-11-18 TM, 2017-11-18 TT, 2018-07-18 R, 2018-11-24 TM, 2019-07-06 TT |
| `#Deadlock` | 2 | 0 | 0 / 0 | 2017-11-18 TM, 2017-11-18 TT |
| `#VoF` | 33 | 21 | 23 / 0 | 2017-07-01 TM, 2017-07-12 R, 2017-11-18 TM, 2017-11-18 TT, 2018-07-07 TM, 2018-07-07 TT, 2018-07-18 R, 2018-11-24 TM, 2018-11-24 TT, 2019-07-06 TM, 2019-07-06 TT, 2019-07-17 R, 2022-07-02 TM, 2022-07-02 TT, 2022-07-21 R, 2022-11-19 TM, 2022-11-19 TT, 2023-07-08 TM, 2023-07-08 TT, 2023-08-01 R, 2023-11-25 TM, 2023-11-25 TT, 2023-12-12 R, 2023-12-19 R2, 2024-07-06 TM, 2024-07-30 R, 2024-11-23 TM, 2024-12-10 R, 2025-07-05 TM, 2025-07-05 TT, 2025-07-15 R, 2025-11-15 TT, 2025-12-09 R |
| `#MultipleChoice` | 4 | 4 | 24 / 0 | 2025-11-15 TM, 2025-11-15 TT, 2025-12-09 R, 2026-07-14 R |
| `#RespuestaCorta` | 2 | 2 | 4 / 0 | 2026-06-27 TM, 2026-06-27 TT |
| `#CuadroComparativo` | 23 | 18 | 18 / 0 | 2017-07-01 TT, 2017-11-18 TM, 2017-11-18 TT, 2019-07-06 TT, 2019-07-17 R, 2022-11-19 TM, 2022-11-19 TT, 2022-12-13 R, 2023-07-08 TM, 2023-07-08 TT, 2023-08-01 R, 2023-11-25 TT, 2023-12-19 R2, 2024-07-06 TM, 2024-07-06 TT, 2024-07-30 R, 2024-11-23 TM, 2024-11-23 TT, 2024-12-10 R, 2025-07-15 R, 2025-11-15 TT, 2026-06-27 TM, 2026-06-27 TT |
| `#Diseno` | 6 | 5 | 3 / 2 | 2018-11-24 TM, 2022-07-02 TM, 2022-07-02 TT, 2024-07-06 TT, 2024-11-23 TT, 2026-06-27 TM |
| `#Integrador` | 21 | 21 | 0 / 21 | 2022-07-02 TM, 2022-07-02 TT, 2022-11-19 TM, 2022-11-19 TT, 2022-12-13 R, 2023-07-08 TM, 2023-07-08 TT, 2023-08-01 R, 2023-11-25 TM, 2023-11-25 TT, 2023-12-12 R, 2023-12-19 R2, 2024-07-06 TM, 2024-07-06 TT, 2024-07-30 R, 2024-11-23 TM, 2024-12-10 R, 2025-07-05 TM, 2025-07-15 R, 2025-11-15 TM, 2025-11-15 TT |

## Problemas reciclados

**Práctica (el mismo ejercicio, casi textual):**

- **Segmentación paginada de 16 bits, PID1/PID2, «¿a qué DL corresponden las DF 5111h, B333h, 8111h y 7444h?» + cargar otra copia del programa:** 2018-07-07 TM P3 ≈ **2026-07-14 R P5**. Variantes con otros marcos: 2022-11-19 TM P3, 2024-07-30 R P2.
- **Clock modificado global con 4 procesos y bits UMP (lecturas P2-7800, P1-18010, P4-83045, puntero en el frame 5):** 2018-07-07 TT P3 ≈ **2026-07-14 R P4**.
- **Segmentación pura de 64 KiB con las tablas de Proceso 1 y Proceso 2 (DF 12538, 53152, 65535 y nuevo segmento con Best Fit):** 2022-12-13 R P3 ≈ 2025-07-05 TM P3 ≈ 2025-11-15 TM P4.
- **Reconstruir la tabla de segmentos a partir de pistas (última DL válida, segmentos contiguos, uno al final):** 2023-07-08 TM P3 ≈ 2026-06-27 TM P4.
- **Paginación jerárquica con TLB con columna de proceso (A1012222h, 030110A1h, 03030000h):** 2018-11-24 TT P3 ≈ 2022-07-21 R P2 ≈ 2024-07-06 TT P2.
- **Segmentación paginada con MV de 64 KiB, P1/P2 con 5 tablas (3111h, 5333h, A444h, 4111h):** 2019-07-06 TT P3 (Clock) ≈ 2022-12-13 R P2 (LRU).
- **FAT16 en un disco de 4 GiB (cluster mínimo, leer 70 KiB, proponer UFS):** 2017-07-01 TT P2 ≈ 2022-12-13 R P1.
- **EXT2 con 12 PD + IS + ID + IT: tamaño de bloque ideal para archivos de 16 GiB:** 2019-07-06 TT P2 ≈ 2022-11-19 TM P1.
- **Guardar un archivo de 1 MiB en FAT32 desde paginación simple: accesos a memoria y a disco:** 2024-07-30 R P3 ≈ 2025-11-15 TM P5.
- **Locks con RR y 4 procesos sobre un archivo:** 2025-07-05 TT P3 (obligatorios) ≈ 2025-12-09 R P5 (sugeridos).
- **Listado `/home` con alumnos/docente y parcial.txt (permisos + links):** 2017-07-12 R P2 ≈ 2026-06-27 TM T2.
- **Hard link + soft link sobre un archivo: graficar entradas e inodos y qué pasa al borrar:** 2019-07-17 R T2, 2023-07-08 TT T4, 2023-08-01 R T2, 2024-11-23 TM T4, 2025-07-05 TM T2, 2026-06-27 TT P2, 2026-07-14 R T3.

**Teoría (la misma pregunta en varias fechas):**

- **CPU 13 % / disco 97 %, CPU 87 % / disco 3 %, CPU 13 % / disco 3 %:** 2017-11-18 TT P2 ≈ 2026-06-27 TM T3 (variante: 2018-11-24 TT T3).
- **¿Puede haber thrashing sin memoria virtual? ¿Y con sustitución local?:** 2022-07-02 TM T1 = 2023-12-19 R2 T1.
- **V/F «el bit de modificado solo es necesario con clock modificado»:** 2022-11-19 TM, 2023-12-19 R2, 2024-07-30 R, 2024-11-23 TM.
- **V/F «hardlink a un archivo de otro FS si también es UFS»:** 2019-07-06 TM, 2022-11-19 TM, 2023-07-08 TM, 2023-12-19 R2, 2024-07-06 TM, 2025-11-15 TT.
- **V/F «la MV requiere traducir en ejecución» + «en paginación jerárquica la TLB reduce los page faults»:** 2022-07-02 TT T3 = 2023-12-12 R T1.
- **Páginas más grandes: fragmentación interna, tamaño de tablas y TLB:** 2018-11-24 TT T1, 2022-11-19 TM T1 = 2023-11-25 TM T1.
- **Tablas de archivos abiertos (qué se escribe al abrir, dos procesos con el mismo archivo, open/close):** 2022-07-21 R T4 = 2022-11-19 TM T4; 2023-07-08 TT T3; 2023-12-12 R T3; 2024-11-23 TM T3; 2025-07-05 TT T3; 2025-11-15 TM D1.
- **Locks sugeridos vs obligatorios:** 2022-12-13 R T3 = 2023-12-19 R2 T4.
- **Estrategias de gestión de bloques libres / reconstruir el bitmap:** 2022-07-02 TT T4, 2022-11-19 TT T4 = 2024-07-30 R T5, 2025-07-15 R T2.
- **Combinaciones de asignación y sustitución (fija + global no es posible):** 2017-11-18 TM T4, 2018-07-07 TM T1, 2025-07-05 TM T3, 2025-11-15 TM SC4.
- **Qué ocurre en un page fault, paso a paso:** 2022-11-19 TT T3, 2025-11-15 TT D2, 2026-06-27 TT T4.
- **TLB y localidad temporal:** 2025-07-05 TM T1 ≈ 2026-07-14 R T5.
- **Tabla de un nivel vs multinivel vs invertida:** 2017-11-18 TT T1 ≈ 2026-06-27 TT T3; paginación jerárquica (qué resuelve, desventaja): 2023-07-08 TT T2 ≈ 2026-07-14 R T4.
- **Cuadros comparativos de particiones fijas / dinámicas / buddy / segmentación:** 2019-07-17 R T1, 2024-11-23 TM T1, 2024-11-23 TT T2, 2025-07-15 R T1, 2025-11-15 TT D1; segmentación pura vs paginada: 2023-07-08 TT T1, 2023-08-01 R T1, 2023-12-19 R2 T2.
- **Comparar contigua / enlazada / indexada:** 2022-11-19 TM T5, 2023-11-25 TT T3, 2024-12-10 R T1, 2025-07-05 TT T5.
- **Permisos unix vs ACL / matriz:** 2022-12-13 R T2, 2023-07-08 TM T1, 2023-12-12 R T4, 2024-07-06 TM T3, 2025-07-05 TT T4.
- **Mover un archivo de ext2 a FAT (qué se pierde):** 2022-07-02 TM T2, 2023-07-08 TM T1, 2023-11-25 TT T1.

## Equivalencias

No hay exámenes duplicados: los 41 archivos son exámenes distintos (TM y TT de una misma
fecha tienen consignas diferentes).

## Fuera de dataset

Ningún archivo quedó afuera. Los ítems de **planificación de disco, RAID, E/S y deadlock** de
2017–2019 están indexados con sus tags de «fuera de temario actual», para que no entren en las
frecuencias.

---

_Índice generado el 2026-11-16 a partir de 41 PDFs con capa de texto (2017-07-01 → 2026-07-14)
y renombrados a `AAAA-MM-DD_<Parcial-TM|Parcial-TT|Recuperatorio|Recuperatorio2>.pdf`; las
resoluciones de cátedra están en `resueltos/`. Las tablas que en el PDF son imágenes quedaron
marcadas `[tabla en imagen, ver PDF]`._
