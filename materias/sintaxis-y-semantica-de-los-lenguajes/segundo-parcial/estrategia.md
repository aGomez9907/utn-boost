# Estrategia Segundo Parcial — Sintaxis y Semántica de los Lenguajes

> **Examen:** lunes **2026-10-26** · hoy martes 2026-10-20 → quedan **6 días**, a **~2 h por
> día** (≈ 12 h en total).
> **Punto de partida declarado:** 1P aprobado con 9; para el 2P, sin práctica registrada.
> **Fuentes analizadas:** `examenes/INDICE.md` — **4 modelos de segundo parcial con
> resolución** publicados por la cátedra (no hay parciales reales con fecha). Apuntes
> `apuntes/md/`: **ninguno**. Material: apuntes y libro Muchnik del aula del curso, y la
> plataforma syntaxlearn (cuestionarios por tema).

---

## 0. Cómo leer este documento

1. Estructura del examen · 2. Frecuencia por tema · 3. Material · 4. Plan de 6 días ·
5. Banco de problemas · 6. Checklist teórico.

**Diagnóstico en una línea:** el 2P es **muy predecible** — siempre los mismos 4 ejercicios
en el mismo orden, y la mitad del puntaje (Ej. 2 y Ej. 3) son **recetas mecánicas**
(pasar a LL(1), encontrar errores en C, escribir declaraciones); la brecha es que no hay
práctica hecha, así que el tiempo va entero a resolver los modelos sin mirar y corregir con
la resolución.

---

## 1. Estructura del examen

| Ej | Tema | Puntos | Qué hay que saber hacer |
|---|---|---|---|
| **1** | Scanner, parser y rutinas semánticas | 2,5 | V/F o MC conceptual: yylval, tabla de símbolos, centinela, quién hace qué en cada fase |
| **2** | Gramáticas | 2–2,5 | **Receta LL(1):** factorizar, quitar recursividad izquierda, PRIMERO/SIGUIENTE, tabla/acciones del parser predictivo |
| **3** | Código C | **3** | **Clasificar errores** léxicos / sintácticos / semánticos, y **escribir declaraciones** para que una sentencia sea válida |
| **4** | Algoritmos | 2–2,5 | Thompson (contar estados), clausura-ε, algoritmo de clases, transición ε del AFP |

**Formato más probable:** el **Modelo 4** (el que la cátedra marca como «actual») es **todo
multiple choice A–F con justificación**. Los Modelos 1–3 son V/F + desarrollo. Practicá con
los dos estilos: si sabés hacer el desarrollo, el multiple choice sale solo.

---

## 2. Frecuencia por tema (4 modelos)

| # | Tema | Modelos | % | Prioridad |
|---|---|---|---|---|
| 1 | **Pasar una gramática a LL(1)** (factorizar + recursividad izquierda) | 4/4 | 100 % | 🔴 |
| 2 | **Errores léxicos / sintácticos / semánticos en código C** | 4/4 | 100 % | 🔴 |
| 3 | **Declaraciones** para una sentencia con `.`, `[]`, `*`, `->` | 4/4 | 100 % | 🔴 |
| 4 | **Thompson** (cantidad de estados, construcción) | 4/4 | 100 % | 🔴 |
| 5 | **Algoritmo de clases** (minimización de AFD) | 4/4 | 100 % | 🔴 |
| 6 | **yylval** y comunicación scanner–parser | 4/4 | 100 % | 🔴 |
| 7 | **Centinela** (qué lenguajes regulares lo necesitan) | 4/4 | 100 % | 🔴 |
| 8 | Clausura-ε | 3/4 | 75 % | 🟠 |
| 9 | Tabla de símbolos y ámbitos | 3/4 | 75 % | 🟠 |
| 10 | Rutinas semánticas (validación de tipos, $$ $1 $3) | 3/4 | 75 % | 🟠 |
| 11 | PRIMERO / SIGUIENTE explícitos | 2/4 | 50 % | 🟠 |
| 12 | Fases de compilación (¿en paralelo o en secuencia?) | 2/4 | 50 % | 🟠 |
| 13 | Derivaciones por izquierda/derecha, LL vs LR, AFP | 1/4 (modelo actual) | 25 % | 🟡 (pero es el formato nuevo) |

**Lectura del patrón:** el **núcleo duro** son las recetas del Ej. 2 (LL(1)) y el Ej. 3
(errores + declaraciones): 5–5,5 puntos sobre 10 que salen practicando el procedimiento. El
Ej. 4 suma Thompson y clases, que también son mecánicos. El Ej. 1 es conceptual y se
repite muchísimo entre modelos (yylval, tabla de símbolos, centinela).

---

## 3. Material (no hay apuntes propios)

| Tema | Dónde estudiarlo |
|---|---|
| LL(1), PRIMERO y SIGUIENTE | Aula: «Gramática LL(1), conjunto primero y siguiente (Santiago Boero)» · Muchnik Vol. 2 |
| Errores léxicos / sintácticos / semánticos | Aula: «Tipos de errores — tabla resumen» y «Tipos de errores (Santiago Boero)» |
| Declaraciones, punteros, structs | Aula: «Punteros de C», «Arreglos de C», BNF de declaraciones en C |
| Thompson, clausura-ε, clases | Muchnik Vol. 3 (algoritmos) · syntaxlearn: editor de autómatas |
| yylval, scanner–parser, tabla de símbolos | Aula: «Apunte — Integración de Flex y Bison», «Implementación de una tabla de símbolos» |
| Autoevaluación | syntaxlearn → Cuestionarios por tema |

---

## 4. Plan de 6 días (inicial — el vivo es `plan.md`)

Ver [`plan.md`](plan.md).

---

## 5. Banco de problemas tipo

| Tema | Practicar con |
|---|---|
| LL(1) simple (factorizar + recursividad izquierda) | Modelo 1 P2, Modelo 3 P2 |
| LL(1) con trampa (PRIMERO de un no terminal choca con otra alternativa) | **Modelo 2 P2** |
| PRIMERO / SIGUIENTE / acción del parser LL(1) | Modelo 4 P2.3–2.5 |
| Errores en código C | Modelo 1 P3a, Modelo 2 P3a, Modelo 3 P3a, Modelo 4 P3.1–3.3 |
| Declaraciones | Modelo 1 P3b, Modelo 2 P3b, Modelo 3 P3b, Modelo 4 P3.4 |
| Thompson (contar estados) | Modelo 1 P4c, Modelo 2 P4c, Modelo 4 P4.1 |
| Algoritmo de clases | Modelo 3 P4c, Modelo 2 P4a, Modelo 4 P4.3 |
| V/F de scanner/parser | Modelos 1, 2 y 3 P1 |

### 🙈 Reservado a ciegas

- **Modelo 4 completo** → simulacro del domingo 25/10 (es el formato «actual»). No lo
  mires antes; `/simulacro` no debe usar sus ítems.

---

## 6. Checklist teórico — tenés que poder ESCRIBIRLO

- [ ] Receta LL(1): factorizar prefijos comunes, eliminar recursividad izquierda (`A → Aα | β` ⇒ `A → βA'`, `A' → αA' | ε`), verificar PRIMERO disjuntos por alternativa.
- [ ] Calcular PRIMERO y SIGUIENTE (ε nunca está en SIGUIENTE; si lo que sigue es anulable, se agrega SIGUIENTE del lado izquierdo).
- [ ] Parser predictivo: con el preanálisis elegir la producción; una producción ε no consume entrada.
- [ ] Error léxico vs sintáctico vs semántico, con un ejemplo de cada uno (léxico: carácter que no forma ningún token; sintáctico: estructura mal formada, falta `)` o `}`; semántico: variable sin declarar, modificar un `const`, tipos incompatibles, uso fuera de su ámbito).
- [ ] yylval: variable compartida scanner → parser con el valor semántico del token; `yylex()` devuelve el código del token.
- [ ] Tabla de símbolos: la llenan las rutinas semánticas (no el scanner); se consulta respetando ámbitos.
- [ ] Centinela: necesario cuando no se sabe si el lexema terminó sin mirar el carácter siguiente (identificadores, números, operadores como `+` / `++`); no hace falta en literales cadena.
- [ ] Las fases (léxica, sintáctica, semántica) corren **en paralelo**, orquestadas por el parser.
- [ ] Thompson: cada símbolo aporta 2 estados, cada unión 2, cada clausura de Kleene 2, la concatenación 0 → siempre cantidad par.
- [ ] Clausura-ε y «hacia»; algoritmo de clases (separar si con algún símbolo van a clases distintas).
- [ ] Transición ε de un AFP: cambia de estado y opera la pila sin consumir entrada.

---

## Anexo A — Equivalencias

No hay exámenes repetidos: son 4 modelos distintos.

---

_Generado el 2026-10-20 a partir de `examenes/INDICE.md` (4 modelos de segundo parcial con
resolución) y `apuntes/md/` (vacía)._
