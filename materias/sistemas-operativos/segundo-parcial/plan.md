# Plan de estudio — Segundo Parcial SO

> Examen: **sábado 2026-11-21** · Hoy: lunes 2026-11-16 · **5 días** (4 de recetas + 1 de
> teoría y simulacro).
> Restricciones declaradas: **~2 h por día** en promedio.
> Otras fechas de la semana: **jueves 19/11, recuperatorio de Inglés II** (por eso el jueves
> es el día más liviano) · entrega final 1 del TP de SO el 28/11 (no compite esta semana).
> Sin apuntes ni teoría de cátedra en el repo: cada ejercicio se corrige con su resolución en
> `examenes/resueltos/<mismo nombre>_resolucion.pdf`.

## Plan día por día

| Día | Foco | Entregable del día (≈ 2 h) |
|---|---|---|
| **Lun 2026-11-16** | 🔴 EXT2: tamaños máximos y accesos a bloques | Receta de `estrategia.md` §5. Resolver sin mirar y corregir: **2026-06-27 TM P2**, **2025-07-05 TM P1**, **2025-11-15 TM P2**. Si sobra: 2023-12-12 R P1. |
| **Mar 2026-11-17** | 🔴 FAT: cadena, tamaño de la tabla, máximo teórico y real | **2026-06-27 TM P1**, **2024-07-06 TT P1**, **2023-11-25 TM P2**, **2025-12-09 R P4**. Teoría de paso: FAT vs enlazada pura, dónde va la metadata en FAT y en EXT2. |
| **Mié 2026-11-18** | 🔴 Memoria virtual: Clock modificado, LRU y «¿qué algoritmo se usó?» | **2025-11-15 TM P1** y **2026-06-27 TT P3** (Clock modificado), **2025-07-15 R P2** (LRU), **2026-06-27 TM P3** (deducir el algoritmo). |
| **Jue 2026-11-19** | 🟠 Segmentación y segmentación paginada (día corto, ≈ 1 h) | **2026-06-27 TM P4** (reconstruir la tabla + best fit) y **2024-07-30 R P2** (traducir en segmentación paginada). |
| **Vie 2026-11-20** | 🔴 Teoría + simulacro | 1 h: checklist de `estrategia.md` §6, respondido por escrito, y los V/F reciclados del índice. 1 h: **2026-07-14 Recuperatorio a ciegas** — toda la teoría y los ejercicios 1, 2 y 4 — corregido con su resolución. |
| **Sáb 2026-11-21** | **2P** | Antes: releer las 4 recetas y el checklist. Nada nuevo. |

## Si tenés menos tiempo

- **Prioridad absoluta:** EXT2 (lunes), FAT (martes) y Clock modificado (miércoles): aparecen en
  27, 26 y 14 de los últimos 28 parciales y alcanzan para los 3 puntos prácticos.
- **Si perdés un día:** juntá lunes y martes haciendo un solo ejercicio de cada uno (los dos
  de 2026-06-27 TM) y mantené el resto.
- **Nunca se saltea:** la hora de teoría del viernes. Sin 3 puntos teóricos no se aprueba,
  y la teoría se recicla mucho.

## Qué se deja afuera (por tiempo)

Integradores largos con archivos mapeados, locks con RR, diseño de inodos, tabla de páginas
invertida, buddy system y paginación jerárquica con TLB paso a paso. Si aparecen, se resuelven
con las recetas base hasta donde alcancen.

---

*Generado el 2026-11-16 con: MATERIA.md (2P el 2026-11-21), estrategia.md (41 parciales,
frecuencias 2022–2026), registro.md (sin sesiones), que-saltear.md (no existe: no hay
apuntes), input del usuario (2 h/día promedio).*
