# Tema 10: Tema 10. Diseño Arquitectónico

## Introducción

* Durante el **análisis** es posible desarrollar una primera vista de la arquitectura del sistema: **la descomposición del modelo en paquetes** (diagrama de paquetes)

* El diseño arquitectonico **lanza todo el proceso de diseño**:

    * Define los elementos significativos para el desarrollo del sistema , proporciona una **imagen global de su arquitectura**

    * La **arquitectura de alto nivel** de un sistema está formada por la colección de **componentes e interfaces**

    * Los **elementos** definidos en el **diseño arquitectónico** se desarrollan en otras actividades de diseño más detalladas

> Cada paquete agrupa clases de análisis. Las **dependencias** entre paquetes son la primera vista de la arquitectura

![alt text](../imagenes/dependencias.png)

* El diseño arquitectónico **no es un paso aparte**: los procesos orientados a objetos son **procesos iterativos** y la arquitectura se va desarrollando a la vez que los detalles:
    * **Vista estática**: Diagrama de clases de diseño
    * **VIsta dinámica**: Diagramas de interacción y de comunicación

## Arquitectura y arquitectura del Software

* El término de **Arquitectura** en el desarrollo de sistemas está **derivado** de la **arquitectura en construcción**

* Los arquitectos **pueden ver el conjunto**: miran más allá de los requisitos inmediatos y se adaptan a necesidades cambiantes

* Los arquitectos solucionan los **problemas de forma creativa**: En las primeras etapas de planificación disponen de más oportunidades para entender sus empresas y desarrollar soluciones creativas y para proponer formas de reducir los costes

* Si sustituimos **edificios** por **sistemas de información** muchos arquitectos de sistemas adoptarían esta visión sin problema

### Algunas definiciones (estándar IEEE 42010-2011)

* **Sistema**: conjunto de componentes que cumple una función / funciones específicas

* **Arquitectura**: Organización fundamental de un sistema incorporada en sus componentes , en sus relaciones mutuas y en el entorno , y los principios que guían su diseño y evolución

* **Descripción de la arquitectura**: conjunto de productos qeu documentan la arquitectura

### Arquitectura del Software
* La **arquitectura del software** define y organiza un **sistema** en términos de sus **componentes de software**, incluyendo los **subsistemas y las relaciones** entre ellos y los principios que guían el diseño de ese sistema del software
* La **arquitectura del software** de un sistema es el **resultado** de la actividad de **diseño del software**

* La **arquitectura** no es el software en funcionamiento, sino una **representación que permite** al ingeniero del software

* **Analizar la eficiencia del diseño** en la resolución de los **requisitos** establecidos

* **Considerar alternativas arquitectónicas** en una etapa en la que realizar cambios en el diseoñ sigue siendo relativamente fácil

* **Reducir** los **riesgos** asociados con la construcción del software

### ¿Por qué es importante la arquitectura?
* Cuanto más crece la **complejidad** de los **sistemas**, los algoritmos y las estructuras de datos dejan de convertirse en el mayor problema

* El **diseño y la especificación** de la **estructura general del sistema** emerge como un nuevo tipo de problema: el **diseño** a nivel de **arquitectura**

* En aplicaciones OO las **clases** representan unidades de **granularidad muy fina**; en **sistemas grandes** se require hablar de unidades que representen una **funcionalidad mayor**

Así puede evolucionar la arquitectura:
* Cada **decisión** que puentea a las **interfaces** crea **acoplamiento**
* El sistema se convierte rápidamente en una **maraña de código**
![alt text](../imagenes/acc.png)

La arquitectura del software es **importante porque**:

* Las representaciones de la arquitectura del software **permiten la comunicación entre todos los participantes** interesados en el desarrollo de un sistema software

* La **arquitectura** destaca las **decisiones iniciales** relacionadas con el **diseño** que tendrá un **impacto profundo** en todo el **trabajo de la ingeniería del software** que le sigue. También es importante en el **éxito final** del sistema como entidad operativa

* La **arquitectura** coonstituye un **modelo relativamente pequeño y comprensible** de cómo está estructurado el **sistema** y como trabajan juntos sus **componentes**

## Diseño de Sistemas: Subsistemas y Arquitectura

En el diseño de un sistema es necesario tomar decisiones de alto nivel sobre su **arquitectura** y su **descomposición en subsistemas**. Estas divisiones deben basarse siempre en las clases definidas previamente en el *Diagrama de Clases del Diseño*.

Para modelar estas decisiones se utilizan principalmente dos tipos de diagramas (especialmente útiles para el ensamblaje y despliegue del sistema):

* **Diagramas de despliegue:** Describen la arquitectura física del sistema e identifican los equipos o nodos que lo componen.
* **Diagramas de componentes:** Definen cómo se agrupan las clases para formar componentes software y cómo se distribuyen estos en los nodos.


## Diagrama de Componentes

Un diagrama de componentes muestra la **organización y las dependencias** entre un conjunto de componentes. Puede considerarse un tipo especial de diagrama de clases centrado en los aspectos físicos del sistema.

* **Naturaleza física:** Pertenecen al mundo físico y representan bloques de construcción para modelar la materialización de un sistema orientado a objetos una vez implementado.
* **Propósito:** Describir el modelado de los componentes y las relaciones entre ellos.

### Elementos del Diagrama
* Componentes
* Interfaces
* Relaciones (dependencia, generalización, asociaciones y realización)
* Paquetes o subsistemas
* Instancias de algunas clases


## Concepto de Componente

Un **componente** es una unidad de software que ofrece una serie de servicios a través de una o varias interfaces.

![alt text](../imagenes/compo.png)

### Características Principales
* **Coherencia e independencia:** Es un conjunto de clases del sistema con alta coherencia interna (cohesión) y cierta independencia externa (bajo acoplamiento).
* **Encapsulación (Caja negra):** Está completamente encapsulado; su funcionamiento interno queda oculto y fuera del interés de los clientes.
* **Abstracción e intercambiabilidad:** Define una abstracción precisa mediante una interfaz bien definida, lo que permite reemplazar fácilmente versiones antiguas por otras más nuevas y compatibles sin afectar al resto del sistema.
* **Dependencias:** Un componente puede depender de otros componentes para realizar sus operaciones internas (actuando entonces como cliente de estos).
* **Identificación:** Cada componente debe tener un nombre único que lo distinga de los demás.

## Interfaces y Notación en Diagramas de Componentes

Las **interfaces** especifican los servicios propios de una clase o de un componente. La interacción con un componente se realiza **exclusivamente** a través de ellas, funcionando como el lazo de unión entre distintos componentes (tal como ocurre en arquitecturas conocidas como *COM+* o *CORBA*).

### Tipos de Interfaces
* **Interfaces suministradas (o provistas):** Describen los servicios que un componente **ofrece** al exterior. Se representan gráficamente mediante un **círculo** (notación *lollipop*).
* **Interfaces necesarias (o requeridas):** Describen los servicios que un componente **necesita** de otros para funcionar. Se representan gráficamente mediante un **semicírculo** (notación *socket*).

### Interfaces
* Los componentes se representan dentro de un **rectángulo** con el estereotipo `«component»`.
* Este estereotipo de texto puede ser reemplazado visualmente por el **icono/logo estándar de componente** en la esquina superior derecha del rectángulo.

![alt text](../imagenes/inft.png)

## Diagrama de Despliegue

Un **diagrama de despliegue** es un modelo de objetos que describe la **arquitectura física del sistema**, detallando la topología del hardware y cómo se distribuye la funcionalidad del software entre los distintos equipos o nodos.

* **Propósito:** Establece la correspondencia entre la arquitectura del software y la arquitectura física del sistema.
* **Relaciones entre nodos:** Las líneas que conectan los nodos representan vías o protocolos de comunicación entre ellos (por ejemplo: *Internet, intranet, bus de datos, TCP/IP*, etc.).
* **Funcionalidad:** La capacidad funcional de cada nodo viene definida por los componentes y artefactos de software que tiene desplegados en su interior.


## Nodos y Artefactos

Un **nodo** es un elemento físico perteneciente al mundo material que existe en tiempo de ejecución y es capaz de recibir y ejecutar software.

![alt text](../imagenes/nodo.png)
### Características de los Nodos
* **Recursos computacionales:** Representan hardware que generalmente posee memoria y capacidad de procesamiento. Ejemplos comunes son ordenadores, servidores, máquinas virtuales, consolas, terminales o dispositivos específicos.
* **Topología:** Modelan la infraestructura física sobre la que se ejecuta el sistema.
* **Identificación:** Cada nodo debe tener un **nombre unívoco** que lo distinga claramente del resto.
* **Notación gráfica:** Se representan habitualmente mediante un **cubo en tres dimensiones (prisma rectangular)** con su nombre en el interior (y opcionalmente los artefactos que contiene o líneas de asociación que representan sus vínculos de comunicación).

![alt text](../imagenes/notanodo.png)
### Artefactos (`«artifact»`)
* Los nodos contienen software en su forma física tangible, conocida como **artefacto**.
* Ejemplos de artefactos son los archivos ejecutables (`.exe`, `.jar`), bibliotecas compartidas (`.dll`, `.so`), scripts o bases de datos físicas.

## El Proceso Arquitectónico

Cuando comienza el diseño arquitectónico, es fundamental poner en **contexto** el software que se va a desarrollar.

### Definición del Contexto y Estructura
* **Entidades externas:** El diseño debe identificar las entidades externas con las que interactúa el software y definir la naturaleza de dicha interacción. Esta información proviene del modelo de análisis y de la fase de ingeniería de requisitos.
* **Refinamiento iterativo:** Una vez modelado el contexto y descritas todas las interfaces externas, el diseñador especifica la estructura del sistema y refina los componentes software que implementan la arquitectura. Este proceso se repite de forma **iterativa** hasta obtener una estructura arquitectónica completa.

### Pasos de un Desarrollo Basado en la Arquitectura
1. **Evaluar** la necesidad empresarial del sistema.
2. **Entender** los requisitos.
3. **Crear o seleccionar** la arquitectura adecuada.
4. **Representar y comunicar** la arquitectura.
5. **Analizar o evaluar** la arquitectura.
6. **Implementar** el sistema basándose en la arquitectura definida.
7. **Asegurar** que la implementación final corresponde fielmente con la arquitectura diseñada.