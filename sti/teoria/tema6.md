## 1. Los datos de carácter personal

- Muchos de los datos que manejan las organizaciones son **personales**.
- Esos datos **NO son propiedad de la empresa**, sino que esta debe **custodiarlos** y garantizar los derechos que sobre ellos tiene su titular (acceso, rectificación, supresión/olvido, etc.).
- La ley exige que se lleven a cabo una serie de medidas, recogidas en el **Reglamento General de Protección de Datos (RGPD)**.

---

## 2. Ley Orgánica de Protección de Datos (LOPD / LOPDGDD)

La normativa española original (**LOPD**, promulgada en 1999) transpuso la Directiva europea de protección de datos y fue desarrollada por su reglamento en **2007**:

- **Enfoque fundamentalmente técnico.**
- Organiza los datos en **niveles de seguridad**.
- Contempla la figura del **responsable de seguridad**.
- Exige **medidas concretas** según el tipo de fichero y su nivel de seguridad asociado.

> **Actualización normativa:** Fue sustituida por la **Ley Orgánica 3/2018, de 5 de diciembre, de Protección de Datos Personales y garantía de los derechos digitales (LOPDGDD)**, para adaptar la legislación española al **RGPD**.

---

## 3. Reglamento General de Protección de Datos (RGPD)

- Promulgado por la **Unión Europea** para unificar la normativa de los países miembros.
- Aplicable desde **mayo de 2018**.
- **Principio de responsabilidad proactiva:** las medidas deben ser preventivas y anticiparse a los problemas.
- **Enfoque de riesgo:** tiene en cuenta la naturaleza, el ámbito, los fines y el contexto del tratamiento de los datos.
- Se apoya en la **privacidad desde el diseño**.

---

## 4. Privacidad desde el diseño

Se basa en incorporar los principios de privacidad directamente en los procesos de diseño, operación y gestión de los sistemas.

### Principios fundacionales

1. **Proactivo, no reactivo. Preventivo, no correctivo.**
   - Anticiparse a los eventos que afecten a la privacidad antes de que sucedan.
   - Identificar las debilidades para neutralizarlas o minimizar su riesgo, en lugar de aplicar medidas correctivas tras un incidente.
2. **La privacidad como configuración predeterminada.**
   - La configuración por defecto debe quedar establecida desde el diseño.
   - Si el sujeto no realiza ninguna acción de configuración, su privacidad debe seguir garantizada.
3. **Privacidad incorporada en la fase de diseño.**
   - Debe formar parte integral e indisoluble de los sistemas, aplicaciones, productos y servicios.
   - No es una capa adicional que se añade sobre algo preexistente.
4. **Funcionalidad total: pensamiento «todos ganan».**
   - Romper las falsas dicotomías de *privacidad vs. usabilidad*, *privacidad vs. funcionalidad* y *privacidad vs. beneficio*.
   - Asumir que pueden coexistir intereses diferentes y legítimos (los de la organización y los de los usuarios) y hacerlos converger mediante la comunicación.
5. **Aseguramiento de la privacidad en todo el ciclo de vida.**
   - Garantizar la desvinculación, transparencia y capacidad de intervención y control por parte del titular del dato.
   - Analizar detenidamente todas las operaciones (recogida, registro, clasificación, conservación, etc.).
   - Aplicar medidas como la **seudonimización**, el **cifrado** o la **destrucción segura** de los datos.
6. **Visibilidad y transparencia.**
   - La privacidad tiene que ser **demostrable**.
   - La transparencia demuestra diligencia y responsabilidad proactiva.
   - Hacer públicas las políticas de privacidad, informar adecuadamente a los usuarios y ofrecer mecanismos accesibles y sencillos de comunicación, reclamación y compensación.
7. **Enfoque centrado en el sujeto de los datos.**
   - El fin último es garantizar los derechos y libertades de los usuarios.
   - Diseñar procesos, aplicaciones y productos pensando en el usuario.
   - El usuario debe tener un papel activo en la gestión y control de sus datos; su inacción nunca debe perjudicar su privacidad.

### Estrategias de diseño de la privacidad

| Orientadas a los datos | Orientadas a los procesos |
| :--- | :--- |
| **Minimizar:** Tratar la menor cantidad de datos posible. | **Informar:** Facilitar el principio de transparencia. |
| **Ocultar:** Limitar la exposición de los datos. | **Controlar:** Permitir a los sujetos decidir qué se hace con sus datos. |
| **Separar:** Evitar o dificultar relacionar datos independientes de un mismo sujeto. | **Cumplir:** Asegurar que se cumplen los requisitos y obligaciones. |
| **Abstraer:** Reducir el nivel de detalle de los datos. | **Demostrar:** Generar pruebas de que se cumplen las políticas de protección de datos. |

---

## 5. Esquema Nacional de Seguridad (ENS)

Conjunto de normas y directrices que establecen los estándares mínimos de seguridad para los sistemas de información de la **Administración Pública española**, así como para los proveedores que colaboran con ella.

- **Objetivo:** Garantizar la seguridad de los datos y servicios electrónicos, protegiéndolos de posibles amenazas y ataques.
- **Marco legal:** Reales Decretos **3/2010**, **951/2015** y **311/2022**.
- **Cinco dimensiones de la seguridad:**
  - Disponibilidad
  - Autenticidad
  - Integridad
  - Confidencialidad
  - Trazabilidad
- **Tres niveles de seguridad:** Asociados a cada dimensión en función del perjuicio que supondría un incidente (básico, medio, alto).

### Ciclo de funcionamiento del ENS

1. **Preparar y aprobar la política de seguridad** (objetivo, marco regulatorio, actividades, roles, etc.).
2. **Categorización de los sistemas** (identificar niveles de seguridad).
3. **Análisis de riesgos.**
4. **Aprobación de la Declaración de Aplicabilidad.**
5. **Implantación, operación y monitorización.**
6. **Auditoría cada dos años.**
7. **Mejoras de seguridad.**

### Principios básicos del ENS

1. La seguridad como **proceso integral**.
2. Gestión de la seguridad **basada en riesgos** (análisis y gestión continua).
3. Abordar la seguridad desde la **prevención, reacción y recuperación**.
4. Establecer **líneas de defensa** (múltiples capas de seguridad).
5. **Reevaluación periódica.**
6. Seguridad como **función diferenciada** (roles y responsabilidades claramente definidos).

### Otros elementos del ENS

1. **Requisitos mínimos:** medidas de seguridad obligatorias.
2. **Medidas de protección:** acciones concretas para proteger la información.
3. **Mecanismos de conformidad y monitorización:** cómo se verifica el cumplimiento del ENS y se supervisa el funcionamiento de los sistemas.

### Tecnologías recomendadas por el ENS

- Sistemas de detección y prevención de intrusiones (**IDS/IPS**).
- **Cortafuegos** (*firewalls*).
- Sistemas de prevención de exfiltración/fuga de datos (**DLP**).
- Sistemas de gestión de información y eventos de seguridad (**SIEM**).
- **Cifrado** de datos.
- Autenticación multifactor (**MFA**).
- Software **antivirus y antimalware**.
- Sistemas de gestión de identidades y accesos (**IAM**).
- Módulos de seguridad hardware (**HSM**).
- **Seguridad en la nube** (*cloud security*).