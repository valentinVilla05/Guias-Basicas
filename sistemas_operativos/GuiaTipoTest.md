# GUÍA COMPLETA DE SISTEMAS OPERATIVOS
## Teoría enfocada las tipo test en el examen de enero
 
> **Cómo se ha hecho esta guía:** se ha elaborado analizando **más de 350 preguntas reales de exámenes tipo test (2015–2025)**, tanto de convocatorias ordinarias como extraordinarias.
>
> **Extensión:** es un documento **largo y denso**. No es un resumen superficial: está pensado para cubrir lo que más se repite en enero.
>
> **Recomendación:** aun así, echa un vistazo a los otros apuntes por si algo no ha quedado lo bastante claro aquí.
>
> **Desplegables:** al final de cada apartado hay un botón desplegable llamado "Preguntas trampa de examen", con las preguntas cortas más típicas y las afirmaciones que casi siempre son falsas. Al final de la guía hay otro banco de preguntas de práctica, también desplegable.
 
---
 
## Estadísticas del examen (2015–2025)
 
El test suele tener **25 a 30 preguntas** con **4 opciones**. El reparto por bloques sigue un patrón muy marcado:
 
| Bloque temático | Peso | Nº preguntas (test 25 / 30) | Prioridad |
| :--- | :---: | :---: | :---: |
| **Bloque 1: Gestión de memoria y memoria virtual** | **~43 %** | 11 / 13 | Crítica (casi medio examen) |
| **Bloque 2: Procesos, hilos y planificación de CPU** | **~32 %** | 8 / 10 | Muy alta |
| **Bloque 3: Sistemas de ficheros, E/S y discos** | **~20 %** | 5 / 6 | Alta (muy rentable) |
| **Bloque 4: Introducción y arquitectura del SO** | **~5 %** | 1 / 2 | Básica (puntos rápidos) |
 
**Tipos de pregunta:**
 
- **~45 % preguntas clonadas:** enunciados casi idénticos a convocatorias anteriores. Si las llevas estudiadas, se contestan en 10 segundos.
- **~40 % preguntas de plantilla:** ejercicios numéricos con el mismo procedimiento pero distintos datos.
- **~15 % preguntas de matiz fino:** enunciados nuevos u opciones trampa ("todas son falsas/verdaderas").
 
---
 
## Índice general
 
**PARTE I: GESTIÓN DE MEMORIA Y MEMORIA VIRTUAL (~43 %)** 
- 1.1. Funciones del gestor y asignación contigua
- 1.2. Paginación pura y tablas de páginas (multinivel e invertidas)
- 1.3. Segmentación simple y segmentación paginada
- 1.4. Memoria asociativa (TLB) y tiempo de acceso efectivo
- 1.5. Memoria virtual, reemplazo de páginas, Belady e hiperpaginación
 
**PARTE II: PROCESOS, HILOS Y PLANIFICACIÓN DE CPU (~32 %)**
- 2.1. Procesos, estados, BCP y llamadas al sistema (`fork`/`exec`)
- 2.2. Hilos (usuario vs. núcleo) y cambio de contexto vs. cambio de proceso
- 2.3. Planificadores y algoritmos de planificación de CPU
 
**PARTE III: SISTEMAS DE FICHEROS, E/S Y DISCOS (~20 %)**
- 3.1. Asignación de espacio (contigua, enlazada, FAT, indexada)
- 3.2. Sistema de ficheros UNIX: inodos, enlaces y coherencia (`unlink`)
- 3.3. Subsistemas de E/S (buffering, SPOOLing, DMA), RAID y discos
 
**PARTE IV: INTRODUCCIÓN Y ARQUITECTURA DEL SO (~5 %)**
- 4.1. Núcleo, shell, modo dual y tipos de sistemas operativos
 
**PARTE V: ANEXOS DE SUPERVIVENCIA**
- Anexo A: formulario resumen y guía de los 8 problemas tipo
- Anexo B: preguntas clonadas y "preguntas espejo"
 
---
---
 
# PARTE I: GESTIÓN DE MEMORIA Y MEMORIA VIRTUAL
 
---
 
## 1.1. Funciones del gestor de memoria y asignación contigua
 
### Idea general
 
La memoria principal (MP o RAM) es un recurso limitado que **varios procesos se disputan a la vez** (multiprogramación). El **Sistema de Gestión de Memoria (SGM)** es la parte del SO que reparte ese recurso de forma ordenada y segura.
 
```
        ┌─────────────────────────────┐
        │        MEMORIA PRINCIPAL    │
        ├─────────────────────────────┤
        │  Sistema Operativo (núcleo) │  ← protegido
        ├─────────────────────────────┤
        │  Proceso A                  │
        ├─────────────────────────────┤
        │  Proceso B                  │
        ├─────────────────────────────┤
        │  (hueco libre)              │
        ├─────────────────────────────┤
        │  Proceso C                  │
        └─────────────────────────────┘
```
 
### A. Las 4 funciones del SGM
 
| # | Función | Qué significa |
|:-:|:--|:--|
| 1 | **Control del espacio** | Saber qué zonas de la MP están libres y cuáles ocupadas. |
| 2 | **Asignación y liberación** | Dar memoria a un proceso cuando la pide y **recuperarla cuando el proceso termina**. |
| 3 | **Protección** | Impedir que un proceso lea o escriba en la memoria de otro o del SO. |
| 4 | **Traducción de direcciones** | Convertir direcciones lógicas/virtuales en físicas. |
 
> **Regla de oro:** si en el test preguntan *"¿cuál NO es función del gestor de memoria?"*, busca la opción que hable de **ficheros, disco o almacenamiento secundario**. Eso es del **sistema de ficheros**, no del SGM.
 
### B. Direcciones lógicas vs. físicas
 
| Tipo | Quién la genera / ve | Descripción |
|:--|:--|:--|
| **Dirección lógica (o virtual)** | La CPU / el programa | Es la que "ve" el proceso. Empieza normalmente en 0. |
| **Dirección física** | La memoria | Posición real en la RAM. |
 
La **MMU** (*Memory Management Unit*) es el **hardware** que convierte la lógica en física **en tiempo de ejecución**, usando estructuras (tablas) que **mantiene el SO**.
 
```
   CPU ──(dir. lógica)──▶ [ MMU ] ──(dir. física)──▶ MEMORIA
                              ▲
                              │ usa tablas preparadas por el SO
```
 
### C. ¿Cuándo se "enlazan" las direcciones? (binding)
 
| Momento | Resultado | ¿Se puede reubicar el proceso durante la ejecución? |
|:--|:--|:-:|
| **Compilación** | Código absoluto (la dirección está fijada) | No |
| **Carga** | Código reubicable (se fija al cargar) | No |
| **Ejecución** | Se traduce en cada acceso (necesita MMU) | Sí |
 
> La **memoria virtual, la paginación y la segmentación** requieren enlace **en tiempo de ejecución**.
 
### D. Registro base y registro límite (reubicación y protección más simples)
 
```
   dirección lógica (d)
          │
          ▼
     ┌─────────┐   NO   ┌──────────────────────┐
     │ d < LÍM?├──────▶│ TRAP: error direcc.  │
     └────┬────┘        └──────────────────────┘
          │ SÍ
          ▼
     d + BASE  ──▶ dirección física
```
 
- **Registro base:** dirección física donde empieza el proceso.
- **Registro límite:** tamaño del proceso.
- Si `d ≥ límite` → **excepción (trap)** al SO.
 
### E. Swapping (intercambio)
 
Consiste en **sacar un proceso entero de la RAM a disco** (área de swap) para dejar sitio a otro, y **traerlo de vuelta** después.
 
```
      RAM                       DISCO (swap)
   ┌────────┐   swap out      ┌───────────┐
   │Proc. A │ ──────────────▶│  Proc. A  │
   ├────────┤                 └───────────┘
   │Proc. B │   swap in       ┌───────────┐
   │        │ ◀──────────────│  Proc. C  │
   └────────┘                 └───────────┘
```
 
- Aumenta el grado de multiprogramación.
- Es **lento** (el coste dominante es la transferencia a disco).
 
---
 
<details>
<summary><b>Preguntas trampa: funciones y traducción de direcciones</b></summary>
 
### 1. ¿Quién realiza realmente la traducción de direcciones en tiempo de ejecución?
**Respuesta: el hardware (MMU).**
Usa las tablas de páginas o segmentos que mantiene el SO. **No** la hacen: el planificador a largo plazo, el módulo de carga, ni el gestor de memoria por software instrucción a instrucción.
 
### 2. ¿Qué servicio seguiría siendo necesario con RAM infinita?
**Respuesta: la protección de memoria.**
Con RAM infinita sobrarían la memoria virtual, el swapping y los algoritmos de reemplazo. Pero un proceso seguiría sin poder tocar la memoria de otro.
 
### 3. ¿El gestor de memoria gestiona los archivos en disco?
**Respuesta: No.** Eso es del sistema de ficheros.
 
</details>
 
---
 
### F. Asignación contigua: particiones fijas vs. dinámicas
 
En **asignación contigua**, cada proceso se carga **completo en una única zona contigua** de MP.
 
| Característica | Particiones **fijas** (estáticas) | Particiones **dinámicas** (variables) |
|:--|:--|:--|
| **Creación y tamaño** | Se definen al arrancar. Iguales o distintas (ej. 4K, 12K, 16K, 32K). | Se crean en ejecución, del **tamaño exacto** que pide cada proceso. |
| **Grado de multiprogramación** | **Fijo** (nº de particiones). | **Variable** (según la memoria libre). |
| **Tamaño máximo de proceso** | El de la partición más grande. | El de la memoria total disponible tras descontar el SO. |
| **Fragmentación interna** | **Sí.** Proceso de 6 KB en partición de 12 KB → 6 KB desperdiciados *dentro*. | **No.** |
| **Fragmentación externa** | **No** (en el test se asume que no). | **Sí.** Huecos sueltos que suman bastante pero no son contiguos. |
| **Gestión de huecos** | No necesita compactar. | Necesita **condensación** (unir huecos adyacentes) y **compactación** (mover procesos para juntar todos los huecos). |
 
### Diagrama: fragmentación interna vs. externa
 
```
 FRAGMENTACIÓN INTERNA (particiones fijas)
 ┌──────────── Partición de 12 KB ─────────────┐
 │ ██████ Proceso (6 KB) ██████│░░ desperdicio │
 └─────────────────────────────────────────────┘
                                 └─ 6 KB que nadie puede usar
 
 FRAGMENTACIÓN EXTERNA (particiones dinámicas)
 ┌────┬────────┬────┬────────┬────┬────────┐
 │ P1 │ hueco  │ P2 │ hueco  │ P3 │ hueco  │
 │    │  5 KB  │    │  4 KB  │    │  6 KB  │
 └────┴────────┴────┴────────┴────┴────────┘
   Hay 15 KB libres en total, pero un proceso de 10 KB NO cabe.
```
 
### Compactación (solución a la fragmentación externa)
 
```
   ANTES                         DESPUÉS
 ┌────────┐                    ┌────────┐
 │   SO   │                    │   SO   │
 ├────────┤                    ├────────┤
 │   P1   │                    │   P1   │
 ├────────┤                    ├────────┤
 │ hueco  │                    │   P2   │
 ├────────┤                    ├────────┤
 │   P2   │                    │   P3   │
 ├────────┤                    ├────────┤
 │ hueco  │                    │        │
 ├────────┤                    │ hueco  │
 │   P3   │                    │ único  │
 ├────────┤                    │ grande │
 │ hueco  │                    │        │
 └────────┘                    └────────┘
```
 
- **Coste:** hay que **copiar** procesos y **reubicarlos** (solo es posible con enlace en ejecución).
 
### G. Estrategias de colocación (¿en qué hueco meto el proceso?)
 
| Algoritmo | Cómo elige | Idea clave |
|:--|:--|:--|
| **Primer ajuste (First Fit)** | El **primer** hueco donde cabe. | Rápido. |
| **Siguiente ajuste (Next Fit)** | Como First Fit pero empezando **donde acabó la última búsqueda**. | Reparte el uso. |
| **Mejor ajuste (Best Fit)** | El hueco **más pequeño** donde cabe. | Deja huecos sobrantes diminutos e inútiles. |
| **Peor ajuste (Worst Fit)** | El hueco **más grande**. | Intenta dejar un sobrante aprovechable. |
 
#### Ejemplo resuelto
Huecos libres (en orden): **100K, 500K, 200K, 300K, 600K**. Llegan procesos: **212K, 417K, 112K, 426K**.
 
| Proceso | First Fit | Next Fit | Best Fit | Worst Fit |
|:-:|:-:|:-:|:-:|:-:|
| 212K | 500K (sobran 288) | 500K (sobran 288) | 300K (sobran 88) | 600K (sobran 388) |
| 417K | 600K (sobran 183) | 600K (sobran 183) | 500K (sobran 83) | 500K (sobran 83) |
| 112K | 288K (el sobrante del 500) | 183K (el sobrante del 600) | 200K (sobran 88) | 388K (el sobrante del 600) |
| 426K | **No cabe** | **No cabe** | 600K (sobran 174) | **No cabe** |
 
> En este caso concreto **Best Fit** es el único que coloca los 4 procesos. No siempre ocurre así: depende de los datos.
 
<details>
<summary><b>Preguntas trampa: particiones y ajustes</b>
</summary>
 
**Preguntas y respuestas rápidas**
 
* **¿Quién traduce las direcciones virtuales a físicas?** → **El hardware** (la MMU), no el SO ni el cargador.
* **Si tuviéramos RAM infinita, ¿qué servicio seguiría siendo necesario?** → La **protección de memoria** (no harían falta memoria virtual, *swapping* ni reemplazo).
* **¿El algoritmo Peor Ajuste en particiones dinámicas produce fragmentación interna desaprovechable?** → **FALSO.** No hay fragmentación interna, y el hueco sobrante queda libre para otro proceso.
* **¿En particiones estáticas/fijas hay que hacer compactación?** → **FALSO.** La compactación solo se aplica en particiones dinámicas y segmentación.
* **¿En qué esquemas se usan Primer, Siguiente, Mejor y Peor Ajuste?** → Solo en **particiones dinámicas** y **segmentación** (nunca en paginación ni en particiones fijas).
* **¿En particiones dinámicas, cuál es el tamaño máximo que puede tener un proceso?** → El tamaño total de la memoria principal que deje libre el sistema operativo.
* **¿En particiones dinámicas es necesario realizar condensaciones de huecos?** → **SÍ** (fusionar huecos libres adyacentes cuando un proceso termina y libera su memoria).
* **¿Qué esquema de memoria tiene más fragmentación interna: particiones fijas o paginación?** → **Particiones fijas** (en paginación se desperdicia como mucho parte de una página).
 
</details>
 
---

---

## 1.2. Paginación pura y tablas de páginas
 
### Idea general
 
Para evitar la fragmentación externa se **trocea** el espacio:
 
- **Memoria lógica** → trozos de tamaño fijo llamados **páginas**.
- **Memoria física** → trozos del **mismo tamaño** llamados **marcos (frames)**.
 
Una página puede ir a **cualquier marco libre**: no hace falta que estén juntas.
 
```
ESPACIO LÓGICO         TABLA DE PÁGINAS           MEMORIA FÍSICA
(Proceso)              (Pág. -> Marco)            (Marcos RAM)

+------------+         +------+-------+           +------------+
|  Página 0  | ------> |  0   |   3   | --(M3)    |  Página 1  | Marco 0
+------------+         +------+-------+           +------------+
|  Página 1  | ------> |  1   |   0   | --(M0)    |   (libre)  | Marco 1
+------------+         +------+-------+           +------------+
|  Página 2  | ------> |  2   |   5   | --(M5)    |  Página 3  | Marco 2
+------------+         +------+-------+           +------------+
|  Página 3  | ------> |  3   |   2   | --(M2)    |  Página 0  | Marco 3
+------------+         +------+-------+           +------------+
                                                  |   (libre)  | Marco 4
                                                  +------------+
                                                  |  Página 2  | Marco 5
                                                  +------------+
```
 
### A. Estructura de la dirección lógica
 
Con **tamaño de página = 2ⁿ bytes**, la dirección se divide en:
 
```
 ┌──────────────────────┬─────────────────────┐
 │  nº de página (p)    │  desplazamiento (d) │
 │   bits altos         │   n bits bajos      │
 └──────────────────────┴─────────────────────┘
```
 
- **p** → índice en la tabla de páginas.
- **d** → posición dentro de la página (**no cambia** en la traducción).
 
**Dirección física** = `(nº de marco × tamaño de página) + d`  → en bits, **marco | d**.
 
### B. Esquema de traducción
 
```
  dir. lógica = [ p | d ]
                   │   │
                   │   └──────────────────────────┐
                   ▼                              │
            ┌──────────────┐                      │
            │ Tabla de     │                      │
            │ páginas      │──▶ nº de marco (f)  │
            └──────────────┘              │       │
                                          ▼       ▼
                          dir. física = [  f  | d  ]
```
 
### C. Fórmulas imprescindibles
 
| Dato | Fórmula |
|:--|:--|
| Bits de desplazamiento | `n = log₂(tamaño de página)` |
| Bits de nº de página | `bits dir. lógica − n` |
| Nº de páginas de un proceso | `⌈ tamaño proceso / tamaño página ⌉` |
| Nº de entradas de la tabla | `2^(bits de p)` (una por página) |
| Nº de marcos | `tamaño RAM / tamaño página` |
| Bits del nº de marco | `log₂(nº de marcos)` |
| Tamaño de tabla de páginas | `nº entradas × tamaño de entrada` |
| Fragmentación interna media | **≈ ½ página por proceso** |
 
#### Ejemplo 1: traducción
Dirección lógica de **16 bits**, página de **4 KB** (2¹² bytes).
 
- Desplazamiento: **12 bits**; nº de página: 16 − 12 = **4 bits** → 16 páginas.
- Dirección lógica **0x3A7F** → en binario `0011 | 1010 0111 1111`
  - p = **3**, d = **0xA7F** (= 2687).
- Si la tabla dice *página 3 → marco 7*:
  - Física = 7 × 4096 + 2687 = **28 672 + 2 687 = 31 359** = **0x7A7F**.
 
#### Ejemplo 2: tamaño de la tabla
Direcciones de **32 bits**, página de **4 KB**, entrada de **4 B**.
 
- Desplazamiento: 12 bits → nº de página: **20 bits** → 2²⁰ = **1 048 576 entradas**.
- Tamaño: 2²⁰ × 4 B = **4 MB por proceso**.
 
> Esto es **mucho**. Por eso existen las tablas multinivel e invertidas.
 
#### Ejemplo 3: fragmentación interna
Proceso de **72 766 B**, página de **2048 B**.
 
- Páginas: 72 766 / 2048 = 35,53 → **36 páginas**.
- Memoria asignada: 36 × 2048 = 73 728 B.
- Fragmentación interna: 73 728 − 72 766 = **962 B** (solo en la **última** página).
 
### D. Propiedades clave de la paginación pura
 
| Aspecto | Resultado |
|:--|:--|
| Fragmentación **externa** | No hay |
| Fragmentación **interna** | Sí, **solo en la última página** del proceso |
| Páginas contiguas en lógico | No tienen por qué estar contiguas en físico |
| Compartir código | Sí varias tablas apuntan al mismo marco |
| Tamaño de página | Siempre **potencia de 2** |
| Página grande | Tabla más pequeña, **más** fragmentación interna |
| Página pequeña | Tabla más grande, **menos** fragmentación interna |
 
### E. Bits típicos de una entrada de la tabla de páginas
 
| Bit | Función |
|:--|:--|
| **Válido/inválido (presente)** | ¿La página está en memoria? Si no → **fallo de página**. |
| **Protección** | Lectura / escritura / ejecución. |
| **Modificado (dirty)** | La página se ha escrito: hay que guardarla al reemplazarla. |
| **Referenciado (accessed)** | Se ha usado recientemente (lo usan LRU aproximado, reloj…). |
 
### F. Tablas de páginas jerárquicas (multinivel)
 
**Problema:** una tabla de 4 MB por proceso, toda contigua, es inviable. **Solución:** paginar **la propia tabla de páginas**.
 
#### Esquema de dos niveles (32 bits, página 4 KB)
 
```
 ┌────────────┬────────────┬──────────────┐
 │  p1 (10)   │  p2 (10)   │   d (12)     │
 └─────┬──────┴─────┬──────┴──────┬───────┘
       │            │             │
       ▼            │             │
 ┌───────────┐      │             │
 │ Tabla de  │      │             │
 │ 1er nivel │──────┼─▶ (apunta a una tabla de 2º nivel)
 └───────────┘      ▼             │
              ┌───────────┐       │
              │ Tabla de  │       │
              │ 2º nivel  │──▶ marco f
              └───────────┘       │
                                  ▼
                  dir. física = [ f | d ]
```
 
**Ventajas**
- Solo se mantienen en memoria las **tablas de 2º nivel que se usan**.
- Ideal para espacios de direcciones **dispersos** (mucho hueco sin usar).
 
**Inconveniente**
- **Más accesos a memoria** por cada traducción: con *n* niveles, un acceso a dato cuesta **n + 1** accesos a memoria (sin TLB).
 
### G. Tablas de páginas invertidas
 
- Hay **una sola tabla en todo el sistema**, con **una entrada por cada marco físico**.
- Cada entrada guarda **(PID, nº de página)**.
- Para traducir hay que **buscar** (PID, p) en la tabla; el índice donde se encuentra **es el nº de marco**.
 
```
   TABLA INVERTIDA (única)
   marco │  PID  │ página
   ──────┼───────┼───────
     0   │   3   │   7
     1   │   1   │   0
     2   │   1   │   5   ← (PID 1, pág. 5) está en el marco 2
     3   │   2   │   0
    ...
```
 | | Tabla normal | Tabla invertida |
|:--|:--|:--|
| Nº de entradas | Una por **página** lógica | Una por **marco** físico |
| Nº de tablas | Una por proceso | **Una en todo el sistema** |
| Tamaño | Crece con el espacio lógico | Crece con la **RAM** |
| Búsqueda / Velocidad | **Rápida** (acceso directo por índice) | **Lenta** (recorrido secuencial; se acelera con **tabla hash**) |
| Compartir páginas | Fácil | **Difícil** |

<details>
<summary><b>Preguntas trampa: Tamaños de páginas y bits</b></summary>
  
* **¿Qué operación se realiza con mayor frecuencia / consume menos tiempo?** → **Traducir una dirección lógica a física** (lo hace el hardware en nanosegundos en cada instrucción).
* **Si disminuye el tamaño de página (manteniendo los espacios lógico y físico), ¿qué aumenta?** → **El número de entradas de la tabla de páginas**, pero cada entrada mantiene el mismo tamaño.
* **Si aumenta el tamaño de página/bloque, ¿qué ocurre con el tamaño de la tabla de traducción?** → **Ocupa menos espacio** (tiene menos entradas).
* **¿Para qué sirve el bit M (modificada)?** → Para **no tener que escribir en disco las páginas no modificadas** al reemplazarlas.
* **¿Quién modifica el bit de referencia (R)?** → Lo pone a 1 el **hardware** al acceder a la página, y lo borra a 0 el **SO** periódicamente.
* **¿Para qué sirve el bit V (página válida)?** → Para proteger la memoria y evitar que un proceso lea o escriba en direcciones fuera de su espacio válido.
* **¿Cómo se detecta una dirección no válida en un sistema paginado?** → Comprobando que el número de página emitido esté dentro del rango de entradas válidas de la tabla de páginas del proceso.
* **¿Cuántas tablas de páginas hay en paginación pura con procesos e hilos?** → **Tantas como procesos pesados** (los hilos de un mismo proceso comparten la tabla).
* **¿Qué permite una tabla de páginas invertida?** → **Reducir el espacio dedicado a la traducción** (tiene **una entrada por cada marco de RAM**, no por página lógica).
* **¿Cuál es la principal desventaja de una tabla de páginas multinivel?** → **Incrementa el número de accesos a memoria** por cada referencia.
* **En una dirección lógica de 64 bits con 52 bits de página y 12 de desplazamiento, ¿cuántas páginas hay y qué tamaño tiene cada una?** → **2⁵² páginas** y **2¹² bytes** (4 KB). *Trampa: no son 52 páginas ni 12 bytes.*
 
**Afirmaciones trampa (todas FALSAS)**
 
- *"La paginación elimina toda la fragmentación"* → **FALSO** (queda la **interna**).
- *"Las páginas de un proceso deben estar contiguas en RAM"* → **FALSO**.
- *"El desplazamiento cambia al traducir"* → **FALSO**: se **mantiene**.
- *"La tabla invertida tiene una entrada por página lógica"* → **FALSO**: una por **marco**.
- *"Aumentar el tamaño de página reduce la fragmentación interna"* → **FALSO**: la **aumenta**.
 
</details>
 
---
---
 
## 1.3. Segmentación simple y segmentación paginada
 
### Idea general
 
La segmentación divide el programa según **su estructura lógica**: cada trozo (código, datos, pila, una función, una librería…) es un **segmento**, y los segmentos **tienen tamaños distintos**.
 
```
   Vista del programador              Memoria física
 ┌──────────────┐                   ┌─────────────┐
 │ Seg 0: Código│ ───────────────▶ │ ... Pila    │
 ├──────────────┤                   ├─────────────┤
 │ Seg 1: Datos │ ──────┐           │ ... Código  │
 ├──────────────┤       │           ├─────────────┤
 │ Seg 2: Pila  │ ───┐  │           │ ... Datos   │
 └──────────────┘    │  └─────────▶└─────────────┘
                     └─ cada segmento en una zona contigua,
                        pero los segmentos NO están juntos
```
 
### A. Dirección lógica y traducción
 
La dirección lógica es un par **(s, d)**: **s** = nº de segmento, **d** = desplazamiento.
 
La **tabla de segmentos** tiene, por segmento: **base** (dónde empieza en físico) y **límite** (su tamaño).
 
```
  dir. lógica = ( s , d )
                  │   │
                  ▼   │
          ┌──────────────────┐
          │ Tabla segmentos  │
          │  s: [base|límite]│
          └───────┬──────────┘
                  │
          d < límite ?
           │         │
          SÍ        NO ──▶ TRAP (fuera de segmento)
           │
           ▼
   dir. física = base + d
```
 
#### Ejemplo resuelto
 
| Segmento | Base | Límite |
|:-:|:-:|:-:|
| 0 | 1400 | 1000 |
| 1 | 6300 | 400 |
| 2 | 4300 | 400 |
| 3 | 3200 | 1100 |
| 4 | 4700 | 1000 |
 
| Dirección lógica | Cálculo | Resultado |
|:-:|:--|:--|
| (2, 53) | 53 < 400 → 4300 + 53 | **4353** |
| (3, 852) | 852 < 1100 → 3200 + 852 | **4052** |
| (0, 1222) | 1222 ≥ 1000: fuera de límite | **Trap** |
| (1, 400) | 400 ≥ 400: fuera de límite (el límite es **exclusivo**) | **Trap** |
 
> Si `d ≥ límite` → **error**. Ojo con el caso `d = límite`: **también falla**.
 
### B. Características
 
| Aspecto | Segmentación simple |
|:--|:--|
| Tamaño de los trozos | **Variable** |
| Fragmentación **interna** | No No |
| Fragmentación **externa** | **Sí** (como las particiones dinámicas) |
| Visible para el programador | Sí Sí (refleja la estructura del programa) |
| Compartir y proteger | Sí Muy natural (un segmento de código compartido, de solo lectura) |
| Compactación | Puede necesitarse |
 
### C. Segmentación paginada
 
Combina lo mejor de ambos: **se divide en segmentos y cada segmento se pagina**.
 
- Se elimina la **fragmentación externa** (por la paginación).
- Se conserva la **visión lógica** y la facilidad de compartir/proteger (por la segmentación).
- Solo hay fragmentación **interna** (en la última página de cada segmento).
 
```
  dir. lógica = ( s , p , d )
 
   s ──▶ Tabla de segmentos ──▶ dirección de la TABLA DE PÁGINAS de ese segmento
   p ──▶ Tabla de páginas del segmento ──▶ marco f
   d ───────────────────────────────────────────────┐
                                                    ▼
                               dir. física = [ f | d ]
```
 
- **Coste:** el acceso es más lento: **2 accesos a tablas + 1 al dato = 3 accesos** (sin TLB).
 
### D. Comparativa paginación vs. segmentación
 
| | **Paginación** | **Segmentación** |
|:--|:--|:--|
| Tamaño del trozo | **Fijo** | **Variable** |
| ¿Lo ve el programador? | No Transparente | Sí Sí |
| Fragmentación interna | Sí Sí | No No |
| Fragmentación externa | No No | Sí Sí |
| Dirección lógica | (p, d) un único espacio lineal | (s, d) varios espacios |
| Motivo de existir | Aprovechar mejor la RAM | Reflejar la estructura lógica |
 
<details>
<summary><b>Preguntas trampa: segmentación y tablas de páginas</b></summary>


* **¿Quién descompone un programa fuente en segmentos?** → **El compilador** (no el SO ni el hardware).
* **¿La segmentación simple elimina la fragmentación interna y la externa?** → **FALSO.** Elimina la interna, pero **padece fragmentación externa**.
* **¿Dónde es más lenta la traducción de dirección lógica a física?** → En **segmentación paginada** (requiere 3 accesos a memoria sin TLB).
* **En segmentación paginada (s, p, d), ¿qué es p?** → El número de página **dentro del segmento** (no dentro del proceso).
* **¿Cuántas tablas de páginas existen en segmentación paginada?** → **Una por cada segmento de cada proceso** (la suma total de segmentos del sistema).
* **¿Es más sencillo compartir un módulo reentrante (código compartido entre procesos) con segmentación o con paginación?** → Con **segmentación**.
* **En segmentación paginada, si aumenta el tamaño de página manteniendo los espacios lógico y físico, ¿qué disminuye?** → **El número de páginas por segmento** (NO cambia el número de entradas de la tabla de segmentos).
* **Una dirección virtual en segmentación tiene 5 bits de segmento y 8 bits de desplazamiento. ¿Se puede aceptar un segmento de 1 KB (1024 bytes)?** → **NO**: con 8 bits de desplazamiento solo se direccionan 2⁸ = 256 bytes como máximo por segmento (aunque la RAM sea de 10 KB).
* **¿En qué esquema se gestiona el espacio libre mediante una lista enlazada de trozos libres?** → En **segmentación** (en paginación todos los marcos son del mismo tamaño).
 
</details>
 
---
---
 
## 1.4. Memoria asociativa (TLB) y tiempo de acceso efectivo
 
### Problema que resuelve
 
Con paginación, **cada acceso a un dato necesita 2 accesos a memoria**: uno a la tabla de páginas y otro al dato. Eso **duplica** el tiempo.
 
### La solución: TLB (*Translation Lookaside Buffer*)
 
Es una **memoria asociativa pequeña y muy rápida** que guarda las traducciones **(página → marco) usadas recientemente**. Se consulta **en paralelo** por todas sus entradas.
 
```
   dir. lógica = [ p | d ]
                   │
                   ▼
            ┌─────────────┐
            │     TLB     │
            └──────┬──────┘
          ┌────────┴────────┐
        ACIERTO            FALLO
       (TLB hit)         (TLB miss)
          │                  │
   marco f directo     consultar tabla de
   (1 acceso a RAM)    páginas en memoria
                       (+1 acceso a RAM) y
                       cargar la entrada en el TLB
```
 
### Fórmulas del tiempo de acceso efectivo (EAT)
 
Sea:
- `h` = tasa de aciertos (hit ratio)
- `t_TLB` = tiempo de consulta del TLB
- `t_mem` = tiempo de un acceso a memoria
 
**Tabla de 1 nivel:**
 
```
 EAT = h · (t_TLB + t_mem) + (1 − h) · (t_TLB + 2·t_mem)
```
 
**Tabla de n niveles** (fallo de TLB → n accesos a tablas + 1 al dato):
 
```
 EAT = h · (t_TLB + t_mem) + (1 − h) · (t_TLB + (n+1)·t_mem)
```
 
**Si el enunciado dice "despreciar el tiempo del TLB"** → pon `t_TLB = 0`:
 
```
 EAT = h · t_mem + (1 − h) · 2·t_mem
```
 
#### Ejemplo 1 (1 nivel)
`t_TLB = 20 ns`, `t_mem = 100 ns`, `h = 80 %`
 
- Acierto: 20 + 100 = **120 ns**
- Fallo: 20 + 100 + 100 = **220 ns**
- **EAT = 0,8 · 120 + 0,2 · 220 = 96 + 44 = 140 ns**
 
#### Ejemplo 2 (2 niveles)
Mismos datos, pero tabla de **2 niveles**.
 
- Fallo: 20 + 3 · 100 = **320 ns**
- **EAT = 0,8 · 120 + 0,2 · 320 = 96 + 64 = 160 ns**
 
#### Ejemplo 3 (sin TLB)
`t_mem = 100 ns`, 1 nivel: **EAT = 200 ns**. Con TLB al 80 % (y t_TLB despreciable): 0,8·100 + 0,2·200 = **120 ns**.
 
#### Ejemplo 4 (hallar h)
Queremos EAT = 130 ns con `t_TLB = 20`, `t_mem = 100` (1 nivel).
 
- 130 = h·120 + (1−h)·220 → 130 = 220 − 100h → **h = 0,9 (90 %)**.
 
### Puntos clave sobre el TLB
 
- Es **caché de traducciones**, no de datos.
- En un **cambio de contexto**, el TLB debe **vaciarse** (flush) o llevar un identificador de proceso (ASID) en cada entrada, porque las traducciones son **de un proceso concreto**.
- Funciona por **localidad** de referencias: aciertos altos (≈ 98 %) con solo 64–1024 entradas.
- Si hay fallo, el SO/hardware carga la entrada en el TLB (puede expulsar otra).
 
<details>
<summary><b>Preguntas trampa: tablas de páginas y tiempos de acceso</b></summary>
 
**Preguntas y respuestas rápidas**
 
* **¿Cuántas entradas tiene la TLB si hay N marcos y páginas de X KB?** → **Ninguna relación** con esos datos (es un tamaño fijo de hardware).
* **¿Cuándo es siempre necesario vaciar la TLB?** → Al cambiar de contexto **entre hilos de distintos procesos pesados** (nunca entre hilos del mismo proceso ni entre hilos del núcleo).
* **¿Cuál es el objetivo de la TLB?** → **Reducir el tiempo medio de acceso a memoria** (no ampliar la RAM).
* **Si en una TLB el porcentaje de aciertos baja del 99 % al 90 %, ¿qué aumenta?** → **El tiempo efectivo de acceso a memoria** (NO aumenta la tasa de fallos de página, ni la fragmentación, ni el tamaño de la tabla).
* **En segmentación paginada con la tabla de segmentos en RAM y la tabla de páginas parcialmente en TLB (acceso a RAM = 70 ns, TLB = 20 ns), ¿cuánto se tarda en resolver una dirección?** → **90 ns** si acierta en TLB (20 + 70) o **230 ns** si falla en TLB (20 + 3 × 70).
 
**Afirmaciones trampa (todas FALSAS)**
 
- *"El TLB almacena páginas de datos"* → **FALSO**: almacena **traducciones**.
- *"Con TLB nunca hace falta consultar la tabla de páginas"* → **FALSO**: en un fallo sí.
- *"Un hit ratio mayor aumenta el EAT"* → **FALSO**: lo **reduce**.
 
</details>
 
---
---
 
## 1.5. Memoria virtual, reemplazo de páginas, Belady e hiperpaginación
 
### Idea general
 
La **memoria virtual** permite ejecutar procesos **cuyo tamaño supera la RAM** y que **no estén cargados enteros**. Se mantiene en RAM solo lo que se necesita (**localidad de referencia**) y el resto queda en disco.
 
```
   Espacio virtual del proceso          RAM              DISCO (swap)
 ┌─────────────────────────┐        ┌──────────┐      ┌──────────────┐
 │ Pág 0   [en RAM]        │ ─────▶│  marco   │      │              │
 │ Pág 1   [en disco]      │ ───────────────────────▶│  Pág 1       │
 │ Pág 2   [en RAM]        │ ─────▶│  marco   │      │              │
 │ Pág 3   [en disco]      │ ───────────────────────▶│  Pág 3       │
 └─────────────────────────┘        └──────────┘      └──────────────┘
```
 
**Ventajas:** procesos mayores que la RAM, mayor multiprogramación, menos E/S de carga inicial.
 
### A. Paginación por demanda
 
Una página **solo se trae a memoria cuando se necesita** (*demand paging*), usando el bit **válido/inválido**.
 
### B. Fallo de página (*page fault*): los 6 pasos
 
```
 1. La CPU referencia una página con bit válido = 0
        │
 2. TRAP al SO (excepción de fallo de página)
        │
 3. El SO comprueba que la referencia es legal
    (si no es legal → se aborta el proceso)
        │
 4. Busca un marco libre
    (si no hay → ALGORITMO DE REEMPLAZO elige una víctima;
     si la víctima está modificada, se escribe a disco)
        │
 5. Lee la página desde disco al marco (E/S lenta)
        │
 6. Actualiza la tabla de páginas (válido = 1) y
    REINICIA la instrucción que falló
```
 
> La instrucción se **reinicia desde el principio** tras el fallo.
 
### C. Tiempo de acceso efectivo con fallos de página
 
```
 EAT = (1 − p) · t_mem + p · t_fallo
```
`p` = probabilidad de fallo de página (0 ≤ p ≤ 1).
 
#### Ejemplo
`t_mem = 200 ns`, `t_fallo = 8 ms = 8 000 000 ns`, `p = 1/1000`.
 
- EAT = 0,999 · 200 + 0,001 · 8 000 000 = 199,8 + 8 000 = **8 199,8 ns ≈ 8,2 µs**.
- El rendimiento cae **~41 veces** por solo 1 fallo cada 1000 accesos.
 
> Para que la degradación sea < 10 % hay que lograr una p ≈ **1 fallo cada ~400 000 accesos**.
 
### D. Algoritmos de reemplazo de páginas
 
El objetivo: **minimizar los fallos de página**. Se evalúan sobre una **cadena de referencias**.
 
| Algoritmo | Criterio de la víctima | Observaciones |
|:--|:--|:--|
| **FIFO** | La página **más antigua** en memoria | Simple. **Sufre la anomalía de Belady.** |
| **OPT / Óptimo** | La que **tardará más en volver a usarse** | **Mínimo de fallos**. **Irrealizable** (requiere conocer el futuro); sirve de referencia. |
| **LRU** | La **menos recientemente usada** | Muy buena. Costosa de implementar exacta. **No sufre Belady.** |
| **Segunda oportunidad** | FIFO, pero si el bit de referencia = 1 → lo pone a 0 y la salta | Aproxima LRU. |
| **Reloj (Clock)** | Segunda oportunidad con **lista circular** y puntero | Implementación eficiente. |
| **LFU** | La **menos frecuentemente** usada | Puede perjudicar a páginas nuevas. |
| **MFU** | La **más frecuentemente** usada | Supone que la de menos uso es la recién llegada. |
 
#### Ejemplo completo: 3 marcos
Cadena: **7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1**
 
Resultados clásicos con **3 marcos**:
 
| Algoritmo | Fallos de página |
|:--|:-:|
| **FIFO** | **15** |
| **LRU** | **12** |
| **OPT** | **9** |
 
Se cumple siempre: **OPT ≤ LRU ≤ FIFO** (en la práctica habitual).
 
#### Traza de FIFO (3 marcos) paso a paso
 
```
 Ref:   7  0  1  2  0  3  0  4  2  3  0  3  2  1  2  0  1  7  0  1
 M1:    7  7  7  2  2  2  2  4  4  4  0  0  0  0  0  0  0  7  7  7
 M2:       0  0  0  0  3  3  3  2  2  2  2  2  1  1  1  1  1  0  0
 M3:          1  1  1  1  0  0  0  3  3  3  3  3  2  2  2  2  2  1
 Fallo: F  F  F  F  -  F  F  F  F  F  F  -  -  F  F  -  -  F  F  F  → 15 fallos
```
*(F = fallo; "-" = acierto)*
 
#### Procedimiento para resolver cualquier ejercicio
1. Dibuja una columna por referencia y una fila por marco.
2. Si la página **ya está** → acierto (no hay cambios; en LRU, actualiza su "recencia").
3. Si **no está** y hay un marco libre → fallo y se coloca.
4. Si **no está** y no hay marcos libres → fallo y se elige víctima **según el algoritmo**.
5. Cuenta los fallos.
 
### E. Anomalía de Belady
 
**Con FIFO, aumentar el número de marcos puede aumentar los fallos de página.**
 
Cadena clásica: **1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5**
 
| Marcos | Fallos FIFO |
|:-:|:-:|
| 3 | **9** |
| 4 | **10** ← ¡más marcos, **más** fallos! |
 
```
 FIFO con 3 marcos → 9 fallos
 FIFO con 4 marcos → 10 fallos   ← Anomalía de Belady
```
 
- **Sufren la anomalía:** FIFO (y variantes simples).
- **NO la sufren:** **LRU** y **OPT** (son *algoritmos de pila*: el conjunto de páginas con n marcos está contenido en el de n+1).
 
### F. Asignación de marcos y ámbito del reemplazo
 
| Concepto | Descripción |
|:--|:--|
| **Reemplazo local** | La víctima se elige **entre las páginas del propio proceso**. Rendimiento más predecible. |
| **Reemplazo global** | La víctima se elige **entre todos los marcos** del sistema; un proceso puede quitar marcos a otro. Mayor rendimiento global, pero un proceso afecta a otros. |
| **Asignación equitativa** | Mismo nº de marcos para todos. |
| **Asignación proporcional** | Marcos en proporción al tamaño del proceso. |
 
### G. Hiperpaginación (*thrashing*)
 
Ocurre cuando un proceso **no tiene suficientes marcos** para su conjunto de trabajo y pasa **más tiempo paginando que ejecutando**.
 
```
   Utilización
   de la CPU
      │            ╭──╮
      │          ╭╯   ╰╮
      │        ╭╯      ╰╮
      │      ╭╯          ╰╮
      │    ╭╯              ╰──╮   ← aquí empieza el thrashing
      │  ╭╯                    ╰────────
      └───────────────────────────────────▶
                Grado de multiprogramación
```
 
**Círculo vicioso:**
1. Hay muchos fallos de página → la CPU queda ociosa esperando al disco.
2. El SO ve la CPU poco usada → **aumenta la multiprogramación**.
3. Hay aún menos marcos por proceso → más fallos → peor todavía.
 
**Soluciones**
- **Modelo del conjunto de trabajo (*working set*):** dar a cada proceso los marcos que necesita para sus páginas usadas en las últimas Δ referencias. Si la suma de los conjuntos > marcos disponibles → **suspender procesos**.
- **Frecuencia de fallos de página (PFF):** fijar un umbral superior e inferior de la tasa de fallos; si se supera el superior → dar más marcos; si baja del inferior → quitar marcos.
- **Reducir el grado de multiprogramación.**
- Usar **reemplazo local**.
 
> **Idea clave:** *aumentar la multiprogramación cuando la CPU está poco utilizada NO es siempre buena idea*: si la causa es el thrashing, **empeora** la situación.
 
### H. Otros conceptos importantes
 
| Concepto | Explicación |
|:--|:--|
| **Localidad de referencia** | Los programas tienden a usar zonas cercanas (temporal y espacial). Es **lo que hace viable** la memoria virtual. |
| **Bit de modificado (dirty)** | Si la víctima **no** se modificó, **no hace falta escribirla** a disco (ahorra una E/S). |
| **Copy-on-write (COW)** | Tras `fork`, padre e hijo **comparten páginas** y solo se **copia** una página cuando alguno la **escribe**. |
| **Prepaginación** | Traer páginas por adelantado antes de que las pidan. |
| **Páginas bloqueadas** | Marcos que no pueden reemplazarse (p. ej., búferes en una E/S en curso). |
 
<details>
<summary><b>Preguntas trampa: procesos y algorítmos</b></summary>
  
* **¿Puede ejecutarse un proceso de 10 KB en una RAM de 5 KB (o 17 páginas en 16 marcos)?** → **SÍ**, gracias a la memoria virtual con paginación por demanda (no hace falta cargarlo entero).
* **¿Un proceso de 20 páginas puede provocar menos fallos que uno de 10?** → **SÍ**, depende de su localidad de referencia.
* **¿Ejecutar dos veces el mismo proceso produce siempre los mismos fallos de página?** → **FALSO.**
* **¿Un proceso de N páginas provoca como mínimo N fallos?** → **FALSO** (puede no referenciar todas sus páginas).
* **Cuando ocurre un fallo de página, ¿a qué estado pasa el proceso?** → De "En ejecución" a **"Bloqueado"** (esperando al disco).
* **¿Qué algoritmo sufre la anomalía de Belady?** → **FIFO** (ni **LRU** ni **Óptimo** la sufren: con más marcos nunca empeoran).
* **¿A qué algoritmo aproxima el bit de referencia / Segunda Oportunidad (Reloj)?** → A **LRU** (usa la base de FIFO + el bit R).
* **Si un proceso ya tiene todo su conjunto de trabajo en RAM y le damos más páginas, ¿qué pasa?** → **Su tasa de fallos de página no variará sustancialmente.**
* **Si le damos menos páginas que su conjunto de trabajo, ¿qué pasa?** → Generará fallos continuamente (**hiperpaginación**).
* **¿Qué es exactamente la hiperpaginación?** → Cuando la CPU gasta casi todos sus ciclos en **llevar y traer páginas** y el rendimiento cae en picado.
* **¿Puede algún algoritmo de reemplazo producir menos fallos de página que el Óptimo?** → **NUNCA** (el Óptimo es la cota mínima teórica).
* **¿Qué es el conjunto de trabajo W(k, t)?** → El conjunto de las **k últimas páginas distintas** referenciadas hasta el instante t (si se referencia una página que ya estaba dentro, el conjunto no cambia).
* **¿Qué consigue la estrategia del conjunto de trabajo?** → Mantener baja la tasa de fallos de página y **evitar la hiperpaginación**.
* **Si aumenta el grado de multiprogramación, ¿siempre se incrementa el uso de la CPU?** → **NO**: puede decrecer por culpa de la **hiperpaginación** (o por el tiempo dedicado a supervisar la E/S).
 
**Afirmaciones trampa (todas FALSAS)**
 
- *"OPT se puede implementar en un SO real"* → **FALSO**: solo es una **referencia teórica**.
- *"LRU sufre la anomalía de Belady"* → **FALSO**.
- *"Más marcos siempre implica menos fallos"* → **FALSO** con FIFO.
- *"Tras un fallo de página, el proceso continúa en la instrucción siguiente"* → **FALSO**: **se reinicia** la instrucción.
- *"La memoria virtual hace que el programa se ejecute más rápido"* → **FALSO**: permite ejecutar procesos mayores que la RAM, pero no es más rápido.
- *"El thrashing se resuelve añadiendo más procesos"* → **FALSO**.
 
</details>
 
---
 
 
 
 
---
 
# PARTE II: PROCESOS, HILOS Y PLANIFICACIÓN DE CPU
 
Peso aproximado en el examen: **~32 %** (8 a 10 preguntas de un test de 25 a 30).
 
Es el bloque con más preguntas de **ejercicio numérico** (diagramas de Gantt, tiempos medios de espera) y con más preguntas de **código con `fork`** (contar procesos o mensajes). Las dos cosas se aprenden por procedimiento, así que aquí van paso a paso.
 
---
 
## Índice de la Parte II
 
- 2.1. Procesos, estados, BCP y llamadas al sistema (`fork`, `exec`, `wait`, `exit`)
- 2.2. Hilos (usuario vs. núcleo) y cambio de contexto vs. cambio de proceso
- 2.3. Planificadores y algoritmos de planificación de CPU
 
---
---
 
## 2.1. Procesos, estados, BCP y llamadas al sistema
 
### Idea general
 
- **Programa:** entidad **pasiva**. Es el fichero ejecutable guardado en disco.
- **Proceso:** entidad **activa**. Es un programa **en ejecución**, con su contador de programa, sus registros, su pila, sus datos y los recursos que tiene asignados.
 
Un mismo programa puede dar lugar a **varios procesos** (por ejemplo, dos usuarios ejecutando el mismo editor). Son procesos distintos, aunque el código sea el mismo.
 
### A. Imagen de memoria de un proceso
 
```
   dirección alta
   ┌─────────────────────┐
   │        PILA         │  variables locales, parámetros,
   │       (stack)       │  direcciones de retorno. Crece hacia abajo.
   ├─────────────────────┤
   │          ↓          │
   │                     │
   │          ↑          │
   ├─────────────────────┤
   │       MONTÓN        │  memoria dinámica (malloc / new).
   │       (heap)        │  Crece hacia arriba.
   ├─────────────────────┤
   │ DATOS (globales y   │
   │ estáticas)          │
   ├─────────────────────┤
   │ CÓDIGO (texto)      │  instrucciones, normalmente de solo lectura
   └─────────────────────┘
   dirección baja
```
 
### B. Estados de un proceso
 
#### Modelo de cinco estados
 
```
                 admitir                    asignar CPU (dispatch)
   ┌───────┐  ───────────▶ ┌───────┐  ──────────────────────────▶  ┌───────────┐
   │ NUEVO │                │ LISTO │                                │ EJECUCIÓN │
   └───────┘                └───────┘  ◀──────────────────────────  └───────────┘
                               ▲        fin de quantum o                │    │
                               │        expulsión                       │    │
                               │                                        │    │ exit
                  ocurre el    │                      espera de evento  │    ▼
                  evento       │                      (por ejemplo E/S) │  ┌───────────┐
                               │         ┌───────────┐                  │  │ TERMINADO │
                               └──────── │ BLOQUEADO │ ◀───────────────┘  └───────────┘
                                         │ (espera)  │
                                         └───────────┘
```
 
| Estado | Significado |
|:--|:--|
| **Nuevo** | El proceso se está creando (se construye su BCP y se le asigna espacio). |
| **Listo** | Tiene todo lo que necesita salvo la **CPU**. Espera en la cola de listos. |
| **Ejecución** | Está usando la CPU. En un sistema con una sola CPU solo hay **uno**. |
| **Bloqueado (espera)** | No puede continuar hasta que ocurra un evento (fin de una E/S, llegada de una señal...). |
| **Terminado** | Ha acabado. El SO libera sus recursos y puede conservar un tiempo su BCP. |
 
#### Transiciones válidas e inválidas
 
| Transición | ¿Existe? | Causa |
|:--|:-:|:--|
| Nuevo → Listo | Sí | El planificador a largo plazo lo admite. |
| Listo → Ejecución | Sí | El **dispatcher** le da la CPU. |
| Ejecución → Listo | Sí | Se acaba su quantum o llega un proceso más prioritario (**expulsión**). |
| Ejecución → Bloqueado | Sí | Pide una E/S o espera un evento. |
| Bloqueado → Listo | Sí | Termina la E/S o llega el evento. |
| Ejecución → Terminado | Sí | Llama a `exit` o es abortado. |
| **Bloqueado → Ejecución** | **No** | Tiene que pasar antes por **Listo**. |
| **Listo → Bloqueado** | **No** | Un proceso que no está en la CPU no puede pedir E/S. |
 
> Estas dos transiciones inexistentes (**Bloqueado → Ejecución** y **Listo → Bloqueado**) aparecen en el test como opciones falsas muy a menudo.
 
#### Estados de suspensión (con swapping)
 
Cuando falta memoria, el SO puede **sacar un proceso a disco**. Aparecen dos estados más:
 
```
   ┌──────────────────┐   suspender   ┌────────────────────────┐
   │      LISTO       │ ────────────▶│   LISTO SUSPENDIDO     │
   │                  │ ◀────────────│   (en disco)           │
   └──────────────────┘   reanudar    └────────────────────────┘
 
   ┌──────────────────┐   suspender   ┌────────────────────────┐
   │    BLOQUEADO     │ ────────────▶│ BLOQUEADO SUSPENDIDO   │
   │                  │ ◀────────────│   (en disco)           │
   └──────────────────┘   reanudar    └────────────────────────┘
 
   Bloqueado suspendido ──(ocurre el evento)──▶ Listo suspendido
```
 
- Un proceso **suspendido** está en **disco**, no en memoria principal.
- Lo gestiona el **planificador a medio plazo**.
 
### C. Bloque de Control de Proceso (BCP / PCB)
 
Es la estructura de datos del núcleo que **representa a un proceso**. Existe **uno por proceso**.
 
```
   ┌────────────────────────────────────────┐
   │ BCP                                    │
   ├────────────────────────────────────────┤
   │ Identificador (PID) y PID del padre    │
   │ Estado del proceso                     │
   │ Contador de programa (PC)              │
   │ Registros de la CPU                    │
   │ Información de planificación           │
   │   (prioridad, punteros a colas)        │
   │ Información de gestión de memoria      │
   │   (tabla de páginas / base y límite)   │
   │ Información de contabilidad            │
   │   (tiempo de CPU usado, límites)       │
   │ Información de E/S                     │
   │   (ficheros abiertos, dispositivos)    │
   └────────────────────────────────────────┘
```
 
Punto importante: cuando se produce un **cambio de contexto**, el SO **guarda el estado del proceso saliente en su BCP** y **carga el estado del entrante desde el suyo**.
 
### D. Colas de planificación
 
El SO organiza los BCP en colas:
 
```
   Cola de trabajos   : todos los procesos del sistema
   Cola de listos     : procesos en memoria esperando CPU
   Colas de dispositivo: procesos esperando una E/S concreta (una cola por dispositivo)
 
                 ┌──────────────┐
 ──▶ cola de ─▶│     CPU      │──▶ fin
       listos    └──┬───────┬───┘
         ▲          │       │
         │          │       └─▶ petición de E/S ─▶ cola de E/S ─▶ E/S ─┐
         │          │                                                     │
         │          └─▶ fin de quantum ─────────────────────────┐        │
         │                                                       │        │
         └───────────────────────────────────────────────────────┴────────┘
```
 
### E. Creación y terminación de procesos
 
- Un proceso (**padre**) crea otro (**hijo**). Se forma un **árbol de procesos**.
- En UNIX/Linux el primer proceso de usuario es **`init`** (o `systemd`), con PID 1, y de él descienden todos los demás.
 
Causas habituales de terminación:
- Fin normal (`exit`).
- Error fatal o excepción (división por cero, acceso ilegal a memoria).
- Aborto por otro proceso (`kill`).
- Aborto por el SO.
 
### F. Llamadas al sistema de procesos en UNIX
 
#### `fork()`
 
Crea un **proceso hijo que es una copia casi exacta del padre**: mismo código, copia de los datos, la pila y los descriptores de ficheros abiertos. Tras la llamada hay **dos procesos** que continúan **en la instrucción siguiente al `fork`**.
 
| Valor devuelto por `fork()` | Quién lo recibe |
|:-:|:--|
| **0** | El proceso **hijo** |
| **PID del hijo (> 0)** | El proceso **padre** |
| **-1** | Error: no se ha creado el hijo |
 
```
        padre (PID 100)
            │
         fork()
          ┌─┴──────────────┐
          │                │
   padre (PID 100)    hijo (PID 101)
   recibe 101         recibe 0
```
 
Detalles que se preguntan:
- Padre e hijo tienen **PID distintos**, y el hijo guarda el PID del padre (PPID).
- Tras el `fork` las variables **no se comparten**: cada uno tiene su copia. Si el hijo cambia una variable, el padre **no lo ve**. (Internamente se usa *copy-on-write*, pero el efecto visible es el de una copia.)
- Los **ficheros abiertos se comparten**: comparten el mismo puntero de lectura/escritura.
- No se puede saber **quién se ejecuta antes**, padre o hijo, salvo que se sincronicen con `wait`.
 
#### `exec()` (familia `execl`, `execv`, `execvp`...)
 
**Sustituye** el código y los datos del proceso por los de **otro programa**.
 
- **El PID no cambia.** Sigue siendo el mismo proceso.
- Si `exec` **tiene éxito, no vuelve**: el código que había después ya no existe.
- Solo **vuelve** (devolviendo -1) si **falla**.
- No crea ningún proceso nuevo.
 
#### `wait()` / `waitpid()`
 
Hace que el padre **se bloquee hasta que termine alguno de sus hijos** (o uno concreto con `waitpid`). Recoge su estado de salida.
 
#### `exit()`
 
Termina el proceso, libera sus recursos y avisa al padre.
 
#### Combinación típica (cómo funciona una shell)
 
```c
pid = fork();
if (pid == 0) {              /* código del HIJO */
    execlp("ls", "ls", "-l", NULL);
    perror("exec");          /* solo se llega aquí si exec FALLA */
    exit(1);
} else if (pid > 0) {        /* código del PADRE */
    wait(NULL);              /* espera a que acabe el hijo */
}
```
 
```
   shell ──fork──▶ hijo ──exec("ls")──▶ el hijo ahora ES "ls"
     │                                         │
     └──────────── wait() ◀──── exit ─────────┘
```
 
#### Procesos zombi y huérfanos
 
| Tipo | Qué es | Cómo se resuelve |
|:--|:--|:--|
| **Zombi** | Hijo que **ya ha terminado**, pero cuyo padre **todavía no ha hecho `wait`**. Conserva su entrada en la tabla de procesos. | El padre llama a `wait`. |
| **Huérfano** | Hijo **vivo** cuyo **padre ha terminado antes**. | **`init` lo adopta** (pasa a ser su padre). |
 
### G. Cómo contar procesos con `fork` (procedimiento)
 
**Regla básica:** cada `fork()` ejecutado por un proceso **duplica** ese proceso. Si todos los procesos pasan por `n` llamadas a `fork()` seguidas, hay **2ⁿ procesos** en total (contando el original).
 
#### Ejemplo 1: dos `fork` seguidos
 
```c
fork();
fork();
printf("Hola\n");
```
 
```
   P
   ├─ fork#1 ─▶ P , H1
   │              P  ─ fork#2 ─▶ P , H2
   │              H1 ─ fork#2 ─▶ H1, H3
   └─ Resultado: 4 procesos → "Hola" se imprime 4 veces
```
 
#### Ejemplo 2: tres `fork` seguidos
 
2³ = **8 procesos**; si hay un `printf` al final, **8 mensajes**. El número de procesos **hijo** creados es 2ⁿ − 1 = **7**.
 
#### Ejemplo 3: `fork` dentro de un `if`
 
```c
if (fork() == 0) {
    printf("hijo\n");
} else {
    printf("padre\n");
}
printf("fin\n");
```
 
Salida: `hijo` y `padre` **una vez cada uno**, y `fin` **dos veces** (una por proceso). El orden no está garantizado.
 
#### Ejemplo 4: operadores lógicos (cortocircuito)
 
```c
fork() && fork();
```
- El **padre** recibe un valor distinto de 0 (verdadero), así que **ejecuta** el segundo `fork`.
- El **hijo** recibe 0 (falso), así que **no ejecuta** el segundo `fork`.
- Total: **3 procesos**.
 
```c
fork() || fork();
```
- El **padre** recibe verdadero: **no ejecuta** el segundo `fork`.
- El **hijo** recibe 0: **sí lo ejecuta**.
- Total: **3 procesos**.
 
#### Ejemplo 5: `fork` dentro de un bucle
 
```c
for (i = 0; i < 3; i++)
    fork();
```
Cada vuelta duplica todos los procesos existentes: **2³ = 8 procesos**.
 
Si se escribe con `if (fork() == 0) break;` (el hijo sale del bucle), entonces solo el padre sigue creando: **n + 1 procesos** en total.
 
#### Ejemplo 6: `fork` + `exec`
 
```c
if (fork() == 0) execl("/bin/ls", "ls", NULL);
printf("fin\n");
```
`fin` lo imprime **solo el padre**: en el hijo, `exec` sustituye el programa y el `printf` desaparece.
 
### H. Cambio de contexto (context switch)
 
Es el proceso por el que la CPU **deja de ejecutar un proceso y pasa a otro**:
 
```
   Proceso A en ejecución
        │  interrupción o llamada al sistema
        ▼
   Guardar registros y PC de A en el BCP de A
        │
   Planificador elige el siguiente (B)
        │
   Cargar registros y PC de B desde el BCP de B
        ▼
   Proceso B en ejecución
```
 
- Es **tiempo de sobrecarga puro**: durante el cambio no se hace trabajo útil.
- Su duración depende del hardware (número de registros, TLB, caché).
- Con memoria virtual hay que **vaciar el TLB** (o usar ASID) y se pierde parte de la caché.
 
#### Cambio de modo vs. cambio de contexto
 
| | **Cambio de modo** | **Cambio de contexto** |
|:--|:--|:--|
| Qué es | Pasar de modo usuario a modo núcleo (o al revés) | Cambiar el proceso que usa la CPU |
| Cuándo | Llamada al sistema, interrupción, excepción | Fin de quantum, bloqueo, llegada de un proceso prioritario |
| ¿Cambia el proceso? | **No** | **Sí** |
| Coste | Pequeño | Mayor |
 
> Una llamada al sistema **no implica** por sí misma un cambio de contexto. Si la llamada no bloquea, el mismo proceso continúa tras ella.
 
<details>
<summary><b>Transiciones y código</b></summary>
 
* **¿Cuál es la transición de estado imposible?** → De **Bloqueado a En ejecución** (siempre pasa primero por **Preparado**) y de **Preparado a Bloqueado** (solo un proceso *En ejecución* puede bloquearse).
* **¿Un proceso en estado "Preparado" puede hacer una llamada al sistema?** → **NO**: solo puede invocarla estando **"En ejecución"**.
* **¿Las llamadas al sistema provocan siempre un cambio de proceso?** → **FALSO.** Siempre provocan un cambio de modo a núcleo, pero **no siempre** un cambio de proceso.
* **¿Qué ocurre al ejecutar `if (fork()) printf("Hola\n"); else execlp("hola.out", ...);`?** → El padre imprime "Hola" y el hijo se reemplaza por `hola.out`. Si `hola.out` es este mismo programa, se crea un **bucle infinito de procesos** (no imprime "Hola" dos veces).
* **¿Padre e hijo tras `fork()` comparten variables globales o memoria?** → **NO**, tienen espacios de direcciones independientes.
* **¿Cuándo se puede suspender un proceso?** → Desde **cualquiera** de los estados (*en ejecución, preparado o bloqueado*), pasando a memoria secundaria.
* **¿Qué diferencia fundamental hay entre un programa y un proceso?** → El **proceso es dinámico** (entidad activa en ejecución); el **programa es estático** (fichero pasivo en disco).
* **¿Qué elemento NUNCA forma parte del Bloque de Control de Proceso (BCP)?** → El **gestor de interrupciones** (ni el código ejecutable del programa).
* **De toda la información del BCP, ¿cuál es fundamental para reanudar un proceso exactamente donde se interrumpió?** → La **información de estado del procesador** (registros, contador de programa y puntero de pila).
* **¿Cuántos BCP existen en un sistema operativo?** → **Uno por cada proceso existente en el sistema** (no solo los que están en ejecución o preparados).
* **¿Qué es la cola de preparados (*ready queue*)?** → La estructura del SO que enlaza los **BCP de los procesos dispuestos a ejecutar instrucciones en la CPU**.
* **Cuando un dispositivo de E/S interrumpe para indicar que ha terminado una operación, ¿qué hace el SO?** → Atiende la interrupción y pasa el proceso que estaba **Bloqueado** esperando esa E/S a la cola de **Preparados** (no le da la CPU directamente).
* **¿Desde una aplicación de usuario se puede ejecutar código del núcleo?** → **Sí, de forma controlada**, mediante una **llamada al sistema**.
* **¿Qué ocurre cuando un proceso está en estado "Suspendido"?** → Está **temporalmente fuera de la memoria principal** (volcado a memoria secundaria/disco).
 
**Afirmaciones trampa (todas FALSAS)**
 
- *"Un proceso puede pasar de Bloqueado a Ejecución directamente"*: **FALSO**. Pasa por Listo.
- *"Tras `exec` se crea un nuevo proceso"*: **FALSO**. Se sustituye el programa del **mismo** proceso, con el mismo PID.
- *"`fork` devuelve 0 al padre"*: **FALSO**. Devuelve 0 al **hijo**.
- *"Padre e hijo comparten las variables tras `fork`"*: **FALSO**. Cada uno tiene su copia.
- *"Un programa y un proceso son lo mismo"*: **FALSO**. El programa es pasivo.
- *"Una llamada al sistema siempre produce un cambio de contexto"*: **FALSO**.
- *"Un zombi es un proceso que sigue ejecutándose sin padre"*: **FALSO**. Eso es un huérfano. El zombi **ya ha terminado**.
 
</details>
 
---
---
 
## 2.2. Hilos (usuario vs. núcleo) y cambio de contexto vs. cambio de proceso
 
### Idea general
 
Un **hilo (thread)** es una **unidad de ejecución dentro de un proceso**. Un proceso puede tener **varios hilos** que comparten los recursos del proceso pero ejecutan código distinto a la vez.
 
```
   PROCESO CON UN HILO                 PROCESO CON TRES HILOS
 
 ┌─────────────────────────┐        ┌──────────────────────────────────────┐
 │ código  datos  ficheros │        │ código       datos        ficheros   │
 │ ┌─────────────────────┐ │        │ ┌──────────┐ ┌──────────┐ ┌─────────┐│
 │ │ registros           │ │        │ │ registros│ │ registros│ │registros││
 │ │ pila                │ │        │ │ pila     │ │ pila     │ │ pila    ││
 │ └─────────────────────┘ │        │ └──────────┘ └──────────┘ └─────────┘│
 └─────────────────────────┘        │   hilo 1       hilo 2      hilo 3    │
                                    └──────────────────────────────────────┘
```
 
### A. Qué se comparte y qué es privado
 
| **Compartido por todos los hilos del proceso** | **Privado de cada hilo** |
|:--|:--|
| Código | Contador de programa (PC) |
| Datos globales | Conjunto de **registros** |
| Montón (heap) | **Pila** (stack) |
| Ficheros abiertos | Estado del hilo (listo, bloqueado...) |
| Espacio de direcciones | Identificador de hilo (TID) |
| Señales y credenciales del proceso | Variables locales |
 
### B. Ventajas de los hilos frente a los procesos
 
- **Crearlos es más barato** (no hay que duplicar el espacio de direcciones).
- **El cambio entre hilos es más rápido** que entre procesos del mismo tipo.
- **Comunicación sencilla**: comparten memoria, sin necesidad de mecanismos de IPC.
- **Capacidad de respuesta**: mientras un hilo espera, otro puede seguir (por ejemplo, una interfaz que sigue respondiendo mientras otro hilo descarga un fichero).
- **Aprovechan multiprocesadores**: hilos distintos pueden ejecutarse en CPU distintas a la vez.
 
**Inconveniente principal:** al compartir memoria no hay protección entre hilos del mismo proceso, y se necesitan mecanismos de **sincronización** (condiciones de carrera).
 
### C. Hilos de usuario (ULT) vs. hilos de núcleo (KLT)
 
```
   HILOS DE USUARIO                       HILOS DE NÚCLEO
 ┌───────────────────────┐            ┌───────────────────────┐
 │ Proceso               │            │ Proceso               │
 │  ┌──┐ ┌──┐ ┌──┐       │            │  ┌──┐ ┌──┐ ┌──┐       │
 │  │H1│ │H2│ │H3│       │            │  │H1│ │H2│ │H3│       │
 │  └──┘ └──┘ └──┘       │            │  └──┘ └──┘ └──┘       │
 │  Biblioteca de hilos  │            └───────────────────────┘
 │  (planifica en modo   │                  │    │    │
 │   usuario)            │            ┌─────▼────▼────▼───────┐
 └───────────┬───────────┘            │ NÚCLEO: ve y planifica│
             │                        │ cada hilo por separado│
   ┌─────────▼─────────┐              └───────────────────────┘
   │ NÚCLEO: ve UN solo│
   │ proceso           │
   └───────────────────┘
```
 
| Característica | **Hilos de usuario (ULT)** | **Hilos de núcleo (KLT)** |
|:--|:--|:--|
| Quién los gestiona | Una **biblioteca** en modo usuario | El **núcleo** del SO |
| ¿El núcleo los conoce? | **No**. Solo ve el proceso. | **Sí** |
| Cambio entre hilos | **Muy rápido** (no requiere llamada al sistema) | Más lento (pasa por el núcleo) |
| Si un hilo hace una llamada **bloqueante** | **Se bloquea todo el proceso** | Solo se bloquea ese hilo; el núcleo puede ejecutar otro |
| ¿Usan varias CPU a la vez? | **No** (el núcleo ve un solo proceso) | **Sí** |
| Portabilidad | Alta (funciona en cualquier SO) | Depende del SO |
| Planificación | La decide la biblioteca | La decide el núcleo |
 
> Pregunta clásica: *"Si un hilo de usuario realiza una llamada bloqueante, ¿qué ocurre?"* → **Se bloquea todo el proceso**, con todos sus hilos.
 
### D. Modelos de correspondencia hilos de usuario / hilos de núcleo
 
| Modelo | Esquema | Características |
|:--|:--|:--|
| **Muchos a uno** | Muchos hilos de usuario → 1 hilo de núcleo | Eficiente, pero **una llamada bloqueante bloquea todo** y **no hay paralelismo real**. |
| **Uno a uno** | Cada hilo de usuario → 1 hilo de núcleo | Más concurrencia y paralelismo. Crear un hilo implica crear uno de núcleo (más coste). Es el de **Linux y Windows**. |
| **Muchos a muchos** | Muchos de usuario → igual o menos de núcleo | Flexible. Más complejo de implementar. |
 
```
  Muchos a uno        Uno a uno           Muchos a muchos
  U U U               U   U   U           U U U U
   \|/                |   |   |            \|X|/
    K                 K   K   K             K K
```
 
### E. Comparación de costes
 
Ordenados de **más barato a más caro**:
 
```
   cambio entre hilos de usuario  <  cambio entre hilos de núcleo (mismo proceso)  <  cambio entre procesos
```
 
- **Entre hilos del mismo proceso** no hace falta cambiar el espacio de direcciones ni vaciar el TLB.
- **Entre procesos** hay que cambiar el espacio de direcciones (tablas de páginas), vaciar el TLB y se pierde contenido de la caché.
 
### F. Cambio de contexto: de qué depende
 
Un cambio de contexto es más costoso cuanto:
- más **registros** hay que guardar y restaurar,
- más información de **memoria** hay que cambiar (tablas de páginas, TLB),
- más **estado de caché** se pierde.
 
<details>
<summary><b>Hilos y cambios de contexto/proceso</b></summary>
 
**Preguntas y respuestas rápidas**
 
* **¿Qué situación es imposible en un sistema multihilo?** → Tener **más procesos que hilos** (por ejemplo, *10 procesos y 5 hilos* es imposible: cada proceso tiene al menos 1 hilo).
* **¿Qué comparten los hilos de un mismo proceso?** → El **espacio de direcciones (código, datos, ficheros)** y el BCP del proceso. **NO** comparten pila, registros, contador de programa (PC) ni su bloque de control de hilo (BCH).
* **Si un hilo se bloquea en E/S, ¿qué pasa con los demás hilos del mismo proceso?** → En **hilos de usuario**, **se bloquean todos** los hilos del proceso; en **hilos de núcleo**, los demás **pueden seguir ejecutándose** (y aprovechan multiprocesadores).
* **¿Qué se guarda en un cambio de contexto entre hilos del MISMO proceso frente a hilos de DISTINTO proceso?** → Entre hilos del mismo proceso solo **registros, puntero de pila y PC** (en el BCH). Si son de **distintos procesos**, además hay que cambiar el **puntero a la tabla de páginas** (y vaciar la TLB).
* **¿Quién realiza los cambios de contexto?** → El **despachador (*dispatcher*)**, en modo núcleo.
* **¿Siempre que ocurre una interrupción de reloj hay cambio de proceso?** → **FALSO** (si no hay más procesos preparados o no ha expirado el cuanto, sigue el mismo proceso).
* **¿Descomponer un proceso en dos hilos solo es más rápido si el sistema tiene al menos dos procesadores?** → **FALSO.** También mejora en monoprocesadores al agilizar los cambios de contexto y permitir solapar E/S y CPU (con hilos de núcleo).
* **¿Cuántos núcleos (kernels) se ejecutan a la vez en una CPU de un sistema con máquinas virtuales?** → En un instante dado, **uno**: o el de la máquina anfitriona o el de alguna de las máquinas virtuales.
* **Si el reloj interrumpe cada 10 ms durante 0,8 s y NO hay ningún otro proceso preparado, ¿cuántos cambios de proceso se producen?** → **Ninguno** (vuelve a ejecutarse el mismo proceso).
* **¿La duración del cambio de contexto varía significativamente en un multiprocesador respecto a un monoprocesador?** → **No varía significativamente.**
 
**Afirmaciones trampa (todas FALSAS)**
 
- *"Los hilos de un mismo proceso tienen espacios de direcciones distintos"*: **FALSO**. Comparten el mismo.
- *"Cada hilo tiene su propio montón"*: **FALSO**. El montón es compartido. **Lo privado es la pila y los registros.**
- *"Los hilos de usuario aprovechan varios procesadores"*: **FALSO**.
- *"Un hilo de usuario bloqueado no afecta a los demás del proceso"*: **FALSO**. Se bloquea todo el proceso.
- *"Los hilos del mismo proceso necesitan IPC para compartir datos"*: **FALSO**. Comparten memoria.
 
</details>
 
---
---
 
## 2.3. Planificadores y algoritmos de planificación de CPU
 
### A. Los tres niveles de planificación
 
```
        ┌──────────────────┐
trabajos│  LARGO PLAZO     │  ¿Qué trabajos se admiten en el sistema?
──────▶│  (de trabajos)   │  Controla el grado de multiprogramación
        └────────┬─────────┘
                 ▼
        ┌──────────────────┐
        │  MEDIO PLAZO     │  ¿Qué procesos se sacan a disco (swap)
        │  (swapping)      │  o se traen de vuelta?
        └────────┬─────────┘
                 ▼
        ┌──────────────────┐
        │  CORTO PLAZO     │  ¿Qué proceso listo usa la CPU AHORA?
        │  (de la CPU)     │  Se ejecuta muy a menudo (milisegundos)
        └──────────────────┘
```
 
| Planificador | Decide | Frecuencia | Observaciones |
|:--|:--|:-:|:--|
| **Largo plazo** | Qué procesos entran en el sistema / en la cola de listos | Baja (segundos o minutos) | Controla el **grado de multiprogramación**. Equilibra procesos limitados por CPU y por E/S. |
| **Medio plazo** | Qué procesos se **suspenden** (swap out) o reanudan | Media | Reduce la multiprogramación cuando falta memoria. |
| **Corto plazo** | Qué proceso listo se ejecuta | **Muy alta** (cada pocos ms) | Debe ser **muy rápido**. |
 
> Un sistema de **tiempo compartido** típico no suele tener planificador a largo plazo (todo proceso nuevo se acepta directamente).
 
### B. El despachador (dispatcher)
 
Es el módulo que **da el control de la CPU** al proceso elegido por el planificador a corto plazo. Hace tres cosas:
 
1. **Cambio de contexto.**
2. **Cambio a modo usuario.**
3. **Saltar a la posición correcta** del programa del proceso para reanudarlo.
 
La **latencia de despacho** es el tiempo que tarda en detener un proceso y arrancar otro. Debe ser muy pequeña.
 
> **Planificador** = decide **a quién**. **Despachador** = **lo ejecuta**.
 
### C. Procesos limitados por CPU y por E/S
 
```
   Proceso limitado por E/S           Proceso limitado por CPU
   (muchas ráfagas CORTAS de CPU)     (pocas ráfagas LARGAS de CPU)
 
   CPU: █  █  █  █  █                 CPU: ██████████  ██████████
   E/S:  ▒▒ ▒▒ ▒▒ ▒▒ ▒▒               E/S:            ▒
```
 
- Un proceso alterna **ráfagas de CPU** y **ráfagas de E/S**.
- Los procesos interactivos y de E/S tienen muchas ráfagas **cortas** de CPU.
- Los procesos de cálculo tienen ráfagas de CPU **largas**.
 
### D. Planificación expulsiva y no expulsiva
 
La planificación puede decidirse en cuatro situaciones:
 
| # | Situación | ¿Es obligatoria la decisión? |
|:-:|:--|:--|
| 1 | Un proceso pasa de **Ejecución a Bloqueado** | Sí (la CPU queda libre) |
| 2 | Un proceso pasa de **Ejecución a Listo** (fin de quantum, interrupción) | No: solo si el sistema es **expulsivo** |
| 3 | Un proceso pasa de **Bloqueado a Listo** (acaba su E/S) | No: solo si es **expulsivo** |
| 4 | Un proceso **termina** | Sí |
 
- **No expulsivo (cooperativo):** solo se planifica en los casos **1 y 4**. El proceso conserva la CPU hasta que se bloquea o termina.
- **Expulsivo (preemptive):** además puede quitarse la CPU a un proceso en ejecución (casos 2 y 3).
 
> Un algoritmo expulsivo puede generar **condiciones de carrera** en estructuras compartidas del núcleo, y complica el diseño.
 
### E. Criterios y métricas
 
| Métrica | Definición | Fórmula | ¿Se quiere... |
|:--|:--|:--|:-:|
| **Utilización de CPU** | % de tiempo que la CPU está ocupada | | Máxima |
| **Productividad (throughput)** | Procesos terminados por unidad de tiempo | | Máxima |
| **Tiempo de retorno (turnaround)** | Desde que llega hasta que termina | `fin − llegada` | Mínimo |
| **Tiempo de espera** | Tiempo total en la **cola de listos** | `retorno − ráfaga de CPU` | Mínimo |
| **Tiempo de respuesta** | Desde que llega hasta la **primera** vez que se ejecuta | `primer inicio − llegada` | Mínimo |
 
> **Lo más importante para los ejercicios:**
> - **Retorno = Fin − Llegada**
> - **Espera = Retorno − Ráfaga** (suponiendo que solo hay ráfagas de CPU)
> - **Respuesta = Primer instante en CPU − Llegada**
 
### F. Algoritmos de planificación
 
Todos los ejemplos siguientes usan este conjunto de procesos (el instante de llegada y la ráfaga de CPU están en ms):
 
| Proceso | Llegada | Ráfaga |
|:-:|:-:|:-:|
| P1 | 0 | 8 |
| P2 | 1 | 4 |
| P3 | 2 | 9 |
| P4 | 3 | 5 |
 
#### 1) FCFS (First Come, First Served)
 
- Se ejecutan **por orden de llegada**. **No expulsivo.**
- Se implementa con una **cola FIFO**.
 
```
 Gantt:
 | P1             | P2       | P3                | P4         |
 0                8          12                  21           26
```
 
| Proceso | Fin | Retorno (fin − llegada) | Espera (retorno − ráfaga) |
|:-:|:-:|:-:|:-:|
| P1 | 8 | 8 | 0 |
| P2 | 12 | 11 | 7 |
| P3 | 21 | 19 | 10 |
| P4 | 26 | 23 | 18 |
 
**Espera media = (0 + 7 + 10 + 18) / 4 = 8,75 ms.** Retorno medio = 15,25 ms.
 
- **Efecto convoy:** un proceso largo retrasa a todos los cortos que vienen detrás.
- Es **justo** en el orden de llegada, pero con **tiempos de espera medios altos**.
- **No hay inanición.**
 
#### 2) SJF (Shortest Job First), no expulsivo
 
- Se elige el proceso con la **ráfaga de CPU más corta** entre los listos. Cuando empieza, **no se le quita la CPU**.
- **Demostrado óptimo**: da el **menor tiempo de espera medio** entre los algoritmos no expulsivos.
- Problema: hay que **conocer la duración de la próxima ráfaga**, que se **estima**.
- **Puede provocar inanición** de los procesos largos.
 
```
 Gantt:
 | P1             | P2       | P4         | P3                |
 0                8          12           17                  26
```
 
| Proceso | Fin | Retorno | Espera |
|:-:|:-:|:-:|:-:|
| P1 | 8 | 8 | 0 |
| P2 | 12 | 11 | 7 |
| P3 | 26 | 24 | 15 |
| P4 | 17 | 14 | 9 |
 
**Espera media = (0 + 7 + 15 + 9) / 4 = 7,75 ms.**
 
Nota: en el instante 8 están en la cola P2 (4), P3 (9) y P4 (5). Se elige P2, luego P4 (5) y por último P3 (9).
 
#### 3) SRTF (Shortest Remaining Time First): SJF expulsivo
 
- Si llega un proceso cuya ráfaga es **menor que el tiempo restante** del que se ejecuta, **lo expulsa**.
- Da el **mínimo tiempo de espera medio posible** de todos los algoritmos.
- También puede provocar **inanición** y exige estimar ráfagas.
 
```
 Gantt:
 | P1 | P2       | P4         | P1                | P3                |
 0    1          5            10                  17                  26
```
 
Sucesos:
- t = 1: llega P2 (4). P1 tiene restante 7. 4 < 7, así que **P2 expulsa a P1**.
- t = 2: llega P3 (9). P2 tiene restante 3. Sigue P2.
- t = 3: llega P4 (5). P2 tiene restante 2. Sigue P2.
- t = 5: acaba P2. Restantes: P1 = 7, P3 = 9, P4 = 5. Se elige **P4**.
- t = 10: acaba P4. Se elige P1 (7) y luego P3.
 
| Proceso | Fin | Retorno | Espera |
|:-:|:-:|:-:|:-:|
| P1 | 17 | 17 | 9 |
| P2 | 5 | 4 | 0 |
| P3 | 26 | 24 | 15 |
| P4 | 10 | 7 | 2 |
 
**Espera media = (9 + 0 + 15 + 2) / 4 = 6,5 ms.** Retorno medio = 13 ms.
 
#### Estimación de la próxima ráfaga: promedio exponencial
 
```
   τ(n+1) = α · t(n) + (1 − α) · τ(n)
```
 
- `t(n)` = duración **real** de la ráfaga n.
- `τ(n)` = predicción que se había hecho para la ráfaga n.
- `α` entre 0 y 1: peso de la historia reciente.
  - `α = 0`: la historia reciente no cuenta (la predicción no cambia).
  - `α = 1`: solo cuenta la última ráfaga real.
  - `α = 1/2`: reciente e histórico pesan lo mismo (el valor típico).
 
**Ejemplo** con `α = 0,5` y `τ0 = 10`; ráfagas reales: 6, 4, 6, 4, 13, 13, 13.
 
| n | Ráfaga real t(n) | Predicción τ(n) | Siguiente predicción τ(n+1) |
|:-:|:-:|:-:|:-:|
| 0 | 6 | 10 | 0,5·6 + 0,5·10 = **8** |
| 1 | 4 | 8 | 0,5·4 + 0,5·8 = **6** |
| 2 | 6 | 6 | 0,5·6 + 0,5·6 = **6** |
| 3 | 4 | 6 | 0,5·4 + 0,5·6 = **5** |
| 4 | 13 | 5 | 0,5·13 + 0,5·5 = **9** |
| 5 | 13 | 9 | 0,5·13 + 0,5·9 = **11** |
| 6 | 13 | 11 | 0,5·13 + 0,5·11 = **12** |
 
#### 4) Planificación por prioridades
 
- A cada proceso se le asigna una **prioridad**. Se ejecuta el de **mayor prioridad**. (Convención habitual en los ejercicios: **número más bajo = mayor prioridad**. Léelo siempre en el enunciado.)
- Puede ser **expulsiva** o **no expulsiva**.
- **SJF es un caso particular**: la prioridad es la inversa de la ráfaga prevista.
- **Problema: inanición (starvation)**. Un proceso de baja prioridad puede esperar indefinidamente.
- **Solución: envejecimiento (aging)**. Se **aumenta gradualmente la prioridad** de los procesos que llevan mucho tiempo esperando.
 
**Ejemplo** (todos llegan en t = 0, prioridad no expulsiva, número bajo = prioridad alta):
 
| Proceso | Ráfaga | Prioridad |
|:-:|:-:|:-:|
| P1 | 10 | 3 |
| P2 | 1 | 1 |
| P3 | 2 | 4 |
| P4 | 1 | 5 |
| P5 | 5 | 2 |
 
```
 Gantt:
 | P2 | P5        | P1                  | P3   | P4 |
 0    1           6                     16     18   19
```
 
Esperas: P1 = 6, P2 = 0, P3 = 16, P4 = 18, P5 = 1. **Espera media = 41 / 5 = 8,2 ms.**
 
#### 5) Round Robin (RR)
 
- Pensado para sistemas de **tiempo compartido**.
- Cada proceso recibe la CPU durante un **quantum** (cuanto de tiempo `q`). Si no ha acabado, se **expulsa** y pasa **al final de la cola de listos**.
- Es **expulsivo** y se implementa con una **cola circular FIFO**.
 
**Propiedades**
- Con `n` procesos en la cola y quantum `q`, ningún proceso espera más de **(n − 1) · q** para volver a obtener la CPU.
- **Si `q` es muy grande**: se comporta como **FCFS**.
- **Si `q` es muy pequeño**: se multiplican los **cambios de contexto** y baja el rendimiento.
- Regla práctica: `q` mayor que el **80 % de las ráfagas** de CPU típicas, y mucho mayor que el tiempo de cambio de contexto.
- **No hay inanición.**
- El tiempo de espera medio suele ser **peor que SJF**, pero el **tiempo de respuesta es bueno**.
 
**Convención en la cola:** cuando coinciden en el mismo instante el **fin del quantum de un proceso** y la **llegada de uno nuevo**, el nuevo se coloca **antes** en la cola que el proceso expulsado. Es la convención habitual, pero conviene mirar si el enunciado dice otra cosa.
 
**Ejemplo con q = 4** (mismos procesos P1 a P4):
 
```
 Gantt:
 | P1 | P2 | P3 | P4 | P1 | P3 | P4 | P3 |
 0    4    8    12   16   20   24   25   26
```
 
| Proceso | Fin | Retorno | Espera |
|:-:|:-:|:-:|:-:|
| P1 | 20 | 20 | 12 |
| P2 | 8 | 7 | 3 |
| P3 | 26 | 24 | 15 |
| P4 | 25 | 22 | 17 |
 
**Espera media = (12 + 3 + 15 + 17) / 4 = 11,75 ms.**
 
#### Otro ejemplo clásico para comparar (todos llegan en t = 0)
 
Ráfagas: P1 = 24, P2 = 3, P3 = 3.
 
| Algoritmo | Orden en el Gantt | Espera de P1, P2, P3 | Espera media |
|:--|:--|:-:|:-:|
| **FCFS** | P1 (0-24), P2 (24-27), P3 (27-30) | 0, 24, 27 | **17** |
| **SJF** | P2 (0-3), P3 (3-6), P1 (6-30) | 6, 0, 3 | **3** |
| **RR (q = 4)** | P1 (0-4), P2 (4-7), P3 (7-10), P1 (10-30) | 6, 4, 7 | **5,67** |
 
Muestra el efecto convoy: el mismo conjunto pasa de **17 ms** a **3 ms** con solo cambiar el orden.
 
#### 6) Colas multinivel
 
- La cola de listos se divide en **varias colas**, por ejemplo:
  - Cola de procesos **de sistema** (máxima prioridad)
  - Cola de procesos **interactivos** (RR)
  - Cola de procesos **por lotes** (FCFS)
- Un proceso **queda asignado de forma permanente** a una cola.
- Cada cola puede tener **su propio algoritmo**.
- Entre colas se usa **prioridad fija** (hasta que las de arriba se vacían no se atiende a las de abajo, con riesgo de inanición) o **reparto de tiempo** (por ejemplo, 80 % para una y 20 % para otra).
 
```
   Mayor prioridad
   ┌────────────────────────────┐
   │ Procesos del sistema       │
   ├────────────────────────────┤
   │ Procesos interactivos      │
   ├────────────────────────────┤
   │ Procesos de edición        │
   ├────────────────────────────┤
   │ Procesos por lotes         │
   └────────────────────────────┘
   Menor prioridad
```
 
#### 7) Colas multinivel con realimentación (feedback)
 
- Como el anterior, pero **los procesos pueden cambiar de cola**.
- Idea: separar los procesos según el comportamiento de sus ráfagas.
  - Un proceso que **usa mucha CPU** baja a una cola de menor prioridad.
  - Un proceso que **espera mucho** o es de E/S **sube** a una cola mayor (esto previene la inanición, equivale al envejecimiento).
- Ejemplo habitual de tres colas:
 
```
   Cola 0: RR con q = 8      ──(no termina en 8)──▶  Cola 1
   Cola 1: RR con q = 16     ──(no termina en 16)─▶  Cola 2
   Cola 2: FCFS
```
 
- Es el algoritmo **más general y flexible**, y también el **más complejo** de configurar.
- Parámetros que lo definen: número de colas, algoritmo de cada cola, criterios para subir y bajar un proceso, y a qué cola entra un proceso nuevo.
 
### G. Tabla resumen de algoritmos
 
| Algoritmo | Expulsivo | Inanición | Ventaja | Inconveniente |
|:--|:-:|:-:|:--|:--|
| **FCFS** | No | No | Simple, justo por orden de llegada | Efecto convoy, espera media alta |
| **SJF** | No | Sí | Espera media mínima (no expulsivo) | Hay que estimar la ráfaga |
| **SRTF** | Sí | Sí | Espera media mínima global | Estimar ráfagas, más cambios de contexto |
| **Prioridades** | Ambos | Sí (se resuelve con envejecimiento) | Permite dar preferencia | Inanición |
| **Round Robin** | Sí | No | Buen tiempo de respuesta | Depende mucho del quantum |
| **Multinivel** | Normalmente | Sí (con prioridad fija) | Distintas políticas para distintos procesos | Complejo |
| **Multinivel con realimentación** | Sí | Se evita con envejecimiento | Muy flexible | Muy complejo de ajustar |
 
### H. Utilización de la CPU con multiprogramación (fórmula típica)
 
Si cada proceso pasa una fracción `p` de su tiempo esperando E/S, y hay `n` procesos en memoria (grado de multiprogramación), la **utilización de la CPU** aproximada es:
 
```
   Utilización = 1 − pⁿ
```
 
**Ejemplo:** `p = 0,8` (80 % del tiempo esperando E/S).
 
| n | 1 − 0,8ⁿ | Utilización |
|:-:|:-:|:-:|
| 1 | 1 − 0,8 | 20 % |
| 2 | 1 − 0,64 | 36 % |
| 4 | 1 − 0,4096 | 59 % |
| 10 | 1 − 0,1074 | 89,3 % |
 
**Moraleja:** más procesos en memoria suben la utilización, con rendimientos decrecientes.
 
### I. Procedimiento para resolver cualquier ejercicio de planificación
 
1. **Ordena** los procesos por llegada y escribe sus ráfagas.
2. Dibuja el **Gantt** avanzando en el tiempo. En cada instante de decisión (fin de proceso, llegada de proceso si es expulsivo, fin de quantum) mira **quién está listo** y aplica el criterio.
3. Anota el **instante de fin** de cada proceso.
4. Calcula **retorno = fin − llegada** y **espera = retorno − ráfaga**.
5. Haz las **medias**.
6. Comprueba: la suma de las ráfagas debe coincidir con el tiempo total ocupado (si no hay huecos de CPU libre).
 
<details>
<summary><b>Planificadores y algorítmos</b></summary>
 
* **¿Qué controla el planificador a largo plazo?** → **El grado de multiprogramación** (entrada de nuevos procesos al sistema). No asigna la CPU.
* **¿Qué hace el planificador a medio plazo?** → **Intercambiar procesos entre RAM y disco (*swapping*)**: suspender y reanudar.
* **¿A qué tiempo afectan los algoritmos de planificación de CPU?** → Exclusivamente al tiempo que el proceso pasa **en la cola de preparados** (nunca al tiempo de E/S ni al de ejecución).
* **Si en Round Robin un proceso recibe mucha menos CPU (por ejemplo, 5 % frente al 15 % del resto), ¿por qué?** → Porque **no agota su cuanto** con frecuencia (hace mucha E/S y se bloquea antes de acabarlo).
* **Si en Round Robin el cuanto Q es excesivamente pequeño:** → **Los cambios de contexto penalizan el rendimiento** (aumenta el tiempo de espera medio). Si Q tiende a infinito, degenera en **FCFS**.
* **Orden de menor a mayor sobrecarga en el SO:** → **FIFO → SRT → colas multinivel con realimentación**.
* **¿Cómo se evita la inanición en planificación por prioridades?** → Mediante **envejecimiento (*aging*)**.
* **¿Cuál debe ser la duración del cuanto respecto al reloj de hardware (3 GHz) y al reloj de interrupciones (250 Hz)?** → **Superior al periodo del reloj de interrupciones** (el cuanto es un múltiplo de los ticks de ese reloj).
* **¿Qué diferencia hay entre planificador (*scheduler*) y despachador (*dispatcher*)?** → El **planificador** *selecciona* qué proceso de la cola de preparados pasa a ejecución; el **despachador** *realiza* el cambio de contexto y le entrega la CPU (ambos se ejecutan en modo núcleo).
* **¿Qué clase de procesos favorece un algoritmo de prioridades inversamente proporcional al tiempo de CPU disfrutado recientemente?** → Las **aplicaciones interactivas** (ráfagas cortas de CPU y mucha E/S).
* **Si 3 procesos con ráfagas de 3, 6 y 10 ms tienen todos tiempo de espera = 0 ms en un monoprocesador, ¿por qué?** → Porque **han llegado en instantes diferentes** y nunca han coincidido esperando en la cola de preparados.
* **Con N procesos en la cola de preparados de Round Robin y cuanto Q, ¿cuánto tarda la CPU en atender al menos una vez a todos (peor caso)?** → **N × Q**. (Ojo: un proceso concreto espera como máximo (N − 1) × Q hasta volver a obtener la CPU.)
* **En Round Robin con 10 procesos de 5 ms, ¿qué provoca mayor tiempo de espera medio: Q = 1 ms o Q = 3 ms?** → **Q = 1 ms** (por los múltiples cambios de contexto y vueltas).
* **Colas multinivel SIN realimentación frente a CON realimentación:** → Sin realimentación, el proceso permanece en la misma cola toda su vida; con realimentación, puede **migrar de una cola a otra**.
* **En un sistema de tiempo real (por ejemplo, controlar una planta industrial), ¿qué magnitud hay que mantener siempre acotada?** → El **tiempo de respuesta**.
* **Una tarea T1 lleva ejecutadas 5 u.t. de 10 (le quedan 5) y llega T2 de 6 u.t. ¿Quién se ejecuta en SJF y en SRT?** → **Sigue T1 en ambos** (en SJF por no ser expropiativo; en SRT porque a T1 le quedan 5 < 6 u.t.).
 
**Afirmaciones trampa (todas FALSAS)**
 
- *"SJF puede aplicarse sin conocer la duración de las ráfagas"*: **FALSO**. Hay que conocerla o estimarla.
- *"Round Robin con quantum muy grande es igual que SJF"*: **FALSO**. Equivale a **FCFS**.
- *"FCFS puede producir inanición"*: **FALSO**. Todo proceso acaba obteniendo la CPU.
- *"El envejecimiento reduce la prioridad de los procesos antiguos"*: **FALSO**. La **sube**.
- *"El planificador a corto plazo se ejecuta con poca frecuencia"*: **FALSO**. Es el que más se ejecuta.
- *"El despachador decide qué proceso se ejecuta"*: **FALSO**. Eso lo decide el planificador. El despachador le **entrega la CPU**.
- *"SRTF es no expulsivo"*: **FALSO**. Es la versión **expulsiva** de SJF.
- *"Un quantum muy pequeño en RR mejora siempre el rendimiento"*: **FALSO**. Aumenta la sobrecarga por cambios de contexto.
- *"Los procesos limitados por E/S tienen ráfagas de CPU largas"*: **FALSO**. Las tienen **cortas**.
 
</details>
 
---
 
 
 
 
---
 
# PARTE III: SISTEMAS DE FICHEROS, E/S Y DISCOS
 
Peso aproximado en el examen: **~20 %** (5 a 6 preguntas de un test de 25 a 30).
 
Es el bloque más **rentable**: casi todo son preguntas de teoría con respuestas muy repetidas (inodos, enlaces, `unlink`, RAID, DMA, SPOOLing) más un par de cálculos sencillos (tamaño máximo de fichero, cilindros recorridos, tiempo de acceso a disco).
 
---
 
## Índice de la Parte III
 
- 3.1. Asignación de espacio (contigua, enlazada, FAT e indexada) y gestión del espacio libre
- 3.2. Sistema de ficheros UNIX: inodos, enlaces y coherencia (`unlink`)
- 3.3. Subsistemas de E/S (buffering, caché, SPOOLing, DMA), discos y RAID
 
---
---
 
## 3.1. Asignación de espacio en disco
 
### A. Conceptos previos
 
- Un **fichero** es una colección de información relacionada, con un nombre, guardada en almacenamiento secundario.
- El disco se divide en **bloques** de tamaño fijo (también llamados **clusters** en FAT). Un bloque es la **unidad mínima de asignación**.
- Un fichero ocupa siempre un **número entero de bloques**. Por eso hay **fragmentación interna en el último bloque** (de media, medio bloque por fichero).
 
**Atributos típicos de un fichero:** nombre, tipo, ubicación, tamaño, protección (permisos), propietario, fechas de creación, modificación y acceso.
 
**Métodos de acceso**
 
| Método | Descripción |
|:--|:--|
| **Secuencial** | Se lee en orden, registro tras registro (como una cinta). |
| **Directo (aleatorio)** | Se puede saltar a cualquier bloque (`read n`). |
| **Indexado** | Un índice permite localizar el registro y luego se accede directamente. |
 
**Tamaño de bloque: compromiso**
 
| Bloque **grande** | Bloque **pequeño** |
|:--|:--|
| Más rendimiento en transferencias grandes | Menos desperdicio por fragmentación interna |
| Más **fragmentación interna** | Más bloques por fichero, más metadatos |
| Menos bloques que gestionar | Más accesos a disco |
 
### B. Asignación contigua
 
Cada fichero ocupa **un conjunto de bloques consecutivos** en el disco. La entrada de directorio guarda **bloque inicial** y **longitud**.
 
```
   Disco:  0   1   2   3   4   5   6   7   8   9  10  11
         ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐
         │ A │ A │ A │   │ B │ B │   │   │ C │ C │ C │ C │
         └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘
 
   Directorio:   A: inicio 0, longitud 3
                 B: inicio 4, longitud 2
                 C: inicio 8, longitud 4
```
 
| Ventajas | Inconvenientes |
|:--|:--|
| Acceso **secuencial y directo muy rápido** (mínimos movimientos de la cabeza del disco) | **Fragmentación externa** (huecos libres dispersos) |
| Implementación muy sencilla | Hay que **conocer el tamaño final** del fichero al crearlo |
| Localizar el bloque `k` es inmediato: `inicio + k` | **Difícil que el fichero crezca** (puede no haber hueco contiguo) |
| | Se necesita **compactar** de vez en cuando |
 
- Se usa en medios de solo lectura (CD-ROM) y, en forma de **extents** (varios tramos contiguos), en sistemas modernos.
- Para elegir hueco se pueden usar los mismos criterios que en memoria: primer, mejor y peor ajuste.
 
### C. Asignación enlazada
 
Cada fichero es una **lista enlazada de bloques**, que pueden estar **dispersos por el disco**. Cada bloque contiene un **puntero al siguiente**. El directorio guarda el primer bloque (y a veces el último).
 
```
   Directorio: F ──▶ bloque 9
 
   bloque 9 ──▶ bloque 16 ──▶ bloque 1 ──▶ bloque 10 ──▶ bloque 25 ──▶ fin
   [datos|→16]  [datos|→1]    [datos|→10]  [datos|→25]   [datos|fin]
```
 
| Ventajas | Inconvenientes |
|:--|:--|
| **No hay fragmentación externa** | **Acceso directo muy lento**: para llegar al bloque `k` hay que recorrer los `k` anteriores |
| El fichero **puede crecer** fácilmente | Cada bloque **pierde espacio** con el puntero (por ejemplo 4 B de cada 512 B) |
| No hace falta saber el tamaño al crear | **Poco fiable**: si se pierde un puntero, se pierde el resto del fichero |
| | Cada bloque requiere un **acceso a disco** distinto (muchos movimientos de cabeza) |
 
**Cálculo típico.** Bloque de 512 B con puntero de 4 B → **508 B de datos útiles** por bloque.
 
**Accesos para leer el bloque lógico `k`** (empezando en 0) en asignación enlazada: **`k + 1` accesos a disco** (se leen todos los anteriores).
 
Para reducir la sobrecarga se agrupan bloques en **clusters** (por ejemplo 4 bloques por cluster): menos punteros, pero más fragmentación interna.
 
### D. Tabla de asignación de ficheros (FAT)
 
Variante de la asignación enlazada en la que **los punteros se sacan de los bloques de datos y se guardan en una tabla** al principio del volumen: la **FAT**. Tiene **una entrada por cada bloque (cluster) del disco**.
 
```
   FAT (en memoria)                          Disco
   entrada │ valor                          ┌────────────┐
   ────────┼──────                          │ bloque 217 │ datos de F
      217  │  618                           │ bloque 618 │ datos de F
      339  │  EOF                           │ bloque 339 │ datos de F
      618  │  339                           └────────────┘
      ...  │  0  = libre
                                   El fichero F empieza en 217: 217 → 618 → 339 → EOF
```
 
Valores especiales de una entrada: **libre** (0), **siguiente bloque**, **fin de fichero (EOF)**, **bloque defectuoso**.
 
| Ventajas | Inconvenientes |
|:--|:--|
| Los bloques de datos **se aprovechan enteros** (sin punteros dentro) | La FAT debe estar **en memoria** para ser eficiente, y puede ser **grande** |
| Con la FAT en memoria, el **acceso directo es rápido**: se sigue la cadena **en RAM**, y solo se hace **1 acceso a disco** para el dato | Si se pierde o se corrompe la FAT, se pierde el sistema de ficheros (por eso se guardan copias) |
| La FAT también sirve para **gestionar el espacio libre** (entradas a 0) | Sigue habiendo movimientos de cabeza al leer un fichero fragmentado |
 
**Tamaño de la FAT** = nº de bloques (clusters) × tamaño de la entrada.
 
**Ejemplo:** disco de 1 GiB, cluster de 4 KiB, entrada de 4 B (FAT32).
- Nº de clusters = 2³⁰ / 2¹² = 2¹⁸ = **262 144**.
- Tamaño = 262 144 × 4 B = **1 MiB**.
 
El **tamaño de la entrada limita el nº máximo de bloques**: con entradas de `n` bits se direccionan 2ⁿ bloques (FAT16: 65 536; FAT32 usa 28 bits útiles).
 
### E. Asignación indexada
 
Cada fichero tiene un **bloque de índice** que contiene **la lista de los bloques de datos** del fichero. El directorio apunta al bloque de índice.
 
```
   Directorio: F ──▶ bloque de índice (19)
 
   Bloque de índice 19:             Disco
   ┌────────┐                  ┌──────────┐
   │ 9      │ ───────────────▶│ bloque 9 │
   │ 16     │ ───────────────▶│ bloque 16│
   │ 1      │ ───────────────▶│ bloque 1 │
   │ 10     │ ───────────────▶│ bloque 10│
   │ -1     │  (sin usar)      └──────────┘
   └────────┘
```
 
| Ventajas | Inconvenientes |
|:--|:--|
| **Acceso directo eficiente** (basta leer el índice y luego el bloque) | **Sobrecarga del bloque de índice**, incluso para ficheros diminutos (un fichero de 1 bloque necesita 2) |
| **Sin fragmentación externa** | El **tamaño máximo del fichero** queda limitado por lo que quepa en el índice |
| Facilita el crecimiento del fichero | Se necesita un esquema especial para ficheros grandes |
 
**Tamaño máximo con un único bloque de índice** = (tamaño de bloque / tamaño del puntero) × tamaño de bloque.
Con bloque de 4 KiB y puntero de 4 B: 1024 punteros × 4 KiB = **4 MiB**.
 
**Esquemas para ficheros grandes**
 
| Esquema | Idea |
|:--|:--|
| **Enlazado** | El último puntero del bloque de índice apunta a otro bloque de índice. |
| **Multinivel** | Un bloque de índice de primer nivel apunta a bloques de índice de segundo nivel, que apuntan a los datos. |
| **Combinado (UNIX)** | Parte de los punteros son directos y otros son indirectos (simple, doble, triple). Es el esquema del **inodo** (apartado 3.2). |
 
### F. Comparativa final
 
| | **Contigua** | **Enlazada** | **FAT** | **Indexada** |
|:--|:--|:--|:--|:--|
| Acceso secuencial | Excelente | Bueno | Bueno | Bueno |
| Acceso directo | **Excelente** | **Muy malo** | Bueno (con FAT en memoria) | **Bueno** |
| Fragmentación externa | **Sí** | No | No | No |
| Crecimiento del fichero | **Difícil** | Fácil | Fácil | Fácil |
| Sobrecarga | Ninguna | Puntero en cada bloque | FAT en memoria | Bloque de índice |
| Fiabilidad | Alta | **Baja** (un puntero roto) | Depende de la FAT | Depende del índice |
| Accesos al disco para leer el bloque `k` (sin cachés) | 1 | `k + 1` | 1 (FAT en RAM) | 2 (índice + dato) |
 
### G. Gestión del espacio libre
 
| Método | Descripción | Observaciones |
|:--|:--|:--|
| **Mapa de bits (bit vector)** | 1 bit por bloque: 1 = libre, 0 = ocupado (o al revés, según convenio). | Sencillo y permite hallar bloques contiguos con facilidad. Ocupa espacio. |
| **Lista enlazada de bloques libres** | Cada bloque libre apunta al siguiente libre. | No desperdicia espacio, pero recorrerla es lento. |
| **Agrupación (grouping)** | El primer bloque libre guarda las direcciones de `n` bloques libres; el último apunta a otro igual. | Encuentra muchos bloques libres de golpe. |
| **Contador (counting)** | Se guarda (dirección inicial, número de bloques consecutivos libres). | Eficiente si el espacio libre es contiguo. |
 
**Ejemplo (mapa de bits):** disco de 1 TiB con bloques de 4 KiB.
- Nº de bloques = 2⁴⁰ / 2¹² = 2²⁸.
- Mapa = 2²⁸ bits = 2²⁵ bytes = **32 MiB**.
 
### H. Directorios
 
Un **directorio** es un fichero especial que contiene **entradas** que relacionan nombres con ficheros.
 
| Estructura | Descripción | Problema |
|:--|:--|:--|
| **Un nivel** | Un único directorio para todos los usuarios. | Conflictos de nombres. No hay agrupación. |
| **Dos niveles** | Un directorio por usuario. | No permite estructurar dentro de cada usuario. |
| **Árbol** | Directorios dentro de directorios. Hay **ruta absoluta** y **relativa**. Es la estructura habitual. | Un fichero solo está en un sitio. |
| **Grafo acíclico** | Permite **compartir** ficheros y directorios mediante enlaces. | Hay que evitar ciclos y controlar el borrado. |
| **Grafo general** | Permite ciclos. | Los ciclos complican recorridos y recolección de basura. |
 
<details>
<summary>Preguntas trampa de examen (3.1)</summary>
 
**Preguntas y respuestas rápidas**
 
* **¿Qué método necesita más accesos a disco para leer el bloque de en medio de un archivo grande?** → **Asignación enlazada simple** (hay que recorrer todos los bloques anteriores). El que menos: **contigua**.
* **¿Qué sistema de ficheros NO necesita mapa de bits para el espacio libre?** → **FAT** (la propia tabla FAT marca los bloques libres y ocupados).
* **¿De qué depende el tamaño de la FAT?** → Es **proporcional al tamaño del disco** (una entrada por cada bloque del disco, no por número de archivos).
* **¿Qué método de asignación en disco es más sensible a la fragmentación externa del espacio libre?** → La **asignación contigua**.
* **¿Qué método necesita menos accesos a disco en promedio para acceso directo?** → La **asignación contigua** (1 solo acceso).
* **Si se daña físicamente el primer bloque de datos de un archivo, ¿en qué sistema tiene peores consecuencias?** → En la **asignación enlazada** (se pierde el puntero al resto de la cadena).
* **¿Por qué la lectura secuencial es más rápida en asignación contigua que en indexada?** → Porque **se reducen los desplazamientos de la cabeza lectora/escritora** (bloques en pistas adyacentes).
* **¿Para qué se emplean los mapas de bits (*bitmaps*) y cuánto ocupan?** → Para registrar **qué bloques del disco están libres**; ocupan **tantos bits como bloques tenga el disco**.
 
</details>
 
---
---
 
## 3.2. Sistema de ficheros UNIX: inodos, enlaces y coherencia
 
### A. El inodo (i-node)
 
Cada fichero en UNIX está representado por un **inodo**: una estructura de datos en disco con **toda la información del fichero, excepto su nombre**.
 
```
   INODO
   ┌─────────────────────────────────────────┐
   │ Tipo de fichero y permisos (rwx)        │
   │ Propietario (UID) y grupo (GID)         │
   │ Tamaño en bytes                         │
   │ Fechas: acceso, modificación, cambio    │
   │ Contador de enlaces (nº de nombres)     │
   │ Punteros a bloques de datos:            │
   │   ├─ 12 punteros directos               │
   │   ├─ 1 puntero indirecto simple         │
   │   ├─ 1 puntero indirecto doble          │
   │   └─ 1 puntero indirecto triple         │
   └─────────────────────────────────────────┘
```
 
> **MUY IMPORTANTE (pregunta recurrente):** el **nombre del fichero NO está en el inodo**. Está en la **entrada de directorio**. Por eso un mismo fichero (un inodo) puede tener varios nombres.
 
**Qué guarda un directorio en UNIX:** una lista de pares **(nombre, número de inodo)**.
 
```
   Directorio /home/ana:
   ┌───────────────┬────────────┐
   │ nombre        │ nº de inodo│
   ├───────────────┼────────────┤
   │ .             │ 120        │   (él mismo)
   │ ..            │ 50         │   (su padre)
   │ apuntes.txt   │ 301        │
   │ foto.png      │ 302        │
   └───────────────┴────────────┘
```
 
### B. Estructura de punteros del inodo
 
```
INODO (Ficha del archivo)
┌───────────────────────────────────┐
│ Metadatos (tamaño, permisos, etc) │
├───────────────────────────────────┤
│ 1. Directos (12 punteros)         │ ──► [ DATOS ]
├───────────────────────────────────┤
│ 2. Indirecto Simple               │ ──► [ Índice ] ──► [ DATOS ]
├───────────────────────────────────┤
│ 3. Indirecto Doble                │ ──► [ Índice ] ──► [ Índice ] ──► [ DATOS ]
├───────────────────────────────────┤
│ 4. Indirecto Triple               │ ──► [ Índice ] ──► [ Índice ] ──► [ Índice ] ──► [ DATOS ]
└───────────────────────────────────┘
```
 
#### Cálculo del tamaño máximo de un fichero
 
Sean `B` = tamaño de bloque y `P` = tamaño de un puntero. Cada bloque de punteros contiene **`N = B / P`** punteros.
 
| Nivel | Nº de bloques de datos | 
|:--|:--|
| 12 directos | 12 |
| Indirecto simple | N |
| Indirecto doble | N² |
| Indirecto triple | N³ |
 
**Tamaño máximo = (12 + N + N² + N³) × B**
 
**Ejemplo:** `B` = 4 KiB, `P` = 4 B → `N` = 1024.
 
| Nivel | Bloques | Tamaño que cubre |
|:--|:-:|:--|
| 12 directos | 12 | 12 × 4 KiB = **48 KiB** |
| Simple | 1 024 | 1 024 × 4 KiB = **4 MiB** |
| Doble | 1 024² = 1 048 576 | 1 048 576 × 4 KiB = **4 GiB** |
| Triple | 1 024³ = 1 073 741 824 | 1 073 741 824 × 4 KiB = **4 TiB** |
 
Tamaño máximo total ≈ **4 TiB + 4 GiB + 4 MiB + 48 KiB ≈ 4,004 TiB**, en concreto 4 402 345 721 856 bytes.
 
Sin el nivel triple: (12 + 1 024 + 1 048 576) × 4 KiB ≈ **4,004 GiB**.
Solo directos + simple: (12 + 1 024) × 4 KiB = **4 144 KiB ≈ 4,05 MiB**.
 
> **Trucos de examen:**
> - Si cambia el tamaño de bloque, **cambia N** (y todo se recalcula).
> - Si el enunciado indica un **número distinto de punteros directos**, sustituye el 12.
> - Si piden "el mayor fichero que no necesita indirección triple", **no sumes N³**.
 
#### Accesos a disco para leer un byte (con el inodo ya en memoria)
 
| Dónde está el byte | Accesos a disco |
|:--|:-:|
| En un bloque **directo** | **1** (el bloque de datos) |
| En el indirecto **simple** | **2** (bloque de punteros + datos) |
| En el indirecto **doble** | **3** |
| En el indirecto **triple** | **4** |
 
Los ficheros **pequeños** se acceden **muy rápido**, y por eso el esquema funciona tan bien, ya que la inmensa mayoría de los ficheros son pequeños.
 
### C. Resolución de un nombre de ruta
 
Para llegar a `/home/ana/apuntes.txt` el sistema recorre la ruta componente a componente:
 
```
   1. Leer el inodo de "/" (el inodo raíz es conocido, normalmente el nº 2)
   2. Leer los bloques de datos de "/"  → buscar "home" → nº de inodo
   3. Leer el inodo de "home"
   4. Leer los datos de "home"          → buscar "ana"
   5. Leer el inodo de "ana"
   6. Leer los datos de "ana"           → buscar "apuntes.txt"
   7. Leer el inodo de "apuntes.txt"
   8. Leer sus bloques de datos
```
 
Cada componente de la ruta cuesta al menos **un acceso al inodo y otro al directorio**. Por eso existe la **caché de nombres/inodos**.
 
### D. Enlaces (links)
 
#### Enlace físico (hard link): `ln origen destino`
 
Una **nueva entrada de directorio que apunta al MISMO inodo**.
 
```
   Directorio A:  "informe"  ──┐
                               ├──▶  INODO 301  (contador de enlaces = 2) ──▶ datos
   Directorio B:  "copia"    ──┘
```
 
- El inodo guarda un **contador de enlaces** (número de nombres que apuntan a él).
- Ambos nombres son **totalmente equivalentes**: no hay "original" y "copia".
- **No puede cruzar sistemas de ficheros distintos** (los números de inodo solo son válidos dentro de su propio sistema).
- **No suele permitirse sobre directorios** (para evitar ciclos).
- **No ocupa un inodo nuevo**: solo añade una entrada de directorio.
 
#### Enlace simbólico (soft link): `ln -s origen destino`
 
Es un **fichero especial con su propio inodo** cuyo contenido es **la ruta** del fichero destino.
 
```
   "acceso" ──▶ INODO 410 (tipo: enlace simbólico) ── contiene el texto "/home/ana/informe"
                                                            │
                                  (se resuelve la ruta) ────┘
                                                            ▼
                                                    "informe" ──▶ INODO 301
```
 
- **Puede cruzar sistemas de ficheros**, y puede apuntar a **directorios**.
- Puede quedar **colgante (dangling)** si el destino se borra: el enlace sigue existiendo, pero apunta a la nada.
- **Tiene su propio inodo** y no modifica el contador de enlaces del destino.
 
#### Comparativa
 
| | **Enlace físico** | **Enlace simbólico** |
|:--|:--|:--|
| Qué es | Otro **nombre** para el mismo inodo | Un **fichero** que contiene una **ruta** |
| Inodo propio | **No** (comparte el del original) | **Sí** |
| Cruza sistemas de ficheros | **No** | **Sí** |
| Sobre directorios | Normalmente **no** | **Sí** |
| Si se borra el original | El fichero **sigue existiendo** si queda algún otro enlace | Se queda **colgante** |
| Afecta al contador de enlaces | **Sí** (lo incrementa) | **No** |
 
### E. La llamada `unlink` y la coherencia
 
`unlink(nombre)` **elimina una entrada de directorio** y **decrementa el contador de enlaces** del inodo. El fichero (inodo y bloques de datos) **solo se libera de verdad cuando se cumplen DOS condiciones a la vez**:
 
1. El **contador de enlaces llega a 0**.
2. **Ningún proceso lo tiene abierto.**
 
```
   Contador de enlaces = 2          unlink("f")           Contador = 1
   nombres: f, g           ─────────────────────▶   nombres: g   (el fichero SIGUE existiendo)
 
   Contador = 1             unlink("g")           Contador = 0
   nombres: g              ─────────────────────▶  y nadie lo tiene abierto → SE LIBERAN inodo y bloques
```
 
> `rm` en UNIX **no borra** un fichero: llama a `unlink`.
 
#### Ejemplo completo
 
```
   $ echo hola > f          # f: inodo 301, enlaces = 1
   $ ln f g                 # hard link: f y g → inodo 301, enlaces = 2
   $ ln -s f s              # s: inodo nuevo con la ruta "f", enlaces(301) sigue = 2
   $ rm f                   # unlink f → enlaces = 1. El contenido sigue accesible por g.
   $ cat g                  # funciona: imprime "hola"
   $ cat s                  # ERROR: s apunta a la ruta "f", que ya no existe (enlace colgante)
   $ rm g                   # enlaces = 0 → se libera el fichero
```
 
#### Ficheros abiertos
 
Si un proceso tiene un fichero abierto y otro hace `unlink`, **el fichero sigue existiendo y el proceso puede seguir leyéndolo y escribiéndolo**. Los datos **se liberan cuando se cierra** el último descriptor. (Es el mecanismo típico de los **ficheros temporales**.)
 
#### Contador de enlaces de un directorio
 
Un directorio nuevo y vacío tiene **2 enlaces**: su entrada en el padre y su propia entrada `.`. Cada **subdirectorio** que se le cree añade **1** (por su entrada `..`).
 
> **Contador de enlaces de un directorio = 2 + número de subdirectorios**.
 
### F. Coherencia del sistema de ficheros
 
Los sistemas de ficheros mantienen estructuras en **memoria** (cachés de bloques e inodos) que se **escriben a disco más tarde**. Si el sistema **cae** antes de volcar los cambios, quedan **inconsistencias**:
 
- Bloques marcados como libres pero asignados a un fichero (o al revés).
- Contador de enlaces que no coincide con el número real de entradas de directorio.
- Inodos que no tienen ninguna entrada de directorio.
 
**Soluciones**
 
| Mecanismo | Cómo funciona |
|:--|:--|
| **Comprobador (`fsck`)** | Recorre todo el sistema de ficheros tras una caída y repara las inconsistencias. Es lento en discos grandes. |
| **Journaling (registro por diario)** | Antes de modificar las estructuras, se anota la operación en un **diario (log)**. Tras una caída basta **repetir o deshacer** lo anotado: recuperación rápida. |
| **`sync`** | Fuerza el volcado de las cachés a disco. |
 
### G. Permisos UNIX (resumen)
 
Tres bloques de tres bits: **propietario**, **grupo**, **otros**. Cada bloque: `r` (lectura = 4), `w` (escritura = 2), `x` (ejecución = 1).
 
```
   -  rwx  r-x  r--      →  tipo "-" (fichero), propietario rwx (7), grupo r-x (5), otros r-- (4)
   Octal: 754
```
 
En un **directorio**, `r` permite **listar** sus entradas, `w` permite **crear/borrar** entradas y `x` permite **atravesarlo** (acceder a lo que hay dentro).
 
<details>
<summary><b>Inodos y enlaces</b></summary>
 
**Preguntas y respuestas rápidas**
 
* **¿Dónde se guarda el nombre de un fichero en UNIX?** → **En la entrada del directorio** (junto al número de i-nodo), **NUNCA dentro del i-nodo**.
* **¿Qué operación en UNIX NO consume un nuevo i-nodo?** → La creación de un **enlace duro (*hard link*)** (apunta al mismo i-nodo; el enlace simbólico sí gasta un i-nodo nuevo).
* **Caso `unlink` con fallo eléctrico: hay MÁS entradas de directorio que el contador del i-nodo.** → **Incoherencia grave:** al borrar algunas entradas el contador llega a 0 y **se liberan los bloques de datos mientras aún quedan entradas apuntando al fichero**.
* **Caso contrario: hay MENOS entradas de directorio que el contador del i-nodo.** → **Incoherencia:** al borrar todas las entradas el contador nunca llega a 0 y **se desperdician bloques** (no se pueden liberar).
* **¿Los punteros directos del i-nodo se usan solo para ficheros pequeños?** → **FALSO.** Se usan **siempre** para los primeros bloques de *cualquier* fichero (grande o pequeño).
* **En UNIX, ¿qué información SÍ se puede saber mirando solo el i-nodo?** → Sus atributos, tamaño, bloques de datos y **el número de enlaces físicos (duros)** (NUNCA el nombre del fichero ni el directorio donde está).
* **¿En asignación indexada tipo UNIX existe fragmentación externa?** → **NO**, la elimina.
* **¿Por qué UNIX usa varios niveles de indexación (directos, indirecto simple, doble, triple)?** → Para **manejar de forma eficiente ficheros de gran tamaño** con un i-nodo de tamaño fijo.
 
**Afirmaciones trampa (todas FALSAS)**
 
- *"El inodo contiene el nombre del fichero"*: **FALSO**. Está en el directorio.
- *"Un enlace simbólico comparte el inodo del original"*: **FALSO**. Tiene uno propio.
- *"Un enlace físico puede apuntar a un fichero de otra partición"*: **FALSO**.
- *"Al borrar con `rm` el fichero se elimina siempre"*: **FALSO**. Solo se decrementa el contador; si hay más enlaces, sigue existiendo.
- *"Al borrar el original, el enlace físico queda colgante"*: **FALSO**. Es el **simbólico** el que queda colgante.
- *"Si hay un proceso con el fichero abierto, `unlink` lo destruye al instante"*: **FALSO**. Se libera al cerrarse.
- *"Un enlace simbólico incrementa el contador de enlaces del fichero"*: **FALSO**.
 
</details>
 
---
---
 
## 3.3. Subsistemas de E/S, discos y RAID
 
### A. Hardware de E/S y modos de transferencia
 
Un dispositivo se conecta mediante un **controlador**, con **registros** (estado, control, datos) a los que accede la CPU.
 
```
    ┌─────┐      ┌─────────┐       ┌──────────────┐      ┌─────────────┐
    │ CPU │◀──▶│  BUS    │◀───▶│ CONTROLADOR  │◀──▶│ DISPOSITIVO │
    └─────┘      │         │       │ (registros)  │      └─────────────┘
    ┌─────┐      │         │       └──────────────┘
    │ RAM │◀──▶│         │
    └─────┘      └─────────┘
```
 
#### Tres formas de hacer E/S
 
| Técnica | Cómo funciona | Observaciones |
|:--|:--|:--|
| **E/S programada (polling, espera activa)** | La CPU **consulta repetidamente** el registro de estado del dispositivo hasta que esté listo. | Sencilla. **Desperdicia CPU** (espera activa). |
| **E/S por interrupciones** | La CPU lanza la operación y **sigue trabajando**; el dispositivo **interrumpe** al terminar. | La CPU se libera durante la espera, pero **cada dato** (byte o palabra) puede provocar una interrupción. |
| **DMA (acceso directo a memoria)** | Un **controlador de DMA** transfiere **bloques enteros** entre el dispositivo y la memoria **sin pasar por la CPU**. Interrumpe **una sola vez al final**. | Ideal para grandes volúmenes (discos). |
 
#### Pasos de una transferencia con DMA
 
```
   1. La CPU programa el controlador de DMA:
        - dirección de memoria,  - nº de bytes,  - sentido (leer o escribir)
   2. El controlador de DMA pide al dispositivo que transfiera los datos
   3. El dispositivo envía los datos; el DMA los escribe DIRECTAMENTE en memoria
        (la CPU puede hacer otras cosas)
   4. Se actualiza la dirección y se decrementa el contador hasta llegar a 0
   5. Al terminar, el DMA INTERRUMPE a la CPU UNA SOLA VEZ
```
 
- Mientras el DMA usa el bus, la CPU puede quedarse sin acceso a memoria durante algunos ciclos: **robo de ciclo (cycle stealing)**.
- Ventaja clave: **una interrupción por bloque**, no una por byte.
 
### B. Capas del software de E/S
 
```
   ┌─────────────────────────────────────┐
   │ Software de nivel de usuario        │  bibliotecas, spooling
   ├─────────────────────────────────────┤
   │ Software independiente del          │  nombres, protección, buffering,
   │ dispositivo (parte del SO)          │  asignación, caché, planificación
   ├─────────────────────────────────────┤
   │ Manejadores de dispositivo (drivers)│  específicos de cada dispositivo
   ├─────────────────────────────────────┤
   │ Manejadores de interrupciones       │
   ├─────────────────────────────────────┤
   │ HARDWARE                            │
   └─────────────────────────────────────┘
```
 
- El **driver** traduce las peticiones genéricas del SO a órdenes concretas del controlador.
- El **manejador de interrupciones** atiende la interrupción, avisa al driver y despierta al proceso bloqueado.
 
### C. Servicios del subsistema de E/S
 
#### Buffering (almacenamiento intermedio)
 
Un **buffer** es una zona de memoria que guarda datos **mientras se transfieren** entre dos entidades.
 
**Motivos para usarlo**
1. **Diferencia de velocidad** entre productor y consumidor (por ejemplo, módem lento y disco).
2. **Diferencia de tamaño de transferencia** (se acumula un bloque entero antes de escribirlo).
3. **Mantener la "semántica de copia"**: lo que se escribe es lo que había en el instante de la llamada, aunque el programa modifique después su variable.
 
| Tipo | Descripción |
|:--|:--|
| **Buffer simple** | Un solo buffer: mientras se llena (E/S), no se puede vaciar. |
| **Doble buffer** | Dos buffers: uno se llena mientras el otro se vacía. **Solapa** E/S y procesamiento. |
| **Buffer circular** | Varios buffers en anillo, para un productor y un consumidor con ritmos irregulares. |
 
#### Caché (cache)
 
Una **caché** es una zona de memoria rápida con **una COPIA de datos** que ya existen en otro sitio más lento. El acceso a la copia es más rápido.
 
| | **Buffer** | **Caché** |
|:--|:--|:--|
| Contenido | Puede ser la **única copia** de los datos | Siempre es una **copia** de un dato que existe en otro sitio |
| Objetivo | Adaptar velocidades / tamaños, o garantizar la semántica de copia | **Acelerar** accesos repetidos |
 
#### SPOOLing
 
**SPOOL** = *Simultaneous Peripheral Operations On-Line*. Es un **buffer en disco** para dispositivos **que no admiten el uso intercalado** de varios procesos (el ejemplo clásico es la **impresora**).
 
```
   Proceso A ──┐                                      ┌──────────────┐
   Proceso B ──┼──▶ [ COLA EN DISCO (spool) ] ─────▶│ IMPRESORA    │
   Proceso C ──┘    los trabajos se guardan           └──────────────┘
                    y se imprimen UNO A UNO por un
                    proceso especial (demonio de spool)
```
 
- Cada proceso "imprime" en un **fichero del spool** y sigue trabajando. No espera a la impresora.
- Un **demonio** va tomando los trabajos y los envía de uno en uno al dispositivo.
- Evita que las **salidas de dos procesos se mezclen** en un dispositivo no compartible.
- Es una forma de **convertir un dispositivo dedicado en uno virtualmente compartido**.
 
#### Planificación de E/S, reserva de dispositivos y manejo de errores
 
- **Planificación de E/S:** ordenar las peticiones pendientes de cada dispositivo (en discos: algoritmos de planificación de disco).
- **Reserva de dispositivos:** conceder uso exclusivo de un dispositivo a un proceso (con cuidado, porque puede provocar **interbloqueos**).
- **Manejo de errores:** reintentos ante fallos transitorios, y códigos de error al proceso si el fallo persiste.
 
### D. Estructura física del disco duro
 
```
              Plato (platter)             Vista lateral:
           ┌────────────────────┐
           │    ┌──────────┐    │         cabezas      ┌─ pista (track)
           │    │  ┌────┐  │    │         ▼            │
           │    │  │eje │  │    │      ═══╪═══   plato 1
           │    │  └────┘  │    │      ═══╪═══   plato 2    ← cilindro =
           │    └──────────┘    │      ═══╪═══   plato 3      todas las pistas
           └────────────────────┘                             a la misma distancia
                                                              del eje
   Pista: anillo concéntrico.  Sector: porción de una pista (unidad mínima de E/S).
```
 
- **Plato:** disco magnético. Cada cara tiene una **cabeza** de lectura/escritura.
- **Pista:** circunferencia concéntrica. **Sector:** fracción de pista (típicamente 512 B o 4 KiB).
- **Cilindro:** conjunto de pistas que están a la misma distancia del eje en todos los platos. **Todas las cabezas se mueven a la vez.**
 
### E. Tiempo de acceso a un disco
 
```
   T_acceso = T_búsqueda + T_latencia_rotacional + T_transferencia
```
 
| Componente | Qué es | Cómo se calcula |
|:--|:--|:--|
| **Búsqueda (seek)** | Mover el brazo hasta el cilindro correcto | Dato del enunciado (media o por cilindro) |
| **Latencia rotacional** | Esperar a que el sector llegue bajo la cabeza | **Media = media vuelta** = ½ · (60 / RPM) |
| **Transferencia** | Leer o escribir los datos | (bytes a transferir / bytes por pista) × tiempo de una vuelta |
 
**Ejemplo.** Disco a **7200 RPM**, búsqueda media **9 ms**, **500 sectores** por pista, sector de 512 B. Se leen **4 KiB** (8 sectores).
 
- Una vuelta: 60 / 7200 = **8,33 ms**.
- Latencia rotacional media: 8,33 / 2 = **4,17 ms**.
- Transferencia: (8 / 500) · 8,33 = **0,13 ms**.
- **T_acceso = 9 + 4,17 + 0,13 ≈ 13,3 ms.**
 
> En un disco tradicional **dominan la búsqueda y la latencia rotacional** (movimientos mecánicos). La transferencia es casi despreciable. Por eso importa **reducir el movimiento de la cabeza**.
 
### F. Planificación de disco
 
El objetivo es **minimizar el movimiento del brazo (la búsqueda)**. Se evalúan contando los **cilindros recorridos**.
 
**Ejemplo clásico** (disco de **200 cilindros**, numerados de 0 a 199). Cola de peticiones, en orden de llegada:
 
```
   98, 183, 37, 122, 14, 124, 65, 67          Cabeza inicialmente en el cilindro 53
```
 
#### 1) FCFS (primero en llegar, primero en servirse)
 
Orden: 53 → 98 → 183 → 37 → 122 → 14 → 124 → 65 → 67.
 
| Tramo | Distancia |
|:--|:-:|
| 53 → 98 | 45 |
| 98 → 183 | 85 |
| 183 → 37 | 146 |
| 37 → 122 | 85 |
| 122 → 14 | 108 |
| 14 → 124 | 110 |
| 124 → 65 | 59 |
| 65 → 67 | 2 |
| **Total** | **640 cilindros** |
 
Justo, pero con muchos vaivenes.
 
#### 2) SSTF (menor tiempo de búsqueda primero)
 
Siempre se atiende la petición **más cercana a la posición actual**.
 
Orden: 53 → 65 → 67 → 37 → 14 → 98 → 122 → 124 → 183. **Total = 236 cilindros.**
 
- Reduce mucho el recorrido.
- **Puede producir inanición**: las peticiones lejanas pueden esperar indefinidamente si siguen llegando peticiones cercanas.
- Es una variante de SJF.
 
#### 3) SCAN (algoritmo del ascensor)
 
El brazo **se mueve en un sentido atendiendo todo lo que encuentra, llega hasta el extremo del disco, y entonces invierte el sentido**.
 
Si va **hacia el cilindro 0** primero: 53 → 37 → 14 → **0** → 65 → 67 → 98 → 122 → 124 → 183.
**Total = 53 + 183 = 236 cilindros.**
 
Si va **hacia el 199** primero: 53 → 65 → 67 → 98 → 122 → 124 → 183 → **199** → 37 → 14.
**Total = 146 + 185 = 331 cilindros.**
 
> En SCAN el brazo **llega siempre hasta el final físico** del disco (cilindro 0 o 199), aunque no haya peticiones allí.
 
#### 4) C-SCAN (SCAN circular)
 
Solo **atiende en un sentido**. Al llegar al extremo, **vuelve directamente al otro extremo sin atender nada**, y empieza de nuevo. Da **tiempos de espera más uniformes**.
 
Hacia arriba: 53 → 65 → 67 → 98 → 122 → 124 → 183 → **199** → (salto) **0** → 14 → 37.
 
| Convenio | Total |
|:--|:-:|
| Contando el **recorrido de vuelta** (199 → 0) | 146 + 199 + 37 = **382** |
| **Sin** contar el salto de vuelta | 146 + 37 = **183** |
 
El convenio depende del enunciado o del profesor. Lee con cuidado qué se pide contar.
 
#### 5) LOOK y C-LOOK
 
Son las versiones **prácticas** de SCAN y C-SCAN: el brazo **solo llega hasta la última petición** en cada sentido, **no hasta el extremo del disco**.
 
- **LOOK** hacia abajo primero: 53 → 37 → 14 → 65 → 67 → 98 → 122 → 124 → 183. **Total = 39 + 169 = 208 cilindros.**
- **LOOK** hacia arriba primero: 53 → 65 → ... → 183 → 37 → 14. **Total = 130 + 169 = 299 cilindros.**
- **C-LOOK** hacia arriba: 53 → 65 → 67 → 98 → 122 → 124 → 183 → (salto) 14 → 37. Con el salto contado (183 → 14): 130 + 169 + 23 = **322**. Sin contarlo: 130 + 23 = **153**.
 
#### Resumen
 
| Algoritmo | Total del ejemplo | Idea | Inanición |
|:--|:-:|:--|:-:|
| **FCFS** | 640 | Por orden de llegada | No |
| **SSTF** | 236 | La más cercana | **Sí** |
| **SCAN** (hacia 0) | 236 | Ascensor hasta el extremo | No |
| **C-SCAN** | 382 (con retorno) | Un solo sentido, vuelve al inicio | No |
| **LOOK** (hacia abajo) | 208 | SCAN sin llegar al extremo | No |
| **C-LOOK** | 322 (con retorno) | C-SCAN sin llegar al extremo | No |
 
**Cuándo usar cuál**
- Con **mucha carga**, SCAN y C-SCAN funcionan mejor (no hay inanición).
- SSTF es habitual y razonable con poca carga.
- Con **SSD** no hay partes mecánicas, y la planificación por posición pierde sentido.
- Al elegir el algoritmo influye también **cómo se asigna el espacio**: la asignación contigua da accesos más localizados que la enlazada.
 
### G. RAID (Redundant Array of Independent Disks)
 
Combinar **varios discos** para ganar **rendimiento**, **fiabilidad**, o ambas cosas.
 
Conceptos básicos:
- **Striping (distribución en bandas):** los datos se reparten por bloques entre discos distintos, para leer y escribir **en paralelo**.
- **Mirroring (espejo):** cada dato se guarda **duplicado** en dos discos.
- **Paridad:** un bloque calculado con **XOR** de los demás permite reconstruir un disco perdido.
 
```
   Paridad = D1 XOR D2 XOR D3
 
   Ejemplo:   D1 = 1010
              D2 = 0110
              D3 = 1100
              P  = 1010 XOR 0110 XOR 1100 = 0000
 
   Si se pierde D2:   D2 = P XOR D1 XOR D3 = 0000 XOR 1010 XOR 1100 = 0110  (recuperado)
```
 
#### Niveles de RAID
 
| Nivel | Técnica | Discos mínimos | Capacidad útil con N discos de capacidad C | Tolera fallos | Observaciones |
|:-:|:--|:-:|:-:|:--|:--|
| **RAID 0** | Striping, **sin redundancia** | 2 | **N · C** | **Ninguno** (si falla un disco, **se pierde todo**) | Máximo rendimiento y capacidad. **No es realmente "redundante"**. |
| **RAID 1** | **Espejo** | 2 | **N · C / 2** | 1 disco por pareja (al menos 1) | Lectura rápida (se puede leer de cualquiera). **Coste del 50 %**. |
| **RAID 3** | Striping a nivel de **byte** + disco de paridad dedicado | 3 | **(N − 1) · C** | 1 disco | Bueno para transferencias grandes y secuenciales. |
| **RAID 4** | Striping a nivel de **bloque** + disco de paridad dedicado | 3 | **(N − 1) · C** | 1 disco | El disco de paridad es un **cuello de botella** en escrituras. |
| **RAID 5** | Striping a nivel de bloque + **paridad distribuida** entre todos los discos | 3 | **(N − 1) · C** | **1 disco** | Muy usado. Elimina el cuello de botella del disco de paridad. Las escrituras pequeñas son más lentas (actualizar paridad). |
| **RAID 6** | Como RAID 5 con **doble paridad** | 4 | **(N − 2) · C** | **2 discos** | Más fiable, escrituras más costosas. |
| **RAID 10 (1+0)** | **Espejo de parejas + striping** entre ellas | 4 | **N · C / 2** | 1 por pareja (al menos 1) | Alto rendimiento y fiabilidad. Coste del 50 %. |
 
```
   RAID 0                RAID 1               RAID 5 (paridad distribuida)
 ┌────┐ ┌────┐         ┌────┐ ┌────┐        D1   D2   D3   D4
 │ A1 │ │ A2 │         │ A  │ │ A  │       ┌───┬───┬───┬───┐
 │ A3 │ │ A4 │         │ B  │ │ B  │       │A1 │A2 │A3 │Pa │
 │ A5 │ │ A6 │         │ C  │ │ C  │       │B1 │B2 │Pb │B3 │
 └────┘ └────┘         └────┘ └────┘       │C1 │Pc │C2 │C3 │
 reparto                copia exacta        │Pd │E1 │E2 │E3 │
                                            └───┴───┴───┴───┘
```
 
**Ejemplos de cálculo de capacidad**
 
| Configuración | Cálculo | Capacidad útil |
|:--|:--|:-:|
| 4 discos de 1 TB en **RAID 0** | 4 · 1 | **4 TB** |
| 4 discos de 1 TB en **RAID 1/10** | 4 · 1 / 2 | **2 TB** |
| 4 discos de 1 TB en **RAID 5** | (4 − 1) · 1 | **3 TB** |
| 4 discos de 1 TB en **RAID 6** | (4 − 2) · 1 | **2 TB** |
 
> **Importante:** RAID **no sustituye a las copias de seguridad**. Protege frente al **fallo de un disco**, pero no frente a borrados accidentales, virus o fallos del sistema completo.
 
<details>
<summary><b>Disco y Raids</b></summary>
 
**Preguntas y respuestas rápidas**
 
* **Diferencia exacta entre buffering y SPOOLing:** → **Buffering** usa **memoria principal (RAM)** y solapa E/S y CPU de un mismo proceso; **SPOOLing** usa **disco** y permite compartir dispositivos exclusivos o lentos (impresora) entre distintos procesos.
* **¿Qué tiempo disminuye más la velocidad de acceso a disco?** → El **tiempo de búsqueda (*seek time*)** (mover el brazo hasta el cilindro).
* **¿De qué depende el tiempo de búsqueda de un disco?** → De la distancia en cilindros que recorre el brazo (**NO depende ni del tamaño del sector ni de la velocidad de rotación**).
* **¿Qué parte del subsistema de E/S se encarga del procesamiento dependiente del dispositivo?** → El **manejador del dispositivo (*device driver*)**.
* **¿Qué conseguimos gracias a la independencia del dispositivo?** → **Una interfaz de programación uniforme** con todos los dispositivos.
* **¿Qué son los búferes de E/S?** → Un **espacio en memoria principal** reservado para almacenar bloques procedentes (o con destino) al disco duro.
* **¿Qué se afirma correctamente sobre RAID?** → **RAID 0** mejora la velocidad dividiendo datos (*striping*, sin redundancia); **RAID 1** mejora la fiabilidad duplicando en espejo (*mirroring*); **RAID 5** distribuye bloques y paridad entre todos los discos.
 
**Afirmaciones trampa (todas FALSAS)**
 
- *"RAID 0 es tolerante a fallos"*: **FALSO**. No tiene redundancia.
- *"En RAID 5 se pueden perder dos discos"*: **FALSO**. Solo **uno** (en RAID 6, dos).
- *"En RAID 5 hay un disco dedicado a la paridad"*: **FALSO**. La paridad está **distribuida** (eso es RAID 4).
- *"Con DMA la CPU interviene en cada byte transferido"*: **FALSO**. Interviene al inicio y al final.
- *"La E/S por interrupciones elimina por completo la intervención de la CPU"*: **FALSO**. Atiende las interrupciones.
- *"El buffer siempre es una copia de un dato que está en otro lugar"*: **FALSO**. Eso describe una caché.
- *"El SPOOLing sirve para dispositivos que permiten acceso compartido simultáneo"*: **FALSO**. Es para los que **no** lo permiten.
- *"En un disco, el tiempo de transferencia suele ser el dominante"*: **FALSO**. Dominan **búsqueda y latencia rotacional**.
- *"SSTF no produce inanición"*: **FALSO**. Sí puede producirla.
 
</details>
 
---
 
 
 
 
---
 
# PARTE IV: INTRODUCCIÓN Y ARQUITECTURA DEL SISTEMA OPERATIVO
 
Peso aproximado en el examen: **~5 %** (1 o 2 preguntas). Son **puntos rápidos**: casi todo es teoría de definiciones, y se aprende en poco tiempo.
 
---
 
## 4.1. Núcleo, shell, modo dual y tipos de sistemas operativos
 
### A. ¿Qué es un sistema operativo?
 
Es el **software que actúa de intermediario entre el usuario (y sus programas) y el hardware**. Se puede ver desde dos puntos de vista:
 
| Visión | Idea |
|:--|:--|
| **Máquina extendida** | Oculta la complejidad del hardware y ofrece **abstracciones** sencillas (ficheros, procesos, memoria virtual). |
| **Gestor de recursos** | **Reparte y controla** los recursos (CPU, memoria, discos, dispositivos) entre los procesos de forma ordenada, eficiente y justa. |
 
**Objetivos:** comodidad para el usuario, eficiencia en el uso del hardware y capacidad de evolución.
 
```
   ┌──────────────────────────────────────────────┐
   │ USUARIOS                                     │
   ├──────────────────────────────────────────────┤
   │ PROGRAMAS DE APLICACIÓN(navegador, editor...)│
   ├──────────────────────────────────────────────┤
   │ SHELL / utilidades del sistema               │
   ├══════════════════════════════════════════════┤  ← frontera: llamadas al sistema
   │ NÚCLEO (kernel) del SISTEMA OPERATIVO        │
   ├──────────────────────────────────────────────┤
   │ HARDWARE (CPU, memoria, discos, E/S)         │
   └──────────────────────────────────────────────┘
```
 
### B. Núcleo (kernel) y shell
 
| | **Núcleo (kernel)** | **Shell (intérprete de órdenes)** |
|:--|:--|:--|
| Qué es | La parte **central y siempre residente en memoria** del SO. | Un **programa de usuario** que lee órdenes y las ejecuta. |
| Modo de ejecución | **Modo núcleo** (privilegiado) | **Modo usuario** |
| Qué hace | Gestiona procesos, memoria, ficheros, E/S, interrupciones y protección. | Interpreta las órdenes del usuario y **pide al núcleo** que las ejecute (con `fork` y `exec`). |
| ¿Forma parte del núcleo? | Sí | **No** (se puede cambiar por otra: bash, zsh, sh...) |
 
> La **shell no es el núcleo**: es un programa más. Puede ser de **texto** (CLI) o **gráfica** (GUI).
 
### C. Modo dual de operación y protección
 
Para que un programa de usuario defectuoso o malicioso no pueda dañar el sistema, la CPU tiene (al menos) **dos modos**, controlados por un **bit de modo**:
 
| Modo | Quién lo usa | Qué puede hacer |
|:--|:--|:--|
| **Modo usuario** | Programas de usuario | Solo instrucciones **no privilegiadas**. Acceso limitado a su propia memoria. |
| **Modo núcleo (supervisor, privilegiado)** | El núcleo del SO | **Todas** las instrucciones, incluidas las privilegiadas, y acceso a todo el hardware. |
 
```
        modo USUARIO                                  modo NÚCLEO
   ┌─────────────────────┐   llamada al sistema,   ┌─────────────────────┐
   │ el programa se      │   interrupción o        │ el SO atiende la    │
   │ ejecuta             │ ───────excepción──────▶│ petición            │
   │                     │ ◀──────────────────────│                     │
   └─────────────────────┘   retorno (instrucción  └─────────────────────┘
                              especial de retorno)
```
 
**Instrucciones privilegiadas** (solo en modo núcleo):
- Instrucciones de **E/S**.
- **Modificar los registros** de gestión de memoria (base, límite, tabla de páginas).
- Cargar el **temporizador (timer)**.
- **Habilitar y deshabilitar interrupciones**.
- Cambiar el **bit de modo**.
- Instrucción de **parada (halt)**.
 
Si un programa de usuario intenta ejecutar una instrucción privilegiada, el hardware genera una **excepción** y el control pasa al SO, que normalmente **aborta el proceso**.
 
#### Los tres mecanismos de protección
 
| Mecanismo | Qué protege | Cómo |
|:--|:--|:--|
| **Modo dual** | Las instrucciones críticas | Instrucciones privilegiadas. |
| **Protección de memoria** | La memoria de unos procesos frente a otros y frente al SO | Registros base/límite o MMU con tablas de páginas. |
| **Protección de la CPU (temporizador)** | Evita que un proceso **acapare la CPU** (por ejemplo, un bucle infinito) | Un **temporizador** genera una interrupción periódica y el SO **recupera el control**. |
 
### D. Interrupciones, excepciones y llamadas al sistema
 
| Tipo | Origen | ¿Síncrona o asíncrona? | Ejemplos |
|:--|:--|:-:|:--|
| **Interrupción (hardware)** | **Dispositivo externo** | **Asíncrona** (puede ocurrir en cualquier momento) | Fin de E/S, temporizador, tecla pulsada |
| **Excepción (trap, fallo)** | **La propia instrucción** que se está ejecutando | **Síncrona** | División por cero, acceso ilegal a memoria, **fallo de página** |
| **Llamada al sistema** | El programa la **solicita voluntariamente** (instrucción trap) | **Síncrona** | `read`, `write`, `fork`, `open` |
 
**Qué ocurre al producirse una interrupción**
 
```
   1. La CPU termina la instrucción en curso
   2. Se guarda el estado (PC, registros) y se pasa a MODO NÚCLEO
   3. Se consulta el VECTOR DE INTERRUPCIONES para encontrar la rutina de servicio
   4. Se ejecuta la RUTINA DE TRATAMIENTO (manejador)
   5. Se restaura el estado y se vuelve al programa interrumpido (o a otro)
```
 
### E. Llamadas al sistema (system calls)
 
Son la **interfaz entre los programas de usuario y el núcleo**. Un programa no puede acceder directamente a los servicios del SO: tiene que pedirlos mediante una llamada al sistema.
 
```
   programa de usuario:  read(fd, buf, n)
         │
         ▼
   función de biblioteca (API, por ejemplo la de C) 
         │   coloca los parámetros y ejecuta una instrucción TRAP
         ▼
   ═════════ cambio de MODO USUARIO a MODO NÚCLEO ═════════
         │
         ▼
   el núcleo localiza la rutina en la tabla de llamadas, la ejecuta
         │
         ▼
   ═════════ vuelve a MODO USUARIO y devuelve el resultado ═════════
```
 
**Paso de parámetros**, tres métodos:
1. En **registros** (el más sencillo).
2. En una **tabla en memoria**, y en un registro se pasa la dirección de la tabla.
3. En la **pila**.
 
**Categorías de llamadas al sistema**
 
| Categoría | Ejemplos |
|:--|:--|
| **Control de procesos** | `fork`, `exec`, `exit`, `wait`, `kill` |
| **Gestión de ficheros** | `open`, `close`, `read`, `write`, `lseek`, `unlink` |
| **Gestión de dispositivos** | `ioctl`, `read`, `write` sobre dispositivos |
| **Mantenimiento de información** | `getpid`, `time`, `alarm` |
| **Comunicación** | `pipe`, `socket`, memoria compartida |
| **Protección** | `chmod`, `chown` |
 
> **API frente a llamada al sistema:** el programador suele usar una **API** (POSIX, Win32, biblioteca estándar de C). Esas funciones, por dentro, invocan las llamadas al sistema.
 
### F. Estructuras de sistemas operativos
 
| Estructura | Idea | Ventajas | Inconvenientes |
|:--|:--|:--|:--|
| **Monolítico** | Todo el SO es **un único programa en modo núcleo** (planificador, ficheros, drivers, memoria). | Muy **rápido** (llamadas internas directas). | Un fallo en cualquier parte **puede tumbar todo el sistema**. Difícil de mantener. |
| **En capas** | El SO se divide en **capas jerárquicas**; cada una solo usa servicios de las inferiores. | Modular, fácil de depurar. | Difícil definir las capas. **Menor rendimiento** (se cruzan muchas capas). |
| **Microkernel** | Solo lo **mínimo en el núcleo** (comunicación entre procesos, gestión básica de memoria y CPU). El resto (ficheros, drivers, red) se ejecuta como **servicios en modo usuario**. | Más **fiable** y **seguro** (un fallo en un servicio no tumba el núcleo), **fácil de ampliar**, portable. | **Más lento**: los servicios se comunican por mensajes (mayor sobrecarga). |
| **Modular** | Núcleo con **módulos cargables dinámicamente**. | Flexible (Linux). | |
| **Híbrido** | Mezcla de microkernel y monolítico. | Compromiso entre rendimiento y modularidad (Windows NT, macOS). | |
| **Máquinas virtuales** | Un **hipervisor** crea varias máquinas virtuales, cada una con su SO. | Aislamiento, aprovechamiento del hardware. | Sobrecarga de virtualización. |
 
```
   MONOLÍTICO                           MICROKERNEL
 ┌──────────────────────┐          ┌──────┐┌──────┐┌──────┐   ← modo USUARIO
 │ aplicaciones         │          │ apps ││ficher││ red  │
 ├══════════════════════┤          └───┬──┘└───┬──┘└───┬──┘
 │ NÚCLEO: ficheros,    │              │ mensajes entre servicios
 │ memoria, procesos,   │          ├═══▼═══════▼═══════▼══┤
 │ drivers, red...      │          │ MICROKERNEL (mínimo) │   ← modo NÚCLEO
 └──────────────────────┘          └──────────────────────┘
```
 
### G. Tipos de sistemas operativos
 
| Tipo | Característica principal |
|:--|:--|
| **Por lotes (batch)** | Trabajos agrupados que se ejecutan **sin interacción** con el usuario. El objetivo es el **rendimiento global**. |
| **Multiprogramado** | **Varios programas en memoria a la vez**. Si uno se bloquea (E/S), la CPU pasa a otro. El objetivo es **maximizar el uso de la CPU**. |
| **De tiempo compartido (multitarea)** | Multiprogramación **más cambios frecuentes por temporizador**. Da **respuesta interactiva** rápida a muchos usuarios. |
| **Multiprocesador** | **Varias CPU** cooperando. Puede ser simétrico (SMP: todas ejecutan el SO) o asimétrico. |
| **De tiempo real** | Debe **garantizar respuestas en un plazo de tiempo**. **Estricto (hard)**: incumplir el plazo es un fallo grave. **Flexible (soft)**: se prefiere cumplirlos. |
| **Distribuido** | Varios ordenadores conectados que **se ven como un único sistema**. |
| **Empotrado (embedded)** | Dispositivos con recursos limitados y tareas específicas. |
 
#### Conceptos fáciles de confundir
 
| Concepto | Definición |
|:--|:--|
| **Multiprogramación** | Varios procesos **en memoria**; la CPU cambia cuando uno se **bloquea**. |
| **Tiempo compartido** | Multiprogramación + el SO **quita la CPU periódicamente** (quantum) para dar buena respuesta interactiva. |
| **Multiproceso (multiprocesamiento)** | Uso de **más de una CPU**. |
| **Multihilo (multithreading)** | Varios **hilos** dentro de un mismo proceso. |
 
### H. Arranque del sistema
 
```
   Encendido ──▶ firmware (BIOS/UEFI) hace el POST (comprobación)
             ──▶ carga el CARGADOR DE ARRANQUE (bootloader)
             ──▶ el cargador carga el NÚCLEO en memoria
             ──▶ el núcleo se inicializa y crea el primer proceso (init / systemd)
             ──▶ se arrancan los servicios y aparece el login
```
 
<details>
<summary><b>Tipos de Sistemas y estados</b></summary>
 
**Preguntas y respuestas rápidas**
 
* **¿Qué tipo de sistema es imposible por definición?** → **Un sistema de tiempo compartido NO multiprogramado** (para compartir tiempo entre usuarios es obligatorio tener varios procesos en memoria).
* **Diferencia entre concurrencia y paralelismo:** → El **paralelismo** exige **varias CPU** (ejecución física simultánea); la **concurrencia** puede darse en **una sola CPU** (intercalando procesos).
* **¿Cuándo se expulsa o suspende el núcleo del SO de la RAM?** → **NUNCA.** Mientras el sistema está activo, el núcleo **siempre reside en memoria principal**.
* **¿En qué modo se ejecuta el intérprete de órdenes (*shell*)?** → En **modo usuario** (es un programa externo al núcleo).
* **¿En qué modo se atiende una interrupción hardware que llega mientras el núcleo ejecuta una llamada al sistema?** → En **modo núcleo** (toda interrupción se atiende siempre en modo supervisor/núcleo).
* **¿Para qué sirve la distinción entre modo usuario y modo núcleo?** → Para **restringir la ejecución de instrucciones privilegiadas** y proteger el sistema.
* **En un SO basado en micronúcleo (*microkernel*), ¿dónde se ejecuta el sistema de ficheros?** → **No es parte del micronúcleo y se ejecuta como un proceso de usuario.**
* **¿Cuál es el objetivo principal de la multiprogramación?** → **Mejorar el rendimiento del sistema en términos de tiempo de uso** (aprovechar la CPU mientras un proceso hace E/S).
 
**Afirmaciones trampa (todas FALSAS)**
 
- *"La shell forma parte del núcleo"*: **FALSO**. Es un programa de usuario.
- *"Un programa de usuario puede ejecutar instrucciones de E/S directamente"*: **FALSO**. Son privilegiadas.
- *"El temporizador sirve para medir la hora del reloj de pared"*: **FALSO** (en este contexto). Sirve para **recuperar el control de la CPU**.
- *"Una excepción es una señal asíncrona de un dispositivo"*: **FALSO**. Eso es una **interrupción**. La excepción es **síncrona**.
- *"En un microkernel, los drivers y el sistema de ficheros se ejecutan en el núcleo"*: **FALSO**. Se ejecutan como **servicios en modo usuario**.
- *"La multiprogramación necesita varias CPU"*: **FALSO**. Basta con una.
 
</details>
 
---
---
 
# PARTE V: ANEXOS DE SUPERVIVENCIA PARA EL EXAMEN
 
---
 
## ANEXO A: Formulario resumen y los 8 problemas tipo
 
### A.1. Formulario de una página
 
#### Memoria
 
| Concepto | Fórmula |
|:--|:--|
| Bits de desplazamiento | `log₂(tamaño de página)` |
| Bits del nº de página | `bits de la dirección lógica − bits de desplazamiento` |
| Nº de páginas del proceso | `⌈ tamaño / tamaño de página ⌉` |
| Nº de marcos | `RAM / tamaño de página` |
| Bits del nº de marco | `log₂(nº de marcos)` |
| Dirección física | `nº de marco × tamaño de página + desplazamiento` |
| Tamaño de la tabla de páginas | `nº de entradas × tamaño de entrada` |
| Fragmentación interna (paginación) | **Solo en la última página**: `páginas × tamaño de página − tamaño del proceso` |
| Segmentación | Si `d < límite`: `base + d`. Si no, **error**. |
| EAT con TLB (1 nivel) | `h·(t_TLB + t_mem) + (1−h)·(t_TLB + 2·t_mem)` |
| EAT con TLB (n niveles) | `h·(t_TLB + t_mem) + (1−h)·(t_TLB + (n+1)·t_mem)` |
| EAT con fallos de página | `(1−p)·t_mem + p·t_fallo` |
 
#### Procesos y planificación
 
| Concepto | Fórmula |
|:--|:--|
| Retorno | `fin − llegada` |
| Espera | `retorno − ráfaga` |
| Respuesta | `primer instante en CPU − llegada` |
| Estimación de ráfaga | `τ(n+1) = α·t(n) + (1−α)·τ(n)` |
| Utilización de la CPU | `1 − pⁿ` |
| Procesos tras `n` `fork` seguidos | `2ⁿ` |
| Espera máxima en RR | `(n − 1) · q` |
 
#### Ficheros y discos
 
| Concepto | Fórmula |
|:--|:--|
| Punteros por bloque | `N = tamaño de bloque / tamaño de puntero` |
| Tamaño máximo de fichero (inodo) | `(12 + N + N² + N³) × tamaño de bloque` |
| Tamaño de FAT | `nº de bloques × tamaño de entrada` |
| Mapa de bits | `nº de bloques` **bits** |
| Latencia rotacional media | `½ · 60 / RPM` |
| Acceso a disco | `búsqueda + latencia rotacional + transferencia` |
| Capacidad RAID 0 / 1 / 5 / 6 | `N·C` / `N·C/2` / `(N−1)·C` / `(N−2)·C` |
 
---
 ### A.2. Los 8 problemas tipo, con procedimiento y ejemplos resueltos de examen

#### Problema 1: Paginación (bits, tamaño de tabla, traducción y atajo sin tabla)

**Procedimiento**
1. **Bits de desplazamiento ($d$):** $\log_2(\text{Tamaño de página})$.
2. **Bits de nº de página ($p$):** $\text{Bits dirección lógica} - d$.
3. **Nº de entradas de la tabla:** $2^p$. (El tamaño total de la tabla es $\text{Entradas} \times \text{Tamaño de cada entrada}$).
4. **Nº de marcos físicos:** $\frac{\text{Tamaño RAM}}{\text{Tamaño de página}} = 2^{\text{Bits dir. física} - d}$.
5. **Traducción:** $p = \lfloor \text{Dir. Lógica} / \text{Tam. Página} \rfloor$ y $d = \text{Dir. Lógica} \bmod \text{Tam. Página}$. Miras el marco $f$ en la tabla $\rightarrow$ **$\text{Dir. Física} = f \times \text{Tam. Página} + d$**.
6. **Atajo de examen (si NO te dan la tabla de páginas):** El desplazamiento $d$ **no cambia**. Calcula $d = \text{Dir. Lógica} \bmod \text{Tam. Página}$ y marca la única opción cuya dirección física dé exactamente ese mismo resto $d$ al dividirla entre el tamaño de página.

**Ejemplo A (Bits y tamaño de tabla).** *Dirección lógica de 22 bits, tamaño de página de 2 KiB, direcciones físicas de 32 bits y cada byte se direcciona independientemente. ¿Qué tamaño en Bytes tendrá la tabla de páginas?*
* Desplazamiento: $2\text{ KiB} = 2^{11}\text{ B} \rightarrow \mathbf{11\text{ bits}}$.
* Nº de página: $22 - 11 = \mathbf{11\text{ bits}} \rightarrow 2^{11} = \mathbf{2048\text{ entradas}}$.
* Nº de bits de marco (tamaño mínimo de cada entrada): $32 - 11 = \mathbf{21\text{ bits}}$ (redondeado a bytes enteros = **3 Bytes** por entrada).
* Tamaño total de la tabla: $2048 \times 3\text{ B} = \mathbf{6144\text{ Bytes}}$ (o $2^{11} \times 21\text{ bits}$ si no redondea a byte)[cite: 10].

**Ejemplo B (Traducción con fallos de página).** *Direcciones de 32 bits, 10 bits de offset ($\text{Tam. Página} = 2^{10} = 1024\text{ B}$). Tabla de páginas para entradas `0, 1, 2`: `(7, 4, 1)` (resto no cargadas). Referencias: `535`, `3451`, `7548`, `2087`.*
* **`535`:** $p = \lfloor 535 / 1024 \rfloor = \mathbf{0}$, $d = 535$. En la tabla, página 0 $\rightarrow$ marco **7**. Física = $7 \times 1024 + 535 = \mathbf{7703}$.
* **`3451`:** $p = \lfloor 3451 / 1024 \rfloor = \mathbf{3}$. Como la entrada 3 no está cargada $\rightarrow$ **Fallo de página**.
* **`7548`:** $p = \lfloor 7548 / 1024 \rfloor = \mathbf{7}$ $\rightarrow$ **Fallo de página**.
* **`2087`:** $p = \lfloor 2087 / 1024 \rfloor = \mathbf{2}$, $d = 2087 - 2048 = 39$. Página 2 $\rightarrow$ marco **1**. Física = $1 \times 1024 + 39 = \mathbf{1063}$[cite: 11].

**Ejemplo C (Atajo SIN tabla de páginas).** *Paginación con páginas de 1024 palabras. Se emite la dirección lógica `2453`. Opciones: a) `9322`, b) `5525`, c) `7491`, d) `10940`.*
* Calculamos el desplazamiento: $2453 = 2 \times 1024 + \mathbf{405} \Rightarrow d = 405$.
* Probamos cuál tiene resto 405 al dividir entre 1024: $7491 = 7 \times 1024 + \mathbf{405}$.
* **Respuesta: c (`7491`)** en 5 segundos sin necesitar la tabla[cite: 29].

---

#### Problema 2: TLB y tiempo medio de acceso efectivo (EAT)

**Procedimiento**
1. **Paginación simple (1 nivel):**
   * Acierto en TLB (probabilidad $h$): $t_{\text{TLB}} + t_{\text{mem}}$.
   * Fallo en TLB (probabilidad $1 - h$): $t_{\text{TLB}} + 2 \cdot t_{\text{mem}}$ (1 acceso a tabla + 1 al dato).
   * Fórmula directa: **$\text{EAT} = t_{\text{TLB}} + (2 - h) \cdot t_{\text{mem}}$**.
2. **Segmentación paginada (o 2 niveles):** En fallo de TLB requiere $n+1$ accesos a memoria (en segmentación paginada sin TLB son 3 accesos: tabla de segmentos + tabla de páginas + dato).
3. **Problema inverso (despejar $h$ o $f$):** Sustituye el $\text{EAT}$ que te dan en la fórmula y despeja $h$ (tasa de acierto) o $f = 1 - h$ (tasa de fallo).

**Ejemplo A (Cálculo directo).** *Paginación simple, $t_{\text{mem}} = 15\text{ ns}$, $t_{\text{TLB}} = 5\text{ ns}$, tasa de fallo de TLB = $10\%$ ($h = 0,90$).*
* Acierto: $5 + 15 = 20\text{ ns}$. Fallo: $5 + 2 \times 15 = 35\text{ ns}$.
* $\text{EAT} = 0,90 \times 20 + 0,10 \times 35 = 18 + 3,5 = \mathbf{21,5\text{ ns}}$[cite: 29].

**Ejemplo B (Despejar porcentaje mínimo de acierto).** *$t_{\text{mem}} = 750\text{ ns}$, $t_{\text{TLB}} = 50\text{ ns}$. ¿Qué porcentaje de éxito $p$ se necesita para que $\text{EAT} \le 1050\text{ ns}$?*
* Planteamos: $p \cdot (50 + 750) + (1 - p) \cdot (50 + 1500) \le 1050$
* $800p + 1550 - 1550p \le 1050 \Rightarrow -750p \le -500 \Rightarrow p \ge \frac{500}{750} = \mathbf{2/3}$ ($66,67\%$)[cite: 45].

**Ejemplo C (Segmentación paginada con TLB).** *Tabla de segmentos en RAM y tabla de páginas parcialmente en TLB. $t_{\text{TLB}} = 20\text{ ns}$, $t_{\text{mem}} = 90\text{ ns}$. ¿Qué valores puede tomar el acceso?*
* Si **acierta** en TLB: $20 + 90 = \mathbf{110\text{ ns}}$ (o $90\text{ ns}$ si se desprecia TLB).
* Si **falla** en TLB: $20 + 3 \times 90 = \mathbf{290\text{ ns}}$ (TLB + tabla segmentos + tabla páginas + dato)[cite: 10].

---

#### Problema 3: Tiempo de acceso efectivo con fallos de página

**Procedimiento**
1. **Unifica unidades** a nanosegundos antes de operar ($1\text{ ms} = 10^6\text{ ns}$; $1\text{ µs} = 10^3\text{ ns}$).
2. Fórmula: **$\text{EAT} = (1 - p_{\text{fp}}) \cdot t_{\text{acceso\_normal}} + p_{\text{fp}} \cdot t_{\text{fallo\_página}}$**.
3. *(Ojo en los enunciados)*: Si dicen *"paginación simple"* sin mencionar TLB, un acceso normal sin fallo de página cuesta **$2 \cdot t_{\text{mem}}$** (1 acceso a la tabla de páginas en RAM + 1 acceso al dato).

**Ejemplo A (Cálculo directo).** *Paginación virtual, $t_{\text{mem}} = 40\text{ ns}$, tiempo de resolución de fallo de página = $30\text{ ms}$ ($3 \cdot 10^7\text{ ns}$). Tasa de fallos = 2 fallos cada 10 millones de accesos ($p_{\text{fp}} = 2 \cdot 10^{-7}$).*
* Acceso normal sin TLB: $2 \times 40 = \mathbf{80\text{ ns}}$.
* Penalización media por fallos: $2 \cdot 10^{-7} \times 3 \cdot 10^7\text{ ns} = \mathbf{6\text{ ns}}$.
* $\text{EAT} \approx 80 + 6 = \mathbf{86\text{ ns}}$[cite: 25].

**Ejemplo B (Acotar tasa de fallos).** *$t_{\text{mem}} = 100\text{ ns}$ (con TLB ideal, acceso normal = 100 ns), $t_{\text{fallo}} = 10\text{ ms} = 10^7\text{ ns}$. Queremos degradación menor al $10\%$ ($\text{EAT} \le 110\text{ ns}$).*
* $100 + p_{\text{fp}} \cdot (10^7 - 100) \le 110 \Rightarrow p_{\text{fp}} \le \frac{10}{9.999.900} \approx \mathbf{10^{-6}}$ (máximo 1 fallo cada millón de accesos).

---

#### Problema 4: Reemplazo de páginas (FIFO, LRU, OPT) y Conjunto de Trabajo

**Procedimiento**
1. Dibuja tantas filas como marcos libres haya (inicialmente vacíos; las primeras cargas siempre son fallos).
2. Si la página ya está cargada $\rightarrow$ **Acierto** (no cambia el orden en FIFO, **sí actualiza su marca de uso en LRU**).
3. Si hay fallo y los marcos están llenos:
   * **FIFO:** Sale la que lleva **más tiempo cargada** (la de arriba en una cola).
   * **LRU:** Sale la que lleva **más tiempo sin referenciarse** (mira hacia atrás en la cadena).
   * **OPT:** Sale la que **más tarde volverá a aparecer** en el futuro (o la que no vuelve a salir).

**Ejemplo A (Comparativa completa).** *Cadena: `1, 2, 3, 2, 4, 1, 5, 2, 1, 2, 3, 4, 5` con **3 marcos**.*

| Algoritmo | Fallos | Detalle clave |
| :--- | :---: | :--- |
| **FIFO** | **10** | Penaliza páginas muy usadas solo por llevar mucho tiempo cargadas. |
| **LRU** | **10** | En esta cadena concreta empata con FIFO, pero protege páginas recientes. |
| **OPT** | **7** | Cota mínima teórica: **ningún algoritmo real puede bajar de 7 fallos**. |

**Ejemplo B (Anomalía de Belady).** *Cadena: `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5`.*
* Con **3 marcos**: FIFO produce **9 fallos** (LRU produce 10).
* Con **4 marcos**: FIFO sube a **10 fallos** (empeora al darle más RAM $\rightarrow$ **Anomalía de Belady**). LRU baja a **8 fallos** (nunca sufre Belady)[cite: 42].

**Ejemplo C (Conjunto de Trabajo $W(\Delta, t)$).** *Ventana $\Delta = 5$. Cadena: `7, 8, 8, 6, 4, 8, 9, 10`.*
* Tras referenciar el primer `4` (últimas 5 refs: `7, 8, 8, 6, 4`): $W = \{7, 8, 6, 4\}$.
* Siguiente referencia es `8` (últimas 5 refs: `8, 8, 6, 4, 8`): $W = \{8, 6, 4\}$ (sale el `7` porque ya quedó fuera de la ventana de 5 referencias)[cite: 42].
* Siguiente referencia es `9` (últimas 5 refs: `8, 6, 4, 8, 9`): $W = \{8, 6, 4, 9\}$.

---

#### Problema 5: Segmentación Simple y Segmentación Paginada

**Procedimiento**
* **Segmentación Simple `(s, d)`:** Busca el segmento $s$ en la tabla `(Base, Longitud)`.
  * Si $d < \text{Longitud}$ (en algunos enunciados usan $\le$ si el límite es el último offset válido, pero los errores de rango siempre superan claramente la longitud) $\rightarrow$ **$\text{Dir. Física} = \text{Base} + d$**.
  * Si $d \ge \text{Longitud}$ $\rightarrow$ **Error de direccionamiento / referencia ilegal**.
* **Segmentación Paginada `(s, d)`:**
  1. Divide $d$ entre el tamaño de página: $p = \lfloor d / \text{Tam. Página} \rfloor$ y $d' = d \bmod \text{Tam. Página}$.
  2. Obtienes la tripleta **`(s, p, d')`**.
  3. Si te dan la tabla de páginas del segmento $s$, buscas la página $p \rightarrow$ marco $f$, y calculas **$\text{Dir. Física} = f \times \text{Tam. Página} + d'$**.

**Ejemplo A (Segmentación Simple).** *Tabla de segmentos: Seg 0 `(Base 0, Long 7230)`, Seg 2 `(Base 32768, Long 1024)`, Seg 3 `(Base 8192, Long 356)`. Direcciones lógicas: `(0, 4526)`, `(2, 530)`, `(3, 444)`.*
* **`(0, 4526)`:** $4526 < 7230$ (válida) $\rightarrow 0 + 4526 = \mathbf{4526}$.
* **`(2, 530)`:** $530 < 1024$ (válida) $\rightarrow 32768 + 530 = \mathbf{33298}$.
* **`(3, 444)`:** $444 > 356$ (**supera la longitud**) $\rightarrow$ **Dirección no válida / Error**.

**Ejemplo B (Segmentación Paginada).** *Páginas de `1024` bytes (`1 KB`). Tabla de páginas del segmento 1: Pág 0 $\rightarrow$ Marco 3, Pág 1 $\rightarrow$ Marco 7, Pág 2 $\rightarrow$ Marco 8. Direcciones lógicas: `(1, 2487)` y `(1, 635)`.*
* **`(1, 2487)`:** $p = \lfloor 2487 / 1024 \rfloor = \mathbf{2}$, $d' = 2487 - 2048 = \mathbf{439}$. Pág 2 $\rightarrow$ Marco **8**. Física = $8 \times 1024 + 439 = \mathbf{8631}$.
* **`(1, 635)`:** $p = \lfloor 635 / 1024 \rfloor = \mathbf{0}$, $d' = \mathbf{635}$. Pág 0 $\rightarrow$ Marco **3**. Física = $3 \times 1024 + 635 = \mathbf{3707}$[cite: 8].

---

#### Problema 6: Planificación de CPU (con llegadas escalonadas y cambio de contexto)

**Procedimiento**
1. Dibuja el diagrama de Gantt respetando los **instantes de llegada** y si el algoritmo es **expulsivo** (SRT, RR) o **no expulsivo** (FCFS, SJF).
2. Si el enunciado da **tiempo de conmutación (cambio de contexto)**, súmalo cada vez que cambie el proceso en CPU (no al inicio del primero ni tras acabar el último).
3. Fórmulas:
   * $\text{Tiempo de Retorno (estancia)} = t_{\text{fin}} - t_{\text{llegada}}$
   * $\text{Tiempo de Espera} = \text{Retorno} - t_{\text{ráfaga}}$

**Ejemplo A (Round Robin con llegadas escalonadas).** *Cuanto $Q = 3\text{ s}$ (sin tiempo de conmutación):*
* $P_1$: llegada `0`, ráfaga `9`
* $P_2$: llegada `1`, ráfaga `5`
* $P_3$: llegada `2`, ráfaga `2`
* **Traza del Gantt:**
  * `[0–3]`: Ejecuta $P_1$ (le quedan 6). En $t=1$ llega $P_2$ y en $t=2$ llega $P_3$. Cola: `[P2, P3, P1]`.
  * `[3–6]`: Ejecuta $P_2$ (le quedan 2). Cola: `[P3, P1, P2]`.
  * `[6–8]`: Ejecuta $P_3$ (termina en $t=8$, solo necesitaba 2s). Cola: `[P1, P2]`.
  * `[8–11]`: Ejecuta $P_1$ (le quedan 3). Cola: `[P2, P1]`.
  * `[11–13]`: Ejecuta $P_2$ (termina en **$t=13$**).
  * `[13–16]`: Ejecuta $P_1$ (termina en **$t=16$**).
* **Para $P_2$:** $\text{Finalización} = \mathbf{13\text{ s}}$; $\text{Retorno} = 13 - 1 = 12\text{ s}$; $\text{Espera} = 12 - 5 = \mathbf{7\text{ s}}$ (o sumando sus tramos de espera: $[1\text{ a }3] + [6\text{ a }11] = 2 + 5 = 7\text{ s}$)[cite: 48].

**Ejemplo B (Round Robin CON tiempo de conmutación).** *$P_1 = 20\text{ ms}$, $P_2 = 15\text{ ms}$ (ambos llegan en 0). Cuanto $Q = 10\text{ ms}$, cambio de contexto = $5\text{ ms}$. ¿Cuándo finaliza $P_1$?*
* `[0–10]`: $P_1$ (quedan 10).
* `[10–15]`: Cambio de contexto (5 ms).
* `[15–25]`: $P_2$ (quedan 5).
* `[25–30]`: Cambio de contexto (5 ms).
* `[30–40]`: $P_1$ termina en **$t = \mathbf{40\text{ ms}}$**[cite: 46].

---

#### Problema 7: Contar procesos e impresiones con `fork()` y `exec()`

**Procedimiento**
1. Dibuja un árbol binario desde el proceso padre inicial.
2. Cada `fork()` **duplica** todos los procesos vivos que alcanzan esa línea.
3. En `if (fork())` (sin `== 0`): el **padre** recibe el PID del hijo ($> 0$, rama `true`) y el **hijo** recibe `0` (rama `false` / `else`).
4. Con `&&` y `||` aplica cortocircuito en C (`A && B` no evalúa `B` si `A` es 0; `A || B` no evalúa `B` si `A` es $\neq 0$).
5. Si un proceso ejecuta `exec(...)` con éxito, su imagen se sustituye por completo y **nunca ejecuta las líneas siguientes**.

**Ejemplo A (Árbol condicional).**
```c
main() {
    int i, pid, otropid;
    pid = fork();
    if (pid)
        pid = fork();
    else
        otropid = fork();
}
```
* **Traza:**
  1. Empieza 1 proceso ($P_0$).
  2. `pid = fork()`: se crea $P_1$. Ahora hay 2 procesos ($P_0$ tiene `pid > 0`; $P_1$ tiene `pid == 0`).
  3. `if (pid)`: $P_0$ entra en el `if` y ejecuta `pid = fork()` $\rightarrow$ crea a $P_2$.
  4. `else`: $P_1$ entra en el `else` y ejecuta `otropid = fork()` $\rightarrow$ crea a $P_3$.
* **Total de procesos** (incluyendo el inicial): **$4\text{ procesos}$** ($P_0, P_1, P_2, P_3$).

**Ejemplo B (Trampa con `execlp` recursivo).**

    /* Programa llamado hola.out */
    main() {
        if (fork())
            printf("Hola\n");
        else
            execlp("hola.out", "hola.out", null);
    }
   
* El padre (`fork() > 0`) imprime `"Hola"` **1 vez** y termina.
* El hijo (`fork() == 0`) entra al `else` y vuelve a ejecutar `hola.out` desde el principio, generando otro padre que imprime `"Hola"` y otro hijo que relanza `hola.out`... (**bucle infinito de procesos**; nunca imprime `"Hola"` exactamente dos veces).

---

#### Problema 8: Ficheros (inodos, FAT, espacio libre) y Planificación de Discos

**Procedimiento Inodos y FAT**
1. **Inodos UNIX:** Calcula $h = \frac{\text{Tamaño de bloque}}{\text{Tamaño de puntero}}$.
   * Capacidad máxima en bloques = $\text{Directos} + (\text{Ind. Simple} \times h) + (\text{Ind. Doble} \times h^2) + (\text{Ind. Triple} \times h^3)$.
   * Para saber **cuántos bloques ocupa un archivo** de tamaño $S$: primero calcula los bloques de datos $\lceil S / \text{Tam. Bloque} \rceil$ y **suma los bloques de índices necesarios** si supera los punteros directos.
2. **FAT:** Con entradas de $b$ bits y bloques de tamaño $T$, el tamaño máximo de archivo/volumen es **$2^b \times T$**.
3. **Asignación enlazada simple:** Si el bloque mide $T$ y el puntero $p$ bytes, los datos útiles por bloque son **$(T - p)$ bytes**.

**Ejemplo A (Bloques totales en UNIX).** *Inodo con 8 directos, 1 indirecto simple, 1 doble. Bloques de `1024 B`, punteros de `2 B` ($h = 512$). ¿Cuántos bloques de disco ocupa un fichero de `714.400 bytes` (sin contar el inodo)?*
* Bloques de datos necesarios: $\lceil 714.400 / 1024 \rceil = \lceil 697,65 \rceil = \mathbf{698\text{ bloques de datos}}$.
* Reparto en el inodo:
  * 8 bloques van en los **8 punteros directos** (0 bloques de índice).
  * Los siguientes 512 bloques van en el **indirecto simple** (**+1 bloque de índice**). Llevamos $8 + 512 = 520$ bloques.
  * Los $698 - 520 = 178$ bloques restantes van en el **indirecto doble**: necesitamos **1 bloque índice de primer nivel** + **1 bloque índice de segundo nivel** (ya que $178 \le 512$) (**+2 bloques de índice**).
* **Total de bloques en disco:** $698 + 1 + 2 = \mathbf{701\text{ bloques}}$.

**Ejemplo B (Tamaño máximo FAT).** *FAT con entradas de 16 bits y bloques de `64 KB`.*
* $2^{16}\text{ bloques} \times 64\text{ KB} = 2^{16} \times 2^{16}\text{ B} = 2^{32}\text{ B} = \mathbf{4\text{ GB}}$.

**Ejemplo C (Planificación de disco: FCFS, SSTF, SCAN).** *Cola de peticiones: `100, 201, 65, 3, 107, 1`. Cabeza inicialmente en `105` moviéndose hacia pistas menores (hacia el `0`).*
* **FCFS** (orden de llegada): `100, 201, 65, 3, 107, 1`.
* **SSTF** (siempre el cilindro más cercano al actual):
  * Desde `105` $\rightarrow$ `107` (dist. 2) $\rightarrow$ `100` (dist. 7) $\rightarrow$ `65` (dist. 35) $\rightarrow$ `3` (dist. 62) $\rightarrow$ `1` (dist. 2) $\rightarrow$ `201` (dist. 200).
  * Orden: **`107, 100, 65, 3, 1, 201`**.
* **SCAN** (ascensor: barre hasta el extremo en su sentido `0` y luego sube):
  * Bajando desde `105`: `100, 65, 3, 1` $\rightarrow$ toca el extremo `0` (o da la vuelta) y sube: `107, 201`.
  * Orden: **`100, 65, 3, 1, 107, 201`**.
---
---
 
## ANEXO B: Banco de preguntas de práctica (estilo examen)
 
> Estas preguntas están **escritas a partir de la teoría de esta guía** y siguen el formato del test (varias opciones, una correcta). **No son preguntas literales de exámenes anteriores.** Úsalas para comprobar que has entendido cada idea. Cada una trae la respuesta y el motivo.
 
<details>
<summary>Memoria (48 preguntas: 1 a 48)</summary>

**1. ¿Cuál de las siguientes NO es una función del gestor de memoria?**
a) Proteger la memoria de un proceso frente a otros. b) Asignar y liberar memoria. c) **Gestionar la organización de los ficheros en disco.** d) Traducir direcciones.
**Respuesta: c.** Eso lo hace el sistema de ficheros.

**2. En un sistema con particiones fijas, ¿qué tipo de fragmentación aparece?**
**Respuesta: interna.** Si el proceso no llena la partición, el sobrante queda inutilizado dentro de ella.

**3. La fragmentación externa se resuelve con...**
**Respuesta: compactación** (o usando paginación). Se desplazan procesos para unir los huecos.

**4. ¿Qué algoritmo de colocación elige el hueco más pequeño donde cabe el proceso?**
**Respuesta: mejor ajuste (Best Fit).**

**5. En paginación pura, ¿dónde puede haber fragmentación interna?**
**Respuesta: solo en la última página de cada proceso.**

**6. Una dirección lógica de 20 bits con páginas de 2 KiB: ¿cuántas páginas tiene el espacio lógico?**
Desplazamiento = 11 bits → nº de página = 9 bits → **512 páginas.**

**7. En la traducción de direcciones con paginación, ¿qué parte de la dirección no cambia?**
**Respuesta: el desplazamiento.**

**8. ¿Cuántas entradas tiene una tabla de páginas invertida?**
**Respuesta: una por cada marco de memoria física**, y una sola tabla para todo el sistema.

**9. Con tablas de páginas de 2 niveles y sin TLB, ¿cuántos accesos a memoria cuesta leer un dato?**
**Respuesta: 3** (dos tablas + el dato).

**10. En segmentación, el segmento 1 tiene base 6300 y límite 400. ¿Qué ocurre con la dirección lógica (1, 400)?**
**Respuesta: se produce una excepción** (el desplazamiento no es menor que el límite).

**11. ¿Qué almacena el TLB?**
**Respuesta: traducciones recientes de página a marco**, no datos.

**12. ¿Qué ocurre con el TLB en un cambio de contexto (si no tiene identificadores de proceso)?**
**Respuesta: hay que vaciarlo**, porque sus entradas pertenecen al proceso anterior.

**13. ¿Qué se necesita para que una instrucción se pueda reiniciar tras un fallo de página?**
**Respuesta:** que el SO pueda **reiniciar la instrucción desde el principio** una vez cargada la página.

**14. ¿Qué algoritmo de reemplazo no es implementable en un sistema real?**
**Respuesta: OPT** (necesita conocer el futuro).

**15. ¿Cuál sufre la anomalía de Belady?**
**Respuesta: FIFO.** LRU y OPT no.

**16. Un sistema pasa la mayor parte del tiempo paginando y la CPU está casi ociosa. ¿Cómo se llama y cuál es una solución?**
**Respuesta: hiperpaginación (thrashing).** Se soluciona **reduciendo el grado de multiprogramación** o usando el **modelo del conjunto de trabajo**.

**17. Si la CPU está poco utilizada y hay hiperpaginación, ¿conviene aumentar el grado de multiprogramación?**
**Respuesta: No.** Empeoraría el problema.

**18. ¿Qué bit permite no escribir en disco la página víctima?**
**Respuesta: el bit de modificado (dirty).** Si vale 0, no hace falta escribirla.

**19. ¿Qué componente realiza la traducción de dirección lógica a física en cada acceso a memoria?**
a) El planificador a largo plazo. b) El gestor de memoria del SO por software. c) **El hardware (la MMU).** d) El módulo de carga.
**Respuesta: c.** Lo hace la MMU por hardware usando las tablas creadas por el SO.

**20. Si un ordenador tuviera memoria RAM infinita, ¿qué mecanismo seguiría siendo imprescindible?**
a) La memoria virtual. b) El algoritmo de reemplazo LRU. c) El intercambio (*swapping*). d) **La protección de memoria.**
**Respuesta: d.** Aunque sobre memoria, hay que impedir que un proceso invada el espacio de otro.

**21. En particiones dinámicas, ¿qué ocurre al liberar la memoria de un proceso que está junto a un hueco libre?**
a) Compactación. b) Paginación. c) **Condensación de huecos.** d) Fragmentación interna.
**Respuesta: c.** Se fusionan los huecos libres adyacentes en un único hueco mayor.

**22. Tenemos huecos libres de 100 KB, 250 KB y 180 KB (en ese orden) y llega un proceso de 120 KB. ¿Qué hueco elige *Peor Ajuste* y cuál *Primer Ajuste*?**
**Respuesta:** *Peor Ajuste* elige el de **250 KB** (el mayor); *Primer Ajuste* elige también el de **250 KB** (el primero donde cabe, ya que en el de 100 KB no entra).

**23. Un sistema paginado tiene páginas de 4096 bytes y un proceso ocupa 10.000 bytes. ¿Cuánta fragmentación interna provoca?**
**Respuesta: 2288 bytes.** Usa 3 páginas ($3 \times 4096 = 12.288\text{ bytes}$); sobran $12.288 - 10.000 = 2288\text{ bytes}$ en la última página.

**24. Si en un sistema paginado disminuimos el tamaño de página a la mitad (manteniendo espacios lógico y físico), ¿qué pasa con la tabla de páginas?**
a) Se reduce a la mitad el número de entradas. b) **Se duplica el número de entradas, pero cada entrada mantiene el mismo tamaño.** c) Aumenta el tamaño de cada entrada. d) No cambia nada.
**Respuesta: b.** Al haber el doble de páginas lógicas hay el doble de entradas, pero cada entrada sigue guardando el número de marco y los bits de control.

**25. En paginación con páginas de 1024 bytes, un proceso emite la dirección lógica 3500. Si no nos dan la tabla de páginas, ¿cuál de estas podría ser su dirección física: a) 4500, b) 5548, c) 6000, d) 7168?**
**Respuesta: b (5548).** El desplazamiento es $3500 \bmod 1024 = 428$. La dirección física debe tener ese mismo desplazamiento: $5548 = 5 \times 1024 + 428$.

**26. ¿Quién pone a 1 y quién pone a 0 el bit de referencia (R) de una entrada de la tabla de páginas?**
**Respuesta:** Lo pone a 1 el **hardware** cada vez que se accede a la página, y lo pone a 0 el **sistema operativo** periódicamente.

**27. ¿Qué algoritmo de reemplazo utiliza el bit de referencia (R) como mejora sobre FIFO?**
**Respuesta: Segunda Oportunidad (o algoritmo del Reloj)**, que sirve como aproximación eficiente a **LRU**.

**28. ¿Cuál es la principal desventaja de una tabla de páginas multinivel?**
a) Aumenta la fragmentación interna. b) **Incrementa el número de accesos a memoria por cada referencia.** c) Impide usar memoria virtual. d) Aumenta el tamaño de la dirección física.
**Respuesta: b.** Hay que recorrer varios niveles de tablas en RAM antes de llegar al dato.

**29. ¿Cuál es la principal ventaja de una tabla de páginas invertida?**
**Respuesta: reduce drásticamente el espacio de memoria dedicado a la traducción**, ya que su tamaño es proporcional a la RAM física y no al espacio virtual de cada proceso.

**30. En segmentación simple, ¿qué tipos de fragmentación existen?**
**Respuesta:** **Existe fragmentación externa** (requiere compactación), pero **NO existe fragmentación interna**.

**31. ¿Quién se encarga de dividir un programa fuente en segmentos lógicos (código, datos, pila)?**
a) La MMU. b) El planificador a corto plazo. c) **El compilador.** d) El gestor de discos.
**Respuesta: c.**

**32. ¿En cuál de estos esquemas es más sencillo compartir un módulo reentrante (código compartido entre procesos)?**
a) Paginación pura. b) **Segmentación.** c) Particiones fijas. d) Particiones dinámicas.
**Respuesta: b.** Basta con que una entrada de la tabla de segmentos de cada proceso apunte al mismo segmento de código.

**33. En segmentación paginada, una dirección virtual tiene el formato $(s, p, d)$. ¿Qué representa $p$?**
a) El número de página dentro del proceso. b) **El número de página dentro del segmento $s$.** c) El desplazamiento dentro del segmento. d) El número de marco físico.
**Respuesta: b.**

**34. En un sistema con segmentación paginada se ejecutan 4 procesos y cada proceso tiene 3 segmentos. ¿Cuántas tablas de páginas existen en total?**
**Respuesta: 12 tablas de páginas** ($4 \times 3$, una tabla de páginas por cada segmento de cada proceso).

**35. En segmentación paginada con páginas de 4096 bytes, un proceso emite la dirección lógica `(1, 9000)`. ¿Cuál es su desglose `(segmento, página, desplazamiento)`?**
**Respuesta: `(1, 2, 808)`** ($9000 = 2 \times 4096 + 808$).

**36. ¿En qué esquema de memoria es más lenta la traducción de dirección lógica a física (sin TLB)?**
a) Particiones dinámicas. b) Paginación de 1 nivel. c) **Segmentación paginada.** d) Segmentación simple.
**Respuesta: c.** Sin TLB requiere 3 accesos a memoria (tabla de segmentos + tabla de páginas + dato).

**37. En paginación simple, el acceso a RAM tarda 20 ns y a la TLB 5 ns. Si la tasa de aciertos en TLB es del 80%, ¿cuál es el tiempo medio efectivo de acceso (EAT)?**
**Respuesta: 29 ns.** $\text{EAT} = 0,80 \times (5 + 20) + 0,20 \times (5 + 20 + 20) = 20 + 9 = 29\text{ ns}$.

**38. Con los mismos tiempos anteriores ($t_{\text{TLB}} = 5\text{ ns}$, $t_{\text{RAM}} = 20\text{ ns}$), si el tiempo medio efectivo medido es de 27 ns, ¿cuál es la tasa de fallo de la TLB?**
**Respuesta: 10%.** $27 = 5 + (2 - h) \times 20 \Rightarrow 22 = (2 - h) \times 20 \Rightarrow 2 - h = 1,1 \Rightarrow h = 0,90$ (acierto 90%, fallo 10%).

**39. ¿De qué depende el número de entradas de la TLB?**
a) Del número de marcos de RAM. b) Del tamaño de página. c) Del grado de multiprogramación. d) **De ninguno de esos datos; es un tamaño fijo fijado por el hardware.**
**Respuesta: d.**

**40. Si en una TLB el porcentaje de aciertos baja del 99% al 90%, ¿qué consecuencia directa tiene?**
a) Aumenta la tasa de fallos de página. b) **Aumenta el tiempo efectivo medio de acceso a memoria.** c) Aumenta la fragmentación interna. d) Crece la tabla de páginas.
**Respuesta: b.**

**41. Cuando un proceso sufre un fallo de página durante su ejecución, ¿a qué estado pasa?**
a) Preparado. b) **Bloqueado.** c) Suspendido. d) Terminado.
**Respuesta: b.** Queda bloqueado esperando a que la E/S de disco cargue la página en un marco.

**42. ¿Puede un proceso de 25 páginas provocar menos fallos de página que otro de 10 páginas?**
**Respuesta: Sí**, si el proceso de 25 páginas tiene mayor localidad de referencia (reutiliza constantemente unas pocas páginas).

**43. ¿Un proceso de 50 páginas provoca como mínimo 50 fallos de página al ejecutarse?**
**Respuesta: Falso.** Si durante esa ejecución solo accede a 12 páginas distintas, provocará como mucho 12 fallos (si hay marcos suficientes).

**44. En un sistema de paginación con ventana de conjunto de trabajo $\Delta = 4$, tras referenciar `2, 5, 2, 7`, el conjunto de trabajo es `{2, 5, 7}`. Si ahora se referencia la página `5`, ¿cuál es el nuevo conjunto de trabajo?**
**Respuesta: `{2, 5, 7}`.** Como la página ya estaba dentro del conjunto de trabajo, este no cambia.

**45. Si un proceso ya tiene todo su conjunto de trabajo cargado en memoria principal y el SO le asigna 5 marcos adicionales, ¿qué ocurrirá?**
a) Bajará drásticamente su tasa de fallos. b) Subirá su tasa de fallos. c) **Su tasa de fallos de página no variará sustancialmente.** d) Se producirá hiperpaginación.
**Respuesta: c.** Ya estaba en la zona estable de fallos mínimos.

**46. En un sistema con 3 marcos vacíos y la cadena `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5`, ¿cuántos fallos produce FIFO?**
**Respuesta: 9 fallos.** (Si se aumenta a 4 marcos con esta misma cadena, FIFO produce **10 fallos**: ejemplo clásico de la **anomalía de Belady**).

**47. ¿Qué diferencia hay entre reemplazo local y reemplazo global?**
**Respuesta:** En el **local**, cada proceso solo puede elegir víctima entre sus propios marcos asignados; en el **global**, puede reemplazar marcos de otros procesos.

**48. Una dirección lógica de 64 bits se divide en 52 bits para número de página y 12 bits para desplazamiento. ¿Cuántas páginas tiene el espacio lógico y cuánto mide cada una?**
**Respuesta:** **$2^{52}$ páginas** y cada página mide **$2^{12}$ bytes (4 KiB)**.

</details>

<details>
<summary>Procesos y planificación (34 preguntas: 49 a 82)</summary>

**49. ¿Qué transición NO es posible?**
a) Listo → Ejecución. b) Ejecución → Bloqueado. c) **Bloqueado → Ejecución.** d) Bloqueado → Listo.
**Respuesta: c.**

**50. ¿Qué devuelve `fork()` al proceso hijo?**
**Respuesta: 0.**

**51. ¿Cuántos procesos hay en total tras ejecutar `fork(); fork(); fork();`?**
**Respuesta: 8** (2³).

**52. ¿Cuántas veces se imprime `x` en `if (fork() == 0) exec(...); printf("x");` si `exec` tiene éxito?**
**Respuesta: 1** (solo la imprime el padre; en el hijo `exec` sustituye el programa).

**53. ¿Cuál es el PID de un proceso tras ejecutar `exec`?**
**Respuesta: el mismo.**

**54. ¿Cómo se llama a un proceso que ha terminado pero cuyo padre no ha hecho `wait`?**
**Respuesta: zombi.**

**55. ¿Qué pasa si un hilo de usuario hace una llamada bloqueante?**
**Respuesta: se bloquea todo el proceso.**

**56. ¿Qué es privado de cada hilo?**
**Respuesta: la pila, el contador de programa y los registros.**

**57. ¿Qué planificador se ejecuta con más frecuencia?**
**Respuesta: el de corto plazo.**

**58. ¿Qué algoritmo da el menor tiempo de espera medio?**
**Respuesta: SJF** (y SRTF si es expulsivo).

**59. ¿Qué problema tiene la planificación por prioridades y cómo se resuelve?**
**Respuesta: inanición, con envejecimiento (aging).**

**60. Con RR, si el quantum es enorme, ¿a qué algoritmo se parece?**
**Respuesta: FCFS.**

**61. Tres procesos llegan en t = 0 con ráfagas 24, 3 y 3. ¿Cuál es el tiempo de espera medio con FCFS (orden P1, P2, P3)?**
**Respuesta: 17 ms** ((0 + 24 + 27) / 3).

**62. ¿Cuál es el tiempo de retorno de un proceso que llega en t = 2, tiene una ráfaga de 5 y termina en t = 14?**
**Respuesta: 12** (14 − 2). Espera = 12 − 5 = 7.

**63. ¿Cuál es la diferencia fundamental entre un programa y un proceso?**
**Respuesta:** El **programa es una entidad pasiva/estática** (un fichero ejecutable en disco), mientras que el **proceso es una entidad activa/dinámica** en ejecución (con contador de programa, pila y recursos asignados).

**64. ¿Qué elemento NUNCA se almacena dentro del Bloque de Control de Proceso (BCP)?**
a) El contador de programa (PC). b) El identificador de proceso (PID). c) **El gestor de interrupciones.** d) Los registros de la CPU.
**Respuesta: c.** El gestor de interrupciones es parte del código del núcleo del SO, no del BCP de un proceso.

**65. De toda la información almacenada en el BCP, ¿cuál es indispensable para reanudar un proceso exactamente donde fue interrumpido?**
**Respuesta: la información de estado del procesador** (registros generales, contador de programa y puntero de pila).

**66. ¿Cuántos BCP existen en un sistema operativo en un momento dado?**
**Respuesta: un BCP por cada proceso creado/activo en el sistema** (no solo para los que están en ejecución o preparados).

**67. ¿Un proceso en estado "Preparado" puede invocar una llamada al sistema?**
**Respuesta: No.** Solo un proceso que esté actualmente **"En Ejecución"** en la CPU puede ejecutar instrucciones y realizar llamadas al sistema.

**68. ¿Desde qué estados se puede suspender un proceso (pasarlo a memoria secundaria)?**
a) Solo desde Bloqueado. b) Solo desde Preparado. c) Solo desde En Ejecución. d) **Desde cualquiera de los tres (En Ejecución, Preparado o Bloqueado).**
**Respuesta: d.**

**69. Cuando termina una operación de E/S y el controlador lanza una interrupción, ¿qué hace el SO con el proceso que la esperaba?**
a) Le asigna directamente la CPU. b) **Lo pasa del estado Bloqueado a la cola de Preparados.** c) Lo pasa a Suspendido. d) Lo finaliza.
**Respuesta: b.**

**70. En un sistema multihilo, ¿qué situación es imposible por definición?**
a) 5 procesos y 10 hilos. b) 5 procesos y 5 hilos. c) **10 procesos y 5 hilos.** d) 1 proceso y 8 hilos.
**Respuesta: c.** Todo proceso tiene al menos 1 hilo de ejecución, por lo que el número de hilos siempre es mayor o igual al de procesos.

**71. ¿Qué diferencia existe en la planificación si usamos hilos a nivel de núcleo frente a hilos a nivel de usuario?**
**Respuesta:** Con **hilos a nivel de núcleo**, el SO planifica cada hilo independientemente (aprovecha varias CPUs y si un hilo se bloquea los demás siguen), pero **no se puede aplicar un algoritmo de planificación distinto por cada proceso**.

**72. ¿Qué componente del SO se encarga de realizar físicamente el cambio de contexto y entregar la CPU al proceso elegido?**
a) El planificador a largo plazo. b) El planificador a medio plazo. c) **El despachador (*dispatcher*).** d) La cola de preparados.
**Respuesta: c.** El *scheduler* selecciona el proceso y el *dispatcher* ejecuta el cambio de contexto.

**73. ¿Qué diferencia hay entre lo que se guarda en un cambio de contexto entre hilos del MISMO proceso frente a hilos de DISTINTOS procesos?**
**Respuesta:** Entre hilos del **mismo proceso** solo se guardan/restauran registros, puntero de pila y PC (en el BCH); entre hilos de **distintos procesos**, además hay que cambiar el **puntero a la tabla de páginas** (y vaciar la TLB).

**74. ¿Qué función desempeña el planificador a largo plazo?**
**Respuesta: controlar el grado de multiprogramación**, decidiendo qué trabajos nuevos pasan de disco a memoria principal (cola de preparados).

**75. ¿Qué función desempeña el planificador a medio plazo?**
**Respuesta: realizar el intercambio (*swapping*)** de procesos entre memoria principal y disco (suspender y reanudar procesos).

**76. ¿A qué tiempo de la vida de un proceso afectan los algoritmos de planificación de CPU?**
a) Al tiempo en la cola de bloqueados. b) **Al tiempo que pasa en la cola de preparados/listos.** c) Al tiempo de ejecución en CPU. d) Al tiempo de E/S.
**Respuesta: b.**

**77. En un sistema con Round Robin, todos los procesos reciben un porcentaje similar de CPU excepto uno que recibe apenas un 5%. ¿Cuál es la causa más probable?**
**Respuesta:** Ese proceso realiza mucha E/S y **no agota su cuanto de CPU** con frecuencia (se bloquea voluntariamente antes de consumir el cuanto).

**78. En Round Robin, tenemos $N$ procesos en la cola de preparados, la CPU queda libre y el cuanto es $Q$ (despreciando cambios de contexto). En el peor caso, ¿cuánto tardará la CPU en atender al menos una vez a todos?**
**Respuesta: $N \times Q$ segundos.**

**79. En un sistema con planificación Round Robin, si el cuanto $Q$ es excesivamente pequeño, ¿qué ocurre?**
**Respuesta:** **Los cambios de contexto penalizan el rendimiento del sistema** (aumenta la sobrecarga y el tiempo de espera medio).

**80. Ordena de menor a mayor sobrecarga para el SO los siguientes algoritmos: SRT, FIFO y Colas Multinivel con Realimentación.**
**Respuesta:** **FIFO → SRT → Colas Multinivel con Realimentación.**

**81. Una tarea $T_1$ de 10 u.t. lleva ejecutadas 5 u.t. (le quedan 5 u.t.) cuando llega $T_2$ con ráfaga de 6 u.t. ¿Qué proceso se ejecuta a continuación con SJF y con SRT?**
**Respuesta:** **Sigue ejecutándose $T_1$ en ambos casos** (en SJF porque no es expropiativo, y en SRT porque a $T_1$ le quedan 5 u.t., que es menor que las 6 u.t. de $T_2$).

**82. El reloj hardware de un sistema va a 3 GHz y el reloj de interrupciones a 250 Hz. ¿Cómo debe ser la duración del cuanto de planificación?**
**Respuesta:** **Superior al periodo del reloj de interrupciones** (el cuanto se mide como un múltiplo de las interrupciones del reloj periódico).

</details>

<details>
<summary>Ficheros, E/S y discos (28 preguntas: 83 a 110)</summary>

**83. ¿Qué ocurre al hacer `unlink` de un fichero con contador de enlaces 2?**
**Respuesta: el contador baja a 1 y el fichero sigue existiendo.**

**84. ¿Dónde se guarda el nombre de un fichero en UNIX?**
**Respuesta: en el directorio**, no en el inodo.

**85. ¿Qué tipo de enlace queda colgante si se borra el fichero original?**
**Respuesta: el enlace simbólico.**

**86. ¿Puede un enlace físico cruzar sistemas de ficheros?**
**Respuesta: No.**

**87. ¿Cuántos accesos a disco cuesta leer el bloque lógico 5 de un fichero con asignación enlazada (sin cachés)?**
**Respuesta: 6.**

**88. ¿Qué ventaja tiene la FAT sobre la asignación enlazada simple?**
**Respuesta:** los punteros están en una tabla (en memoria) y **el acceso directo es rápido**; además los bloques de datos no pierden espacio.

**89. ¿Qué método de asignación sufre fragmentación externa?**
**Respuesta: la contigua.**

**90. ¿Cuál es la ventaja del DMA?**
**Respuesta:** transfiere **bloques** sin intervención de la CPU, que solo es interrumpida **al final**.

**91. ¿Para qué sirve el SPOOLing?**
**Respuesta:** para dispositivos que **no se pueden compartir** (impresora): los trabajos se guardan en una cola en disco y se atienden de uno en uno.

**92. ¿Qué diferencia hay entre buffer y caché?**
**Respuesta:** la caché guarda una **copia** de datos que existen en otro lugar para acelerar el acceso. El buffer puede contener la **única copia** de los datos.

**93. ¿Qué algoritmo de planificación de disco puede producir inanición?**
**Respuesta: SSTF.**

**94. ¿Qué RAID no tolera ningún fallo de disco?**
**Respuesta: RAID 0.**

**95. 5 discos de 2 TB en RAID 5: ¿capacidad útil?**
**Respuesta: 8 TB** ((5 − 1) · 2).

**96. ¿De qué depende el tamaño de la tabla FAT en un disco?**
a) Del número de archivos. b) Del número de directorios. c) **Del tamaño del disco (número total de bloques).** d) De la profundidad de carpetas.
**Respuesta: c.** La FAT tiene exactamente una entrada por cada bloque/clúster del volumen.

**97. Un sistema FAT tiene entradas de 16 bits y bloques de 64 KB. ¿Cuál es el tamaño máximo teórico de un archivo?**
**Respuesta: 4 GB.** Con 16 bits se direccionan $2^{16} = 65.536\text{ bloques}$; $65.536 \times 64\text{ KB} = 2^{16} \times 2^{16}\text{ B} = 2^{32}\text{ B} = 4\text{ GB}$.

**98. Un sistema usa asignación enlazada simple con bloques de 512 bytes y punteros de 2 bytes. ¿Cuál es la cantidad máxima neta de datos de un fichero?**
**Respuesta: $510 \times 2^{16}$ bytes.** De cada bloque de 512 B, 2 B se gastan en el puntero al siguiente bloque (quedan 510 B netos), y con 2 B (16 bits) se direccionan hasta $2^{16}$ bloques.

**99. ¿Qué sistema de ficheros NO necesita un mapa de bits (*bitmap*) para gestionar el espacio libre?**
**Respuesta: FAT**, porque la propia tabla FAT marca qué bloques están libres y cuáles enlazados.

**100. ¿Cuánto ocupa un mapa de bits (*bitmap*) para gestionar el espacio libre de un disco?**
**Respuesta: tantos bits como bloques totales tenga el disco** (1 bit por bloque, esté libre u ocupado).

**101. Un disco de 40 MB con bloques de 2 KB usa una lista de bloques libres con direcciones de 16 bits (2 bytes). Si todo el disco está libre, ¿cuántos bloques ocupa como máximo la lista?**
**Respuesta: 21 bloques.** Total bloques = $40\text{ MB} / 2\text{ KB} = 20.480\text{ bloques}$. Guardar 20.480 punteros de 2 B ocupa $40.960\text{ B} = 20\text{ bloques}$ exactos, más **1 bloque adicional** para los punteros de encadenamiento entre bloques de la lista = 21 bloques.

**102. Un inodo UNIX tiene 12 punteros directos, 8 indirectos simples, 2 doblemente indirectos y 1 triplemente indirecto. Si cada bloque de índices guarda $h$ direcciones, ¿cuál es el tamaño máximo en bloques de un archivo?**
**Respuesta: $12 + 8h + 2h^2 + h^3$ bloques.**

**103. En UNIX, ¿los punteros directos del inodo se usan únicamente para ficheros pequeños?**
**Respuesta: Falso.** Los primeros bloques de *cualquier* fichero (grande o pequeño) se almacenan siempre en los punteros directos.

**104. ¿Qué operación en UNIX NO consume un nuevo inodo?**
a) Crear un fichero vacío. b) Crear un directorio. c) Crear un enlace simbólico. d) **Crear un enlace duro (*hard link*).**
**Respuesta: d.** El enlace duro crea una nueva entrada de directorio que apunta al mismo inodo existente.

**105. Al verificar la coherencia de un sistema UNIX se detecta un inodo al que apuntan 5 entradas de directorio, pero su contador de enlaces vale 4. ¿Qué riesgo existe?**
**Respuesta: incoherencia grave:** al borrar 4 de las entradas el contador llegará a 0 y **se liberarán los bloques de datos mientras sigue existiendo una 5ª entrada de directorio apuntando a ellos**.

**106. En el caso inverso: apuntan 3 entradas de directorio a un inodo, pero su contador de enlaces vale 4. ¿Qué ocurre?**
**Respuesta:** Cuando se borren las 3 entradas el contador quedará a 1 (nunca llegará a 0), por lo que **se desperdiciarán los bloques de datos** al no liberarse nunca.

**107. ¿Cuál de los componentes del tiempo de acceso a disco suele ser el más lento y penaliza más?**
a) Tiempo de transferencia. b) Latencia rotacional. c) **Tiempo de búsqueda (*seek time*).** d) Tiempo de acceso a RAM.
**Respuesta: c.** Mover mecánicamente el brazo hasta el cilindro correcto es la operación más lenta.

**108. ¿De qué depende el tiempo de búsqueda (*seek time*) de un disco duro?**
**Respuesta:** Únicamente de la distancia en pistas/cilindros que debe desplazarse el brazo (**no depende ni del tamaño del sector ni de la velocidad de rotación**).

**109. La cabeza del disco está en el cilindro 105 moviéndose hacia cilindros menores y llegan peticiones para `100, 201, 65, 3, 107, 1`. ¿En qué orden se atienden con SCAN y con SSTF?**
**Respuesta:** Con **SCAN** (baja hasta el extremo y vuelve): `100, 65, 3, 1, 107, 201`. Con **SSTF** (siempre el más cercano): `107, 100, 65, 3, 1, 201`.

**110. ¿Qué diferencia hay entre *buffering* y *SPOOLing* respecto al almacenamiento que utilizan?**
**Respuesta:** El ***buffering* utiliza memoria principal (RAM)** y solapa E/S y CPU de un mismo proceso; el ***SPOOLing* utiliza disco** y permite compartir dispositivos exclusivos entre distintos procesos.

</details>

<details>
<summary>Arquitectura del SO (10 preguntas: 111 a 120)</summary>

**111. ¿En qué modo se ejecuta la shell?**
**Respuesta: en modo usuario.**

**112. ¿Cuál de estas es una instrucción privilegiada?**
**Respuesta: las de E/S** (también modificar registros de memoria y deshabilitar interrupciones).

**113. ¿Qué mecanismo asegura que el SO recupera la CPU de un proceso en bucle infinito?**
**Respuesta: el temporizador (timer).**

**114. ¿Qué diferencia hay entre interrupción y excepción?**
**Respuesta:** la interrupción es **asíncrona** y viene de un dispositivo; la excepción es **síncrona** y la provoca la instrucción en curso.

**115. ¿Qué ventaja tiene un microkernel?**
**Respuesta:** mayor **fiabilidad y extensibilidad**; su coste es el **menor rendimiento** por la comunicación entre servicios.

**116. ¿Cuál de estos tipos de sistemas operativos es imposible por definición?**
a) Sistema por lotes no multiprogramado. b) Sistema de tiempo real multiprogramado. c) **Sistema de tiempo compartido no multiprogramado.** d) Sistema multiusuario multiprogramado.
**Respuesta: c.** Para compartir el tiempo de CPU entre varios usuarios interactivos es imprescindible tener varios procesos en memoria (multiprogramación).

**117. ¿Qué diferencia hay entre concurrencia y paralelismo?**
**Respuesta:** El **paralelismo** requiere **varias CPUs** (ejecución física simultánea); la **concurrencia** puede darse en **una sola CPU** intercalando la ejecución de varios procesos.

**118. ¿Cuándo se expulsa o lleva al disco el núcleo (kernel) del sistema operativo?**
**Respuesta: nunca.** Mientras el sistema esté activo, el núcleo reside permanentemente en memoria principal.

**119. Mientras el núcleo está atendiendo una llamada al sistema, llega una interrupción hardware. ¿En qué modo se atiende?**
**Respuesta: en modo núcleo/supervisor** (toda interrupción se atiende siempre en modo núcleo).

**120. En un sistema con máquinas virtuales, ¿cuántos núcleos o kernels de SO pueden ejecutarse simultáneamente en una misma CPU?**
**Respuesta: uno** en cada instante (o bien el de la máquina anfitriona/hipervisor, o bien el de una de las máquinas virtuales).

</details>
 
---