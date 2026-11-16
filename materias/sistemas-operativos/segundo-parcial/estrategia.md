# Estrategia Segundo Parcial — Sistemas Operativos

> **Examen:** sábado **2026-11-21** · hoy lunes 2026-11-16 → quedan **5 días**, a **~2 h por
> día** (≈ 10 h en total).
> **Punto de partida declarado:** 1P aprobado con 7; para el 2P no hay práctica registrada.
> **Fuentes analizadas:** `examenes/INDICE.md` — **41 parciales con resolución** (2017 → 2026);
> las frecuencias se calculan sobre los **28 exámenes de 2022 en adelante**, que es el temario
> vigente. Apuntes `apuntes/md/`: **ninguno**. En `fuentes/` solo está la teoría de las
> unidades 1 a 6 (1P): **falta la teoría de memoria y file systems**.

---

## 0. Cómo leer este documento

1. Estructura del examen · 2. Frecuencia por tema · 3. Brechas · 4. Plan · 5. Banco de
problemas · 6. Checklist teórico.

**Diagnóstico en una línea:** la práctica del 2P son **cuatro recetas de cálculo** que se
repiten casi sin cambios (accesos a bloques en EXT2, tabla FAT, traza de reemplazo de páginas
y traducción de direcciones con segmentación); la brecha es que no hay nada practicado, así
que los 5 días van a una receta por día y el último a la teoría, que es muy repetitiva.

---

## 1. Estructura del examen (formato vigente, 1C2026)

| Bloque | Qué trae |
|---|---|
| **Teoría – parte 1** (sin justificar) | preguntas 1 y 2: 4 ítems cada una, de respuesta de una línea o single choice |
| **Teoría – parte 2** (desarrollar) | preguntas 3, 4 y 5 |
| **Práctica – parte 1** (sin justificar) | 1 o 2 ejercicios de 4 ítems (cálculos de FAT, EXT2 o tamaños de memoria) |
| **Práctica – parte 2** (desarrollar) | 3 ejercicios |

Son **5 puntos de teoría** (uno por pregunta) y **5 de práctica** (en los parciales de
2026-06-27 había 4 ejercicios y uno valía 2 puntos; en el recuperatorio, 5 ejercicios).

**Aprobación: 3 puntos teóricos + 3 puntos prácticos.** Hay que llegar al mínimo en los dos
bloques: no alcanza con hacer muy bien solo la práctica.

**Reparto típico de la práctica** (2025–2026): 1 de EXT2, 1 de FAT, 1 de memoria virtual
(traza o «¿qué algoritmo se usó?») y 1 de segmentación o segmentación paginada.

---

## 2. Frecuencia por tema (28 exámenes, 2022 → 2026)

### Práctica

| # | Tema | Exámenes | % | Prioridad |
|---|---|---|---|---|
| 1 | **EXT2: tamaños máximos + accesos a bloques** | 27/28 | 96 % | 🔴 |
| 2 | **FAT: seguir la cadena, tamaño de la tabla, máximo teórico y real** | 26/28 | 93 % | 🔴 |
| 3 | **Traza de reemplazo de páginas** (Clock modificado 14, LRU 12) | 22/28 | 79 % | 🔴 |
| 4 | **Traducir direcciones** (DL ↔ DF, reconstruir tablas) | 16/28 | 57 % | 🔴 |
| 5 | Segmentación paginada (traducir, compartir segmentos) | 11 ítems | — | 🟠 |
| 6 | Segmentación pura (tabla de segmentos, best fit, compactar) | 8 ítems | — | 🟠 |
| 7 | Tamaños de memoria (bits, tamaño máximo de proceso, fragmentación máxima) | 13/28 | 46 % | 🟠 |
| 8 | Paginación jerárquica con TLB (traducir paso a paso) | 7 ítems | — | 🟡 |
| 9 | Diseñar un inodo / elegir tamaño de bloque | 7 ítems | — | 🟡 |
| 10 | **«¿Qué algoritmo de sustitución se usó?»** | 4/28, pero 3 son de 2024-12 a 2026-06 | — | 🟠 (en alza) |
| 11 | Links y permisos en un listado de directorio | 5 ítems | — | 🟡 |
| 12 | Locks con procesos en RR | 2 (los dos de 2025) | — | ⚪ |
| 13 | Archivos mapeados + reemplazo (integradores largos) | 4 ítems | — | ⚪ |

**21 de 28 exámenes** traen al menos un ejercicio **integrador** (memoria + FS en el mismo
enunciado). No es un tema nuevo: son dos recetas encadenadas.

### Teoría

| # | Tema | Exámenes | Prioridad |
|---|---|---|---|
| 1 | **Links** (hard vs soft, qué se crea, qué pasa al borrar) | 22/28 | 🔴 |
| 2 | **Asignación de bloques** (contigua / enlazada / indexada, FAT vs enlazada) | 17/28 | 🔴 |
| 3 | **Thrashing** (qué es, cómo se detecta, cómo se soluciona) | 16/28 | 🔴 |
| 4 | **TLB y paginación jerárquica** | 17 y 13/28 | 🔴 |
| 5 | **Cuadros comparativos de esquemas de memoria** (particiones, segmentación, paginación) | 18/28 | 🔴 |
| 6 | Permisos (unix vs ACL vs matriz) | 14/28 | 🟠 |
| 7 | Tablas de archivos abiertos (open / close) | 13/28 | 🟠 |
| 8 | Page fault paso a paso | 13/28 | 🟠 |
| 9 | Asignación y sustitución de frames (fija/dinámica, local/global) | 10/28 | 🟠 |
| 10 | Bits de la tabla de páginas (presencia, uso, modificado) | 9/28 | 🟠 |
| 11 | Espacio libre (bitmap), FCB, locks, archivos mapeados | 5–7/28 cada uno | 🟡 |
| 12 | Tabla invertida, buddy system, compartir memoria, swap | ≤ 4/28 | ⚪ |

**Lectura del patrón:** 21 de 28 exámenes tienen V/F, y los V/F se reciclan mucho (ver
«Problemas reciclados» en el índice). La teoría de FS pesa tanto como la de memoria.

---

## 3. Brechas

| Brecha | Impacto | Qué hacer |
|---|---|---|
| **No hay teoría de memoria ni de FS en el repo** | no se pueden generar apuntes ni flashcards desde la fuente | Estudiar la teoría con las **resoluciones de la cátedra** (`examenes/resueltos/`) y con las diapositivas del aula general (carpeta «Profesora Ponzo»: Memoria Principal, Memoria Virtual, File System, EXT2 y FAT). Si tenés los PDFs de las unidades 7 a 9 de tu curso, pasámelos. |
| **Ningún ejercicio practicado** | las 4 recetas valen los 3 puntos prácticos | Una receta por día, con ejercicios de 2025–2026 primero. |
| **Poco tiempo (≈ 10 h)** | no entra todo | Se saltea: integradores largos con archivos mapeados, locks, diseño de inodos, tabla invertida. |

---

## 4. Plan de 5 días (inicial — el vivo es `plan.md`)

Ver [`plan.md`](plan.md).

---

## 5. Banco de problemas tipo

### Recetas (verificadas con la resolución de la cátedra de 2026-06-27 TM)

**EXT2**
- Punteros por bloque: `PxB = tamaño de bloque / tamaño de puntero`.
- Bloques de datos que alcanza cada puntero: directo 1 · IS `PxB` · ID `PxB²` · IT `PxB³`.
- Tamaño máximo de archivo = (suma de bloques alcanzables) × tamaño de bloque.
- Accesos para leer del byte A al B: bloque lógico inicial `A / bloque` y final `B / bloque`
  (parte entera); contás los **bloques de datos** del rango y sumás los **bloques de
  punteros** que hagan falta para llegar (1 por cada IS usado, +1 por el ID, etc.).

**FAT**
- Seguir el archivo: la entrada `n` de la tabla dice cuál es el bloque siguiente, hasta EOF.
- Tamaño de la tabla = cantidad de clusters × tamaño de entrada (FAT16: 2 bytes; FAT32: 4).
- Máximo teórico del FS = `2^bits × tamaño de cluster`. **Para FAT32 la cátedra usa 28
  bits** (en 2026-06-27 TM: 2²⁸ × 4 KiB = 1 TiB). El máximo real es el menor entre eso y la
  partición.

**Reemplazo de páginas**
- Página = `DL / tamaño de página` (o los bits altos, si viene en hexa); DF = frame + offset.
- Clock modificado: busca (U=0, M=0); si no hay, (U=0, M=1) poniendo U en 0 al pasar; repite.
- Se escribe a disco solo si la víctima tiene M=1; todo page fault lee de disco.
- Para «¿qué algoritmo se usó?»: identificás la víctima y probás FIFO (menor tiempo de
  carga), LRU (menor tiempo de última referencia), Clock (U=0) y Clock modificado (U=0, M=0).

**Segmentación**
- DL = número de segmento (bits altos) + offset; DF = base + offset, validando offset < límite.
- Para reconstruir la tabla: base = DF − offset; tamaño = última DL válida + 1.

### Qué practicar de cada tema

| Tema | Empezar por (formato actual) | Después |
|---|---|---|
| EXT2: tamaños y accesos | 2026-06-27 TM P2 · 2025-07-05 TM P1 | 2025-11-15 TM P2 · 2023-12-12 R P1 · 2025-11-15 TT P4 |
| FAT: cadena y tabla | 2026-06-27 TM P1 · 2024-07-06 TT P1 | 2023-11-25 TM P2 · 2025-12-09 R P4 · 2025-11-15 TT P3 · 2025-11-15 TM P3 |
| Clock modificado | 2025-11-15 TM P1 · 2026-06-27 TT P3 | 2025-07-05 TM P2 · 2023-12-19 R2 P2 |
| LRU | 2025-07-15 R P2 | 2023-12-19 R2 P2 · 2022-07-02 TM P2 |
| ¿Qué algoritmo se usó? | 2026-06-27 TM P3 | 2024-12-10 R P1 · 2025-11-15 TT P2 |
| Segmentación pura | 2026-06-27 TM P4 · 2025-11-15 TM P4 | 2025-07-05 TM P3 · 2025-11-15 TT P1 |
| Segmentación paginada | 2024-07-30 R P2 | 2022-11-19 TM P3 |
| Tamaños de memoria | 2023-11-25 TT P2 | 2024-07-06 TM P3 b |
| Links y permisos | 2026-06-27 TM T2 · 2026-06-27 TT P2 | 2024-07-30 R P1 |

### 🙈 Reservado a ciegas

- **2026-07-14 Recuperatorio completo** → simulacro del viernes 20/11. Es el examen más
  reciente y sus ejercicios 4 y 5 son reciclados de 2018 (los que la cátedra vuelve a tomar).
  No lo mires antes; `/simulacro` no debe usar sus ítems.

---

## 6. Checklist teórico — tenés que poder ESCRIBIRLO

**Memoria real**
- [ ] Qué fragmentación sufre cada esquema: particiones fijas (interna), dinámicas y segmentación (externa → compactar), paginación y segmentación paginada (interna).
- [ ] Particiones fijas vs dinámicas: multiprogramación, tamaño máximo de proceso, overhead.
- [ ] Segmentación pura vs paginada: formato de la DL, accesos a memoria, estructuras, fragmentación.
- [ ] First / best / worst fit y en qué esquemas hacen falta.
- [ ] Qué hace el hardware (MMU, TLB) y qué hace el SO en la traducción.
- [ ] TLB: qué guarda, cuándo se lee y se escribe, relación con la localidad temporal; **reduce el tiempo de traducción, no los page faults**.
- [ ] Paginación jerárquica: qué resuelve (memoria ocupada por las tablas), desventaja (más accesos) y cómo se mitiga (TLB).
- [ ] Páginas más grandes: más fragmentación interna, tablas más chicas, la TLB cubre más memoria.

**Memoria virtual**
- [ ] Page fault paso a paso: quién lo genera (el HW), quién lo atiende (el SO), estructuras y estados del proceso. Es una interrupción **sincrónica** (excepción).
- [ ] Bits de presencia, uso y modificado: quién los escribe y quién los lee. El de modificado hace falta **siempre** (para saber si hay que escribir la página a disco).
- [ ] Asignación fija/dinámica y sustitución local/global; **fija + global no es posible**.
- [ ] Thrashing: definición, cómo se detecta (CPU baja + disco de paginación alto), cómo se soluciona (bajar la multiprogramación; con sustitución local queda acotado a algunos procesos).
- [ ] Los tres casos CPU/disco: 13 %/97 % (thrashing), 87 %/3 % (bien, cerca del límite), 13 %/3 % (se puede aumentar la multiprogramación).

**File systems**
- [ ] Hard link (misma entrada de inodo, suma al contador, **no cruza volúmenes**) vs soft link (inodo nuevo con el path, sí cruza volúmenes, queda roto si se borra el original).
- [ ] Cuándo se libera un inodo: cuando el contador de hard links llega a 0.
- [ ] Contigua / enlazada / indexada: fragmentación, crecimiento, acceso directo, recuperación ante un bloque dañado. Ventaja de FAT sobre la enlazada pura (acceso directo más eficiente).
- [ ] FAT: la metadata va en la **entrada de directorio** (no hay FCB aparte → no hay hard links). EXT2: la metadata va en el **inodo**; la entrada de directorio tiene nombre y número de inodo.
- [ ] Permisos unix vs ACL vs matriz de accesos: espacio y granularidad. Qué se pierde al copiar de EXT2 a FAT.
- [ ] Tablas de archivos abiertos: global (FCB, cantidad de aperturas, locks) y por proceso (modo de apertura, puntero). Qué hacen open y close.
- [ ] Espacio libre: bitmap, lista; ¿se puede reconstruir el bitmap? En EXT2, sin inodos libres no se pueden crear archivos aunque haya bloques.
- [ ] Locks: sugeridos vs obligatorios, compartidos vs exclusivos.
- [ ] Archivos mapeados a memoria: cómo funcionan y cuándo convienen.

---

## Anexo A — Equivalencias y reciclados

No hay exámenes duplicados. Los ejercicios y preguntas que se repiten entre fechas están
listados en «Problemas reciclados» de [`examenes/INDICE.md`](examenes/INDICE.md).

---

_Generado el 2026-11-16 a partir de `examenes/INDICE.md` (41 parciales; frecuencias sobre los
28 de 2022 → 2026), la resolución de cátedra de 2026-06-27 TM y `apuntes/md/` (vacía)._
