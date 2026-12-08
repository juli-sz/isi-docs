---
aliases: ["dis/patrones de diseño"]
materia: DIS
tags: ["dis"]
---

## Creacionales

- Buscar ordenar la instanciación de los objetos
- Abstraen el proceso de instanciación
- Los de clase utilizan herencia para variar la clase que se instancia
- Los de objeto delegan la creación de instancias a otro objeto

### Factory Method

- Se tiene una clase abstracta o interfaz  de creador, en donde el método devuelve (y crea) cierta clase abstracta. luego se implementa la interfaz o se hereda la clase abstracta del método virtual creador, para definir un creador concreto que devuelva una clase concreta hija de la clase abstracte devuelta en el creador abstracta

### Abstract Factory

- se define una **fábrica abstracta** (una **interfaz** o **clase abstracta**) que declara **varios métodos creadores**, uno por cada tipo de producto que forma parte de una **familia de productos relacionados**.
- Cada método creador devuelve un **tipo abstracto de producto** (como una interfaz o clase base).
- Luego, se crean **fábricas concretas** que implementan (o heredan) la fábrica abstracta. Estas fábricas concretas definen **cómo crear variantes específicas de cada producto**, de manera que todos los productos generados por una misma fábrica concreta sean **compatibles entre sí**.

### Builder

- permite construir objetos complejos paso a paso, separando su construcción de su representación. Para ello, define una clase llamada **Builder**, que encapsula la **lógica de construcción de cada parte** del producto (por ejemplo, CPU, RAM, GPU, etc.), mediante métodos específicos.
- Opcionalmente, puede incluirse una clase **Director**, cuya función es **orquestar el proceso de construcción**, es decir, determinar **qué métodos del Builder llamar y en qué orden**, delegando en el Builder la lógica concreta de cómo construir cada parte. El producto final se obtiene como resultado del proceso coordinado por el Director
- Las **variaciones del producto** (por ejemplo, una computadora gamer vs una de oficina) se pueden manejar de tres formas:
	1. Pasando parámetros a los métodos del builder
	2. Usando diferentes calses de builder concretos (uno para cada variante del producto)
	3. Configurando el builder antes de invocar el director (o sea antes de que el director lo llame)

### Prototype

- Permite crear nuevos objetos **clonando instancias existentes**, en lugar de instanciarlos directamente con `new`. Para ello, se define una **interfaz o clase base con un método `clone()`**, que cada clase concreta implementa para **copiar su propio estado**.
- Este patrón es útil cuando la **creación de objetos es costosa o compleja**, ya que evita repetir cálculos, configuraciones o inicializaciones pesadas. Además, **desacopla al cliente de las clases concretas**, permitiendo una mayor flexibilidad y reutilización.
- Aunque el clon producido puede no coincidir exactamente con lo que se necesita, es común **modificarlo después de copiarlo**, usar **prototipos múltiples** o incluso **combinarlo con otros patrones como Builder** para personalizar el resultado.

  > [!todo] Consideración
  > Falta Singleton, el quinto patrón creacional de GoF.

## Estructurales

- Se ocupan  de cómo se combinan llas clases y los objetos para formar estructura más grandes.
- Los de clase utilizan herencia para componer interfaces o implmenetaciones
- Los de objeto describen formas de componer objetos para obtener nuevas funcionalidades

### Adapter

- **De objetos**
	- Básicamente es un converter
	- También ayudan a objetos con distintas interfaces a colaborar
	- En su variante más común, el **Adapter de objetos**, se crea una clase que actúa como intermediario entre el cliente y el objeto adaptado, **delegando llamadas** y transformando interfaces.
	- En la práctica, funciona como un **"converter" de interfaces**: recibe datos o solicitudes en un formato no compatible, **aplica una lógica de transformación interna**, y entrega la salida en el formato esperado por el cliente, **sin modificar las clases originales**
- **De clases**
	- Menos común
	- Solo es válido en lenguajes que soportan herencia múltiple (como C++)
	- La clase *adapter* hereda de
		1. la clase que el cliente espera (interfaz objetivo)
		2. La clase existente que se queire adaptar (clase incompatible)
	- El adapter puede usar directamente los métodos del Adaptee gracias a la herencia, y exponerlos con la interfaz que el cliente necesita
	- Tiene acoplamiento fuerte

### Bridge

- Transforma un atributo "rígido" en uno dinámico.
- En vez de darle un tipo estático al atributo, se dice que el atributo es de un tipo interfaz o clase abstracta, y se le da la implementación en la instanciación del objeto
- es un patrón estructural que tiene como objetivo **desacoplar una abstracción de su implementación**, de modo que ambas puedan evolucionar de forma **independiente**.
- Esto se logra reemplazando una dependencia fija (una clase concreta) por una **abstracción (interfaz o clase base)**, permitiendo que la implementación se **inyecte externamente**, y así variar o intercambiar en **tiempo de ejecución**.
- El atributo principal del patrón no es un tipo primitivo (como `int` o `string`), sino una **clase o interfaz**, porque el propósito del patrón es **gestionar relaciones entre clases**, no valores simples
- Es muy similar en estructura al patrón ==**Strategy**==, ya que ambos usan **composición e interfaces**, pero:
	- **Bridge** se aplica cuando hay **dos o mas dimensiones de variación** (por ejemplo, tipos de formas y tipos de renderizado).
	- **Strategy** se aplica para intercambiar **algoritmos o comportamientos concretos**.

### Decorator

- El **patrón Decorator** es un patrón estructural que permite **agregar funcionalidad adicional a un objeto de forma dinámica**, envolviéndolo con un objeto que **implementa la misma interfaz**.
- Este objeto decorador **extiende el comportamiento** del original sin modificar su código.
- ==El Decorator enriquece, el proxy regula==
- **Extender comportamiento** sin usar herencia.
- **Agregar funcionalidades adicionales** como logging, compresión, validación, etc.
- **Mantener el principio de abierto/cerrado** (OCP – Open/Closed Principle): podés extender el comportamiento sin modificar clases existentes.

### Composite

### Facade

### Flyweight

- El **patrón Flyweight** es un patrón estructural que busca **reducir el uso de memoria compartiendo datos comunes** entre muchos objetos similares.
- Separa los datos en:
	- **Estado intrínseco**: es **inmutable y compartido**, se guarda una sola vez (por ejemplo, tipo de árbol, textura).
	- **Estado extrínseco**: es **variable y externo**, se pasa en cada uso (por ejemplo, posición del árbol).
		- La clase que almacena los datos extríncecos, va a referenciar a la clase que almacena los datos intrínsecos para determinar el tipo del árbol por ejemplo
		- Si se usara herencia en vez de composición para determinar el tipo del árbol, se recaería denuevo en un uso excesivo de memoria

### Proxy

> [!todo] Consideración
> Composite, Facade y Proxy están solo con el título. Proxy es necesario además para entender la frase "el Decorator enriquece, el proxy regula" de la sección Decorator.

## De comportamiento

- Relacionados con algoritmos y con la asiganción de responsabilidades a objetos
- No solo describe patrones de clases y objetos sino también patrones de comunicación entre ellos.
- Los de clase utiilzan herencia
- Los de objeto utilizan composición

### Observer

### State

> [!todo] Consideración
> Observer y State están solo con el título. State tiene relación directa con la máquina de estados de [[DIS - UML - Área dinámica]] y con Strategy (estructura casi idéntica); conviene marcar la diferencia.

### Strategy

- El **patrón Strategy** es un patrón de comportamiento que permite **encapsular algoritmos o comportamientos en clases separadas** y hacerlos **intercambiables** en tiempo de ejecución, delegando su uso desde una clase **Contexto**.
- Se define una **interfaz `Strategy`** con un método común (por ejemplo, `pagar()`, `ordenar()`, etc.).
- Se crean varias **implementaciones concretas**, cada una con su lógica particular.
- El **Contexto** mantiene una **referencia a la interfaz**, y delega el comportamiento sin saber cuál estrategia concreta se está utilizando.
	- **Cada estrategia debe ser intercambiable** y cumplir el mismo contrato (interfaz).
- Se aplica **composición** (el contexto tiene una instancia de la estrategia), no herencia.
- Es el cliente quién decide qué estrategia se utiliza

### Template Method

- Es un patrón de comportamiento que define el **esqueleto de un algoritmo en una clase base** y permite que **las subclases redefinan algunos de sus pasos** sin modificar la estructura general del proceso. ^6841a68f
- La **clase base** implementa el algoritmo principal mediante un **método plantilla** (`templateMethod()`), que llama internamente a otros métodos auxiliares.
- Algunos de estos métodos pueden estar **implementados por defecto**, y otros serán **métodos abstractos** o "métodos gancho" que las subclases deben sobrescribir.

  > [!warning] Consideración
  > Mezcla dos cosas distintas: los métodos abstractos sí deben ser implementados por las subclases, pero los métodos gancho (hooks) tienen una implementación por defecto (normalmente vacía) y sobrescribirlos es opcional.

- Se aplica principalmente con **herencia**.
- **No es flexible en el orden de ejecución**, ya que lo define la clase base.
- ==Diferencia con strategy==
	- **Template Method**: define una **plantilla fija**, permite **redefinir pasos específicos** (cambio **granular**).
	- **Strategy**: permite **cambiar todo el algoritmo** mediante composición (cambio **total**).
- ==Relación con Builder==
	- Ambos patrones buscan **organizar procesos complejos en pasos separados**.
	- Ambos promueven la **delegación de responsabilidades**:
	- **Builder** delega la **construcción de objetos**.
	- **Template Method** delega pasos de un **algoritmo**

	  > [!question] Consideración
	  > Esta comparación es débil: Builder es creacional y delega en otro objeto (composición), mientras que Template Method es de comportamiento y "delega" a subclases por herencia. Confirmar si viene de la cátedra o de refactoring.guru; si no, conviene descartarla o aclarar que solo comparten la idea de pasos.

### Visitor

- **Visitor** es un patrón de comportamiento que permite definir nuevas operaciones sobre una jerarquía de clases **sin modificar las clases existentes**. Esto se logra **separando el algoritmo** del objeto sobre el que opera.
- El patrón Visitor **simula un doble dispatch**. El método ejecutado **depende de dos tipos en tiempo de ejecución**:
	- **El tipo de la figura** (quién llama `accept()`)
	- **El tipo del visitante concreto** (quién implementa `visitarFigura()`)
- Ejemplo
	- La clase `CalculadorDeArea` **implementa** la interfaz `Visitor`. Esta interfaz define un método diferente para cada tipo concreto de figura (`visitarCirculo`, `visitarRectangulo`, etc.).
	- Cada uno de estos métodos contiene la lógica para **calcular el área** de esa figura específica.

### Mediator

- El **patrón Mediator** define un **objeto central (el "mediador")** que coordina la comunicación entre varios objetos (llamados **"colegas"**), **evitando que se conozcan directamente entre sí**
- Cuando tenés muchos objetos que deben interactuar entre ellos, sus relaciones pueden volverse enredadas y difíciles de mantener. El Mediator **centraliza la lógica de interacción** en un único lugar, lo que:
	- Disminuye el **acoplamiento** entre objetos.
	- Hace más **fácil modificar o extender el comportamiento del sistema**.
	- Da la sensación de que los objetos trabajan en conjunto como un "todo", aunque **ellos mismos no se conocen entre sí directamente**.
- El objeto mediador también hace de orquestador

  > [!todo] Consideración
  > Faltan los patrones de comportamiento Command, Iterator, Chain of Responsibility, Memento e Interpreter. Si se pide manejar "la mayoría de los de refactoring guru" (ver [[DIS - Temas del final]]), conviene sumarlos.
