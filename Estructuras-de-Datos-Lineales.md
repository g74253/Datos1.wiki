Un tipo de dato abstracto es un set complejo de objetos con un set de operaciones.

**ADT´s:** son abstracciones matemáticas.

**ADT (Abstract Data Type):**
* Conjunto de objetos con un conjunto de operaciones. 
* Listas, colas, conjuntos, grafos, pilas. 
* Por default tiene operaciones como Agregar, Eliminar, ¿Contiene? ¿Existe? 
* Comúnmente los objetos son de la misma clase. 
* No es un concepto de Orientado a Objetos. 
* El programador decide que operaciones tiene los ADT. 
* La clase que crea el ADT tiene ocultar su implementación. 

**Arreglos:** Tienen un tamaño fijo. Hay varias formas de crear un arreglo. 
int []a; Define el arreglo. 
int a[]; 
int []a = new int [10]; Define el tamaño y el arreglo. 
int []a = {5,4,2,1} Define el tamaño, el arreglo y lo que van a tener las posiciones del arreglo. 
Índice: ayudan a obtener la información en esa posición. 
**Desventajas: **
* Cambiar el tamaño es caro. 
* Los datos son almacenados secuencialmente en memoria. 

**Matrices:** Arreglo bidimensional o Arreglo de arreglos. 
int [] [] nums = new int [5] [4]; Columnas 
Filas 
int x= nums [2] [3]; 
nums [2] [3] = 7; 

**Listas Enlazadas**
* Estructura de datos donde cada elemento (nodo) es un objeto y no necesariamente adyacente en memoria. 
*  Estructura de datos dinámica: Numero de nodos no es fijo. o Las listas pueden crecer o disminuir bajo demanda. 
*  Una aplicación que tiene que gestionar un numero desconocido de objetos necesito usar listas. 
*  Un nodo contiene un campo de datos que es una referencia a otro nodo. Así se conforma la lista. 
*  El ultimo nodo de la lista apunta a nulo. 
*  Un nodo solo puede referenciar a un nodo. 
*  Un nodo puede recibir varias referencias. 


**Lista doblemente enlazada**
* Variación de una lista simple, toma ventaja de recorrer una lista para atrás o para delante, cada nodo tiene dos referencias. 
* Guarda dos referencias y el dato. 
**Desventajas: ** Utiliza una doble referencia, por lo tanto hay mayor complejidad al gestionarlas.Consume más memoria. 


**Lista Circular**
* El último nodo apunta al primero. 
* Permite recorrer la lista completa desde cualquier nodo. 
* Se requiere recorrer toda la lista para eliminar el primer nodo, esto se resuelve teniendo una referencia al último nodo de la lista. 
* Tener una referencia al último nodo hace más fácil referenciar el primero o ultimo nodo de la lista. 



**Stacks(Pilas):** Permite el acceso a solo uno de los elementos: El último que se inserta. Cumple con el principio LIFO (Last Input, First Output), ya que el último elemento que entra es primero que sale. 

**Ejemplos: **

* Procesadores
* Compiladores
* Algunos algoritmos 

Tienen tres operaciones: 
* Pop: Remueve el elemento del tope. 
* Push: Agrega un nuevo elemento en el tope. 
* Peek: Obtiene el elemento del tope de la pila sin eliminarlo. 

The only way to traverse the stack is through push and pop operation.

**Queues (colas):** Cumple el principio FIFO (First Input, First Output), el primero que entra es el primero que sale. 

**Ejemplo:** 
* Colas de impresión
* Input del teclado 

Tiene tres operaciones: 
* Enqueue: Agrega un elemento al final. 
* Dequeue: Remueve un elemento del frente. 
* Peek: Obtiene el primer elemento sin eliminarlo. 

**Nota:** Al hacer dequeue es bueno mover todo el array para mantenerlo junto.Otra forma de hacerlo es usando wrapping techniques. 


**Priority Queue (colas de prioridad):**
Son estructuras de datos lineales más especializadas. Encolar es diferente, ya que no están ordenadas secuencialmente, sino por prioridad. 

