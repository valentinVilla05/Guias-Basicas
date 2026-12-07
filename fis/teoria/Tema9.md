# Tema 9. Fundamentos del Diseño de Software 
 
> **Idea central:** el **análisis** dice **QUÉ** hace el sistema; el **diseño** dice **CÓMO** se construye.
>
> `Requisitos → Clases de análisis (Tema 8) → DISEÑO (Tema 9) → Código`
 
---
 
## 1. ¿Qué es el diseño?
 
- **Definición (Taylor, 1959):** definir un sistema con **suficiente detalle como para poder construirlo**.
- Es la **primera fase de construcción** (dominio de la **solución**). El análisis trabaja en el dominio del **problema**.
- Cuándo se hace depende del **ciclo de vida** elegido.
 
### Tipos de diseño
 
| Vertiente | Tipos |
|---|---|
| **Gestión** | Preliminar → Detallado |
| **Técnica** | Datos → Arquitectónico → Componentes → Interfaz |
 
Las dos vertientes **se solapan** (el preliminar cubre los primeros pasos técnicos y el detallado, los últimos).
 
---
 
## 2. Análisis vs. diseño
 
| | **Análisis** | **Diseño** |
|---|---|---|
| Pregunta | ¿**Qué** debe hacer? | ¿**Cómo** lo hace? |
| Perfil | **Analista:** entiende la organización y sus requisitos | **Diseñador:** especifica un sistema que los cumpla |
| Resultado | Clases con lo esencial | Clases con **tipos, visibilidad, atributos y métodos de apoyo** |
 
```
Análisis:   Reserva { fechaInicio, crear() }
                         │  (se añade detalle)
                         ▼
Diseño:     Reserva { -fechaInicio: DateTime, -estado, -usuario, -vehículo,
                      +crear(), +cancelar(), +getFechaInicio() }
```
 
**¿Dónde acaba uno y empieza el otro?**
- **Cascada:** transición clara.
- **Iterativo:** se analiza una parte y se diseña después, pero **pueden ir en paralelo**.
- Regla de oro: **primero saber qué hacer, luego decidir cómo**.
 
---
 
## 3. Diseño tradicional vs. iterativo
 
### Tradicional
`Análisis O.O. → Diseño O.O. → Programación O.O.` (bloques separados)
 
**Problemas:** equilibrio dudoso entre actividades, equipos de análisis y diseño que no hablan entre sí, el cliente quiere ver el "qué" antes de pagar el diseño, y el entorno de desarrollo se elige tarde.
 
### Iterativo
```
Planificar/requisitos → CONSTRUIR (análisis = alto nivel,
                        diseño = bajo nivel) → Implementar → Probar → Instalar
                         ▲______________ se repite por partes ______________|
```
 
| Ventaja | Qué significa | En Scrum / Kanban |
|---|---|---|
| **Riesgos** | Se detectan pronto | Un incremento funcional por **sprint** |
| **Cambios** | Se controlan | El **backlog** se reordena cada sprint |
| **Aprendizaje** | Todo el equipo participa desde el inicio | Equipo único + **retrospectivas** |
| **Calidad** | Se prueba desde el principio | Pruebas desde el día 1 y **CI/CD** |
 
Un sprint = **diseño iterativo a pequeña escala**.
 
---
 
## 4. Conceptos fundamentales de diseño
 
Son **complementarios**; SOLID (sección 5) los reúne después.
 
### 4.1 Abstracción
Quedarse con lo importante en **varios niveles**: arriba, solución a grandes rasgos; abajo, detalle implementable.
 
- **Funcional:** una secuencia de instrucciones con una función concreta (ej. `desbloquear`).
- **De datos:** un tipo de dato **más sus métodos permitidos** (ej. `Vehículo`).
 
### 4.2 Patrones
**Patrón = solución probada a un problema general**, que se adapta ajustando detalles.
 
| Tipo | Abarca |
|---|---|
| **Arquitectónico** | Estructura global y relación entre subsistemas |
| **De diseño** | Clases y relaciones que resuelven un problema frecuente |
| **De código** | Un algoritmo, protocolo o comunicación concreta |
 
**Catálogo GoF (1994): 23 patrones de diseño**
 
| Grupo | Para qué sirve | Patrones |
|---|---|---|
| **Creación (5)** | Crear objetos | Abstract Factory, Builder, **Factory Method**, Prototype, Singleton |
| **Estructura (7)** | Organizar clases y relaciones | **Adapter**, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| **Comportamiento (11)** | Repartir tareas e interacciones | Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, **Template Method**, Visitor |
 
**Vigencia:** siguen válidos. Los frameworks integran algunos (la *inyección de dependencias* sustituye al Factory; el *for-each* es el Iterator). Aun así, hay que entender **qué problema resuelve** cada uno.
 
#### Los tres patrones del tema
 
**Factory Method** → *"las subclases deciden QUÉ objeto crear"*
```
Cliente                       Pedido
 # creaPedido()  (abstracto)    ▲
   ▲                       ┌────┴─────┐
ClienteContado  → crea → PedidoContado
ClienteCrédito  → crea → PedidoCrédito
```
 
**Adapter** → *"traduce una interfaz a la que espera el cliente"*
```
ControladorTrayecto ──▶ «interface» PasarelaPago
                              ▲
                   AdaptadorPasarelaBanco ──▶ PasarelaBanco (externa, no modificable)
```
El cliente llama a `cobrar()` sin saber que hay un adaptador por detrás.
 
**Template Method** → *"pasos fijos en la clase padre, pasos variables en las hijas"*
```
Pedido.calculaImporteIVA() {
    calculaIVA();            ← VARIABLE (PedidoEspaña 21 %, PedidoPortugal 23 %)
    importeConIVA = ...;     ← FIJO
}
```
*(Tipos de IVA vigentes en 2026; revisar periódicamente.)*
 
### 4.3 Modularidad
> Dividir el software en **módulos** con nombre propio que, juntos, cumplen los requisitos. Es lo que hace un programa **manejable**.
 
- **Divide y vencerás:** la complejidad y el esfuerzo del conjunto son **mayores que la suma de las partes**, así que conviene partir el problema.
- **Pero no a lo loco:** hay un **número óptimo de módulos**.
 
```
Coste
  │\                      /   ← coste de integración sube (muchos módulos)
  │ \     coste total    /
  │  \       ____       /
  │   \_____/    \_____/
  │    coste de desarrollo ↓ baja con más módulos... 
  └───────────────────────────── nº de módulos
              ▲ óptimo (mínimo del coste total)
```
*(Más módulos: más coste de integración, módulos más simples. Menos módulos: módulos gigantes y difíciles de entender.)*
 
Preguntas al dimensionar un módulo: **¿qué contiene?** (contenido) y **¿cuánto ocupa?** (tamaño).
 
### 4.4 Independencia funcional
Módulos lo más independientes posible. Se mide con:
 
| Medida | Qué mide | Objetivo |
|---|---|---|
| **Acoplamiento** | Dependencia **entre** módulos | **BAJO** |
| **Cohesión** | Lo bien que **encaja lo de dentro** de un módulo | **ALTA** |
 
- **Baja cohesión**: un `GestorGeneral` que hace reservas, tarifas y correos.
- **Alto acoplamiento**: un controlador que toca los atributos internos de `Vehículo`.

> Lo correcto: clases con **un propósito claro** que se hablan **solo por su interfaz**.
 
### 4.5 Ocultamiento de información (encapsulamiento)
Cada módulo **esconde sus detalles** y solo ofrece una **interfaz bien definida**.
 
```
 Clientes ──▶ [ interfaz pública: desbloquear(), estáDisponible() ]
                          │
                  ┌───────▼────────┐
                  │    *SECRETO*   │  algoritmos, estructuras de datos,
                  └────────────────┘  detalles externos, política de recursos
```
**Ventaja:** si algo interno cambia, **el error no se propaga** al resto.
 
### 4.6 Refinamiento por pasos (Wirth)
Diseño **descendente**: se parte de lo general y se añade detalle poco a poco.
 
```
Nivel 1: desbloquear = comprobar reserva + abrir cerradura + registrar inicio
            ↓
Nivel 2: abrir cerradura = enviar orden + esperar + reintentar si falla
            ↓
Nivel 3: repetir hasta 3 veces; si no responde, avisar al operador
```
**Se hace:** descomponer, aislar aspectos, **posponer** decisiones de representación y comprobar que cada paso respeta el anterior.
**Ventajas:** detalle gradual, decisiones polémicas aplazadas y **consistencia verificada continuamente**.
 
### 4.7 Clases de diseño
Se obtienen **refinando** las clases de análisis y **creando otras nuevas**. Cinco tipos:
 
| Tipo | Ejemplo |
|---|---|
| **Interfaz de usuario** | `PantallaReserva` |
| **Dominio del problema** | `Vehículo`, `Reserva` |
| **Proceso** | `CalculadorTarifa` |
| **Persistentes** | `RepositorioReservas` |
| **Sistema** | `GestorSesión`, `ServicioNotificaciones` |
 
---
 
## 5. Principios SOLID
 
Cinco principios de diseño O.O. (Robert C. Martin). **No inventan nada: ponen nombre** a conceptos ya vistos.
 
| | Principio | Idea en una línea | Equivale a |
|---|---|---|---|
| **S** | Single Responsibility | Una clase = **una razón para cambiar** | Cohesión |
| **O** | Open/Closed | **Abierto a extender, cerrado a modificar** | Polimorfismo, Template Method |
| **L** | Liskov Substitution | La **subclase sustituye** a la superclase sin problemas | Herencia |
| **I** | Interface Segregation | **Interfaces pequeñas** y específicas | Ocultamiento de información |
| **D** | Dependency Inversion | **Depender de abstracciones**, no de clases concretas | Bajo acoplamiento, Adapter |
 
### S – Responsabilidad única

> **Erróneo** 
Reserva { confirmar(), calcularTarifa(), enviarCorreo() }   ← 3 motivos de cambio

> **Correcto**
Reserva { confirmar() }   CalculadorTarifa   Notificador     ← 1 motivo cada una

*Truco:* describe la clase en una frase **sin usar "y"**.
 
### O – Abierto/cerrado
> **Erróneo** 
if (NORMAL) ... else if (NOCTURNA) ... else if (FINDE) ...   ← cada tarifa nueva = editar el código

> **Correcto**
«interface» Tarifa ◁── TarifaNormal, TarifaNocturna, ...      ← tarifa nueva = clase nueva

 
### L – Sustitución de Liskov
Si algo funciona con un `Vehículo`, debe funcionar con **cualquier subclase**.
> **Erroneo**
Bicicleta hereda calcularAutonomía() y lanza excepción → mala herencia

> **Correcto**
Vehículo ◁── VehículoMotorizado { calcularAutonomía() } ◁── Eléctrico, Combustión
   Bicicleta queda fuera de esa rama

Si un método heredado **"no tiene sentido"**, la herencia no es adecuada.
 
### I – Segregación de interfaces
> **Erroneo**
ServicioPagos { cobrar(), reembolsar(), generarInforme() }   ← todos dependen de todo

> **Correcto**
Cobro | Reembolso | InformeContable                           ← cada cliente usa solo lo suyo

 
### D – Inversión de dependencias
> **Erroneo**
ControladorTrayecto ──▶ ComponenteBanco            (alto nivel depende del bajo nivel)

> **Correcto**
ControladorTrayecto ──▶ «interface» PasarelaPago ◁── AdaptadorBanco
                          (ambos dependen de la abstracción)

- **Inversión** = el principio. **Inyección** = la técnica: la clase **recibe su colaborador desde fuera** (por constructor). Spring, Angular y .NET lo hacen automáticamente.
 
### Chuleta: síntoma → principio
 
| Si ves... | Aplica |
|---|---|
| Clase enorme que cambia por muchos motivos | **S** |
| Un `if` nuevo por cada variante | **O** (polimorfismo) |
| Subclase que lanza "no soportado" | **L** |
| Cliente que depende de métodos que no usa | **I** |
| Lógica atada a un componente concreto | **D** |
 
**Son guías, no leyes:** aplicarlos sin medida **complica** el diseño. Se retoman en el Tema 10 (arquitectura limpia y hexagonal).
 
---
 
## 6. Modelo del diseño
 
El diseño **sintetiza**, a partir de los requisitos, la estructura de **datos**, la del **programa**, la **interfaz** y los **componentes**. Actividades:
 
```
1. Datos y clases → 2. Arquitectura → 3. Interfaz → 4. Componentes
```
 
**Análisis → Diseño (Pressman, 2010):** de más abstracto a menos.
 
| Dimensión | Análisis | Diseño |
|---|---|---|
| **Arquitectura** | Requisitos y restricciones | Subsistemas, clases de diseño |
| **Interfaz** | Casos de uso, tarjetas CRC | Navegación, interfaz gráfica |
| **Componentes** | Diagramas de actividades, estados, secuencia | Diagramas de componentes |
| **Despliegue** | Diagramas de clases y comunicación | Diagramas de despliegue |
 
### 6.1 Diseño de datos y de clases
Se crea un **modelo de datos abstracto** y se **refina** hasta una forma concreta que el sistema pueda procesar. La estructura de los datos **influye mucho** en la arquitectura y en la calidad del software.
 
### 6.2 Diseño arquitectónico
**Arquitectura** (Bass, Clements y Kazman, 2003) = **componentes + propiedades visibles + relaciones entre ellos**. Es **el plano de una casa**: visión global.
 
No es el software en marcha, pero permite:
1. **Evaluar** si el diseño cumple los requisitos.
2. **Comparar alternativas** cuando cambiar aún es barato.
3. **Reducir riesgos**.
 
**Se construye a partir de:** información del dominio + modelo de análisis + estilos y patrones arquitectónicos disponibles.
 
### 6.3 Diseño de la interfaz
Define cómo **fluye la información** hacia dentro y fuera, y cómo **se comunican los componentes**.
 
- **Interfaz UML** = un **contrato** de características públicas. **No se instancia: se implementa** (realiza) por otras clases.
 
| Tipo | Qué es | Ejemplo |
|---|---|---|
| **De usuario** | Estética, ergonomía y patrones de interfaz | `AppCarSharing` |
| **Externa** | Con otros sistemas, dispositivos o redes | `PasarelaPago` |
| **Interna** | Entre componentes del propio diseño | `Tarifa` |
 
- **Diseño centrado en el usuario (ISO 9241-210):** implicar a usuarios reales, iterar con prototipos y evaluar.
- **Accesibilidad (WCAG 2.2):** el diseño debe ser **P**erceptible, **O**perable, **C**omprensible y **R**obusto.
 
### 6.4 Diseño de componentes
Es **el detalle de cada habitación** de la casa. Convierte la arquitectura en **descripción procedimental**:
- define las **estructuras de datos** locales,
- expresa los **algoritmos** internos,
- detalla la **interfaz** del componente.
 
Se modela con **diagramas de actividades** o **pseudocódigo**. (El refinamiento de `desbloquear` ya es diseño de componente.)
 
---
 
## 7. Síntesis
 
| Tema | Idea clave |
|---|---|
| Análisis vs. diseño | **Qué** vs. **cómo** |
| Diseño iterativo | Mismos beneficios que Scrum/Kanban |
| Conceptos | Abstracción, modularidad, ocultamiento, refinamiento |
| Patrones GoF | Soluciones probadas: Factory Method, Adapter, Template Method |
| SOLID | Cinco principios que **nombran** esos conceptos |
| Actividades | Datos → Arquitectura → Interfaz → Componentes |
 
### Resumen
- **Bajo acoplamiento + alta cohesión.**
- **Ocultar** lo interno, exponer **interfaces claras**.
- **Dividir** sí, pero con un **número óptimo** de módulos.
- **Refinar** por pasos y **posponer** lo difícil.
- **Patrones** = soluciones probadas (entiende el problema que resuelven).
- **SOLID** = guía, no dogma.
 