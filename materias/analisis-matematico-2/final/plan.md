# Plan de estudio — Final AM2 · examen **martes 2026-09-29**

> Examen: **2026-09-29** · Hoy: miércoles 2026-09-23 · **6 días restantes** (5 plenos + la
> víspera del lunes 28).
> **Restricciones declaradas:** ninguna materia rinde antes del final. SySL: 1P aprobado con
> 9, **no va al recuperatorio del lunes 28** → ese día queda entero para AM2. Sistemas
> Operativos: 1P el **sábado 2026-10-03** (después del final); esta semana hay clase el
> **mié 23 a las 18:30** (práctica avanzada de sincronización) y el **sáb 26 a las 14:00**
> (repaso + dudas de sincro), que se respetan.
> **Avance de partida:** el de `registro.md` (sesiones con Luciano): 4 flujos, 5
> circulaciones (Green y Stokes) y 3 EDO, todos 🟡. **Teóricos: nada.** Varias variables:
> nada.
> **Supuesto horario:** **3½ h/día de AM2** de mié a dom (antes de la clase de SO los días
> que hay), 2 h livianas el lunes. Si tenés menos, ver «Si tenés menos horas».
> **Fuentes:** [`estrategia.md`](estrategia.md) · [`examenes/INDICE.md`](examenes/INDICE.md) ·
> [`registro.md`](registro.md) · `exports/machete.pdf` · `exports/flashcards.pdf`.

---

## Diagnóstico: qué te desaprueba hoy

1. **Cero teóricos.** La regla «3 de 6» exige **un T1/T2 obligatorio**. Con los prácticos
   como están, el final hoy se pierde por el teórico, no por el flujo. Por eso T-A y T-B se
   escriben **hoy**.
2. **La inseguridad en flujo / circulación / EDO no se cura con más ejercicios sueltos.**
   Ya hay 12 hechos. Lo que falta es hacerlos **con reloj y eligiendo**, que es lo que pasa
   el martes: dos simulacros (jueves y sábado).
3. **Flujo + circulación + EDO alcanzan para los 2 prácticos.** En los 24 finales siempre
   hubo flujo y circulación entre los P, y EDO en 22.
4. **Lo que gana el día extra (sin AG):** entra **B6** —el ejercicio más reciclado del
   dataset, 3 veces en 2 años— y un día de **varias variables** (direccional con implícita y
   plano tangente) como cuarto práctico de respaldo. Masa/volumen, extremos y área de
   superficie siguen afuera: no los necesitás para 3 de 6.

**La meta:** T-A y T-B escribibles de memoria + flujo y circulación decididos en 2 minutos
y resueltos en 40 + EDO como tercer práctico de respaldo + B6/varias variables como cuarto.

---

## Los teóricos (elegís UNO el día del examen)

| # | Teórico | Estado hoy | Se escribe en papel el |
|---|---|---|---|
| T-A | **Independencia de la trayectoria** — demostrar `∫_C ∇φ·ds = φ(Q) − φ(P)` | ❌ nunca | **mié 23** · sáb 26 · lun 28 |
| T-B | **Green** — enunciar con hipótesis **y deducir la fórmula del área plana** | ❌ nunca | **mié 23** · sáb 26 · lun 28 |
| T-C | **Stokes** — enunciar con hipótesis | ❌ nunca | vie 25 · dom 27 |
| T-D | **Gauss** — enunciar; por qué NO se aplica directo a una superficie abierta | ❌ nunca | vie 25 · dom 27 |

Los V/F de T1/T2 (25 en el dataset, todos con veredicto en machete §9) se repasan con las
flashcards; no se estudian aparte.

---

## Plan día por día

| Día | Foco | Entregable del día |
|---|---|---|
| **Mié 2026-09-23** (hoy) | 🔴 Teóricos T-A + T-B · decidir sin resolver · conservativo | T-A y T-B escritos de memoria; tabla «camino elegido» de los 9 flujos/circulaciones hechos; `2026-07-14 P4` resuelto |
| **Jue 2026-09-24** | 🔴 Simulacro 1 (2 h con reloj) | Simulacro corregido, errores en `/registrar`, un ítem fallado rehecho |
| **Vie 2026-09-25** | 🔴 Agujeros del simulacro + **B6** + T-C/T-D | `2026-03-03 P2` (B6) resuelto con reloj y corregido contra `2024-05-10`; T-C y T-D escritos una vez |
| **Sáb 2026-09-26** | 🔴 Simulacro 2 (a la mañana) + teóricos cerrados | Simulacro corregido; T-A y T-B escritos seguidos sin mirar · 14:00 clase de SO |
| **Dom 2026-09-27** | 🟠 Fallas del simulacro 2 + varias variables | `2026-07-28 P4` y `2026-07-14 P1` resueltos; flashcards 1–13 |
| **Lun 2026-09-28** | Víspera: repaso liviano, NADA nuevo | Machete completo leído; T-A y T-B escritos una última vez |
| **Mar 2026-09-29** | **FINAL** | 1 teórico + 2 prácticos |

### 🔴 Miércoles 23/09 (hoy) — Teóricos + decidir sin resolver · 3½ h (antes de SO, 18:30)
- [ ] Machete §8 (esqueletos de los teóricos), lectura. **15 min.**
- [ ] **T-A** en papel, de memoria. Comparar con §8. Si no salió limpio, repetir una vez. **20 min.**
- [ ] **T-B** en papel: enunciado de Green con hipótesis + deducción de $A=\tfrac12\oint x\,dy-y\,dx$. **25 min.**
- [ ] **Decidir sin resolver** (contra la inseguridad): con machete §0 y §1.1 delante, para cada uno de los 4 flujos hechos escribí en UNA línea «cerrada/abierta → Gauss / directo / Gauss con tapa, porque…». Después lo mismo con las 5 circulaciones y §2 («conservativo / Green / Green curva abierta / Stokes, porque…»). **30 min.** Si en alguno dudás más de 2 minutos, ese se rehace el viernes.
- [ ] **La variante de circulación que falta (conservativo):** `2026-07-14 P4` (hallar `g` para que `f` sea conservativo, con `f(0,1)=(13,4)`; receta en §2.5). **30 min.**
- [ ] **Flujo directo por cilindro**, el hueco que quedó del 16/9: `2025-07-15 P4` (≡ `2025-12-02 P4`). **40 min.**
- [ ] `/registrar` — qué falló en T-A/T-B y en qué flujo/circulación dudaste.

### 🔴 Jueves 24/09 — Simulacro 1 · 3½ h
- [ ] `/simulacro` → **2 horas exactas con reloj.** 10 minutos de lectura con §0 en la cabeza; elegís 1 teórico + 2 prácticos; los otros 3 en blanco.
- [ ] Corregir con la corrección desplegable. **30 min.** `/registrar` cada error, concreto (no «me confundí», sino «tomé la normal hacia adentro»).
- [ ] Rehacer con reloj el ítem que peor salió (40 min por práctico). **45 min.**

### 🔴 Viernes 25/09 — Agujeros + B6 + T-C/T-D · 3½ h
- [ ] Rehacer lo que quedó fallado del jueves y lo que dudaste en el «decidir sin resolver». **60 min.**
- [ ] **B6** `2026-03-03 P2` (implícita `xz + z + y + ln(z−xy) = 10`: aprox. lineal + recta normal + intersección), con reloj de 40 min. Corregir contra la resolución de `2024-05-10 P2` (mismo ejercicio). **60 min.**
- [ ] **T-C y T-D**: enunciados con hipótesis leídos en §8 y escritos una vez; para Gauss, la respuesta a «¿se aplica directo a una superficie abierta?». **30 min.**
- [ ] Flashcards 1–7 (los cuatro teóricos + conservativos), primera pasada tapando la respuesta. **20 min.**
- [ ] `/registrar`.

### 🔴 Sábado 26/09 — Simulacro 2 + teóricos cerrados · 3½ h a la mañana (SO a las 14:00)
- [ ] `/simulacro` (nuevo, distinto al del jueves) → **2 horas con reloj**, misma disciplina.
- [ ] Corregir. **30 min.** `/registrar`.
- [ ] **T-A y T-B** en papel otra vez, seguidos, sin mirar. Si salen limpios, el teórico está cerrado; si no, se repiten el domingo. **30 min.**
- [ ] 14:00 — clase de SO (repaso + dudas de sincronización): sirve para el 1P del 3/10.

### 🟠 Domingo 27/09 — Fallas del simulacro 2 + varias variables · 3½ h
- [ ] Rehacer con reloj lo que falló el sábado. **60 min.**
- [ ] **B10** `2026-07-28 P4` (dirección de máximo decrecimiento con implícita, machete §5.1). **40 min.**
- [ ] **B9** `2026-07-14 P1` (plano tangente / recta normal a superficie). **40 min.**
- [ ] T-C y T-D escritos una vez más (y T-A/T-B si el sábado no salieron limpios). **30 min.**
- [ ] Flashcards 1–13, pasada completa. **20 min.**
- [ ] `/registrar`.

### 🟡 Lunes 28/09 — Víspera · 2 h livianas
- [ ] `exports/machete.pdf` completo, una lectura. **40 min.**
- [ ] T-A y T-B escritos una última vez. **30 min.**
- [ ] Enunciados de `2026-07-14` y `2026-07-28` en `INDICE.md`: leerlos y decir el camino de cada P en una línea, **sin resolver**. **20 min.**
- [ ] Nada nuevo. Dormir temprano.

---

## Si tenés menos horas

- **2½ h/día:** hoy se cae el cilindro `2025-07-15 P4`; el viernes B6 pasa al domingo y se cae B9. Los simulacros y T-A/T-B **no se tocan**.
- **Perdés un día entero:** cae el simulacro 2 y se reemplaza por «rehacer con reloj los ítems fallados del simulacro 1» (1 h); el domingo se achica a fallas + flashcards.
- **Perdés dos días:** corré `/plan`. El mínimo para presentarte con chances es: T-A y T-B escritos dos veces + un simulacro corregido + lectura del machete la víspera.
- **Nunca se saltean:** T-A y T-B de hoy, y al menos un simulacro.

## El día del examen

1. Leer los 6 enunciados con la tabla §0 en la cabeza. 10 minutos.
2. Teórico: si hay T-A o T-B, ese. Si hay T-C o T-D, ese. Si no, el «defina X» más corto.
3. Prácticos: el flujo y la circulación, salvo que uno sea una variante rara y haya una EDO de 2º orden o un B6/direccional con implícita que ya tengas hecho.
4. Antes de resolver cada práctico, escribir en una línea el camino elegido y la orientación.
5. No tocar los otros 3.

## Después del final

Del **mié 30/09 al vie 02/10** queda el tiempo para el **1P de Sistemas Operativos (sáb 03/10)**,
con la clase de repaso del mié 30 a las 18:30. Si querés un plan de días para SO, primero hay
que dar de alta la materia (`/nueva-materia`) y cargarle exámenes viejos.

## Qué cambió respecto del plan anterior

- **Sin Administración Gerencial** — la materia no es tuya: se liberan 1½ h/día de mié a
  sáb, el domingo entero y el lunes. AM2 pasa de 2½ h a 3½ h/día.
- **El lunes 28 pasa a ser víspera de AM2** (no vas al recu de SySL: 1P aprobado con 9).
- **Vuelven a entrar:** el cilindro `2025-07-15 P4` (mié), **B6** `2026-03-03 P2` (vie), la
  rehecha de fallas tras cada simulacro, y un día de varias variables: `2026-07-28 P4` y
  `2026-07-14 P1` (dom).
- **T-C/T-D suben** de «enunciado leído una vez» a escritos dos veces (vie y dom); T-A/T-B
  suman una tercera escritura en la víspera.
- **Simulacro 2 a la mañana del sábado** para no chocar con la clase de SO de las 14:00.

---

*Generado el 2026-09-23 con: MATERIA.md (final 2026-09-29), estrategia.md (prioridades,
banco B1–B13 y checklist §4), registro.md (sesiones del 16 y del 20–22/9, todo 🟡, teóricos
sin tocar), que-saltear.md (no existe para el final), calendario de SO (clases 23/9 y 26/9,
1P 03/10) y SySL (recu del 28/9 no aplica), input del usuario (sin AG; 1P de SySL aprobado
con 9; supuesto de 3½ h/día).*
