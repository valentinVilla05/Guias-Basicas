# Tema 5 - Seguridad en Redes - Banco de Preguntas

> Vistas en clase de mañanas del grupo A


---

## 1. Preguntas Tipo Test (Verdadero / Falso) — De Exámenes Anteriores

1. **El elemento más característico de una *honeypot* de segunda generación (GenII) es el *honeywall* (Julio 2026) ➔ Verdadero**
   * **Por qué:** El *honeywall* actúa como un puente transparente (capa 2) entre la red externa y los *honeypots*. Su función es monitorizar, capturar y controlar todo el tráfico entrante y saliente (evitando que el sistema comprometido sea usado para atacar a terceros), algo que no existía en las de primera generación.

2. **Una *honeynet* captura grandes cantidades de información que, una vez que las filtras, resulta muy útil (Julio 2026) ➔ Falso**
   * **Por qué:** Una de las principales ventajas de las *honeynets* es precisamente la **baja cantidad de datos** que recogen, pero de altísimo valor. Como no tienen usuarios ni tráfico legítimo, cualquier interacción que registran corresponde directamente a un escaneo, sondeo o ataque real, por lo que apenas requieren filtrado frente a un IDS tradicional.

3. **Un protocolo especifica qué mensaje es seguro enviar en cada instante (Julio 2026) ➔ Falso**
   * **Por qué:** Un protocolo de red únicamente define las reglas de formato, sintaxis, semántica y sincronización para que dos entidades puedan comunicarse, pero **no garantiza ni evalúa por sí mismo si un mensaje es seguro** (esa función corresponde a los protocolos criptográficos o mecanismos de seguridad aplicados sobre él).

4. **Una comunicación a través de SSL consta de dos fases: establecimiento (*handshaking*) y transferencia de datos (Enero 2026) ➔ Verdadero**
   * **Por qué:** En la fase de *handshaking* (negociación), cliente y servidor se autentican, acuerdan los algoritmos criptográficos (*cipher suite*) e intercambian las claves de sesión. Una vez establecido el canal seguro, pasan a la fase de transferencia de datos cifrados.

5. **Una asociación de seguridad (SA) en IPSec es una relación bidireccional entre un emisor y un receptor que ofrece servicios de seguridad al tráfico que transporta (Enero 2026) ➔ Falso**
   * **Por qué:** Las asociaciones de seguridad (SA) en IPSec son estrictamente **unidireccionales** (simplex). Para asegurar una comunicación en ambos sentidos (ida y vuelta) entre dos extremos, es obligatorio establecer dos SAs independientes.

6. **SSH puede funcionar tanto por debajo de la capa de transporte como a nivel de aplicación (Enero 2026) ➔ Falso**
   * **Por qué:** SSH opera **por encima** de la capa de transporte (normalmente sobre TCP, puerto 22) actuando a nivel de aplicación (proporcionando terminal remota, transferencia de archivos, túneles, etc.), nunca por debajo de la capa de transporte (a diferencia de IPSec, que opera en la capa de red).

7. **Los ataques a un sistema informático suelen ser automatizables, de forma que cualquiera pueda lanzarlos (Enero 2026) ➔ Verdadero**
   * **Por qué:** La mayoría de los ataques actuales se empaquetan en *exploits* o herramientas automatizadas (usadas por *script kiddies*), permitiendo que personas sin conocimientos técnicos profundos puedan ejecutar ataques complejos simplemente lanzando un programa.

8. **Un sistema de detección/prevención de intrusiones (IDS/IPS) posee tres módulos: un *firewall*, un escáner y un sistema experto (Junio 2025) ➔ Falso**
   * **Por qué:** Los tres componentes fundamentales de un IDS/IPS son los **sensores** (que recogen datos de red o del host), los **analizadores o motores de detección** (que buscan firmas o anomalías) y la **interfaz de usuario / consola de gestión** (para alertas y respuesta).

9. **Un sistema trampa (*honeypot*) puede servir para entorpecer la actividad de los intrusos (Junio 2025) ➔ Verdadero**
   * **Por qué:** Entre las funciones principales de un sistema trampa se encuentran desviar la atención de los atacantes respecto a los sistemas reales en producción, hacerles perder tiempo y recursos interactuando con objetivos falsos y ralentizar su avance para facilitar su detección y análisis.

10. **Un sistema de detección de intrusiones (IDS) procesa automáticamente los datos de auditoría de seguridad en busca de anomalías (Junio 2025) ➔ Verdadero**
    * **Por qué:** Un IDS automatiza la recopilación y el análisis de registros de auditoría (*logs* del sistema, eventos de aplicaciones o tráfico de red) para identificar patrones de comportamiento anómalos o firmas de ataques conocidos sin requerir supervisión manual constante.

11. **TLS está basado en la versión 3 de SSL, aunque es incompatible con él (Junio 2025) ➔ Verdadero**
    * **Por qué:** TLS 1.0 se diseñó como una actualización directa de SSL 3.0 mejorando sus algoritmos criptográficos y mecanismos de autenticación; sin embargo, debido a cambios en el cálculo de las claves maestras y los códigos de autenticación de mensajes (MAC), ambos protocolos **no son directamente interoperables** entre sí (salvo mediante mecanismos de degradación o negociación de versión).

12. **Un protocolo es un conjunto de reglas que permite la comunicación entre 2 o más agentes (Junio 2025) ➔ Verdadero**
    * **Por qué:** Por definición, un protocolo de comunicaciones establece las convenciones, sintaxis, semántica y sincronización necesarias para que dos o más entidades (agentes, procesos o dispositivos) puedan intercambiar información de manera ordenada y comprensible.

13. **PGP emplea un mecanismo distribuido para validar las claves públicas (Junio 2025) ➔ Verdadero**
    * **Por qué:** A diferencia de las PKI tradicionales que dependen de una Autoridad de Certificación (CA) centralizada y jerárquica, PGP utiliza la **red de confianza (*Web of Trust*)**, un modelo descentralizado y distribuido donde los propios usuarios firman y avalan las claves públicas de otros usuarios en los que confían.

14. **PGP proporciona servicios de seguridad orientada a la comunicación (Junio 2025) ➔ Falso**
    * **Por qué:** PGP proporciona seguridad **orientada al objeto / mensaje** (cifra y firma directamente los archivos o correos electrónicos de forma individual), no seguridad orientada a la comunicación o al canal (como sí hacen SSL/TLS o IPSec, que protegen la sesión o el flujo de datos durante su transmisión por la red).

---

## 2. Preguntas Tipo Test (Verdadero / Falso) — Nuevas / Posibles de Examen

1. **Los ataques pasivos son muy fáciles de detectar pero muy difíciles de prevenir ➔ Falso**
   * **Por qué:** Es justo al revés: los ataques pasivos (escucha o análisis de tráfico) son **muy difíciles de detectar** porque no modifican los datos ni alteran la comunicación, pero son **fáciles de prevenir** mediante el cifrado.

2. **El análisis de tráfico puede revelar información sensible aunque el contenido de los mensajes viaje cifrado ➔ Verdadero**
   * **Por qué:** Aunque el cifrado protege el contenido (*payload*), un atacante puede observar los metadatos del flujo (direcciones IP origen/destino, frecuencia, duración y tamaño de los paquetes) para inferir patrones de actividad o identidades.

3. **En el modo túnel de IPSec se encapsula el paquete IP completo, incluida su cabecera ➔ Verdadero**
   * **Por qué:** A diferencia del modo transporte (que mantiene la cabecera IP original), el **modo túnel** protege el datagrama IP íntegro (cabecera + datos) y añade una **nueva cabecera IP externa** para enrutarlo entre extremos VPN.

4. **El protocolo AH de IPSec garantiza la integridad, la autenticidad y la confidencialidad de los datos ➔ Falso**
   * **Por qué:** El protocolo **AH** (*Authentication Header*) solo garantiza **integridad** y **autenticidad** de origen (más protección anti-repetición), pero **no cifra los datos** (no ofrece confidencialidad; eso lo hace **ESP**).

5. **La política "denegar por defecto" de un cortafuegos bloquea todo el tráfico excepto el que se haya permitido explícitamente ➔ Verdadero**
   * **Por qué:** Sigue el principio de lista blanca (*whitelist*): cualquier paquete que no coincida con una regla explícita de permiso (*allow*) es descartado automáticamente.

6. **En un IDS, un falso negativo es menos grave que un falso positivo ➔ Falso**
   * **Por qué:** Un **falso negativo** significa que está ocurriendo un ataque real y el IDS **no lo detecta** (deja el sistema expuesto sin avisar), lo cual es mucho más grave que un falso positivo (una falsa alarma sobre tráfico legítimo).

7. **La detección basada en firmas (detección de usos indebidos) permite detectar ataques nuevos aún no catalogados ➔ Falso**
   * **Por qué:** La detección por firmas funciona comparando el tráfico o eventos contra una base de datos de **patrones de ataques ya conocidos**; para detectar ataques nuevos o *zero-day* se necesita la **detección basada en anomalías**.

8. **Los escáneres de vulnerabilidades son un tipo de IDS que detecta ataques en curso ➔ Falso**
   * **Por qué:** Un escáner de vulnerabilidades es una herramienta **preventiva / de auditoría** que analiza un sistema de forma puntual en busca de fallos de configuración o software desactualizado; no monitoriza tráfico en tiempo real ni detecta intrusiones en curso como un IDS.

9. **Un *honeypot* de baja interacción emula servicios de forma simplificada y supone menos riesgo que uno de alta interacción ➔ Verdadero**
   * **Por qué:** Al simular únicamente protocolos o respuestas limitadas sin ofrecer un sistema operativo real completo, el atacante no puede comprometer el *host* subyacente ni usarlo fácilmente como plataforma de salto hacia otros equipos, reduciendo drásticamente el riesgo frente a uno de alta interacción.

10. **TLS 1.3 prohíbe los intercambios de clave que no proporcionan secreto perfecto hacia adelante (PFS) ➔ Verdadero**
    * **Por qué:** TLS 1.3 eliminó el intercambio de claves estático mediante RSA y obliga a utilizar mecanismos efímeros (como **ECDHE** o **DHE**) que garantizan *Perfect Forward Secrecy* (si se compromete la clave privada del servidor en el futuro, no se pueden descifrar sesiones pasadas).

---

## 3. Preguntas de Desarrollo / Cortas — De Exámenes Anteriores

### 1. ¿Qué es un sistema de detección de intrusiones (IDS)? *(Julio 2026)*
* **Definición:** Es una herramienta (hardware o software) de seguridad que **monitoriza y analiza automáticamente** el tráfico de red o los eventos y registros de auditoría de un sistema en busca de actividad maliciosa, anomalías o violaciones de las políticas de seguridad.
* **Características clave:**
  * **Función pasiva (detección):** A diferencia de un IPS (*Intrusion Prevention System*), un IDS **no bloquea ni detiene** el ataque por sí mismo; se limita a detectarlo, registrarlo y generar alertas para el administrador.
  * **Componentes principales:** Consta de **sensores** (recogen datos), **analizadores** (procesan los datos buscando patrones) e **interfaz de usuario / consola** (muestra alertas y permite gestionar el sistema).
  * **Métodos de detección:** Puede basarse en **firmas / usos indebidos** (compara con una base de datos de ataques conocidos) o en **anomalías** (detecta desviaciones respecto al comportamiento normal aprendido).
  * **Tipos según ubicación:** **NIDS** (analiza el tráfico de toda una red) y **HIDS** (monitoriza un *host* o equipo concreto).

### 2. ¿Cuáles son las características principales de un sistema trampa (*honeypot*)? *(Julio 2026)*
* **Definición:** Un sistema trampa es un recurso informático desplegado deliberadamente para ser sondeado, atacado o comprometido, cuyo valor reside precisamente en esa interacción no autorizada.
* **Características principales:**
  * **Sin tráfico legítimo:** No ofrece servicios reales a usuarios autorizados; por tanto, **cualquier conexión o actividad registrada es sospechosa o maliciosa** por defecto.
  * **Bajo volumen y alto valor de datos:** A diferencia de un IDS tradicional, recoge muy poca cantidad de información, pero de altísima utilidad y sin apenas falsos positivos.
  * **Monitorización y registro exhaustivo:** Captura cada acción, herramienta y técnica empleada por el atacante para estudiar su comportamiento (inteligencia de amenazas).
  * **Contención y aislamiento:** Debe estar estrictamente controlado (por ejemplo, mediante un *honeywall* en sistemas GenII) para evitar que el intruso lo utilice como plataforma para atacar otros sistemas reales.
  * **Efecto disuasorio y de distracción:** Desvía la atención y hace perder tiempo y recursos al atacante alejándolo de los activos críticos de la organización.

### 3. ¿Qué es y para qué sirve un SIEM? ¿Qué ventaja presenta sobre los sistemas de detección/prevención de intrusiones (IDS/IPS)? *(Enero 2026)*
* **¿Qué es y para qué sirve?** Un **SIEM** (*Security Information and Event Management*) es una plataforma centralizada que **recopila, normaliza y correlaciona** en tiempo real los registros de eventos (*logs*) y alertas procedentes de múltiples fuentes de toda la infraestructura (firewalls, servidores, antivirus, IDS/IPS, aplicaciones) para detectar incidentes complejos, responder ante amenazas y cumplir con auditorías normativas.
* **Ventaja principal sobre un IDS/IPS:** Mientras que un IDS/IPS analiza el tráfico o los eventos de forma **aislada** (generando miles de alertas individuales sin contexto), el SIEM **correlaciona eventos de distintos dispositivos**. Esto permite detectar ataques distribuidos o multietapa que pasarían desapercibidos por separado y reduce drásticamente los falsos positivos al dar una visión global.

### 4. Explique brevemente las ventajas e inconvenientes de las fuentes de información basadas en red dentro de un sistema de detección/prevención de intrusiones *(Junio 2025)*
* **Ventajas:**
  * **Cobertura global y bajo coste de despliegue:** Un único sensor ubicado en un punto estratégico monitoriza el tráfico de toda una subred o múltiples *hosts* simultáneamente sin tener que instalar agentes en cada equipo.
  * **Transparencia e independencia del SO:** Opera de forma pasiva y oculta para el atacante, y no depende del sistema operativo ni consume recursos (CPU/RAM) de los servidores protegidos.
  * **Detección temprana:** Permite detectar ataques desde la red (como escaneos de puertos o denegaciones de servicio) antes de que alcancen el sistema destino.
* **Inconvenientes:**
  * **Tráfico cifrado:** No puede inspeccionar el contenido de comunicaciones cifradas (como HTTPS, SSH o VPN/IPSec) sin descifrarlas previamente.
  * **Cuellos de botella en redes de alta velocidad:** En redes con mucho volumen de tráfico puede perder paquetes y dejar pasar ataques sin analizar.
  * **Falta de visibilidad interna:** No ve lo que ocurre dentro de un equipo (accesos locales, ejecución de procesos o cambios en archivos) ni sabe si un ataque que atravesó la red llegó realmente a tener éxito en el destino.

---

## 4. Preguntas de Desarrollo / Cortas — Nuevas / Posibles de Examen

### 1. Según la recomendación UIT-T X.800, ¿qué diferencia hay entre los ataques pasivos y los ataques activos?
* **Ataques pasivos:** Tienen como objetivo obtener o leer información transmitida **sin alterar los datos ni afectar al funcionamiento** normal del sistema o de las comunicaciones (por ejemplo: obtención del contenido de mensajes y análisis de tráfico). Son difíciles de detectar pero fáciles de prevenir mediante cifrado.
* **Ataques activos:** Implican la **modificación del flujo de datos, la creación de tráfico falso o la interrupción** de los recursos y servicios del sistema. Según X.800 se dividen en cuatro categorías:
  * **Suplantación de identidad (*masquerade*):** Una entidad finge ser otra diferente.
  * **Repetición (*replay*):** Captura pasiva de una unidad de datos y su posterior retransmisión para producir un efecto no autorizado.
  * **Modificación de mensajes:** Alteración, retraso o reordenamiento de parte de un mensaje legítimo.
  * **Denegación de servicio (DoS):** Impide o inhibe el uso o gestión normal de las instalaciones de comunicaciones.

### 2. ¿Qué tipos de análisis puede realizar un IDS/IPS? ¿Qué son los falsos positivos y los falsos negativos, y cuál es más grave?
* **Tipos de análisis (métodos de detección):**
  * **Detección basada en firmas (o usos indebidos):** Compara el tráfico o los eventos con una base de datos de patrones conocidos de ataques. Es muy precisa y genera pocos falsos positivos, pero no detecta ataques nuevos (*zero-day*).
  * **Detección basada en anomalías:** Establece primero un perfil del comportamiento normal del sistema o la red y alerta ante cualquier desviación significativa. Permite detectar ataques desconocidos, aunque suele generar más falsos positivos.
* **Falsos positivos y falsos negativos:**
  * **Falso positivo:** El sistema genera una alerta de ataque ante una actividad o tráfico que en realidad es **legítimo y benigno** (falsa alarma).
  * **Falso negativo:** El sistema **no detecta ni alerta** ante un ataque real que está ocurriendo.
* **¿Cuál es más grave?** El **falso negativo** es mucho más grave, ya que implica que el atacante logra comprometer el sistema sin que los administradores reciban ningún aviso ni se active ninguna medida de defensa (mientras que un falso positivo solo supone una pérdida de tiempo o molestia operativa).

### 3. ¿En qué se diferencian las redes trampa (*honeynets*) de primera generación (GenI) de las de segunda generación (GenII)?
* **Honeynets de Primera Generación (GenI):**
  * **Arquitectura:** Utilizaban un **cortafuegos (capa 3) y un enrutador** tradicionales para separar la red trampa de internet, lo que dejaba rastros visibles (como el salto adicional en el TTL o la presencia de puertas de enlace detectables).
  * **Control y captura limitados:** Eran relativamente fáciles de detectar por atacantes avanzados (mediante *fingerprinting*), tenían menos capacidad para controlar el tráfico saliente sin bloquear al atacante de forma brusca y requerían mucha gestión manual.
* **Honeynets de Segunda Generación (GenII):**
  * **El *Honeywall*:** Incorporan como elemento central un **honeywall**, un dispositivo que actúa como **puente transparente en capa 2** (sin dirección IP ni decremento de TTL), haciéndose prácticamente invisible para el atacante.
  * **Control avanzado de datos:** Permiten no solo bloquear tráfico saliente malicioso, sino **modificar o ralentizar paquetes al vuelo** (por ejemplo, neutralizando *exploits* salientes sin que el intruso note que está siendo contenido) y centralizan toda la captura y análisis de datos de forma mucho más segura y automatizada.