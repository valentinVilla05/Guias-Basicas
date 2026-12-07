# Test Enero 2016
## Parte A: Verdadero o Falso

> 1. **Un administrador debería revisar periódicamente alguna *bugtraq*.**
   - **Verdadero:** Las listas de correo o bases de datos de vulnerabilidades como *Bugtraq* permiten estar al tanto de fallos recién descubiertos y parches disponibles para los sistemas administrados.

> 2. **Las expectativas de seguridad recogen el funcionamiento real esperado de un sistema, incluyendo los riesgos que tiene.**
   - **Verdadero:** Definen el nivel de protección y comportamiento seguro que se espera del sistema bajo unas condiciones y riesgos asumidos.

> 3. **Aumentar la seguridad de un sistema suele conllevar una reducción de la usabilidad, de la funcionalidad o de ambas.**
   - **Verdadero:** Existe un compromiso clásico en seguridad: introducir más controles, restricciones o pasos de verificación suele hacer el sistema menos cómodo o limitar ciertas funciones.

> 4. **Los ataques a un sistema informático sólo pueden ser llevados a cabo por personas con muchos conocimientos y gran motivación.**
   - **Falso:** También existen atacantes con pocos conocimientos técnicos (como los *script kiddies*) que utilizan herramientas automatizadas creadas por terceros.

> 5. **Una *condición de carrera* consiste en un camino de ejecución entre varios procesos concurrentes que deja momentáneamente el sistema en una situación vulnerable.**
   - **Verdadero:** Se produce cuando el resultado depende del orden o temporización no controlada de procesos concurrentes, creando una ventana temporal explotable.

> 6. **Los cifrados de transposición consisten en sustituir unos símbolos por otros diferentes en el mensaje.**
   - **Falso:** Eso define a los cifrados de **sustitución**; los de transposición reordenan las posiciones de los símbolos originales sin cambiarlos.

> 7. **Un ataque de *denegación de servicio* degrada la disponibilidad de la Información.**
   - **Verdadero:** Su objetivo es saturar recursos o interrumpir servicios para impedir que los usuarios legítimos accedan a la información o al sistema.

> 8. **El algoritmo de Diffie-Hellman es un refinamiento sobre el algoritmo RSA.**
   - **Falso:** Diffie-Hellman (1976) es anterior a RSA (1977) y sirve para el intercambio seguro de claves, no es una mejora de RSA.

> 9. **El control de acceso por contraseñas es un método que deposita la responsabilidad en el usuario.**
   - **Verdadero:** La eficacia del sistema depende en gran medida de que el usuario elija una contraseña robusta y la mantenga en secreto.

> 10. **La propiedad de *integridad* implica que la información de un sistema no puede sufrir ninguna modificación.**
- **Falso:** Implica que la información no puede ser modificada de forma **no autorizada** (los usuarios con permisos sí pueden modificarla legítimamente).

> 11. **La generalización del uso de las redes de computadores complica el control del acceso a la información, ya que es posible consultarla desde múltiples dispositivos.**
- **Verdadero:** Aumenta la superficie de exposición y los puntos de acceso, dificultando la autenticación y el control perimetral.

> 12. **La reducción de auditoría consiste en comprimir los ficheros de registro.**
- **Falso:** Consiste en filtrar y eliminar registros redundantes o irrelevantes para facilitar el análisis, no simplemente en comprimir archivos (como ZIP o GZIP).

> 13. **Las políticas de seguridad son el resultado de documentar las expectativas de seguridad.**
- **Verdadero:** Traducen las expectativas y requisitos de seguridad de la organización en normas, reglas y directrices formales por escrito.

> 14. **Un sistema se considera seguro si la probabilidad de que se produzca un robo de datos, una manipulación, o una interrupción del servicio, está por debajo de un límite tolerable.**
- **Verdadero:** La seguridad absoluta no existe; un sistema es seguro cuando el riesgo residual se mantiene dentro de unos umbrales aceptables.

> 15. **El Criptoánalisis consiste en determinar el algoritmo de cifrado a partir de un conjunto de mensajes interceptados.**
- **Falso:** Según el principio de Kerckhoffs, el algoritmo se asume conocido; el criptoanálisis busca obtener el texto en claro o la **clave** secreta sin conocerla previamente.

> 16. **Internet es un sistema descentralizado.**
- **Verdadero:** Está compuesta por miles de redes autónomas interconectadas sin un único nodo central que controle toda la red.

> 17. **La criptografía asimétrica no es vulnerable frente a ataques de intermediario.**
- **Falso:** Si no se autentican las claves públicas (por ejemplo, mediante certificados digitales o firmas), un atacante puede suplantar claves en un ataque *Man-in-the-Middle* (MitM).

> 18. **Un sistema de archivos emplea el control de accesos para garantizar la integridad de los datos.**
- **Verdadero:** Mediante listas de control de acceso (ACL) o permisos (lectura/escritura), evita que usuarios no autorizados alteren o borren archivos.

> 19. **Desde el punto de vista de la Seguridad, un *ataque* consiste en provocar un daño a un sistema de manera intencionada.**
- **Verdadero:** A diferencia de un fallo fortuito o accidente, un ataque implica intencionalidad deliberada para comprometer la confidencialidad, integridad o disponibilidad.

> 20. **Un MAC es una función resumen que no necesita una clave para poder ser calculada.**
- **Falso:** Un *Message Authentication Code* (MAC) requiere obligatoriamente una clave secreta compartida para su cálculo (las funciones resumen sin clave son los MDC o *hashes* puros).

> 21. **Para reducir el tamaño de la *ventana de exposición* conviene corregir las vulnerabilidades de forma rápida.**
- **Verdadero:** La ventana de exposición es el tiempo entre que se descubre un fallo y se corrige; parchar rápido minimiza el tiempo en que el sistema es vulnerable.

> 22. **Una alteración en un sistema generalmente se traduce en cambios no deseados de su *software*, pero no de los datos asociados.**
- **Falso:** Un incidente o alteración puede modificar tanto el *software* (binarios, configuración) como los datos almacenados o procesados por el sistema.

> 23. **En una empresa es obligatorio disponer de un *documento de seguridad*, con independencia del nivel al que pertenezcan los ficheros con datos personales.**
- **Verdadero:** Bajo la normativa española clásica de protección de datos (LOPD / RLOPD, contexto de este examen), toda organización que tratara datos personales debía elaborar un Documento de Seguridad (incluso en el nivel básico).

> 24. **Un *sistema trampa* jamás debe entorpecer la actividad de un intruso, para no despertar sospechas.**
- **Falso:** Existen sistemas trampa (*honeypots* o *tarpits*) diseñados precisamente para ralentizar o entorpecer al atacante y hacerle perder tiempo y recursos.

> 25. **La Agencia Española de Protección de Datos proporciona unas directrices para redactar el documento de seguridad relativo al tratamiento de datos de carácter personal.**
- **Verdadero:** La AEPD publicó guías y modelos oficiales para ayudar a las entidades a redactar y mantener dicho documento conforme a la normativa.

> 26. **Los sistemas operativos no suelen incorporar funciones específicas para la seguridad; éstas deben ser implementadas mediante programas adicionales.**
- **Falso:** Los sistemas operativos modernos incluyen mecanismos nativos esenciales de seguridad como gestión de usuarios, control de permisos, aislamiento de memoria y auditoría.

> 27. **La *pregunta secreta* para recuperar contraseñas degrada la seguridad de un sistema.**
- **Verdadero:** Suele ser un eslabón débil porque las respuestas a menudo son fáciles de adivinar, deducir mediante ingeniería social o encontrar en fuentes públicas.

> 28. **Los errores (*bugs*) en los programas provocan molestias en los usuarios, pero no dañan los sistemas.**
- **Falso:** Muchos *bugs* constituyen vulnerabilidades críticas de seguridad que permiten ejecutar código arbitrario, corromper datos o provocar caídas completas del sistema.

> 29. **Ninguna computadora actual puede llevar a cabo $2^{256}$ operaciones aritméticas simples en un tiempo razonable.**
- **Verdadero:** $2^{256}$ es una cifra astronómica ($\approx 1.15 \times 10^{77}$), inviable computacionalmente incluso para los supercomputadores más potentes durante miles de millones de años.

> 30. **Una escalada de privilegios se lleva a cabo siempre que un proceso solicita al Sistema Operativo el acceso a un recurso que estaba bloqueado.**
- **Falso:** Solicitar acceso a un recurso es una operación normal (que será concedida o denegada según los permisos); la escalada de privilegios ocurre cuando se obtienen permisos superiores a los asignados legítimamente, normalmente explotando un fallo.

---

## Parte B: Preguntas de desarrollo breve

> 1. **Ventajas e inconvenientes de las *políticas de seguridad procesales*.**
   - **Ventajas:** Son flexibles, fáciles de adaptar a situaciones imprevistas y se basan en el sentido común y el criterio humano ante casos no contemplados explícitamente.
   - **Inconvenientes:** Son ambiguas, difíciles de auditar o automatizar y dependen de la interpretación y disciplina de cada usuario o administrador.

> 2. **Defina el concepto de Criptosistema.**
   - Es el conjunto de elementos y algoritmos necesarios para proporcionar seguridad mediante criptografía. Formalmente está formado por una quíntupla: el espacio de textos en claro, el espacio de textos cifrados, el espacio de claves, el algoritmo de cifrado y el algoritmo de descifrado.

> 3. **¿Qué es una *condición de carrera*? Ponga un ejemplo.**
   - Es una vulnerabilidad que ocurre cuando dos o más procesos concurrentes acceden y manipulan un mismo recurso compartido sin la debida sincronización, haciendo que el resultado dependa del orden de ejecución.
   - **Ejemplo (TOCTOU):** Un programa con privilegios comprueba si un usuario tiene permiso para escribir en un archivo temporal (`check`) y, justo antes de abrirlo (`use`), un atacante sustituye ese archivo por un enlace simbólico a `/etc/passwd`, logrando sobrescribirlo.

> 4. **Enumere y explique brevemente los tres elementos básicos de la arquitectura de seguridad OSI.**
   - **Servicios de seguridad:** Capacidades que protegen los sistemas y transmisiones (confidencialidad, autenticación, integridad, no repudio y control de acceso).
   - **Mecanismos de seguridad:** Herramientas o técnicas concretas empleadas para implementar los servicios (cifrado, firma digital, listas de control de acceso, etc.).
   - **Ataques de seguridad:** Acciones que comprometen la seguridad de la información (interrupción, interceptación, modificación y fabricación).

> 5. **Explique cuál es el mecanismo que emplea PGP para poder enviar el mismo mensaje cifrado a varios destinatarios distintos.**
   - PGP utiliza un **esquema de cifrado híbrido**: primero cifra el mensaje una única vez usando una clave simétrica aleatoria de un solo uso (clave de sesión). Después, cifra esa misma clave de sesión por separado con la clave pública de cada uno de los destinatarios y adjunta todas las claves cifradas en la cabecera del mensaje. Así, cada receptor descifra la clave de sesión con su propia clave privada y luego descifra el cuerpo del mensaje.

> 6. **Explique brevemente los tres tipos de análisis que puede llevar a cabo un sistema de detección de intrusiones.**
   - **Detección basada en firmas (o uso indebido):** Compara el tráfico o los eventos con una base de datos de patrones de ataques ya conocidos (similar a un antivirus).
   - **Detección basada en anomalías:** Establece un perfil del comportamiento normal del sistema o red y genera alertas cuando detecta desviaciones estadísticas significativas respecto a esa línea base.
   - **Detección basada en especificación (o protocolos):** Analiza si el comportamiento de un protocolo o aplicación cumple estrictamente con las reglas y especificaciones formales definidas para su funcionamiento.