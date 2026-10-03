# Teoría del 1P de SO — preguntas reales con respuesta

> Fuente: las preguntas teóricas de los parciales **2C2025 y 1C2026** (el formato vigente),
> con la respuesta de la **resolución de cátedra** de cada examen (`examenes/resueltos/`).
> Las de desarrollo son las que más se repiten desde 2022 (frecuencias en `estrategia.md`).
> Cómo usarlo: leé la pregunta, **elegí antes de abrir** la respuesta, y marcá las que
> fallaste para repasarlas mañana a la mañana.

---

## Parte 1 · Multiple choice (elegí una)

### Arquitectura

<details>
<summary><strong>1.</strong> Una instrucción privilegiada puede ser ejecutada: a) en modo usuario · b) en modo kernel · c) en ambos modos · d) no se puede ejecutar — <em>2025-10-04 TT</em></summary>

**b) En modo kernel.** Si un proceso de usuario la intenta ejecutar, la CPU genera una excepción (interrupción) y el SO toma el control.

</details>

<details>
<summary><strong>2.</strong> Las llamadas al sistema permiten a los procesos de usuario: a) ejecutar cualquier instrucción privilegiada · b) evitar el cambio a modo kernel · c) interactuar con el hardware sin protección · d) ninguna de las anteriores — <em>2025-10-04 TM</em></summary>

**d) Ninguna de las anteriores.** La syscall le **pide** al SO que haga algo en modo kernel: el proceso no ejecuta instrucciones privilegiadas, no evita el cambio de modo (lo provoca) y el acceso al hardware queda protegido por el SO.

</details>

<details>
<summary><strong>3.</strong> Considerando que las interrupciones no están deshabilitadas, se atienden: a) al finalizar la instrucción en curso · b) en cuanto ocurren · c) cuando el planificador elija otro proceso · d) luego de desalojar al proceso actual — <em>2025-12-02 R1</em></summary>

**a) Al finalizar de ejecutar la instrucción en curso.** Se chequean en la última etapa del ciclo de instrucción.

</details>

<details>
<summary><strong>4.</strong> ¿Cuál es una interrupción sincrónica? a) fin de quantum · b) fin de E/S · c) error en un dispositivo · d) división por cero — <em>2025-12-02 R1</em></summary>

**d) División por cero.** Sincrónica = la provoca la instrucción que se está ejecutando (excepción). Las otras llegan desde afuera, en cualquier momento.

</details>

<details>
<summary><strong>5.</strong> ¿Cuál es una interrupción asincrónica? a) fin de quantum · b) solicitud de E/S · c) page fault · d) división por cero — <em>2026-07-04 R1 TM</em></summary>

**a) Fin de quantum.** La genera el reloj, independiente de lo que esté ejecutando el proceso. Page fault y división por cero son excepciones (sincrónicas); la solicitud de E/S es una syscall.

</details>

<details>
<summary><strong>6.</strong> ¿Qué sistema de gestión de E/S requiere menor consumo de ciclos de CPU? a) E/S por interrupciones · b) E/S programada · c) E/S por DMA · d) no hay grandes diferencias — <em>2025-10-04 TM</em></summary>

**c) E/S por DMA.** El controlador de DMA transfiere los datos solo y avisa con una sola interrupción al final.

</details>

<details>
<summary><strong>7.</strong> Realizar un cambio de proceso implica: a) sólo cambio de modo · b) sólo cambio de contexto · c) cambio de modo y de contexto · d) ninguno — <em>2025-10-04 TM</em></summary>

**c) Cambio de modo y de contexto.** El cambio lo hace el SO: usuario → kernel → usuario (2 cambios de modo como mínimo) y se guarda un contexto y se carga otro.

</details>

### Procesos e hilos

<details>
<summary><strong>8.</strong> Cuando un proceso crea a otro proceso, necesita: a) disparar una interrupción · b) ejecutar una instrucción privilegiada · c) ejecutar una syscall · d) no puede crear otro proceso — <em>2025-10-04 TT</em></summary>

**c) Ejecutar una syscall** (por ejemplo `fork()`).

</details>

<details>
<summary><strong>9.</strong> ¿Desde qué estado NO se puede pasar a ready? a) new · b) running · c) bloqueado · d) bloqueado/suspendido — <em>2025-10-04 TT</em></summary>

**d) Bloqueado/Suspendido.** De ahí se pasa a listo/suspendido (cuando llega el evento) o a bloqueado (cuando vuelve a memoria), nunca directo a ready.

</details>

<details>
<summary><strong>10.</strong> Los hilos de un mismo proceso comparten: a) heap · b) stack · c) registros · d) ninguna — <em>2025-10-04 TT</em></summary>

**a) Heap.** Cada hilo tiene su propio stack y sus registros (en su TCB).

</details>

<details>
<summary><strong>11.</strong> Diferentes hilos de un mismo proceso NO comparten: a) variables del heap · b) código · c) archivos abiertos · d) variables en la pila (stack) — <em>2026-05-16 TT</em></summary>

**d) Variables ubicadas en la pila (stack).**

</details>

<details>
<summary><strong>12.</strong> Desventaja de los hilos a nivel usuario (ULT): a) mayor overhead de creación · b) mayor overhead en cambio de contexto · c) no permiten paralelismo entre hilos pares · d) ninguna — <em>2025-10-04 TM · 2026-05-16 TM</em></summary>

**c) No permiten paralelismo entre hilos pares.** El SO ve un solo KLT, así que los ULTs de un proceso nunca corren en dos CPUs a la vez. (Ojo: concurrencia sí tienen.)

</details>

<details>
<summary><strong>13.</strong> Comparado con múltiples KLTs, usar múltiples procesos cooperativos permite: a) mayor paralelismo · b) comunicación más eficiente · c) cambios de contexto más rápidos · d) ninguna — <em>2025-12-02 R1</em></summary>

**d) Ninguna es correcta.** El paralelismo es el mismo; la comunicación y los cambios de contexto son **más** eficientes entre KLTs (comparten memoria). Lo que ganan los procesos es aislamiento y tolerancia a fallas.

</details>

### Planificación

<details>
<summary><strong>14.</strong> Algoritmo que tiende a favorecer a los I/O bound y no genera starvation: a) SJF sin desalojo · b) VRR · c) Feedback (C1: RR, C2: FIFO) · d) prioridades con desalojo — <em>2025-10-04 TM</em></summary>

**b) VRR.** Los que vuelven de E/S van a una cola prioritaria con el quantum que les quedaba; como ese quantum se agota, no hay starvation.

</details>

<details>
<summary><strong>15.</strong> ¿Cuál impide la monopolización de la CPU? a) HRRN · b) prioridades sin desalojo · c) FIFO · d) VRR — <em>2025-10-04 TT</em></summary>

**d) VRR.** Es el único con desalojo por quantum. Los otros tres son sin desalojo.

</details>

<details>
<summary><strong>16.</strong> ¿Cuál es FALSA sobre FIFO? a) podría permitir que un proceso monopolice la CPU · b) minimiza los cambios de contexto · c) podría ser útil para procesos secuenciales · d) perjudica a los CPU bound — <em>2025-12-02 R1</em></summary>

**d) Perjudica a los procesos CPU bound** — es falsa: FIFO perjudica a los **I/O bound** (esperan detrás de un CPU bound que no suelta la CPU).

</details>

<details>
<summary><strong>17.</strong> Verdadero sobre HRRN: a) impide monopolización · b) nunca se puede producir starvation · c) usa quantum dinámico · d) menos overhead que FIFO — <em>2026-05-16 TT</em></summary>

**b) Nunca se puede producir starvation.** El response ratio crece con la espera (aging). Es sin desalojo, así que no impide la monopolización.

</details>

<details>
<summary><strong>18.</strong> Problema típico de un algoritmo de corto plazo por prioridades: a) aging · b) starvation · c) deadlock · d) espera activa — <em>2026-05-16 TM</em></summary>

**b) Starvation.** (Aging es la solución, no el problema.)

</details>

<details>
<summary><strong>19.</strong> Los algoritmos sin desalojo siempre tienen en cuenta el evento: a) el proceso en ejecución finaliza · b) un proceso nuevo pasa a ready · c) un proceso se desbloquea · d) ninguna — <em>2026-05-16 TM</em></summary>

**a) Proceso en ejecución finaliza** (o se bloquea): sólo replanifican cuando la CPU queda libre.

</details>

<details>
<summary><strong>20.</strong> ¿Sobre qué transiciones actúa el planificador de mediano plazo? a) susp/blocked → blocked · b) ready → susp/ready · c) susp/ready → ready · d) todas — <em>2025-12-02 R1</em></summary>

**d) Todas son correctas.** Es el que suspende (saca de memoria) y reactiva.

</details>

### Sincronización

<details>
<summary><strong>21.</strong> La espera activa puede tener mejor performance que el bloqueo si: a) la sección crítica es larga y hay concurrencia · b) la sección crítica es corta y hay paralelismo · c) se accede a pocos recursos · d) ninguna — <em>2025-10-04 TM</em></summary>

**b) La sección crítica es corta y hay paralelismo.** Con varias CPUs, esperar unos ciclos es más barato que bloquearse y desbloquearse (cambios de contexto).

</details>

<details>
<summary><strong>22.</strong> La mutua exclusión SIN espera activa puede lograrse: a) con test_and_set · b) deshabilitando interrupciones · c) software / Peterson · d) no es posible — <em>2025-10-04 TT</em></summary>

**b) Deshabilitando interrupciones.** Test-and-set y Peterson sólo funcionan con espera activa.

</details>

<details>
<summary><strong>23.</strong> ¿Cuál NO sufre espera activa en ningún caso? a) Peterson · b) semáforos · c) test and set · d) deshabilitar interrupciones — <em>2026-07-04 R1 TM</em></summary>

**d) Deshabilitar interrupciones.** Los semáforos pueden implementarse con o sin espera activa.

</details>

<details>
<summary><strong>24.</strong> ¿Cuál NO es requisito de una buena solución a la condición de carrera? a) no desalojo · b) progreso · c) espera limitada · d) mutua exclusión — <em>2025-12-02 R1</em></summary>

**a) No desalojo.** Los requisitos son mutua exclusión, progreso, espera limitada y velocidad de los procesos.

</details>

<details>
<summary><strong>25.</strong> Las operaciones sobre semáforos son: a) funciones en modo usuario · b) instrucciones especiales · c) syscalls no bloqueantes · d) syscalls potencialmente bloqueantes — <em>2026-05-16 TT</em></summary>

**d) Syscalls potencialmente bloqueantes.** Son syscalls para que el SO garantice la atomicidad y pueda bloquear/desbloquear procesos.

</details>

<details>
<summary><strong>26.</strong> Los semáforos, aún bien utilizados, pueden traer problemas si el algoritmo de planificación es: a) RR · b) FIFO · c) prioridades · d) SJF — <em>2026-07-04 R1 TM</em></summary>

**c) Prioridades** → inversión de prioridades.

</details>

### Deadlock

<details>
<summary><strong>27.</strong> ¿Cuál NO es condición necesaria de deadlock? a) mutua exclusión · b) espera limitada · c) sin desalojo · d) ninguna — <em>2025-10-04 TM</em></summary>

**b) Espera limitada** (es un requisito de las soluciones a la sección crítica). Las cuatro condiciones: mutua exclusión, retención y espera, sin desalojo, espera circular.

</details>

<details>
<summary><strong>28.</strong> Técnica para asegurar que no ocurra deadlock con bajo overhead y alta flexibilidad para pedir recursos: a) evasión · b) detección y recupero · c) prevención · d) ninguna — <em>2025-10-04 TT</em></summary>

**d) Ninguna es correcta.** Prevención tiene bajo overhead pero **poca** flexibilidad; evasión es más flexible pero con **alto** overhead; detección no asegura que no ocurra.

</details>

<details>
<summary><strong>29.</strong> El algoritmo del banquero: a) se usa en prevención · b) se ejecuta periódicamente · c) se usa en evasión · d) no aporta overhead significativo — <em>2026-05-16 TM</em></summary>

**c) Se utiliza en la estrategia de evasión de deadlocks.** Corre en **cada** petición (no periódicamente) y por eso tiene alto overhead.

</details>

<details>
<summary><strong>30.</strong> ¿Qué estrategia requiere conocer las peticiones máximas de los procesos? a) prevención · b) evasión (banquero) · c) detección y recuperación · d) ninguna — <em>2026-07-04 R1 TM</em></summary>

**b) Evasión (algoritmo del banquero).**

</details>

<details>
<summary><strong>31.</strong> El mecanismo de evasión: a) tiene alta flexibilidad de asignación · b) tiene overhead bajo según la frecuencia · c) requiere que los procesos indiquen sus peticiones máximas · d) todas — <em>2025-12-02 R1</em></summary>

**c) Requiere que los procesos indiquen sus peticiones máximas.**

</details>

<details>
<summary><strong>32.</strong> La estrategia de detección y recupero permite: a) detectar sólo deadlocks actuales · b) detectar sólo deadlocks próximos · c) resolver evitando alguna condición · d) ninguna — <em>2026-05-16 TT</em></summary>

**a) Detectar (exclusivamente) deadlocks actuales.** Mira el estado presente; evitar condiciones es prevención.

</details>

<details>
<summary><strong>33.</strong> Comparando deadlocks y livelocks: a) el livelock es generalmente más difícil de detectar · b) el deadlock retiene recursos y el livelock no · c) el deadlock es más difícil de detectar · d) ninguna — <em>2025-12-02 R1</em></summary>

**a) El livelock es generalmente más difícil de detectar.** Los procesos siguen usando CPU (parecen vivos) aunque no progresan.

</details>

---

## Parte 2 · Respuesta corta (sin justificar)

<details><summary><strong>34.</strong> ¿Cómo se llama el número de procesos presentes a la vez en memoria principal? — <em>2026-05-16 TM</em></summary>

**Grado de multiprogramación.**
</details>

<details><summary><strong>35.</strong> ¿Cuántos cambios de modo ocurren como mínimo en un cambio de proceso? — <em>2026-05-16 TM</em></summary>

**Dos** (usuario → kernel → usuario).
</details>

<details><summary><strong>36.</strong> ¿Qué algoritmo minimiza el tiempo de espera promedio? — <em>2026-05-16 TM</em></summary>

**SJF y/o SRT.**
</details>

<details><summary><strong>37.</strong> ¿Cuáles son las condiciones necesarias de deadlock? — <em>2026-05-16 TM</em></summary>

**Mutua exclusión, retención y espera, sin desalojo, espera circular.**
</details>

<details><summary><strong>38.</strong> ¿Cómo se llaman las interrupciones cuya atención puede postergarse? ¿Y las que no? — <em>2026-05-16 TT · 2026-07-04 R1 TT</em></summary>

**Enmascarables** / **no enmascarables**.
</details>

<details><summary><strong>39.</strong> Ejecuta un proceso, llega una interrupción y, mientras se atiende, llega otra de más prioridad. ¿Cuántos cambios de modo y de contexto hay hasta que empieza a atenderse la segunda? — <em>2026-05-16 TT</em></summary>

**2 cambios de contexto y 1 cambio de modo** (proceso → rutina 1 → rutina 2; el segundo salto es kernel → kernel).
</details>

<details><summary><strong>40.</strong> Además del código y los datos estáticos, ¿qué conforma la imagen del proceso? — <em>2026-05-16 TT</em></summary>

**Heap, stack y PCB.**
</details>

<details><summary><strong>41.</strong> ¿Cómo se llama el bloqueo permanente en el que los procesos usan CPU sin progresar? — <em>2026-05-16 TT</em></summary>

**Livelock.**
</details>

<details><summary><strong>42.</strong> ¿Qué planificadores controlan el grado de multiprogramación? — <em>2026-07-04 R1 TM</em></summary>

**Largo y mediano plazo.**
</details>

<details><summary><strong>43.</strong> ¿Qué partes de la imagen de un proceso comparten sus hilos? — <em>2026-07-04 R1 TM</em></summary>

**Código, heap y datos** (se puede incluir el PCB).
</details>

<details><summary><strong>44.</strong> ¿Qué condición de deadlock se elimina con recursos read-only? — <em>2026-07-04 R1 TM</em></summary>

**Mutua exclusión.**
</details>

<details><summary><strong>45.</strong> Si un semáforo vale −2, ¿qué representa? — <em>2026-07-04 R1 TM</em></summary>

**Que hay 2 procesos bloqueados en ese semáforo.**
</details>

<details><summary><strong>46.</strong> Arquitectura que deja en kernel sólo lo esencial y corre drivers y filesystem en espacio de usuario — <em>2026-07-04 R1 TT</em></summary>

**Microkernel.**
</details>

<details><summary><strong>47.</strong> Algoritmos que sólo deciden cuando la CPU está libre — <em>2026-07-04 R1 TT</em></summary>

**Sin desalojo.**
</details>

<details><summary><strong>48.</strong> Primera etapa del ciclo de instrucción — <em>2026-07-04 R1 TT</em></summary>

**Búsqueda (fetch) de la instrucción.**
</details>

<details><summary><strong>49.</strong> Comportamiento de las soluciones de software (y algunas de hardware) ante un recurso no disponible — <em>2026-07-04 R1 TT</em></summary>

**Espera activa.**
</details>

<details><summary><strong>50.</strong> Problema cuando dos o más procesos modifican a la vez un recurso compartido — <em>2026-07-04 R1 TT</em></summary>

**Condición de carrera.**
</details>

<details><summary><strong>51.</strong> Estrategia de deadlock que puede bajar la utilización de recursos — <em>2026-07-04 R1 TT</em></summary>

**Prevención.**
</details>

<details><summary><strong>52.</strong> ¿Qué verifica el banquero antes de asignar? — <em>2026-07-04 R1 TT</em></summary>

**Que el sistema quede en estado seguro.**
</details>

---

## Parte 3 · Desarrollo: las que más se repiten

Escribilas en papel antes de abrir. Están ordenadas por probabilidad.

<details>
<summary><strong>D1. Prevención de deadlock: qué es, cómo se implementa y comparación con evasión</strong> — 21 de 29 parciales (2025-10-04 TM y TT, 2026-05-16 TT…)</summary>

**Qué es:** diseñar el sistema para que **al menos una de las 4 condiciones** (mutua exclusión, retención y espera, sin desalojo, espera circular) no pueda darse. Si una no se cumple, el deadlock es imposible.

**Formas de implementarla:**
1. **Sin retención y espera:** pedir todos los recursos juntos (si no se consiguen todos, no se da ninguno).
2. **Sin retención y espera (variante):** pedir de a un recurso, usarlo y liberarlo antes de pedir otro.
3. **Sin espera circular:** numerar los recursos y pedirlos sólo en orden creciente.
4. **Con desalojo:** si a un proceso le niegan un recurso, libera los que tenía.

**Comparación con evasión:**

| | Prevención | Evasión |
|---|---|---|
| Cómo | elimina una condición | mantiene al sistema en estado seguro (banquero en cada petición) |
| Flexibilidad para pedir | **baja** (políticas restrictivas) | **media** (sólo hay que declarar las máximas) |
| Overhead | **bajo** (no analiza estados) | **alto** (verifica cada petición) |
| Uso de recursos | puede ser **bajo** (hay recursos libres que no se pueden asignar) | mejor, aunque pesimista |

</details>

<details>
<summary><strong>D2. Condición de carrera con ejemplo en pseudocódigo (y cómo resolverla)</strong> — 17 de 29 (2025-10-04 TM y TT…)</summary>

**Qué es:** dos o más procesos/hilos acceden **concurrentemente** a un recurso compartido y **al menos uno lo modifica**; el resultado depende del orden de ejecución (no determinístico).

**Ejemplo:** `contador` global en 0, dos hilos hacen `contador = contador + 1`. Eso son 3 instrucciones de máquina:

```
REGISTRO <- MEMORIA
REGISTRO <- REGISTRO + 1
MEMORIA  <- REGISTRO
```

Si el hilo 1 se interrumpe después de la segunda, el hilo 2 hace las tres (contador = 1) y al volver el hilo 1 escribe **también 1**. Se perdió un incremento.

**Resolverlo:** con un semáforo `mutex = 1`, `wait(mutex)` antes y `signal(mutex)` después del incremento. **Deshabilitar interrupciones** también sirve, pero: no escala en multiprocesador (hay que avisarle a cada CPU) y un proceso de usuario no puede hacerlo (es instrucción privilegiada).

</details>

<details>
<summary><strong>D3. Cómo cumplen los semáforos los requisitos de una buena solución</strong> — 2025-05-24 TM, 2026-05-16 TM</summary>

- **Mutua exclusión:** sólo uno adquiere el semáforo; el resto queda bloqueado.
- **Progreso:** los únicos que pueden impedir que otro entre son los que también están haciendo `wait`.
- **Espera limitada:** los bloqueados esperan en la cola del semáforo y se despiertan en orden con cada `signal`.
- **Velocidad de los procesos:** funciona sin importar cuánto o cuán seguido usen la sección crítica.

**Contraejemplo** (lo piden): una solución por **turnos** estrictos cumple mutua exclusión pero **no progreso**: si es el turno de un proceso que no quiere entrar, el otro no puede entrar aunque la sección esté libre.

**Por qué necesitan soporte del SO** (2026-07-04 R1 TT): (1) `wait` y `signal` tienen que ser **atómicas**, y eso lo garantiza el SO haciéndolas syscalls; (2) tienen que poder **bloquear y desbloquear** procesos, y eso sólo lo hace el kernel.

</details>

<details>
<summary><strong>D4. Condiciones de deadlock y su relación con la prevención</strong> — 2025-05-24 TM, 2026-07-04 R1 TM</summary>

- **Mutua exclusión:** al menos un recurso no compartible.
- **Retención y espera:** un proceso retiene recursos mientras espera otros.
- **Sin desalojo:** los recursos no se pueden sacar por la fuerza; sólo los libera quien los tiene.
- **Espera circular:** cadena cerrada donde cada uno espera un recurso del siguiente.

Tienen que darse **las cuatro a la vez**. Prevención = impedir al menos una con políticas del SO (ver D1).

</details>

<details>
<summary><strong>D5. Medidas del SO al detectar un deadlock (ventaja y desventaja)</strong> — 2025-12-02 R1, 2022-10-15 TT</summary>

| Medida | Ventaja | Desventaja |
|---|---|---|
| Finalizar **todos** los procesos del deadlock | simple | alto costo: termina procesos de más |
| Finalizar **de a uno** hasta resolverlo | menor costo | más trabajo: elegir víctima y volver a correr la detección cada vez |
| **Desalojar recursos** | no termina procesos | hay que poder devolver al proceso a un estado consistente; puede generar starvation si siempre se elige la misma víctima |

</details>

<details>
<summary><strong>D6. Planificadores: transiciones, criterio y grado de multiprogramación</strong> — 2025-10-04 TM, 2026-05-16 TT</summary>

| Planificador | Transiciones | Criterio de ejemplo | ¿Modifica el grado de multiprogramación? |
|---|---|---|---|
| **Largo plazo** | new → ready (y exit) | mezcla de CPU bound e I/O bound | **Sí**, el que más |
| **Mediano plazo** | ready/blocked ⇄ suspendido (swap out / swap in) | memoria disponible, prioridad | **Sí** (al suspender o reactivar) |
| **Corto plazo** | ready → running, running → ready | FIFO, RR, SJF, prioridades… | **No** |

El estado **Exit** guarda temporalmente información del proceso terminado (estadísticas, código de retorno).

</details>

<details>
<summary><strong>D7. Transiciones de estado: ¿es posible?, ¿qué planificador decide?, ejemplo</strong> — 2026-07-04 R1 TM, 2017-05-27 R1 TM</summary>

- **Running → Ready:** sí. Corto plazo (desalojo por fin de quantum o por uno más prioritario).
- **Suspended/Ready → Ready:** sí. Mediano plazo (se libera memoria y se reactiva).
- **Running → Blocked:** sí, pero **no lo decide ningún planificador**: el proceso pide una E/S.
- **Ready → Blocked:** **no es posible** (un proceso que no ejecuta no puede pedir nada).

</details>

<details>
<summary><strong>D8. Servidor multiprocesador: qué combinación de procesos e hilos</strong> — 2026-05-16 TM, 2024-05-18 TM, 2023-10-07 TM</summary>

Razonar requisito por requisito (2026-05-16 TM: 32 procesadores, algoritmo propio, máximo paralelismo, tolerancia a fallas):
- **Algoritmo propio** de atención → **ULTs**, una por petición, planificados por la biblioteca.
- **Que un error fatal no tire todo** → **varios procesos**: cada uno con su memoria, un error no afecta a los demás.
- **Máximo paralelismo** → hasta **32 procesos**, o procesos con varios **KLTs**, para usar las 32 CPUs.

Desventaja a mencionar: más procesos = más overhead de creación y comunicación más cara.

</details>

<details>
<summary><strong>D9. Inversión de prioridades</strong> — 2026-05-16 TM</summary>

Con planificación por prioridades, un proceso **más prioritario** queda bloqueado mucho tiempo esperando un recurso que tiene uno **menos prioritario**, y en el medio ejecuta uno de prioridad intermedia. Se soluciona con **herencia de prioridades** (el que tiene el recurso hereda la prioridad del que lo espera).

Traza (prioridades P1 < P2 < P3): t=0 P1 toma R · t=1 llega P3, pide R y se bloquea · t=2 llega P2, desaloja a P1 y ejecuta. P3, el más prioritario, no avanza.

</details>

<details>
<summary><strong>D10. PCB, TCB y dónde guarda el SO la información de un proceso</strong> — 2026-05-16 TT</summary>

El SO usa el **PCB**: estado, contexto de ejecución y punteros a código, datos y heap. Con **KLTs**: un PCB por proceso (código, datos, heap) y un **TCB por hilo** (su contexto, su stack y su estado).

</details>

<details>
<summary><strong>D11. Imagen del proceso con pseudocódigo</strong> — 2025-12-02 R1, 2024-12-03 R1</summary>

```c
int global = 1;                       // datos
int main() {                          // nueva entrada del stack
    int local = 2;                    // stack
    char *nombre = malloc(10);        // "nombre" en el stack, apunta a 10 bytes del heap
}
```

</details>

<details>
<summary><strong>D12. VRR vs RR vs FIFO</strong> — 2025-12-02 R1</summary>

- **I/O bound:** VRR los favorece (cola prioritaria con el quantum remanente). RR y FIFO los tratan igual; FIFO los puede perjudicar mucho.
- **Inanición:** ninguno. VRR no la tiene porque el quantum de la cola prioritaria es lo que sobró y se agota.
- **Tiempo de respuesta promedio:** VRR mejor que RR para los I/O bound; FIFO puede ser muy malo si hay un CPU bound adelante.

</details>

<details>
<summary><strong>D13. Monolítico vs microkernel</strong> — 2025-10-04 TT</summary>

| | Monolítico | Microkernel |
|---|---|---|
| Mantenibilidad | menor (mucho acoplamiento) | mayor (módulos separados) |
| Overhead | menor (llamadas directas) | mayor (comunicación vía microkernel, cambios de modo/contexto) |
| Tolerancia a fallas | menor (una falla afecta a todo) | mayor (un módulo cae y el resto sigue) |

</details>

<details>
<summary><strong>D14. Por qué SJF con desalojo da menor espera promedio que FIFO</strong> — 2026-07-04 R1 TT</summary>

Ejecuta primero las ráfagas más cortas, así cada proceso espera lo menos posible. Ejemplo: ráfagas 5, 4 y 1 listas a la vez. SJF: 1, 4, 5 → esperas 0, 1, 5 → **promedio 2**. FIFO: 5, 4, 1 → esperas 0, 5, 9 → **promedio 4,66**. Desventajas de SJF: **starvation** de los largos y **más overhead**.

</details>

<details>
<summary><strong>D15. Cómo influyen las interrupciones en los estados del proceso</strong> — 2026-07-04 R1 TT</summary>

- Fin de quantum: **ejecutando → listo**.
- Fin de E/S: **bloqueado → listo** (o bloqueado/suspendido → listo/suspendido).
- Con desalojo, si el que se desbloquea es más prioritario que el que ejecuta, la interrupción termina en un **cambio de proceso**.

</details>

---

_Generado el 2026-10-02 a partir de las resoluciones de cátedra de 2025-10-04 (TM y TT),
2025-12-02, 2026-05-16 (TM y TT) y 2026-07-04 (TM y TT), y de las frecuencias de
`../estrategia.md`. Los dos recuperatorios del 2026-07-04 estaban reservados para simulacro;
se liberan para este repaso._
