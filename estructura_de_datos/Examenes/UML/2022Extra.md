# Pregunta 4 (3,5 puntos)

Un portal web llamado **CholloPlan** busca en diferentes webs o agencias de viajes chollos de última hora con un descuento increíble. Si eres usuario de la plataforma, te puede llegar un mensaje invitándote a hacer un viaje. Te informan del destino, el precio, fecha de salida y días y tienes 5 minutos para contestar. Si no se confirma pasa la vez y buscarán a otro usuario.

El UML de la aplicación se describe a continuación.

## Diagrama de clases UML

### AgenciaViajes

| Atributos             |
| --------------------- |
| `- idAgencia: String` |

| Métodos                                                                               |
| ------------------------------------------------------------------------------------- |
| `+ nuevoPlan(destino: String, finicio: Fecha, ndias: Integer, precio: Float): String` |
| `+ planContratado(idPlan: String, u: Usuario)`                                        |

### CholloPlan

| Métodos                                             |
| --------------------------------------------------- |
| `+ buscarPlan()`                                    |
| `+ nuevoPlan(pv: PlanViaje)`                        |
| `+ recibirConfirmacion(idPlan: String, u: Usuario)` |

### Usuario

| Atributos              |
| ---------------------- |
| `- alias: String`      |
| `- destinoFav: String` |
| `- maxPrecio: Float`   |
| `- idPlan: String`     |

| Métodos                                                      |
| ------------------------------------------------------------ |
| `+ recibirOfertaPlan(pv: PlanViaje)`                         |
| `+ confirmarPlan(idPlan: String, fConfirma: Fecha): Boolean` |

### PlanViaje

| Atributos               |
| ----------------------- |
| `- idPlan: String`      |
| `- destino: String`     |
| `- finicio: Fecha`      |
| `- ndias: Integer`      |
| `- precio: Float`       |
| `- fechaMensaje: Fecha` |

### Relaciones UML

```mermaid
classDiagram
    AgenciaViajes --> CholloPlan : linkAgencia
    CholloPlan *-- "*" AgenciaViajes : agencias
    CholloPlan *-- "*" Usuario : registrado
    Usuario --> CholloPlan : linkUser
    AgenciaViajes *-- "*" PlanViaje : planesAgencia
    CholloPlan --> "*" PlanViaje : planesChollo
    Usuario --> "1" PlanViaje : contrata
    PlanViaje ..> Fecha
```

---

## Descripción de las clases

**PlanViaje:** Es la clase que representa una sola oferta específica de viaje, en principio para dos viajeros. Tiene la información básica del viaje incluyendo el destino, el precio, la fecha de salida y el número de días.

Cada vez que la oferta es enviada a un usuario, se actualiza el atributo `fechaMensaje`, con la fecha del sistema.

La oferta es creada por la agencia de viaje con `AgenciaViajes::nuevoPlan()`. El `IdPlan` lo crea la agencia de viajes de manera que los tres primeros caracteres coinciden con el `IdAgencia`. De este modo se puede conocer la identidad de la agencia que propone el viaje.

**AgenciaViajes:** Es cada una de las agencias de viajes suscritas al proyecto. Cuando tiene una oferta de plan de viaje la añade a través de `planesAgencia` y avisa a `CholloPlan` a través de `linkAgencia` que hay una nueva oferta llamando a `CholloPlan::nuevoPlan()`.

Cuando el viaje se ha contratado finalmente con `CholloPlan::recibirConfirmacion()`, entonces `CholloPlan` la avisa llamando a `planContratado()`. Esta función debe eliminar el plan de la relación `planesAgencia`. También pone en contacto al usuario con la agencia, pero el resto de operaciones para terminar de gestionar el viaje no se hace en este diseño.

**Usuario:** Representa a cada usuario cliente del sistema. Éste define su destino favorito y el precio máximo que está dispuesto a pagar. Si el destino está vacío, entonces le puede llegar cualquier destino posible, en caso contrario, sólo le llegan ofertas del destino marcado. Nunca le llegarán ofertas con precio superior al establecido.

Cuando recibe una oferta que coincida con sus requisitos con `recibirOfertaPlan()`, le llega el plan para que lo mire en tan sólo 5 minutos. En este tiempo la oferta actualiza su fecha de mensaje con `PlanViaje::fechaMensaje` y en ese período de tiempo no se le puede dar a otro usuario.

El id del último plan que se ha enviado se guarda en el atributo `idPlan`. Si no responde pasados esos 5 minutos, o lo hace después de ese tiempo, la oferta deja de ser válida y podrá pasar a otro usuario.

Esta función se implementa como un mensaje en pantalla que muestra los atributos del plan de viaje (usar `cout` para simular el mismo efecto).

El usuario no tiene mucho margen para pensar, si confirma finalmente se llama a la función `confirmarPlan()` indicando el id del plan que desea (ya guardado al llegar el mensaje) y la hora a la que responde (la fecha actual del sistema; suponed que la función `getTime(): Fecha` devuelve la hora de sistema en cualquier parte del código).

Si la diferencia entre la fecha del sistema y la guardada en `PlanViaje` es superior a 5 minutos, entonces la función devuelve `false`, si no devuelve `true`, y entonces mediante `linkUser` se llama a `CholloPlan::recibirConfirmaciónViaje()`.

**CholloPlan:** Es la clase que pone en contacto a clientes con los planes de las agencias de viajes. Mediante la función `buscarPlan()`, lo que se hace es recorrer a todos los usuarios de modo circular buscando si encaja alguno de los viajes disponibles y mandando la información.

Esto ocurre en caso que el usuario tenga alguna coincidencia de búsqueda considerando destino y precio con la función `Usuario::recibirOferta()`. Si hay varias opciones válidas para el usuario se manda cualquiera de ellas.

En el momento que se envía una oferta, la fecha se apunta en `PlanViaje::fechaMensaje`. Esa oferta se bloquea durante 5 minutos, por lo que no se deben mandar ofertas si no ha pasado ese tiempo. Si han pasado más de 5 minutos después de esa fecha, entonces se puede volver a mandar la oferta a otro usuario.

La función `nuevoPlan()` es llamada por la agencia que crea una nueva oferta de viaje, y lo que debe hacerse es añadirla también a través de `planesChollo`.

Finalmente, cuando se recibe la confirmación de que un usuario va a realizar un viaje con `Usuario::confirmarPlan()` se llama a `recibirConfirmación()`. Entonces primero se elimina el plan de oferta de la relación `PlanesChollo` y luego se llama a `AgenciaViajes::planContratado()` para que la agencia también lo elimine de su cuenta particular.

**NOTA:** La clase `Fecha` se supone ya implementada y tiene disponibles todos los operadores que se consideren necesarios (p. ej. `operator-` que devuelve segundos, `operator<`, etc.). Se supone también implementada una función `getTime(): Fecha` que devuelve la hora del sistema incluyendo (a=año, m=mes, d=día, h=hora, m=minuto, s=segundo).

---

### Resolución

Antes de comenzar con el código identificamos las relaciones que hay entre las clases:

#### Entre _AgenciaViajes_ y _CholloPlan_:

-> Una asociación "**linkAgencia**" en la que _AgenciaViajes_ tendrá un enlace de _CholloPlan_ para comunicarle los nuevos viajes

-> Una composición "**agencias**" donde _CholloPlan_ tendrá N agencias

#### Entre _CholloPlan_ y _Usuario_:

-> Una asociación "**linkUser**" en la que _Usuario_ tendrá un enlace de _CholloPlan_ para comunicarle la confirmación de una oferta.

-> Una composición "**registrado**" donde _CholloPlan_ contendrá N usuarios registrados

#### Entre _AgenciaViajes_ y _PlanViaje_:

-> Una composición "**planesAgencia**" donde la _AgenciaViajes_ tiene N Planes de _PlanViaje_

#### Entre _PlanViaje_ y _CholloPlan_:

-> Una asociación "**planesChollo**" donde _CholloPlan_ ofrece N planes de _PlanViaje_

#### Entre _PlanViaje_ y _Usuario_:

-> Una asociación "**contrata**" donde un _Usuario_ contrata un ViajePlan

#### Por último, entre _PlanViaje_ y _Fecha_

-> Una dependencia donde _PlanViaje_ utiliza _Fecha_

---

Ahora vamos a definir las estructuras de datos que vamos a usar:

-> **registrado**: Usaremos una `std::list<Usuario>` (una lista circular) ya que el enunciado especifica que debemos recorrer los usuarios de manera circular y no necesitamos realizar búsquedas por clave. Guardaremos objetos ya que _CholloPlan_ es **propietaria** de los usuarios registrados.
Además, como en STL no tenemos listas circulares guardaremos un iterador para posteriormente poder recorrer la lista de manera circular: `std::list<Usuario>::iterator ite`. El iterador permitirá conservar la posición entre sucesivas llamadas a `buscarPlan()`.

-> **agencias**: En el enunciado nos dicen "Los tres primeros caracteres del identificador del plan coinciden con el identificador de la agencia." por lo que tendremos que hacer búsquedas eficientes, para eso usaremos un `std::map<std::string, AgenciaViajes>` en la que usaremos el idAgencia como clave y como valor tendremos objetos de AgenciaViajes ya que CholloPlan es la "propietaria" de las agencias

-> **planesAgencia**: Usaremos un `std::map<std::string, PlanViaje>` para realizar búsquedas eficientes con el idPlan como clave y objetos de PlanViaje como valor ya que AgenciaViajes es la propietaria de los planes y la que se encarga de crearlos o eliminarlos.

-> **planesChollo**: Usaremos un `std::map<std::string, PlanViaje*>` ya que debemos poder hacer búsquedas eficientes, además usaremos punteros ya que los planes pertenecen a las agencias y CholloPlan debe trabajar con las mismas instancias de planes que se crean. Utilizaremos como clave idPlan

-> **linkUser**: guardo en Usuario un puntero a CholloPlan para su comunicación

-> **linkAgencia**: Guardo un puntero de cholloPlan para su comunicación

-> **contrata**: En usuario guardo un puntero de PlanViaje para mantener la comunicación entre el usuario y el plan que ha contratado

### Implementación

#### PlanViaje

```cpp
class PlanViaje{
    private:
        std::string idPlan;
        std::string destino;
        Fecha finicio;
        int nDias = 0;
        float precio = 0.0;
        Fecha fechaMensaje;
    public:
        PlanViaje() = default;
        PlanViaje(std::string idPlan, std::string destino, Fecha finicio, int nDias, float precio) : idPlan(idPlan), destino(destino), finicio(finicio), nDias(nDias), precio(precio) {}

        std::string getIdPlan() const {
            return this->idPlan;
        }

        std::string getDestino() const {
            return this->destino;
        }

        Fecha getFinicio() const {
            return this->finicio;
        }

        int getNDias() const {
            return this->nDias;
        }

        float getPrecio() const {
            return this->precio;
        }

        Fecha getFechaMensaje() const {
            return this->fechaMensaje;
        }

        void setFechaMensaje(Fecha fecha){
            this->fechaMensaje = fecha;
        }
};
```

#### Usuario

```cpp
class Usuario {
    private:
        std::string alias;
        std::string destinoFav;
        float maxPrecio = 0.0;
        std::string idPlan;

        CholloPlan* linkUser = nullptr;
        PlanViaje* contrata = nullptr;
    public:
        Usuario() = default;
        Usuario(std::string alias, std::string destinoFav, float maxPrecio, CholloPlan* linkUser) : alias(alias), destinoFav(destinoFav), maxPrecio(maxPrecio), linkUser(linkUser) {}

        void recibirOfertaPlan(PlanViaje& pv){
            this->idPlan = pv.getIdPlan();
            this->contrata = &pv;

            // std::cout con la informacion
            // ....
        }

        bool Usuario::confirmarPlan(std::string idPlan, Fecha fConfirma) {

        // Comprobamos que exista una oferta y una central vinculada
        if (!contrata || !linkUser) {
            return false;
        }

        // Comprobamos que sea el ultimo plan recibido
        if (this->idPlan != idPlan) {
            return false;
        }

        // Calculamos el tiempo transcurrido en segundos
        int diferencia = fConfirma - contrata->getFechaMensaje();

        // Comprobamos que la confirmacion sea valida
        if (diferencia < 0 || diferencia > 300) {
            return false;
        }

        // Desvinculamos el plan antes de que la agencia lo elimine
        this->contrata = nullptr;

        // Comunicamos la confirmacion a CholloPlan
        linkUser->recibirConfirmacion(idPlan, *this);

        return true;
    }

        // Desvincular una oferta caducada o reasignada
        void quitarOferta() {
            this->contrata = nullptr;
        }

        std::string getAlias() const {
            return this->alias;
        }

        std::string getDestinoFav() const {
            return this->destinoFav;
        }

        float getMaxPrecio() const {
                return this->maxPrecio;
        }

        std::string getIdPlan() const {
            return this->idPlan;
        }

};
```

### AgenciaViajes

```cpp
class AgenciaViajes{
    private:
    std::string idAgencia = "";
    int idGenerador = 1;

    CholloPlan* linkAgencias = nullptr;
    std::map<std::string, PlanViaje> planesAgencia;

    public:
    AgenciaViajes() = default;
    AgenciaViajes(std::string idAgencia, CholloPlan* linkAgencias) : idAgencia(idAgencia), linkAgencias(linkAgencias) {};

    std::string nuevoPlan(std::string destino, Fecha finicio, int nDias, float precio) {
        if(this->idAgencia == ""){
            throw std::runtime_error("No hay agencia asignada");
        }

        std::string idNuevo = this->idAgencia.substr(0, 3) + std::to_string(idGenerador);

        PlanViaje plan(idNuevo, destino, finicio, nDias, precio);
        this->idGenerador++;

        this->planesAgencia.insert({idNuevo, plan});

        if(linkAgencias) linkAgencias->nuevoPlan(planesAgencia.at(idNuevo));

        return idNuevo;
    }

    void planContratado(std::string idPlan, Usuario* usuario){
            planesAgencia.erase(idPlan);
    };
};
```

### CholloPlan

```cpp
class CholloPlan{
    private:
    std::map<std::string, AgenciaViajes> agencias;
    std::map<std::string, PlanViaje*> planesChollo;
    std::list<Usuario> registrado;

    public:

    void buscarPlan(){
        if(registrado.empty()){
            throw std::runtime_error("No hay usuarios");
        }
        std::list<Usuario>::iterator ite = registrado.begin();
        std::map<std::string, PlanViaje*>::iterator itePlanes;

        Fecha ahora = getTime();


        for(; ite != registrado.end(); ++ite){
            for(itePlanes = planesChollo.begin(); itePlanes != planesChollo.end(); ++itePlanes){
                if(ite->getDestinoFav().empty() || itePlanes->second->getDestino() == ite->getDestinoFav()){
                    if(itePlanes->second->getPrecio() <= ite->getMaxPrecio()){
                        if(ahora - itePlanes->second->getFechaMensaje() > 300){

                        // Actualizamos la fecha del mensaje
                        itePlanes->second->setFechaMensaje(ahora);

                        // Enviamos la oferta al usuario
                        ite->recibirOfertaPlan(*itePlanes->second);

                        // Pasamos al siguiente usuario
                        break;
                    }
                    }
                }
            }
        }
        // Movemos el primer elemento de la lista al final
        registrado.splice(registrado.end(), registrado, registrado.begin());

    }

    void nuevoPlan(PlanViaje& pv){
        planesChollo.insert({pv.getIdPlan(), &pv});
    }

    void recibirConfirmacion(std::string idPlan, Usuario u){
        std::string idAgencia = idPlan.substr(0, 3);

        if(planesChollo.find(idPlan) == planesChollo.end()){
            throw std::runtime_error("El plan no existe");
        } planesChollo.erase(idPlan);

        std::map<std::string, AgenciaViajes>::iterator ite = agencias.find(idAgencia);

        if(ite == agencias.end()){
           throw std::runtime_error("La agencia no existe");
        }

        ite->second.planContratado(idPlan, &u);

    }
};
```
