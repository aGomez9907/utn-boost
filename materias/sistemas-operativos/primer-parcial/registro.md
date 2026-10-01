# Registro de práctica y errores — Primer parcial · Sistemas Operativos

> Acá se anota **cada sesión de práctica** (con `/registrar` o a mano con este mismo
> formato). `/plan` y `/estrategia` leen este archivo para reponderar prioridades:
> lo que falla sube, lo que sale bien baja.

## Tablero (lo mantiene `/registrar`)

| Tema | Practicado | Último resultado | Tendencia |
|---|---|---|---|
| #PrevencionDeadlock #EvasionDeadlock #DeteccionDeadlock (teoría) | 1× | ✅ (declarado) | → |
| #Deadlock #EvasionDeadlock (práctica) | 1× | 🟡 | → |
| #GrafoAsignacion | 1× | ✅ (declarado) | → |

**Errores recurrentes detectados:** _(ninguno todavía)_. Duda puntual: cómo intercalar la ejecución de procesos que piden recursos de a uno (2024-10-05 TM P3).

---

## Sesiones

## 2026-09-30 — Deadlock: teoría + primeros ejercicios (informado el 2026-10-01)

- **Material:** `unidad-6-deadlock` + `cuadro-tratamiento-de-deadlock`; P3 de 2024-10-05 TM (A, B, C y evasión); P5 de 2025-10-04 TM (grafo desde el estado de los semáforos).
- **Temas:** #PrevencionDeadlock #EvasionDeadlock #DeteccionDeadlock #Deadlock #GrafoAsignacion
- **Resultado:** ✅ declarado «listo» para la teoría y el grafo; 🟡 en 2024-10-05 TM P3: no le cerraba el orden de ejecución (intercalar pedidos de a uno; por qué sin espera circular no hay deadlock; por qué el SO bloquea a P1 = evasión). Se explicó con trazas paso a paso.
- **Errores puntuales:** no especificados.
- **Nota:** el plan sigue el jueves 2026-10-01 con GANTT con hilos + sincronización.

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
