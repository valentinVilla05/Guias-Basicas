# Tema 6: Modelado de la Dinámica

# 1. Vender Billetes (Tranvía de Jaén)

## Requisitos generales

Para los siete primeros ejercicios se pide:
- Identificar los objetos que intervienen en las interacciones.
- Diseñar los diagramas de secuencia o diagramas generales de interacción (según se pida en cada ejercicio) necesarios para representar las interacciones, utilizando al menos una ocurrencia de interacción tipo `ref` en la solución.

## Enunciado

Diseñar el diagrama de secuencia correspondiente para el caso de uso **Vender Billetes**. El tranvía de Jaén instala máquinas expendedoras de billetes en sus paradas.

- El viajero selecciona el tipo de billete (sencillo, ida y vuelta o bono de 10 viajes). La máquina consulta el precio en la tabla de tarifas y se lo muestra.
- El viajero puede pagar en efectivo o con tarjeta bancaria:
  - **Efectivo:** introduce monedas o billetes hasta cubrir el importe. Si ha introducido más, la máquina devuelve el cambio.
  - **Tarjeta:** la introduce y teclea el PIN, que la máquina envía a validar, junto con el importe, a la pasarela del banco. Dispone de hasta tres intentos mientras el PIN no sea validado. Una vez resuelto el pago, la máquina devuelve la tarjeta.
- Si el pago no se completa (por ejemplo, el banco no lo autoriza tras los tres intentos), la máquina cancela la venta y finaliza.
- Si el pago se completa, la máquina imprime y entrega el billete y, a la vez, registra la venta (tipo de billete e importe).
- Finalmente, si el viajero lo solicita, la máquina imprime un recibo.


> Resolución

## Objetos que intervienen en la interacción

| Objeto / Participante | Tipo | Rol en el sistema |
| :--- | :--- | :--- |
| **Viajero** | Actor | Usuario que compra el billete, paga y recoge el billete/recibo. |
| **MaquinaExpendedora** | Boundary / Control | Interfaz principal que guía el proceso de compra, coordina el pago, entrega el billete y emite el recibo. |
| **TablaTarifas** | Entity | Almacena y proporciona el precio según el tipo de billete seleccionado. |
| **PasarelaBanco** | Actor externo / Sistema | Valida el PIN y autoriza el cobro cuando el pago se realiza con tarjeta. |
| **RegistroVentas** | Entity | Guarda el historial de la venta completada (tipo de billete e importe). |

## Diagrama de Secuencia principal

![alt text](../imagenes/sect6.png)

## Diagrama de Secuencia Referenciado (`GestionarPago`)

![alt text](../imagenes/refe.png)

## Resumen de los Diagramas de Secuencia

| Diagrama | ¿Qué representa? | Fragmentos clave |
| :--- | :--- | :--- |
| **`VenderBilletes`** (Principal) | El flujo completo de compra: selección del billete, consulta en `TablaTarifas`, cobro, entrega y registro. | **`ref`** (delega el pago), **`alt`** (cancela o completa según el pago), **`par`** (imprime billete y registra venta a la vez) y **`opt`** (recibo opcional). |
| **`GestionarPago`** (Referenciado) | La lógica detallada de cobro, reutilizable desde el diagrama principal. Devuelve `pagoCompletado`. | **`alt`** (efectivo vs. tarjeta), **`loop`** (dinero hasta cubrir importe / máximo 3 intentos de PIN) y **`opt`** (devolver cambio si sobra). |

---
# 2. Hipódromo (Asistencia y Apuestas)

## Enunciado

Un hipódromo ofrece a sus clientes la posibilidad de asistir a las carreras y realizar apuestas (diagrama de secuencia):

- Las carreras pueden ser de trote o de obstáculos.
- Para poder realizar apuestas es necesario asistir a las carreras.
- El precio de la entrada varía según sea el tipo de asiento elegido (tribuna, preferente o fondo).
- Las apuestas ganadoras pueden cobrarse a la finalización de las carreras.

> Resolución

## Objetos que intervienen en la interacción

| Objeto / Participante | Tipo | Rol en el sistema |
| :--- | :--- | :--- |
| **Cliente** | Actor | Compra la entrada, elige asiento, asiste a la carrera, realiza apuestas y cobra premios si gana. |
| **SistemaHipodromo** | Boundary / Control | Coordina la venta de entradas, el acceso a las carreras y la gestión general del evento. |
| **TablaPrecios** | Entity | Devuelve el precio de la entrada según el tipo de asiento (tribuna, preferente o fondo). |
| **Carrera** | Entity | Representa el evento en sí (de trote o de obstáculos), su desarrollo y su resultado final. |
| **SistemaApuestas** | Control / Entity | Registra las apuestas realizadas por el cliente, comprueba los ganadores y gestiona el pago de premios. |

## Diagrama de secuencia principal

![alt text](../imagenes/caballos.png)

## Diagrama de Secuencia Referenciado (`GestionarApuesta`)

![alt text](../imagenes/ref2.png)

## Resumen de los Diagramas de Secuencia

| Diagrama | ¿Qué representa? | Fragmentos clave |
| :--- | :--- | :--- |
| **`AsistirYApuestaHipodromo`** (Principal) | El flujo completo: compra de entrada según asiento en `TablaPrecios`, acceso a la `Carrera`, apuestas opcionales y cobro del premio al finalizar. | **`alt`** (carrera de trote vs. obstáculos), **`opt`** (apostar y cobrar premio si gana) y **`ref`** (delega el detalle de la apuesta). |
| **`GestionarApuesta`** (Referenciado) | La realización de la apuesta, asegurando que se produce únicamente una vez el cliente ha accedido a la carrera. | Secuencia directa de verificación con `Carrera`, pago y emisión del resguardo. |

# 3. Club Ecuestre

## Enunciado

Un club ecuestre pone a disposición de sus clientes la posibilidad de participar en paseos por el campo guiados por un animador. Además, los socios también tienen la posibilidad de utilizar los establos para guardar sus caballos (cuidados por un palafrenero) y participar en cursos de equitación impartidos por un monitor titulado. Cada actividad tiene un precio concertado, y en el caso de los paseos, si el cliente es socio entonces recibe un descuento adicional sobre el precio del paseo. El cliente no socio tiene siempre la posibilidad de hacerse socio mediante el pago de la cuota correspondiente (diagrama de secuencia).

---

> Resolución

## Objetos que intervienen en la interacción

| Objeto / Participante | Tipo | Rol en el sistema |
| :--- | :--- | :--- |
| **Cliente** | Actor | Usuario (socio o no socio) que solicita actividades, paga cuotas o servicios y participa en ellas. |
| **SistemaClub** | Boundary / Control | Gestiona las altas de socios, comprueba la condición de socio, calcula precios/descuentos y coordina los servicios. |
| **TablaPrecios** | Entity | Proporciona el precio concertado de cada actividad, el descuento de socio y la cuota de alta. |
| **Animador** | Actor / Recurso | Guía a los clientes en los paseos por el campo. |
| **Palafrenero** | Actor / Recurso | Cuida los caballos que los socios guardan en los establos. |
| **MonitorTitulado** | Actor / Recurso | Imparte los cursos de equitación exclusivos para socios. |

## Diagrama de Secuencia Principal (`GestionarClubEcuestre`)
![alt text](../imagenes/otro.png)

## Diagrama de Secuencia Referenciado (`HacerseSocio`)
![alt text](../imagenes/otro2.png)

## Resumen de los Diagramas de Secuencia

| Diagrama | ¿Qué representa? | Fragmentos clave |
| :--- | :--- | :--- |
| **`GestionarClubEcuestre`** (Principal) | El flujo completo de solicitud de actividades, cálculo de precios y asignación de personal (`Animador`, `Palafrenero`, `MonitorTitulado`). | **`opt`** (permite hacerse socio), **`ref`** (delega el alta) y **`alt`** anidados (diferencia entre paseo, establo y curso, y si el cliente es socio o no para aplicar descuentos o restringir el acceso). |
| **`HacerseSocio`** (Referenciado) | El proceso de alta de un cliente no socio mediante el pago de la cuota correspondiente. | Consulta de cuota en `TablaPrecios`, pago, registro y emisión del carnet de socio. |