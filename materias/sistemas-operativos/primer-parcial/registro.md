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
| #GanttInverso (algoritmo del SO) | 1× | ❌ (dijo RR, era VRR) | → |
| #GanttInverso (algoritmos de las bibliotecas) | 1× | ❌ | → |
| #Jacketing | 1× | ✅ | → |
| #SincronizarSemaforos #ProductorConsumidor | 2× | 🟡 (casi completo) | ↑ |

**Errores recurrentes detectados:** no distinguir **RR de VRR** en un GANTT (no ver la cola auxiliar de VRR); **no conoce todavía los algoritmos de planificación** (SJF, HRRN, prioridades), por eso no puede deducir el de cada biblioteca. Duda puntual: cómo intercalar la ejecución de procesos que piden recursos de a uno (2024-10-05 TM P3).

---

## Sesiones

## 2026-10-03 — PARCIAL rendido: aprobado con 7

- **Resultado:** ✅ 7 (informado el 2026-10-20). Sin detalle por ítem.
- **Nota:** se preparó con foco en sincronización + teoría, sin practicar armado de GANTT.

## 2026-10-02 / 2026-10-03 — Plan de cierre completo (bloques 1–5)

- **Material:** repaso `repaso/teoria-preguntas.md` (partes 1–3); sincro parte 1: 2026-05-16 TT P1, 2026-07-04 R1 TM P1, 2025-10-04 TT P3; sincro parte 2: 2026-05-16 TM P4 (Claudio Code) y 2026-05-16 TT P4 (Málaga); desarrollo D1–D5; análisis de GANTT 2026-05-16 TM/TT P2 y deadlock 2025-12-02 R1 P5.
- **Temas:** #SincronizarSemaforos #ErroresSincronizacion #SecuenciaImpresion #PrevencionDeadlock #GanttInverso
- **Resultado:** ✅ declarado completo. Claudio Code igual a la cátedra salvo un `signal(hay_prs)` de más tras el merge (rompe el invariante del contador).
- **Errores puntuales:** contadores: cada `signal` tiene que corresponder a exactamente un elemento agregado.
- **Nota:** decisión del usuario (2026-10-02): **no practicar armado de GANTT** para este parcial; foco en sincronización + teoría.

## 2026-10-02 — Sincronización: cafetería y LyL

- **Material:** P4 de 2025-10-04 TM (cafetería de robots) y Ej. 2 de 2025-05-24 TM (impresión 3D LyL), corregidos con la resolución de cátedra.
- **Temas:** #SincronizarSemaforos #ProductorConsumidor
- **Resultado:** 🟡 en los dos, con mejora clara. Cafetería: le faltó el semáforo de capacidad (no entendía por qué arranca en 50). LyL: mutex, límite de 10 y **turnos 3 a 1 perfectos**, igual que la cátedra; le faltó el contador de pedidos pendientes (`pedidosPendientes`) entre Usuario y WEB.
- **Errores puntuales:** en los dos ejercicios faltó **uno de los dos contadores espejo** de una lista (el de «lugares libres» en la cafetería, el de «hay elementos» en LyL). Regla: cada lista con productor y consumidor lleva `hay` (arranca en 0) y, si tiene máximo, `lugar` (arranca en N).

## 2026-10-01 — GANTT inverso KA/KB/KC (G1)

- **Material:** Ej. 1 de 2025-05-24 TM (reciclado en 2026-05-16 TM P2 y TT P2), corregido con la resolución de cátedra.
- **Temas:** #GanttInverso #Hilos #Jacketing #AlgoritmosPlanificacion
- **Resultado:** 🟡 — ✅ jacketing (KA sí, KB no); ❌ algoritmo del SO (respondió RR Q=3, era **VRR Q=3**); ❌ algoritmos de las bibliotecas (la resolución: KA usa SJF sin desalojo con jacketing; KB prioridades fijas sin jacketing).
- **Errores puntuales:** no vio que en t=10 KC vuelve a ejecutar las 2 unidades que le quedaban de su quantum (se nota la cola prioritaria de VRR). No pudo deducir los algoritmos de las bibliotecas porque **todavía no estudió los algoritmos**.
- **Nota:** antes de seguir con más GANTT hace falta repasar `unidad-4-planificacion` + `cuadro-algoritmos-de-planificacion`.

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
