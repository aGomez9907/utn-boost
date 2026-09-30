# Estrategia Primer Parcial — Sistemas Operativos

> **Examen:** sábado **2026-10-03** · hoy miércoles 2026-09-30 → quedan **2 días plenos**
> (jueves y viernes) más lo que quede de hoy y la mañana del sábado.
> **Punto de partida declarado:** ninguno (materia recién dada de alta). La clase de repaso del
> 30/9 que figura en el calendario público de la cátedra **no se dio** (confirmado el 2026-09-30).
> **Fuentes analizadas:** `examenes/INDICE.md` — **39 primeros parciales** (2017-05-13 →
> 2026-07-04). Los porcentajes se calculan sobre los **29 exámenes desde 2022**, que son los
> del temario actual (en 2017 el 1P incluía filesystem y el formato era otro). Apuntes
> `apuntes/md/`: **ninguno**. Material de estudio: teoría de cátedra en `../fuentes/`
> (unidades 1–6 + 4 cuadros comparativos) y **39 resoluciones de cátedra** en
> `examenes/resueltos/`.

---

## 0. Cómo leer este documento

1. **Estructura del examen** (y cómo cambió en 2026).
2. **Patrón real**: qué tema cae en cuántos de los 29 exámenes, y los ejercicios reciclados.
3. **Contraste con tu material**: no hay apuntes; qué usar en su lugar.
4. **Plan de 2 días y medio.**
5. **Banco de problemas tipo** con fechas exactas (y los 2 exámenes reservados a ciegas).
6. **Checklist teórico.**

**Diagnóstico en una línea:** el parcial es **muy predecible** — la práctica son siempre
tres familias (**GANTT con hilos**, **sincronizar con semáforos** y **deadlock**) y la
teoría rota sobre un menú corto con prevención/evasión de deadlock como pregunta más segura;
la brecha es que **no tenés apuntes ni práctica registrada**, así que el tiempo va
**entero a resolver ejercicios reales con la resolución de cátedra al lado**, no a leer las
unidades de punta a punta.

---

## 1. Estructura del examen

| Período | Teoría | Práctica | Aprobación |
|---|---|---|---|
| 2022 → 1C2025 (22 exámenes) | 5 preguntas justificadas (varias V/F A/B) | **3 ejercicios** | 3 preguntas + 1,5 ejercicios |
| 2C2025 (3 exámenes) | 7–8 multiple choice + 3 a desarrollar | **5 ejercicios** | — |
| **1C2026 (4 exámenes) — el vigente** | **Parte 1** sin justificar: 4 respuestas cortas + 4 multiple choice · **Parte 2**: 3 a desarrollar | **Parte 1** sin justificar: 2 ejercicios · **Parte 2**: 3 a desarrollar | **3 puntos teóricos + 3 prácticos** |

**Lo que implica el formato 2026:** la parte 1 (respuestas cortas, multiple choice, dos
ejercicios «sin justificar») premia **tener los conceptos al toque**, no desarrollar; la
parte 2 son 3 teóricas + 3 ejercicios largos. Con **3 + 3 bien resueltos aprobás**: no hace
falta hacer todo.

### Qué cae en cada posición

| Posición | Qué cae casi siempre (22 exámenes de formato clásico, 2022 → 1C2025) |
|---|---|
| **T1** | Arquitectura: **modos de ejecución** (18/22), interrupciones (14/22), syscalls (12/22). |
| **T2** | **Hilos** (13/22): ULT vs KLT, procesos vs hilos para un escenario. |
| **T3** | Planificación: algoritmos (9/22), estados y starvation (6/22), colas multinivel. |
| **T4** | Sincronización, casi siempre como **V/F** (21/22): condición de carrera, sección crítica, espera activa vs bloqueo. |
| **T5** | **Deadlock**: prevención (11/22), detección (11/22), evasión (10/22). |
| **P1** | **GANTT con ULTs/KLTs** (14/22), casi siempre con **jacketing** (11/22). |
| **P2** | **Sincronizar pseudocódigo con semáforos** (19/22), en general un productor/consumidor «de la vida real». |
| **P3** | **Deadlock**: banquero/evasión (7), detección (5), o un pseudocódigo que se traba mostrado con GANTT (5). |

En 2C2025 y 2026 el orden se desordena, pero **los mismos cinco bloques siguen entrando en
todos los exámenes**.

---

## 2. Patrón real: frecuencia por tema (29 exámenes desde 2022)

### Por bloque

| Bloque | Exámenes con **teoría** del bloque | Exámenes con **práctica** del bloque |
|---|---|---|
| Arquitectura (interrupciones, modos, syscalls) | **29/29** | 2/29 |
| Procesos e hilos | 28/29 | 23/29 |
| Planificación | 27/29 | **29/29** |
| Sincronización | 28/29 | **29/29** |
| Deadlock | **29/29** | 28/29 |

### Por tema

| # | Tema | Aparece en X de 29 | % | Prioridad |
|---|---|---|---|---|
| 1 | **Sincronizar pseudocódigo con semáforos** (práctica) | 28 | 97 % | 🔴 MÁXIMA |
| 2 | **Hilos (ULT / KLT)** | 27 | 93 % | 🔴 MÁXIMA |
| 3 | **Evasión de deadlock** (banquero, peticiones máximas) | 25 | 86 % | 🔴 MÁXIMA |
| 4 | **Armar un GANTT** (práctica) | 23 | 79 % | 🟠 ALTA |
| 5 | Interrupciones | 22 | 76 % | 🟠 ALTA |
| 6 | Modos de ejecución (instrucciones privilegiadas, cambios de modo) | 21 | 72 % | 🟠 ALTA |
| 7 | **Prevención de deadlock** | 21 | 72 % | 🟠 ALTA |
| 8 | Detección y recupero de deadlock | 19 | 66 % | 🟠 ALTA |
| 9 | **Jacketing** | 19 | 66 % | 🟠 ALTA |
| 10 | Productor/consumidor (práctica) | 19 | 66 % | 🟠 ALTA |
| 11 | Algoritmos de planificación (teoría: comparar, elegir) | 18 | 62 % | 🟠 ALTA |
| 12 | Semáforos (teoría) | 17 | 59 % | 🟠 ALTA |
| 13 | Syscalls y wrappers | 17 | 59 % | 🟠 ALTA |
| 14 | Condición de carrera | 17 | 59 % | 🟠 ALTA |
| 15 | Espera activa vs bloqueo (test-and-set, Peterson, deshabilitar interrupciones) | 16 | 55 % | 🟠 ALTA |
| 16 | Deadlock en pseudocódigo (encontrarlo / mostrarlo con GANTT) | 15 | 52 % | 🟠 ALTA |
| 17 | Starvation | 15 | 52 % | 🟠 ALTA |
| 18 | Estados del proceso y transiciones | 14 | 48 % | 🟡 MEDIA |
| 19 | Sección crítica (requisitos, Bernstein) | 13 | 45 % | 🟡 MEDIA |
| 20 | **GANTT inverso** (deducir algoritmos o errores de un GANTT dado) | 12 | 41 % | 🟡 MEDIA |
| 21 | Planificadores (largo/mediano/corto, grado de multiprogramación) | 12 | 41 % | 🟡 MEDIA |
| 22 | Cambio de contexto vs cambio de proceso | 11 | 38 % | 🟡 MEDIA |
| 23 | Secuencias de impresión con semáforos («MACARENA», «CASA»…) | 11 | 38 % | 🟡 MEDIA |
| 24 | Imagen del proceso (stack, heap, datos) | 10 | 34 % | 🟡 MEDIA |
| 25 | Con vs sin desalojo | 10 | 34 % | 🟡 MEDIA |
| 26 | Encontrar errores / inicializar semáforos de una solución dada | 9 | 31 % | 🟡 MEDIA |
| 27 | Grafo de asignación de recursos | 9 | 31 % | 🟡 MEDIA |
| 28 | Estimación de ráfagas (SJF/SRT con α) | 8 | 28 % | 🟡 MEDIA |
| 29 | Condiciones necesarias de deadlock | 8 | 28 % | 🟡 MEDIA |
| 30 | Procesos vs hilos para un escenario (diseño) | 8 | 28 % | 🟡 MEDIA |
| 31 | Banquero con matrices (estado seguro, conceder peticiones) | 7 | 24 % | ⚪ BAJA (y en baja: ver abajo) |
| 32 | Colas multinivel | 5 | 17 % | ⚪ BAJA |
| 33 | Livelock · multiprocesador · inversión de prioridades | 4 c/u | 14 % | ⚪ BAJA |
| 34 | Arquitectura monolítica vs microkernel | 3 | 10 % | ⚪ BAJA |
| 35 | Métricas (NTT, espera promedio) · E/S (DMA) | 1–2 | 3–7 % | ⚪ BAJA |

### Lectura del patrón

- **Núcleo duro de la práctica:** **GANTT con hilos + sincronización con semáforos +
  deadlock**. Entre las tres cubren los ejercicios de los 29 exámenes.
- **Tema rey:** **sincronizar con semáforos** (28 de 29). Si hay un ejercicio que no podés
  dejar, es ése. En los últimos años viene casi siempre como **productor/consumidor con un
  buffer acotado + avisos a un id puntual** (vector de semáforos `sem[id]`) o como
  **secuencia de impresión**.
- **Cambio de tendencia (2024 → 2026, 16 exámenes):** el **banquero con matrices
  desapareció** (0 de 16, contra 7 de 13 en 2022–2023). El deadlock práctico ahora viene
  como **pseudocódigo con semáforos que se traba**, mostrado con **GANTT** o **grafo de
  asignación** (12 de 16). Crecieron también el **GANTT inverso** (8 de 16) y los ejercicios
  de **inicializar semáforos o encontrar errores** (8 de 16), que en 2026 son la «parte 1
  sin justificar». **Jacketing** aparece en 10 de 16.
- **Comodines de la teoría:** arquitectura (T1), hilos (T2) y planificación (T3) rotan
  preguntas distintas; deadlock (T5) y sincronización (T4) repiten mucho.

### Ejercicios RECICLADOS — oro puro para practicar

**Práctica**
- **GANTT de KA/KB/KC con ULTs** (deducir el algoritmo del SO y de cada biblioteca, y si
  hay jacketing): `2025-05-24 TM P1` ≡ `2026-05-16 TM P2` ≡ `2026-05-16 TT P2`. **Cayó en los
  dos turnos del último parcial.** Si lo entendés, tenés un ejercicio de la parte 1 casi
  asegurado.
- **Tres procesos con recursos A, B, C** («¿por qué el SO bloquea a P1 si B y C están
  libres?» → evasión): `2024-10-05 TM P3` ≡ `2026-05-16 TM P5` (textual).
- **A/B/C con `valorGenerado`, `mutexAcum`, `acum`** (inicializar, deadlock, condición de
  carrera): `2025-06-14 R1 TM P3` ≈ `2026-05-16 TM P1`.
- **Deadlock por orden de pedido A→B vs B→A mostrado con GANTT:** `2024-05-18 TM P3` ≈
  `2025-05-24 TM P3`.
- **Secuencias de impresión:** `2018-05-19 TM P1` (ALABAR), `2023-12-19 R2 P3` (Sabalero),
  `2024-05-18 TT P3` (CASA), `2025-10-04 TM P3` (MACARENA), `2026-05-16 TT P4` (Málaga) — y
  la melodía de saxos `2018-05-19 TT P2` ≡ `2026-07-04 R1 TT P4` (textual).

**Teoría**
- **Prevención (y vs. evasión, en overhead y flexibilidad):** en 21 de 29. Tenerla
  escrita de memoria.
- **«Interrupción ⇒ al menos un cambio de modo» / «syscall ⇒ sólo dos cambios de modo»
  (V/F):** `2022-05-21 TM T1` ≈ `2023-12-19 R2 T1` ≡ `2024-07-23 R1 T1`.
- **Syscall en curso + interrupción** (V/F): `2017-10-07 TM T2A` ≡ `2025-06-14 R1 TM T1A`.
- **Forma correcta/incorrecta de operar sobre el HW:** `2019-05-11 TM T3` ≡ `2025-05-24 TM T1`.
- **Semáforos como buena solución + atomicidad de wait/signal:** `2017-10-07 TM T4` ≈
  `2025-05-24 TM T3` ≈ `2026-05-16 TM D2`.
- **Servidor multiprocesador: combinación de procesos e hilos:** `2023-10-07 TM T2` ≈
  `2024-05-18 TM T2` ≈ `2026-05-16 TM D1`.

---

## 3. Contraste con tu material

### 3.1 🔴 Brechas críticas

**No hay apuntes** (`apuntes/md/` vacía), así que técnicamente **todos** los temas 🔴/🟠
son brecha. Con 2 días **no conviene generar apuntes**: el material de cátedra ya está y
las resoluciones de cátedra de cada examen son mejores que cualquier apunte para la
práctica. Lo que sí es brecha real:

| Brecha | Costo | Cómo cerrarla antes del sábado |
|---|---|---|
| **Práctica de sincronización** (tema rey, 28/29) | ~1 ejercicio largo + 1 de la parte 1 | 4 ejercicios reales resueltos **sin mirar** y corregidos con `resueltos/` (§5, S1–S3). |
| **GANTT con ULTs/KLTs + jacketing** (79 % + 66 %) | ~1 ejercicio largo + 1 de la parte 1 | Aprender las reglas de jacketing y wrappers con `unidad-3` y `cuadro-procesos-e-hilos`; 3 GANTT reales (§5, G1–G3). |
| **Deadlock en pseudocódigo** (la forma nueva del P3) | ~1 ejercicio | 3 ejercicios reales (§5, D1–D3). |
| **Teoría en respuestas cortas** (parte 1 de 2026) | 2 puntos teóricos | Los 4 cuadros comparativos + checklist §6, en papel. |

### 3.2 🟡 Sobrecarga innecesaria

| Material | Frecuencia | Recomendación |
|---|---|---|
| Banquero con matrices (dentro de `unidad-6-deadlock`) | 7/29, **0 de 16 desde 2024** | Saber qué es estado seguro y qué hace el algoritmo (sale en respuestas cortas y multiple choice); **no** practicar matrices largas. |
| Colas multinivel en detalle | 5/29 | Sólo el concepto y un diseño (lo piden como pregunta de diseño). |
| Métricas (NTT, espera promedio), DMA, monolítico vs microkernel | 1–3/29 | Una lectura de 5 minutos. |
| Filesystem | 0/29 desde 2022 | Es del 2P. Saltear. |

**Traducción práctica:** las horas que no van al banquero ni a colas multinivel van a
**sincronización** y a **GANTT con hilos**.

### 3.3 Mapa tema → material → frecuencia → qué hacer

| Tema | Material | Frecuencia | Qué hacer |
|---|---|---|---|
| Sincronizar con semáforos | `unidad-5-sincronizacion` + `cuadro-soluciones-de-sincro` + `resueltos/` | 97 % | **Dominar** (práctica). |
| Hilos, ULT/KLT, jacketing | `unidad-3-procesos-e-hilos` + `cuadro-procesos-e-hilos` | 93 % / 66 % | **Dominar** (teoría y GANTT). |
| Evasión y prevención de deadlock | `unidad-6-deadlock` + `cuadro-tratamiento-de-deadlock` | 86 % / 72 % | **Dominar** la comparación (overhead, flexibilidad, uso de recursos). |
| Armar GANTT (RR, VRR, SJF/SRT, HRRN, FIFO) | `unidad-4-planificacion` + `cuadro-algoritmos-de-planificacion` | 79 % | **Dominar** (práctica). |
| Interrupciones, modos, syscalls, cambios de contexto | `unidades-1-y-2-intro-arquitectura` | 59–76 % | Saber explicarlo y los V/F reciclados. |
| Detección y recupero, grafo de asignación | `unidad-6-deadlock` | 66 % / 31 % | Saber medidas de recupero y leer/dibujar un grafo. |
| Condición de carrera, sección crítica, espera activa | `unidad-5-sincronizacion` | 45–59 % | Ejemplo en pseudocódigo + requisitos + cuándo conviene espera activa. |
| Estados y planificadores | `unidad-3` / `unidad-4` | 41–48 % | Diagrama de 7 estados y quién decide cada transición. |
| GANTT inverso | `unidad-4` + resoluciones | 41 % | 1–2 ejercicios (el reciclado KA/KB/KC). |
| Estimación con α | `unidad-4` | 28 % | Fórmula y un ejemplo. |
| Banquero con matrices | `unidad-6` | 24 %, en baja | Mínimo. |

---

## 4. Plan de 2 días y medio (plan **inicial**)

> Este es el plan inicial, foto del 2026-09-30. El plan vivo lo recalcula `/plan` en
> `plan.md` según lo que registres.

| Día | Foco | Entregable del día |
|---|---|---|
| **Mié 2026-09-30** (hoy) | 🔴 **Deadlock completo: teoría + primeros ejercicios** | `unidad-6-deadlock` + `cuadro-tratamiento-de-deadlock`; checklist §6 ítems 1–3 escritos de memoria; D1 `2024-10-05 TM P3` (reciclado) y D3 `2025-10-04 TM P5` (grafo) resueltos y corregidos. |
| **Jue 2026-10-01** | 🔴 **GANTT con hilos** + 🔴 **sincronización** | G1 `2025-05-24 TM P1` (KA/KB/KC) y G2 `2024-05-18 TM P1` resueltos y corregidos; S1 `2025-10-04 TM P4` y S2 `2024-10-05 TM P2` sincronizados y corregidos; S3 `2025-10-04 TM P3` (MACARENA). Teoría: arquitectura e hilos (checklist §6, 4–10). |
| **Vie 2026-10-02** | 🔴 **Deadlock práctico** + **simulacro** | D2 `2025-05-24 TM P3`; E1 `2025-12-02 R1 P4` (errores). **Simulacro a ciegas:** `2026-07-04_Recuperatorio-TT` completo, con reloj, corregido con su resolución. Teoría: sincronización y planificación (checklist §6, 11–18). |
| **Sáb 2026-10-03** (mañana) | Repaso liviano, **nada nuevo** | Los 4 cuadros comparativos + checklist §6 tachando lo que sale de memoria. Parcial a las 14:00. |

---

## 5. Banco de «problemas tipo»

Cada ejercicio tiene su resolución de cátedra en `examenes/resueltos/<mismo nombre>_resolucion.pdf`.

### 🔴 GANTT con hilos (P1)

| # | Tipo | Practicar con |
|---|---|---|
| G1 | **GANTT inverso KA/KB/KC** (reciclado) | `2025-05-24 TM P1` (después mirá cómo lo retocaron en `2026-05-16 TM P2`) |
| G2 | VRR + bibliotecas FIFO con wrappers, una con jacketing | `2024-05-18 TM P1`, `2023-10-07 TM P1` |
| G3 | VRR + dos procesos con bibliotecas distintas (FIFO / SJF con desalojo + jacketing) | `2025-10-04 TM P2` |
| G4 | RR + biblioteca SJF con desalojo, cambio con jacketing | `2024-05-18 TT P1`, `2022-10-15 TT P1` |
| G5 | Estimación con α (SRT) | `2025-06-14 R1 TM P1`, `2024-10-05 TM P1` |
| G6 | Multiprocesador | `2025-10-04 TT P2` |

### 🔴 Sincronización con semáforos (P2)

| # | Tipo | Practicar con |
|---|---|---|
| S1 | Productor/consumidor con buffer acotado + aviso a un id (`sem[id]`) | `2025-10-04 TM P4` (cafetería), `2024-10-05 TM P2` (iPhone), `2025-12-02 R1 P3` (maratón) |
| S2 | Buffer acotado + turnos alternados | `2025-05-24 TM P2` (Luciano 3 / Leonardo 1), `2022-05-21 TT P2` (arbitradores) |
| S3 | Secuencia de impresión | `2025-10-04 TM P3` (MACARENA), `2024-05-18 TT P3` (CASA), `2026-05-16 TT P4` (Málaga) |
| S4 | Inicializar / completar semáforos (parte 1 de 2026) | `2025-10-04 TT P3`, `2026-05-16 TT P1`, `2026-05-16 TM P1` |
| E1 | Encontrar errores de sincronización | `2025-12-02 R1 P4` (red social «Z») |

### 🔴 Deadlock (P3)

| # | Tipo | Practicar con |
|---|---|---|
| D1 | Tres procesos con A, B, C y evasión (reciclado) | `2024-10-05 TM P3` ≡ `2026-05-16 TM P5` |
| D2 | Pseudocódigo con semáforos + prioridades → GANTT y grafo | `2025-05-24 TM P3`, `2024-05-18 TM P3` |
| D3 | Grafo de asignación desde el estado de los semáforos | `2025-10-04 TM P5` |
| D4 | Prevenir un deadlock reordenando pedidos | `2025-12-02 R1 P5`, `2024-05-18 TT P3` |
| D5 | Detección con matrices (por si vuelve) | `2023-10-07 TM P3` |

### 🟡 Si sobra tiempo

Inversión de prioridades `2026-05-16 TT P5`; colas multinivel `2026-05-16 TM P3`; banquero
`2023-12-05 R1 P3`.

### 🙈 Reservados a ciegas — dejalos sin mirar

- **`2026-07-04_Recuperatorio-TT.pdf`** → simulacro del viernes (formato 2026 completo).
- **`2026-07-04_Recuperatorio-TM.pdf`** → segundo simulacro si llegás, o para después del
  parcial si hay recuperatorio.

`/simulacro` no debe usar ningún ítem de estos dos exámenes.

---

## 6. Checklist teórico — tenés que poder ESCRIBIRLO, no solo reconocerlo

_(sin apuntes: la fuente de cada ítem es la unidad de cátedra indicada)_

**Deadlock** — _`unidad-6-deadlock`, `cuadro-tratamiento-de-deadlock`_
- [ ] 1. Las **cuatro condiciones** (mutua exclusión, retención y espera, sin desalojo, espera circular) y cómo **prevenir** atacando cada una, con un ejemplo.
- [ ] 2. **Prevención vs evasión vs detección** en posibilidad de deadlock, overhead, flexibilidad de pedidos y uso de recursos (el cuadro).
- [ ] 3. Qué es **estado seguro** y qué hace el banquero; medidas al detectar un deadlock (matar procesos, expropiar) con ventaja/desventaja; **livelock vs deadlock**.

**Arquitectura** — _`unidades-1-y-2-intro-arquitectura`_
- [ ] 4. Ciclo de instrucción y **cuándo se atienden las interrupciones** (al terminar la instrucción en curso); enmascarables vs no enmascarables; sincrónicas (excepciones) vs asincrónicas.
- [ ] 5. **Modos de ejecución**: qué pasa si un proceso de usuario ejecuta una instrucción privilegiada; forma correcta de operar sobre el HW (syscall).
- [ ] 6. **Cambio de modo vs cambio de contexto vs cambio de proceso**: cuántos cambios de modo implica una syscall, una interrupción, un cambio de proceso.
- [ ] 7. **Syscall vs wrapper** (portabilidad, cambios de modo).

**Procesos e hilos** — _`unidad-3-procesos-e-hilos`, `cuadro-procesos-e-hilos`_
- [ ] 8. **ULT vs KLT**: paralelismo, overhead, bloqueo de todo el proceso ante una syscall; qué es **jacketing** y qué resuelve.
- [ ] 9. Qué comparten los hilos (código, datos, heap, archivos) y qué no (stack, registros, TCB); imagen del proceso con un pseudocódigo.
- [ ] 10. **Procesos vs hilos para un escenario** (tolerancia a fallas, paralelismo, algoritmo propio).

**Planificación** — _`unidad-4-planificacion`, `cuadro-algoritmos-de-planificacion`_
- [ ] 11. Diagrama de 7 estados y **qué planificador** decide cada transición; grado de multiprogramación.
- [ ] 12. FIFO, SJF/SRT, HRRN, RR, VRR, prioridades: overhead, monopolización, starvation y a quién favorece (el cuadro).
- [ ] 13. Con vs sin desalojo: eventos que disparan la re-planificación en cada caso.

**Sincronización** — _`unidad-5-sincronizacion`, `cuadro-soluciones-de-sincro`_
- [ ] 14. **Condición de carrera** con ejemplo en pseudocódigo (y por qué es difícil detectarla); condiciones de Bernstein.
- [ ] 15. Requisitos de una buena solución (mutua exclusión, progreso, espera limitada, velocidad) y **cómo los cumplen los semáforos**; por qué wait/signal necesitan al SO y cómo se hacen atómicas.
- [ ] 16. Pseudocódigo de **wait/signal bloqueantes** (estructura con valor + cola); qué significa un valor negativo.
- [ ] 17. **Espera activa vs bloqueo**: cuándo conviene cada una (sección crítica corta + multiprocesador); test-and-set, Peterson, deshabilitar interrupciones.
- [ ] 18. **Inversión de prioridades**: qué es y cómo se soluciona (herencia de prioridades).

---

## Anexo A — Equivalencias entre exámenes

- **`2023-12-19_Recuperatorio2`** reúne ítems textuales de `2022-10-15` (TM T5, TT T3A) y
  `2023-10-07` (TM P3). Cuenta como examen (se tomó), pero practicarlo aparte suma poco.
- Reciclados completos entre exámenes: ver §2 y la sección de reciclados del `INDICE.md`.

## Anexo B — Lo que no cuenta

- **2017–2019 (10 exámenes):** quedan en el índice como banco extra, pero fuera de los
  porcentajes (formato viejo; en 2017 el 1P incluía **filesystem**, que hoy es del 2P).
- **Resoluciones** (`examenes/resueltos/`): material de corrección, no exámenes.

---

_Generado el 2026-09-30 a partir de `examenes/INDICE.md` (39 exámenes, porcentajes sobre
los 29 desde 2022) y `apuntes/md/` (vacía). Material de estudio: `../fuentes/` y
`examenes/resueltos/`._
