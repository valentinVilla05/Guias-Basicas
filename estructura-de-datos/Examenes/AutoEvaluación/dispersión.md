# Test Tablas Hash (Dispersión)

### 1. Las posiciones vacías y disponibles (contuvieron un dato en el pasado pero fue borrado) se manejan de igual forma a la hora de insertar un dato en una tabla de dispersión cerrada.

**Verdadero**

> **Explicación**: Durante la inserción, ambas marcas indican un hueco libre. El dato a insertar se colocará en la primera posición vacía o disponible que se encuentre mientras se recorre la secuencia de exploración de su clave (a diferencia de la búsqueda, donde una posición disponible obliga a seguir buscando y una vacía detiene el proceso).

---

### 2. La técnica de dispersión doble permite evitar agrupamientos primarios pero no secundarios.

**Falso**

> **Explicación**: La dispersión doble utiliza una segunda función hash para calcular el salto de exploración en caso de colisión. Al depender el desplazamiento de la propia clave, se eliminan tanto los agrupamientos primarios como los secundarios.

---

### 3. Si la tabla A tiene un lambda $\lambda = 0.5$ y en la tabla B, $\lambda = 0.75$, entonces la tabla B está porcentualmente más llena que la A.

**Verdadero**

> **Explicación**: El factor de carga ($\lambda = \frac{n}{M}$) representa exactamente la proporción de ocupación de la tabla. Un $\lambda = 0.75$ implica un 75% de ocupación frente al 50% de la tabla A.

---

### 4. Si la tabla A tiene un lambda $\lambda = 0.5$ y en la tabla B, $\lambda = 0.75$, entonces la tabla B tiene más datos que la A.

**Falso**

> **Explicación**: El factor de carga indica una proporción relativa al tamaño de la tabla, no el número absoluto de elementos. Si la tabla A tiene capacidad para 1000 elementos (500 datos) y la B para 100 (75 datos), la tabla A tiene más datos a pesar de tener menor $\lambda$.

---

### 5. El djb2 diferencia las posiciones de las letras de CASA y SACA mediante desplazamientos a nivel de bits con la cadena entrante.

**Verdadero**

> **Explicación**: El algoritmo djb2 actualiza el valor hash iterando carácter a carácter mediante la operación `hash = ((hash << 5) + hash) + c` (equivalente a `hash * 33 + c`). Gracias al desplazamiento de bits y la acumulación secuencial, el orden de los caracteres altera el resultado final, evitando colisiones triviales entre anagramas.

---

### 6. Una tabla de dispersión cerrada construida correctamente permite localizar un dato por su clave de manera más eficiente que un árbol AVL.

**Verdadero**

> **Explicación**: Una tabla hash bien dimensionada (con un factor de carga adecuado y una buena función de dispersión) ofrece un tiempo de búsqueda promedio de $O(1)$, superando el coste logarítmico $O(\log n)$ garantizado por un árbol AVL.

---

### 7. Es posible que sea necesario seguir el proceso de búsqueda en una tabla hash con dispersión cerrada y cubetas de tamaño 5 cuando se llega a una cubeta con 3 datos.

**Verdadero**

> **Explicación**: Si la cubeta tuvo sus 5 huecos ocupados en el pasado (provocando que elementos posteriores tuvieran que reubicarse en otras cubetas) y posteriormente se borraron 2 elementos, la cubeta quedará con 3 datos pero con marcas de borrado (posiciones disponibles), lo que obliga a continuar la exploración.

---

### 8. Una tabla de dispersión cerrada con cubetas disminuye el riesgo de colisiones, pero aun así necesita una estrategia de resolución de colisiones.

**Verdadero**

> **Explicación**: Al permitir almacenar múltiples elementos en una misma posición (cubeta), se absorben varias colisiones iniciales sin reubicar datos; sin embargo, si la cubeta se llena (desbordamiento), sigue siendo imprescindible aplicar una estrategia de exploración para reubicar los elementos excedentes.

---

### 9. Toda función de dispersión debe acabar con `% tamaTabla`.

**Verdadero**

> **Explicación**: Es necesario aplicar la operación módulo con el tamaño de la tabla al final del cálculo para garantizar que el índice resultante se mapee siempre dentro del rango de posiciones válidas $[0, \text{tamaTabla} - 1]$.

---

### 10. El djb2 no es una función de dispersión de cadenas.

**Falso**

> **Explicación**: djb2 (creada por Daniel J. Bernstein) es precisamente una de las funciones hash más conocidas y utilizadas para cadenas de caracteres (`string`).

---

### 11. En STL la dispersión abierta se define como un `list< list <Entrada <T> > >`.

**Falso**

> **Explicación**: La tabla principal necesita acceso directo e indexado en tiempo constante $O(1)$ a cada cubeta, por lo que no puede ser una lista enlazada (que tiene acceso $O(n)$). En C++/STL se implementa habitualmente como un `vector< list< Entrada<T> > >`.

---

### 12. Para evitar tanto agrupamientos primarios como secundarios es preferible utilizar dispersión cuadrática que dispersión doble.

**Falso**

> **Explicación**: Es justo al contrario. La dispersión cuadrática elimina los agrupamientos primarios, pero sigue sufriendo agrupamientos secundarios (claves que colisionan en la misma posición inicial siguen exactamente la misma secuencia de saltos cuadráticos). La dispersión doble elimina ambos.

---

### 13. En dispersión abierta se sabe que la función de dispersión es buena conociendo el tamaño de las listas de entradas.

**Verdadero**

> **Explicación**: Una buena función de dispersión distribuye las claves de forma uniforme a lo largo de toda la tabla, lo que se traduce en que todas las listas de colisiones (cubetas) tendrán una longitud similar y cercana al factor de carga $\lambda$.

---

### 14. Los agrupamientos secundarios se producen cuando claves que son dispersadas a posiciones diferentes siguen la misma secuencia de búsqueda para localizar una posición disponible.

**Falso**

> **Explicación**: En el agrupamiento secundario, son claves diferentes que **colisionan en la misma posición inicial** las que compiten por los mismos huecos al seguir una secuencia de exploración idéntica (como ocurre en la exploración cuadrática).

---