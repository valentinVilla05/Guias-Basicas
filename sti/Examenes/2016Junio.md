# Junio 2016
## Parte A: Verdadero o Falso

> 1. **Los principales protocolos de comunicaciones sólo fueron aprobados por la industria como estándares cuando todas sus vulnerabilidades habían sido completamente eliminadas.**
- **Falso:** Muchos protocolos fundamentales (como TCP/IP, HTTP o SMTP) se estandarizaron priorizando la interoperabilidad y funcionalidad antes de contemplar la seguridad, descubriéndose vulnerabilidades años después.

> 2. **Cualquier equipo conectado a Internet sufre de forma habitual ataques.**
- **Verdadero:** Los sistemas conectados a la red pública reciben constantemente escaneos automáticos, intentos de intrusión y tráfico malicioso por parte de *bots* y atacantes.

> 3. **La *ventana de exposición* es el tiempo que transcurre desde que se descubre una vulnerabilidad hasta que se corrige.**
- **Verdadero:** Es la definición exacta del intervalo temporal durante el cual un sistema permanece expuesto a ser explotado antes de aplicarse el parche o mitigación correspondiente.

> 4. **Los ataques a un sistema informático suelen ser automatizables, de forma que cualquiera puede lanzarlos.**
- **Verdadero:** Existen herramientas, *exploits* públicos y *kits* automatizados que permiten a personas sin conocimientos avanzados (como *script kiddies*) ejecutar ataques fácilmente.

> 5. **Cuando un sistema falla, basta con formatearlo y hacer una copia de seguridad.**
- **Falso:** Hacer la copia de seguridad *después* del fallo o del formateo no sirve para recuperar los datos previos; además, si hubo una intrusión, es necesario analizar la causa y corregir la vulnerabilidad antes de restaurar.

> 6. **Se denomina *daño* a las alteraciones que se producen cuando el sistema funciona correctamente.**
- **Falso:** Un daño es una alteración perjudicial o pérdida en el sistema o sus datos provocada por un fallo, accidente o ataque, no por su funcionamiento normal.

> 7. **La generalización del uso de las redes de computadores simplifica el control del acceso a la información, ya que es posible consultarla desde múltiples dispositivos.**
- **Falso:** Al contrario, el acceso distribuido desde múltiples ubicaciones y dispositivos complica la gestión de identidades, la autenticación y la protección del perímetro.

> 8. **Para reducir el tamaño de la *ventana de exposición* conviene corregir las vulnerabilidades de forma rápida.**
- **Verdadero:** Aplicar parches o contramedidas con rapidez acorta el tiempo que los atacantes tienen disponible para explotar el fallo.

> 9. **El control de acceso por contraseñas en aplicaciones telemáticas está siendo sustituido por la biometría.**
- **Falso:** La biometría requiere sensores físicos específicos y plantea problemas de privacidad y revocación en entornos remotos; en aplicaciones telemáticas se complementa con autenticación multifactor (MFA), pero no sustituye de forma generalizada a las contraseñas.

> 10. **SSL es una evolución del protocolo TLS.**
- **Falso:** Es al revés: **TLS** (*Transport Layer Security*) es la evolución estandarizada y más segura del antiguo protocolo **SSL** (*Secure Sockets Layer*).

> 11. **La Agencia Española de Protección de Datos proporciona unas directrices para redactar el documento de seguridad relativo al tratamiento de datos de carácter personal.**
- **Verdadero:** La AEPD publicó guías y modelos oficiales para facilitar a las organizaciones la redacción y mantenimiento del Documento de Seguridad exigido por la normativa española de protección de datos.

> 12. **Las copias de seguridad no deben estar físicamente en el mismo lugar que el sistema.**
- **Verdadero:** Almacenarlas en una ubicación externa (*off-site*) garantiza su supervivencia ante desastres físicos locales como incendios, inundaciones o robos.

> 13. **La difusión por sí misma sería suficiente para obtener un alto nivel de seguridad. Sin embargo, esto no ocurre con la confusión.**
- **Falso:** Según Claude Shannon, un cifrado seguro requiere combinar **ambas** propiedades (confusión y difusión); por separado son vulnerables al criptoanálisis.

> 14. **El algoritmo RC4 emplea una única S-Caja 8x8.**
- **Verdadero:** RC4 mantiene una permutación interna de 256 bytes (una tabla de estado $S$ de $2^8$ entradas de 8 bits) que actúa dinámicamente como una única S-caja de $8 \times 8$.

> 15. **El algoritmo RSA se apoya en el problema del logaritmo discreto.**
- **Falso:** RSA basa su seguridad en la dificultad de la **factorización de números enteros** muy grandes (el logaritmo discreto es la base de Diffie-Hellman o ElGamal).

> 16. **Existen programas *maliciosos* diseñados expresamente para eliminar vulnerabilidades de los sistemas.**
- **Falso:** El *malware* está diseñado para dañar, espiar o tomar el control sin autorización; aunque existieron gusanos "benignos" (como *Welchia*) que intentaban parchar sistemas, no es la finalidad ni definición del software malicioso.

> 17. **Los errores (*bugs*) en los programas provocan molestias en los usuarios, pero no dañan los sistemas.**
- **Falso:** Muchos *bugs* representan fallos críticos de seguridad que permiten ejecutar código arbitrario, corromper datos o provocar la caída completa del sistema.

> 18. **Un *hacker* de menos de 14 años se conoce también como *script kiddie*.**
- **Falso:** El término *script kiddie* hace referencia a la falta de conocimientos técnicos (limitarse a usar herramientas creadas por otros), no a la edad del individuo.

> 19. **SSH puede funcionar tanto por debajo de la capa de transporte, como a nivel de aplicación.**
- **Falso:** SSH (*Secure Shell*) es un protocolo que opera exclusivamente a **nivel de aplicación** (encima de TCP, en la capa de transporte).

> 20. **SSL, al igual que IPSec, es un protocolo que se coloca por encima de la capa de transporte.**
- **Falso:** Mientras que SSL/TLS opera por encima de la capa de transporte (sobre TCP), **IPSec** opera en la **capa de red** (nivel IP), por debajo de la capa de transporte.

> 21. **Los cifrados de transposición se basan en alterar las posiciones de los símbolos en el mensaje.**
- **Verdadero:** Reordenan los caracteres o bits del texto en claro siguiendo una regla o clave, sin sustituir unos símbolos por otros.

> 22. **Un *bugtraq* es una lista de correo electrónico sobre vulnerabilidades y temas de seguridad.**
- **Verdadero:** *Bugtraq* nació históricamente como una conocida lista de correo moderada dedicada a la divulgación y discusión de vulnerabilidades de seguridad informática.

> 23. **Un CVE es un código asignado a una vulnerabilidad que le permite ser identificada de forma unívoca.**
- **Verdadero:** *Common Vulnerabilities and Exposures* (CVE) proporciona un identificador estándar único (ej. `CVE-2023-12345`) para cada vulnerabilidad pública catalogada.

> 24. **Los cifrados de flujo tratan de imitar el modelo de cifrado *seguro* de Shannon.**
- **Verdadero:** Buscan aproximarse a la libreta de un solo uso (*One-Time Pad*, el cifrado perfectamente seguro de Shannon) generando un flujo pseudoaleatorio de clave que se combina bit a bit (mediante XOR) con el texto en claro.

> 25. **La Máquina Enigma es un sistema de cifrado de sustitución.**
- **Verdadero:** Implementaba un cifrado de **sustitución polialfabética** electromecánica mediante rotores y un panel de conexiones.

> 26. **La reducción de auditoría consiste en eliminar información redundante o irrelevante de los registros de auditoría.**
- **Verdadero:** Es un proceso de filtrado y preprocesamiento que disminuye el tamaño de los *logs* conservando solo los eventos significativos para el análisis.

> 27. **Una escalada de privilegios es cuando un proceso logra fraudulentamente el acceso a recursos que no le corresponden.**
- **Verdadero:** Ocurre cuando un usuario o proceso obtiene permisos superiores a los que tenía asignados legítimamente (por ejemplo, pasar de usuario estándar a administrador/root).

> 28. **En una empresa es opcional disponer de un *documento de seguridad* cuando se manejen únicamente ficheros con datos personales de nivel medio.**
- **Falso:** Bajo la normativa española de protección de datos (LOPD/RLOPD, contexto de esta pregunta), el Documento de Seguridad era **obligatorio para todos los niveles** (básico, medio y alto).

> 29. **Todo criptosistema cumple la condición $D_k(E_k(m)) = m$.**
- **Verdadero:** Es el requisito fundamental de reversibilidad: al descifrar con la clave correspondiente un mensaje previamente cifrado, debe recuperarse el mensaje original $m$ (en asimétrica se expresa usando el par de claves $D_{k_{priv}}(E_{k_{pub}}(m)) = m$).

> 30. **Todos los sistemas operativos proporcionan algún tipo de mecanismo para garantizar la seguridad.**
- **Falso:** Sistemas operativos muy antiguos, minimalistas o embebidos específicos (como MS-DOS o ciertos RTOS simples) carecían por completo de mecanismos de seguridad, autenticación o aislamiento de memoria