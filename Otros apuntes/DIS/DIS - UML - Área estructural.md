---
aliases: ["dis/uml/área estructural"]
materia: DIS
tags: ["dis"]
---

## Vista estática

- Conceptos del dominio y/o significativos de la aplicación
	- Conceptos del mundo real
	- Conceptos abstractos
	- Conceptos de implementación
	- Conceptos de computación
- Declaraciones de comportamiento
- Es la base sobre la que se construyen el resto de las vistas
- No describe comportamiento dependiente del tiempo del sistema
- Los principales componentes son las clases y sus relaciones
- Los modelos grandes se organizan en unidades mas pequeñas --> **paquetes**
	- Unidad organizativa de propósito genera que alberga y gestiona los contenidos de un modelo.
	- El modelo es un conjunto de paquetes

### Clasificadores

- Modela un concepto discreto que describe cosas que tiene identidad, estado, comportamiento, relaciones y una estructura interna opcional

  > [!question] Consideración
  > La lista no coincide con los elementos estructurales de [[DIS - UML - Guía del usuario]] (allí figura "clase activa" y no actor, enumeración, rol, señal ni tipo primitivo). Además "Rol" no es un clasificador en UML sino una parte interna de una colaboración o clasificador estructurado, como dice su propia definición. Unificar criterio.

1. ***Actor***
	- Usuario externo al sistema
	- ![[DIS - UML - Área estructural - 01.png]]
2. ***Artefacto***
	- Pieza física del sistema
	- ![[DIS - UML - Área estructural - 02.png]]
3. ***Caso de uso***
	- Especificación del comportamiento de3 una entidad en su interacción con los agentes externos
4. ***Clase***
	- ![[DIS - UML - Área estructural - 03.png]]
5. ***Clasificador estructurado*** ^6818ba78
	- ![[DIS - UML - Área estructural - 04.png]]
6. ***Colaboración*** ^6818ba81
7. ***Compoonente***
	- Parte modular de un sistema con interfaces bien definidas
8. ***Enumeración***
	- Tipo de datos con valores literales predefinidos
	- ![[DIS - UML - Área estructural - 05.png]]
9. ***Interfaz***
	- Conjunto con nombre de operaciones que caracterizan un comportamiento
10. ***Nodo***
	- Recurso computacional
11. ***Rol***
	- Parte interna en el contexto de una colaboración o clasificador estructurado
	- ![[DIS - UML - Área estructural - 06.png]]
12. ***Señal***
	- Comunicación asíncrona entre objetos
13. ***Tipo primitivo***
	- Descriptor de un conjunto de valores primitivos que carecen de identidadl
	- ![[DIS - UML - Área estructural - 07.png]]

### Diagrama de clases

- Una clase representa el concepto discreto dentro de una aplicación
- ***Niveles de significado***
	- Un sistema puede ser modelado desde múltiples puntos de vista
	1. Clase de análisis
		- Concepto lógico
	2. Clase de [[DIS - UML - Área estructural#Vista de Diseño|diseño]]
		- Decisión de empaquetar la información del estado y de las operaciones sobre ella uen una unidad discreta
	3. Clase de implementación
		- Se corresponde directamente con el código del lenguaje de progrmación.

#### Relaciones

- **Asociación**
	- Conexiones semánticas entre objetos individuales
	- Relaciona una lista ordenada (tupla) de dos o más clasificadores, en la que se permiten repeticiones
	- La instancia de una asociación es un ==enlace==.
		- Tupla de objetos
	- Los extremos de la asociación pueden tener nombres (nombres de rol) visibilidad
	- Puede tener multiplicidad
	- ***Calificador***
		- Valor que selecciona un único objeto de un conjunto de objetos a través de una asociación.
		- Es un índice del enlace por así decirlo y sirve para justamente hace una búsqueda indexada
	- ***Clase asociación***
	- ***Agregación***
	- ***Composición***
		- Las *partes* solo pueden pertenecer a un *todo*

		  > [!todo] Consideración
		  > Clase asociación y agregación están solo con el título. Agregar sus definiciones y la diferencia con la composición (en la composición el todo es responsable del ciclo de vida de las partes).

	- *Bidireccionalidad*
		- Una asociación no es simétrica (excepto en casos especiales)
		- Los exremos no pueden ser intercambiados
		- Una asociación es bidireccional si funciona en ambos sentidos

		  > [!question] Consideración
		  > Los tres ítems mezclan dos ideas: que los extremos de una asociación no son intercambiables (cada uno tiene su rol, multiplicidad, etc.) y la navegabilidad (uni o bidireccional). Conviene separarlos para que no parezca que "no simétrica" y "bidireccional" se contradicen.

- **Dependencia**
	- Relaciona clases cuyo comportamiento o implementación afecta a otras clases
	- Generalmente utilizamos al palabra dependencia para todas las demás relaciones que no encajan en categorías más definidas
		- ![[DIS - UML - Área estructural - 08.png]]
		- *Dependencia de traza*
			- elementos en diferentes modelos, modelos en diferentes etapas del desarrollo
			- Se quiere decir que uno se hizo en parte a partir de otro, pero no de manera directa o precisa
			- La relación de traza es bidireccional
			- Por ejemplo un requerimiento tiene relación de traza con un caso de uso
		- *Refinamiento*
			- Relación entre dos versiones de un concepto en diferentes etapas del desarrollo o a diferentes niveles de abstracción
			- Relación unidireccional
				- Va desde lo más abstracto a lo mas refinado
			- Es diferente a la *traza* porque es mas formal y la correspondencia está mas clara. Por ejemplo de una clase de diseño a una de implementación
		- *Dependencia de derivación*
			- Indica que un elemento puede ser calculado a partir de otro
		- *Dependencia de uso*
			- El comportamiento o la implementación de un elemento afecta al comportamiento o implemenetación de otro.
			- La mayoría de dependencias de uso se derivan del código y no necesitan ser declaradas explícitamente
		- *Dependencia de importanción*
			- Añade los nombres de los contenidos del espacio de nombres destino al espacio de nombres desde el que se importa.
		- *Ligadura*
			- Asignación de valores a los parámetros de una plantilla
	- ![[DIS - UML - Área estructural - 09.png]]
- **Generalización** ^6818bedf
	- Relaciona descripciones generales de los clasificadores padre con clasificadores hijo mas especializados
	- Relación taxonómica
	- Flecha del hijo al padre
	- Permite operaciones polimórficas
		- La implementación de una operación se determina or la clase de objeto a la que se aplican
	- *Herencia*
		- Es el mecanismo mediante el cual una descripción de un objeto de una clase se construye a partir de fragmentos de declaraciones de la clase y de sus antecesores.
		- *Herencia múltiple*
			- Clasificación simple y múltiple
				- SI es simple pertenece a una sola jerarquía (un solo padre)
			- Clasificación estática y dinámica
				- Si es estática, un objeto no puede cambiar su clase después de ser creado

		  > [!warning] Consideración
		  > Bajo "Herencia múltiple" se explican la clasificación simple/múltiple (de objetos) y estática/dinámica, pero no la herencia múltiple en sí (una clase con más de un padre). Además faltan las definiciones de clasificación múltiple y dinámica. No son lo mismo que herencia múltiple.

- **Realización**
	- Relaciona una especificación con una implementación
	- Una interfaz sería la especificación de comportamiento y una clase su estructura de implementación
	- Relacionan una descripción más general con versiones mas completas de la misma
	- Mientras que la [[DIS - UML - Área estructural#^6818bedf|Generalización]] relaciona dos calificadores del mismo nivel semántico (del mismo nivel de abstracción), la realización relaciona dos elementos de diferentes niveles semánticos.
	- Similar al símbolo de generalización ya que es similar a un tipo de herencia.

	  > [!question] Consideración
	  > Se confunde con *Refinamiento* (dependencia entre versiones de un concepto en distintos niveles de abstracción): ambos relacionan niveles semánticos distintos. Aclarar la diferencia. La realización (especificación/contrato → implementación) usa línea punteada con triángulo hueco, no el mismo símbolo que la generalización.

	- ![[DIS - UML - Área estructural - 10.png]]
- **Uso**
	- ![[DIS - UML - Área estructural - 11.png]]

  > [!question] Consideración
  > "Uso" figura como relación aparte, pero antes aparece como "Dependencia de uso" dentro de Dependencia, y sin texto. Aclarar si es la misma o ubicarla bajo Dependencia.

#### Restricción

- ![[DIS - UML - Área estructural - 12.png]]
- Es una expresión booleana representada como una cadena qeu debe ser interpretada en un determinado lenguajhe.
	- Lenguaje natural
	- Notación de conjuntos
	- Lenguajes de restricción
		- El lenguaje de restricción de UML (OCL)
	- Lenguajes de programación

#### Instancia

- Entidad de tiempo de ejecución con identidad.a
- Tiene un valor en todo momento
- Una configuración estática especifica de un sistema en un instante se llama instantánea.
	- La ==vista estática== define el conjunto de objetos, valores y enlaces que pueden existir en ==una sola instantánea==.
	- Las ==vistas dinámicas== definen como el sistema se mueve ==de un instantánea a otra==

## Vista de Diseño

- Muestra las decisiones sorber la descomposición de un sistema en unidades modulares con límites de encapsulamiento e interfaces externas.
	- Necesitan de conocimientos sobre los compromisos de implementación que se reflejarán finalmente en el código.
- clasificador estructurado --> [[DIS - UML - Área estructural#^6818ba78|Clasificador]] con partes internas conectadas dentro del contexto del clasificador.
	- Puede tener una frontera débil o una fuerte
	- Las comunicaciones se dan en puntos de interacción bien definidos denominados puertos
- Colaboración --> Descripción de un grupo de objetos que tienen una relación provisional dentro del contexto de la realización de un comportamiento.
	- Relación conceptual
- Componentes --> Piezas reutilizables del sistema en unidades sustituibles
	- Tienen un conjunto de interfaces externas y una implmenetación interna y oculta
	- Durante la implementación, cualquier objeto que soporte su interfaz, puede sustituirlo.

### Diagrama de estructura interna

- ![[DIS - UML - Área estructural - 13.png]]
- Una instancia de clase estructurada contiene un objeto con un conjunto de objetos que se corresponden con cada parte.
- Una parte tiene un tipo y una multiplicidad dentro de su contenedor
- Un objeto no puede formar parte en más de un clasificador estructurado
- Un conector es una relación contextual entre dos partes en un clasificador estructurado.
	- Es diferente de una asociación.
- Pueden estar fuertemente encapsulados si se fuerza a que todas las interacciones entre el entorno externo y las partes internas pasen a través de ==puertos==.
	- Interfaz proporcionada
	- Interfaz obligatoria
- ![[DIS - UML - Área estructural - 14.png]]
- ==Todo componente es un clasificador estructurado pero no viceversa==

### Diagrama de colaboración

- ![[DIS - UML - Área estructural - 15.png]]
- Sociedad de objetos cooperativos reunidos para llevar a cabo algún propósito
- Contiene roles
- Un conector representa una descripción de asociaciones entre roles
- Una colaboración describe las propiedades que tiene una instancia de una clase cuando desempeña un rol específico en una colaboración ^681a1d06
- Un objeto puede participar en más de una colaboración (al contrario de los clasificadores estructurados)

  > [!question] Consideración
  > El título "Diagrama de colaboración" puede confundirse con el diagrama de comunicación de interacción (antes también llamado "de colaboración"); ver [[DIS - UML - Área dinámica]], donde el de comunicación está vacío. Aclarar que este diagrama es estructural.

### Patrones

- Mismo concepto que los patrones de diseño
- Colaboración parametrizada, junto con las pautas sobre cuándo utilizarlo.
	- Puede ser reemplazado por diferentes valores para producir diferentes colaboraciones
- Se muestra nediante una elipse discontinua conectada a cada un de sus clase mediante una línea discontínua que se etiqueta con el nombre del rol
- ![[DIS - UML - Área estructural - 16.png]]

### Diagrama de componentes

- ![[DIS - UML - Área estructural - 17.png]]
- Un diagrama de componentes muestra la red de dependencias de componentes.
- Un componente es más una declaración de una intención de diseño que una dirferencia semántica con el clasificador estructurado. ^681a211c
- Las interfaces se pueden mostrar con notación de *articulación de rótula*.

## Vista de Casos de Uso

- ![[DIS - UML - Área estructural - 18.png]]
- La vista de casos de uso captura el comportamiento de un sistema, subsistema, clase o componente tal y como se muestra a un usuario externo.

### Diagrama de Casos de uso

- Caso de uso --> Unidad coherente de funcionalidad externamente visible.
	- La ejecución de cada caso de uso es independiente de los otros aunque una implemnentación de los CUs puede crear dependencias implícitas entre ellos debido a los objetos que comparten.
	- La implementación de un CU se puede modelar como un conjunto de una o más colaboraciones. Una [[DIS - UML - Área estructural#Diagrama de colaboración|Colaboración]] es la realización de un CU.

	  > [!question] Consideración
	  > No se mencionan las relaciones entre casos de uso (include, extend, generalización), mientras que [[DIS - Modelos - Práctica]] aconseja no usar extend ni include. Aclarar que es una pauta de la práctica y no una restricción de UML.

- Actor --> idealización de un rol desempeñado por una persona externa,, un proceso o cosa que interactúe con el sistema, subsistema o clase.
- ![[DIS - UML - Área estructural - 19.png]]
