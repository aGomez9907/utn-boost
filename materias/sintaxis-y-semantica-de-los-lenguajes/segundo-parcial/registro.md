# Registro de práctica y errores — Segundo parcial · Sintaxis y Semántica de los Lenguajes

> Acá se anota **cada sesión de práctica** (con `/registrar` o a mano con este mismo
> formato). `/plan` y `/estrategia` leen este archivo para reponderar prioridades:
> lo que falla sube, lo que sale bien baja.

## Tablero (lo mantiene `/registrar`)

| Tema | Practicado | Último resultado | Tendencia |
|---|---|---|---|
| Gramática LL(1) (factorizar + recursividad izquierda) | 2 (M1 P2, M3 P2) | 🟡 resueltos; dudas de concepto aclaradas | ↗ |

**Errores recurrentes detectados:** _(ninguno registrado aún)_

---

## Sesiones

<!-- Formato de cada entrada (una por sesión de práctica):

## AAAA-MM-DD — <qué se practicó>

- **Material:** P3 de 2022-07-15 / apunte 15 / simulacro 01…
- **Temas:** #Tag #Tag
- **Resultado:** ✅ bien | 🟡 con ayuda / dudas | ❌ mal
- **Errores puntuales:** (ej.: olvidé un caso borde; me equivoqué en un paso
  intermedio; no supe arrancar la demostración)
- **Tiempo:** 25 min
- **Nota:** libre.
-->

## 2026-10-21 — Receta LL(1): Modelo 1 P2 y Modelo 3 P2

- **Material:** Modelo 1 P2 y Modelo 3 P2 (lo planificado para el martes 2026-10-20).
- **Temas:** #GramaticaLL1 #Factorizacion #RecursividadIzquierda #ParserPredictivo
- **Resultado:** 🟡 resueltos, con dudas de concepto
- **Errores puntuales:** no veía por qué `A → Aα | β` pasa a `A → βA'`, `A' → αA' | ε` (de recursión a izquierda a derecha); se aclaró comparando las derivaciones de una misma cadena y leyendo el lenguaje como expresión regular antes y después.
- **Nota:** se vio el ítem 2.1 del **Modelo 4** (reservado para el simulacro del domingo); el resto del Modelo 4 sigue a ciegas.
