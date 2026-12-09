# Tema 6 - Memoria Caché: Apuntes, Trucos y Ejercicios Resueltos

## Trucos y conceptos clave antes de empezar

Para no perder tiempo haciendo divisiones largas ni logaritmos en el examen, ten siempre a mano las potencias de 2 y sigue estas reglas:

* **Tabla básica de potencias de 2:**
  * 2^10 = 1 KB (1.024 bytes)
  * 2^20 = 1 MB (1.048.576 bytes)
  * 2^30 = 1 GB
  * Ejemplos rápidos: 16 KB = 2^4 * 2^10 = 2^14 B | 32 KB = 2^5 * 2^10 = 2^15 B | 64 B = 2^6 B.

* **Truco 1: Divide restando exponentes.**
  En vez de dividir 32768 / 64, pásalo a base 2 y resta los exponentes:
  32 KB / 64 B = 2^15 / 2^6 = 2^(15 - 6) = 2^9 = 512 bloques.

* **Truco 2: La dirección de memoria se calcula de DERECHA a IZQUIERDA.**
  Cualquier dirección física se divide en 4 partes:
  `[ MARCA (Tag) | BLOQUE / CONJUNTO | PALABRA | BYTE ]`
  * Empieza sacando siempre los bits desde el campo más pequeño (derecha) hacia el más grande (izquierda). La **Marca** no tiene fórmula propia: simplemente son los bits que sobran al final.

* **Truco 3: ¿Qué cambia según el tipo de caché?**
  * Los bits de **Byte** y de **Palabra** **NUNCA cambian** aunque cambie la asociatividad (solo dependen del tamaño de palabra y del tamaño de bloque).
  * Si la caché es **asociativa por conjuntos de C planos (ways)**, los bloques se reparten en grupos. Divides el total de bloques entre C (o restas el exponente de C), por lo que **bajan los bits de bloque y suben exactamente esos mismos bits en la Marca**.

* **Truco 4: Pasar de Hexadecimal a Binario rápido.**
  Cada dígito hexadecimal son **4 bits exactos**. Si necesitas los 12 bits de menor peso de una dirección, coge directamente los **3 últimos dígitos hexadecimales** (3 * 4 = 12 bits). Si necesitas 14 bits, coge los **3 últimos dígitos hexadecimales + los 2 bits de la derecha del 4º dígito**.

---

## Bloque 1: Tamaño y descomposición de direcciones

### Ejercicio 1: Caché de 16 KB (Direcciones de 32 bits)

**Datos del problema:**
* Espacio de direcciones = 32 bits (todas las direcciones de memoria tienen 32 bits).
* Tamaño total de caché (T) = 16 KB = 2^4 * 2^10 = 2^14 bytes.
* Tamaño de palabra (W) = 32 bits = 4 bytes (1 byte = 8 bits).
* Tamaño de bloque (B) = 32 bytes = 2^5 bytes.

**1. ¿Cuántos bloques caben en la caché?**
Dividimos el tamaño total de la caché entre lo que ocupa cada bloque:
* N = T / B = 2^14 / 2^5 = 2^(14 - 5) = 2^9 = **512 bloques**

**2. Descomposición de dirección en Correspondencia Directa**
En correspondencia directa hay 1 solo plano (cada bloque de memoria principal tiene un único sitio fijo donde ir):
* **Bits de Byte:** Como la memoria se direcciona a nivel de byte, necesitamos saber qué byte concreto queremos dentro de una palabra de 4 bytes -> 4 bytes = 2^2 -> **2 bits**.
* **Bits de Palabra:** ¿Cuántas palabras caben en un bloque de 32 bytes? Dividimos tamaño de bloque entre tamaño de palabra: 32 / 4 = 8 palabras -> 8 = 2^3 -> **3 bits**.
* **Bits de Bloque:** Tenemos 512 bloques distintos en la caché -> 512 = 2^9 -> **9 bits**.
* **Bits de Marca:** Restamos los bits ya usados al total de la dirección (32 bits) -> 32 - (9 + 3 + 2) = 32 - 14 = **18 bits**.
* *Esquema final:* `[ Marca: 18 bits | Bloque: 9 bits | Palabra: 3 bits | Byte: 2 bits ]`

**3. Descomposición en Asociativa por Conjuntos (4 planos)**
Ahora agrupamos los bloques de 4 en 4 (4 planos).
* **Bits de Byte:** Siguen siendo **2 bits** (la palabra sigue siendo de 4 bytes).
* **Bits de Palabra:** Siguen siendo **3 bits** (el bloque sigue teniendo 8 palabras).
* **Bits de Conjunto:** Dividimos los 512 bloques entre los 4 planos (4 = 2^2) -> 512 / 4 = 2^9 / 2^2 = 2^7 = 128 conjuntos (bloques por plano) -> **7 bits**.
* **Bits de Marca:** Como hemos perdido 2 bits en el campo de bloque, esos 2 bits pasan a la marca -> 32 - (7 + 3 + 2) = 32 - 12 = **20 bits**.
* *Esquema final:* `[ Marca: 20 bits | Conjunto: 7 bits | Palabra: 3 bits | Byte: 2 bits ]`

---

### Ejercicio 2: Caché de 32 KB (Direcciones de 32 bits)

**Datos del problema:**
* Direcciones = 32 bits | Caché (T) = 32 KB = 2^15 B | Palabra (W) = 32 bits = 4 B | Bloque (B) = 64 B = 2^6 B.

**1. ¿Cuántos bloques caben en la caché?**
* N = 2^15 / 2^6 = 2^(15 - 6) = 2^9 = **512 bloques**
*(Tiene el doble de capacidad que el Ejercicio 1, pero como los bloques también son el doble de grandes, el número total de bloques sigue siendo 512).*

**2. Descomposición en Correspondencia Directa**
* **Byte:** Palabra de 4 bytes = 2^2 -> **2 bits**.
* **Palabra:** Cada bloque mide 64 bytes, así que caben 64 / 4 = 16 palabras = 2^4 -> **4 bits**.
* **Bloque:** 512 bloques = 2^9 -> **9 bits**.
* **Marca:** 32 - (9 + 4 + 2) = 32 - 15 = **17 bits**.

**3. Descomposición en Asociativa por Conjuntos (4 planos)**
* **Byte:** **2 bits** | **Palabra:** **4 bits** (no cambian).
* **Conjunto:** 512 / 4 = 128 conjuntos = 2^7 -> **7 bits**.
* **Marca:** 32 - (7 + 4 + 2) = **19 bits**.

**4. Descomposición en Asociativa por Conjuntos (8 planos)**
* **Byte:** **2 bits** | **Palabra:** **4 bits** (no cambian).
* **Conjunto:** Dividimos entre 8 planos (8 = 2^3) -> 512 / 8 = 2^9 / 2^3 = 2^6 = 64 conjuntos -> **6 bits**.
* **Marca:** 32 - (6 + 4 + 2) = **20 bits**.

| Configuración (Ej. 2) | Marca | Bloque / Conjunto | Palabra | Byte | Total |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Directa (1 plano) | 17 bits | 9 bits | 4 bits | 2 bits | 32 bits |
| Asociativa 4 planos | 19 bits | 7 bits | 4 bits | 2 bits | 32 bits |
| Asociativa 8 planos | 20 bits | 6 bits | 4 bits | 2 bits | 32 bits |

---

### Ejercicio 3: Caché de 1 MB (Arquitectura de 64 bits)

**Datos del problema:**
* Direcciones = 64 bits | Caché (T) = 1 MB = 2^20 B | Palabra (W) = 64 bits = 8 B | Bloque (B) = 64 B = 2^6 B.

**1. ¿Cuántos bloques caben en la caché?**
* N = T / B = 2^20 / 2^6 = 2^(20 - 6) = 2^14 = **16.384 bloques**

**2. Descomposición en Correspondencia Directa**
* **Byte:** Ahora las palabras son de 64 bits (64 / 8 = 8 bytes por palabra) -> 8 bytes = 2^3 -> **3 bits**.
* **Palabra:** Cada bloque de 64 bytes contiene 64 / 8 = 8 palabras -> 8 = 2^3 -> **3 bits**.
* **Bloque:** Tenemos 2^14 bloques -> **14 bits**.
* **Marca:** Restamos al tamaño total de dirección (64 bits) -> 64 - (14 + 3 + 3) = 64 - 20 = **44 bits**.

**3. Descomposición en Asociativa por Conjuntos (4 planos)**
* **Byte:** **3 bits** | **Palabra:** **3 bits**.
* **Conjunto:** 2^14 / 4 = 2^14 / 2^2 = 2^12 = 4.096 conjuntos -> **12 bits**.
* **Marca:** 64 - (12 + 3 + 3) = **46 bits**.

**4. Descomposición en Asociativa por Conjuntos (8 planos)**
* **Byte:** **3 bits** | **Palabra:** **3 bits**.
* **Conjunto:** 2^14 / 8 = 2^14 / 2^3 = 2^11 = 2.048 conjuntos -> **11 bits**.
* **Marca:** 64 - (11 + 3 + 3) = **47 bits**.

---

## Bloque 2: Desglose de direcciones reales en hexadecimal

**Pasos para resolverlos sin fallar:**
1. Mira el esquema de bits de tu caché.
2. Suma cuántos bits ocupan juntos **Bloque + Palabra + Byte**. Esos son los bits de la derecha que tienes que pasar a binario.
3. Traduce los dígitos hexadecimales necesarios a grupos de 4 bits (`0=0000`, `1=0001`, `2=0010`, `3=0011`, `5=0101`, `6=0110`, `9=1001`, `F=1111`).
4. Corta la cadena binaria de derecha a izquierda según el tamaño de cada campo y pasa cada trozo a decimal.

### Ejercicio 4: Desglose en Caché Asociativa de 4 Planos (Configuración Ej. 1)

* **Esquema de bits (del Ej. 1.3):** `[ Marca: 20 bits | Conjunto: 7 bits | Palabra: 3 bits | Byte: 2 bits ]`
* **Truco de corte:** Los campos de la derecha suman 7 + 3 + 2 = **12 bits**. Como cada dígito hexadecimal son 4 bits, **los 3 últimos dígitos hexadecimales** forman exactamente Conjunto + Palabra + Byte, y **los 5 primeros dígitos hexadecimales** (5 * 4 = 20 bits) son directamente la **Marca** sin tener que convertirlos.

**1. Dirección `0x10000322`**
* **Marca (20 bits izq.):** `0x10000`
* **Parte derecha (`322` en hex -> 12 bits):**
  * `3` = `0011` | `2` = `0010` | `2` = `0010` -> Cadena: `001100100010`
* **Cortamos de derecha a izquierda (2 bits Byte | 3 bits Palabra | 7 bits Conjunto):**
  `0011001` | `000` | `10`
  * **Bloque / Conjunto:** `0011001` = 16 + 8 + 1 = **25**
  * **Palabra:** `000` = **0**
  * **Byte:** `10` = **2**

**2. Dirección `0x11000325`**
* **Marca (20 bits izq.):** `0x11000`
* **Parte derecha (`325` en hex -> 12 bits):**
  * `3` = `0011` | `2` = `0010` | `5` = `0101` -> Cadena: `001100100101`
* **Cortamos (7 | 3 | 2):**
  `0011001` | `001` | `01`
  * **Bloque / Conjunto:** `0011001` = **25** *(va al mismo conjunto que la anterior, pero distinta palabra y byte).*
  * **Palabra:** `001` = **1**
  * **Byte:** `01` = **1**

**3. Dirección `0x11000F96`**
* **Marca (20 bits izq.):** `0x11000`
* **Parte derecha (`F96` en hex -> 12 bits):**
  * `F` = `1111` | `9` = `1001` | `6` = `0110` -> Cadena: `111110010110`
* **Cortamos (7 | 3 | 2):**
  `1111100` | `101` | `10`
  * **Bloque / Conjunto:** `1111100` = 64 + 32 + 16 + 8 + 4 = **124**
  * **Palabra:** `101` = 4 + 1 = **5**
  * **Byte:** `10` = **2**

---

### Ejercicio 5: Desglose en Caché de Correspondencia Directa (Configuración Ej. 1)

* **Esquema de bits (del Ej. 1.2):** `[ Marca: 18 bits | Bloque: 9 bits | Palabra: 3 bits | Byte: 2 bits ]`
* **Truco de corte:** Ahora los campos de la derecha suman 9 + 3 + 2 = **14 bits**. Como 14 no es múltiplo de 4, cogemos los **4 últimos dígitos hexadecimales** (16 bits): los 2 primeros bits se quedan en la **Marca** y los otros 14 forman Bloque + Palabra + Byte.

**1. Dirección `0x10000322`**
* Los 4 primeros dígitos (`0x1000`) son 16 bits de la Marca. El 5º dígito es `0` (`0000` en binario): sus 2 primeros bits (`00`) completan los 18 bits de la Marca.
* **Marca (18 bits):** `0x1000` + `00` (binario)
* **Los 14 bits de la derecha (`0322` sin los dos primeros ceros):**
  * `00` + `0011` (`3`) + `0010` (`2`) + `0010` (`2`) -> `00001100100010`
* **Cortamos de derecha a izquierda (2 bits Byte | 3 bits Palabra | 9 bits Bloque):**
  `000011001` | `000` | `10`
  * **Bloque:** `000011001` = **25**
  * **Palabra:** `000` = **0**
  * **Byte:** `10` = **2**

**2. Dirección `0x11000325`**
* **Marca (18 bits):** `0x1100` + `00` (binario)
* **Los 14 bits de la derecha (`0325`):** `00001100100101`
* **Cortamos (9 | 3 | 2):**
  `000011001` | `001` | `01`
  * **Bloque:** `000011001` = **25**
  * **Palabra:** `001` = **1**
  * **Byte:** `01` = **1**

**3. Dirección `0x11000F96`**
* **Marca (18 bits):** `0x1100` + `00` (binario)
* **Los 14 bits de la derecha (`0F96`):** `00111110010110`
* **Cortamos (9 | 3 | 2):**
  `001111100` | `101` | `10`
  * **Bloque:** `001111100` = **124**
  * **Palabra:** `101` = **5**
  * **Byte:** `10` = **2**

---

## Bloque 3: Rendimiento y tiempo medio de acceso (Tm)

Cuando el procesador pide un dato:
* Si hay **acierto** (probabilidad Ra), tarda solo el tiempo de la caché (Ta).
* Si hay **fallo** (probabilidad Rf = 1 - Ra), tiene que ir a la RAM y tarda la penalización por fallo (Tf).
* **Fórmula:** `Tm = (Ra * Ta) + (Rf * Tf)`

*(Ojo en exámenes: comprueba siempre si te dicen que en caso de fallo se accede en paralelo o secuencialmente; en estos ejercicios el enunciado da directamente la latencia total de fallo Tf).*

### Ejercicio 6: Cálculo de latencia media en 3 escenarios

**1. Escenario 1 (95% de aciertos, RAM de 100 ciclos)**
* **Datos:** Ta = 1 ciclo | Tf = 100 ciclos | Ra = 0,95 -> Rf = 1 - 0,95 = 0,05.
* **Cálculo:** Tm = (0,95 * 1) + (0,05 * 100) = 0,95 + 5 = **5,95 ciclos/acceso**

**2. Escenario 2 (85% de aciertos, RAM de 90 ciclos)**
* **Datos:** Ta = 1 ciclo | Tf = 90 ciclos | Ra = 0,85 -> Rf = 1 - 0,85 = 0,15.
* **Cálculo:** Tm = (0,85 * 1) + (0,15 * 90) = 0,85 + 13,5 = **14,35 ciclos/acceso**

**3. Escenario 3 (99% de aciertos, RAM de 110 ciclos)**
* **Datos:** Ta = 1 ciclo | Tf = 110 ciclos | Ra = 0,99 -> Rf = 1 - 0,99 = 0,01.
* **Cálculo:** Tm = (0,99 * 1) + (0,01 * 110) = 0,99 + 1,10 = **2,09 ciclos/acceso**

> Mejorar la tasa de aciertos de la caché casi siempre impacta mucho más en el rendimiento que comprar una RAM más rápida.