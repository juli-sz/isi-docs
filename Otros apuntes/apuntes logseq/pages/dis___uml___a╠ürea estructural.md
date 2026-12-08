# Vista estática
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
	- ## Clasificadores
		- Modela un concepto discreto que describe cosas que tiene identidad, estado, comportamiento, relaciones y una estructura interna opcional
		- ***Actor***
		  logseq.order-list-type:: number
			- Usuario externo al sistema
			- ![image.png](../assets/image_1746451198236_0.png)
		- ***Artefacto***
		  logseq.order-list-type:: number
			- Pieza física del sistema
			- ![image.png](../assets/image_1746451212271_0.png)
		- ***Caso de uso***
		  logseq.order-list-type:: number
			- Especificación del comportamiento de3 una entidad en su interacción con los agentes externos
		- ***Clase***
		  logseq.order-list-type:: number
			- ![image.png](../assets/image_1746451249976_0.png)
		- ***Clasificador estructurado***
		  logseq.order-list-type:: number
		  id:: 6818ba78-8321-4af8-a98d-663c2ae5caad
			- ![image.png](../assets/image_1746451261125_0.png)
		- ***Colaboración***
		  logseq.order-list-type:: number
		  id:: 6818ba81-631f-4196-af97-33ef1c11a026
		- ***Compoonente***
		  logseq.order-list-type:: number
			- Parte modular de un sistema con interfaces bien definidas
		- ***Enumeración***
		  logseq.order-list-type:: number
			- Tipo de datos con valores literales predefinidos
			- ![image.png](../assets/image_1746451289220_0.png)
			-
		- ***Interfaz***
		  logseq.order-list-type:: number
			- Conjunto con nombre de operaciones que caracterizan un comportamiento
		- ***Nodo***
		  logseq.order-list-type:: number
			- Recurso computacional
		- ***Rol***
		  logseq.order-list-type:: number
			- Parte interna en el contexto de una colaboración o clasificador estructurado
			- ![image.png](../assets/image_1746451307001_0.png)
			- logseq.order-list-type:: number
		- ***Señal***
		  logseq.order-list-type:: number
			- Comunicación asíncrona entre objetos
		- ***Tipo primitivo***
		  logseq.order-list-type:: number
			- Descriptor de un conjunto de valores primitivos que carecen de identidadl
			- ![image.png](../assets/image_1746451321614_0.png)
	- ## Diagrama de clases
		- Una clase representa el concepto discreto dentro de una aplicación
		- ***Niveles de significado***
			- Un sistema puede ser modelado desde múltiples puntos de vista
			- Clase de análisis
			  logseq.order-list-type:: number
				- Concepto lógico
			- Clase de [diseño](((6818a0f0-1845-4f2c-9027-df81bba6cf54)))
			  logseq.order-list-type:: number
				- Decisión de empaquetar la información del estado y de las operaciones sobre ella uen una unidad discreta
			- Clase de implementación
			  logseq.order-list-type:: number
				- Se corresponde directamente con el código del lenguaje de progrmación.
		- ### Relaciones
		  id:: 6818be87-f895-4143-8c1b-a2f16229f1fd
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
				- *Bidireccionalidad*
					- Una asociación no es simétrica (excepto en casos especiales)
					- Los exremos no pueden ser intercambiados
					- Una asociación es bidireccional si funciona en ambos sentidos
					-
					-
			- **Dependencia**
				- Relaciona clases cuyo comportamiento o implementación afecta a otras clases
				- Generalmente utilizamos al palabra dependencia para todas las demás relaciones que no encajan en categorías más definidas
					- ![image.png](../assets/image_1746456399201_0.png)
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
					-
				- ![image.png](../assets/image_1746452696606_0.png)
			- **Generalización**
			  id:: 6818bedf-8521-496d-83af-b1288f65d6a3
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
			- **Realización**
				- Relaciona una especificación con una implementación
				- Una interfaz sería la especificación de comportamiento y una clase su estructura de implementación
				- Relacionan una descripción más general con versiones mas completas de la misma
				- Mientras que la ((6818bedf-8521-496d-83af-b1288f65d6a3)) relaciona dos calificadores del mismo nivel semántico (del mismo nivel de abstracción), la realización relaciona dos elementos de diferentes niveles semánticos.
				- Similar al símbolo de generalización ya que es similar a un tipo de herencia.
				-
				- ![image.png](../assets/image_1746452707657_0.png)
			- **Uso**
				- ![image.png](../assets/image_1746452715844_0.png)
			-
		- ### Restricción
			- ![image.png](../assets/image_1746467966850_0.png)
			- Es una expresión booleana representada como una cadena qeu debe ser interpretada en un determinado lenguajhe.
				- Lenguaje natural
				- Notación de conjuntos
				- Lenguajes de restricción
					- El lenguaje de restricción de UML (OCL)
				- Lenguajes de programación
		- ### Instancia
			- Entidad de tiempo de ejecución con identidad.a
			- Tiene un valor en todo momento
			- Una configuración estática especifica de un sistema en un instante se llama instantánea.
				- La ==vista estática== define el conjunto de objetos, valores y enlaces que pueden existir en ==una sola instantánea==.
				- Las ==vistas dinámicas== definen como el sistema se mueve ==de un instantánea a otra==
		-
		-
- # Vista de Diseño
  id:: 6818a0f0-1845-4f2c-9027-df81bba6cf54
	- Muestra las decisiones sorber la descomposición de un sistema en unidades modulares con límites de encapsulamiento e interfaces externas.
		- Necesitan de conocimientos sobre los compromisos de implementación que se reflejarán finalmente en el código.
	- clasificador estructurado --> [Clasificador](((6818ba78-8321-4af8-a98d-663c2ae5caad))) con partes internas conectadas dentro del contexto del clasificador.
		- Puede tener una frontera débil o una fuerte
		- Las comunicaciones se dan en puntos de interacción bien definidos denominados puertos
	- Colaboración --> Descripción de un grupo de objetos que tienen una relación provisional dentro del contexto de la realización de un comportamiento.
		- Relación conceptual
	- Componentes --> Piezas reutilizables del sistema en unidades sustituibles
		- Tienen un conjunto de interfaces externas y una implmenetación interna y oculta
		- Durante la implementación, cualquier objeto que soporte su interfaz, puede sustituirlo.
	- ## Diagrama de estructura interna
		- ![image.png](../assets/image_1746541636582_0.png)
		- Una instancia de clase estructurada contiene un objeto con un conjunto de objetos que se corresponden con cada parte.
		- Una parte tiene un tipo y una multiplicidad dentro de su contenedor
		- Un objeto no puede formar parte en más de un clasificador estructurado
		- Un conector es una relación contextual entre dos partes en un clasificador estructurado.
			- Es diferente de una asociación.
		- Pueden estar fuertemente encapsulados si se fuerza a que todas las interacciones entre el entorno externo y las partes internas pasen a través de ==puertos==.
			- Interfaz proporcionada
			- Interfaz obligatoria
		- ![image.png](../assets/image_1746541647902_0.png)
	- ==Todo componente es un clasificador estructurado pero no viceversa==
	- ## Diagrama de colaboración
	  id:: 6818a191-5b9f-4d8e-9be4-eb04935ff588
		- ![image.png](../assets/image_1746542251642_0.png)
		- Sociedad de objetos cooperativos reunidos para llevar a cabo algún propósito
		- Contiene roles
		- Un conector representa una descripción de asociaciones entre roles
		- Una colaboración describe las propiedades que tiene una instancia de una clase cuando desempeña un rol específico en una colaboración
		  id:: 681a1d06-b91a-46e3-8dc3-d358084d2ae8
		- Un objeto puede participar en más de una colaboración (al contrario de los clasificadores estructurados)
	- ## Patrones
		- Mismo concepto que los patrones de diseño
		- Colaboración parametrizada, junto con las pautas sobre cuándo utilizarlo.
			- Puede ser reemplazado por diferentes valores para producir diferentes colaboraciones
		- Se muestra nediante una elipse discontinua conectada a cada un de sus clase mediante una línea discontínua que se etiqueta con el nombre del rol
		- ![image.png](../assets/image_1746542591077_0.png)
	- ## Diagrama de componentes
		- ![image.png](../assets/image_1746542927822_0.png)
		- Un diagrama de componentes muestra la red de dependencias de componentes.
		- Un componente es más una declaración de una intención de diseño que una dirferencia semántica con el clasificador estructurado.
		  id:: 681a211c-bef8-4633-8314-dd536cf1ff29
		- Las interfaces se pueden mostrar con notación de *articulación de rótula*.
- # Vista de Casos de Uso
	- ![image.png](../assets/image_1746552459913_0.png)
	- La vista de casos de uso captura el comportamiento de un sistema, subsistema, clase o componente tal y como se muestra a un usuario externo.
	- ## Diagrama de Casos de uso
		- Caso de uso --> Unidad coherente de funcionalidad externamente visible.
			- La ejecución de cada caso de uso es independiente de los otros aunque una implemnentación de los CUs puede crear dependencias implícitas entre ellos debido a los objetos que comparten.
			- La implementación de un CU se puede modelar como un conjunto de una o más colaboraciones. Una [Colaboración](((6818a191-5b9f-4d8e-9be4-eb04935ff588))) es la realización de un CU.
		- Actor --> idealización de un rol desempeñado por una persona externa,, un proceso o cosa que interactúe con el sistema, subsistema o clase.
		- ![image.png](../assets/image_1746552664816_0.png)
	-
-