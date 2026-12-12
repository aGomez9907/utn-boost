# Plan de carrera — Ingeniería en Sistemas de Información

> Plan K23 (Sistemas) · Generado el **2026-12-12** · Motor `tools/planificador` v2.0.
> Documento REGENERABLE: se rehace con `/carrera` (no editar a mano).

## Hoy

- **Cursando:** SSOO
- **Con final pendiente (regularizadas):** AM2, DdS, F2, PdP, SyPN
- **Se podría anotar ya (cumple correlativas):** AN, BD, ELEC3_1, ELEC4_1, ELEC4_2, ELEC5_1, ELEC5_2, ELEC5_3, ELEC5_4

## Regularidades e intentos de final

La regularidad **no vence** en este reglamento. Lo que sí corre: cada final desaprobado suma un intento y al 4º hay que **recursar**; y cuanto más vieja la cursada, más olvidado el contenido.

| Materia | Cursada en | Hace | Intentos de final | Situación |
|---|---|---|---|---|
| SyPN | 2023 | ~3 años | 0 de 4 | 🟢 |
| AM2 | 2019 | ~7 años | 1 de 4 | 🟠 contenido de hace 7 años: refrescar antes de rendir |
| F2 | 2019 | ~7 años | 0 de 4 | 🟠 contenido de hace 7 años: refrescar antes de rendir |
| PdP | 2025 | ~1 años | 0 de 4 | 🟢 |
| DdS | 2026 | ~0 años | 0 de 4 | 🟢 |

## Plan de finales

| Ventana | Fecha | Materia | Prepará desde | Carga | Score | Origen |
|---|---|---|---|---|---|---|
| dic 2026 | **2026-12-22** | AM2 — Análisis Matemático II | 2026-11-28 | 40 h (~24 días) | 82.3 | 📌 fijado |
| feb 2027 | **2027-02-10** | F2 — Física II | 2027-01-17 | 40 h (~24 días) | 56.1 | 📌 fijado |
| feb 2027 | **2027-02-22** | SyPN — Sistemas y Procesos de Negocio | 2027-01-26 | 45 h (~27 días) | 64.4 | sugerido |
| feb 2027 | **2027-03-06** | PdP — Paradigmas de Programación | 2027-02-10 | 40 h (~24 días) | 54.6 | sugerido |

- Sin ventana asignada todavía: DdS, SSOO (cargá más ventanas en `calendario.json` o entran en la proyección).

### Conflictos detectados

- 🔴 **preparacion-solapada** (F2 + SyPN): la preparación de F2 y la de SyPN se pisan 16 días: necesitarías ~4 h/día en ese tramo.
  - Sugerencia: empezá F2 antes o corré SyPN de ventana.
- 🟠 **preparacion-solapada** (F2 + PdP): la preparación de F2 y la de PdP se pisan 1 días: necesitarías ~4 h/día en ese tramo.
  - Sugerencia: empezá F2 antes o corré PdP de ventana.
- 🔴 **preparacion-solapada** (SyPN + PdP): la preparación de SyPN y la de PdP se pisan 13 días: necesitarías ~4 h/día en ese tramo.
  - Sugerencia: empezá SyPN antes o corré PdP de ventana.
- 🔴 **choque-con-parcial** (AM2 + SSOO): preparar AM2 (desde 2026-11-28) cae encima del SSOO P2 del 2026-12-15: 7 días compartidos.
  - Sugerencia: adelantá el arranque de AM2 o rendilo en el llamado siguiente.
- 🔴 **arranque-tardio** (AM2): AM2 necesita ~24 días de preparación y quedan 10 hasta el 2026-12-22.
  - Sugerencia: subí a ~4.0 h/día o pasalo de ventana.

## Qué preparar primero (ranking explicado)

| # | Materia | Score | Urgencia | Impacto | Proximidad | Esfuerzo |
|---|---|---|---|---|---|---|
| 1 | **AM2** | **82.3** | 25 | 28 | 24.3 | 5 |
| 2 | **SyPN** | **64.4** | 12.5 | 28 | 20.1 | 3.8 |
| 3 | **F2** | **56.1** | 25 | 5.2 | 20.9 | 5 |
| 4 | **PdP** | **54.6** | 4.2 | 26.2 | 19.2 | 5 |
| 5 | **DdS** | **27.2** | 0 | 21 | 0 | 6.2 |
| 6 | **SSOO** | **25.8** | 5 | 15.8 | 0 | 5 |

<details><summary>Desglose completo de cada score</summary>

**AM2** → 82.3/100

- urgencia (peso 0.25): regularizada hace ~7 años (2019): contenido a refrescar → aporta 25
- impacto (peso 0.35): 1 inmediatas, 3 directas, 7 aguas abajo → Sim → aporta 28
- proximidad (peso 0.25): final el 2026-12-22 (en 10 días) → aporta 24.3
- esfuerzo (peso 0.15): 40 h estimadas (default por nivel 2 (config.json)) → aporta 5

**SyPN** → 64.4/100

- urgencia (peso 0.25): regularizada hace ~3 años (2023): contenido a refrescar → aporta 12.5
- impacto (peso 0.35): 1 inmediatas, 1 directas, 11 aguas abajo → DSI → aporta 28
- proximidad (peso 0.25): final el 2027-02-22 (en 72 días) → aporta 20.1
- esfuerzo (peso 0.15): 45 h estimadas (default por nivel 1 (config.json)) → aporta 3.8

**F2** → 56.1/100

- urgencia (peso 0.25): regularizada hace ~7 años (2019): contenido a refrescar → aporta 25
- impacto (peso 0.35): 0 inmediatas, 1 directas, 1 aguas abajo → aporta 5.2
- proximidad (peso 0.25): final el 2027-02-10 (en 60 días) → aporta 20.9
- esfuerzo (peso 0.15): 40 h estimadas (default por nivel 2 (config.json)) → aporta 5

**PdP** → 54.6/100

- urgencia (peso 0.25): regularizada hace ~1 años (2025): contenido a refrescar → aporta 4.2
- impacto (peso 0.35): 0 inmediatas, 3 directas, 9 aguas abajo → aporta 26.2
- proximidad (peso 0.25): final el 2027-03-06 (en 84 días) → aporta 19.2
- esfuerzo (peso 0.15): 40 h estimadas (default por nivel 2 (config.json)) → aporta 5

**DdS** → 27.2/100

- urgencia (peso 0.25): regularizada hace ~0 años (2026): contenido a refrescar → aporta 0
- impacto (peso 0.35): 0 inmediatas, 4 directas, 4 aguas abajo → aporta 21
- proximidad (peso 0.25): sin ventana asignada → aporta 0
- esfuerzo (peso 0.15): 35 h estimadas (default por nivel 3 (config.json)) → aporta 6.2

**SSOO** → 25.8/100

- urgencia (peso 0.25): cursando: sin apuro propio todavía → aporta 5
- impacto (peso 0.35): 1 inmediatas, 1 directas, 4 aguas abajo → RD → aporta 15.8
- proximidad (peso 0.25): sin ventana asignada → aporta 0
- esfuerzo (peso 0.15): 40 h estimadas (default por nivel 2 (config.json)) → aporta 5

</details>

## Proyección de cursada (cuatrimestre por cuatrimestre)

**Fecha estimada de graduación: 2029-12-11** (7 cuatrimestres, máx. 5 materias c/u).

Piso teórico por correlativas: **3 cuatrimestres** (cadena crítica: DSI → AdmSI → GG).

| Cuatrimestre | Cursa | Cierra cursada | Finales |
|---|---|---|---|
| **2C 2026 *(en curso)*** | SSOO | SSOO | 📌 AM2 (2026-12-22)<br>📌 F2 (2027-02-10)<br>SyPN (2027-02-22)<br>PdP (2027-03-06) |
| **1C 2027** | AN, BD, DSI, RD, Sim | AN, BD, DSI, RD, Sim | DdS (2027-05-19, est.)<br>SSOO (2027-07-13, est.)<br>DSI (2027-07-27, est.) |
| **2C 2027** | AdmSI, ELEC3_1, ELEC4_1, IO, IyCS | AdmSI, ELEC3_1, ELEC4_1, IO, IyCS | AN (2027-09-22, est.)<br>AdmSI (2027-12-01, est.)<br>BD (2027-12-11, est.)<br>RD (2027-12-22, est.)<br>IyCS (2028-02-10, est.)<br>Sim (2028-02-22, est.)<br>IO (2028-03-06, est.) |
| **1C 2028** | CdD, ELEC4_2, ELEC5_1, ELEC5_2, PFinal | CdD, ELEC4_2, ELEC5_1, ELEC5_2 | ELEC4_1 (2028-05-19, est.)<br>ELEC3_1 (2028-07-13, est.)<br>CdD (2028-07-27, est.) |
| **2C 2028** | ELEC5_3, ELEC5_4, IA, PFinal, TpA | ELEC5_3, ELEC5_4, IA, PFinal, TpA | ELEC5_1 (2028-09-22, est.)<br>ELEC5_2 (2028-12-01, est.)<br>ELEC5_3 (2028-12-11, est.)<br>ELEC5_4 (2028-12-22, est.)<br>IA (2029-02-10, est.)<br>PFinal (2029-02-22, est.)<br>ELEC4_2 (2029-03-06, est.) |
| **1C 2029** | GG, PPS, SG, SSI | GG, PPS, SG, SSI | TpA (2029-05-19, est.)<br>GG (2029-07-27, est.) |
| **2C 2029** | — | — | PPS (2029-09-22, est.)<br>SG (2029-12-01, est.)<br>SSI (2029-12-11, est.) |

Supuestos de la simulación: máximo 5 materias por cuatrimestre; se aprueba la cursada de todo lo que se cursa; se aprueba cada final en el primer intento; no hay inscripción a materias nuevas en un cuatrimestre ya empezado; las anuales arrancan en 1C; se respetan 0 cursada(s) y 2 final(es) fijados en el tablero.

### Escenarios (¿y si curso más/menos por cuatrimestre?)

| Materias/cuatrimestre | Graduación | Cuatrimestres |
|---|---|---|
| 3 | 2031-02-10 | 9 |
| 4 | 2030-03-06 | 7 |
| 5 | 2029-12-11 | 7 |

## Objetivos declarados

- ❌ **am2-diciembre** (inalcanzable): la ventana 'dic 2026' ya pasó o es hoy.
- ✅ **f2-febrero** (alcanzable): F2 puede rendir el 2027-02-10 arrancando la preparación el 2027-01-17 (40 h a 2 h/día).

## Electivas

Acumuladas: **0 h** aprobadas — ninguna.

| Nivel | Requeridas | Acumuladas | Falta |
|---|---|---|---|
| 3 | 3 h | 0 h | faltan 3 h |
| 4 | 9 h | 0 h | faltan 9 h |
| 5 | 21 h | 0 h | faltan 21 h |

## Siguiente paso en el sistema de estudio

- **AM2** vive en `materias/analisis-matematico-2/`: usá `/estrategia` y `/plan` ahí para bajar este objetivo (final el 2026-12-22, arrancar el 2026-11-28) a un plan de días concreto.
- **F2** vive en `materias/fisica-2/`: usá `/estrategia` y `/plan` ahí para bajar este objetivo (final el 2027-02-10, arrancar el 2027-01-17) a un plan de días concreto.
- Sin carpeta de materia todavía: SyPN, PdP → `/nueva-materia` cuando arranque la preparación.

## Ajustar el plan a mano

Abrí **`carrera/exports/tablero.html`**: arrastrás cursadas a cuatrimestres y finales a mesas, marcás promociones ✨ y anotás intentos, con validación en vivo. Al exportar te da `plan-manual.json`; guardalo en `carrera/datos/` y volvé a correr `/carrera` para que este plan respete lo que fijaste.

---

*Generado el 2026-12-12 desde `carrera/datos/` (estado.json, correlativas.json, calendario.json, config.json, objetivos.json, plan-manual.json (pins del tablero)). Regenerar con `/carrera`.*
