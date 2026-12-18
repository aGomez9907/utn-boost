# Plan de carrera — Ingeniería en Sistemas de Información

> Plan K23 (Sistemas) · Generado el **2026-12-18** · Motor `tools/planificador` v2.0.
> Documento REGENERABLE: se rehace con `/carrera` (no editar a mano).

## Hoy

- **Cursando:** SSOO
- **Con final pendiente (regularizadas):** DdS, F2, PdP, SyPN
- **Se podría anotar ya (cumple correlativas):** AN, BD, ELEC3_1, ELEC4_1, ELEC4_2, ELEC5_1, ELEC5_2, ELEC5_3, ELEC5_4, Sim

## Regularidades e intentos de final

La regularidad **no vence** en este reglamento. Lo que sí corre: cada final desaprobado suma un intento y al 4º hay que **recursar**; y cuanto más vieja la cursada, más olvidado el contenido.

| Materia | Cursada en | Hace | Intentos de final | Situación |
|---|---|---|---|---|
| SyPN | 2023 | ~3 años | 0 de 4 | 🟢 |
| F2 | 2019 | ~7 años | 0 de 4 | 🟠 contenido de hace 7 años: refrescar antes de rendir |
| PdP | 2025 | ~1 años | 0 de 4 | 🟢 |
| DdS | 2026 | ~0 años | 0 de 4 | 🟢 |

## Plan de finales

| Ventana | Fecha | Materia | Prepará desde | Carga | Score | Origen |
|---|---|---|---|---|---|---|
| dic 2026 | **2026-12-22** | SyPN — Sistemas y Procesos de Negocio | 2026-11-25 | 45 h (~27 días) | 69 | sugerido |
| feb 2027 | **2027-02-10** | F2 — Física II | 2027-01-17 | 40 h (~24 días) | 56.5 | 📌 fijado |
| feb 2027 | **2027-02-22** | PdP — Paradigmas de Programación | 2027-01-29 | 40 h (~24 días) | 55.9 | sugerido |
| feb 2027 | **2027-03-06** | DdS — Desarrollo de Software | 2027-02-13 | 35 h (~21 días) | 46.9 | sugerido |

- Sin ventana asignada todavía: SSOO (cargá más ventanas en `calendario.json` o entran en la proyección).

### Conflictos detectados

- 🔴 **preparacion-solapada** (F2 + PdP): la preparación de F2 y la de PdP se pisan 13 días: necesitarías ~4 h/día en ese tramo.
  - Sugerencia: empezá F2 antes o corré PdP de ventana.
- 🔴 **preparacion-solapada** (PdP + DdS): la preparación de PdP y la de DdS se pisan 10 días: necesitarías ~4 h/día en ese tramo.
  - Sugerencia: empezá PdP antes o corré DdS de ventana.
- 🔴 **arranque-tardio** (SyPN): SyPN necesita ~27 días de preparación y quedan 4 hasta el 2026-12-22.
  - Sugerencia: subí a ~11.2 h/día o pasalo de ventana.

## Qué preparar primero (ranking explicado)

| # | Materia | Score | Urgencia | Impacto | Proximidad | Esfuerzo |
|---|---|---|---|---|---|---|
| 1 | **SyPN** | **69** | 12.5 | 28 | 24.7 | 3.8 |
| 2 | **F2** | **56.5** | 25 | 5.2 | 21.3 | 5 |
| 3 | **PdP** | **55.9** | 4.2 | 26.2 | 20.5 | 5 |
| 4 | **DdS** | **46.9** | 0 | 21 | 19.7 | 6.2 |
| 5 | **SSOO** | **25.8** | 5 | 15.8 | 0 | 5 |

<details><summary>Desglose completo de cada score</summary>

**SyPN** → 69/100

- urgencia (peso 0.25): regularizada hace ~3 años (2023): contenido a refrescar → aporta 12.5
- impacto (peso 0.35): 1 inmediatas, 1 directas, 11 aguas abajo → DSI → aporta 28
- proximidad (peso 0.25): final el 2026-12-22 (en 4 días) → aporta 24.7
- esfuerzo (peso 0.15): 45 h estimadas (default por nivel 1 (config.json)) → aporta 3.8

**F2** → 56.5/100

- urgencia (peso 0.25): regularizada hace ~7 años (2019): contenido a refrescar → aporta 25
- impacto (peso 0.35): 0 inmediatas, 1 directas, 1 aguas abajo → aporta 5.2
- proximidad (peso 0.25): final el 2027-02-10 (en 54 días) → aporta 21.3
- esfuerzo (peso 0.15): 40 h estimadas (default por nivel 2 (config.json)) → aporta 5

**PdP** → 55.9/100

- urgencia (peso 0.25): regularizada hace ~1 años (2025): contenido a refrescar → aporta 4.2
- impacto (peso 0.35): 0 inmediatas, 3 directas, 9 aguas abajo → aporta 26.2
- proximidad (peso 0.25): final el 2027-02-22 (en 66 días) → aporta 20.5
- esfuerzo (peso 0.15): 40 h estimadas (default por nivel 2 (config.json)) → aporta 5

**DdS** → 46.9/100

- urgencia (peso 0.25): regularizada hace ~0 años (2026): contenido a refrescar → aporta 0
- impacto (peso 0.35): 0 inmediatas, 4 directas, 4 aguas abajo → aporta 21
- proximidad (peso 0.25): final el 2027-03-06 (en 78 días) → aporta 19.7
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
| **2C 2026 *(en curso)*** | SSOO | SSOO | SyPN (2026-12-22)<br>📌 F2 (2027-02-10)<br>PdP (2027-02-22)<br>DdS (2027-03-06) |
| **1C 2027** | AN, BD, DSI, RD, Sim | AN, BD, DSI, RD, Sim | SSOO (2027-05-19, est.)<br>DSI (2027-07-27, est.) |
| **2C 2027** | AdmSI, ELEC3_1, ELEC4_1, IO, IyCS | AdmSI, ELEC3_1, ELEC4_1, IO, IyCS | AN (2027-09-22, est.)<br>AdmSI (2027-12-01, est.)<br>BD (2027-12-11, est.)<br>RD (2027-12-22, est.)<br>IyCS (2028-02-10, est.)<br>Sim (2028-02-22, est.)<br>IO (2028-03-06, est.) |
| **1C 2028** | CdD, ELEC4_2, ELEC5_1, ELEC5_2, PFinal | CdD, ELEC4_2, ELEC5_1, ELEC5_2 | ELEC4_1 (2028-05-19, est.)<br>ELEC3_1 (2028-07-13, est.)<br>CdD (2028-07-27, est.) |
| **2C 2028** | ELEC5_3, ELEC5_4, IA, PFinal, TpA | ELEC5_3, ELEC5_4, IA, PFinal, TpA | ELEC5_1 (2028-09-22, est.)<br>ELEC5_2 (2028-12-01, est.)<br>ELEC5_3 (2028-12-11, est.)<br>ELEC5_4 (2028-12-22, est.)<br>IA (2029-02-10, est.)<br>PFinal (2029-02-22, est.)<br>ELEC4_2 (2029-03-06, est.) |
| **1C 2029** | GG, PPS, SG, SSI | GG, PPS, SG, SSI | TpA (2029-05-19, est.)<br>GG (2029-07-27, est.) |
| **2C 2029** | — | — | PPS (2029-09-22, est.)<br>SG (2029-12-01, est.)<br>SSI (2029-12-11, est.) |

Supuestos de la simulación: máximo 5 materias por cuatrimestre; se aprueba la cursada de todo lo que se cursa; se aprueba cada final en el primer intento; no hay inscripción a materias nuevas en un cuatrimestre ya empezado; las anuales arrancan en 1C; se respetan 0 cursada(s) y 1 final(es) fijados en el tablero.

### Escenarios (¿y si curso más/menos por cuatrimestre?)

| Materias/cuatrimestre | Graduación | Cuatrimestres |
|---|---|---|
| 3 | 2031-02-10 | 9 |
| 4 | 2030-03-06 | 7 |
| 5 | 2029-12-11 | 7 |

## Objetivos declarados

- ✅ **am2-diciembre** (alcanzable): AM2 ya está aprobada.
- ✅ **f2-febrero** (alcanzable): F2 puede rendir el 2027-02-10 arrancando la preparación el 2027-01-17 (40 h a 2 h/día).

## Electivas

Acumuladas: **0 h** aprobadas — ninguna.

| Nivel | Requeridas | Acumuladas | Falta |
|---|---|---|---|
| 3 | 3 h | 0 h | faltan 3 h |
| 4 | 9 h | 0 h | faltan 9 h |
| 5 | 21 h | 0 h | faltan 21 h |

## Siguiente paso en el sistema de estudio

- **F2** vive en `materias/fisica-2/`: usá `/estrategia` y `/plan` ahí para bajar este objetivo (final el 2027-02-10, arrancar el 2027-01-17) a un plan de días concreto.
- Sin carpeta de materia todavía: SyPN, PdP, DdS → `/nueva-materia` cuando arranque la preparación.

## Ajustar el plan a mano

Abrí **`carrera/exports/tablero.html`**: arrastrás cursadas a cuatrimestres y finales a mesas, marcás promociones ✨ y anotás intentos, con validación en vivo. Al exportar te da `plan-manual.json`; guardalo en `carrera/datos/` y volvé a correr `/carrera` para que este plan respete lo que fijaste.

---

*Generado el 2026-12-18 desde `carrera/datos/` (estado.json, correlativas.json, calendario.json, config.json, objetivos.json, plan-manual.json (pins del tablero)). Regenerar con `/carrera`.*
