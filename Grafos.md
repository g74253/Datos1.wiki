* Compuestos por: vértices/nodos/puntos, los cuales representan cada una de las entidades; y por aristas/arcos/líneas, que representan la relación entre los vértices.
* Existen dos tipos de Grafos:

|  Grafo no dirigido  |  Grafo dirigido  |
| ------------- | ------------- |
| En la arista se puede ir de A a B y de B a A. | En las aristas se puede ir de A a B o de B a A, pero solo una. |

* Si las aristas tienen peso, se le llama Grafo con peso.
* Vértices adyacentes son los que están unidos por aristas.
* Grado de un vértice:
    * En grafo no dirigido: Grado→ cantidad de aristas donde está involucrado.
    * En grafo dirigido:
        * Grado de input: Cantidad de aristas donde soy el apuntado.
        * Grado de output: Cantidad de aristas donde soy el apuntador.
* Ruta P = (V0, V1, V2, ..., Vx)
    * Conjunto de vértices de V0 hasta Vx, son los que forman parte de la ruta para ir desde V0 a Vx.
    * Si entre V0 y Vx hay nodos distintos a ellos → Ruta Simple.
* Ciclo: inicio y termino en el mismo vértice.
* DAG (Directed Acyclic Graph)
    * Grafo donde no se puede formar un ciclo.
* Grafo conectado: Si hay al menos una ruta, para cualquier par de vértices del grafo, para ir de uno a otro.
* Grafo fuertemente conectado, debe tener dos características:
    1. Grafo conectado.
    2. Grafo dirigido.
* Grafo se puede representar de dos maneras:
    1. Arreglo bidimensional → Matriz de adyacencia.
    2. Representación dinámica →  Lista de adyacencia.

Para escoger depende del tipo de ejercicios y de operaciones.
* Si grafo es denso (muchas aristas) uso matriz de adyacencia, si no lo es, uso la lista de adyacencia.

## Matriz de adyacencia
G = {V, A}
V = {V0, V1, V2, ..., Vx−1}
A = {V , V } de tamaño nxn.
Cada elemento de la matriz puede tomar dos posibles valores:
* 0 = no existe arco.
* 1 = si existe arco.

## Lista de adyacencia
Lista enlazada donde cada elemento representa un nodo del grafo. Cada elemento contiene una lista de relaciones con otros nodos, siendo el elemento vértice, el origen.

## ¿Cómo se recorre un grafo?
Visitar todos los vértices alcanzables iniciando desde un nodo específico.
Sea V los vértices.
Sea W los vértices no visitados, inicialmente solo contiene el nodo inicial.
En cada pasada, se saca un nodo de V, se procesa y por cada adyacente, si no se ha visitado se agrega a W.
El algoritmo se detiene cuando V = {}
* Breadth-First → Utiliza cola para mantener los nodos visitados (FIFO)
* Depth-First → Utiliza pila para mantener los nodos visitados (LIFO)

# Algoritmos para la determinación de la ruta más corta en un grafo
### Dijkstra
* Edsger Wybe Dijkstra (1930-2002)
* Determina la ruta más corta entre un par de vértices.
* Largo de la ruta más corta es la suma de pesos de las aristas entre vértice origen y todos los demás vértices.
* Selecciona la opción más cercana a la mejor en menos tiempo.
* Usa matriz de adyacencia.
* ∞ si no hay manera de llegar.

### Floyd
* Calcula usando programación dinámica, la ruta más corta desde cualquier vértice a cualquier vértice.
* Representa grafo con matriz de adyacencia con pesos.
* Si arco no existe se pone ∞.
* Diagonal de la matriz = 0.
* Nueva matriz D, determina la ruta más corta entre V(i,j) para cada D(i,j).
* Se crean nuevas D desde D(0) hasta D(n), en cada paso se ingresa un nuevo V(i,j) y se actualiza la información con respecto al nuevo V(i,j).

# ALGORITMOS DE GRAFOS
### WARSHALL:
* Calcula el cierre transitivo de una relación
* Cierre transitivo: calcula la matriz de ruta P
* Define una secuencia de Matrices
* En este algoritmo la diagonal de la matriz siempre es 1
* Ejemplo:
    * [Warshall's Algorithm](https://www.doc.ic.ac.uk/~kb/REASONING/Warshall.pdf)

### ÁRBOL DE EXPANSIÓN MÍNIMA
* Un gráfico no dirigido se usa para modelar relaciones simétricas entre vértices de un gráfico
* un árbol es un subconjunto del gráfico que está conectado y no tiene ciclos
    * Sí tiene n vértices, entonces tiene n-1 aristas
    * Existe una única ruta entre cualquier par de vértices de un nodo
* Puede haber varios arboles de expansión, pero no todos son mínimos
* Ejemplo:
    * [Arbol de expansión minima](https://es.slideshare.net/adncstell/53-arbol-de-expansin-minima-algoritmo-de-prim)

#### ¿Como hacer un árbol de expansión mínima?
* ALGORITMO DE KRUSKAL

Primeramente, ordenaremos las aristas del grafo por su peso de menor a mayor. Mediante la
técnica greedy Kruskal intentara unir cada arista siempre y cuando no se forme un ciclo. Como
hemos ordenado las aristas por peso comenzaremos con la arista de menor peso, si los vértices
que contienen dicha arista no están en la misma componente conexa entonces los unimos para
formar una sola componente mediante Union(x , y), para revisar si están o no en la misma
componente conexa usamos la función SameComponent(x , y) al hacer esto estamos evitando que
se creen ciclos y que la arista que une dos vértices siempre sea la mínima posible.

[ÁRBOL DE EXPANSIÓN MÍNIMA: ALGORITMO DE KRUSKAL](https://jariasf.wordpress.com/2012/04/19/arbol-de-expansion-minima-algoritmo-de-kruskal/)

* ALGORITMO DE PRIM

El algoritmo incrementa continuamente el tamaño de un árbol, comenzando por un vértice inicial al
que se le van agregando sucesivamente vértices cuya distancia a los anteriores es mínima. Esto
significa que, en cada paso, las aristas a considerar son aquellas que inciden en vértices que ya
pertenecen al árbol.
El árbol de expansión mínima está completamente construido cuando no quedan más vértices por
agregar.
El algoritmo podría ser informalmente descrito siguiendo los siguientes pasos:
1. Inicializar un árbol con un único vértice, elegido arbitrariamente del grafo.
2. Aumentar el árbol por un lado. Llamamos lado a la unión entre dos vértices: de las posibles
uniones que pueden conectar el árbol a los vértices que no están aún en el árbol, encontrar
el lado de menor distancia y unirlo al árbol.
3. Repetir el paso 2 (hasta que todos los vértices pertenezcan al árbol)

[Algoritmo de Prim](https://es.wikipedia.org/wiki/Algoritmo_de_Prim)