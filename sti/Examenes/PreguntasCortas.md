# Preguntas Cortas
---

## 1. Fundamentos de Criptografía

### Explique brevemente el concepto de difusión. ¿Con qué transformación básica está asociado?
* **Definición:** Consiste en diluir la redundancia del texto claro repartiéndola a lo largo de todo el texto cifrado (criptograma). De este modo, si se cambia un solo bit del texto original, deberían cambiar aproximadamente la mitad de los bits del texto cifrado (efecto avalancha), dificultando el análisis estadístico.
* **Transformación básica asociada:** Está asociado con la **transposición** (cambiar de lugar o permutar los símbolos/bits del mensaje).

### Explique brevemente el concepto de confusión. ¿Con qué transformación básica está asociado?
* **Definición:** Busca ocultar la relación matemática o estadística entre el texto claro, la clave y el criptograma, haciendo que la dependencia de la clave sea lo más compleja posible.
* **Transformación básica asociada:** Está asociado con la **sustitución** (cambiar unos símbolos del alfabeto por otros siguiendo una regla o tabla).

### Defina el concepto de Criptoanálisis. ¿Qué entendemos por ataque?
* **Criptoanálisis:** Es la disciplina que estudia los sistemas criptográficos con el objetivo de encontrar debilidades que permitan descifrar uno o más mensajes sin conocer la clave secreta correspondiente (es decir, romper el criptosistema).
* **Ataque:** Es cualquier técnica o método criptoanalítico que permite romper un criptosistema en menos tiempo o con menos recursos que mediante un ataque de **fuerza bruta** (probar todas las claves posibles).

### Defina los siguientes conceptos: texto claro, criptograma, cifrado de bloques y cifrado de flujo.
* **Texto claro ($M$):** Conjunto de todos los posibles mensajes originales sin cifrar, comprensibles directamente.
* **Criptograma ($C$):** Conjunto de todos los posibles mensajes ya cifrados, ininteligibles sin la clave.
* **Cifrado de bloques:** Algoritmo simétrico que divide el mensaje en bloques de longitud fija (por ejemplo, 64 o 128 bits) y los cifra por separado aplicando la misma transformación.
* **Cifrado de flujo:** Algoritmo simétrico que genera una secuencia pseudoaleatoria de bits (flujo de clave) de la misma longitud que el mensaje y la combina bit a bit con el texto claro (habitualmente mediante la operación lógica $\text{XOR}$).

---

## 2. Criptografía Simétrica y Asimétrica

### ¿Cuáles son los dos tipos básicos de cifrado simétrico? Explique brevemente cómo funciona cada uno.
1. **Cifrado por bloques:** Divide el mensaje en bloques de igual tamaño y los cifra de forma independiente o encadenada (según el modo de operación).
2. **Cifrados de flujo:** Tratan de imitar el cifrado de Vernam (*One-Time Pad*), que ofrece el secreto perfecto de Shannon, generando un flujo cifrante que se combina bit a bit con el mensaje.

### Explique brevemente dos modos de operación para algoritmos de cifrado por bloques.
* **Modo ECB (*Electronic Code Book*):**
  * Cada bloque del mensaje se cifra de forma totalmente independiente con la misma clave.
  * **Ventajas:** Permite cifrar y descifrar ficheros en paralelo o con acceso aleatorio.
  * **Desventajas:** Bloques idénticos de texto claro producen bloques idénticos de texto cifrado, por lo que se detectan patrones repetitivos. Además, un atacante puede reordenar, insertar o eliminar bloques sin que se note fácilmente.
* **Modo CFB (*Cipher-Feedback*):**
  * Convierte un cifrador por bloques en uno de flujo. El bloque cifrado anterior se vuelve a cifrar y se combina mediante $\text{XOR}$ con el siguiente bloque de texto claro.
  * **Características:** En el cifrado, cada bloque afecta a todos los siguientes (evitando patrones). Si ocurre un error de transmisión en un bit, el error en el descifrado tiene un alcance limitado (afecta al bloque actual y al siguiente). Al terminar con un $\text{XOR}$ entre $M_i$ y $C_i$, puede operar a trozos (de 1 bit, 8 bits, etc.).

### ¿Cuál es la principal propiedad de las redes de Feistel?
Su principal ventaja estructural es que **el proceso de cifrado y descifrado son prácticamente idénticos**. Para invertir la función de cifrado (descifrar), basta con aplicar exactamente el mismo algoritmo y estructura de rondas, pero introduciendo las subclaves de ronda ($K_i$) en **orden inverso**. Esto evita tener que implementar dos algoritmos distintos en hardware o software.

### Explique brevemente el concepto de clave débil en un algoritmo de cifrado. ¿Cómo repercute la presencia de claves débiles en la calidad de un algoritmo?
* **Concepto:** Una clave débil es aquella que, debido a su estructura interna, hace que el algoritmo cifre de forma insegura (por ejemplo, haciendo que cifrar dos veces seguidas devuelva el texto original, o generando patrones predecibles).
* **Repercusión:** Un buen algoritmo criptográfico debe tener **0 claves débiles** o, en su defecto, una cantidad despreciable. Si existen, deben estar bien documentadas para que los sistemas las detecten y las descarten automáticamente al generar claves.

### Explique la diferencia entre Criptografía Simétrica y Asimétrica.
* **Criptografía Simétrica:** Emplea una **única clave compartida ($k$)** tanto para cifrar como para descifrar el mensaje. Es muy rápida, pero presenta el problema de cómo distribuir esa clave de forma segura entre emisor y receptor.
* **Criptografía Asimétrica (de clave pública):** Emplea una **pareja de claves matemáticas ($k_p, k_P$)** vinculadas entre sí:
  * **$k_p$ (Clave privada):** Solo la conoce su propietario y nunca se comparte.
  * **$k_P$ (Clave pública):** Se distribuye libremente a cualquiera.
  * Lo que se cifra con una clave solo se puede descifrar con la otra. Además de garantizar la confidencialidad, permite realizar **firmas digitales** (garantizando autenticidad e integridad).

### Indique dos problemas matemáticos que sustentan al algoritmo RSA.
1. La dificultad computacional de **factorizar números enteros muy grandes** (producto de dos números primos de gran tamaño).
2. El problema del **Logaritmo Discreto** (en aritmética modular / problema de RSA).

---

## 3. Funciones Resumen (Hash), Autenticación y PGP

### Enumere y justifique las propiedades que debe cumplir una buena función resumen (*hash*).
Una función resumen $r(m)$ toma un mensaje de longitud arbitraria y devuelve una huella digital de longitud fija:
1. **Resistencia a la preimagen (unidireccionalidad):** Aunque en teoría existen infinitos mensajes $m$ que producen el mismo resumen $r(m)$, debe ser computacionalmente imposible encontrar el mensaje original $m$ a partir de su resumen.
2. **Resistencia a colisiones (fuertes):** Debe ser computacionalmente inviable encontrar dos mensajes distintos $(m, m')$ tales que sus resúmenes coincidan: $r(m) = r(m')$.
3. **Efecto avalancha y distribución uniforme:** Un cambio mínimo en $m$ debe producir un valor $r(m)$ completamente diferente e impredecible.

### ¿Cuáles son los dos tipos fundamentales de funciones resumen? ¿Cuál es la diferencia entre ellos?
* **MDC (*Modification Detection Codes*):** Funciones resumen sin clave (como SHA-256). Sirven únicamente para detectar si un mensaje ha sido alterado accidental o maliciosamente.
* **MAC (*Message Authentication Codes*):** Funciones resumen con clave secreta (como HMAC). Además de la integridad, garantizan la **autenticidad** del origen, ya que solo quien posee la clave secreta puede generar o verificar el código.

### Explique en qué consiste un ataque mediante diccionario y comente cómo protegerse de él.
* **¿En qué consiste?** Un atacante precalcula una base de datos masiva (diccionario) con millones de contraseñas habituales (palabras, nombres, fechas, combinaciones comunes) junto con sus respectivas firmas o *hashes*. Si logra robar el archivo de contraseñas cifradas/hasheadas de un sistema, simplemente busca cada *hash* en su diccionario para averiguar la contraseña en texto claro al instante.
* **¿Cómo protegerse?**
  1. **Uso de *Salt* (Sal):** Concatenar a cada contraseña una cadena aleatoria única (la *sal*) antes de calcular su *hash*, almacenando tanto el *hash* resultante como la *sal* en la base de datos. Esto invalida los diccionarios precalculados y obliga al atacante a recalcular todo el diccionario individualmente para cada usuario.
  2. **Políticas de contraseñas robustas:** Exigir contraseñas largas y complejas que no aparezcan en diccionarios comunes.

### ¿Qué es una armadura ASCII en PGP? ¿Cuál es su utilidad?
* **Definición:** Es una funcionalidad de PGP (*Pretty Good Privacy*) que convierte la salida binaria cifrada o firmada a un formato de texto plano compuesto exclusivamente por caracteres imprimibles ASCII (mediante codificación Base64) delimitado por cabeceras estándar.
* **Utilidad:** Permite transmitir mensajes cifrados o claves a través de medios diseñados solo para texto plano (como el correo electrónico antiguo o formularios web) sin que los servidores alteren o corrompan los datos binarios.

### Explique cuál es el mecanismo que emplea PGP para poder enviar el mismo mensaje cifrado a varios destinatarios distintos.
PGP utiliza un **sistema de cifrado híbrido**:
1. Genera una única **clave de sesión simétrica aleatoria** para cifrar el mensaje completo (lo cual es muy rápido).
2. Cifra esa clave de sesión por separado utilizando la **clave pública** de cada uno de los destinatarios.
3. Incluye todas esas copias cifradas de la clave de sesión en la **cabecera del mensaje**. Así, cada destinatario usa su propia clave privada para recuperar la clave de sesión y descifrar el mensaje.

### ¿Qué es un certificado digital? ¿Cuál es su utilidad?
* **Definición:** Es un fichero electrónico firmado por una Autoridad de Certificación (CA) de confianza que vincula de forma fehaciente una clave pública con los datos de identidad de una persona física, organismo o servidor.
* **Utilidad:** Permite que los interlocutores en una red (como Internet) puedan **autenticarse mutuamente** y confiar en que la clave pública pertenece realmente a quien dice ser, evitando ataques de suplantación (*Man-in-the-Middle*).

---

## 4. Autenticación e Integridad de Sistemas

### Explique el esquema de autentificación por desafío (*Challenge-Response*).
Es un protocolo interactivo entre un servidor (anfitrión) y un cliente/dispositivo que desea autenticarse, compartiendo ambos previamente una clave secreta $K$:
1. El dispositivo solicita acceso al servidor.
2. El servidor genera un número aleatorio de un solo uso llamado **desafío ($X$)** y se lo envía al dispositivo.
3. El dispositivo calcula una función resumen con clave ($\text{MAC}_K(X)$) usando su copia de $K$ y devuelve el resultado al servidor.
4. El servidor realiza el mismo cálculo por su cuenta y compara ambos resultados. Si coinciden, el dispositivo queda autenticado sin que la clave $K$ haya viajado jamás por la red.

### Enumere y explique los tres tipos de autentificación de un usuario frente a un sistema informático.
1. **Por lo que sabes:** Basado en información secreta que el usuario memoriza (contraseñas, PIN, patrones).
2. **Por lo que tienes:** Basado en la posesión física de un objeto o dispositivo (tarjetas inteligentes, *tokens* criptográficos, llaves USB, teléfono móvil).
3. **Por lo que eres (Biometría):** Basado en características físicas o de comportamiento únicas del individuo (huella dactilar, iris/retina, reconocimiento facial o de voz).

### Enumere y explique brevemente al menos dos estrategias de prevención de alteraciones en sistemas de ficheros.
1. **Firma Digital:** Garantiza tanto la integridad como la autenticidad del origen de programas, actualizaciones o documentos suministrados por terceros.
2. **CRC y Funciones Resumen (*Hash*):** Se calcula la huella digital de los archivos críticos del sistema (como ejecutables o configuraciones) y se guarda en un lugar seguro. Periódicamente se recalculan para detectar cualquier modificación no autorizada.

---

## 5. Seguridad de Redes, Arquitectura OSI y Malware

### Enumere y explique brevemente los tres elementos básicos de la arquitectura de seguridad OSI.
1. **Ataque a la Seguridad:** Cualquier acción que compromete la seguridad de la información de una organización. Puede ser **pasivo** (solo escucha/observa) o **activo** (modifica o interrumpe).
2. **Mecanismo de Seguridad:** Herramienta o técnica diseñada para prevenir, detectar o recuperarse de un ataque (ej. cifrado, firma digital, control de acceso).
3. **Servicio de Seguridad:** Prestación que mejora la seguridad de los sistemas de procesamiento y transferencia de datos (ej. confidencialidad, integridad, no repudio). Se implementa haciendo uso de uno o varios mecanismos.

### Explique brevemente dos tipos de ataques pasivos a una red de computadoras.
1. **Análisis de tráfico:** El atacante observa los patrones de comunicación (frecuencia de mensajes, tamaño de los paquetes, direcciones de origen y destino) incluso si el contenido está cifrado, para deducir información sensible.
2. **Uso de canales laterales (*Side-channel attacks*):** Extracción de información analizando fugas físicas del hardware mientras opera, como variaciones en el consumo eléctrico, emisiones electromagnéticas, ruido acústico, calor o el tiempo que tarda en ejecutar operaciones criptográficas.

### Ponga un ejemplo en el que un sistema sufra una pérdida de disponibilidad.
Un **ataque de Denegación de Servicio (DoS o DDoS)**, en el que se satura un servidor web con millones de peticiones falsas simultáneas hasta agotar su ancho de banda o CPU, impidiendo que los usuarios legítimos puedan acceder al servicio.

### ¿Cuáles son las características principales de un sistema trampa (*Honeypot*)?
* **Imita** el comportamiento de un sistema o recurso valioso para atraer a un intruso.
* Está **aislado** mediante mecanismos de contención para que, una vez comprometido, el atacante no pueda saltar a otros recursos reales de la red ni al exterior.
* Está **monitorizado de forma transparente** (sin que el atacante lo note), registrando absolutamente toda su actividad y herramientas.
* Su objetivo es que **únicamente los intrusos** interactúen con él (cualquier tráfico hacia el *honeypot* es sospechoso por definición).
* No debe levantar sospechas para mantener al atacante entretenido mientras se estudian sus técnicas.

### Explique brevemente tres tipos de programas maliciosos (*Malware*).
* **Virus:** Código malicioso que se inserta dentro de otros programas o ficheros legítimos. Necesita intervención humana (ejecutar el archivo) para propagarse y suele causar daños o alteraciones.
* **Gusanos (*Worms*):** Programas independientes que se replican y propagan automáticamente a través de la red explotando vulnerabilidades, sin necesitar intervención humana. Aunque no siempre destruyen archivos, colapsan redes y sistemas por saturación.
* **Troyanos:** Programas que se presentan bajo una apariencia legítima e inofensiva (usando ingeniería social para que el usuario los instale), pero que en segundo plano abren puertas traseras (*backdoors*) o roban información. No se autorreplican por sí solos.
* **Conejos (*Rabbits* o *Fork Bombs*):** Programas diseñados para multiplicarse a máxima velocidad dentro de un mismo sistema hasta agotar sus recursos (CPU, memoria RAM o disco) y bloquearlo.

### Imagine que su empresa quiere donar una de sus computadoras para fines benéficos, y le encarga a usted que la prepare, ¿qué acciones llevaría a cabo sobre la misma?
*(Nota: Esta pregunta aparecía sin responder en la imagen; esta es la respuesta completa)*:
1. **Copia de seguridad y revocación:** Hacer respaldo de los datos corporativos necesarios y revocar cualquier certificado digital, licencia o credencial asociada a ese equipo.
2. **Borrado seguro de datos (*Sanitización*):** No basta con formatear o borrar archivos de forma convencional, ya que son recuperables. Se debe realizar un **borrado seguro mediante sobrescritura múltiple** (ej. estándar DoD o herramientas como DBAN) en discos mecánicos (HDD), o ejecutar un comando **ATA Secure Erase / borrado criptográfico** en unidades SSD. Si el disco contenía información altamente clasificada, se recomienda su destrucción física y colocar un disco nuevo.
3. **Reinstalación limpia:** Instalar desde cero un sistema operativo legítimo con su correspondiente licencia válida, libre de software propietario o configuraciones internas de la empresa.

### ¿Qué es una condición de carrera (*Race Condition*)? Ponga un ejemplo.
* **Definición:** Es una vulnerabilidad que ocurre cuando dos o más procesos o hilos acceden de forma concurrente a un mismo recurso compartido (un fichero, una variable en memoria, etc.) sin la debida sincronización, haciendo que el resultado final dependa del orden impredecible en que se ejecuten.
* **Consecuencias / Ejemplo:** Un ejemplo clásico es el ataque **TOCTOU (*Time-of-Check to Time-of-Use*)**: un programa privilegiado comprueba si un usuario tiene permisos para escribir en un fichero temporal; en el microsegundo que transcurre entre esa comprobación y la escritura real, un atacante sustituye el fichero temporal por un enlace simbólico hacia un archivo crítico del sistema (como `/etc/passwd`), logrando escribir en ficheros protegidos o escalar privilegios.

### Explique brevemente los tres tipos de análisis que puede llevar a cabo un sistema de detección de intrusiones (IDS).
1. **Detección de usos indebidos (basada en firmas):** Compara la actividad o el tráfico de red con una base de datos de patrones o firmas de ataques conocidos. Es muy precisa, pero **solo detecta ataques previamente catalogados**.
2. **Detección de anomalías:** Establece mediante métodos estadísticos o aprendizaje automático cuál es el comportamiento "normal" del sistema y alerta ante cualquier desviación significativa. Permite **detectar ataques nuevos o desconocidos (*Zero-Day*)**, aunque genera más falsos positivos.
3. **Análisis de integridad:** Comprueba periódicamente (mediante sumas de verificación o *hashes*) que los archivos, registros y elementos críticos del sistema permanezcan inalterados respecto a su estado original seguro.