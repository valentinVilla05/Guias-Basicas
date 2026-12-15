# Preguntas cortas de todos los años explicadas

> Suelen calificarse sobre 1 o 0.75 puntos en total del examen

## Enero 2023
Explica justificando tus respuestas si las siguientes afirmaciones son verdaderas o falsas (contestar solo verdadero o falso puntúa 0):

> **A) (0,5 puntos)** El principal objetivo de implementar una caché software de buffers de bloques de disco es reducir el número de operaciones de E/S a disco.

**Verdadera**

Los accesos a almacenamiento secundario (disco duro o SSD) son de órdenes de magnitud más lentos que los accesos a memoria principal (RAM). Al mantener en una zona de la RAM (la caché de buffers) los bloques de discos leídos o modificados recientemente el sistema operativo podrá resolver futuras peticiones sin necesidar de acudir al dispositivo físico

> **B) (0,5 puntos)** En las implementaciones actuales de la técnica de paginación por demanda, se tiende a usar un tamaño de página grande.

**Verdadero**

Con el aumento exponencial de la capacidad de la memoria física en los sistemas actuales, el desperdicio por fragmentación interna (el sobrante en la última página de cada proceso que suele quedar media vacía) ha perdido peso frente a la necesidad de gestionar grandes volúmenes de datos de forma eficiente , (además al usar páginas mayores reduce el tamaño de las tablas de páginas y disminuye el fallo de la TLB)

## Enero 2022

> **A)** Diga si es cierto o no la siguiente frase: “En un sistema operativo multihilo que utilice varios hilos a nivel de núcleo NO existen cambios de proceso, son cambios de hilo” Debe justificar de forma completa su contestación. (0.5 puntos)

**Falso** 
En un sistema con hilos a nivel de núcleo (kernel-level threads , KLT ), la CPu planifica y asigna el procesador a **hilos** , no a procesos completos , sin embargo si seleccionamos un hilo que pertenece a un **proceso diferente** cambia el estado de hilo, y por lo tanto tenemos que sustituir el entorno de ejecución completo del proceso (cambiar la tabla de página de la MMU (Memory Managment Unit), invalidar o actualizar la TBL y actualizar las estructuras de control) lo que resulta en un **cambio de proceso**

> **B)** Imagine que estamos en un sistema de tiempo compartido y de memoria virtual paginada. El proceso que se esta ejecutando crea un nuevo objeto de forma dinámica y hace una llamada al sistema para solicitar mas memoria. ¿Se producirá un cambio de proceso, un cambio de contexto? Considera todos los casos posibles y justifica tus respuestas. (0.5 puntos)

Depende del caso. (Siempre hay cambio de contexto pero no siempre hay cambio de proceso)

Al invocar una llamada al sistema , para ampliar el heap de forma dinámica ocurre una interrupción software (trap) que transfiere el control al núcleo.

* **Cambio de contexto (de modo usuario a modo núcleo)**: Se produce siempre que realizamos una llamada al sistema, la CPU debe conmutar de modo usuario a modo supervisor (kernel), guardando el estado de los registros de hilo/proceso actual en su pila.

* **Cambio de proceso**: Puede o no producirse

    * Caso 1: No hay cambio de proceso . La llamada al sistema únicamente amplía el espacio de direcciones virtuales del proceso en su tabla de páginas sin necesidad de asignar marcos físicos.

    * Caso 2: Si hay cambio de proceso. Ocurre cuando el proceso debe bloquearse o si al terminar la llamada al sistema el planificador decide expulsar al proceso porque se ha agotado su quantum de tiempo compartido o ha aparecido un proceso con una prioridad mayor

## Enero 2021

> 1. Responda detalladamente a las siguientes cuestiones sobre hiperpaginación (0.5 puntos):
> * ¿Qué es la hiperpaginación?
> * ¿Cual es la causa de la hiperpaginación?
> * Una vez que el sistema operativo detecta que se está produciendo hiperpaginación ¿Qué puede hacer el sistema operativo para eliminarla?


1. Es un estado de degradación del rendimiento en sistemas con memoria virutal paginada , en la que el sistema operativo dedica casi todo el tiempo de CPU a intercambiar páginas entre la memoria principal (RAM) y almacenamiento secundario (swapping/paginación), en lugar de ejecutar instrucciones útiles de procesos. Por lo tanto el uso efectivo de CPU cae bastante

2. Ocurre cuando la suma de los conjuntos de trabajo (Working sets ( el conjunto de páginas que cada proceso necesita )) de todos los procesos activos supera a la capacidad total de los marcos físicos disponibles en memoria principal . Al faltar espacio, si necesitamos cargar una página , esta debe ser remplazada por otra que se encuentre en RAM, generando una secuencia de fallos de páginas.

3. Para eliminar la hiperpaginación podemos: **Suspender procesos** (Swap out): Seleccionar uno o varios procesos (los de menor prioridad, mayor tamaños, que generen más fallos...) y volcar su espacio de direcciones al disco, liberando todos los marcos físicos que estaba usando

> 2. Explica y Justifica tus respuestas. ¿Cuáles son las diferencias entre una excepción (trap) y una interrupción? (0.25 puntos)

| Criterio | Interrupción (Interrupt) |  Excepción (Trap) | 
| -- | -- | -- | 
| **Origen** | **Externo a la CPU** | **Interno en la cpu** generado por la ejecución de una instrucción del programa actual | 
| **Sincronía** | **Asíncrona**. Puede ocurrir en cualquier momento independientemente de la instrucción que esté ejecutando el procesador | **Síncrona**: Consecuencia directa de ejecutar una instrucción concreta | 
| **Propósito/Causa** | Notificar eventos de E/S completados, expiración del quantum de tiempo o señales hardware externas | Señalar errores de ejecución (división por 0, acceso ilegal a memoria, fallo de página)  |

## Julio 2021
> 1) ¿Puede un sistema operativo mulithilo que utilice varios hilos a nivel de usuario puede lograr un mejor rendimiento en un sistema multiprocesador que en un sistema de un sólo procesador? (0.25 puntos)

**No**. Los hilos a nivel de usuario se gestionan íntegramente mediante una biblioteca en espacio de usuario, por lo que el  núcleo del sistema operativo desconoce su existencia y solo percibe un único hilo de ejecución a nivel de kernel , por lo que el planificador únicamente puede asignar ese proceso a un **solo procesador** en cada instante de tiempo. 

> 2) Considera el parámetro Δ (ventana del conjunto activo) en el modelo de conjunto de trabajo. ¿Cuál es el efecto de establecer un valor pequeño Δ en la frecuencia de fallos de página y en el número de procesos activos (no suspendidos) que se ejecutan actualmente en el sistema? ¿Cuál es el efecto cuando se ajusta Δ a un valor muy alto? (0.5 puntos)

El parámetro Δ define la ventana de referencias recientes de memoria , que determina qué páginas forman el conjunto activo de un proceso y deben permanecer en RAM

* **Cuando Δ es muy pequeño**:
    * **Frecuencia de fallos de página**: Aumenta .Una ventana demasiado estrecha no alcanza a capturar la localidad temporal completa del proceso , por lo que se producirán muchos más fallos de página
    * **Número de procesos activos**: Aumenta . Al reducir el tamaño del conjunto de trabajo de cada proceso, cada uno ocupa menos marcos físicos , por lo que sse podría admitir más procesos en memoria , sin embargo aumentaría el riesgo de **hiperpaginación**

* **Cuando Δ es muy alto**:
    * **Frecuencia de fallos de página**: Disminuye. La ventana retiene en memoria las páginas actuales y las usadas en fases anteriores que ya no se usan (evitando la expulsión prematura)
    * **Número de procesos activos**: Disminuye. Como se le dedican más marcos a cada proceso, se agota la memoria disponible, por lo que el Sistema operativo tendrá que suspender procesos (swap out), reduciendo el grado de la multiprogramación de la CPU

## Enero 2020

> 1) Para cada una de estas operaciones, señale cuáles deben ser privilegiadas y por qué. Utilice un máximo de 80 palabras para cada apartado: 1. Modificar la cola de preparados. 2. Reprogramar el reloj de interrupciones. 3. Seleccionar el proceso que se debe ejecutar aplicando un algoritmo de planificación. (0.5 puntos)

1. **Modificar la cola de preparados: Modo privilegiado**. La cola de preparados es una estructura crítica del núcleo, que controla qué procesos acceden a la CPU. Si un proceso de usuario pudiera alterarla directamente este lo podría monipolizar y eliminar otros procesos

2. **Reprogramar el reloj de interrupciones: Modo privilegiado**. El temporizador hardware genera interrupciones de forma periódica , que permiten al SO recuperar el control de la CPU al expirar un cuanto de tiempo . Si un programa de usuario pudiera reprogramarlo o desactivarlo podría eliminar interrupciones de reloj, apoderandose de forma prolongada de la CPU

3. **Seleccionar el proceso que se debe ejecutar aplicando un algoritmo de planificación: Modo usuario**.  Ejecutar el cálculo para decidir que proceso debería ir después solo implica leer datos y aplicar la regla de ordenación que esté en uso, sin alterar el estado del hardware ni estructuras protegidas.

> 2) ¿Qué es el spooling?, ¿Cómo se implementa? (0.25 puntos)

Es una técnica de gestión de Entrada/salida mediante la cual los datos destinados a un dispositivo periferico lento o de acceso exclusivo (típicamente una impresora) se interceptan y almacenan temporalmente en un medio de acceso rápido y de gran capacidad (el disco), permitiendo que los procesos continúen su ejecución sin quedar bloqueados esperando a que el dispositivo físico termine

Implementación:
1. **Área de almacenamiento en disco (cola de spool)**: El sistema operativo reserva un directorio o espacio específico en disco donde crea archivos temporales por cada trabajo enviado

2. **Proceso demonio (daemon o spooler)**: Un proceso en segundo plano gestiona dicha cola de trabajos de forma secuencial (FIFO o prioridades), leyendo los archivos del disco y enviándolos al controlador de dispositivo, eliminando cada archivo temporal una vez complete la transferencia

## Enero 2019
> 1) En un equipo se ha observado la carga del planificador de procesos y resulta que en los últimos diez minutos se han estado ejecutando cien procesos. Todos ellos siguen sin finalizar en el momento actual. Por su parte, el tamaño medio de la cola de preparados ha sido de 0,17 procesos durante ese intervalo. Habiendo tantos procesos activos, ¿cómo se puede explicar un tamaño tan pequeño para la cola de preparados? (0.25 puntos)

* La gran mayoría de esos 100 procesos pasan casi todo su tiempo en estado **Bloqueado / Esperado** y no en la cola de preparados

* Cuando uno de estos procesos recibe el evento que esperaba para salir del estado **bloqueado**, pasa a una cola de preparados , ejecuta una ráfada muy corta de CPU y vuelve a bloquearse rápidamente. Por eso la cola de preprados está cerca de 0 , debido al poco tiempo que pasan en esta cola .

> 2) Definición de proceso y de hilo. Indicar qué ventajas e inconvenientes puede tener que el sistema operativo implemente los hilos o que se se haga a nivel de usuario (0.5 puntos)

* **Proceso**. Es un programa en ejecución junto con su entorno de recursos: espacio de direcciones propio (código, datos,pila y heap), descriptores de archivos abiertos , privilegios y al menos un flujo de ejecución. Es la mínima unidad de asignación de recursos y protección

* **Hilo**: Es la unidad básica de utilización de la CPU dentro de un proceso. . Consa de un identificador, contador de programa, conjunto de registros y pila propios, pero comparte con los demás hilos del mismo proceso el espacio de direcciones, el código , los datos globales y los recursos abiertos

| Criterio | Hilos a nivel de usuario (ULT) | Hilos a nivel de núcleo (KLT) |
|---|---|---|
| **Ventajas** | • Cambio de contexto rápido, sin llamadas al sistema.<br>• Planificación flexible por la aplicación.<br>• Mayor portabilidad entre sistemas operativos. | • Paralelismo real en varios núcleos de CPU.<br>• Un hilo bloqueado no detiene a los demás. |
| **Inconvenientes** | • Si un hilo se bloquea, se bloquea todo el proceso.<br>• No permiten paralelismo real entre varias CPU. | • Mayor coste al crear y cambiar hilos por las llamadas al sistema.<br>• Mayor consumo de recursos del núcleo (TCB). |

## Julio 2019
> 1) En un sistema de gestión de memoria por paginación, ¿es recomendable que el tamaño de página sea potencia de 2?. Justifica la respuesta. (0,25 puntos)

**Sí**, ya que permite:
1. **Traducción rápida de direcciones**: Si el tamaño de página es una potencia de dos (2^n bytes) , una dirección lógica de $m$ bits se divide de forma inmediata y sin operaciones aritméticas: los $m-n$ bits menos significativos indican directamente el **número de páginas** y los $n$ bits menos significativos el **desplazamiento** dentro de esa página

2. **Sustitución de cálculos costosos por manipulación de bits**: Si el tamaño de página no fuese potencia de 2, la Unidad de gestión de memoria (MMU) tendría que calcular el número de páginas mediante una división entera: (dirección / tamaño) y el desplazamiento mediante: (dirección mod tamaño) en cada acceso a memoria, lo que es sumamente lento para el hardware 


> 2) Gracias a la multiprogramación, es posible que dos procesos se completen en un tiempo menor que si se ejecutaran de forma secuencial, incluso en un computador con un solo procesador. Explique por qué esto es posible, si el procesador sólo puede ejecutar una instrucción en cada instante. (0.5 puntos)

Es posible gracias al **solapamiento entre el uso de la CPU y las operaciones de Entrada/Salida (E/S)** siempre que los procesos alternen ráfagas de cómputo con esperas de E/S

* **Ejecución secuencial**: Si se ejecuta primero el proceso A y luego el B, cada vvez que A realiza una operación lenta de E/S (leer de disco, esperar datos de red, etc..), la CPu queda completamente ociosa esperando a que el controlador de dispositivo termine

* **Ejecución con multiprogramación**: Aunque la CPu sigue ejecutando una única instrucción a la vez , cuando el proceso A se bloquea esperando una E/S, el sistema operativo conmuta el procesador al proceso B, entonces mientras el dispostivo de E/S atiende al proceso A en paralelo por hardware (DMA/controladores) , la CPU avanza ejecutando instrucciones del proceso B


## Enero 2018

> 1) Cómo consiguió la multiprogramación aumentar el rendimiento de los sistemas con un solo procesador. (0.25 puntos)

* **Mecanismo principal**: Manteniendo varios procesos cargados simultáneamente en la memoria princiapl para evitar que la PCU quede ociosa cuando el proceso en ejecución debe detenerse cuando el proceso en eejcución debe detenerse (al esperar E/S u otro evento externo)


* **Solapamiento CPU - E/S**: Cuando el proceso activo se bloquea, el sistema operativo realiza un cambio de contexto rápido y asigna el procesador a otro proceso listo en la cola de preparados . Mientras los controladores periféricos o el DMA atienden la operación de E/S del primer proceso de forma autónoma , la CPU ejecuta instrucciones del segundo, incrementando drásticamente la tasa de utilización del procesador y la productividad global del sistema

> 2) En la planificación de procesos, ¿qué algoritmo de planificación es el que mejor se adapta a la naturaleza de los procesos?, ¿por qué? (0.5 puntos)

* **Algoritmo**: Colas multinivel realimentadas (Multilevel Feedback Queue, MLFQ)

* **Comportamiento heterogéneo y cambiante**: En un sistema real conviven procesos interactivos / limitados por E/S y procesos de cálculo intensivo e incluso un mismo proceso cambia de fase a lo largo de su ejecución

* **Adaptación dinámica sin conocimiento previo**: A diferencia de algorítmos teóricos como SJF o SRTF que requieren conocer de antemao la duración de las ráfagas de CPU, MLFQ infiere el comportamiento de cada proceso observado su uso real del procesador mediante múltiples colas con distinta prioridad y cuanto de tiempo

    * Si un proceso aguanta su quantum completo este desciente a una cola de menor prioridad , evitando que monipolice la CPU

    * Premia la interactividad y la E/S: Si un proceso cede la CPU voluntariamente antes de acabar su quantum , se mantiene en las colas de alta prioridad, garantizando tiempos de respuestas inmediatos
    
    * Evita la inanición: También incorpora mecanismos de envejecimiento, asegurando que incluso procesos que se encuentran en colas de menor prioridad

## Enero 2017

> 1) Determine si la siguiente afirmación es verdadera o falsa: “En un sistema multiprogramación dos procesos cuyos tiempos de ejecución son t1 y t2 y que se ejecutan de forma secuencial con un sólo CPU, se pueden ejecutar ambos procesos en un tiempo total inferior a t1 + t2. (0.25 puntos)

* **Verdadero**, esto se produce gracias al solapamiento de la CPU- E/S

Los tiempos secuenciales t1 y t2 incluyen tanto el tiempo de cómputo en procesador como los interavlos en los que cada proceso permanece bloqeuado (esperando a dispositivos periféricos)

En un sistema multiprogramado, cuando el primer proceso se bloquea por una operación de E/S , el sistema operativo conmuta la CPU al segundo proceso. MIentras los controladores hardware atienden la E/S del primero en paralelo, la CPU ejecuta instrucciones del segundo, reduciendo el tiempo total transucrrido debajo de t1+t2

> 2) ¿Pueden estar ejecutándose simultáneamente varios sistemas operativos en un mismo computador? ¿Qué utilidad podría tener? ¿Cuáles podrían ser los inconvenientes? (0.5 puntos)


**Si es posible**, mediante técnicas de virtualización (hipervisores tipo 1 (bare-metal) o de tipo 2 (Virtual box) ) o mediante contenedores cuando comparten el mismo núcleo. El hipervisor abstrae el hardware físico y asigna los recursos virtuales aislados a cada sistema operativo invitado

* **Utilidades**:

* **Consolidación de Servidores**: Aprovechar mejor la capacidad de máquinas físicas permiten ejecutar varios servicios aislados en un mismo equipo, reduciendo costes tanto de hardware, espacio y costes

* **Compatibilidad multiplatarofmra y pruebas**: Ejecutar aplicaciones diseñadas para distintos sistemas en la misma máquina o realizar pruebas de desarrollo (sandboxes)

* **Aislamiento y tolerancia a fallos**: Un fallo rave o compromiso de seguridad en un so invitado no afecta directamente a los demás sistemas virtuales ni al anfitrión

* **Inconveniente**: 

* **Sobrecarga del rendimiento**: Consume ciclos de CPU, RAM y nacho de banda de E/S

* **Contención de recursos físicos**: Si varios so demandan gran cantidad de memoria, CPU o acceso a disco compiten por el hardware real , degradando el rendimiento global

* **Mayor complejidad de gestión**: Requiere administrar redes virtuales, almacenamientos compartidos, copias de seguridad especificas ...


## Enero 2016
> 1) ¿Para qué sirven las interrupciones? (0,25 puntos)

* **Gestión eficiente de E/S:** Permiten que los periféricos avisen a la CPU al terminar una operación, evitando la espera activa (*polling*) y posibilitando el solapamiento entre cálculo y E/S.
* **Control de la multiprogramación:** Las interrupciones periódicas del temporizador permiten al SO recuperar el control de la CPU al agotarse el *quantum* de un proceso, evitando monopolios y facilitando el tiempo compartido
* **Atención de eventos críticos:** Permiten responder de inmediato ante fallos de hardware o señales urgentes

> 2) ¿Cuáles son las diferencias entre una excepción (trap) yuna interrupción? (0,25 puntos)
* **Origen:** La **interrupción** es externa a la CPU (generada por hardware periférico o reloj), mientras que la **excepción** es interna (provocada por la propia CPU al ejecutar una instrucción).
* **Sincronía:** La **interrupción** es asíncrona (ocurre en cualquier instante independiente de la instrucción actual); la **excepción** es síncrona y reproducible en el mismo punto de ejecución
* **Finalidad:** La **interrupción** notifica eventos externos (fin de E/S, tic de reloj); la **excepción** gestiona errores de ejecución (división por cero, fallo de página) o llamadas al sistema

> 3)  ¿Puede un programa de usuario generar de forma indirecta alguna interrupción? Si así fuera ¿con qué propósito lo habría? (0,25 puntos)

* **Sí**, de dos formas indirectas:
  * **Interrupción software (*trap*):** Mediante llamadas al sistema (`syscall`) para solicitar al núcleo servicios privilegiados que el usuario no puede ejecutar directamente (abrir archivos, pedir memoria, acceder a red).
  * **Interrupción hardware:** Al solicitar una operación de E/S o provocar un fallo de página; cuando el controlador de disco o periférico termina la transferencia, lanza una interrupción hardware para que el SO desbloquee al proceso.