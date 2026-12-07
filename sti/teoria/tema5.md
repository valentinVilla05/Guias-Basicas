# Tema 5: Seguridad en Redes (resumen)
 
> **Idea central:** cada vez hay más dispositivos conectados (en enero de 2019, **1.012.695.272**) y muchos son ya **computadoras**. Más dispositivos = **más riesgos**. **La seguridad es un proceso, no un producto.**
 
---
 
## 1. Retos y nuevas necesidades
 
**Riesgos de los dispositivos inteligentes:**
- Violaciones de la **privacidad** (confidencialidad).
- Propagación de **software malicioso** y **secuestro** de ordenadores.
- Intrusiones más fáciles y frecuentes (*script kiddies*) y **ataques automatizados**.
- La **disponibilidad se generaliza** (datos accesibles desde cualquier dispositivo y lugar), lo que **complica el control de accesos**.
 
**Nuevas necesidades:**
1. **Anonimato**: garantiza la libertad.
2. **Control de acceso a contenidos**: distribución a coste cero, dificultad para eliminar material, intimidad y derechos de autor.
3. **Sociedad de la información**: democracia digital (voto electrónico) = anonimato + confidencialidad + auditabilidad.
 
---
 
## 2. Situación actual
 
- Los protocolos más usados **no se diseñaron** pensando en la seguridad actual.
- Los nuevos protocolos se diseñan bajo **presiones políticas y empresariales** (Neutralidad de Red).
- Muchos problemas **afloran cuando el sistema ya está desplegado** (GSM, WEP...).
 
## 3. Responsabilidad de la descentralización
 
**Internet es descentralizado:** cada uno es responsable del trozo que controla.
 
- Cualquier computadora puede ser **secuestrada** y usada para dañar (**zombie**).
- Un usuario sin formación **no puede ejercer** esa responsabilidad, y la mala calidad de algunos SS.OO. domésticos empeora la situación.
 
**Ordenadores secuestrados**
 
![alt text](../imagenes/t5_spam.jpg)
 
![alt text](../imagenes/t5_ddos.jpg)
 
**Conclusiones:**
- Nadie controla Internet por completo: es **insegura por naturaleza** (y eso **no es malo**).
- La seguridad se consigue **día a día**, con **vigilancia constante**.
- Asegurar nuestros sistemas ayuda a toda la red: **bloquea ataques externos** y **evita que ataquen desde nosotros**.
 
---
 
## 4. Arquitectura de seguridad OSI (X.800)
 
**Ciclo de Deming** del administrador de seguridad:
 
```
Planificación ──▶ Acción ──▶ Control ──▶ Ajuste ──┐
(amenazas,        (productos  (monitoreo,  (corregir │
 vulnerab.,        y políticas) auditoría)  errores) │
 riesgos)  ◀────────────────────────────────────────┘
```
 
Hace falta definir **sistemáticamente** los requisitos de seguridad: la recomendación **X.800** de la UIT da ese enfoque.
 
### Conceptos clave
 
| Concepto | Significado |
|---|---|
| **Amenaza** | Posibilidad de violar la seguridad ante una circunstancia capaz de causar perjuicio |
| **Ataque** | Acto **deliberado**, derivado de una amenaza inteligente, para eludir los servicios y violar la política de seguridad |
| **Ataque a la seguridad** | Cualquier acción que comprometa la seguridad de una organización (**activo o pasivo**) |
| **Mecanismo de seguridad** | Diseñado para **prevenir, detectar o recuperarse** de un ataque (específico de una capa o general) |
| **Servicio de seguridad** | Mejora la seguridad de la transferencia y procesamiento de datos; **usa uno o más mecanismos** e implementa las políticas |
 
### Ataques pasivos vs. activos
 
| | **Pasivos** | **Activos** |
|---|---|---|
| Qué hacen | **Escuchan**, sin interferir | **Modifican** el flujo de datos o **insertan** flujos falsos |
| Detección | **Muy difíciles** de detectar | **Relativamente fáciles** de detectar |
| Prevención | Medios físicos protegidos y **cifrado** | **Muy difíciles** de prevenir |
 
**Tipos de ataque pasivo:** obtención del **contenido** de mensajes · **análisis de tráfico** (número, tamaño, origen y destino) · **canales laterales** (perturbaciones electromagnéticas, acústicas y térmicas, consumo eléctrico, tiempos de operación).
 
**Tipos de ataque activo:**
- **Suplantación de identidad:** una entidad finge ser otra.
- **Repetición:** se capturan datos legítimos y se **reinyectan**.
- **Modificación de mensajes:** se interceptan y llegan alterados.
- **Interrupción de servicio:** impide usar o gestionar las comunicaciones.
 
### Servicios de seguridad X.800 (14 servicios, 5 categorías)
 
| Categoría | Servicios |
|---|---|
| **Autentificación** | De las entidades origen/destino · Del origen de los datos |
| **Control de acceso** | Impide el uso no autorizado de recursos |
| **Confidencialidad** | De la conexión · No orientada a la conexión · De campos seleccionados · Del flujo de tráfico |
| **Integridad de los datos** | De la conexión con recuperación · De la conexión sin recuperación · De la conexión de campos seleccionados · No orientada a la conexión · No orientada a la conexión de campos seleccionados |
| **No repudio** | De origen · De destino |
 
### Mecanismos de seguridad X.800
**Cifrado** · **Firma digital** · **Control de acceso** · **Integridad de datos** · **Intercambio de autorización** · **Relleno de tráfico** · **Control de enrutamiento** · **Notarización**.
 
---
 
## 5. Protocolos de comunicación segura
 
Un **protocolo** es un conjunto de reglas para comunicarse: define **cómo se construyen e interpretan los mensajes** y **cuáles pueden enviarse en cada momento**. Se organizan en **capas de abstracción** (cada capa habla con la superior y la inferior). Los protocolos seguros dan servicios de seguridad **a distintos niveles**:
 
![alt text](../imagenes/nw.png)
 
### 5.1 IPSec (nivel IP)
- **Servicios:** autentificación y confidencialidad; también gestiona **claves públicas**.
- **Aplicaciones:** **VPN**, **acceso remoto seguro** a la red de una empresa y servicios de seguridad en el contenido de los paquetes.
 
| Modo | Qué protege |
|---|---|
| **Transporte** | Seguridad a protocolos de capas superiores; solo la **carga útil (payload)** del paquete IP |
| **Túnel** | Seguridad a nivel IP encapsulando; **todo el paquete, incluida la cabecera** |
 
**Componentes:**
- **ESP:** encapsulado de carga útil. Soporta **cifrado** y **cifrado + autentificación**.
- **AH:** cabecera de autentificación. **Solo autentificación**.
- Incluye mecanismos contra **ataques de repetición**.
 
**Asociación de seguridad (SA):** relación **unidireccional** emisor→receptor que da servicios de seguridad al tráfico.
- Para tráfico **bidireccional** hacen falta **dos SA**.
- Una SA usa **AH o ESP, nunca los dos a la vez**.
- Se identifica por: **índice de parámetros de seguridad (IPS)**, **IP de destino** e **identificador del protocolo** (AH o ESP).
- Parámetros: contador de secuencia (32 bits), desbordamiento, ventana anti-repetición, info AH/ESP, tiempo de vida, modo (túnel, transporte, comodín) y MTU.
- **Selectores de SA:** filtran el tráfico y lo asocian a una SA; se guardan en la **SPD** (*Security Policy Database*).
 
### 5.2 SSL (Netscape, 1993)
- Va **por encima de la capa de transporte**.
- **Servicios:** confidencialidad e **integridad de la conexión** y **autentificación** de origen/destino.
- El emisor **comprime y cifra**; el receptor **descifra y descomprime** de forma transparente.
 
```
Fase 1: HANDSHAKING            Fase 2: TRANSFERENCIA
 - autenticación mutua con      - se acuerda una clave común
   certificados digitales         (master secret)
 - se negocian cifrados y       - se transfieren los datos
   longitud de claves (40/128 bits)
```
 
### 5.3 TLS (IETF, 1999)
- Basado en **SSL v3**, pero **incompatible** con él.
- Permite comunicaciones seguras e incluso **anónimas**; es **resistente a ataques de intermediario**.
- Puede **reutilizar una conexión ya establecida** (no necesita puertos dedicados).
- **TLS 1.3 (RFC 8446, agosto 2018):** simplifica el protocolo y elimina mucha compatibilidad hacia atrás. **Quita:** intercambios de claves sin **secreto perfecto hacia adelante** (p. ej. Diffie-Hellman estático), cifrados **no autentificados** y la **compresión**.
 
### 5.4 SSH
- Era comercial; hoy lo mantiene **OpenBSD**. Va en la **capa de aplicación** (o sobre transporte).
- Nació como **alternativa segura** a `rlogin`, `telnet` y `rsh`. Su **v2** es **estándar de facto** en *NIX y *BSD.
- **Servicios:** consola (**shell**), copia segura (**scp**), FTP seguro (**sftp**) y **tunelado de puertos TCP**.
 
### 5.5 PGP (Phil Zimmermann, principios de los 90)
- Va **por encima de la capa de aplicación** (independiente de la red).
- **Servicios no orientados a conexión:** confidencialidad, integridad y autentificación.
- Usaba **RSA, IDEA y MD5**; base del estándar **OpenPGP** (RFC 2440, ampliado en RFC 4880 y 9580).
 
**Críticas:** hace **demasiadas cosas** (navaja suiza) · la **compatibilidad hacia atrás** impide cripto moderna · **usabilidad** dudosa · exige guardar **secretos a largo plazo** · usa **SHA-1** y puede engañarse para no verificarla · **claves muy largas** · **vulnerabilidades graves** en la implementación de referencia.
 
**Alternativas:** cifrado → `age` · firma → `minisign`, `signify`, OpenSSH · mensajería → **Signal** (Signal, WhatsApp, RCS), **Simplex** · el **correo electrónico es inseguro por naturaleza**.
 
### 5.6 Otros protocolos
 
| Protocolo | Qué aporta |
|---|---|
| **TOR** | Anonimato y confidencialidad del tráfico con **túneles dinámicos** y **cifrado de cebolla** (cada nodo solo sabe lo necesario para enrutar) |
| **Signal** | **Clave raíz** de la que se derivan claves por mensaje; **repudio**, **seguridad hacia adelante** y cifrado **extremo a extremo** |
| **Simplex, Nostr** | La identidad es solo una **clave pública**; pensados para **impedir la censura** |
 
---
 
## 6. Control de intrusiones
 
- **Auditoría de seguridad:** **generar, almacenar y revisar eventos** del sistema cronológicamente.
- **Control de intrusiones:** **procesar automáticamente** esos datos y **buscar anomalías** con métodos **estadísticos** o **identificación de patrones**.
 
**Si se detecta una irregularidad:** 1) **encontrar el origen** → 2) **evaluar los daños** → 3) **recuperar el estado normal**.
 
| | **IDS** (detección) | **IPS** (prevención) |
|---|---|---|
| Qué hace | **Supervisa** y **detecta anomalías** (fallo o ataque) | Trabaja en **tiempo real** y **bloquea** los ataques |
| Respuesta | **Pasiva** (informa) | **Activa** (actúa) |
 
**Objetivos principales:** determinar comportamientos (legítimos o no) · obtener **información detallada y fiable** del ataque para corregir el sistema · **control de calidad** al configurar la red (IDS) · detectar fallos en la **gestión y diseño** de la seguridad · **respuestas inmediatas** (IPS).
**Secundarios:** relacionar eventos con quien los provoca · análisis forense y monitorización del rendimiento.
 
### Estructura de un IDS/IPS
 
```
 FUENTES DE INFORMACIÓN  ──▶  MOTOR DE ANÁLISIS  ──▶  MECANISMO DE RESPUESTA
 (monitores)                  (busca evidencias)
   1. Recogida                   2. Análisis               3. Respuesta
```
 
### Fuentes de datos
 
**Basadas en máquina (host):** datos de **un ordenador**: registros del sistema, registros de aplicaciones y actividad de una aplicación (ej. servidor FTP).
- **Objetivos específicos (*targets*):** usan **funciones de cifrado** para detectar alteración de archivos importantes y **contrastan** con las políticas del sistema.
- Los registros varían mucho entre SS.OO. El **Libro naranja** (*TCSEC*, 1983, Dpto. de Defensa de EE.UU., serie arco iris) dice **qué registrar**, pero no cómo estructurarlo. Eventos: **sistema, aplicación, seguridad**.
 
**Basadas en red:**
- **Ventajas:** **no afectan al rendimiento** y la captura es **transparente** (cables de recepción/*sniffing* o tarjetas en **modo promiscuo**).
- **Inconvenientes:** si el tráfico va **cifrado**, no se puede leer; con **switches** no se captura el tráfico interno (suele recogerse solo el de la empresa con el exterior).
 
**Herramientas:**
- **Captura:** Windows (Spynet, Windump, Ethdump, Microsoft Network Monitor) · UNIX (`tcpdump`, `arpwatch`).
- **NIDS/NIPS:** **Snort** (solo NIDS; **reglas** para patrones en paquetes IP) y **Fortinet** (NIDS/NIPS; **cortafuegos avanzado** que bloquea IPs y elimina paquetes maliciosos).
 
### Análisis
 
| Tipo | Cómo funciona | Limitación |
|---|---|---|
| **Usos indebidos** | Compara con **patrones** conocidos | Solo ataques **ya conocidos** |
| **Anomalías** | Busca **desviaciones** del comportamiento normal (estadística) | Detecta ataques **desconocidos** |
| **Integridad** | Comprueba que elementos importantes sigan **inalterados** | — |
 
**Errores:**
- **Falso positivo:** situación normal que hace saltar la alarma → molesto, **minimizar**.
- **Falso negativo:** ataque que **pasa desapercibido** → **evitar a toda costa**.
 
### Respuesta
 
- **Pasiva (IDS):** solo **informa** (pantalla, correo, móvil, mensajes SNMP...).
- **Activa (IPS):** **modifica el entorno** para frenar el ataque.
  - **Actuar contra el intruso** (bloquear): riesgoso, porque el "atacante" puede ser una **víctima**, con *IP spoofing* se puede **atacar a un inocente** y puede haber **consecuencias legales**.
  - **Corregir el entorno:** suele ser la **más razonable**.
  - **Recopilar más información**.
 
### SIEM (gestión de información y eventos de seguridad)
- **Agrupan y centralizan** información de muchas fuentes (cortafuegos, servidores web, SS.OO., bases de datos...).
- Permiten **reglas complejas** entre varias fuentes y detectar **patrones** que sean parte de un **mismo ataque**, con una **visión más global**. Ejemplo: **Splunk**.
 
### Escáneres
- **No detectan ataques, sino vulnerabilidades** (no son IDS, los **complementan**). Realizan pruebas, generalmente ataques.
- **Inconvenientes:** se ejecutan al **instalar la red** o **cambiar su configuración** y son **potencialmente destructivos** (usar con precaución). Ejemplos: **Nessus**, **OpenVAS**.
 
---
 
## 7. Sistemas trampa
 
**Recurso cuyo valor reside en su uso no autorizado:** un ordenador (**honeypot**), una subred completa (**honeynet**), una entrada en una base de datos...
 
**Para qué sirven:** conocer al enemigo, aportar **nuevos patrones de ataque**, **mejorar la detección** y detectar el uso real de **vulnerabilidades no publicadas**.
 
**Características:**
1. **Imita** un objeto interesante para el intruso.
2. **Impide acceder desde él** a otros recursos (o al exterior).
3. Está **monitorizado de forma transparente**.
4. **Registra toda su actividad**.
 
El objetivo: que **solo interactúen los intrusos**, **sin detectarlo**.
 
**Ventajas:** pocos datos pero **muy valiosos** · solo **registran**, no analizan · **simples** · **baratos** (emulación y virtualización) · **sin problema con el cifrado** (son un extremo de la comunicación) · **no se quedan obsoletos** (a diferencia de los IDS/IPS).
 
### Tipos
 
| | **Interacción baja** | **Interacción alta** |
|---|---|---|
| Qué son | **Emulan** sistemas y servicios (ej. FTP) | **SS.OO. y aplicaciones completas** |
| Intruso | **Restringido** a lo emulado | Mucha libertad |
| Despliegue | **Fácil** | **Más difícil** |
| Ventajas | Simples | Detectan **ataques complejos** y capturan **rootkits y exploits** |
| Riesgo | Bajo | **Mayor** (pueden usarse contra nosotros) |
| Ejemplos | BackOfficer Friendly, Honeyd, Specter | — |
 
### Honeynets (redes trampa)
Sistema trampa de **alta interacción que es una red completa**: **la solución más compleja**, **la más difícil de desplegar** (la virtualización ayuda), con **mucha libertad** para el intruso y **mayor riesgo**.
 
**Arquitectura:**
- **Control de datos:** evita que desde la honeynet se acceda al **exterior**.
- **Captura de datos:** **cuanta más información mejor**, de forma **indetectable**, con **varios mecanismos combinados** y guardada en **sistemas seguros y separados**.
 
| Generación | Elementos |
|---|---|
| **GenI (1999)** | **Cortafuegos (control):** 3 tarjetas de red (Internet, red de la empresa, honeynet); tiene IP propia, es accesible desde fuera, hace NAT y decrementa el TTL. **IDS (captura):** 2 tarjetas, una en modo promiscuo |
| **GenII** | **Honeywall:** cortafuegos especial para **control, captura y recolección**. **Invisible:** sin pila IP, sin NAT, sin decrementar el TTL. Filtra lo que sale (evita atacar al exterior) y **registra todo el tráfico** |
 
**Modelo Sebek:** los ordenadores de la honeynet llevan un **rootkit** que envía toda su actividad al **honeywall**, que **bloquea** esos paquetes para que no salgan al exterior.
 
---
 
## 8. Resumen
 
- **Seguridad = proceso continuo**, no un producto (Deming: planificar → actuar → controlar → ajustar).
- **Pasivo** = escuchar (indetectable, se previene con cifrado). **Activo** = modificar (detectable, difícil de prevenir).
- **IPSec** (IP) · **SSL/TLS** (sobre transporte) · **SSH** (aplicación) · **PGP** (sobre aplicación).
- **IDS** detecta y avisa; **IPS** bloquea. Evitar **falsos negativos** a toda costa y minimizar **falsos positivos**.
- **Escáner** = busca vulnerabilidades; **SIEM** = centraliza y correlaciona eventos; **honeypot/honeynet** = trampa para estudiar al atacante.
 