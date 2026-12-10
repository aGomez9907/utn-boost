# Plan de estudio — Recuperatorio del Segundo Parcial SO

> Examen: **martes 2026-12-15, 18:30** (según el calendario de la cátedra; confirmar en el Telegram
> del curso) · Hoy: 2026-12-09 · **6 días restantes** (6 útiles, contando el mismo martes).
> **Restricciones declaradas:** las horas se comparten con el final de AM2 (2026-12-16). El reparto
> está en la [tabla compartida](../../analisis-matematico-2/final/plan.md).
> **Horas de SO:** 14 h sin TP el sábado · 11½ h con TP (**sin confirmar**).
> **Punto de partida:** el 2P del 2026-11-21 no se rindió. Teoría de la unidad 7 (memoria) repasada
> en noviembre; **ningún ejercicio registrado**.
> **Aprobación:** 3 puntos de teoría **y** 3 de práctica. Hay que llegar en los dos bloques.

Las recetas están en [`estrategia.md`](estrategia.md) §5 y el checklist teórico en §6. Cada ejercicio
se corrige con `examenes/resueltos/<mismo nombre>_resolucion.pdf`.

## Plan día por día · Variante A (sin TP el sábado)

| Día | Práctica | Teoría |
|---|---|---|
| **Jue 2026-12-10** (2 h) | 🔴 **EXT2** (1½ h): `2026-06-27 TM P2`, `2025-07-05 TM P1` y `2025-11-15 TM P2`. | 🔴 **Links** (½ h): hard vs. soft, qué se crea y qué pasa al borrar. [Cuadro](../fuentes/cuadro-softlinks-hardlinks.pdf). |
| **Vie 2026-12-11** (2 h) | 🔴 **FAT** (1½ h): `2026-06-27 TM P1`, `2024-07-06 TT P1` y `2023-11-25 TM P2`. | 🔴 **Asignación de bloques y FAT vs. EXT2** (½ h): [cuadro de asignación](../fuentes/cuadro-asignacion-de-bloques.pdf) y [cuadro FAT/EXT](../fuentes/cuadro-fat-ext.pdf). |
| **Sáb 2026-12-12** (2½ h) | 🔴 **Reemplazo de páginas** (1¾ h): `2025-11-15 TM P1` y `2026-06-27 TT P3` (Clock modificado), `2025-07-15 R P2` (LRU) y `2026-06-27 TM P3` (¿qué algoritmo se usó?). | 🔴 **Memoria virtual** (¾ h): page fault paso a paso, bits, thrashing y los tres casos CPU/disco. [Cuadro](../fuentes/cuadro-algoritmos-de-sustitucion.pdf). |
| **Dom 2026-12-13** (2 h) | 🟠 **Segmentación** (1¼ h): `2026-06-27 TM P4` (reconstruir la tabla) y `2024-07-30 R P2` (segmentación paginada). | 🔴 **Esquemas de memoria, TLB y jerárquica** (¾ h): repaso de la unidad 7. [Cuadro](../fuentes/cuadro-memoria.pdf). |
| **Lun 2026-12-14** (3 h) | 🔴 **Simulacro a ciegas** (2 h): `2026-07-14 Recuperatorio` completo, con reloj. Corrección (40 min). | 🟠 Permisos y tablas de archivos abiertos (20 min). |
| **Mar 2026-12-15** (2½ h, terminando a las 16) | Rehacé sólo lo que falló en el simulacro (1 h). Releé las 4 recetas (20 min). | Checklist de §6 respondido de memoria y V/F reciclados del [índice](examenes/INDICE.md) (70 min). **Nada nuevo.** → **18:30, recuperatorio.** |

## Variante B (con TP el sábado)

Jueves y viernes no cambian.

| Día | Práctica | Teoría |
|---|---|---|
| **Dom 2026-12-13** (2½ h) | Reemplazo de páginas (1¾ h): lo mismo que el sábado de A. | Memoria virtual (¾ h). |
| **Lun 2026-12-14** (3 h) | Segmentación (40 min): sólo `2026-06-27 TM P4`. Simulacro `2026-07-14` recortado (80 min): toda la teoría y los ejercicios 1, 2 y 4. Corrección (30 min). | Esquemas de memoria y TLB (30 min). |
| **Mar 2026-12-15** (2 h) | Lo que falló y las recetas (50 min). | Checklist de §6 y V/F (70 min). → **18:30, recuperatorio.** |

## Si tenés menos tiempo

- **Prioridad absoluta en práctica:** EXT2, FAT y Clock modificado (27, 26 y 14 de los últimos 28
  parciales).
- **Si perdés un día:** juntá EXT2 y FAT con un solo ejercicio de cada uno, los dos de
  `2026-06-27 TM`.
- **Nunca se saltea la teoría.** Sin 3 puntos teóricos no se aprueba, y se recicla mucho.
- **Si hace falta una hora más,** sale de AM2, no de SO (el porqué está en el plan de AM2).

## Qué se deja afuera

Integradores largos con archivos mapeados, locks con RR, diseño de inodos, ejercicios de tabla
invertida, de buddy system y de paginación jerárquica con TLB. Si aparecen, se resuelven con las
recetas base hasta donde alcancen.

## Qué cambió respecto del plan anterior

- El examen pasó del 2026-11-21 (no rendido) al **recuperatorio del 2026-12-15**.
- De 10 h a **14 h** (11½ h con TP). La teoría ya no va toda al final: hay un bloque por día.
- El simulacro pasa a ser completo (en B sigue recortado).
- Se suma la **variante B** por la entrega del TP del 12/12.

---

*Generado el 2026-12-09 con: MATERIA.md (recuperatorio el 2026-12-15), estrategia.md (2026-11-16, 41
parciales), registro.md (sin sesiones), que-saltear.md (no existe), input del usuario (4 h jue, vie,
lun y mar; 6 h sáb y dom, compartidas con AM2; TP del 12/12 sin confirmar).*
