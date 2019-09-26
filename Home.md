Programación Orientada a Objetos.
Objeto: Es una instancia de una clase.
Tienen comportamiento y atributos (valores para ejercer los comportamientos).
Lo que uno ve en la vida real es un objeto y los objetos están compuestos por otros objetos.
Ensamblar Objetos:
•Objetos pequeños se unen para crear objetos más grandes.
Atributo: Características del objeto.
El objeto es:
Métodos:
El objeto puede:
Paradigma: Un modelo o patrón de algo.
Ejemplo: POO
Paradigma funcional: El mundo real está modelado como matemáticas y funciones.
Paradigma imperativo: Instrucciones (pasos, comandos, estructuras).
C, C++, PHP.
Paradigma lógico: Axiomas y reglas.
Prolog.
Paradigma orientado a objetos: Objetos.
Java, C++, C#.

Conceptos importantes para poo:
Abstracción.
Encapsulación: Ocultar info.
Clases: Define el resultado (el comportamiento y atributo del objeto.
Atributo: Variable (tiene valor).
Método: Operaciones que hacen cambios a las variables.
Instancia: Crear un objeto usando molde usado antes.
Herencia: Sistema por jerarquías.
Poliformismo: Tratar diferentes objetos como si fuera el mismo.
Overriding: modifica métodos heredados por el padre.

Herencia: “is a” type of relationship.

Cada familia comparte atributos y comportamientos.
Subclase: hereda de padre y se agrega funcionalidad.
Bajo nivel de profundidad (1 o 2 niveles máx).
Buena forma de reutilizar código.
Poliformismo:
Está relacionado a la herencia.
Permite tratar diferentes objetos como si fueran el mismo.
Overriding: Una subclase que modifica métodos heredados de sus padres.
Paquetes: Forma de localizar clases relacionadas entre sí.
Modularidad: Divide y vencerás.
Pack logic in different modules.
Está agrupacion cambia según el lenguaje.
Ej: En java se llama llama paquete.

Object Oriented Programing
Java: 1997 es un lenguaje y una máquina virtual (JMV).
Es un lenguaje portable: puede correr en diferentes plataformas.
JVM (Java Virtual Machine): Runs on top of the hardware. La JVM es la que permite la
portabilidad del lenguaje. Es un intermediario entre el programa y la máquina.
Byte code: Native code for the JVM.
JDK (Java Development Kit): Versión para el desarrollador.
JRE (Java Runtime Environment): Ambiente de ejecución.
Interfaz: Es completamente abstracta (no se implementa método).
Especifica las acciones.
Clase abstracta: Se implementa método y específica acciones.
No se pueden crear instancias de ellas, solo heredar.
Solo hay una instancia por clase.
A través de interfaces ocurre poliformismo.
IDF: Ambiente de programación.

Java desarrollada por sun microsystems en 1995.

CMD: Configura el path y el classpath.
Para programar sin IDE.
Cada clase tiene un método main:
Public static void main (string [ ] args) {algo que quiera que se ejecute}.

&amp; &amp; and
။ or
! not
&amp; and } para binarios. } bitwise
l or } } operators
Nombre objeto instance of nombre clase
++ incremento } +1
-- decremento }

Concatenar “ “+ “ “
System, out, print In ( )

Tipos de datos:
byte, short, int, double, float, long, char, string,
boolean.
Modificadores de de nivel de acceso:
public, protected, private.
Estructuras de control:
If, else, return
Static (?)

While
do-while
For (estructuras definidas).
Switch (opciones)
For each loop case.

Class diagrams &amp; design patterns.
UML: lenguaje modelado.
Unified modeling language.
Standard language for writing software blueprints.
Para construir buen software:
Comunicar.
Visualizar y controlar.
Entender.
Manejo de riesgos.
El modelado es una técnica de ingeniería bien aceptada. Se usa en otras ramas.
Modelo: Una simplificación de la realidad (abstracción).

3 Tipos de modelos:
Funcional
Objetos
Dinámico

Cada modelo es acompañado por un set de diagramas.
El más común es el de clases.
Diagrama de clase (vista estática):
Captura la estructura del objeto. Incluye todas las data structures and the Operations on the
data.
It doesn&#39;t contains any information related to the dynamic behavior(runtime).

A class is represented as:
class name

atributos
operations

Relaciones entre clases:
asociación ―

dependencia -------
generalización ⟶

realización ----⊳
uso ⇢
&lt;tipos&gt;

Forward engineering:
Reverse engineering:
Programación orientada a objetos:
Historias de usuario: “como usuario puedo… + condición”.
Prototipo: obtener requerimientos, ayuda.
1) Sustantivo en historia de usuario es posiblemente una clave.
2) Identificar asociaciones. Como interactúan entre sí.
3) Identificar atributos y métodos.

Patrones de diseño.
Un patrón es una irregularidad discernible en el mundo.
Soluciones similares para diferentes contextos.
General reusable solution. Un patrón es una buena práctica, solución ya probada.
Patrón es clasificado según propósito y alcance.
Propósito: lo que hace el patrón.
Alcance: si el patrón aplica para clases u objetos.

Purpose
⟶ Creacional Estructural Comportamiento

Scope

Clase

Factory method Adapter Interpreter
Template method

Scope

Objeto

Abstract factory
Builder
Prototype
Singleton

Adapter
Bridge
Composite
Decorator
Facade
Flyweight
Proxy

Chain of responsibility
Command
Iterator
Mediator
Memento
Observer
State
Strategy
Visitor

Creational patterns:
Encapsula el conocimiento acerca de clases concretas que usa el sistema. Esconde como
las instancias de las clases son creadas y puestas juntas.
Singleton: Hace que la clase solo tenga una instancia and provide a global access point to
it. Ensures that no other instance of a class can be created. Provides a way to access the
instance.
No se puede instanciar una clase que tenga constructor privado.
Abstract Factory: Provides an interface for creating families of related objects without
specifying their concrete classes.
Ocultar complejidad de lo que hay debajo.
Concrete factory is a single instance.
Facade: Provide a unified interface to a set of interfaces in a subsystem.

Adapter: Convert the interface of a class into another interface the client expects. Adapter
let´s classes work together that wouldn&#39;t otherwise because of incompatible interfaces.
Apply it when:
You want to use an existing class, and its interface doesn&#39;t match the one you need.
Want to create a reusable class that cooperates with unrelated or unforseen classes.

Patrones de comportamiento.
Observer: Defines one or more dependencies between objects so that when one object
changes state,all its dependencies are notified and updated automatically.

Linear Data Structures
Un tipo de dato abstracto es un set complejo de objetos con un set de operaciones.
ADT´s: son abstracciones matemáticas.
ADT
Está compuesta por colección de datos.
Ej: integer, real, booleans.
Datos abstractos:
List
Queues
Sets
Graphs

Tienen operaciones
asociadas como: add,
remove contains.

Se implementan utilizando
clases.
Haciendo operaciones ADT
solo es llamar métodos de la
clase.
An ADT can be the same as an interface or a class with some characteristics.

Arrays:
They are objects to a very limited extend.
There is no keyword with which all arrays are declared.
They may be considered instances of an understood array class.
How to declare:
int [ ] a;
int a[ ];
int [ ] a = new int [10];
int [ ] b = {5, 4, 2, 1};

Limitations:
- Changing the size is expensive.
- The data are next to each other
sequentially in memory.

Matrix:
Can be thought as a two dimensional array or an array of arrays.

int [ ] [ ] nums = new int [5] [4];
Linked list:
Is a linear data structure where each element (node) is a separate object and not necessarily
adjacent in memory.
- The number of nodes is not fixed.
- Can grow or shrink on demand.
- Has to deal with an unknown number of objects.
A node contains a data field that is a reference to another node.
So each node holds is composed of data and a reference to another node in the list.
The last node points to null.
Double linked list:
Is a variation of the simple list.
- Ease backwards navigation.
- Each node has 2 references to other nodes instead of one.
- The first is a link to the next node and the 2nd to the previous node.
Nodes have an extra link.
Circular list:

Stacks:

Stacks:
Stacks has 3 main operations:
- Pop: removes the element on the top of the stack.
- Push: adds a new element on the top of the stack.
- Peek: gets the element on top without removing it.
The only way to traverse the stack is through push and pop operation.
Queues:
FIFO (first in, first out).
Used the abstract many real life situation.
The as uses queues intensively (keyboards, prinling…)
Supports 3 main operations:
- Enqueue: add an element to the rear of the queue.
- Dequeue: remove an element front the front.
- Reek: get the element in front without removing it.
Can be implemented using an array or a list. (It&#39;s better if u used a list).

Priority Queue:
- Enqueuing an item is different. Items are ordered by a key.
- An item with the longest key is always at the front. Items are inserted in the proper position
to maintain order.

Algoritmo:
Set de pasos finitos de instrucciones con el fin de solucionar un problema.
Características:
- Finito: Termina después de un número de pasos.
- Definitivo: Cada paso está bien definido.
- Entrada bien definida.
- Tiene salida.
- Efectivo: Lleva a cabo su propósito.
- Determinístico: Los resultados se definen por su entrada y el resultado está mediante los
pasos.
Analisis de algoritmo: Método para estimar la resource consumption of an algorithm.
Ver cuál algoritmo es mejor para la resolución de un problema específico.
Factores que afectan el tiempo de ejecución:
- Computer system
- Compiler
- Programming language
- OS
- Developer
- Size of input
- Applications running background

Para comparar quien es mejor:
- Time (cpu)
- Space (disk/memory)
- Network bandwidth
- Disk Spaces
- Peripheral devices
- Any resource in the computer

Sort Algorithms:
It&#39;s important to facilitate searching.
There are many sorting algorithms.

The main goal it’s to come up with a more efficient one.
Como saber cuál es más eficiente en comparación:
- Pick the central operation for sorting algorithms: the operations that compares 2 values.
- Relate the efficiency of each algorithm to the