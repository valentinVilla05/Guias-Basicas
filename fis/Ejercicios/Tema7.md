# Ejercicios Tema 7: Modelado de Objetos

# 1. Biblioteca

## Enunciado

Describir el área de dominio de una biblioteca o sistema de gestión de bibliotecas, mediante un diagrama de clases, donde se incluyan las clases principales y las relaciones que pueden utilizarse durante la fase de análisis entre los clientes, los préstamos y los fondos bibliográficos que constituyen el catálogo de la biblioteca.

Cada elemento físico del catálogo (libro, revista, CD, DVD, etc.) tiene su propia identificación lógica de artículo dentro del catálogo, de manera que dicha identificación lógica reúne información referente al código de barras y si es prestable o sólo para referencia. En ocasiones los códigos de barras pueden ser sustituidos por una etiqueta RFID que es leída con un lector especial de este tipo de códigos.

El catálogo de la biblioteca proporciona acceso a los usuarios y al personal de la biblioteca. Los usuarios pueden buscar por un determinado autor o sobre un tema en particular. El personal, además de poder realizar las tareas de cualquier usuario, también se le permite la gestión del catálogo (altas, bajas y modificaciones).


> Resolución:
![alt text](../imagenes/t7e1.png)

## Resumen del Diagrama de Clases

El modelo se organiza en **3 bloques** que cubren todos los requisitos del enunciado:

| Bloque | Clases principales | ¿Qué hace? |
| :--- | :--- | :--- |
| **1. Catálogo y Fondos** | `Catalogo`, `ArticuloCatalogo`, `ElementoFisico`, `Autor`, `Tema` | Separa la **ficha lógica** (`ArticuloCatalogo`, que sabe si es prestable o solo referencia) del **objeto real** (`Libro`, `Revista`, `CD`, `DVD`). Incluye `Autor` y `Tema` para facilitar las búsquedas. |
| **2. Identificación** | `Identificador`, `CodigoBarras`, `EtiquetaRFID`, `LectorRFID` | Permite identificar cada artículo con un código de barras **o** una etiqueta RFID mediante herencia. El `LectorRFID` *lee* la etiqueta. |
| **3. Usuarios y Préstamos** | `Usuario`, `Personal`, `Prestamo` | `Personal` hereda de `Usuario`: hace las mismas búsquedas **+** gestiona el catálogo (altas, bajas, modificaciones). `Prestamo` une al usuario, el artículo y el empleado. |

### Relaciones clave
* **Herencia (`<|--`):**
  * `Libro`, `Revista`, `CD`, `DVD` **son un** `ElementoFisico`.
  * `CodigoBarras` y `EtiquetaRFID` **son un** `Identificador`.
  * `Personal` **es un** `Usuario` (con permisos extra de gestión).
* **Composición (`*--`):** El `Catalogo` contiene `ArticuloCatalogo`, y cada artículo tiene obligatoriamente un `Identificador`.
* **Dependencia (`-->`):** `LectorRFID` depende de `EtiquetaRFID` para leerla.
* **Asociación (`--`):** Un `Usuario` realiza `Prestamo` sobre un `ArticuloCatalogo`, y el `Personal` los registra.

# 2. Hospital

## Enunciado

Describir mediante un diagrama de clases en UML la estructura de un hospital con el personal y las relaciones con los pacientes. Las características a representar en el diagrama de modelo del dominio son las siguientes:

- El hospital está compuesto por departamentos, donde cada uno de los departamentos tiene asociado un personal.
- El personal puede ser de tres tipos: sanitario, administrativo y técnico.
- El personal sanitario está constituido por médicos y enfermeras. Todos los médicos tienen especialidades.
- El personal administrativo puede ser de recepción, historias clínicas y contabilidad.
- El personal técnico está formado por técnicos y técnicos quirúrgicos.
- En un hospital puede haber dos tipos de personas: los pacientes y el personal. Un paciente debe tener sus datos personales, historial, prescripciones, etc.


> Resolución
![alt text](../imagenes/hosp.png)

## Resumen del Diagrama de Clases

El modelo se organiza en **4 bloques** que reflejan la jerarquía y el funcionamiento del hospital:

| Bloque | Clases principales | ¿Qué hace? |
| :--- | :--- | :--- |
| **1. Estructura** | `Hospital`, `Departamento` | El `Hospital` se compone de uno o varios `Departamento`, y cada uno agrupa a su `Personal`. |
| **2. Personas** | `Persona`, `Paciente`, `Personal` | `Persona` centraliza los datos personales comunes (DNI, nombre, fecha de nacimiento...) y se divide en `Paciente` y `Personal`. |
| **3. Tipos de Personal** | `PersonalSanitario`, `PersonalAdministrativo`, `PersonalTecnico` | Modela en árbol las 3 ramas del personal y sus subtipos: médicos (con `Especialidad`) y enfermeras; recepción, historias clínicas y contabilidad; técnicos y técnicos quirúrgicos. |
| **4. Datos Clínicos** | `HistorialClinico`, `Prescripcion` | Cada `Paciente` tiene su `HistorialClinico`, que recoge las `Prescripcion` emitidas por un `Medico`. |

### Relaciones clave
* **Herencia (`<|--`):**
  * `Paciente` y `Personal` **son una** `Persona`.
  * `Personal` se ramifica en tres niveles: Sanitario (`Medico`, `Enfermera`), Administrativo (`Recepcion`, `HistoriasClinicas`, `Contabilidad`) y Técnico (`Tecnico`, `TecnicoQuirurgico`).
* **Composición (`*--`):** El `Hospital` está compuesto por `Departamento`, el `Paciente` posee un `HistorialClinico` y este contiene las `Prescripcion`.
* **Agregación (`o--`):** Cada `Departamento` tiene asociado su `Personal` (si un departamento cambia o se reestructura, el personal sigue existiendo).
* **Asociación (`--`):** Los `Medico` tienen una o varias `Especialidad` y emiten `Prescripcion`; el `PersonalSanitario` atiende a `Paciente`, y el personal de `HistoriasClinicas` gestiona los historiales.

# 3. Banco
## Enunciado

Se pretende modelizar un diagrama de clases de una entidad bancaria en relación con los tipos de cuentas. Las características a representar en el diagrama del modelo de dominio son las siguientes:

- La cuenta bancaria puede ser con fines comerciales o personales. Desde el punto de vista del banco son dos tipos diferentes de cuentas. Entre los distintos tipos de cuentas bancarias podemos encontrar:
  - La **cuenta de ahorro**: es una cuenta que permite ahorrar dinero. Paga un interés mayor que la cuenta corriente, aunque inferior que los depósitos a plazo.
  - La **cuenta corriente**: es una cuenta bancaria que permite retirar o transferir dinero de la cuenta para realizar diferentes operaciones. Hay dos tipos de cuentas corrientes:
    - La **cuenta corriente básica**, que no paga intereses.
    - La **cuenta corriente con interés**, que requiere un saldo mínimo más alto, pero sí paga intereses.
  - La **cuenta de fondos de inversión**, cuyo interés es muy variable e incluso pueden generarse pérdidas (interés negativo).
  - Los **depósitos a plazo**: son cuentas bancarias que requieren depositar una cantidad de dinero a plazo fijo, penalizándose el interés recibido si se produce un retiro anticipado de fondos.
- También existen otros dos tipos de cuentas que hacen las funciones tanto de cuenta de ahorro como de cuenta personal: la **cuenta infantil** (pensada para el ahorro de los niños) y la **cuenta salud** (pensada para sufragar gastos médicos futuros).

> Resolución
![alt text](../imagenes/banc.png)

El modelo se organiza en **4 bloques** que reflejan la jerarquía de productos del banco:

| Bloque | Clases principales | ¿Qué hace? |
| :--- | :--- | :--- |
| **1. Base y Finalidad** | `Banco`, `CuentaBancaria`, `CuentaComercial`, `CuentaPersonal` | `Banco` gestiona todas las cuentas. `CuentaBancaria` recoge los datos comunes (IBAN, saldo) y se divide según su finalidad en comercial o personal. |
| **2. Cuentas Corrientes** | `CuentaCorriente`, `CuentaCorrienteBasica`, `CuentaCorrienteConInteres` | Permite retirar y transferir dinero. Se especializa en **básica** (sin intereses) y **con interés** (exige saldo mínimo más alto). |
| **3. Ahorro e Inversión** | `CuentaAhorro`, `CuentaFondosInversion`, `DepositoAPlazo` | Agrupa los productos con rentabilidad: ahorro (interés medio), fondos de inversión (interés variable/negativo) y depósitos a plazo (interés fijo con penalización por retiro anticipado). |
| **4. Cuentas Híbridas** | `CuentaInfantil`, `CuentaSalud` | Aplican **herencia múltiple**, ya que combinan las características de `CuentaAhorro` y `CuentaPersonal` al mismo tiempo. |

### Relaciones clave
* **Composición (`*--`):** El `Banco` contiene y gestiona las instancias de `CuentaBancaria`.
* **Herencia simple (`<|--`):**
  * `CuentaComercial` y `CuentaPersonal` **son una** `CuentaBancaria`.
  * `CuentaAhorro`, `CuentaCorriente`, `CuentaFondosInversion` y `DepositoAPlazo` **son una** `CuentaBancaria`.
  * `CuentaCorrienteBasica` y `CuentaCorrienteConInteres` **son una** `CuentaCorriente`.
* **Herencia múltiple (`<|--`):** `CuentaInfantil` y `CuentaSalud` heredan simultáneamente de `CuentaAhorro` y de `CuentaPersonal`.