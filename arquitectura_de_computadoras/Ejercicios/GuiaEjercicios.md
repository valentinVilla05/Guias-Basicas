# Guía de Ejercicios: Arquitectura de Computadores


## Tema 1: Mejora del Rendimiento y Ley de Amdahl

> Aviso: Es posible que este tema no entre en el examen. Hay ejercicios en los apuntes, pero en Platea no aparece el apartado específico de «Ejercicios» como ocurre en los demás temas

---

### 1. Conceptos Fundamentales

La **Ley de Amdahl** es un principio fundamental en la arquitectura de computadores que permite cuantificar la mejora máxima esperada en el rendimiento de un sistema cuando únicamente se optimiza una parte específica del mismo.

La premisa principal es intuitiva: la aceleración global de un programa está estrictamente limitada por la fracción del tiempo de ejecución que **no** se ve afectada por la mejora.

#### Variables y Notación

| Variable | Definición | Representación y Notas |
| :--- | :--- | :--- |
| $T_{\text{original}}$ | Tiempo de ejecución original | Tiempo total que tarda el programa antes de aplicar cualquier mejora. |
| $T_{\text{mejorado}}$ | Tiempo de ejecución mejorado | Tiempo total que tarda el programa después de aplicar la mejora. |
| $f$ | Fracción mejorada | Porcentaje del tiempo de ejecución *original* que ocupa la parte a mejorar. Se expresa siempre en tanto por uno (ej. $20\% = 0.20$). |
| $1 - f$ | Fracción no mejorada | Porcentaje del tiempo de ejecución *original* que no sufre ninguna modificación (ej. código secuencial). |
| $k$ | Factor de aceleración local | Número de veces que se acelera *únicamente* la parte mejorada (o número de procesadores en paralelo). |
| $G$ (o $S$) | Ganancia en velocidad (*Speedup*) | Relación entre el tiempo original y el tiempo mejorado. Indica cuántas veces es más rápido el nuevo sistema. |

---

### 2. Formulario Esencial

Existen tres expresiones matemáticas derivadas de la misma base que permiten resolver cualquier problema de este tema.

#### A. Tiempo de ejecución mejorado
Calcula cuánto tardará el programa tras aplicar la optimización:

$$\boxed{T_{\text{mejorado}} = T_{\text{original}} \times \left( (1 - f) + \frac{f}{k} \right)}$$

#### B. Ganancia en velocidad (Speedup)
Determina cuántas veces es más rápido el sistema mejorado respecto al original:

$$\boxed{G = \frac{T_{\text{original}}}{T_{\text{mejorado}}} = \frac{1}{(1 - f) + \frac{f}{k}}}$$

#### C. Ganancia máxima teórica (Límite cuando $k \to \infty$)
Si la parte mejorada se hiciera infinitamente rápida (tiempo de ejecución nulo, $\frac{f}{\infty} = 0$), la ganancia máxima alcanzable sería:

$$\boxed{\lim_{k \to \infty} G = \frac{1}{1 - f}}$$

---

### 3. Casos Particulares y Consideraciones Clave

1. **Sin mejora ($f = 0$):** Si la mejora afecta al $0\%$ del tiempo de ejecución, la ganancia es $G = 1$ (el rendimiento permanece igual).
2. **Mejora total ($f = 1$):** Si la mejora afecta al $100\%$ del tiempo de ejecución, la ganancia coincide exactamente con el factor de aceleración local ($G = k$).
3. **Diferencia entre factor multiplicativo y porcentaje de mejora:**
   * Un resultado de $G = 1.22$ significa que el sistema es **1.22 veces más rápido**.
   * Expresado en porcentaje, representa una **mejora del 22%**, lo cual se obtiene mediante la operación $(G - 1) \times 100$.
4. **Regla de oro para elegir mejoras:** A menudo resulta más efectivo aplicar una mejora moderada ($k$ pequeño) a una parte que consume mucho tiempo ($f$ grande), que aplicar una mejora drástica ($k$ muy grande) a una parte que representa una fracción mínima del tiempo total.

---

### 4. Ejercicios Resueltos Paso a Paso

#### Ejemplo 1: Comparación de dos mejoras mutuamente excluyentes
**Enunciado:** ¿Qué cambio es más efectivo en un procesador determinado?
* **Opción A:** Acelerar 10 veces únicamente la operación de raíz cuadrada en punto flotante, que ocupa el $20\%$ del tiempo de ejecución.
* **Opción B:** Acelerar 2 veces todas las operaciones en punto flotante, que constituyen el $50\%$ del tiempo total de ejecución.

**Resolución:**

Para la **Opción A** ($f = 0.20$, $k = 10$):

$$G_{SQ} = \frac{1}{(1 - 0.20) + \frac{0.20}{10}} = \frac{1}{0.80 + 0.02} = \frac{1}{0.82} \approx 1.22$$

Esto equivale a una mejora del **22%**.

Para la **Opción B** ($f = 0.50$, $k = 2$):

$$G_{FP} = \frac{1}{(1 - 0.50) + \frac{0.50}{2}} = \frac{1}{0.50 + 0.25} = \frac{1}{0.75} \approx 1.33$$

Esto equivale a una mejora del **33%**.

**Conclusión:** Es más efectivo mejorar toda la unidad de punto flotante (**Opción B**), ya que ofrece una ganancia del 33% frente al 22% de la Opción A.

---

#### Ejemplo 2: Cálculo de mejora porcentual a partir del tiempo de ejecución
**Enunciado:** El $10\%$ del tiempo de ejecución de un programa es consumido por operaciones en punto flotante (PF). Se mejora la implementación de las operaciones PF reduciendo su tiempo a la mitad ($k = 2$). ¿Cuál es el porcentaje de mejora?

**Resolución:**

Datos: $f = 0.10$, $1 - f = 0.90$, $k = 2$.

Calculamos el tiempo mejorado en función del tiempo original:

$$T_{\text{mejorado}} = T_{\text{original}} \times \left( 0.90 + \frac{0.10}{2} \right) = T_{\text{original}} \times (0.90 + 0.05) = T_{\text{original}} \times 0.95$$

Calculamos la ganancia global:

$$G = \frac{T_{\text{original}}}{T_{\text{mejorado}}} = \frac{T_{\text{original}}}{T_{\text{original}} \times 0.95} = \frac{1}{0.95} \approx 1.053$$

**Conclusión:** El rendimiento mejora en un **5.3%** (dado que $(1.053 - 1) \times 100 = 5.3\%$).

---

#### Ejemplo 3: Paralelización con múltiples procesadores
**Enunciado:** ¿Cuál es la mejora de la velocidad de una aplicación cuando se ejecuta el $90\%$ del trabajo sobre 100 procesadores en paralelo? El $10\%$ restante no admite ejecución en paralelo.

**Resolución:**

Datos: $f = 0.90$, $1 - f = 0.10$, $k = 100$.

Calculamos el nuevo tiempo de ejecución:

$$T_{\text{mejorado}} = T_{\text{original}} \times \left( 0.10 + \frac{0.90}{100} \right) = T_{\text{original}} \times (0.10 + 0.009) = T_{\text{original}} \times 0.109$$

Calculamos la ganancia global:

$$G = \frac{T_{\text{original}}}{T_{\text{original}} \times 0.109} = \frac{1}{0.109} \approx 9.17$$

**Conclusión:** El uso de 100 procesadores multiplica la velocidad de la aplicación por **9.17**.

---

#### Ejemplos 4 y 5: Ganancia actual y ganancia máxima teórica
**Enunciado:** La utilización de un procesador es del $60\%$ del tiempo total de ejecución de una aplicación.
1. ¿En cuánto aumentará el rendimiento del sistema si se duplica la velocidad del procesador ($k = 2$)?
2. ¿Cuál es la ganancia máxima que se puede conseguir utilizando este procesador?

**Resolución:**

Datos: $f = 0.60$, $1 - f = 0.40$.

**Apartado 1** ($k = 2$):

$$G = \frac{1}{(1 - 0.60) + \frac{0.60}{2}} = \frac{1}{0.40 + 0.30} = \frac{1}{0.70} \approx 1.43$$

El rendimiento aumenta un **43%**.

**Apartado 2** (Límite cuando $k \to \infty$):

$$\lim_{k \to \infty} G = \frac{1}{1 - f} = \frac{1}{1 - 0.60} = \frac{1}{0.40} = 2.5$$

**Conclusión:** El rendimiento máximo posible que se puede alcanzar mejorando indefinidamente ese procesador es de **2.5 veces** el rendimiento original.

---

#### Ejemplos 6 y 7: Sistema multiprocesador con código secuencial y paralelizable
**Enunciado:** Se tiene un sistema con $p$ procesadores y se quiere paralelizar una aplicación donde el $10\%$ del código es secuencial y el resto es paralelizable a través de 15 procesadores.
1. ¿Cuál es la ganancia en velocidad?
2. ¿Cuál es la ganancia máxima alcanzable mediante procesadores en el tiempo paralelizable?

**Resolución:**

Datos:
* Parte secuencial (no mejorable): $1 - f = 0.10$
* Parte paralelizable (mejorable): $f = 1 - 0.10 = 0.90$
* Número de procesadores: $k = 15$

**Apartado 1** ($k = 15$):

$$G = \frac{1}{0.10 + \frac{0.90}{15}} = \frac{1}{0.10 + 0.06} = \frac{1}{0.16} = 6.25$$

El rendimiento aumenta **6.25 veces** con 15 procesadores.

**Apartado 2** (Límite cuando $k \to \infty$):

$$\lim_{k \to \infty} G = \frac{1}{1 - f} = \frac{1}{0.10} = 10$$

**Conclusión:** La ganancia máxima con dicha mejora llega a ser **10 veces** el rendimiento original, independientemente de cuántos procesadores adicionales se añadan al sistema.

# Tema 2: Segmentación


## 1. Qué es la segmentación (en una frase)

Un procesador normal termina una instrucción entera antes de empezar la siguiente. Un procesador **segmentado** (*pipeline*) divide cada instrucción en **5 pasos** (como una cadena de montaje de coches) para poder trabajar con varias instrucciones a la vez.

Cada paso dura **1 ciclo de reloj**:

| Paso | Significado | Qué hace |
| :--- | :--- | :--- |
| **IF** | Fetch | Busca la instrucción. |
| **ID** | Decode | La lee y **saca los valores de los registros** que necesita. |
| **EX** | Execute | Hace la operación matemática (sumar, restar, calcular dirección de memoria). |
| **MEM** | Memory | Lee o escribe en la memoria RAM (solo las instrucciones `lw` y `sw`). |
| **WB** | Write Back | **Guarda el resultado** en el registro destino. |

---

## 2. Cómo leer una instrucción RISC-V (sin equivocarse)

En el examen solo te tienes que fijar en **qué registro se modifica (destino)** y **qué registros se leen (fuentes)**.

* **Regla general:** El primer registro es el destino (se **escribe**). Los demás se **leen**.
  * `add a1, a1, s0` -> Escribe `a1` | Lee `a1` y `s0`.
  * `addi t0, t0, 4` -> Escribe `t0` | Lee `t0`.
  * `lw s0, 0(t0)` -> Escribe `s0` | Lee `t0`.
* **Excepción (`blt`, `beq`, `sw`):** No escriben en ningún registro; todos los registros que aparecen se **leen**.
  * `blt t0, t1, ini` -> No escribe nada | Lee `t0` y `t1`.

---

## 3. El único problema: Riesgo de datos (RAW)

Ocurre cuando una instrucción necesita **leer** un registro que la instrucción de arriba **todavía no ha terminado de calcular y guardar**.

Para resolver estos ejercicios existen **tres reglas de oro**. Si te aprendes estas tres reglas, sacas un 10.

### Regla 1: El adelantamiento (*Bypass* o *Forwarding*)
En vez de esperar a que el dato llegue hasta el final (**WB**), el procesador tira un cable directo desde donde se acaba de calcular el resultado hasta la entrada de **EX** de la siguiente instrucción.

Hay dos casos posibles:

1. **La de arriba es una operación normal (`add`, `addi`, `sub`, `mul`, `lui`):**
   * El resultado ya está listo al terminar su **EX**.
   * **Consecuencia:** La instrucción de abajo **no para nunca** (0 burbujas `-`).
   * **Etapa de origen del bypass:** `EX`.

```
Ciclo:              1    2    3    4    5    6
I1 (add):         [ IF ][ ID ][ EX ][ MEM][ WB ]
                                 |
                                 +--- (cable directo / bypass)
                                      v
I2 (sub):               [ IF ][ ID ][ EX ][ MEM][ WB ]
```
2. **La de arriba es una carga de memoria (`lw`) y la de abajo usa ese registro:**
   * El dato que trae `lw` no está listo hasta que termina su **MEM**.
   * Como la instrucción de abajo lo necesita antes de empezar su **EX**, no llega a tiempo.
   * **Consecuencia:** La instrucción de abajo **se para 1 ciclo** (pones un `-` justo antes de su `EX`).
   * **Efecto dominó:** Al pararse esa instrucción en `ID`, la instrucción que viene justo debajo en la tabla **también se para 1 ciclo** (pones un `-` justo antes de su `ID`) para no pisarla.
   * **Etapa de origen del bypass:** `MEM`.

```
Ciclo:              1    2    3    4    5    6    7
I1 (lw):          [ IF ][ ID ][ EX ][ MEM ][ WB ]
                                       |
                                       +--- (cable directo / bypass)
                                            v
I2 (add):              [ IF ][ ID ][ -- ][ EX ][ MEM][ WB ]
                                     ^
                                1 burbuja

I3 (otra):                    [ IF ][ -- ][ ID ][ EX ][ MEM][ WB ]
                                       ^
                                  efecto dominó
```
### Regla 2: Leer y escribir en el mismo ciclo
Cuando el enunciado dice *"las lecturas y escrituras en el banco de registros se realizan en mitades de ciclo diferentes"*, significa que en un mismo ciclo primero se escribe (`WB`) y luego se lee (`ID`).

* **Cómo detectarlo en la tabla:** Mira en vertical (misma columna / mismo ciclo). Si la instrucción de arriba tiene una **`W`** y una instrucción de abajo tiene un **`ID`** en la misma columna, **y usan el mismo registro**, ese registro se lee actualizado directamente.
* **Ojo:** Esto **NO** es un *bypass*. Se cuenta aparte en el apartado **(c)** del examen.

### Regla 3: Latencia de más de 1 ciclo (ej. `mul` de 2 ciclos)
Si una unidad tarda 2 ciclos en operar:
* Escribes dos **`E`** seguidas (`E` `E`).
* La instrucción de abajo que va en el cauce se frena con un `-` antes de su `E` para respetar el orden de salida.

---

## 4. Plantilla de resolución paso a paso (para el examen)

Cuando te den el código en blanco, haz exactamente esto:

1. **Coloca la primera instrucción** en diagonal empezando en el ciclo 1: `IF` `ID` `E` `M` `W`.
2. **Baja a la siguiente instrucción** e intenta empezarla un ciclo después.
3. **Pregúntate siempre:** *¿Esta instrucción lee el registro que escribe la de arriba?*
   * **NO:** La escribes normal, pegada en diagonal.
   * **SÍ, y la de arriba es `lw`:** Pones una burbuja **`-`** antes de tu `E` (y recuerda que la siguiente instrucción llevará un `-` antes de su `ID`). Apuntas un **bypass desde `MEM`**.
   * **SÍ, y la de arriba es `add`/`addi`/`sub`/`lui`:** No pones burbuja. Apuntas un **bypass desde `EX`**.
4. **Mira hacia arriba 2 o 3 filas** para comprobar si coincide una `W` con tu `ID` en la misma columna y con el mismo registro. Si coincide, apúntalo para el apartado **(c)**.

## Ejemplo Práctico Resuelto Paso a Paso (Nivel Examen)

Vamos a resolver el **Ejercicio 1** aplicando exactamente las tres reglas de oro de la guía anterior.

### Enunciado y Código
Configuración del procesador RISC-V:
* Detección de riesgos de datos y adelantamientos (*bypass*).
* Lecturas y escrituras en el banco de registros en mitades de ciclo diferentes.
* Todas las unidades funcionales tienen 1 ciclo de latencia.

* `(1) lw   s0, 0(t0)`
* `(2) add  a1, a1, s0`
* `(3) addi t0, t0, 4`
* `(4) lw   s0, 0(t0)`
* `(5) add  a2, a1, s0`
* `(6) addi t0, t0, 4`
* `(7) blt  t0, t1, ini`

---

### Paso 1: Análisis previo de dependencias (Quién escribe y quién lee)

| Instrucción | Registro que escribe (Destino) | Registros que lee (Fuentes) |
| :--- | :--- | :--- |
| `(1) lw s0, 0(t0)` | **s0** | t0 |
| `(2) add a1, a1, s0` | **a1** | a1, **s0** |
| `(3) addi t0, t0, 4` | **t0** | t0 |
| `(4) lw s0, 0(t0)` | **s0** | **t0** |
| `(5) add a2, a1, s0` | **a2** | **a1**, **s0** |
| `(6) addi t0, t0, 4` | **t0** | t0 |
| `(7) blt t0, t1, ini` | *(Ninguno)* | **t0**, t1 |

---

### Paso 2: Diagrama de Ejecución (Tabla de Ciclos)

| Instrucción | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **(1) `lw s0, 0(t0)`** | IF | ID | E | M | W | | | | | | | | |
| **(2) `add a1, a1, s0`** | | IF | ID | `-` | E | M | W | | | | | | |
| **(3) `addi t0, t0, 4`** | | | IF | `-` | ID | E | M | W | | | | | |
| **(4) `lw s0, 0(t0)`** | | | | | IF | ID | E | M | W | | | | |
| **(5) `add a2, a1, s0`** | | | | | | IF | ID | `-` | E | M | W | | |
| **(6) `addi t0, t0, 4`** | | | | | | | IF | `-` | ID | E | M | W | |
| **(7) `blt t0, t1, ini`** | | | | | | | | | IF | ID | E | M | W |

---

### Paso 3: Explicación ciclo por ciclo

* **(1) `lw s0, 0(t0)`:** Al ser la primera instrucción, avanza sin restricciones desde el ciclo 1 al 5 (`IF`, `ID`, `E`, `M`, `W`).
* **(2) `add a1, a1, s0`:** Comienza en el ciclo 2 (`IF`) y decodifica en el 3 (`ID`).
  * *Dependencia:* Necesita el valor de **`s0`**, que está siendo cargado por el `lw` de la instrucción (1).
  * *Regla aplicada:* En un `lw`, el dato no está disponible hasta el final de la etapa `M` (ciclo 4).
  * *Resultado:* Se introduce **1 burbuja (`-`)** en el ciclo 4 y ejecuta `E` en el ciclo 5. Se registra un **bypass de `s0` desde `MEM` hacia la instrucción (2)**.
* **(3) `addi t0, t0, 4`:** Comienza en el ciclo 3 (`IF`).
  * *Efecto dominó:* Como la instrucción (2) está detenida en el ciclo 4 (`-`), la instrucción (3) no puede pasar a `ID` para evitar sobrescribir los registros del cauce.
  * *Resultado:* Se introduce **1 burbuja (`-`)** en el ciclo 4 y realiza `ID` en el ciclo 5.
* **(4) `lw s0, 0(t0)`:** Comienza en el ciclo 5 (`IF`) y decodifica en el 6 (`ID`).
  * *Dependencia:* Necesita **`t0`**, que está siendo calculado por el `addi` de la instrucción (3).
  * *Regla aplicada:* Al ser una instrucción ALU, el dato sale de la etapa `E` en el ciclo 6, justo a tiempo para la etapa `E` de la instrucción (4) en el ciclo 7.
  * *Resultado:* **0 burbujas**. Se registra un **bypass de `t0` desde `EX` hacia la instrucción (4)**.
* **(5) `add a2, a1, s0`:** Comienza en el ciclo 6 (`IF`) y decodifica en el 7 (`ID`).
  * *Comprobación vertical (Ciclo 7):* La instrucción (2) está en **`W`** (escribiendo `a1`) y la instrucción (5) está en **`ID`** (leyendo `a1`). Como la lectura y escritura ocurren en mitades de ciclo distintas, lee el valor actualizado directamente del banco de registros. Se anota para el apartado **(c): `a1` en el ciclo 7**.
  * *Dependencia:* Necesita **`s0`**, cargado por el `lw` de la instrucción (4).
  * *Resultado:* Se introduce **1 burbuja (`-`)** en el ciclo 8 y ejecuta `E` en el ciclo 9. Se registra un **bypass de `s0` desde `MEM` hacia la instrucción (5)**.
* **(6) `addi t0, t0, 4`:** Comienza en el ciclo 7 (`IF`). Por el efecto dominó de la parada de (5), introduce **1 burbuja (`-`)** en el ciclo 8 y realiza `ID` en el ciclo 9.
* **(7) `blt t0, t1, ini`:** Comienza en el ciclo 9 (`IF`) y decodifica en el 10 (`ID`).
  * *Dependencia:* Necesita **`t0`**, calculado por el `addi` de la instrucción (6) en el ciclo 10 (`E`).
  * *Resultado:* **0 burbujas**. Se registra un **bypass de `t0` desde `EX` hacia la instrucción (7)**.

---

### Paso 4: Solución Final (Formato de Examen)

**b. Registros adelantados por caminos de bypass: 4 registros**
* El registro `s0` es adelantado en la instrucción (2) *(desde `MEM`)*.
* El registro `t0` es adelantado en la instrucción (4) *(desde `EX`)*.
* El registro `s0` es adelantado en la instrucción (5) *(desde `MEM`)*.
* El registro `t0` es adelantado en la instrucción (7) *(desde `EX`)*.

**c. Registros escritos y leídos en el mismo ciclo de reloj: 1 registro**
* El registro `a1` es escrito y leído en el ciclo 7.

## Tema 3: Segmentación de Unidades Funcionales (Cauces No Lineales y Multifuncionales)

---

### 1. Conceptos Fundamentales

En un cauce **no lineal** (o con realimentación), una misma operación puede volver a utilizar una etapa física ($S_i$) varias veces a lo largo de su ejecución. Esto provoca que dos operaciones distintas lanzadas en ciclos cercanos puedan intentar usar la misma etapa al mismo tiempo (**colisión**).

Para evitar colisiones, se utilizan los siguientes elementos:

| Elemento | Definición |
| :--- | :--- |
| **Tabla de reservas** | Matriz donde las filas son las etapas ($S_1, S_2, \dots$) y las columnas son los ciclos de reloj ($t, t+1, t+2, \dots$). Se marca con una **X** (o la letra de la operación `A`/`B`) el ciclo en que se ocupa cada etapa. |
| **Latencia** | Número de ciclos de reloj que pasan entre el inicio de una operación y el inicio de la siguiente. |
| **Latencia prohibida ($F$)** | Distancia en ciclos entre dos **X** situadas en la **misma fila** (misma etapa). Si lanzas una nueva operación tras esa cantidad de ciclos, habrá colisión. |
| **Latencia permitida ($p$)** | Cualquier número de ciclos mayor o igual que 1 que **no** esté en el conjunto $F$. |
| **Vector de colisiones inicial ($C$)** | Secuencia binaria de longitud igual a la mayor latencia prohibida. La posición $i$ (contando de **derecha a izquierda**) vale **1** si $i$ es una latencia prohibida ($i \in F$), y **0** si es permitida. |
| **Diagrama de estados** | Grafo donde cada nodo es un vector de colisiones y cada flecha representa lanzar una nueva operación con una latencia permitida $k$. |
| **Mínima Latencia Media (MLM)** | El menor promedio de ciclos por operación que se puede lograr repitiendo un ciclo cerrado de flechas en el diagrama de estados. |

---

### 2. Guía Paso a Paso: Cauce Unifuncional No Lineal

Para resolver cualquier ejercicio de una sola operación (como los **Ejercicios 1 y 2**), sigue siempre estos 5 pasos en orden:

#### Paso 1: Construir la Tabla de Reservas
* Coloca la secuencia de etapas en diagonal, una en cada columna ($t, t+1, t+2, \dots$).
* Ejemplo para la secuencia del Ejercicio 1: $S_1, S_5, S_1, S_4, S_3, S_2, S_1, S_4$.

| Etapa | t | t+1 | t+2 | t+3 | t+4 | t+5 | t+6 | t+7 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$S_1$** | X | | X | | | | X | |
| **$S_2$** | | | | | | X | | |
| **$S_3$** | | | | | X | | | |
| **$S_4$** | | | | X | | | | X |
| **$S_5$** | | X | | | | | | |

#### Paso 2: Obtener las Latencias Prohibidas ($F$) y Permitidas ($p$)
* Mira cada fila por separado y resta las posiciones de las **X** (todas las parejas posibles).
  * Fila $S_1$ (columnas 0, 2, 6): $2-0 = 2$, $6-2 = 4$, $6-0 = 6$.
  * Fila $S_4$ (columnas 3, 7): $7-3 = 4$.
  * Resto de filas: solo tienen una X (no generan prohibiciones).
* **Conjunto prohibido:** $F = \{2, 4, 6\}$.
* **Conjunto permitido:** $p = \{1, 3, 5, 7+\}$ (cualquier número mayor que 6 siempre está permitido).

#### Paso 3: Construir el Vector de Colisiones Inicial ($C$)
* La longitud del vector es el número más grande de $F$ (en este caso, **6 bits**).
* Se numera de **derecha a izquierda**: bit 6, bit 5, bit 4, bit 3, bit 2, bit 1.
* Se pone un **1** en las posiciones de $F$ (`2, 4, 6`) y un **0** en el resto (`1, 3, 5`).
* **Resultado:** $C = (101010)$.

#### Paso 4: Construir el Diagrama de Estados
Desde cada estado actual (vector $V$), para calcular a qué nuevo estado vas al lanzar una nueva operación con latencia permitida $k$ (es decir, donde el bit $k$ valga **0**):

$$\text{Nuevo Estado} = \text{Desplazar } V \text{ a la derecha } k \text{ posiciones (rellenando con 0 por la izquierda)} \;\mathbf{OR}\; C$$

* **Regla rápida para no fallar:**
  * Desplazar a la derecha $k$ posiciones significa borrar los $k$ bits de la derecha y añadir $k$ ceros por la izquierda.
  * Hacer un **OR** bit a bit con $C$: si al menos uno de los dos bits es `1`, el resultado es `1`.
  * Si la latencia es $k \ge 7$ (`7+`), el desplazamiento borra todo el vector y el OR con $C$ siempre te devuelve al estado inicial **E1** ($C$).

**Aplicación al Ejercicio 1 ($C = 101010$, $E_1 = 101010$):**

![alt text](../images/ap1.png)

* **Desde $E_1$ (`101010`):** los bits en `0` son **1, 3, 5** (y **7+**).
  * Con $k = 1$: `010101` OR `101010` = **`111111`** ($E_2$).
  * Con $k = 3$: `000101` OR `101010` = **`101111`** ($E_3$).
  * Con $k = 5$: `000001` OR `101010` = **`101011`** ($E_4$).
  * Con $k = 7+$: vuelve a **`101010`** ($E_1$).
* **Desde $E_2$ (`111111`):** todos los bits son `1`. Solo sale flecha con **`7+`** hacia **$E_1$**.
* **Desde $E_3$ (`101111`):** el único bit en `0` es **5** (y **7+**).
  * Con $k = 5$: `000001` OR `101010` = **`101011`** ($E_4$).
  * Con $k = 7+$: vuelve a **$E_1$**.
* **Desde $E_4$ (`101011`):** los bits en `0` son **3, 5** (y **7+**).
  * Con $k = 3$: `000101` OR `101010` = **`101111`** ($E_3$).
  * Con $k = 5$: `000001` OR `101010` = **`101011`** ($E_4$, bucle).
  * Con $k = 7+$: vuelve a **$E_1$**.

#### Paso 5: Calcular la Mínima Latencia Media (MLM)
Busca todos los **ciclos simples** (caminos cerrados que empiezan y acaban en el mismo estado sin repetir nodos) y calcula la media:

$$\text{LM del ciclo} = \frac{\text{Suma de las latencias de las flechas del ciclo}}{\text{Número de flechas del ciclo}}$$

En el Ejercicio 1:
* Ciclo $E_1 \xrightarrow{1} E_2 \xrightarrow{7} E_1$: $(1 + 7) / 2 = \mathbf{4}$
* Ciclo $E_3 \xrightarrow{5} E_4 \xrightarrow{3} E_3$: $(5 + 3) / 2 = \mathbf{4}$
* Ciclo $E_4 \xrightarrow{5} E_4$: $5 / 1 = 5$
* Ciclo $E_1 \xrightarrow{7} E_1$: $7 / 1 = 7$
* **Mínima Latencia Media:** $MLM = \mathbf{4}$.

---

### 3. Guía Paso a Paso: Cauce Multifuncional (Dos operaciones A y B)

Cuando hay dos operaciones (`A` y `B`, como en los **Ejercicios 3 y 4**), el método es idéntico, pero ahora hay **4 conjuntos de latencias prohibidas** y **2 matrices de colisiones**.

#### Significado de los 4 conjuntos prohibidos
* **$F_{AA}$:** Colisión al lanzar **A** y después otra **A** (restar posiciones `A` - `A` en la misma fila).
* **$F_{AB}$:** Colisión al lanzar **A** y después **B** (restar posiciones `A` - `B`, **siempre que A esté antes que B**).
* **$F_{BA}$:** Colisión al lanzar **B** y después **A** (restar posiciones `B` - `A`, **siempre que B esté antes que A**).
* **$F_{BB}$:** Colisión al lanzar **B** y después otra **B** (restar posiciones `B` - `B` en la misma fila).

> **Regla fundamental para no confundir $F_{AB}$ y $F_{BA}$:** Si en una fila tienes una `A` en $t+1$ y una `B` en $t+3$, la `A` ocurre antes que la `B`, así que es $3-1 = 2$ para el conjunto **$F_{AB}$**.

#### Construcción de las Matrices de Colisiones ($M_A$ y $M_B$)
* **$M_A$** (vector de colisiones al iniciar una operación **A**):
  * Fila superior (**A**): bits de $F_{AA}$.
  * Fila inferior (**B**): bits de $F_{BA}$ (porque A ya se inició, y queremos saber cuándo *no* puede entrar B después de A).
* **$M_B$** (vector de colisiones al iniciar una operación **B**):
  * Fila superior (**A**): bits de $F_{AB}$ (cuándo *no* puede entrar A después de B).
  * Fila inferior (**B**): bits de $F_{BB}$.
  
$M_A = \begin{bmatrix} F_{AA} \\ F_{BA} \end{bmatrix}$ y $M_B = \begin{bmatrix} F_{AB} \\ F_{BB} \end{bmatrix}$

#### Ejemplo Resuelto: Ejercicio 4
Secuencias:
* $A: S_1, S_3, S_2, S_3, S_1, S_4$
* $B: S_1, S_4, S_1, S_2, S_3, S_4$

**1. Tabla de reservas:**

| Etapa | t | t+1 | t+2 | t+3 | t+4 | t+5 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **$S_1$** | AB | | B | | A | |
| **$S_2$** | | | A | B | | |
| **$S_3$** | | A | | A | B | |
| **$S_4$** | | B | | | | AB |

**2. Conjuntos de latencias prohibidas:**
* $F_{AA} = \{2, 4\}$
* $F_{AB} = \{1, 2, 3\}$
* $F_{BA} = \{2, 4\}$
* $F_{BB} = \{2, 4\}$

**3. Matrices de colisiones (4 bits, de derecha a izquierda `4 3 2 1`):**
* $M_A = \begin{bmatrix} 1010 \\ 1010 \end{bmatrix}$ (fila A: `2, 4`; fila B: `2, 4`)
* $M_B = \begin{bmatrix} 0111 \\ 1010 \end{bmatrix}$ (fila A: `1, 2, 3`; fila B: `2, 4`)

**4. Transiciones en el diagrama de estados:**


![alt text](../images/ap2.png)

Para cada estado (que tiene una fila `A` y una fila `B`):
* Si lanzas una operación **A** con latencia $k$, compruebas que el bit $k$ de la **fila A** sea `0`. Luego desplazas **ambas filas** $k$ posiciones a la derecha y haces **OR** con la matriz **$M_A$**.
* Si lanzas una operación **B** con latencia $k$, compruebas que el bit $k$ de la **fila B** sea `0`. Luego desplazas **ambas filas** $k$ posiciones a la derecha y haces **OR** con la matriz **$M_B$**.

**5. Mejor latencia media para la secuencia `ABABABABABA`:**
Se busca un ciclo que alterne una flecha **A** y una flecha **B**:
* Desde $E_1$ (`A:1010, B:1010`) lanzando **B1**: vas a $E_5$ (`A:0111, B:1111`).
* Desde $E_5$ (`A:0111, B:1111`) lanzando **A4**: vuelves a $E_1$ (`A:1010, B:1010`).
* **Latencia media del ciclo:** $(1 + 4) / 2 = \mathbf{2.5}$ ciclos por operación.

## Tema 4: Procesadores Superescalares (Emisión Desordenada y Retirada Ordenada)

---

### 1. Qué es un procesador superescalar (en una frase)

Un procesador **superescalar** es capaz de capturar, descodificar, emitir, ejecutar y retirar **varias instrucciones por ciclo** (en estos ejercicios, **2 por ciclo**). Además, puede ejecutar las instrucciones **fuera de orden** si una ya tiene sus datos listos y otra está esperando, pero siempre las **retira en orden** (WB) utilizando un **Buffer de Reorden (ROB)**.

---

### 2. Las 5 Etapas y sus Reglas de Oro

Para rellenar la tabla correctamente, tienes que seguir el ancho de banda y la latencia que te dé el enunciado. En el ejemplo principal:

* **Ancho de banda:** **IF (2)** | **ID (2)** | **ISS (2)** | **ROB (2)** | **WB (2)** (máximo 2 instrucciones en cada etapa por ciclo).
* **Unidades Funcionales (UF) y latencia:**
  * 1 Load Int (1 ciclo)
  * 1 Load Float (1 ciclo)
  * 1 Store Float (1 ciclo)
  * 2 ALU Int (1 ciclo)
  * 2 Mult Float (3 ciclos)

#### Qué significa cada columna de la tabla

| Columna | Regla exacta para rellenarla |
| :--- | :--- |
| **IF** | Ciclo en el que se captura la instrucción. Como el ancho es 2, se capturan de 2 en 2 (`1, 1, 2, 2, 3, 3...`). |
| **ID/ISS** | Ciclo en el que se descodifica. Es **1 ciclo más que IF** (`2, 2, 3, 3, 4, 4...`). *(La etapa ISS no hace falta ponerla porque siempre es 1 ciclo menos que EX).* |
| **EX** | Ciclo en el que se ejecuta. Empieza **lo antes posible**, siempre que: **(1)** ya haya pasado por ID, **(2)** tenga sus operandos listos (no dependa de un dato aún no calculado) y **(3)** haya una Unidad Funcional libre. Si dura 3 ciclos, se escribe como rango (`6-8`). |
| **ROB** | Es **1 ciclo después de terminar EX**. **Ojo:** Ni las instrucciones de almacenamiento (`fsw`, `sw`) ni los saltos (`bne`, `beq`, `blt`) escriben en el ROB (se deja en blanco). |
| **WB** | Ciclo en el que se retira la instrucción y se escribe el resultado **en estricto orden**. Máximo **2 instrucciones por ciclo** (según el ancho de WB). Nunca puede ser anterior a ROB (ni anterior a EX+1 en `fsw`/`bne`). |

---

### 3. Reglas de oro para no equivocarse nunca

1. **Los riesgos falsos (WAR y WAW) no frenan:**
   En estos procesadores se asume renombramiento de registros / ROB. Por ejemplo, aunque haya dos `fmul f2, ...` seguidos que escriben en el mismo registro `f2`, **no se bloquean entre sí**; si hay 2 multiplicadores libres, se ejecutan a la vez en el mismo ciclo.
2. **Las dependencias reales (RAW) sí esperan:**
   Si una instrucción necesita leer un registro que escribe otra instrucción anterior, su `EX` no puede empezar hasta que la anterior haya terminado su `EX`.
   * *Ejemplo:* Si `lw x3, n` hace `EX` en el ciclo **3**, `addi x4, x3, 2` no puede hacer `EX` en el 3; empieza en el **4**.
3. **Límite de Unidades Funcionales (UF):**
   Si solo hay **1 Load Float** de 1 ciclo, no pueden hacer `EX` dos `flw` en el mismo ciclo. La primera entra en el **4** y la segunda en el **5**.
   Si solo hay **1 Mult Float** de 3 ciclos (como en la *Variación 1*), la segunda `fmul` tiene que esperar a que la primera termine (`6-8`), así que entra en **`9-11`**.
4. **La retirada (WB) es sagrada (en orden):**
   Aunque una instrucción de abajo termine antes en `EX` y `ROB` (ejecución fuera de orden), en la columna **WB** no puede adelantar a la de arriba.
   * *Ejemplo:* Si la instrucción 7 (`fmul`) termina en `ROB = 9` y hace `WB = 11`, la instrucción 8 (`addi`) —aunque terminara en `ROB = 8`— tiene que esperar obligatoriamente al ciclo **11** (o después) para hacer su `WB`.
5. **Tope de 2 por ciclo en WB:**
   Si hay 3 instrucciones listas para retirarse en el ciclo 10, solo entran las 2 primeras; la tercera pasa al ciclo 11.

---

### 4. Ejercicio Resuelto Paso a Paso (Ejemplo Principal)

| Instrucción | IF | ID/ISS | EX | ROB | WB | Explicación clave |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `(1) lw x3, n` | 1 | 2 | 3 | 4 | 5 | Primera instrucción; avanza sin bloqueos. |
| `(2) addi x4, x3, 2` | 1 | 2 | 4 | 5 | 6 | Depende de `x3` (sale de EX en 3) -> EX en 4. |
| `(3) flw f1, 0(x3)` | 2 | 3 | 4 | 5 | 6 | Depende de `x3` -> EX en 4. Usa Load Float. |
| `(4) flw f0, y(x2)` | 2 | 3 | 5 | 6 | 7 | No depende de nada, pero la única Load Float está ocupada en el ciclo 4 -> EX en 5. |
| `(5) fmul f2, f0, f1` | 3 | 4 | 6-8 | 9 | 10 | Depende de `f0` (sale en 5) -> EX en 6-8 (3 ciclos). |
| `(6) fsw f2, 0(x2)` | 3 | 4 | 9 | *(vacío)* | 10 | Depende de `f2` (sale en 8) -> EX en 9. No escribe en ROB. |
| `(7) fmul f2, f0, f5` | 4 | 5 | 6-8 | 9 | 11 | Hay 2 Mult Float libres y `f0` sale en 5 -> EX en 6-8 a la vez que la (5). En WB espera al 11 porque en el 10 ya se retiraron 2 instrucciones (5 y 6). |
| `(8) addi x2, x2, 4` | 4 | 5 | 7 | 8 | 11 | Fuera de orden: lista en EX=7, ROB=8, pero en WB espera al 11 para no adelantar a la (7). |
| `(9) fsw f2, 0(x2)` | 5 | 6 | 10 | *(vacío)* | 12 | Depende de `f2` (sale en 8) y usa la Store Float (ocupada en el 9 por la (6)) -> EX en 10. En WB pasa al 12 porque el 11 ya tiene 2 retiradas (7 y 8). |
| `(10) sub x5, x4, x2` | 5 | 6 | 8 | 10 | 12 | Depende de `x2` (sale en 7) -> EX en 8. ROB en 10 (en el 9 ya se escribieron 2 en el ROB: la 5 y la 7). |
| `(11) bne x2, x0, init` | 6 | 7 | 8 | *(vacío)* | 13 | Depende de `x2` (sale en 7) -> EX en 8. No escribe en ROB. WB en 13 porque el 12 ya tiene 2 retiradas (9 y 10). |

## Tema 6: Memoria Caché

---

### 1. Tamaño de la Caché, Bloques y Asociatividad

Las relaciones fundamentales entre la capacidad total de la caché ($T$), el tamaño del bloque ($B$) y el número de bloques ($N$) son:

| Incógnita | Fórmula |
| :--- | :--- |
| Número de bloques ($N$) | $N = T / B$ |
| Tamaño total de la caché ($T$) | $T = N \times B$ |
| Tamaño del bloque ($B$) | $B = T / N$ |

#### Tipos de correspondencia (según el número de planos o *ways*, $C$)
* **Correspondencia directa:** $N$ bloques totales (1 plano de $N$ bloques).
* **Completamente asociativa:** 1 conjunto con $N$ planos (o $N$ planos de 1 bloque).
* **Asociativa por conjuntos de $C$ planos:** $N / C$ conjuntos (bloques por plano) con $C$ planos cada uno.

> **Truco para calcular rápido:** Como casi todos los datos son potencias de 2, es más sencillo pasar los tamaños a base 2 y operar restando o sumando exponentes (por ejemplo: $1\text{ KB} = 2^{10}$, $16\text{ KB} = 2^{14}$, $32\text{ KB} = 2^{15}$, $64\text{ B} = 2^6$, $1\text{ MB} = 2^{20}$).

---

### 2. Descomposición de Direcciones de Memoria

Toda dirección de memoria se divide de **derecha a izquierda** (de los bits de menor peso a los de mayor peso) en cuatro campos:

`| Marca (Etiqueta) | Bloque / Conjunto | Palabra | Byte |`

#### Fórmulas para calcular los bits de cada campo

| Campo | Variable | Cálculo |
| :--- | :---: | :--- |
| **Byte dentro de la palabra** | $b_b$ | $\log_2(W / 8)$, donde $W$ es el tamaño de palabra en bits (ej. si $W = 32\text{ bits} = 4\text{ bytes} \rightarrow b_b = 2\text{ bits}$; si $W = 64\text{ bits} = 8\text{ bytes} \rightarrow b_b = 3\text{ bits}$). |
| **Palabra dentro del bloque** | $b_w$ | $\log_2(N_w)$, donde $N_w = B / (W/8)$ es el número de palabras por bloque. |
| **Bloque (o conjunto)** | $b_l$ | $\log_2(N)$ en correspondencia directa, o $\log_2(N / C)$ en asociativa por conjuntos de $C$ planos. |
| **Marca (Etiqueta)** | $b_m$ | Bits totales de la dirección menos la suma de los anteriores: $\text{Bits totales} - (b_b + b_w + b_l)$. |

#### Ejemplo práctico de descomposición (Ejercicio 1)
Procesador de **32 bits**, caché de **16 KB** ($2^{14}$), palabras de **32 bits** (4 bytes) y bloques de **32 bytes** ($2^5$).
1. **Número total de bloques:** $N = 2^{14} / 2^5 = 2^9 = 512$ bloques.
2. **Correspondencia directa:**
   * Byte ($b_b$): $\log_2(4) = 2\text{ bits}$.
   * Palabra ($b_w$): $32 / 4 = 8$ palabras/bloque $\rightarrow \log_2(8) = 3\text{ bits}$.
   * Bloque ($b_l$): $\log_2(512) = 9\text{ bits}$.
   * Marca: $32 - (2 + 3 + 9) = 18\text{ bits}$.
3. **Asociativa por conjuntos de 4 planos ($C = 4$):**
   * Byte ($b_b$) y Palabra ($b_w$) no cambian: $2$ y $3\text{ bits}$.
   * Bloque/Conjunto ($b_l$): $512 / 4 = 128$ bloques/plano $\rightarrow \log_2(128) = 7\text{ bits}$.
   * Marca: $32 - (2 + 3 + 7) = 20\text{ bits}$.

---

### 3. Obtención de Marca, Bloque, Palabra y Byte desde una Dirección Hexadecimal

Cuando el enunciado da una dirección concreta en hexadecimal (como en los **Ejercicios 4 y 5**):

1. Calcula cuántos bits ocupan en total los campos de **Byte + Palabra + Bloque**.
2. Convierte los últimos dígitos hexadecimales necesarios a **binario** (cada dígito hexadecimal son **4 bits**).
3. Agrupa los bits de **derecha a izquierda** según el tamaño de cada campo ($b_b$, $b_w$, $b_l$).
4. Pasa cada grupo a decimal si te lo piden. Los bits que sobren a la izquierda forman la **Marca**.

#### Ejemplo resuelto (Ejercicio 4)
Configuración: 16 KB, 4 planos, $b_b = 2$, $b_w = 3$, $b_l = 7$. Total de bits de índice y desplazamiento: $2 + 3 + 7 = 12\text{ bits}$ (los **3 últimos dígitos hexadecimales**).

| Dirección | Separación en Hex / Binario (`Marca` \| `Bloque (7b)` \| `Palabra (3b)` \| `Byte (2b)`) | Resultado |
| :--- | :--- | :--- |
| `0x10000322` | `0x10000` \| `0011001` \| `000` \| `10` | Marca: `0x10000`, Bloque: `25`, Palabra: `0`, Byte: `2` |
| `0x11000325` | `0x11000` \| `0011001` \| `001` \| `01` | Marca: `0x11000`, Bloque: `25`, Palabra: `1`, Byte: `1` |
| `0x11000F96` | `0x11000` \| `1111100` \| `101` \| `10` | Marca: `0x11000`, Bloque: `124`, Palabra: `5`, Byte: `2` |

---

### 4. Rendimiento de la Caché (Tiempo de Acceso Medio)

El tiempo de acceso medio a memoria ($T_m$) mide cuántos ciclos tarda, de media, cada acceso a memoria combinando aciertos y fallos:

$$T_m = (R_a \times T_a) + (R_f \times T_f)$$

#### Variables y relación
* **$T_a$:** Tiempo de acceso en caso de acierto (latencia de la caché).
* **$T_f$:** Tiempo de acceso en caso de fallo (latencia de la memoria RAM).
* **$R_a$:** Ratio de aciertos en tanto por uno (ej. $95\% = 0.95$).
* **$R_f$:** Ratio de fallos en tanto por uno. Siempre se cumple que $R_f = 1 - R_a$ (y $R_a = 1 - R_f$).

#### Ejemplos resueltos (Ejercicio 6)
1. $T_a = 1$, $T_f = 100$, $R_a = 0.95$, $R_f = 0.05$:
   $$T_m = (1 \times 0.95) + (100 \times 0.05) = 0.95 + 5 = \mathbf{5.95\text{ ciclos/acceso}}$$
2. $T_a = 1$, $T_f = 90$, $R_a = 0.85$, $R_f = 0.15$:
   $$T_m = (1 \times 0.85) + (90 \times 0.15) = 0.85 + 13.5 = \mathbf{14.35\text{ ciclos/acceso}}$$
3. $T_a = 1$, $T_f = 110$, $R_a = 0.99$, $R_f = 0.01$:
   $$T_m = (1 \times 0.99) + (110 \times 0.01) = 0.99 + 1.1 = \mathbf{2.09\text{ ciclos/acceso}}$$