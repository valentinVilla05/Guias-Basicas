# Posibles Preguntas de Seguridad en Enero

> Obtenidas del examen realizado en clase del grupo A ( han dicho que pondran estas o parecidas en enero )

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **V** | **V** | **F** | **V** | **V** | **F** | **V** | **F** | **F** | **F** | **F** | **F** | **V** | **V** | **V** |

| 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **F** | **F** | **V** | **F** | **F** | **F** | **V** | **V** | **F** | **F** | **V** | **F** | **F** | **V** | **V** |

---

### Preguntas y justificación

1. **Un sistema se considera seguro si se comporta como debe.**
   * **Respuesta:** **V**
   * **Por qué:** Es la definición clásica de seguridad informática (Garfinkel y Spafford): un sistema es seguro si podemos confiar en que hará exactamente lo que se supone que debe hacer (y nada más).

2. **La máquina Enigma es un sistema de cifrado de sustitución.**
   * **Respuesta:** **V**
   * **Por qué:** Utiliza rotores electromecánicos que implementan un cifrado de sustitución polialfabética, reemplazando cada letra por otra según la posición de los rotores.

3. **Una asociación de seguridad en IPSec es una relación bidireccional entre un emisor y un receptor que ofrece servicios de seguridad al tráfico que transporta.**
   * **Respuesta:** **F**
   * **Por qué:** Una Asociación de Seguridad (SA) en IPsec es **unidireccional** (simplex). Para proteger el tráfico en ambos sentidos se necesitan dos SA distintas.

4. **Las políticas de seguridad se estructuran como enunciados que especifican el funcionamiento correcto de una entidad.**
   * **Respuesta:** **V**
   * **Por qué:** Definen las reglas, normas y el comportamiento esperado y permitido dentro de un sistema u organización para garantizar su seguridad.

5. **Una escalada de privilegios es cuando un proceso logra fraudulentamente el acceso a recursos que no le corresponden.**
   * **Respuesta:** **V**
   * **Por qué:** Consiste en explotar un fallo o error de configuración para obtener permisos superiores (como administrador o *root*) a los autorizados originalmente.

6. **La mejor forma de mejorar la seguridad de un sistema es aumentando su funcionalidad.**
   * **Respuesta:** **F**
   * **Por qué:** A mayor funcionalidad, mayor complejidad, más líneas de código y mayor superficie de ataque, lo que aumenta la probabilidad de fallos y vulnerabilidades.

7. **El modo de operación ECB no permite detectar sustituciones e inserciones de bloques en el mensaje.**
   * **Respuesta:** **V**
   * **Por qué:** En ECB (*Electronic Codebook*) cada bloque se cifra de forma totalmente independiente con la misma clave, por lo que un atacante puede reordenar, sustituir o eliminar bloques cifrados sin que el descifrado detecte alteraciones de integridad.

8. **Un sistema de detección/prevención de intrusiones posee tres módulos: un firewall, un escáner y un sistema experto.**
   * **Respuesta:** **F**
   * **Por qué:** La arquitectura típica de un IDS/IPS se compone de sensores (recolección de datos), analizadores (motores de detección por firmas o anomalías) y consolas/módulos de respuesta, no de un firewall ni de un escáner de vulnerabilidades.

9. **Diceware es un gestor de contraseñas que permite almacenarlas en la nube.**
   * **Respuesta:** **F**
   * **Por qué:** Diceware es un método físico/manual para **generar** frases de contraseña (*passphrases*) aleatorias lanzando dados y consultando una lista de palabras, no un gestor en la nube.

10. **Una colisión en una función resumen es cuando dos mensajes iguales tienen distinto hash.**
    * **Respuesta:** **F**
    * **Por qué:** Una función hash es determinista (dos mensajes iguales siempre dan el mismo hash). Una colisión ocurre cuando **dos mensajes distintos** producen el **mismo hash**.

11. **Un ataque es aquel suceso fortuito cuyo objetivo es dañar un sistema.**
    * **Respuesta:** **F**
    * **Por qué:** Un ataque es una acción **deliberada e intencionada** (no fortuita). Los sucesos fortuitos o accidentales se consideran fallos, errores o desastres, no ataques.

12. **Las expectativas de seguridad representan el funcionamiento ideal de un sistema.**
    * **Respuesta:** **F**
    * **Por qué:** Las expectativas de seguridad reflejan el funcionamiento **real y razonable** que se espera de un sistema asumiendo sus riesgos residuales, no un estado ideal o infalible.

13. **TLS está basado en la versión 3 de SSL, aunque es incompatible con él.**
    * **Respuesta:** **V**
    * **Por qué:** TLS 1.0 se diseñó directamente sobre SSL 3.0, pero introdujo cambios criptográficos y de protocolo que hacen que ambos estándares no sean directamente interoperables sin mecanismos de degradación.

14. **Es posible construir un cifrado de flujo a partir de un cifrado de bloques.**
    * **Respuesta:** **V**
    * **Por qué:** Modos de operación como **CTR** (*Counter*), **OFB** (*Output Feedback*) o **CFB** (*Cipher Feedback*) convierten un cifrador de bloques en un generador de flujo de claves (*keystream*).

15. **Los archivos de registro almacenan una bitácora con los eventos más significativos del funcionamiento de un sistema.**
    * **Respuesta:** **V**
    * **Por qué:** Es la definición exacta de un archivo *log* o bitácora de auditoría del sistema.

16. **Debido a la gran cantidad de productos software que existen, no tenemos ningún mecanismo unificado para asignar identificadores únicos a todas las vulnerabilidades que se van encontrando.**
    * **Respuesta:** **F**
    * **Por qué:** Existe el estándar **CVE** (*Common Vulnerabilities and Exposures*), diseñado específicamente para asignar identificadores únicos y públicos a las vulnerabilidades conocidas.

17. **La difusión está asociada a la sustitución de unos símbolos por otros, sin cambiarlos de lugar.**
    * **Respuesta:** **F**
    * **Por qué:** Esa definición corresponde a la **confusión**. La **difusión** consiste en dispersar la influencia de un bit del texto en claro sobre muchos bits del texto cifrado (asociada a la transposición o permutación).

18. **Una Honeynet captura grandes cantidades de información que, una vez filtrada, resulta muy útil.**
    * **Respuesta:** **V**
    * **Por qué:** Al ser una red trampa completa, registra todo el tráfico e interacciones de los atacantes, generando un gran volumen de datos que tras analizarse aporta inteligencia valiosa sobre sus técnicas.

19. **Las copias de seguridad deben estar en el mismo equipo que los datos, para facilitar su recuperación en el caso de que se produzcan pérdidas.**
    * **Respuesta:** **F**
    * **Por qué:** Si el equipo sufre un fallo físico, robo o infección por *ransomware*, se perderían tanto los datos originales como la copia. Deben almacenarse en soportes externos o ubicaciones separadas.

20. **La criptografía asimétrica no es vulnerable frente a ataques de intermediario.**
    * **Respuesta:** **F**
    * **Por qué:** Si no existe un mecanismo de autenticación de las claves públicas (como certificados digitales y una PKI), un atacante puede suplantar las claves públicas en un ataque *Man-in-the-Middle* (MitM).

21. **Un daño poco probable siempre implica menos riesgo que otro muy probable.**
    * **Respuesta:** **F**
    * **Por qué:** El riesgo depende tanto de la probabilidad como del **impacto** ($\text{Riesgo} = \text{Probabilidad} \times \text{Impacto}$). Un evento poco probable con un impacto catastrófico puede representar un riesgo mayor que uno muy probable con impacto insignificante.

22. **El elemento más característico de una honeynet de segunda generación (GenII) es el honeywall.**
    * **Respuesta:** **V**
    * **Por qué:** Las honeynets GenII introdujeron el *Honeywall*, una pasarela invisible en capa 2 que monitoriza, captura y controla el tráfico entrante y saliente para evitar que la red comprometida ataque a terceros.

23. **Las expectativas de seguridad recogen el funcionamiento real esperado de un sistema, incluyendo los riesgos que tiene.**
    * **Respuesta:** **V**
    * **Por qué:** A diferencia de una visión idealista, las expectativas asumen las limitaciones técnicas y los riesgos aceptados del sistema en producción.

24. **El algoritmo RC4 emplea 256 S-cajas.**
    * **Respuesta:** **F**
    * **Por qué:** RC4 utiliza **una única** tabla de permutación (vector de estado $S$) de 256 bytes (valores de 0 a 255), no 256 S-cajas distintas.

25. **Los errores (bugs) en el código de un programa pueden producir daños por sí mismos.**
    * **Respuesta:** **F**
    * **Por qué:** En seguridad informática, un *bug* o vulnerabilidad es una debilidad pasiva en el código; para que se materialice un daño de seguridad, es necesario que una amenaza o un *exploit* lo active o aproveche.

26. **Un exploit es una técnica que permite aprovechar una vulnerabilidad para dañar un sistema.**
    * **Respuesta:** **V**
    * **Por qué:** Es un fragmento de código, datos o secuencia de comandos diseñada para sacar partido de un fallo de seguridad y provocar un comportamiento no deseado.

27. **El criptoanálisis consiste en determinar la clave de cifrado a partir de un conjunto suficientemente grande de mensajes en claro.**
    * **Respuesta:** **F**
    * **Por qué:** Tener solo mensajes en claro no sirve para romper un cifrado; el criptoanálisis estudia cómo recuperar el texto en claro o la clave a partir de **textos cifrados** (o pares de texto en claro y texto cifrado).

28. **PGP proporciona servicios de seguridad orientados a conexión.**
    * **Respuesta:** **F**
    * **Por qué:** PGP (*Pretty Good Privacy*) se utiliza principalmente para proteger correo electrónico y archivos, por lo que ofrece seguridad a nivel de aplicación en comunicaciones **no orientadas a conexión** (almacenamiento y reenvío).

29. **La ventana de exposición se cierra cuando todos los usuarios de un programa han instalado el parche correspondiente.**
    * **Respuesta:** **V**
    * **Por qué:** Mientras existan sistemas sin parchear desde que se descubre o publica una vulnerabilidad, los atacantes siguen teniendo margen para explotarla.

30. **En Criptografía, hay que suponer que un atacante lo sabe todo sobre nuestro sistema, excepto los valores concretos de las claves que emplea.**
    * **Respuesta:** **V**
    * **Por qué:** Es el **principio de Kerckhoffs**: la seguridad de un criptosistema debe residir únicamente en el secreto de la clave, nunca en el secreto del algoritmo.