# Primitivas examen 2015

1. Dado el siguiente árbol B de orden 3, indicar la configuración del árbol tras la inserción/borrado de cada una de las siguientes claves: `I(10), B(3), B(9), B(11), B(5)`.

### Estado inicial del árbol

```mermaid
graph TD
    A["1 | 5"] --> B["1 | 3"]
    A --> C["5 | 9 | 11"]
```

> **Resolución**

### Reglas del árbol B de orden 3 (M=3) — Convención UJA

- **Máximo de claves por nodo:** \(M=3\) claves.
- **Máximo de hijos por nodo:** 3 hijos.
- **Mínimo de claves por nodo (salvo raíz):** \(\lceil M/2\rceil=2\) claves.
- **División (Split):** cuando un nodo supera las 3 claves, se divide en dos nodos de 2 claves.
- **Subdesbordamiento:** cuando un nodo contiene menos de 2 claves, se intenta realizar un préstamo y, si no es posible, una fusión.
- Los nodos internos contienen claves guía que coinciden con el primer elemento de cada hijo.
- Todas las hojas deben permanecer al mismo nivel.

---

**1. Inserción de 10**

`I(10)` entra en la hoja derecha `[5 | 9 | 11]`, provocando un desbordamiento.

```mermaid
graph TD
    A["1 | 5"] --> B["1 | 3"]
    A --> C["5 | 9 | 10 | 11"]
    style C fill:#ffaaaa,color:#000
```

Dividimos la hoja en `[5 | 9]` y `[10 | 11]`, incorporando 10 como nueva clave guía de la raíz.

```mermaid
graph TD
    A["1 | 5 | 10"] --> B["1 | 3"]
    A --> C["5 | 9"]
    A --> D["10 | 11"]
```

**2. Borrado de 3**

`B(3)` elimina el elemento de la primera hoja `[1 | 3]`, quedando únicamente el 1.

```mermaid
graph TD
    A["1 | 5 | 10"] --> B["1"]
    A --> C["5 | 9"]
    A --> D["10 | 11"]
    style B fill:#ffaaaa,color:#000
```

Como el nodo queda subdesbordado y su hermano derecho tiene el mínimo de claves permitido, no podemos realizar un préstamo.

- Fusionamos las hojas `[1]` y `[5 | 9]`.
- Obtenemos la hoja `[1 | 5 | 9]`.
- Eliminamos la clave guía 5 de la raíz.

```mermaid
graph TD
    A["1 | 10"] --> B["1 | 5 | 9"]
    A --> C["10 | 11"]
```

**3. Borrado de 9**

`B(9)` elimina el elemento de la hoja izquierda `[1 | 5 | 9]`, quedando `[1 | 5]`.

Como mantiene el mínimo de dos claves y su primer elemento no cambia, no es necesario realizar ninguna reestructuración ni actualizar las claves guía.

```mermaid
graph TD
    A["1 | 10"] --> B["1 | 5"]
    A --> C["10 | 11"]
```

**4. Borrado de 11**

`B(11)` elimina el elemento de la hoja derecha `[10 | 11]`, quedando únicamente el 10.

```mermaid
graph TD
    A["1 | 10"] --> B["1 | 5"]
    A --> C["10"]
    style C fill:#ffaaaa,color:#000
```

Como el nodo queda subdesbordado y su hermano izquierdo tiene el mínimo de claves permitido, no podemos realizar un préstamo.

- Fusionamos ambas hojas, obteniendo `[1 | 5 | 10]`.
- La antigua raíz se queda con un único hijo.
- Eliminamos la antigua raíz y convertimos la hoja resultante en la nueva raíz, reduciendo la altura del árbol.

```mermaid
graph TD
    A["1 | 5 | 10"]
```

**5. Borrado de 5**

`B(5)` elimina directamente el elemento de la raíz `[1 | 5 | 10]`, quedando `[1 | 10]`.

No es necesario realizar ninguna reestructuración.

### Estado final del árbol

```mermaid
graph TD
    A["1 | 10"]
```

**2. Implementar las siguientes operaciones de estructuras de datos, incluyendo todo el código necesario (no asumir llamadas a operaciones cuyo código no se detalle aquí).**

**a) La operación void ListaEnlazada<T>::insertarFinal(VDinamico<T>& v) que inserta todos los elementos del vector $v$ al final de una lista simplemente enlazada**

```cpp
template <typename T>
class NodoLista{
    public:
        T dato;
        NodoLista<T>* sig;
        NodoLista<T>* ant;

        NodoLista(T& d, NodoLista<T>* s=0, NodoLista<T>* a=0):
        dato(d),sig(s),ant(a){}
};
template <typename T>
class VDinamico{
    private:
        T* vec;
        int atm;
    public:
        int tamlog(){
            return tam;
        }
        T& operator[](int pos){
            return vec[pos];
    }
};

template <typename T>
class ListaEnlazada{
    private:
        NodoLista<T>* cabecera;
        NodoLista<T>* cola;
    public:
        ListaEnlazada(): cabecera(0), cola(0){}

        T& inicio(){
            return cabecera->dato;
        }

        void insertaFinal(T &dato{
            NodoLista<T>* nuevo=new NodoLista<T>(dato,0,cola);

            if(cabecera==0){
                cabecera=cola=nuevo;
            }else{
                cola->sig=nuevo;
                cola=nuevo;
            }
        }
        void insertaFinal(VDinamico<T>& v){
            for(int i=0;i<v.tamlog();++i){
                NodoLista<T>* nuevo= new NodoLista<T>(v[i],0,cola);

                if(cabecera==0){
                    cabecera=cola=nuevo;
                }else{
                    cola->sig=nuevo;
                    cola=nuevo;
                }
            }
        }
};
```

**b) La operación void MultiABB::insertar(T &dato) en un árbol binario de búsqueda que admite datos repetidos. Para soportar tal funcionalidad la clase nodo tiene la implementación indicada a continuación, que permite guardar todas las datos asociados a la misma clave. A la hora de comparar un dato con los contenidos en el nodo, usar cualquiera de la lista (e. g. el primero del todos)**

```cpp
template<class T>
class Nodo {
public:
    Nodo<T> *izq, *der;
    ListaEnlazada<T> datos;
    Nodo(T &ele): izq(0), der(0), datos()
        { datos.insertarFinal(ele); }
};
```

```text
o->5->5
    /   \
 o->3  o->9->9
          \
         o->10
```
