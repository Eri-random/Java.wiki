# [![My Skills](https://skillicons.dev/icons?i=java)](https://skillicons.dev) Java
bullets points :arrow_forward:
### POO

La Programación Orientada a Objetos (POO) es un paradigma de programación que organiza el código en objetos, que son representaciones de cosas del mundo real o conceptos, combinando datos (atributos) y comportamientos (métodos).

### Paradigmas
 En programación, un paradigma establece un conjunto de principios, conceptos y reglas que guían la forma en que se escribe, diseña y organiza el código.

![image](https://github.com/user-attachments/assets/a49ffe9d-91a2-4627-8c76-7ec687d5eb9c)

### Pilares de la POO
#### 1. Abstracción
Permite enfocarse en los aspectos esenciales de un objeto, ocultando los detalles complejos o innecesarios.

#### 2. Encapsulamiento
Protege los datos internos de un objeto al restringir el acceso directo y permite interactuar con ellos a través de métodos controlados.

#### 3. Herencia
Permite que una clase (hija) herede atributos y métodos de otra clase (padre), promoviendo la reutilización de código.

#### 4. polimorfismo
Permite usar el mismo método o función en objetos diferentes, adaptando su comportamiento según el contexto.
En Java, se logra principalmente a través de:
  1. Polimorfismo en tiempo de compilación (sobrecarga de métodos).
  2. Polimorfismo en tiempo de ejecución (sobrescritura de métodos).

### Principios SOLID
Los principios SOLID son un conjunto de cinco guías para escribir código limpio, mantenible y escalable en programación orientada a objetos.

#### Single Responsibility Principle (SRP)
Cada clase debe tener una única responsabilidad. Esto significa que una clase debe tener un único motivo para cambiar.

#### Open/Closed Principle (OCP)
El código debe estar abierto a la extensión pero cerrado a la modificación.

#### Liskov Substitution Principle
Las clases derivadas deben ser sustituibles por sus clases base sin alterar el comportamiento del programa.

#### Interface Segregation Principle
Las interfaces deben ser específicas para cada cliente, evitando obligar a implementar métodos innecesarios.

#### Dependency Inversion Principle
Las clases deben depender de abstracciones (interfaces) y no de implementaciones concretas.

### Conceptos POO Y Java

#### ¿Qué es una clase?
Una clase es un modelo que define las propiedades (atributos) y comportamientos (métodos) que pueden tener los objetos de ese tipo.

#### Tipos de clases java
* Clases regulares: Este tipo de clases, son las clases estándar que se crean para modelar objetos y comportamientos.
* Clases Enumeradas (Enums): Las clases enumeradas son un tipo especial de clase que representa un conjunto fijo de valores.
* Clases Anidadas o Internas: Las clases anidadas son clases definidas dentro de otras clases. Este tipo de clases pueden ser estáticas o no estáticas.
* Clases Anónimas (Nested/Inner Classes): Las clases anónimas son clases que se crean sin un nombre y se utilizan para implementar interfaces o clases abstractas en el lugar donde se necesitan.
* Clases Funcionales: Las clases funcionales son un concepto relacionado con las lambdas y las expresiones lambda. Este tipo de clases tienen un único método abstracto y se pueden representar como instancias de interfaces funcionales.
* Clases Selladas (Sealed Classes): Estas clases permiten definir un conjunto explícito de subclases permitidas. En otras palabras, puedes especificar cuáles clases pueden extender una clase sellada. Esto proporciona un mayor control y seguridad en la jerarquía de clases.
* Registros (Java Records): Los registros en Java son una adición interesante que simplifica la creación de clases que representan datos inmutables. Se declaran con la palabra reservada record y pueden contener propiedades, métodos de acceso, y otros métodos personalizados.
Los registros también generan automáticamente implementaciones de métodos como equals(), hashCode() y toString(), lo que ahorra tiempo y evita que escribamos código repetitivo.
* Clases Abstractas: Estas clases te permiten definir métodos sin tener que implementarlos al nivel de la clase abstracta, sino más bien delegar esa responsabilidad a alguna clase concreta descendiente.
Dentro de estas clases también puedes crear e implementar métodos, como lo harías con una clase tradicional.

#### ¿Qué es una instancia?
Una instancia es un objeto creado a partir de una clase. Es una representación concreta y específica de la plantilla definida por la clase.

#### ¿Qué es una referencia de un objeto?
Una referencia de un objeto es una variable que almacena la dirección de memoria del objeto creado. Permite acceder a los atributos y métodos del objeto.

#### ¿Qué es un atributo de una clase?
Un atributo es una variable que pertenece a una clase o instancia. Define las características de los objetos de esa clase.

#### Modificadores de acceso
1. public: Accesible desde cualquier lugar.
2. private: Accesible solo dentro de la clase donde se declara.
3. protected: Accesible dentro del mismo paquete y por clases heredadas.
4. default (package-private): Accesible solo dentro del mismo paquete.

#### Métodos y constructores
* Métodos: Definen el comportamiento de un objeto.
* Constructores: Inicializan objetos. Tienen el mismo nombre que la clase y no tienen un tipo de retorno.

#### Control de flujos
1. if-else: Ejecuta bloques de código según una condición.
2. switch: Evalúa una expresión y ejecuta un caso.
3. for: Ejecuta un bloque de código un número específico de veces.
4. while: Ejecuta un bloque de código mientras la condición sea verdadera.
5. do-while: Similar a while, pero asegura al menos una ejecución.

#### Sobrecarga y sobreescritura de métodos:
1. Sobrecarga: Mismo nombre de método, pero diferentes parámetros.
2. Sobrescritura: Modifica el comportamiento de un método heredado.

#### Relaciones (POO)
En Java, composición, asociación y agregación son conceptos que describen relaciones entre clases. Son fundamentales en el diseño orientado a objetos y ayudan a modelar cómo los objetos interactúan entre sí. 

* Asociacion: Se da cuando dos objetos existen independientemente el uno del otro y no implican ninguna propiedad del otro. Una asociación representa la relación entre dos o más clases.Existe una asociación si un objeto de una clase requiere un objeto de otra clase para hacer su trabajo

* Agregación: La agregación es una forma especial de asociación y se conoce como relación débil. Una agregación es una asociación entre las clases A y B, donde cada instancia de la clase A contiene instancias
de la clase B

* Composición: relación fuerte, en la cual los objetos como atributos no tienen sentido fuera del objeto resultante.
También se puede entender la composición como una relación en la que, los objetos, deben dejar de existir cuando lo hace el objeto compuesto.

#### ¿Qué es un tipo primitivo en Java?
Es un tipo de dato básico no derivado de ninguna clase.

#### Tipos primitivos en Java
1. byte
2. short
3. int
4. long
5. float
6. double
7. char
8. boolean

#### Clases wrapper en Java
Clases que envuelven tipos primitivos para tratarlos como objetos. Ejemplo: Integer, Double.

#### Boxing y Autoboxing
1. Boxing: Conversión de un primitivo a su wrapper.
2. Autoboxing: Conversión automática realizada por el compilador.

#### Características de la clase String
* Métodos útiles como substring(), toUpperCase(), etc.
* Sobrescribe equals() y hashCode().

#### Método estático vs no estático
* Estático: Pertenece a la clase, no a la instancia.
* No estático: Pertenece a la instancia.

#### Clase padre de todos los objetos
Object. Métodos sobrescribibles: toString(), equals(), hashCode().

#### Interfaces en Java
* Definen un contrato sin implementación (aunque pueden tener métodos default y static).
* Soportan herencia múltiple.

#### Funciones lambda
* Representan funciones anónimas.
* Requisitos: Interfaces funcionales (con un único método abstracto).

### Exceptions 
![Checked-and-Unchecked-exceptions-in-java](https://github.com/user-attachments/assets/e2bb932c-2bdc-4cfb-9ef8-68d8c4c1af06)

