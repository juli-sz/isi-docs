# Capitulo 2 - presentación uml
	- UML sirve para
		- Visualizar
		- Especificar
		- Construir
		- Documentar
	- Clases de bloques básicos
		- Elementos
		  logseq.order-list-type:: number
			- Son abstracciones que constituyen los ciudadanos de primera clase en un modelo
			- Estructurales --> clasificadores
			  logseq.order-list-type:: number
				- son los bloques básicos de construcción
				- son los nombres de los modelos en UML
				- En su mayoría son las partes estáticas de un modelo y representan conceptos o cosas materiales
				- Clase
				  logseq.order-list-type:: number
					- Conjunto de objetos que comparten los mismos atributos, operaciones, relaciones y semántica.
				- Interfaz
				  logseq.order-list-type:: number
					- Colección de operaciones que especifican un servicio de una clase o componente.
					- Describe el comportamiento visible externo de dicho elemento.
				- Colaboración
				  logseq.order-list-type:: number
					- Interacción
					- Sociedad de roles y otros elementos para proporcionar un comportamiento cooperativo
					-
				- Caso de uso
				  logseq.order-list-type:: number
					- Descripción de un conjunto de secuencias de acciones que ejecuta un sistema
					- Produce un resultado observable de interés para un actor particular
				- Clase activa
				  logseq.order-list-type:: number
					- Clase cuyos objetos tienen uno o más procesos o hilos de ejecución
					- Pueden dar origen a actividades de control
				- Componente
				  logseq.order-list-type:: number
					- Parte modular del diseño del sistema que oculta su implementación tras un conjunto de interfaces externas
					- Son reemplazables siempre que se cumpla con dichas interfaces
				- Artefacto
				  logseq.order-list-type:: number
					- Parte física y reemplazable de un sistema que contiene información física
					- representa típicamente el empaquetamiento físico de código fuente o información en tiempo de ejecución.
				- nodo
				  logseq.order-list-type:: number
					- Elemento físico que existe en tiempo de ejecución
					- Representa un recurso computacional, por lo general dispone de memoria y capacidad de procesamiento
			- De comportamiento
			  logseq.order-list-type:: number
				- Interacción
				  logseq.order-list-type:: number
					- Comportamiento que comprende un conjunto de mensajes intercambiados entre un conjunto de objetos, en un contexto particular, para alcanzar un propósito específico
					- Se puede utilizar para especificar el comportamiento de una sociedad de objetos (colaboración) o una operación individual (caso de uso)
				- Máquina de estados
				  logseq.order-list-type:: number
					- Comportamiento que especifica las secuencias de estados por las que pasa un objeto o una interacción durante su vida en respuesta a eventos
				- Actividad
				  logseq.order-list-type:: number
					- Comportami ento que especifica la secuencia de pasos que ejecuta un proceso computacional.
				- En una interacción, el énfasis se pone en el conjunto de objetos que interactúan.
				- En una máquina de estados, el énfasis se pone en el ciclo de vida de un objeto cada vez
				- En una actividad, el énfasis se pone en los fujos entre los pasos , sin mirar qué objeto ejecuta cada paso
			- De agrupación
			  logseq.order-list-type:: number
				- Paquete
				  logseq.order-list-type:: number
			- De anotación
			  logseq.order-list-type:: number
				- Nota
				  logseq.order-list-type:: number
		- Relaciones
		  logseq.order-list-type:: number
			- Dependencia
			  logseq.order-list-type:: number
				- **Relación semántica** entre dos elementos, en la cual un cambio a uno puede afectar a la semántica del otro elemento.
			- Asociación
			  logseq.order-list-type:: number
				- **Relación estructural** entre clases que describe un conjunto de enlaces.
			- Generalización
			  logseq.order-list-type:: number
				- **Relación de especialización/generalización**  en la cual el elemento especializado se basa en la especificación del elemento generalizado.
			- Realización
			  logseq.order-list-type:: number
				- **Relación semántica** entre clasificadores, en donde un clasificador especifica un contrato que otro clasificador garantiza que cumplirá.
		- Diagramas
		  logseq.order-list-type:: number
			- ==grafo conexo de nodos (elementos) y arcos (relaciones).==
			- De clases
			  logseq.order-list-type:: number
				- Conjunto de clases, interfaces y colaboraciones, asi como sus relaciones
				- Vista de procesos estática
			- De objetos
			  logseq.order-list-type:: number
				- Instantáneas estáticas de instancias de los elementos existentes en los diagramas de clases
				- Vista de procesos estática
			- De componentes
			  logseq.order-list-type:: number
				- Variante del diagrama de clases
				- Encapsulación de una clase, junto con sus interfaces, puertos y estructura interna, la cual está formada por otros componentes anidados y conectores.
				- vista de Implementación estática
			- De estructura compuesta
			  logseq.order-list-type:: number
			- De casos de uso
			  logseq.order-list-type:: number
				- Muestra un conjunto de casos de uso y sus actores
				- vista de casos de uso estática de un sisteam
			- Diagramas de interacción
			  logseq.order-list-type:: number
				- Cubren la ==vista dinámica de un sistema==
				- De secuencia
				  logseq.order-list-type:: number
					- resalta la ordenación temporal de los mensajes
				- De comunicación
				  logseq.order-list-type:: number
					- Resalta la organización estructural de los objetos o roles que envían y reciben mensajes
			- De estados
			  logseq.order-list-type:: number
				- Consta de estados,  transiciones, eventos y actividades
				- ==Vista dinámica de un objeto==
				- Resaltan el comportamiento dirigido por eventos de un objeto
				- Modelado de sistemas reactivos
			- De actividades
			  logseq.order-list-type:: number
				- Muestra la estructura de un proceso u otra computación como el flujo de control y datos paso a paso en la computación
				- ==Vista dinámica de un sistema==
				- modelar el funcionamiento de un sistema y resaltar el flujo de control entre objetos
				- Modelar algoritmos
				- Nivel de abstracción alto en comparación con los de interacción
			- De despliegue
			  logseq.order-list-type:: number
				- Muestra la configuración de nodos de procesamiento en tiempo de ejecución y los artefactos que residen en ellos.
			- De artefactos
			  logseq.order-list-type:: number
				- Muestra los constituyentes físicos de un sistema en el computador
				- Variación de los diagramas de despliegue
			- De paquetes
			  logseq.order-list-type:: number
				- Descomposición del propio modelo
			- de tiempos
			  logseq.order-list-type:: number
				- Diagrama de interacción
				- Muestra los tiempos reales entre diferentes objetos o roles
			- De visión global de interacciones
			  logseq.order-list-type:: number
				- Híbrido entre diagrama de actividades y un diagrama de secuencias
-
- # Capitulo 4 - Clases
	- Las clases se utilizan para capturar el vocabulario del sistema en desarrollo
		- Abstracción de las cosas que forman parte del vocabulario.
	- Poseen
		- Nombre
		  logseq.order-list-type:: number
			- Simple
			  logseq.order-list-type:: number
			- Calificado
			  logseq.order-list-type:: number
		- Atributos
		  logseq.order-list-type:: number
			- Propiedad de una clase identificada con un nombre, que describe un rango de valores que pueden tomar las instancias de la propiedad.
		- Operaciones
		  logseq.order-list-type:: number
			- Implementación de un servicio que puede ser requerido a cualquier objeto de la clase para que muestre un comportamiento.
			- Abstracción de algo que puede hacer un objeto
			- Pueden cambiar el estado del objeto
			- Se especifican indicando su signatura
		- Se pueden estereotipar un grupo de atributos/operaciones para mayor organización de la lista.
		- Responsabilidades
		  logseq.order-list-type:: number
			- Es un contrato u oblicación de una clase
			- Se dice que todos los objetos de una clase tienen el mismo tipo de estado y el mismo tipo de comportamiento.
			- ==Los atributos y las operaciones son las características por medio de las cuales se llavan a cabo las responsabilidades de la clase==
			- Se recomienda tener una responsabilidad por clase para maximizar la cohesión
	- Las tarjetas CRC y el análisis basado en casos de uso se utilizan para ayudar a los usaurios a encontrar estas abstracciones
	-
- # Capitulo 5 - Relaciones
	- Una relación es una conexión entre dos elementos
	- ## Dependencia
		- Relaciones de uso
		- Declara que un elemtno utiliza la información y los servicios de otro
	- ## Generalización
		- Conectan clases generales con otras más especializadas
		- "es un tipo de"
		- Una impllementación de una operación en un hijo redefine la implementación de la misma en el padre; esto se conoce como polimorfismo.
		-
	- ## Asociación
		- Relaciones estructurales entre instancias
		- Se pueden tener asociaciones *n-arias*
		- **Puede tener 4 adornos**
			- Nombre
			  logseq.order-list-type:: number
				- Se puede dar una dirección al nombre por medio de una flecha
			- Roll
			  logseq.order-list-type:: number
			- Multiplicidad
			  logseq.order-list-type:: number
				- Cuántos objetos pueden conectarse a través de un enlace
			- Agregación
			  logseq.order-list-type:: number
				- Una asociación es una relación entre iguales, a veces se quiere declarar una relación "todo-parte"
		- S ies necesario navegar desde los objetos de una clase hacia los de otra, se debe especificar una asociación
			- Si necesitan interactuar entre ellos, también
			- ==Esta información acerca de cómo interactúan las clases entre ellas, surge de las tarjetas CRC y el análisis de CUs==
- # Capítulo 6 - Mecanismos comunes
	- Las **notas** son el tipo de adorno más importante
		- Se utilizan para mostrar restricciones o comentarios asociados a uno o varios elementos
		- No tiene efecto semántico. Es decir no altera el significado del modelo
	- **Estereotipo**
		- Estiende el vocabulario de UML
		- Crear nuevos tipos de bloques específicos del problema/sistema modelado
		- es un *metatipo* --> un tipo que define a otros tipos
	- **Valor etiquetado**
		- Extiende las propiedades de un estereotipo de UMl
		- Nueva información de ese elemento
		- Se colocan en notas asociadas al elemento afectado
		- Metadato que afecta a la especificación del elemento, no a sus instancias
	- **Restricción**
		- Extiende la semántica de un bloque de contrucción
		-
- # Capítulo 7 - Diagramas
	- Un diagrama se utiilza para modelar un sistema desde cierta perspectiva
	- Vista de casos de uso, vista de diseño, vista de interacción, vista de implementación, vista de despliegue.
	- **Diagrama de Estructura compuesta**
		- muestra la estructura interna de una clase o una colaboración
	-
- # Capitulo 9 - Características av. clases
	-