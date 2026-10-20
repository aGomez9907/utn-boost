# Índice de parciales — Segundo Parcial SSL

> **Para qué sirve:** representación textual curada de los **modelos de segundo parcial** que
> publica la cátedra (Google Doc «SSL - Modelos de Segundo Parcial», carpeta «Modelos de
> segundo parcial (con resolución)» del aula del curso K2051). Son **4 modelos con
> resolución**; no hay parciales reales con fecha. Los diagramas (AFD, AFN de Thompson) no se
> extraen como texto: se marcan `(diagrama en el PDF)`.
>
> **Cómo buscar** (desde esta carpeta, `examenes/`):
> ```bash
> grep -n "#GramaticaLL1" INDICE.md          # transformar a LL(1)
> grep -n "#Primero\|#Siguiente" INDICE.md   # conjuntos PRIMERO / SIGUIENTE
> grep -n "#ErroresSemanticos" INDICE.md     # errores en código C
> grep -n "#Thompson" INDICE.md              # algoritmo de Thompson
> grep -n "^## " INDICE.md                   # listar los modelos
> ```
> **Mantenimiento:** si aparecen parciales reales, sumar su sección con los mismos tags.

## Estructura del examen (estable en los 4 modelos)

**4 ejercicios, 10 puntos.** El orden temático es fijo:

| Ej | Tema | Puntos |
|---|---|---|
| **1** | Scanner, parser y rutinas semánticas (yylval, tabla de símbolos, centinelas, fases) | 2,5 |
| **2** | Gramáticas: pasar a **LL(1)** (factorizar + quitar recursividad izquierda), PRIMERO/SIGUIENTE, parser predictivo | 2–2,5 |
| **3** | Código C: **errores léxicos, sintácticos y semánticos** + **declaraciones** para que una sentencia sea válida | 3 |
| **4** | Algoritmos: **Thompson**, **clausura-ε**, **algoritmo de clases** (minimización), autómata de pila | 2–2,5 |

- **Modelos 1–3:** V/F justificado (Ej. 1 y 4), desarrollo (Ej. 2 y 3).
- **Modelo 4 («Modelo actual»):** **todo multiple choice con 6 opciones (A–F) + justificación**
  en una grilla. Es el formato más probable para 2026.

## Leyenda de tags

**Compilador y fases:** `#FasesCompilacion` `#Scanner` `#Yylval` `#Bison` `#TablaSimbolos`
`#RutinasSemanticas` `#Centinela`

**Gramáticas y parsing:** `#GramaticaLL1` `#Factorizacion` `#RecursividadIzquierda`
`#Primero` `#Siguiente` `#ParserPredictivo` `#Derivaciones` `#ParserLR`

**Código C:** `#ErroresLexicos` `#ErroresSintacticos` `#ErroresSemanticos` `#Declaraciones`
`#Ambitos` `#Const` `#Punteros`

**Autómatas:** `#Thompson` `#ClausuraEpsilon` `#AlgoritmoClases` `#AFP`

**Forma de la consigna:** `#VoF` `#MultipleChoice`

---

## Modelo 4 · «Modelo actual» · `modelos-segundo-parcial_catedra.pdf` (multiple choice A–F)

- **P1.1)** Scanner `[0-9]+ { yylval = atoi(yytext); return NUM; }`: al reconocer `36`, ¿qué devuelve y qué contiene yylval? → #Scanner #Yylval #MultipleChoice
- **P1.2)** Bison `E : E '+' NUM { $$ = $1 + $3; }`: con E=5 y NUM=9, ¿qué valor recibe el E de la izquierda? → #Bison #RutinasSemanticas #MultipleChoice
- **P1.3)** `int x; x = y + 1;` con `y` sin declaración visible: ¿qué tipo de error? → #ErroresSemanticos #TablaSimbolos #MultipleChoice
- **P1.4)** `int t; { float t; t = 2.5; }`: ¿qué declaración se vincula con `t`? → #Ambitos #TablaSimbolos #MultipleChoice
- **P1.5)** Scanner que distingue `!` y `!=` con entrada `!x`: ¿qué hace tras el primer token? → #Scanner #Centinela #MultipleChoice
- **P2.1)** `S → Sc | ab | ad`: ¿qué transformación conserva el lenguaje y es LL(1)? → #GramaticaLL1 #Factorizacion #RecursividadIzquierda #MultipleChoice
- **P2.2)** G: `S → ABd; A → a | ε; B → bB | ε`. Sobre `S ⇒ ABd ⇒ aBd ⇒ abBd ⇒ abd`: derivación por izquierda, LL expande la cima, LR reconstruye derivación por derecha invertida, producción ε no consume. → #Derivaciones #ParserLR #ParserPredictivo #MultipleChoice
- **P2.3)** Misma G: PRIMERO(AB). → #Primero #MultipleChoice
- **P2.4)** Misma G: SIGUIENTE(A). → #Siguiente #MultipleChoice
- **P2.5)** Misma G, LL(1) con pila `B d $` y preanálisis `d`: ¿qué acción? → #ParserPredictivo #Siguiente #MultipleChoice
- **P3.1)** Función `sumar` con `const int base`, `while (n > 0 {` y `base = base + 1`: diagnóstico léxico. → #ErroresLexicos #MultipleChoice
- **P3.2)** Mismo código: qué corrige el error sintáctico. → #ErroresSintacticos #MultipleChoice
- **P3.3)** Mismo código corregido: qué restricción semántica se incumple (modificar un `const`). → #ErroresSemanticos #Const #MultipleChoice
- **P3.4)** `typedef struct {double importe; int unidades;} Item; typedef struct {Item *detalle; double total;} Factura;` con `f->total = items[i].importe * items[i].unidades; f->detalle = &items[i];`: qué declaraciones de `f` e `items` sirven. → #Declaraciones #Punteros #MultipleChoice
- **P4.1)** Thompson para `(a + b)c*`: ¿cuántos estados? → #Thompson #MultipleChoice
- **P4.2)** AFN con `q0 —ε→ q1, q1 —ε→ q3, q1 —a→ q2, q3 —a→ q4, q2 —ε→ q5`: clausura-ε tras consumir `a` desde clausura-ε({q0}). → #ClausuraEpsilon #MultipleChoice
- **P4.3)** Algoritmo de clases: p y q en C0, con `a` van a C1 y C0: ¿qué hacer? → #AlgoritmoClases #MultipleChoice
- **P4.4)** Característica de una transición ε en un autómata de pila. → #AFP #MultipleChoice

**Respuestas de la cátedra:** 1.1 B · 1.2 D · 1.3 C · 1.4 D · 1.5 A · 2.1 A · 2.2 E · 2.3 D · 2.4 B · 2.5 C · 3.1 C · 3.2 A · 3.3 D · 3.4 E · 4.1 B (10 estados) · 4.2 D · 4.3 C · 4.4 D.

## Modelo 3 · `modelos-segundo-parcial_catedra.pdf`

- **P1)** V/F justificado: a) yylval tiene tantos campos como tipos de tokens; b) en C la validación de tipos es en ejecución; c) el scanner puede determinar el tipo de una constante entera; d) los descendentes no manejan recursividad a derecha; e) todo LR infinito del scanner necesita centinela. → #Yylval #RutinasSemanticas #Scanner #Centinela #ParserPredictivo #VoF
- **P2)** `S → abX | acY | a; X → Xc | Xb | a; Y → b | ε`: a) gramática LL(1) equivalente; b) ¿se puede implementar un parser predictivo? → #GramaticaLL1 #Factorizacion #RecursividadIzquierda #ParserPredictivo
- **P3a)** Errores léxicos, sintácticos y semánticos en `void main(float a, int *b){ char _a_[1] = 64; while(i<=10){ printf("%d \n",i); i++;} return 3; return 5;` → #ErroresLexicos #ErroresSintacticos #ErroresSemanticos
- **P3b)** Declaraciones para que `M.contador = R[3] + (*S).entero;` sea válida. → #Declaraciones #Punteros
- **P4)** V/F justificado: a) Thompson puede dar cantidad impar de estados; b) clausuras-ε de dos estados distintos siempre disjuntas; c) algoritmo de clases sobre un AFD dado devuelve el mismo AFD (diagrama en el PDF). → #Thompson #ClausuraEpsilon #AlgoritmoClases #VoF

## Modelo 2 · `modelos-segundo-parcial_catedra.pdf`

- **P1)** V/F justificado: a) yylval es compartida por scanner y parser; b) el scanner usa la tabla de símbolos para guardar nombres y tipos de variables declaradas; c) el análisis sintáctico empieza al terminar el léxico; d) factorizar garantiza LL(1); e) los LR de operadores de C necesitan centinela. → #Yylval #TablaSimbolos #FasesCompilacion #Factorizacion #Centinela #VoF
- **P2)** `S → abY | Xba | a; Y → Yc | a; X → aY | ε`: a) gramática LL(1) equivalente (ojo: PRIMERO(X) choca con `a`); b) ¿parser predictivo? → #GramaticaLL1 #Factorizacion #RecursividadIzquierda #Primero #ParserPredictivo
- **P3a)** Errores en `int iterador(){ int i,j,k = 0; while(i<=10){ int x = i; i++; --j;} return x; ;};` → #ErroresSintacticos #ErroresSemanticos #Ambitos
- **P3b)** Declaraciones para `M.medidas.ancho = S.medidas.ancho + talla[3];` → #Declaraciones
- **P4)** V/F: a) el algoritmo de clases elimina los estados inalcanzables; b) en un AFN de Thompson el «hacia» del estado inicial puede ser vacío para todo carácter; c) Thompson para `((a+b)*)*` tiene el doble de estados que para `(a+b)*`; AFD mínimo. → #AlgoritmoClases #Thompson #VoF

## Modelo 1 · `modelos-segundo-parcial_catedra.pdf`

- **P1)** V/F justificado: a) el parser llama a `yylex()` y consulta el valor en «la columna yylval de la tabla de símbolos»; b) las validaciones semánticas usan gramáticas sensibles al contexto; c) scanner y parser se comunican por la tabla de símbolos; d) las validaciones semánticas se hacen al terminar el léxico y el sintáctico; e) los literales cadena necesitan centinela. → #Yylval #TablaSimbolos #RutinasSemanticas #FasesCompilacion #Centinela #VoF
- **P2)** `S → baY | acX | a; X → Xa | Xb | a; Y → b | ε`: a) LL(1) equivalente paso a paso; b) ¿parser predictivo? → #GramaticaLL1 #Factorizacion #RecursividadIzquierda #ParserPredictivo
- **P3a)** Errores en `int sumador(){ int i,j = 0; while(j<=10){ int x = i; j++;} i +=x ; return i;;` → #ErroresSintacticos #ErroresSemanticos #Ambitos
- **P3b)** Declaraciones para `M.acumulador = R.contador[3] + *S;` → #Declaraciones #Punteros
- **P4)** V/F: a) el algoritmo de clases puede eliminar el estado de rechazo por equivalencia con otro no final; b) la clausura del estado inicial de un AFN de Thompson tiene siempre tres estados; c) Thompson para `((ab)*)*` tiene el doble de estados que para `(ab)*`; AFD mínimo. → #AlgoritmoClases #ClausuraEpsilon #Thompson #VoF

---

## Índice inverso: tema → modelos

| Tag | Modelos (de 4) |
|---|---|
| `#GramaticaLL1` `#Factorizacion` `#RecursividadIzquierda` | **4/4** (1, 2, 3, 4) |
| `#ParserPredictivo` | **4/4** |
| `#Thompson` | **4/4** |
| `#AlgoritmoClases` | **4/4** |
| `#Centinela` | **4/4** |
| `#ErroresSemanticos` / `#ErroresSintacticos` | **4/4** |
| `#Declaraciones` | **4/4** |
| `#Yylval` | **4/4** |
| `#TablaSimbolos` | 3/4 (1, 2, 4) |
| `#ClausuraEpsilon` | 3/4 (1, 3, 4) |
| `#Ambitos` | 3/4 (1, 2, 4) |
| `#Punteros` | 3/4 (1, 3, 4) |
| `#FasesCompilacion` | 2/4 (1, 2) |
| `#RutinasSemanticas` | 3/4 (1, 3, 4) |
| `#ErroresLexicos` | 2/4 (3, 4) |
| `#Primero` / `#Siguiente` | 2/4 · 1/4 (explícitos en 2 y 4) |
| `#Derivaciones` `#ParserLR` `#AFP` `#Bison` `#Const` | 1/4 (solo el modelo actual) |

## Problemas reciclados

- **«Thompson para ((X)\*)\* tiene el doble de estados que para (X)\*» (falso: solo suma 2):** Modelo 1 ≈ Modelo 2.
- **Pasar a LL(1) una gramática con prefijo común en S y recursividad izquierda en otro no terminal:** los 4 modelos, con la misma receta (factorizar → quitar recursividad izquierda → verificar PRIMERO disjuntos).
- **«¿Los LR necesitan centinela?»** (literales cadena no; operadores sí): Modelos 1, 2 y 3.
- **Errores en una función C con variable declarada dentro de un `while` y usada afuera:** Modelos 1 y 2.
- **Declaraciones para una asignación con `.`, `[]` y `*`/`->`:** los 4 modelos.

---

_Índice generado el 2026-10-20 a partir del Google Doc «SSL - Modelos de Segundo Parcial»
(4 modelos con resolución), exportado a `modelos-segundo-parcial_catedra.pdf`._
