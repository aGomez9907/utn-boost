# Índice de parciales — Primer Parcial SO

> **Para qué sirve:** este archivo es la **única representación textual** de los primeros
> parciales de Sistemas Operativos. La fuente de esta primera carga no son PDFs sino las
> preguntas teóricas transcriptas en un Notion público de estudiantes
> (<https://s4n7i29.notion.site/Primer-Parcial-e88b16453e25830a8ed2819db776305a>, sección
> «Preguntas Respondidas»). Acá quedan **sólo los enunciados** (las respuestas del Notion
> no se copian). Para cualquier análisis (frecuencias, simulacros) se grepea **este archivo**.
>
> **Cómo buscar** (desde esta carpeta, `examenes/`):
> ```bash
> grep -n "#Deadlock" INDICE.md             # todo lo de deadlock (condiciones, prevención, evasión, detección)
> grep -n "#PrevencionDeadlock" INDICE.md   # el tema más reciclado del dataset
> grep -n "#CondicionCarrera" INDICE.md     # condición de carrera / sección crítica
> grep -n "#VoF" INDICE.md                  # todos los verdadero/falso
> grep -n "^## " INDICE.md                  # listar las 19 instancias
> grep -n "RECICLADO" INDICE.md             # preguntas repetidas entre instancias
> ```
> **Mantenimiento:** al agregar un parcial nuevo (PDF, foto o texto), sumá su sección con
> los mismos tags y actualizá el índice inverso y la lista de reciclados del final.

## Qué hay y qué falta

- **Hay:** la parte **teórica** de **19 instancias** del 1P (2023 → 2025): turnos mañana
  (`TM`) y tarde (`TT`) de cada cuatrimestre y sus recuperatorios (`R1`, `R2`).
- **Falta:** la parte **práctica** (ejercicios de planificación con diagrama, semáforos,
  banquero…) — la fuente no la trae. Hay que conseguirla de otros exámenes.
- **Fechas:** la fuente identifica cada examen por cuatrimestre y turno, no por día. Las
  secciones se nombran por instancia (`1C2023 · TM`) en orden cronológico aproximado.
- **Enunciados faltantes:** 6 preguntas figuran en la fuente sólo por su código, remitidas a
  un cuadro comparativo (se marcan `[enunciado no transcripto en la fuente]` con el tema que
  cubre el cuadro).

## Estructura observada del teórico

- **2023 → 1C2025:** **5 preguntas** numeradas `1T…5T`; algunas se parten en dos V/F
  (`A`/`B`) que se justifican. Orden por posición muy estable en 2023–2024:
  **1 arquitectura** (interrupciones, modos, syscalls) → **2 procesos e hilos** →
  **3 planificación** → **4 sincronización** → **5 deadlock**. En **1C2025** el orden se
  mezcla (el tema no es fijo por número, pero siguen entrando los 5 bloques).
- **2C2025 (formato nuevo):** **7–8 multiple choice** (`TX`, en el mismo orden temático) +
  **3 preguntas a desarrollar** (`TJ`), que caen siempre en planificación/arquitectura,
  sincronización y **deadlock**.

## Leyenda de tags

**Arquitectura y SO:** `#Interrupciones` `#ModosEjecucion` `#Syscalls` `#CambioContexto`
`#EntradaSalida` `#ArquitecturaSO`

**Procesos e hilos:** `#Procesos` `#EstadosProceso` `#ImagenProceso` `#Hilos`
`#ProcesosVsHilos` `#Jacketing`

**Planificación:** `#Planificadores` `#AlgoritmosPlanificacion` `#Desalojo` `#Starvation`
`#ColasMultinivel`

**Sincronización:** `#CondicionCarrera` `#SeccionCritica` `#Semaforos` `#EsperaActiva`
`#InversionPrioridades`

**Deadlock:** `#Deadlock` `#CondicionesDeadlock` `#PrevencionDeadlock` `#EvasionDeadlock`
`#DeteccionDeadlock` `#Livelock`

**Transversales (forma de la consigna):** `#VoF` (verdadero/falso justificando)
`#MultipleChoice` `#Diseno` (proponer algoritmo/arquitectura para un escenario)
`#Pseudocodigo` (pide escribir o analizar pseudocódigo) `#CuadroComparativo` (se responde
con una comparación en ejes)

> Convención: teóricos `- **Tn)** enunciado → #Tag #Tag`; los V/F partidos, `**TnA)**` /
> `**TnB)**`; en 2C2025, multiple choice `**MCn)**` con las opciones separadas por « · » y
> desarrollo `**Dn)**`. El código original de la fuente (p. ej. `P1-1C2023TM-3T`) queda en
> el encabezado de cada sección para poder cruzarlo con el Notion.

---

## 1C2023 · TM  ·  `P1-1C2023TM-*`

- **T1)** Describa en detalle qué ocurre cuando un proceso ejecuta una llamada al sistema. ¿Qué ocurre si llega una interrupción mientras se ejecuta la rutina de la llamada al sistema? → #Syscalls #Interrupciones #ModosEjecucion #CambioContexto
- **T2A)** V/F: Realizar un cambio de proceso entre procesos que implementan ULTs no requiere cambiar a modo kernel ya que el cambio entre ULTs se realiza en modo usuario. → #Hilos #CambioContexto #ModosEjecucion #VoF
- **T2B)** V/F: En sistemas multiprocesador es más performante utilizar KLTs en lugar de ULTs. → #Hilos #VoF
- **T3)** Proponga un algoritmo de planificación de corto plazo (detallando, si fuera necesario, cantidad de colas, transiciones, estimaciones, quantum, etc.) que busque optimizar el tiempo de espera promedio de los procesos ordinarios del sistema, pero que ejecute lo antes posible a los procesos críticos cuando éstos lo necesiten. Se sabe que el sistema tiene una sola CPU y que todos los procesos ordinarios se consideran I/O bound, pero debido a un bug algunos pueden sufrir espera activa indefinidamente. → #ColasMultinivel #AlgoritmosPlanificacion #Diseno
- **T4)** Describa brevemente el concepto de condición de carrera. Provea un ejemplo de pseudocódigo donde se encuentre presente y explique por qué es un problema difícil de detectar si se observa solamente la ejecución del programa. → #CondicionCarrera #Pseudocodigo **[RECICLADO]**
- **T5)** [enunciado no transcripto en la fuente; se responde con el cuadro comparativo de estrategias de tratamiento de deadlock: posibilidad de deadlock, overhead, flexibilidad en peticiones, utilización de recursos] → #PrevencionDeadlock #EvasionDeadlock #DeteccionDeadlock #CuadroComparativo

## 1C2023 · TT  ·  `P1-1C2023TT-*`

- **T1)** Explique el ciclo de ejecución, indique en cuál etapa son atendidas las interrupciones, y proporcione dos ejemplos de interrupciones, donde al menos una de ellas provenga del procesador. → #Interrupciones **[RECICLADO]**
- **T2)** ¿Sería posible que un ULT, perteneciente a un KLT, cree otro ULT, un nuevo KLT, y un nuevo Proceso? Responda justificando y realice un diagrama con todas las entidades que terminarían existiendo en el sistema, indicando las relaciones entre ellos (imagine también que existía una variable global en el proceso original). → #Hilos #Procesos
- **T3)** Mencione cuáles planificadores inciden sobre el grado de multiprogramación y de qué manera lo hacen. ¿En qué planificador es más importante minimizar el overhead? ¿Por qué? → #Planificadores **[RECICLADO]**
- **T4A)** V/F: Toda variable que es compartida por más de un proceso o hilo y en la que al menos un proceso realice modificaciones, debe ser considerada sección crítica. → #SeccionCritica #CondicionCarrera #VoF
- **T4B)** V/F: Usar hilos de kernel previene la condición de carrera porque son provistos por el sistema operativo. → #CondicionCarrera #Hilos #VoF
- **T5)** Explique las cuatro condiciones para que exista Deadlock. Elija dos de ellas para mencionar de qué manera se puede prevenir que ocurra Deadlock. Dé un ejemplo para cada caso. → #CondicionesDeadlock #PrevencionDeadlock **[RECICLADO]**

## 1C2023 · R1  ·  `P1-1C2023R1-*`

- **T1A)** V/F: Un programa compilado para correr como un proceso estándar con instrucciones privilegiadas, nunca podría ejecutarlas exitosamente. → #ModosEjecucion #VoF
- **T1B)** V/F: Si un proceso lograra modificar el registro PC de forma malintencionada, podría ejecutar exitosamente instrucciones no privilegiadas por fuera de su espacio de direcciones. → #ModosEjecucion #VoF
- **T2)** ¿Qué eventos tienen en cuenta los algoritmos de planificación con desalojo al momento de re-planificar? ¿Por qué los algoritmos sin desalojo no? Explique y justifique cada caso. → #Desalojo #AlgoritmosPlanificacion **[RECICLADO]**
- **T3)** Describa brevemente al menos dos algoritmos de planificación de procesos para un sistema en el cual se priorice evitar starvation y minimizar el overhead. ¿En qué instantes interviene el sistema operativo en la planificación según los algoritmos propuestos? → #AlgoritmosPlanificacion #Starvation #Diseno
- **T4)** Si uno quisiera proteger una mutua exclusión entre ULTs del mismo proceso, ¿traería algún problema utilizar semáforos mutex provistos por el sistema operativo? Justifique. → #Semaforos #Hilos
- **T5)** [enunciado no transcripto en la fuente; se responde con el cuadro comparativo de estrategias de tratamiento de deadlock] → #PrevencionDeadlock #EvasionDeadlock #DeteccionDeadlock #CuadroComparativo

## 2C2023 · TM  ·  `P1-2C2023TM-*`

- **T1)** ¿Cómo se relacionan las interrupciones con los cambios de contexto y cambios de modo? ¿Podría ocurrir un cambio de contexto sin cambio de modo? Ejemplifique. → #Interrupciones #CambioContexto #ModosEjecucion
- **T2)** Luciano posee un servidor para que su alumnado de SisOp pueda cargar consultas. El mismo cuenta con 8 CPUs y se desea que atienda peticiones de forma concurrente priorizando que ante una eventual falla no deje de atender peticiones y pueda recuperarse. ¿Crearía procesos, hilos (y de qué tipo) o una combinación de estos para atender las peticiones? Justifique. Mencione alguna desventaja que pueda identificar de su propuesta. → #ProcesosVsHilos #Diseno **[RECICLADO]**
- **T3)** [enunciado no transcripto en la fuente; se responde con el cuadro comparativo de algoritmos de planificación: overhead, monopolización de CPU, starvation, tipo de proceso que prioriza] → #AlgoritmosPlanificacion #CuadroComparativo
- **T4A)** V/F: Si tenemos 2 o más procesos accediendo a un recurso en común en forma concurrente se considera una región crítica y debemos sincronizarlo. → #SeccionCritica #VoF
- **T4B)** V/F: Puede ser más performante utilizar semáforos implementados con espera activa que con bloqueo si la región crítica es muy corta. → #EsperaActiva #Semaforos #VoF **[RECICLADO]**
- **T5)** Proponga un pseudocódigo en que pueda generarse un deadlock y muestre un orden de ejecución en que se genere deadlock y otro en el que no. → #Deadlock #Pseudocodigo

## 2C2023 · TT  ·  `P1-2C2023TT-*`

- **T1)** Explique detalladamente qué sucede cuando un proceso se encuentra ejecutando y ocurren dos interrupciones enmascarables sucesivas (diferidas en el tiempo), teniendo la segunda mayor prioridad que la primera. Asuma que las interrupciones están habilitadas. ¿Podría ocurrir un cambio de proceso inmediatamente después? → #Interrupciones #CambioContexto
- **T2)** Detalle qué estructuras son creadas en el sistema cuando se crea un proceso y posteriormente el mismo crea un hilo. ¿Podría este nuevo hilo crear otro? → #Procesos #Hilos
- **T3)** Explique las ventajas y las desventajas de usar algoritmos de planificación con desalojo por sobre aquellos que no tienen desalojo. ¿Es posible que un algoritmo con desalojo produzca inanición? → #Desalojo #Starvation **[RECICLADO]**
- **T4A)** V/F: Los semáforos utilizados para proteger la consistencia de una variable global o recurso compartido pueden generar problemas a pesar de ello. → #Semaforos #VoF
- **T4B)** V/F: Un recurso compartido entre N hilos en modo lectura que se utiliza concurrentemente es indispensable protegerlo para administrar correctamente su uso. → #SeccionCritica #CondicionCarrera #VoF
- **T5)** Explique la diferencia entre Livelock y Deadlock. Detalle bajo qué criterios seleccionaría cada uno de los mecanismos de tratamiento de deadlock para un sistema determinado. → #Livelock #PrevencionDeadlock #EvasionDeadlock #DeteccionDeadlock **[RECICLADO]**

## 2C2023 · R1  ·  `P1-2C2023R1-*`

- **T1)** En el ciclo de una instrucción, ¿puede ocurrir que una interrupción llegue antes de la etapa de «EXECUTE» y sea atendida en ese preciso instante? Justifique. → #Interrupciones **[RECICLADO]**
- **T2)** El planificador de mediano plazo, ¿se encarga de controlar el nivel de multiprogramación? En caso afirmativo justifique con algún ejemplo, en caso contrario indique cuál/es tiene/n dicha responsabilidad. → #Planificadores **[RECICLADO]**
- **T3)** Considere un proceso con 3 hilos, uno está Bloqueado, otro Listo y otro En Ejecución. Entonces podríamos afirmar que: (a) Si son ULTs el estado del proceso es En Ejecución. (b) Si son KLTs el estado del proceso es Bloqueado. → #Hilos #EstadosProceso #VoF
- **T4A)** V/F: Cuando un proceso crea otro, ambos comparten los espacios de memoria dinámica reservados pero no la memoria estática. → #Procesos #ImagenProceso #VoF
- **T4B)** V/F: Todo cambio de proceso implica al menos dos cambios de modo de ejecución. → #CambioContexto #ModosEjecucion #VoF
- **T5)** Si consideramos un solo proceso con un único hilo, y una cantidad limitada de recursos críticos, podemos entonces afirmar que: (a) Se podría dar interbloqueo. (b) Se podría dar inanición. Justifique con un ejemplo los casos donde la afirmación resulte verdadera. → #Deadlock #Starvation #VoF

## 2C2023 · R2  ·  `P1-2C2023R2-*`  ·  ≡ 1C2024 · R1 en el punto 1

- **T1A)** V/F: La atención de una interrupción implica al menos un cambio de modo independientemente de qué se esté ejecutando. → #Interrupciones #ModosEjecucion #VoF **[RECICLADO — idéntico a 1C2024 R1 T1A]**
- **T1B)** V/F: Una llamada al sistema (syscall) implica únicamente dos cambios de modo. → #Syscalls #ModosEjecucion #VoF **[RECICLADO — idéntico a 1C2024 R1 T1B]**
- **T2)** ¿Puede ocurrir que algunos procesos sufran starvation si el sistema operativo utiliza un algoritmo de planificación sin desalojo? Justifique. → #Starvation #Desalojo **[RECICLADO]**
- **T3A)** V/F: Un ULT podría encontrarse en estado «Running» mientras que su Proceso asociado está en estado «Ready». → #Hilos #EstadosProceso #VoF **[RECICLADO — vuelve en 1C2024 R1 T3]**
- **T3B)** V/F: Si una biblioteca de ULTs utiliza un algoritmo sin desalojo y las I/O se realizan invocando directamente a las syscalls, es imposible que ocurra un thread switch sin que un hilo finalice. → #Hilos #Syscalls #VoF
- **T4)** Explique por qué es necesario proteger aquellos recursos compartidos que puedan ser accedidos y modificados por distintos hilos. ¿Cómo podría protegerlos de este problema? Dé un ejemplo. → #CondicionCarrera #SeccionCritica **[RECICLADO]**
- **T5)** En un sistema que controla un respirador artificial, ¿cuáles podrían ser estrategias válidas y cuáles no para el tratamiento de deadlocks? ¿Influiría en algo si el sistema no pudiera tolerar mucho overhead? → #PrevencionDeadlock #EvasionDeadlock #DeteccionDeadlock #Diseno

## 1C2024 · TM  ·  `P1-1C2024TM-*`

- **T1)** Explique la diferencia entre una syscall y su respectivo wrapper de la biblioteca del sistema. Ejemplifique y mencione al menos una razón para cada caso en el cual convenga su uso. → #Syscalls
- **T2)** Un servidor con 16 procesadores atiende peticiones de 4 tipos distintos y desea poder planificar la atención de cada tipo bajo un algoritmo personalizado. Así mismo, se desea que algún error en las peticiones de algún tipo no afecte al funcionamiento del resto. Proponga una combinación de Procesos e hilos para cumplir con los requerimientos. → #ProcesosVsHilos #Hilos #Diseno **[RECICLADO]**
- **T3)** [enunciado no transcripto en la fuente; habla de «cambios de contexto» y se responde con el cuadro comparativo de algoritmos de planificación] → #AlgoritmosPlanificacion #CambioContexto #CuadroComparativo
- **T4A)** V/F: Al garantizar mutua exclusión, siempre es más performante utilizar semáforos con bloqueo que instrucciones de hardware como testAndSet o swapAndExchange. → #EsperaActiva #Semaforos #VoF **[RECICLADO]**
- **T4B)** V/F: Si dos hilos acceden concurrentemente a una variable global, no es necesario que ambos la modifiquen para que se genere una condición de carrera. → #CondicionCarrera #VoF
- **T5A)** V/F: En un sistema en que los procesos declaran sus peticiones máximas de recursos al iniciar, se utiliza algún mecanismo de prevención de deadlocks. → #EvasionDeadlock #PrevencionDeadlock #VoF
- **T5B)** V/F: Al detectar un deadlock, siempre puede resolverse finalizando un solo proceso. → #DeteccionDeadlock #VoF

## 1C2024 · TT  ·  `P1-1C2024TT-*`

- **T1)** Explique la relación entre las instrucciones privilegiadas/no-privilegiadas y los modos de ejecución. → #ModosEjecucion
- **T2)** Mencione las ventajas y al menos una desventaja de utilizar Procesos en lugar de Hilos KLTs. En una aplicación que busque minimizar los cambios de modo, ¿qué tipos de hilos convendría usar? → #ProcesosVsHilos #Hilos #ModosEjecucion
- **T3)** Explique la diferencia entre los algoritmos de planificación con y sin desalojo. En un sistema en el que no queremos procesos monopolizando la CPU, ¿cuál sería conveniente utilizar? → #Desalojo #AlgoritmosPlanificacion **[RECICLADO]**
- **T4A)** V/F: En un sistema donde los procesos compiten por los recursos es necesario protegerlos implementando alguna solución que nos brinde mutua exclusión. → #SeccionCritica #VoF
- **T4B)** V/F: Las soluciones de software conocidas no son performantes debido a que incurren en mucha espera activa. → #EsperaActiva #VoF
- **T5)** Si analiza un sistema para determinar si está ocurriendo un deadlock o un livelock, ¿cuáles métricas del sistema operativo y computadora permitirían inferir la respuesta? → #Livelock #Deadlock **[RECICLADO]**

## 1C2024 · R1  ·  `P1-1C2024R1-*`  ·  ≡ 2C2023 · R2 en el punto 1

- **T1A)** V/F: La atención de una interrupción implica al menos un cambio de modo independientemente de qué se esté ejecutando. → #Interrupciones #ModosEjecucion #VoF **[RECICLADO — idéntico a 2C2023 R2 T1A]**
- **T1B)** V/F: Una llamada al sistema (syscall) implica únicamente dos cambios de modo. → #Syscalls #ModosEjecucion #VoF **[RECICLADO — idéntico a 2C2023 R2 T1B]**
- **T2)** En un sistema ya funcional, nos solicitan como requerimiento agregar una función externa que se sabe que tiene memory leaks. Dada la opción de crear un nuevo proceso o un nuevo hilo cada vez que se quiere correr la misma, explique qué alternativa elegiría y por qué. ¿Tiene alguna desventaja el enfoque elegido? → #ProcesosVsHilos #Diseno **[RECICLADO]**
- **T3)** En un sistema con planificación RR en que se ejecutan procesos que implementan ULTs y realizan ráfagas de I/O cortas, ¿aprovecharían el uso de jacketing si el quantum fuera chico? En este mismo sistema, ¿podría un ULT encontrarse en estado «Running» mientras que su Proceso asociado está en estado «Ready»? Justifique. → #Jacketing #Hilos #EstadosProceso #AlgoritmosPlanificacion **[RECICLADO — 2ª parte ≡ 2C2023 R2 T3A]**
- **T4)** Explique qué problemas puede traer que dos hilos del mismo proceso accedan a una variable compartida. ¿Qué condiciones se tienen que dar para que este problema ocurra? → #CondicionCarrera #SeccionCritica **[RECICLADO]**
- **T5)** [enunciado no transcripto en la fuente; se responde con el cuadro comparativo de estrategias de tratamiento de deadlock] → #PrevencionDeadlock #EvasionDeadlock #DeteccionDeadlock #CuadroComparativo

## 2C2024 · TM  ·  `P1-2C2024TM-*`

- **T1)** Explique qué ocurriría si intentara ejecutar una instrucción privilegiada (por ej. «cli») en un proceso de Usuario. ¿Se generaría alguna interrupción (y de qué tipo)? → #ModosEjecucion #Interrupciones
- **T2)** Explique qué criterios analizaría de un sistema para decidir si utilizar múltiples hilos dentro de un mismo proceso, o, en su lugar, múltiples procesos cooperativos. → #ProcesosVsHilos **[RECICLADO]**
- **T3)** Si se pidiera implementar un algoritmo de planificación de colas multinivel con 3 colas de distintas prioridades, donde cada una de ellas se planifica por RR: a) ¿Qué otra información acerca del algoritmo necesitaría para poder implementarlo? b) ¿Podría ocurrir starvation? En caso afirmativo, ejemplifique cómo podría ocurrir; en caso negativo explique por qué no podría ocurrir. → #ColasMultinivel #Starvation **[RECICLADO]**
- **T4)** Si se utilizan semáforos implementados con espera activa, responda y justifique V o F: a) Podrían tomar valores negativos indicando cuántos procesos esperan por el semáforo. b) No podría ocurrir deadlock debido a estos semáforos. → #Semaforos #EsperaActiva #VoF
- **T5)** Proponga un mecanismo de prevención para que no se cumpla la condición «retención y espera» en un conjunto de procesos. → #PrevencionDeadlock #CondicionesDeadlock **[RECICLADO]**

## 2C2024 · R1  ·  `P1-2C2024R1-*`

- **T1)** Explique cuándo y por qué es necesario utilizar system calls. ¿Cómo se relacionan con los cambios de modo? → #Syscalls #ModosEjecucion
- **T2)** Muestre un ejemplo simple en pseudocódigo indicando en qué parte de la imagen del proceso se encontraría cada elemento del mismo. → #ImagenProceso #Pseudocodigo **[RECICLADO]**
- **T3)** En un instante ocurre una interrupción por fin de quantum y otra por fin de E/S. Explique qué ocurriría con el estado de cada proceso y cómo influiría en la planificación de corto plazo, justificando qué proceso será elegido para ejecutar y por qué. Considere dicha situación por un lado para RR y por otro para VRR. → #AlgoritmosPlanificacion #Interrupciones #EstadosProceso
- **T4A)** V/F: Según las condiciones de Bernstein, debe cumplirse que dos procesos/hilos accedan concurrentemente a algún recurso en común y al menos uno de ellos lo modifique para que sea necesario sincronizarlos. → #SeccionCritica #CondicionCarrera #VoF
- **T4B)** V/F: El problema de inversión de prioridades puede resolverse sincronizando con soluciones a nivel hardware en lugar de semáforos. → #InversionPrioridades #EsperaActiva #VoF
- **T5)** Explique las diferencias entre las estrategias de prevención y evasión de deadlocks. Proponga una situación en la que sea preferible usar prevención y fundamente por qué es más adecuada que evasión para dicho caso. → #PrevencionDeadlock #EvasionDeadlock #Diseno **[RECICLADO]**

## 1C2025 · TM  ·  `P1-1C2025TM-*`  ·  ⚠ orden por posición distinto al de 2023–2024

- **T1)** En un sistema cuya CPU tiene modos de ejecución para garantizar la protección, indique: (a) ¿Cuál sería la forma correcta de operar sobre el HW desde un proceso de usuario? (b) ¿Cuál sería la forma «incorrecta»? Explique detalladamente qué ocurriría. → #ModosEjecucion #Syscalls #Interrupciones _(la fuente la trae duplicada)_
- **T2)** Enumere las condiciones necesarias para la existencia de un Deadlock. Explique qué es la prevención de Deadlocks y cómo se relaciona con las condiciones enumeradas. → #CondicionesDeadlock #PrevencionDeadlock **[RECICLADO]**
- **T3)** Explique cómo los semáforos cumplen con las condiciones para ser una buena solución a la race condition. ¿Cómo podría lograr el SO que sus syscalls wait y signal sean atómicas? → #Semaforos #SeccionCritica #CondicionCarrera
- **T4A)** V/F: Al matar un proceso, sus hilos y procesos hijos deben finalizar obligatoriamente. → #Procesos #Hilos #VoF
- **T4B)** V/F: Al realizar un fork(), el proceso hijo creado tiene una imagen completamente idéntica a la de su padre. → #Procesos #ImagenProceso #VoF
- **T5A)** V/F: Una transición desde el estado Running hacia el estado Ready sólo es posible si el algoritmo que utiliza el planificador de corto plazo es Round Robin o variantes del mismo. → #EstadosProceso #Desalojo #VoF
- **T5B)** V/F: Virtual Round Robin es un algoritmo de planificación que utiliza colas con diferentes niveles de prioridad. En consecuencia, el mismo puede generar starvation. → #AlgoritmosPlanificacion #Starvation #VoF

## 1C2025 · TT  ·  `P1-1C2025TT-*`  ·  ⚠ orden por posición distinto al de 2023–2024

- **T1)** Explique cómo la técnica de Prevención impide que se genere el deadlock y compárelo con Evasión en términos de overhead y flexibilidad a la hora de solicitar recursos. → #PrevencionDeadlock #EvasionDeadlock #CuadroComparativo **[RECICLADO]**
- **T2)** Compare la utilización de procesos, hilos KLTs e hilos ULTs en términos de posibilidad de multiprocesamiento, overhead en su creación y seguridad. → #ProcesosVsHilos #Hilos #CuadroComparativo
- **T3)** Detalle qué sucede cuando ocurre una interrupción por fin de Quantum asumiendo que las interrupciones están habilitadas. ¿Podría ocurrir un cambio de Proceso a raíz de esto? → #Interrupciones #CambioContexto #AlgoritmosPlanificacion
- **T4)** Dado un sistema con alto uso de CPU y condiciones de carrera muy frecuentes, explique si es más performante utilizar semáforos con bloqueo o una solución con test and set. → #EsperaActiva #Semaforos **[RECICLADO]**
- **T5A)** V/F: El planificador de largo plazo es el único que influye en el grado de multiprogramación. → #Planificadores #VoF **[RECICLADO]**
- **T5B)** V/F: HRRN es un algoritmo sin desalojo que evita la inanición. → #AlgoritmosPlanificacion #Starvation #Desalojo #VoF

## 1C2025 · R1 TM  ·  `P1-1C2025R1TM-*`

- **T1A)** V/F: Si se estaba ejecutando una syscall y ocurre una interrupción se esperará a que finalice su ejecución para atenderla, por ser código del SO. → #Interrupciones #Syscalls #VoF
- **T1B)** V/F: Las interrupciones sincrónicas (excepciones) son aquellas que genera el mismo SO. → #Interrupciones #VoF
- **T2A)** V/F: El SO no permite que un KLT acceda al stack de otro KLT del mismo proceso ya que cada TCB tiene su propio stack. → #Hilos #ImagenProceso #VoF
- **T2B)** V/F: Por defecto los hilos ULT de un mismo proceso no pueden ser ejecutados en paralelo, pero esto puede solucionarse utilizando la técnica de jacketing. → #Jacketing #Hilos #VoF
- **T3)** Proponga un algoritmo de colas multinivel (retroalimentada o no) que permita manejar procesos con distintas prioridades, pudiendo cambiar las mismas a lo largo de la ejecución, garantizando que no haya starvation y los procesos tengan un tiempo de espera previsible. → #ColasMultinivel #Starvation #Diseno **[RECICLADO]**
- **T4)** ¿Qué tiene que cumplirse para que exista una condición de carrera? ¿Podría un proceso de usuario solucionar sus condiciones de carrera deshabilitando interrupciones? → #CondicionCarrera #EsperaActiva #ModosEjecucion **[RECICLADO]**
- **T5)** ¿En qué se diferencian la estrategia de evasión con la de detección de deadlock? Proponga un sistema en el que convendría utilizar uno por sobre el otro detallando al menos dos motivos que justifiquen la elección. → #EvasionDeadlock #DeteccionDeadlock #Diseno

## 1C2025 · R1 TT  ·  `P1-1C2025R1TT-*`

- **T1)** Indique de qué manera un proceso que fue escrito utilizando Syscalls puede adaptarse para que sea portable. Mencione qué desventajas puede ocasionar esta adaptación. → #Syscalls
- **T2A)** V/F: Los hilos KLT requieren menos cambios de modo porque su código se ejecuta en modo kernel. → #Hilos #ModosEjecucion #VoF
- **T2B)** V/F: Un proceso que sólo implementa hilos ULT genera menos overhead al crear, finalizar o cambiar sus hilos, con respecto a otros procesos que utilizan hilos KLT. → #Hilos #VoF
- **T3)** Explique detalladamente por qué algunos algoritmos de planificación tienden a priorizar los procesos limitados por la Entrada/Salida (I/O Bound). → #AlgoritmosPlanificacion
- **T4)** En un sistema monoprocesador, ¿de qué manera puede generarse una inconsistencia en el valor de una variable cuando varios procesos la modifican concurrentemente? Explique si algún algoritmo de planificación impide que dicha situación ocurra. → #CondicionCarrera #Desalojo **[RECICLADO]**
- **T5A)** V/F: La estrategia de detección de deadlock analiza el estado actual del sistema cada vez que un proceso solicita un recurso. → #DeteccionDeadlock #VoF
- **T5B)** V/F: La estrategia de prevención asegura que nunca ocurrirá deadlock pero como consecuencia puede ocurrir una baja tasa de uso de recursos. → #PrevencionDeadlock #VoF

## 2C2025 · TM  ·  `P1-2C2025TM-*`  ·  ⚠ **formato nuevo**: multiple choice + desarrollo

- **MC1)** ¿Cuál de los sistemas de gestión de E/S requiere un menor consumo de ciclos de CPU? — E/S por interrupciones · E/S programada · E/S por DMA · No hay grandes diferencias entre estos métodos → #EntradaSalida #MultipleChoice
- **MC2)** Las llamadas al sistema permiten a los procesos de usuario: — Ejecutar cualquier instrucción privilegiada · Evitar el cambio a modo kernel · Interactuar con el hardware sin protección · Ninguna de las anteriores → #Syscalls #ModosEjecucion #MultipleChoice
- **MC3)** ¿Cuál de las siguientes es una desventaja de los hilos a nivel usuario? — Mayor overhead para su creación · Mayor overhead en cambio de contexto · No permiten paralelismo entre hilos pares · Ninguna es correcta → #Hilos #MultipleChoice
- **MC4)** Realizar un cambio de proceso implica: — Solamente cambio de modo · Solamente cambio de contexto · Cambio de modo y de contexto · No requiere cambio de modo ni de contexto → #CambioContexto #ModosEjecucion #MultipleChoice
- **MC5)** ¿Cuál de los siguientes algoritmos de planificación tiende a favorecer a los procesos I/O bound y no genera starvation? — SJF sin desalojo · VRR · FEEDBACK (C1: RR y C2: FIFO) · Prioridades con desalojo → #AlgoritmosPlanificacion #Starvation #MultipleChoice
- **MC6)** La mutua exclusión implementada con espera activa puede obtener mejor performance que una variante con bloqueo si: — La sección crítica es larga y hay concurrencia · La sección crítica es corta y hay paralelismo · En la sección crítica se accede a pocos recursos compartidos · Ninguna es correcta → #EsperaActiva #MultipleChoice **[RECICLADO]**
- **MC7)** ¿Cuál de las siguientes no es una condición necesaria para la ocurrencia de deadlocks? — Mutua Exclusión · Espera limitada · Sin desalojo · Ninguna es correcta → #CondicionesDeadlock #MultipleChoice **[RECICLADO]**
- **D1)** Identifique los diferentes planificadores de procesos en un sistema operativo. Para cada uno de ellos, indique: las transiciones de estado de los procesos que administra, al menos un criterio que utilice para la toma de decisiones y si modifica o no el grado de multiprogramación. → #Planificadores #EstadosProceso **[RECICLADO]**
- **D2)** Explique qué es una condición de carrera. Dé un ejemplo en pseudocódigo donde ocurra y muestre cómo resolverlo utilizando: (a) semáforos y (b) deshabilitación de interrupciones. ¿Qué desventajas tiene la segunda opción con respecto a la primera? → #CondicionCarrera #Semaforos #EsperaActiva #Pseudocodigo **[RECICLADO]**
- **D3)** Explique el mecanismo de prevención de deadlocks y ejemplifique dos formas de implementarlo. Compárelo con el mecanismo de Evasión explicando de qué manera uno es más flexible en la petición de recursos que el otro. → #PrevencionDeadlock #EvasionDeadlock **[RECICLADO]**

## 2C2025 · TT  ·  `P1-2C2025TT-*`  ·  ⚠ formato nuevo: multiple choice + desarrollo

- **MC1)** Una instrucción privilegiada puede ser ejecutada: — En modo usuario · En modo kernel · En ambos modos · No se puede ejecutar → #ModosEjecucion #MultipleChoice
- **MC2)** Cuando un proceso crea a otro proceso, necesita: — Disparar una interrupción · Ejecutar una instrucción privilegiada · Ejecutar una syscall · No puede crear otro proceso → #Procesos #Syscalls #MultipleChoice
- **MC3)** ¿Desde cuál estado NO se puede pasar a ready? — New · Running · Bloqueado · Bloqueado / Suspendido → #EstadosProceso #MultipleChoice
- **MC4)** Los hilos de un mismo proceso comparten: — Heap · Stack / Pila · Registros · Ninguna es correcta → #Hilos #ImagenProceso #MultipleChoice
- **MC5)** ¿Cuál de estos algoritmos impide la monopolización de la CPU? — HRRN · Prioridades sin desalojo · FIFO · VRR → #AlgoritmosPlanificacion #Desalojo #MultipleChoice
- **MC6)** La mutua exclusión sin espera activa puede lograrse: — Con la instrucción test_and_set · Deshabilitando interrupciones · Software / Peterson · No es posible → #EsperaActiva #Semaforos #MultipleChoice
- **MC7)** La técnica para asegurar la no ocurrencia de deadlock con bajo overhead y alta flexibilidad para la solicitud de recursos sería: — Evasión · Detección y Recupero · Prevención · Ninguna es correcta → #PrevencionDeadlock #EvasionDeadlock #DeteccionDeadlock #MultipleChoice
- **D1)** Compare las arquitecturas monolíticas y microkernel en términos de mantenibilidad, overhead y tolerancia a fallas. → #ArquitecturaSO #CuadroComparativo
- **D2)** Si dos hilos manipulan la misma variable, ¿qué problema puede ocurrir? Brinde un ejemplo de pseudocódigo explicando en detalle cómo ocurriría el problema. → #CondicionCarrera #Pseudocodigo **[RECICLADO]**
- **D3)** Sobre la Prevención de Deadlock, indique en qué consiste. Explique tres maneras en las que podría implementarse. Qué ventajas o desventajas puede tener con respecto a otras estrategias de tratamiento de Deadlock implementadas por el Sistema Operativo con respecto al uso de recursos. → #PrevencionDeadlock #CondicionesDeadlock **[RECICLADO]**

## 2C2025 · R1  ·  `P1-2C2025R1-*`  ·  formato nuevo: multiple choice + desarrollo

- **MC1)** Considerando que las interrupciones no están deshabilitadas, las mismas se atienden: — Al finalizar de ejecutar la instrucción en curso · En cuanto ocurren · Cuando el planificador elija a otro proceso a ejecutar · Luego de desalojar al proceso actual → #Interrupciones #MultipleChoice **[RECICLADO]**
- **MC2)** ¿Cuál de las siguientes es una interrupción sincrónica? — Fin de quantum · Fin de Entrada/Salida · Error en un dispositivo · División por cero → #Interrupciones #MultipleChoice
- **MC3)** Comparado con utilizar múltiples KLTs, utilizar múltiples procesos cooperativos permite: — Ejecutar con mayor paralelismo · Mayor eficiencia en la comunicación · Cambios de contexto más rápidos · Ninguna es correcta → #ProcesosVsHilos #MultipleChoice
- **MC4)** ¿Cuál de las siguientes afirmaciones es falsa sobre FIFO? — Podría permitir que un proceso monopolice la CPU · Minimiza los cambios de contexto · Podría ser útil para correr procesos secuenciales · Perjudica a los procesos CPU bound → #AlgoritmosPlanificacion #MultipleChoice
- **MC5)** ¿Sobre cuál de las siguientes transiciones actúa el planificador de mediano plazo? — susp/blocked → blocked · ready → susp/ready · susp/ready → ready · Todas son correctas → #Planificadores #EstadosProceso #MultipleChoice
- **MC6)** ¿Cuál de los siguientes no es un requerimiento para una buena solución a la condición de carrera? — No desalojo · Progreso · Espera limitada · Mutua exclusión → #SeccionCritica #CondicionCarrera #MultipleChoice
- **MC7)** El mecanismo de evasión de deadlocks: — Tiene una alta flexibilidad de asignación de recursos · Tiene overhead bajo según con qué frecuencia ejecute · Requiere que los procesos indiquen sus peticiones máximas · Todas son correctas → #EvasionDeadlock #MultipleChoice
- **MC8)** Comparando deadlocks y livelocks: — El livelock es generalmente más difícil de detectar · El deadlock retiene los recursos mientras que el livelock no · El deadlock es generalmente más difícil de detectar · Ninguna es correcta → #Livelock #Deadlock #MultipleChoice **[RECICLADO]**
- **D1)** Dé un ejemplo en pseudocódigo donde se accedan/utilicen el stack, el heap y la sección de datos del proceso. Indique dónde se accede/utiliza cada uno en el código que escribió. → #ImagenProceso #Pseudocodigo **[RECICLADO]**
- **D2)** [enunciado no transcripto en la fuente; se responde con el cuadro comparativo de algoritmos de planificación] → #AlgoritmosPlanificacion #CuadroComparativo
- **D3)** Indique qué medidas puede tomar el Sistema Operativo al detectar un deadlock. Explique al menos una ventaja y una desventaja por cada una de estas medidas. → #DeteccionDeadlock

---

## Índice inverso: tema → instancias

Conteo por **instancias** (de 19) en las que el tag aparece al menos una vez (calculado
desde las secciones de arriba).

| Tag | Instancias | Dónde |
|---|---|---|
| `#VoF` | **16** | 1C23 TM · 1C23 TT · 1C23 R1 · 2C23 TM · 2C23 TT · 2C23 R1 · 2C23 R2 · 1C24 TM · 1C24 TT · 1C24 R1 · 2C24 TM · 2C24 R1 · 1C25 TM · 1C25 TT · 1C25 R1TM · 1C25 R1TT |
| `#Hilos` | **15** | 1C23 TM · 1C23 TT · 1C23 R1 · 2C23 TT · 2C23 R1 · 2C23 R2 · 1C24 TM · 1C24 TT · 1C24 R1 · 1C25 TM · 1C25 TT · 1C25 R1TM · 1C25 R1TT · 2C25 TM · 2C25 TT |
| `#ModosEjecucion` | **14** | 1C23 TM · 1C23 R1 · 2C23 TM · 2C23 R1 · 2C23 R2 · 1C24 TT · 1C24 R1 · 2C24 TM · 2C24 R1 · 1C25 TM · 1C25 R1TM · 1C25 R1TT · 2C25 TM · 2C25 TT |
| `#PrevencionDeadlock` | **14** | 1C23 TM · 1C23 TT · 1C23 R1 · 2C23 TT · 2C23 R2 · 1C24 TM · 1C24 R1 · 2C24 TM · 2C24 R1 · 1C25 TM · 1C25 TT · 1C25 R1TT · 2C25 TM · 2C25 TT |
| `#AlgoritmosPlanificacion` | **13** | 1C23 TM · 1C23 R1 · 2C23 TM · 1C24 TM · 1C24 TT · 1C24 R1 · 2C24 R1 · 1C25 TM · 1C25 TT · 1C25 R1TT · 2C25 TM · 2C25 TT · 2C25 R1 |
| `#CondicionCarrera` | **13** | 1C23 TM · 1C23 TT · 2C23 TT · 2C23 R2 · 1C24 TM · 1C24 R1 · 2C24 R1 · 1C25 TM · 1C25 R1TM · 1C25 R1TT · 2C25 TM · 2C25 TT · 2C25 R1 |
| `#Interrupciones` | **13** | 1C23 TM · 1C23 TT · 2C23 TM · 2C23 TT · 2C23 R1 · 2C23 R2 · 1C24 R1 · 2C24 TM · 2C24 R1 · 1C25 TM · 1C25 TT · 1C25 R1TM · 2C25 R1 |
| `#EvasionDeadlock` | **12** | 1C23 TM · 1C23 R1 · 2C23 TT · 2C23 R2 · 1C24 TM · 1C24 R1 · 2C24 R1 · 1C25 TT · 1C25 R1TM · 2C25 TM · 2C25 TT · 2C25 R1 |
| `#DeteccionDeadlock` | **10** | 1C23 TM · 1C23 R1 · 2C23 TT · 2C23 R2 · 1C24 TM · 1C24 R1 · 1C25 R1TM · 1C25 R1TT · 2C25 TT · 2C25 R1 |
| `#Syscalls` | **10** | 1C23 TM · 2C23 R2 · 1C24 TM · 1C24 R1 · 2C24 R1 · 1C25 TM · 1C25 R1TM · 1C25 R1TT · 2C25 TM · 2C25 TT |
| `#EsperaActiva` | **9** | 2C23 TM · 1C24 TM · 1C24 TT · 2C24 TM · 2C24 R1 · 1C25 TT · 1C25 R1TM · 2C25 TM · 2C25 TT |
| `#SeccionCritica` | **9** | 1C23 TT · 2C23 TM · 2C23 TT · 2C23 R2 · 1C24 TT · 1C24 R1 · 2C24 R1 · 1C25 TM · 2C25 R1 |
| `#Semaforos` | **9** | 1C23 R1 · 2C23 TM · 2C23 TT · 1C24 TM · 2C24 TM · 1C25 TM · 1C25 TT · 2C25 TM · 2C25 TT |
| `#Starvation` | **9** | 1C23 R1 · 2C23 TT · 2C23 R1 · 2C23 R2 · 2C24 TM · 1C25 TM · 1C25 TT · 1C25 R1TM · 2C25 TM |
| `#CuadroComparativo` | **8** | 1C23 TM · 1C23 R1 · 2C23 TM · 1C24 TM · 1C24 R1 · 1C25 TT · 2C25 TT · 2C25 R1 |
| `#Desalojo` | **8** | 1C23 R1 · 2C23 TT · 2C23 R2 · 1C24 TT · 1C25 TM · 1C25 TT · 1C25 R1TT · 2C25 TT |
| `#Diseno` | **8** | 1C23 TM · 1C23 R1 · 2C23 TM · 2C23 R2 · 1C24 TM · 1C24 R1 · 2C24 R1 · 1C25 R1TM |
| `#EstadosProceso` | **8** | 2C23 R1 · 2C23 R2 · 1C24 R1 · 2C24 R1 · 1C25 TM · 2C25 TM · 2C25 TT · 2C25 R1 |
| `#CambioContexto` | **7** | 1C23 TM · 2C23 TM · 2C23 TT · 2C23 R1 · 1C24 TM · 1C25 TT · 2C25 TM |
| `#ProcesosVsHilos` | **7** | 2C23 TM · 1C24 TM · 1C24 TT · 1C24 R1 · 2C24 TM · 1C25 TT · 2C25 R1 |
| `#ImagenProceso` | **6** | 2C23 R1 · 2C24 R1 · 1C25 TM · 1C25 R1TM · 2C25 TT · 2C25 R1 |
| `#Pseudocodigo` | **6** | 1C23 TM · 2C23 TM · 2C24 R1 · 2C25 TM · 2C25 TT · 2C25 R1 |
| `#CondicionesDeadlock` | **5** | 1C23 TT · 2C24 TM · 1C25 TM · 2C25 TM · 2C25 TT |
| `#Planificadores` | **5** | 1C23 TT · 2C23 R1 · 1C25 TT · 2C25 TM · 2C25 R1 |
| `#Procesos` | **5** | 1C23 TT · 2C23 TT · 2C23 R1 · 1C25 TM · 2C25 TT |
| `#Deadlock` | **4** | 2C23 TM · 2C23 R1 · 1C24 TT · 2C25 R1 |
| `#ColasMultinivel` | **3** | 1C23 TM · 2C24 TM · 1C25 R1TM |
| `#Livelock` | **3** | 2C23 TT · 1C24 TT · 2C25 R1 |
| `#MultipleChoice` | **3** | 2C25 TM · 2C25 TT · 2C25 R1 |
| `#Jacketing` | **2** | 1C24 R1 · 1C25 R1TM |
| `#ArquitecturaSO` | **1** | 2C25 TT |
| `#EntradaSalida` | **1** | 2C25 TM |
| `#InversionPrioridades` | **1** | 2C24 R1 |

**Por bloque** (instancias con al menos un ítem del bloque): Arquitectura **19/19** · Procesos e hilos **19/19** · Planificación **19/19** · Sincronización **18/19** · Deadlock **19/19**.

**Lectura rápida:** los **5 bloques entran prácticamente siempre**. Dentro de deadlock,
**prevención** (y su comparación con evasión) aparece en 14 de 19 instancias: es la
pregunta más segura del teórico.

## Problemas reciclados

Preguntar uno sirve por todos los de su grupo:

- **Prevención vs. evasión (overhead, flexibilidad, cuándo conviene cada una):** 1C2023 TM T5 / R1 T5 (cuadro) · 2C2023 TT T5 · 1C2024 R1 T5 (cuadro) · 2C2024 R1 T5 · 1C2025 TT T1 · 2C2025 TM D3 · 2C2025 TT MC7.
- **Prevención: en qué consiste, condiciones de Coffman y cómo romper cada una:** 1C2023 TT T5 · 2C2024 TM T5 («retención y espera») · 1C2025 TM T2 · 2C2025 TT D3 (tres maneras) · 2C2025 TM MC7.
- **Condición de carrera con ejemplo en pseudocódigo (y cómo resolverla):** 1C2023 TM T4 · 2C2023 R2 T4 · 1C2024 R1 T4 · 1C2025 R1TM T4 · 1C2025 R1TT T4 · 2C2025 TM D2 · 2C2025 TT D2.
- **Espera activa vs. bloqueo: cuándo conviene cada una (sección crítica corta, paralelismo):** 2C2023 TM T4B · 1C2024 TM T4A · 1C2025 TT T4 · 2C2025 TM MC6.
- **Planificadores y grado de multiprogramación:** 1C2023 TT T3 · 2C2023 R1 T2 · 1C2025 TT T5A · 2C2025 TM D1 · 2C2025 R1 MC5.
- **Ciclo de instrucción y cuándo se atienden las interrupciones:** 1C2023 TT T1 · 2C2023 R1 T1 · 2C2025 R1 MC1.
- **Algoritmos con vs. sin desalojo (eventos de re-planificación, starvation, monopolización):** 1C2023 R1 T2 · 2C2023 TT T3 · 2C2023 R2 T2 · 1C2024 TT T3.
- **Diseñar colas multinivel para un escenario:** 1C2023 TM T3 · 2C2024 TM T3 · 1C2025 R1TM T3.
- **Procesos vs. hilos para un servidor / función insegura:** 2C2023 TM T2 · 1C2024 TM T2 · 1C2024 R1 T2 · 2C2024 TM T2.
- **Imagen del proceso con pseudocódigo (stack, heap, datos):** 2C2024 R1 T2 · 2C2025 R1 D1.
- **Livelock vs. deadlock:** 2C2023 TT T5 · 1C2024 TT T5 · 2C2025 R1 MC8.
- **Condiciones necesarias de deadlock:** 1C2023 TT T5 · 1C2025 TM T2 · 2C2025 TM MC7.
- **ULT «Running» con su proceso «Ready»:** 2C2023 R2 T3A ≡ 1C2024 R1 T3 (2ª parte).

## Equivalencias

- **2C2023 R2 T1A/T1B ≡ 1C2024 R1 T1A/T1B:** el mismo par de V/F, textual (interrupción
  implica cambio de modo / syscall implica sólo dos cambios de modo). Practicar uno = los dos.

## Fuera de dataset

- Los **cuadros comparativos** del Notion (algoritmos de planificación; estrategias de
  tratamiento de deadlock) no son exámenes: son material de estudio. Los equivalentes de
  cátedra están en `../../fuentes/cuadro-*.pdf`.

---

_Índice generado el 2026-09-30 a partir de la sección «Preguntas Respondidas» del Notion
público de primeros parciales (19 instancias, 2023 → 2025, sólo parte teórica). Pendiente:
la parte práctica de los parciales._
