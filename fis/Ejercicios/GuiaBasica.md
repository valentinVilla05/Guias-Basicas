# Guía muy resumida de lo necesario para realizar los Ejercicios de Examen


## Diagramas Que nos pueden preguntar
 
| # | Diagrama | Tema | Responde a… | Familia |
|---|----------|------|-------------|---------|
| 1 | **Casos de uso** | 4 | ¿Qué hace el sistema y para quién? | Requisitos |
| 2 | **DFD** (Flujo de Datos) | 4 | ¿Cómo fluyen los datos entre procesos?| Análisis estructurado |
| 3 | **Máquina de estados** | 5 | ¿Por qué estados pasa **un objeto** a lo largo de su vida? | Comportamiento |
| 4 | **Actividades** | 5 | ¿Qué **acciones** se hacen y en qué orden? ¿Quién las hace? | Comportamiento |
| 5 | **Secuencia** | 6 | ¿Qué mensajes se mandan los objetos y en qué **orden**? | Interacción |
| 6 | **Comunicación** | 6 | Lo mismo, pero viendo los **vínculos** entre objetos | Interacción |
| 7 | **General de interacción** | 6 | Visión de conjunto: cómo se encadenan varias interacciones | Interacción |
| 8 | **Tiempos** | 6 | ¿Cómo cambian los estados **con plazos de tiempo**? | Interacción |
| 9 | **Clases** | 7 y 8 | ¿Qué clases hay, qué atributos/métodos tienen y cómo se relacionan? | Estructura |
| 10 | **Objetos** | 7 y 8 | ¿Qué **instancias** concretas hay y cómo se vinculan? | Estructura |
 
Además aparecen estas cosas que **no son un diagrama más pero se dibujan**: la **colaboración** (elipse discontinua, Tema 8), los **perfiles/estereotipos** (Tema 7) y las **tarjetas CRC** (Tema 8, tabla, no es diagrama).
 
> Los más probables para "dibujar" en examen: **casos de uso, máquina de estados, actividades (con calles), secuencia, clases** y el **paso de caso de uso → clases (Tema 8)**. Aprende esos 6 a fondo; los demás con lo básico.
 
---


## 1. Diagrama de casos de uso
 
### 1.1 Qué es
 
Muestra **qué funcionalidades ofrece el sistema** y **quién interactúa** con él. Es independiente de cómo se implemente.
 
![alt text](../imagenes/cuso.png)


### 1.2 Elementos
 
| Elemento | Se dibuja como | Regla |
|---|---|---|
| **Actor** | Muñeco de palos | **Siempre fuera** del sistema. Son personas, máquinas u otros sistemas (ej. *Pasarela de Pago*) |
| **Sistema** | Rectángulo grande con el nombre arriba | Delimita el alcance |
| **Caso de uso** | Elipse con verbo + complemento | "Reservar vehículo" |
| **Asociación** | Línea **continua sin flecha** actor—caso de uso | |
| **Inclusión** | Flecha **discontinua**, punta abierta, `«include»` | **Del caso base → al incluido.** Siempre se ejecuta (obligatorio) |
| **Extensión** | Flecha **discontinua**, punta abierta, `«extend»` | **Del caso extensión → al base.** Es opcional, con condición y *extension point* |
| **Generalización** (casos) | Línea continua con **triángulo hueco** | Del subcaso → al supercaso |
| **Generalización** (actores) | Igual, entre actores | Del actor hijo → al padre (puede ser abstracto) |
 
### 1.3 Truco para no confundir include y extend
 
| | `«include»` | `«extend»` |
|---|---|---|
| ¿Siempre ocurre? | **Sí** | **No**, solo si se cumple una condición |
| ¿Hacia dónde apunta la flecha? | Base → **incluido** | Extensión → **base** |
| Ejemplo | *Finalizar trayecto* **incluye** *Realizar pago* (siempre se paga) | *Aplicar tarifa nocturna* **extiende** *Finalizar trayecto* solo si `{hora > 22:00}` |
| Pregunta mental | "¿Sin esto el caso no se completa?" → include | "¿Es un extra excepcional?" → extend |
 
 
### 1.4 Dibujo paso a paso
 
1. Dibuja el rectángulo del sistema y ponle nombre.
2. Fuera, dibuja **los actores** (uno por perfil distinto).
3. Dentro, un óvalo por cada **objetivo del actor** (verbo en infinitivo).
4. Une cada actor con sus casos mediante **línea simple**.
5. Busca **subfunciones obligatorias** → `«include»` (autenticarse, pagar).
6. Busca **situaciones opcionales/excepcionales** → `«extend»` + condición + extension point.
7. Busca **actores o casos "parecidos"** → generalización.
 

### 1.5 Descripción textual del caso de uso (también cae)
 
Campos: **Nombre · Actor primario · Sistema · Participantes · Nivel (objetivo usuario/subfunción) · Condición previa · Flujo básico (lista numerada) · Alternativas** (se numeran con el paso: `4.A`, `4.A.1`…).
 
 ![alt text](../imagenes/tabla.png)


---
 
## 2. Diagrama de Flujo de Datos (DFD)
 
### 2.1 Qué es
 
Técnica **anterior a la orientación a objetos** (análisis estructurado). Muestra **cómo se mueven los datos** entre procesos. Hoy lo sustituye el diagrama de actividades.
 
![alt text](../imagenes/DFD.png)

### 2.2 Elementos
 
| Elemento | Qué representa |
|---|---|
| **Entidad externa** | Quien emite o recibe datos fuera del sistema (Usuario, Pasarela de Pago) |
| **Proceso** | Transforma datos de entrada en datos de salida (verbo: "Calcular importe") |
| **Almacén de datos** | Donde se guardan datos (Base de datos) |
| **Flujo de datos** | Flecha **con el nombre del dato** (SolicitudReserva, Importe) |
 
### 2.3 Niveles
 
- **Contexto (nivel 0):** **un solo proceso** (el sistema) rodeado de entidades externas.
- **Nivel 1:** se despliega el sistema en sus procesos principales (Reservar vehículo, Finalizar trayecto, Procesar pago…) y aparecen los almacenes.
- **Nivel 2:** se detalla **un** proceso del nivel 1 (ej. *Finalizar trayecto* → Calcular importe, Tramitar pago, Bloquear vehículo).
 
### 2.4 Reglas de diseño 
1. Cada elemento tiene **nombre único**.
2. Los flujos pueden **converger o divergir**.
3. **Procesos y almacenes** deben tener flujos de **entrada Y de salida**.
4. Los flujos **no llevan información de control** (solo datos).
5. **Balanceo:** las entradas y salidas netas de un DFD deben coincidir con las del proceso al que corresponde en el nivel superior.
 

## 3. Diagrama de máquina de estados
 
### 3.1 Qué es
 
Describe el **ciclo de vida de los objetos de UNA clase**: estados, eventos que cambian de estado, condiciones y actividades. Solo tiene sentido para objetos que **cambian de estado** (Pedido, Reserva, Vehículo), no para los que solo guardan datos.
 
![alt text](../imagenes/maq.png)
### 3.2 Elementos
 
| Elemento | Símbolo | Detalle |
|---|---|---|
| **Estado inicial** | ● (punto negro) | Uno por región |
| **Estado** | Rectángulo de **esquinas redondeadas** | Nombre = **situación con duración** (*Pagado*, *En uso*), **no** una acción |
| **Estado final** | ◉ (punto con circunferencia) | Opcional (objetos permanentes no lo tienen) |
| **Transición** | Flecha continua | Sintaxis completa: **`evento [guarda] / efecto`** |
| **Transición reflexiva** | Flecha que sale y vuelve al mismo estado | Ej. `desbloqueoFallido` en *Confirmada* |
| **Actividades internas** | Segundo compartimento del estado | `entry /` (al entrar), `do /` (mientras está), `exit /` (al salir) |
| **Estado compuesto** | Estado que contiene subestados | Con su propio inicial. Una transición que sale del **borde** afecta a **todos** los subestados |
| **Regiones ortogonales** | Estado dividido por línea **discontinua** | Dimensiones **independientes** (Desplazamiento / Batería) |
| **choice** | ◇ rombo | Decisión: guardas evaluadas **al llegar**. Pon `[else]` |
| **junction** | ● círculo pequeño relleno | Une o divide transiciones (guardas **antes**) |
| **fork** | Barra gruesa: 1 entrada, ≥2 salidas | Activa a la vez subestados de varias regiones |
| **join** | Barra gruesa: ≥2 entradas, 1 salida | Espera a que lleguen **todas** |
 
![alt text](image.png)

> Las transiciones que salen de un **fork** o entran en un **join** **no llevan evento ni guarda**.
 

### 3.3 Dibujo paso a paso
 
1. **Elige la clase** (un diagrama por clase; no mezcles Cliente + Pedido).
2. Lista los **estados** (situaciones con duración). Pregunta: *"¿en qué situaciones puede estar un objeto de esta clase?"*
3. Pon **inicial** → primer estado.
4. Dibuja las **transiciones** con su **evento** (lo que recibe el objeto: mensaje u operación).
5. Añade **guardas** `[cond]` donde un mismo evento lleva a sitios distintos.
6. Añade **efectos** `/ acción` si el enunciado dice "y entonces se reembolsa…".
7. ¿Hay un **estado final**? (si el objeto se destruye/finaliza).
8. ¿Subestados? → estado compuesto. ¿Dos dimensiones independientes? → regiones. ¿Trabajo en paralelo? → fork/join.
 

## 4. Diagrama de actividades
 
### 4.1 Qué es
 
Describe el **flujo de acciones de un proceso, caso de uso u operación**, con alternativas, concurrencia y responsables. Se parece a un diagrama de flujo pero **admite paralelismo**.

![alt text](../imagenes/ac.png)

### 4.2 Máquina de estados vs actividades
 
| | Máquina de estados | Actividades |
|---|---|---|
| Se centra en | **Un objeto** y sus estados | **Un proceso** y sus acciones |
| Rectángulo redondeado = | **Estado** (el objeto espera) | **Acción** (algo que se ejecuta hasta terminar) |
| Qué hace avanzar | Un **evento** recibido | **Terminar la acción anterior** |
| Paralelismo | Regiones ortogonales | Horquilla y sincronización |
| Responsables | El propio objeto | **Calles** (particiones) |
 
### 4.3 Elementos
 
| Elemento | Símbolo |
|---|---|
| **Nodo inicial** | ● |
| **Acción** | Rectángulo de esquinas redondeadas, **verbo** ("Validar carrito") |
| **Flujo de control** | Flecha entre nodos |
| **Decisión** | ◇ con **guardas** `[cond]` en las salidas (elige **un** camino) |
| **Fusión (merge)** | ◇ que **reúne** caminos alternativos (sin sincronizar) |
| **Horquilla (fork)** | Barra: 1 entrada → varias salidas **en paralelo** |
| **Sincronización (join)** | Barra: varias entradas → 1 salida; **espera a todas** |
| **Final de actividad** | ◉ (termina **toda** la actividad) |
| **Final de flujo** | ⊗ (termina **solo esa rama**) |
| **Calles / particiones** | Columnas (o filas) con el nombre del responsable arriba |
 

### 4.4 Dibujo
 
1. **Acciones principales** en orden, unidas por flujos. *(Reservar vehículo: Indicar zona y hora → Buscar vehículos disponibles → Seleccionar vehículo → Confirmar reserva)*
2. **Flujos alternativos:** añade decisiones con guardas; si los caminos se juntan otra vez, usa **fusión**.
3. **Responsables:** si no todo lo hace el mismo, añade **calles**, pon nombre a cada una y coloca cada acción en la suya. Las flechas **cruzan** la línea entre calles.

![alt text](../imagenes/ac2.png)


## 5. Diagrama de secuencia
 
### 5.1 Qué es
 
Muestra los **mensajes entre objetos ordenados en el tiempo**. El tiempo avanza **hacia abajo**. Cada mensaje recibido = **una operación** de la clase receptora.

### 5.2 Elementos
 
| Elemento | Cómo se dibuja |
|---|---|
| **Marco** | Rectángulo con `sd NombreDelCasoDeUso` en la esquina |
| **Línea de vida** | Rectángulo (cabeza) con `nombre : Tipo` + línea vertical **discontinua** |
| **Ocurrencia de ejecución** (activación) | Rectángulo **estrecho** sobre la línea de vida |
| **Mensaje síncrono** | Flecha con **punta rellena**: el emisor **espera** |
| **Mensaje asíncrono** | Flecha con **punta abierta**: el emisor **no espera** |
| **Mensaje de retorno** | Línea **discontinua**, punta abierta (opcional) |
| **Mensaje de creación** | Discontinua que apunta a la **cabeza** del objeto (que está más abajo) |
| **Destrucción** | Una **X** al final de la línea de vida |
| **Mensaje reflexivo** | Flecha que sale y vuelve a la misma línea; activación **anidada** |
 
Etiquetas: petición `nombre(argumentos)` · retorno `resultado = nombre(): valor`.
Líneas de vida: `:Vehículo` (anónimo), `v:Vehículo` (objeto v), `línea[i]:LíneaPedido` (elemento de colección).
 
![alt text](../imagenes/sec.png)

> Los mensajes son **horizontales o hacia abajo, nunca hacia arriba.**

Orden típico de izquierda a derecha: **Actor → «boundary» → «control» → «entity»**. Un límite por actor (persona, dispositivo, sistema externo). **Un controlador por caso de uso.**
 
#### Tipos de mensajes
![alt text](../imagenes/tm.png)

### 5.3 Fragmentos combinados
 
Rectángulo sobre las líneas de vida implicadas, con el **operador en un pentágono** arriba a la izquierda. Los operandos se separan con línea discontinua y llevan **guarda** `[ ]`.
 
| Operador | Significa | Ejemplo de examen |
|---|---|---|
| **alt** | Alternativas (**una** de varias); `[else]` | Pago aprobado / rechazado |
| **opt** | **Opcional** (ocurre o no) | Tarifa nocturna |
| **break** | **Escape**: se ejecuta en vez del resto | Vehículo no disponible → error y fin |
| **loop** | **Repetición** | Comprobar stock de cada línea |
| **par** | **Paralelo** | Enviar recibo y actualizar disponibilidad |
| **seq** | Secuenciación débil (por defecto) | — |
| **strict** | Orden estricto vertical | Protocolo de desbloqueo |
| **critical** | Región crítica (atómica) | Actualizar disponibilidad al reservar |
| **neg** | Trazas **inválidas** | Desbloquear con reserva caducada |
| **assert** | Única continuación válida | Tras código correcto, `abrir()` |
| **ignore / consider** | Ignorar / considerar solo ciertos mensajes | — |
| **ref** | **Referencia** a otra interacción ya dibujada | `ref Calcular importe` |
 
**Parámetros de loop**
 
| Sintaxis | Iteraciones |
|---|---|
| `loop` | Mínimo 0, sin límite |
| `loop(4)` | Exactamente 4 |
| `loop(1,3)` | Entre 1 y 3 (ej. intentos de desbloqueo) |
| `loop(1,*)` | Al menos 1, sin límite |


![alt text](../imagenes/fc.png)


## 6. Diagrama de comunicación
 
Misma información que el de secuencia, pero **sin eje de tiempo**: se dibujan los **objetos y los vínculos** y el orden se pone con **números**.
 
![alt text](../imagenes/comu.png)
| Expresión | Significado |
|---|---|
| `1:`, `2:` | Orden en el mismo nivel |
| `1.1:`, `1.1.1:` | Mensaje **anidado** dentro de la activación 1 |
| `1a:`, `1b:` | Mensajes **concurrentes** |
| `*[por cada…]:` | **Iteración** |
| `[guarda]:` | **Ramificación** (solo si se cumple) |
 
Cada mensaje lleva una **pequeña flecha** que indica la dirección sobre el vínculo.
 
**Secuencia vs comunicación**
 
| | Secuencia | Comunicación |
|---|---|---|
| Orden | Posición vertical | **Números** |
| Se ve mejor | Duración de activaciones | **Vínculos** |
| Complejidad | Admite fragmentos y `ref` | No los admite |
| Uso típico | Diseño detallado | **Análisis** |
 

## 7. Diagrama general de interacción
 
- Es una **vista de conjunto**: sus nodos **no son acciones**, son **interacciones** (`ref`).
- Usa notación de actividades (decisión/fusión ≈ `alt`, fork/join ≈ `par`, ciclos ≈ `loop`) pero **NO es un diagrama de actividades**: no aparecen líneas de vida ni mensajes y la ramificación debe estar **bien anidada**.
 
![alt text](../imagenes/in.png)


## 8. Diagrama de tiempos
 
- **Eje horizontal:** tiempo. **Eje vertical:** estados de cada línea de vida.
- Se usa cuando **el plazo es lo importante**. Debe ser consistente con el de secuencia.
- Se anota la restricción temporal, ej. `{t .. t+15 min}`.

![alt text](../imagenes/dtim.png)


## 9. Diagrama de clases (y de objetos)
 
### 9.1 La clase
 
```
┌────────────────────────┐
│       Vehículo         │  ← 1. Nombre (en cursiva si es abstracta)
├────────────────────────┤
│ − matrícula: String    │  ← 2. Atributos (estructura)
│ # kilometraje: Integer │
├────────────────────────┤
│ + desbloquear()        │  ← 3. Métodos (comportamiento)
│ + estáDisponible():Bool│
└────────────────────────┘
```


**Visibilidad:** `+` público · `−` privado · `#` protegido (clase y subclases) · `~` paquete.
 
**Objeto (instancia):** `v1 : Vehículo` **subrayado**, con valores: `matrícula = "1234-ABC"`.


### 9.2 Relaciones: tabla maestra
 
| Relación | Símbolo | Se lee | Ejemplo |
|---|---|---|---|
| **Asociación** | Línea | "conoce a" | Usuario – Reserva |
| **Asociación navegable** | Línea con **flecha abierta** (× = no navegable) | "conoce a" en un solo sentido | Reserva → Vehículo |
| **Agregación** | **Rombo hueco** ◇ en el lado del todo | "tiene" (parte con vida propia, compartible) | Carrito – Producto |
| **Composición** | **Rombo relleno** ◆ en el lado del todo | "se compone de" (parte muere con el todo, exclusiva) | Pedido ◆– LíneaPedido |
| **Generalización** | Línea con **triángulo hueco** hacia la superclase | "es un" | VehículoEléctrico → Vehículo |
 
**Cómo decidir (la pregunta clave):** *¿qué le pasa a la parte si desaparece el todo?*
- Desaparece → **composición** (Línea de pedido, Trayecto sin Reserva).
- Sigue existiendo → **agregación** (Producto, Vehículo si cierra la Zona).
- ¿Dudas? → **asociación simple**.


### 9.3 Herencia, abstracta, polimorfismo
 
- **Prueba:** "**es un**". Un VehículoEléctrico *es un* Vehículo ✓. Una Reserva *no es un* Vehículo ✗.
- La subclase **hereda** atributos y métodos y añade los suyos.
- **Clase abstracta:** no tiene instancias directas. Se marca con **nombre en cursiva** o **`{abstract}`** (el `«abstract»` no es UML 2.5.1; en la asignatura usa cursiva o `{abstract}`).
- **Polimorfismo:** el mismo mensaje (`calcularAutonomía()`) → cada subclase responde a su manera.
 
 
### 9.4 Multiplicidad (cardinalidad)
 
| Se escribe | Significa |
|---|---|
| `1` | exactamente uno |
| `0..1` | cero o uno |
| `*` | cero o varios |
| `1..*` | uno o varios |
| `M..N` | entre M y N |
| `N` | exactamente N |
 
> **Cómo se lee:** el número **junto a una clase** dice **cuántos objetos de ESA clase** se asocian a **un** objeto de la clase del otro extremo. Léelo en los dos sentidos.
> `Usuario 1 ——— 0..* Reserva` → "un Usuario tiene 0..* Reservas; una Reserva es de exactamente 1 Usuario".
 

## 10. Diagrama de clases
 
### 10.1 Los tres estereotipos de análisis
 
| Estereotipo | Papel | Ejemplo | Regla |
|---|---|---|---|
| **«boundary» (límite)** | Interacción sistema ↔ actores/otros sistemas | `AppCarSharing`, `InterfazPago`, `InterfazCerradura` | **Uno por cada actor/interacción distinta** (pantalla, API, cerradura) |
| **«control»** | Coordina; encapsula la conducta de **un caso de uso** | `ControladorReserva` | **Uno por caso de uso**. No guarda datos: pregunta y decide |
| **«entity» (entidad)** | Información y conducta del **dominio** | `Vehículo`, `Reserva`, `Pedido` | Son los objetos que **perduran**; los demás existen solo durante la ejecución |
 

### 10.2 Reglas del análisis
 
 ![alt text](../imagenes/comunic.png)

- El **actor** solo habla con **objetos límite**.
- El **límite** habla con el **control** (**nunca directamente con entidades**).
- El **control** coordina a las **entidades** (y puede pedir ayuda a otros controles).
- Las **entidades** no inician la conversación con el límite.
 

### 10.3 Creación paso a paso
 
> Para **cada caso de uso**: pasos 1 a 4. Cuando acabes todos: paso 5.

#### Paso 1 — Identificar la **colaboración**
Conjunto de clases que intervienen. Se dibuja con **elipse discontinua** y una flecha discontinua con triángulo hueco la une al caso de uso que realiza.
→ Colaboración *Reservar vehículo*: `AppCarSharing`, `ControladorReserva`, `Vehículo`, `Reserva`.
 
![alt text](../imagenes/col.png)


#### Paso 2 — Identificar los **objetos y vínculos** (diagrama de objetos)
- Dentro de la elipse: los objetos (`:AppCarSharing`, `:ControladorReserva`, `:Vehículo`, `:Reserva`), con **líneas = vínculos**.
- El **actor queda fuera** de la elipse y se une al objeto límite.
- Notación con iconos **o** clásica (rectángulos con `«boundary»`, `«control»`, `«entity»`).
- Son **instancias**, no clases (nombre con `:` delante).

![alt text](../imagenes/col2.png)

#### Paso 3 — **Diagrama de comunicación** (detalle de la interacción)
Añade los **mensajes numerados** sobre los vínculos:

![alt text](../imagenes/comuni.png)

#### Paso 4 — **Diagrama de clases del caso de uso**

![alt text](../imagenes/clas.png)

#### Paso 5 — **Unificar**
Junta los diagramas de todos los casos de uso: las clases compartidas (ej. `Vehículo`) salen **una sola vez** y las asociaciones se ensamblan.

![alt text](../imagenes/unif.png)