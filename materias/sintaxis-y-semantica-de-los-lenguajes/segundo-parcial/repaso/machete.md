# Machete — Segundo Parcial SSL (2026-10-26)

> Sale **solo** de las resoluciones de la cátedra de los Modelos 1, 2 y 3. El Modelo 4 no se
> usó, porque queda para practicar con reloj.

---

## Ej. 1 · Scanner, parser y rutinas semánticas (2,5 p) — frases que se repiten

| Afirmación típica | V/F | Justificación de la cátedra |
|---|---|---|
| yylval es una «columna» de la tabla de símbolos | **F** | Es una **variable compartida** scanner ↔ parser. El scanner la escribe, el parser la lee (pseudovariables `$1`, `$3`…). |
| yylval tiene tantos campos como tipos de token | **F** | Tiene los campos que hagan falta. Ej.: todas las constantes numéricas → solo un campo `int` y uno `float`. |
| Scanner y parser se comunican por la tabla de símbolos | **F** | Se comunican con `yylex()`, que devuelve un **entero = número de token**, y con **yylval**, que lleva el valor semántico. |
| El scanner guarda en la TS los nombres y tipos de las variables declaradas | **F** | El scanner no reconoce declaraciones. Las cargan las **rutinas semánticas** cuando el parser reconoce una declaración. |
| El sintáctico arranca cuando termina el léxico / lo semántico se valida al final | **F** | Las fases corren **en paralelo**, orquestadas por el **parser**, que le pide tokens al scanner y dispara las rutinas semánticas. |
| Las validaciones semánticas usan gramáticas sensibles al contexto | **F** | Usan **rutinas semánticas + tabla de símbolos**, que complementan la GIC. Una GSC no es práctica. |
| En C la validación de tipos se hace en ejecución | **F** | Se hace en **compilación**, en el análisis semántico (3ª etapa del análisis). |
| El scanner puede determinar el tipo de una constante entera | **V** | La categoría léxica ya dice que es `int`; no hace falta contexto ni TS. |
| Los descendentes no manejan recursividad **a derecha** | **F** | No manejan recursividad **a izquierda**; por eso se la transforma a derecha. |
| Factorizar garantiza una gramática LL(1) | **F** | Es necesario pero **no suficiente**. Contraejemplo: `S → aa \| ab \| Sb` → `S → aT \| Sb`, `T → a \| b`, que sigue con recursividad izquierda. |
| Los literales cadena necesitan centinela | **F** | Terminan al leer la **comilla de cierre** (sin escape previo). |
| Los operadores de C necesitan centinela | **V** | `+` necesita mirar el siguiente carácter para distinguirse de `++` y `+=`. |
| «En **todos** los LR infinitos hace falta centinela» | **F** | Contraejemplo: los literales cadena. |

**Truco V/F:** si la frase dice «siempre», «todos» o «garantiza», buscá un contraejemplo.

---

## Ej. 2 · Gramáticas (2 p) — receta LL(1)

1. **Factorizar** en S (o donde haya alternativas que arranquen igual):
   `A → αβ1 | αβ2 | α` ⟹ `A → αA'`, `A' → β1 | β2 | ε`.
2. **Quitar la recursividad a izquierda**:
   `A → Aα1 | Aα2 | β` ⟹ `A → βA'`, `A' → α1A' | α2A' | ε` («arranque y luego repeticiones»).
3. **Verificar los PRIMERO** de las alternativas de cada no terminal: tienen que ser disjuntos.
   - **Trampa (Modelo 2):** si una alternativa empieza con un no terminal (`Xba`), calculá PRIMERO(X). Si choca con otra alternativa, **reemplazá X adentro de S** y volvé a factorizar.
4. **(b) ¿Parser predictivo?** «Sí: la gramática es LL(1), sin ambigüedades; con el próximo token se determina inequívocamente qué producción aplicar.»

> La cátedra exige **mostrar cada paso con su nombre** (1° factorización, 2° recursividad,
> 3° verificación). Dar solo la gramática final no alcanza.

**Chequeo de que se conserva el lenguaje:** leé cada no terminal como expresión regular
antes y después; tiene que dar lo mismo. Ejemplo: `X → Xa | Xb | a` = `a(a|b)*` = `X → aZ`, `Z → aZ | bZ | ε`.

---

## Ej. 3 · Código C (3 p)

### a) Errores léxicos, sintácticos y semánticos — el formato que usa la cátedra

1. **Léxico.** En los **4 modelos nunca hubo** un error léxico; en el formato actual se pregunta
   el «diagnóstico léxico» con opciones que hacen pasar errores sintácticos por léxicos (una
   `)` que falta **no** es léxica). Se justifica **listando las categorías léxicas**:
   - IDENTIFICADORES = {…} · PALABRAS RESERVADAS = {int, while, return…}
   - CARACTERES DE PUNTUACIÓN / OPERADORES = { ( ) { } [ ] ; , = += ++ -- <= * }
   - CONSTANTES ENTERAS **OCTALES** = {0} ← ¡el `0` es octal! · DECIMALES = {10, 64…}
   - LITERALES CADENA = {"%d \n"}
   - Habría error léxico solo si un lexema no encaja en ninguna categoría léxica (p. ej. un
     carácter como `@` o un literal cadena sin la comilla de cierre). _Ejemplos generales, no
     salen de los modelos._
2. **Sintáctico** = estructura, secuencia de tokens:
   - Falta la **llave de cierre** de la función. Con un AFP, en la cima de la pila queda esperando `}`.
   - `char a[1] = 64;` → el inicializador de un arreglo va **entre llaves**. La cátedra lo cuenta como restricción **sintáctica**.
   - `;;` o `;}` **no** son error: el `;` extra es una **sentencia de expresión vacía**.
   - Si no hay errores, se justifica listando las estructuras: definición de función, declaración, `while`, sentencia de expresión, `return`…
3. **Semántico** = contexto, tabla de símbolos:
   - Variable **no declarada** (`i` usada sin declarar).
   - Variable usada **fuera de su ámbito** (`x` declarada dentro del `while` y usada afuera).
   - Función **no declarada** (`printf` sin `#include <stdio.h>`).
   - **No** son errores, como mucho **warnings**: variable sin inicializar, o `return 3;` en una función `void`.

### b) Declaraciones — leer la sentencia operador por operador

| Ves | Declarás |
|---|---|
| `M.campo` | `M` es una variable **struct** con `campo` |
| `M.a.b` | struct anidado: `M` tiene un campo `a`, que es struct con `b` |
| `R[3]` | arreglo de **al menos 4** elementos: `int R[4];` |
| `R.contador[3]` | struct con un campo arreglo: `int contador[4];` |
| `*S` | `S` es **puntero**: `int *S;` |
| `(*S).campo` o `S->campo` | `S` es **puntero a struct** |

Usá tipos compatibles con la operación (todo `int` si hay `+`).

**Modelo de respuesta** (M1: `M.acumulador = R.contador[3] + *S;`):

```c
typedef struct { int acumulador; int contador[4]; } est;
est M, R;
int *S;
```

---

## Ej. 4 · Algoritmos (2,5 p)

**Thompson — contar estados:**

| Pieza | Estados que agrega |
|---|---|
| un símbolo (o la ER nula) | **2** |
| unión `+` | **+2** (nuevo inicial y nuevo final) |
| clausura de Kleene `*` | **+2** |
| concatenación | **0** (solo une con ε) |

- ⇒ **siempre una cantidad par** de estados. «Puede ser impar» → F.
- `(X)*` → `((X)*)*` agrega **solo 2**, así que **no** duplica.
  - `(ab)*` = 6 estados → `((ab)*)*` = 8.
  - `(a+b)*` = 8 estados → `((a+b)*)*` = 10.
- AFD mínimo «por lógica»:
  - `(a+b)*` es el lenguaje universal → **1 estado** con bucle.
  - `(ab)*` → **2 estados**.

**Clausura-ε y hacia:**
- «La clausura del estado inicial tiene siempre 3 estados» → **F**. Con la ER `a`, clausura-ε(q0) = {q0}.
- «Las clausuras de dos estados distintos son siempre disjuntas» → **F**. Si q7 →ε q8, entonces q8 está en las dos.
- «El hacia del estado inicial puede ser vacío para todo símbolo» → **V**. Pasa en `a+b` y en `a*`: del inicial solo salen ε.

**Algoritmo de clases (minimización):**
1. Tabla de transiciones.
2. Separar finales y no finales.
3. **Equivalencia inmediata:** filas idénticas → queda uno.
4. **Equivalencia por clases:** dos estados son equivalentes si con cada símbolo van a la **misma clase**; si no, se separan. Se repite hasta que no cambie nada.

Frases típicas:
- «Puede eliminar el estado de rechazo» → **F**: es único, así que no es equivalente a ninguno. Solo se podría si hubiera más de un estado de rechazo.
- «Elimina los inalcanzables» → **F**: solo los elimina si son equivalentes a otro estado.

---

*Generado el 2026-10-25 a partir de las resoluciones de la cátedra de los Modelos 1, 2 y 3
(`examenes/modelos-segundo-parcial_catedra.pdf`) y de `estrategia.md` §6.*
