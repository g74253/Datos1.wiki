# Características Generales
* Estructura de almacenamiento de datos.
* Combina ventajas de arreglos y listas:
    * Búsquedas rápidas (ventaja de arreglos).
    * Inserción y eliminación rápida (ventaja de listas).
* Formado por nodos y aristas.
* Son entidades matemáticas → tienen un conjunto de operaciones asociadas a un
conjunto de datos.
* Tipos de Árboles:
    * Árbol Binario
    * Árbol Heap
    * AVC
    * Splay
    * B, B+, B*
    * Árboles de Expresión
    * Árboles N-ario
* Elementos que se deben identificar en un árbol:
![image](https://user-images.githubusercontent.com/38565604/68776621-060f9680-05f6-11ea-9403-9cc2a9d643d7.png)
* Aplicaciones:
    * Sistemas de archivos
    * Organizar datos para hacer búsquedas
    * Bases de datos
    * Algoritmos de compresión
    * Compiladores
* Terminología:
    * Path (ruta):
      Secuencia de nodos.
      Una característica de este término en árboles es que hay una ruta única de un nodo a otro.
    * Raíz (root):
      El nodo principal.
      No tiene un nodo padre.
      Un árbol tiene solamente una raíz.
    * Edge (arista):
      Conexión entre nodos.
    * Padre:
      Nodo que tiene nodos hijos.
    * Hijo:
      Nodo hijo.
      Un nodo solo puede tener un padre.
    * Hoja:
      Nodo que no tiene hijos.
    * Sub-árbol:
      Tiene los nodos descendientes. (Padre, hijos, nietos,...)
    * Hermanos:
      Nodos con el mismo padre.
    * Largo:
      Cantidad de aristas de la ruta entre nodos.
      Largo 0 →no tiene aristas, largo de un único nodo.
    * Profundidad:
      Largo de la ruta única entre la raíz y cualquier nodo.
      La raíz es el único nodo que tiene profundidad 0.
    * Altura:
      Largo de la ruta más larga que va del nodo que se está analizando a la hoja.
    * Visitado:
      Cuando el programa llega al nodo y ejecuta una operación o acción sobre la información de ese nodo.
    * Recorrer árbol:
      Visitar todos los nodos del árbol.

# ÁRBOL BINARIO
* Cada nodo tiene máximo dos hijos
* Árbol binario de búsqueda:
    * Hijo derecho > root o padre
    * Hijo izquierdo < root o padre

![image](https://user-images.githubusercontent.com/38565604/68777364-27bd4d80-05f7-11ea-82c3-4b0dce8096a1.png)
* Se puede implementar con memoria dinámica (listas) o con arreglos.
* Insert operation: si encuentra puede que no haga nada o actualiza el que ya existe.
* Delete:
    * Tres casos:
        * Nodo es una hoja.
        * Nodo tiene un hijo.
        * Nodo tiene dos hijos:
            * Reemplazar con el mayor del sub-árbol izquierdo.
            * Reemplazar con el menor del sub-árbol derecho.

# ÁRBOLES AVL
Adelson-Velskii and Landis.
* Árbol binario de búsqueda con condición de balanceo.
* Mantener la profundidad de un árbol es O(logN).
* La altura izquierda y derecha pueden diferir solamente en 1, pero pueden ser iguales.
* En un árbol AVL la altura es el nivel máximo de un árbol + 1.
* Un árbol nulo tiene una altura de 0.
* Cada nodo tiene un factor de balanceo (altura de sub-árbol derecho  -  altura del sub-árbol izquierdo (Puede ser -1, 0 , 1) ).

# ÁRBOL SPLAY
* Principio de localidad: Nodo accesado lo voy a seguir necesitando en el futuro.
* Aplicaciones: Memoria cache.
* Propósito reducir tiempo de acceso
* No hay balanceo.
* Rotación simple (Zig)
    * X es hijo izquierdo o derecho de la raíz Y.
        * X es hijo derecho-> Rotación simple izquierda.
        * X es hijo izquierdo-> Rotación simple derecha.
* Rotación Zig-Zag
    * X hijo izquierdo de Y, Y hijo derecho de Z:
        * Rotación simple derecha (x/y)
        * Rotación simple izquierda (x/z)
    * X hijo derecho de Y, Y hijo izquierdo de Z:
        * Rotación simple izquierda (x/y)
        * Rotación simple derecha (x/z)

* Rotación Zig-Zig
    * X es hijo izquierdo de Y, Y es hijo izquierdo de Z:
        * Rotación doble derecha.
    * X es hijo derecho de Y, Y es hijo derecho de Z:
        * Rotación doble izquierda.
* Insert
    * El nuevo elemento insertado se convierte en la raíz del árbol.
* Find
    * Si encuentra al nodo, este queda como raíz.
    * Si no lo encuentra, el ultimo nodo accesado se convertirá en raíz.
* Find Min and Find Max
    * Realiza el proceso para escalar el nodo encontrado a la raíz después de haberlo encontrado.
* Delete Min
    * Realiza un Find Min. Trae el mínimo de la raíz.
    * Establece el hijo derecho como nueva raíz.
* Delete Max
    * Ejecuta un Find Max.
    * Establece el hijo izquierdo como nueva raíz.
* Remove
    * Accede al nodo que se quiere eliminar y lo trae a la raíz.
    * Elimino la raíz, dejando dos subárboles.
    * Aplico un Fin Max en el izquierdo y lo paso como raíz.

# ÁRBOL HEAP
* Implementar colas de prioridad.
* Parte de la memoria de un .exe
* Completo (Después del nodo vacío no puede haber otro nodo)
* Implementado como un arreglo (Almacenado en un arreglo)
* Satisface la condición de heap (Cada nodo padre es mayor que todos sus hijos)
* Padre de cualquier nodo
    * (K-1) /2
    * K como la posición del nodo
* Hijo izquierdo de cualquier nodo
    * (k*2) +1

* Hijo derecho de cualquier nodo
    * (k*2) +2
* En la raíz tiene que estar el valor con mayor prioridad
* Remover
    * Remover la raíz
    * Mover el ultimo nodo hacia la raíz
    * Intercambiar el ultimo nodo con el de mayor prioridad
    * El intercambio es contra el hijo más grande
* Inserción
    * Se inserta el nodo al final del árbol
    * Se realiza el intercambio con el nodo que sea menor.

# ÁRBOL N-ARIO

* Cada nodo puede tener n número de hijos.
* ¿Como accedo a los hijos?
    * No es fácil porque no se sabe cuántos hijos hay.
    * Proveer acceso al hijo más a la izquierda y a partir de ese nodo proveer acceso al siguiente hacia a la derecha. Como recorrer una lista.

# ARBOLES B
* Estructura de datos que permite acceder a los datos lo más rápido posible.
* Perfectamente balanceados.
* Nodo = paginas.
* El propósito es reducir profundidad del árbol.
* Todas las hojas están en el mismo nivel
* Todas las paginas internas, excepto la raíz, tienen un máximo de m ramificaciones (no vacías) y un mínimo de m/2 ramificaciones
* La cantidad de llaves en cada página interna es uno menos la cantidad de ramificaciones.
* Raíz tiene un máximo de m ramificaciones, pero puede tener menos de 2 ramificaciones.