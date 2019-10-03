**UML:** (Unified modeling language).Standard language for writing software blueprints.
Se considera la notación formal para desarrollo de software.Sirve para entender un problema.

**Para construir buen software:**
Comunicar.
Visualizar y controlar.
Entender.
Manejo de riesgos.

¿Por qué es necesario modelar software?
**Construimos modelos para:**
* Comunicar la estructura y comportamiento deseado del sistema.
* Visualizar y controlar la arquitectura del sistema.
* Entender el sistema que se va a construir.
* Gestionar el riesgo (Software susceptible a caer)

El modelado es una técnica de ingeniería bien aceptada.Se usa en otras ramas.
**Modelo:** Una simplificación de la realidad (abstracción).


**Existen 3 Tipos de modelos:**
* Funcional     
* Objetos
* Dinámico

Cada modelo es acompañado por un set de diagramas.El más común es el de clases.

**Diagrama de clase (vista estática):** Captura la estructura de los objetos.Incluye las estructuras de datos y las operaciones en los datos.No contiene información relacionada al comportamiento dinámico

### Diseño OO
Cuando se habla de la resolución de un problema existen muchos caminos.
¿Qué es un buen diseño?
Depende del evaluador (subjetividad), para ello existen principios generales. Que permitirán la creación de un buen diseño, para luego utilizarlo en POO.

**Modelado Conceptual (Diagrama informal, vista general):**
Entender el dominio (que tan grande o pequeño es mi ámbito de trabajo), y luego crear el modelo, el cual debe permitir conocer todo el contexto del problema.

**Análisis (Historias de usuario, prototipo):**
Historias de Usuario son una manera sencilla de recolectar requerimientos.
**Ejemplos:**
* Como usuario, yo quiero subir fotos que pueda compartir con otros.
* Como administrador, yo quiero aprobar fotos antes de que se puedan publicar
para asegurarme que son apropiadas.

Las historias poseen una estructura general Quien lo quiere, que quiere, para y porque lo quiere.
Prototipo es una solución básica, muestra un trabajo previo, que permite al cliente
detectar inconvenientes y evitar futuros contratiempos o problemas, el cliente debe siempre dar su aprobación.

**Diseño:**
* Identificar Clases (Sustantivos)
* Identificar relaciones entre clases
* Identificar atributos y métodos (adjetivos/verbos)



### Patrones de diseño
**Patrón:** Regularidad discernible en el mundo o en un diseño hecho por el hombre.Solución general re-utilizable a un problema común en diseño de software.Contiene la descripción de la comunicación entre objetos y clases que se
customizan para resolver un problema general en un contexto particular.

Patrón es clasificado según propósito y alcance.
**Propósito:** lo que hace el patrón.
**Alcance:** si el patrón aplica para clases u objetos.

**Creational patterns:**
Encapsula el conocimiento acerca de clases concretas que usa el sistema. Esconde como las instancias de las clases son creadas y puestas juntas.Ayuda a hacer al sistema independiente, patrón para gestionar objetos
Nos permite:
* Encapsular conocimiento del sistema acerca de clases concretas
* Esconder como las instancias son creadas y puestas juntas


# Singleton:
El patrón Singleton se encarga de controlar que únicamente se crea una instancia de una clase en toda la aplicación mediante el uso de un único punto de acceso. 
**Colaboraciones: **
* Los clientes acceden a la instancia de un Singleton exclusivamente a través de la operación Instancia de ésta. 
* Define un método estático que permite que se pueda acceder. 
* Crea su propia instancia. 
**Aplica:** 
* Solo para objetos. 
* Cuando se necesita que solo haya una sola instancia. 


# Abstract Factory:
Proporciona una interfaz para crear familias de objetos relacionados o que dependen entre sí, sin especificar sus clases concretas. 
**Colaboraciones: **
* Se crea una instancia de Concrete Factory no de Abstract Factory. 
**Aplica: **
* Cuando el sistema necesita ser independiente al crear productos. 
* Cuando en un sistema se necesita ser configurado por familias de productos. 
* Cuando las relaciones de familias están diseñadas para trabajar juntas. 
* Cuando se quiere proveer una librería de productos. 


**Patrones Estructurales **
Como las clases y objetos componen estructuras más grandes.Cambia la composición a run-time.Describe formas de crear objetos para realizar nuevas funciones. 

# Facade 
Provee una interfase unificada de las interfases de los sub-sistemas.Define interface de gran nivel para hacerlo más fácil de usar. 
**Colaboraciones: **
* El cliente se comunica con el sub-sistema por medio de mensajes que recibe el Facade. 
* Los clientes no tienen acceso a los sub-sistemas de forma directa. 
**Aplica: **
* Cuando se quiere proveer una interfase simple a un sub-sistema complejo. 
* Cuando se quiere dar una vista sencilla. 
* El Facade desacopla el sub-sistema de los clientes. 
* Cuando se quiere definir un punto de acceso a los sub-sistemas para ocultar la complejidad. 
**Consecuencias: **
* Se oculta a los clientes os componentes del sistema. 
* Promueve bajo acoplamiento entre los clientes y los sub-sistemas. 

# Adapter 
Convierte la interfaz de una clase en otra interfaz que el cliente espera. El adaptador permite a las clases trabajar juntas, lo que de otra manera no podría hacerse debido a sus interfaces incompatibles. 
**Colaboraciones: **
Client llama a las operaciones sobre una instancia Adapter. De hecho, el adaptador llama a las operaciones de Adaptee que llevan a cabo el pedido. 
**Aplica:** 
* Cuando se desea usar una clase existente, y su interfaz no sea igual a la necesitada. 
* Cuando se desea crear una clase reutilizable que coopere con clases no relacionadas. Es decir, que las clases no tienen necesariamente interfaces compatibles. 

**Patrones de Comportamiento **
Asignación de responsabilidades entre objetos. Separa la comunicación de los objetos del resto del sistema. Describe os patrones de comunicación entra clases y objetos.Gestiona la comunicación entre los objetos y las clases. 

# Observer 
Define una dependencia de objetos de una o muchas. Cuando un objeto recibe un cambio, todas las dependencias de ella son notificadas y actualizadas automáticamente. 
**Colaboraciones: **
* Concrete Subject, notifica a los observadores cuando un cambio ha ocurrido. Para actualizar el estado del objeto. 
* Concrete Observer, Se puede pedir la información de un cambio. 
**Aplica: **
* Cuando una abstracción tiene dos aspectos: que depende de otros. 
* Cuando necesita que se notifique un cambio de un objeto a varios. 
* Notificar a otros objetos sin asumir quienes son. 
**Consecuencias: **Desacopla el subject del observador,permite comunicación masiva,un observador no conoce a los demás observadores. 

**¿Por qué se usan los patrones de diseño? **
Porque son buenas prácticas.Son resultado probados a problemas específicos. 


# Patrones de Arquitectura 
Define los componentes del sistema. Esta a un nivel antes que el de diseño. 
**Model View Controller (MVC) **
* MVC es uno de los patrones de arquitectura más común. 
* Divide el sistema en tres partes. 
* Se ha convertido en un estándar para desarrollo web. 
**Controller: **
* Envía comandos al model para actualizar el estatus del modelo. 
* Puede mandar comandos al view para actualizar la representación del model (Abstracción). 
* Contiene la lógica principal de la aplicación y el flujo de la interacción con el usuario. 
**Model: **
* Almacena la información que es obtenida del controller y desplegada por el view. 
* Cuando ocurre un cambio en los datos el controller actualiza al model. 
* Model Tablas de la Base de Datos o cualquier fuente que permita almacenar datos. 
**View: **
* Solicita información del modelo que se usa para generar un outport para presentación al usuario. 
*  Web Application View = HTML file. 







