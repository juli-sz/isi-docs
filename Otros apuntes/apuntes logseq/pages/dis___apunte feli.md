# Métodos y metodologías
	- **Método:** Pasos sistemáticamente organizados para alcanzar un objetivo
	- **Metodología:** conjunto de métodos para desarrollar software. Especifica:
		- Etapas del proyecto
		  logseq.order-list-type:: number
		- Tareas de cada etapa
		  logseq.order-list-type:: number
		- Salidas (qué y cuando)
		  logseq.order-list-type:: number
		- Restricciones
		  logseq.order-list-type:: number
		- Técnicas
		  logseq.order-list-type:: number
		- Control y gestión del proyecto
		  logseq.order-list-type:: number
		- La unidad atómica del proceso son las tareas, para las cuales se define la forma de ejecutarlas (**procedimiento**) a través de un conjunto de **técnicas**, utilizando ciertas **herramientas**.
	- ## Clasificación metodologías
		- ### Orientadas a función
			- Las funciones son tratadas como entidades independientes
			- Dificil de mantener
			- Ell problema es que las funciones dependen de las estructuras de datos
		- ### Orientadas a objetos
			- Abstracción de datos
			- Funciones y datos encapsulados en entidades
			- Fácil de mantener
			-
	- ## Estilos ciclos de vida
		- ### Ciclo en cascada
			- Mas tradicional y antiguo
			- Para pasar a la siguiente etapa había que terminar la actual
			- Curva de bohem
			- Pensado desde el punto de vista del hw
		- ### Modelo incremental
			- El software se produce añadiendo componentes funcionales llamados incrementos
			- Se va refinando de a poco
		- ### Modelo en espiral
			- Más formal
			- Énfasis en el control de riesgos
			- Puntos de control
			- Separación por etapas de cada iteración correspondiente para incremento
		- ### Prototipo
			-
- # Modelado y diseño orientado a objetos
	- Los objetos interactúan entre sí recibiendo y enviando mensajes
	- Un objeto colabora con otros
	- Cada objetos cumple un rol en el sistema de acuerdo a la responsabilidad que le fue asignada
	- ## Conceptos fundamentales
		- ### Objeto
			- Encapsulado de datos y funciones
			- Posee identidad
			- Posee estado interno
			- Es un concepto del mundo real, físico abstracto, del dominio del problema o del dominio de la solución
			- Instancia de una clase
		- ### Mensaje
			- Es el medio por el cual se comunican los objetos
			- Pueden ser
				- Síncronos
				- Asíncronos
				- De tiempo límite
		- ### Colaboración
			- Dos o mas objetos colaboran entre sí para llevar a cabo una determinada tarea
		- ### Responsabilidad
			- Cosas que el objeto hace o sabe
		- ### Clase
			- Plantilla para crear objetos
			- Conjunto de objetos que comparten características, comportamiento y relaciones
	- ## Principios fundamentales
		- ### Abstracción
			- Enfocarnos en los aspectos importantes
		- ### Encapsulamiento
			- Ocultar detalles de la implementación
		- ### Herencia
			- Incluir o rehusar atributos u operaciones de otra clase mas general de la cual se hereda o deriva una nueva mas específica
		- ### Polimorfismo
			- Una misma operación es resuelta de forma diferente según el objeto que recibe el mensaje
	- ## Estereotipos básicos de objetos
		- ### Objetos interfaz
			- Interfaces del sistema con los usuarios
			- Interfaces del sistema con otros sistemas
			- Corresponden a la vista del MVC
		- ### Objetos entidad
			- Encapsulan datos sobre entidades y conceptos del negocio
			- Requieren mecanismos de persistencia (DB)
			- Corresponden al modelo del MVC
		- ### Objetos de control
			- Coordinan el flujo de eventos sobre objetos
			- Orquestador/coordinar de Casos de Uso
				- Se comunica con los actores a través de los objetos interfaz
			- NO corresponde al controlador de MVC
- # Solid
	- Propuestos por Robert C Martin por el año 2000
	- ## SRP
	- ## OCP
	- ## LSP
	- ## ISP
	- ## DIP
- # Grasp
	- Patrones y buenas prácticas de asignación de responsabilidades en poo enfocadas en la calidad de software
	- ## Alta cohesión y bajo acoplamiento
		- El grado de cohesión mide la coherencia de una clase
			- La información y el comportamiento de una clase debe estar relacionada con la clase y su responsabiildad
			- Una sola responsabilidad
		- El grado de acoplamiento indica que tan relacionadas o que tan dependientes son las clases entre sí
			- Es decir, un cambio en una clase, qué tanto afectará a las demás
	- ## Controlador
		- Intermediario entre entre una determinada interfaz y el algoritmo que implementa
		- Relacionado con el estereotipo de objeto *Controlador*
		- Sugiere que la lógica de negocio esté separada de la interfaz
		- Controla y ejecuta un caso de uso
		- Controla y coordina
	- ## Creador
		- Ayuda a identificar quien debería ser el responsable de la creación de nuevos objetos
		- Va a poder crear un objeto si:
			- Contiene o agrega a la clase
			  logseq.order-list-type:: number
			- Almacena a la instancia
			  logseq.order-list-type:: number
			- Tiene la información necesaria
			  logseq.order-list-type:: number
			- Usa a la instancia
			  logseq.order-list-type:: number
	- ## Experto en información
		- Se podría decir que profundiza en uno de los puntos del patrón creador
		- Determina que la clase responsable de crear un objeto, debe ser aquella que conoce toda la información necesaria para llevarlo a cabo.
	- ## Fabricación pura
		- Se crean clases intencionalmente que no representan ningún concepto real, sino que su razón de ser es disminuir el acoplamiento y aumentar la cohesión
			- Potencian la reutilización de código
		- No se debe abusar de este patrón porque podríamos obtener clases "algoritmo"
		- Más relacionado con la cohesión
	- ## Indirección
		- Disminuye el acoplamiento entre clases asignando la responsabiildad de mediación a una clase intermedia
		- Se puede decir que en ciertos casos se utiilza fabricación pura para lograr indirección. Se logra la indirección a través de la fabricación pura
		- Fundamental para crear abstracciones
			- Principio DIP de solid
		- Más relacionado con el acoplamiento
	- ## Polimorfismo
		- Cada clase implementa una operación según su responsabilidad
		- La implementación varía del objeto que reciba el mensaje
		- La operación es la misma pero no el métodod
		- Mismo nombre a servicios implmenetados de diferente forma según la clase
	- ## Variaciones protegidas
		- Es un patrón fundamental para protegerse del cambio
		- Envolver comportamiento que susceptible a las modificaciones en una interfaz, para proteger a los clientes (quienes utilizan dicho comportamiento) de los efectos del cambio producido.
			- También se podría envolver "detrás" de una clase abstracta
		- Está relacionado con el polimorfismo y la indirección (la clase abstracta lograría la indirección)
		-
- # Patrones arquitectónicos
	- El diseño arquitectónico se interesa por entender cómo debe organizarse un sistema y cómo se debe diseñar su estructura
		- Primer etapa del proceso de diseño de sw
	- Los requerimientos no funcionales dependen de la arquitectura del sistema. Es decir la forma en que sus componentes de organizan y comunican
		- Rendimiento
		- Seguridad
		- Protección
		- Disponibiildad
		- Mantenibilidad
	- ## Arquitectura en capas
		- Lograr separación e independencia
		- Mientras mas arriba esté la capa mas cerca del usuario está
		- Para acceder a cierta capa, hay que acceder a todas sus anteriores (comenzando por arriba)
			- Hormiga en la torta
		- Cada capa depende de la capa inmediatamente inferior a ella
		- Cada capa es independiente de las capas superiores
		- Puede ser díficil separar las capas (separation of concerns)
		- Engorroso
		- Se puede sustituir una capa entera si se respeta su interfaz
	- ## Repostorio
		- Todos los datos se gestionan en un repositorio central
		- Los componentes no interactúan entre sí directamente sino que lo hacen a través del repositorio
		- Se suele utililzar en sistemas en donde un componente genere datos y luego otro los consuma
		- Los datos se manejan de manera consistente porque estan en un solo lugar
		- Al estar como intermediario el repositorio central, disminuye el acoplamiento entre componentes
		- La lógica de negocio no depende de cómo se almacenan los datos (abstracción)
		- La mayor desventaja es ue el repositorio es un punto de falla único. Si falla algo del repositorio afecta a todo el sistema.
		- También pueden haber ineficiencias en la comunicación debido a su centralización
	- ## Cliente-servidor
		- La funcionalidad del sistema se organiza en servicios, proveidos  por servidores, y consumidos  o utilizados por clitenes
		- Generalmetne los clientes y los servidores con computadoras físicas diferentes, aunque pueden ser virtuales y en la misma computadora física
		- Los clientes conocen a sus servidores pero los servidores por lo general no a sus clientes
		- Los clientes acceden a los servicios de los servidores a través de lllamadas a procedimientos remotos
	- ## Pipe and Filter
		- Las transformaciones funcionales procesan entradas y producen salidas
		- El sistema se organiza en una serie de componentes (filters) comunicados a través de interfaces (pipes) generalmente se utiilza para un procesamiento secuencial aunque dos componentes pueden estar activos en paralelo
		- Los componentes son reemplazables mientras cumplan las interfaces
		- Cada componente podría ser interpretado como un paso en un proceso de transformación a los datos de entrada
		-
	- ## Microkernel
		- Se tiene un sistema central, con la funcionalidad mínima que luego puede ser extendida a través de *plug-ins* o extensiones
		- Nació para sistemas operativos (de ahí el nombre) y el kernel vendría a ser dicha funcionalidad mínima
		- Puede tener una complejidad inicial al tener que diseñar un núcleo eficiente y estable
		- Si se actualiza el núcleo, las dependencias se pueden ver afectadas
		-
	- ## Vistas 4 + 1 (Krutchen)
		- Orientado a las vistas de UML
		- ### Vista lógica
			- Punto de vista de los usuarios finales
			- Diagramas de clases, de objetos, de comunicación
				- Si es necesario también diagramas de estados
		- ### Vista de proceso
			- Comportamiento en ejecución del sistmea
			- Aspecto dinámico
			- Diagramas de interacción y actividad
		- ### Vista de despliegue
			- Perspectiva del ingeniero en sistemas
			- Topología de los componetnes
			- Diagrama de despliegue
			- Relacionada con los requisitos no funcionales
		- ### Vista de implementación
			- Punto de vista del programador
			- Administración de sw
			- Diagrama de componentes
		- ### Vista de Casos de Uso (o escenarios)
			- Esta sería la vista "+ 1"
	- ##  Sistemas distribuidos
		- Son aquellos en los que se ven implicadas numerosas computadoras
		- Compartición de recurtsos
		- Apertura
		- Concurrencia
		- Escalabiildad
		- Tolerancia a fallos
		- Transparencia
		- ###  Desventajas
			- Complejidad
			- Latencia
			- Imprevisibilidad
			- Manejabilidad
			- Seguridad
		- ### Cliente servidor
			- De dos niveles
				- Cliente ligero
					- Solo la capa de presentación. El resto en el servidor
				- Cliente pesado
					- Parte o todo el procesamiento se realiza en el cliente y para las transacciones con la base de datos se recurre al servidor
					- ej : app de escritorio o cajeros ATM
			- Multi nivel
		- ### Maestro-esclavo
			- Sistemas de tiempo real
			- Un proceso maestro coordina, controla y comunica a los procesos esclavos que realizan acciones específicas
		- ### Componentes distribuidos
			- Al organizar procesamiento en capas, cada capa puede implementarse como un servidor lógico separado.
			- El sistema está organizado como un conjunto de componentes u objetos en interacción (mismo concepto de uml)
				- Presentan una interfaz y ofrecen un conjunto de servicios
				- Otros componentes solicitan dichos servicios a través de middlewares
			- El middleware es quien gestiona las interacciones entre componentes
		- ### Peer to peer
			- Todas las computadoras son clientes y servidores al mismo tiempo
			- Descentralización
			- Los cálculos pueden realizarse en cualquier nodo de la red
			- Computo intensvo
			- No hay necesidad de que la información se almacene o gestione de manera centralizada
			- Los nodos también actúan como conmutadores de comunicación
		- ### Orientada a Servicios (SOA)
			- Los componentes del sistema son servicios independientes
			- Utilizan el protocolo SOAP y WSDL basados en XML
				- Por lo tanto los servicios son independientes de la plataforma y el lenguaje de implmenetación
					- Todos hablan el mismo idioma
			- Los servicios presentan interfaces
			- Propiedades
				- Vista lógica --> abstracción en términos solo de qué es lo que se hace
				- Orientación de los mensajes
				- Orientación a la descripción
				- Granularidad
				- Neutral de la plataforma
			- Se comunican a través de un bus EDB
		- ### Microservicios
			- Aún menor acoplamiento que SOA
			- mayor granularidad que la arquitectura SOA
			- Protocolo mas liviano
			- Utiilizan mensajería distribuida en vez del punto de comunicación central de los SOA
			- Los microservicios son totalmente independientes entre sí
			- Generalmente los servicios de SOA comparten DB mientras que cada microservicio puede poseer su propia db
			-
- # Procesos de desarrollo
	- ## PUDS
		- Es un proceso de desarrollo de software
			- Conjunto de actividades necesarias para transformar los requisitos de un usuario en un sistemas software
		- Utiliza UML
		- Es un proceso estructurado --> predictivo
		- ### Dirigido por casos de uso
			- Son fragmentos de funcionalidad que proporcionan un resultado de valor para algún usuario
			- No solo son una herramienta para especificar los requisitos del sistemas, también guían su diseño, implementación y prueba
			- Son la entrada fundamental cuando se identifican y especifican clases
			- Todos los casos de uso en conjunto conforman el modelo de casos de uso que especifica la funcionalidad total de un sistema
			- El modelo de casos de uso va pasando a través de los flujos de trabajo y dirigiendo cada uno
			- Funcionan como un mecanismo de trazabilidad a través de cada modelo
				- *qué* corresponde a *qué*
			- ==Un CU especifica una secuencia de acciones, incluyendo variantes, que el sistema puede llevar  a cabo, y que producen un resutado observable de valor para un actor concreto.==
			-
		- ### Centrado en la arquitectura
			- La arquitectura nos muestra la forma que va a tener el sistema
			- Nos permite
				- Comprender el sistema
				  logseq.order-list-type:: number
				- Organizar el desarrollo
				  logseq.order-list-type:: number
				- Fomentar la reutilización
				  logseq.order-list-type:: number
				- Hacer evolución del sistema
				  logseq.order-list-type:: number
			- La arquitectura está condicioanda por los casos de uso que queremos que soporte el sistema
				- Hay casos de uso que tienen alto impacto arquitectónico
			- Por otro lado utilizamos el conocimiento de la arquitectura para realizar mejor la captura de requisitos
				- A partir de la arquitectura determinaremos qué casos de uso implmenetar primero para validar nuestra arquitectura (serán los de mayor impacto arquitectónico)
			- La arquitectura también influye o determina la realización de los casos de uso
		- ### Iterativo e incremental
			- Reduce los riesgos de costes a un solo incremento
			- Acelera el desarrollo
			- Enfoque en requerimientos mas realista
				- Mayor adaptación a los cambios
			- Cada iteración recorre una serie de flujos de trabajo
			- Al final de cada iteración se produce un incremento
				- Un incremento es la diferencia entre dos líneas base sucesivas
			- Cada iteración tiene todo lo qeu tiene un proyecto de desarrollo de sw
			- En las primeras iteraciones estarán mas activos los primeros flujos de trabajo, y está actividad se irá corriendo hacia los siguientes flujos de trabajo a medida que avancemos en el proyecto
			- En las primeras fases es donde más hincapie se hace en el manejo de riesgos
				- Se busca solventar la mayor cantidad de riesgos
			- También nos permite conseguir **interación contínua**
		- ### Fases
			- Dentro de cada iteración se sigue un mini modelo en cascada
			- **Inicio** --> alcanace y objetivos
				- Objetivos
					- Análisis de negocio
					- Identificación de riesgos
					- Posibles soluciones y arquitecturas
					- Establecer visión, alcance y plan inicial
					- Análisis de factbilidad --> decisión de si se sigue o no
			- **Eleboración** --> Arquitectura
				- Comprensíon del problema
				- Diseñar arquitectura adecuada
				- Plan de iteraciones
				- Eliminar riesgos (manejo de riesgos)
			- **Construcción** --> Capacidad operativa inicial
				- Desarrollar el producto
				- Implementar casos de uso
			- **Transición** --> Versión final
				- Fase beta en producción
					- Una vez conformes los usuarios, se distribuye el proyecto
				- Correcciones, adecuaciones y extensionhes
				- Entrenamiento a los usuarios
		- ### Flujos de trabajo
			- **Requerimientos**
				- Desarrollar un modelo de lssitema que se va a construir
					- Mediante la utiilzación de casos de uso
			- **Análisis**
				- Se ==analizan== los requisitos descritos en la captura de requisitos. Refinándolos y estructurándolos.
				- El objetivo es conseguir una comprensión mas precisa de los requisitos y una descripción de los mismos
				- Se hace uso del modelo de análisis
				- Modelo conceptual
				- Ya no es desde el punto de vista del usuario sino que se tiene una visión interna del sistema
				- Ya no se estructura por casos de uso sino por clases (de análisis) y paquetes
				- Define realizaciones de casos de uso
			- **Diseño**
				- Una entrada esencial es el modelo de análisis
				- Es un punto de partida para la implementación
				- Es mas formal y más caro de desarrollar que el modelo de análisis
				- Es específico de una implementación
				- Comprensión en profundidad de los aspectos relacionados con los requisitos no funcionales y restricciones
			- **Implementación**
				- Se empieza con resultado del diseño e implementamos el sistema en términos de componentes
				- asignar componentes (artefactos) a nodos
				- también se realizan las pruebas unitarias de lo que hayamos implementado
			- **Pruebas**
				- Se verifica lo realizado en la implementación probando cada construcción
				- Se reailizan pruebas de integración y puruebas de sistema
					- Las pruebas unitarias se realizan en la implementaciónl
				- Se diseñan e implementan los casos de pruebas
				- Se manejan los resultados de cada prueba
	- ## Agilidad
		- Es más una filosofía de vida
		- Es mas correcto decir "prácticas" mas que "metodologías"
		- Menos orientados a la documentación y mas enfocados al código
		- Orientados a las personas en vez de a los procesos
		- ### Valores
			- Software funcionando por sobre extensa documentación
			- Individuos e interacciones por sobre herramientas y proceso
			- Responder el cambio por sobre seguir un plan
			- Colaboración del cliente por sobre negociación contractual
		- ### Principios
			- satisfacer al cliente a través de la ==entrega temprana y contínua==
			- Cambio de requerimientos bienvenido
			- Construir alrededor de individuos motivados
			- Software funcionando es la primer medida de progreso
			- Simplicidad
		- ### Extreme Programming
			- ### Valores
				- Simplicidad
				- Retroalimentación
				- Comunicación
				- Coraje
				- Respeto
			- ### Actividades básicas
				- Diseñar
				- Programar
				- Escuchar
				- Probar
			- ### Prácticas
				- Semana de 40 horas
				- Metáfora
				- Pair programming
				- Collective ownership
				- El juego de la planificación
				- Refactorización
				- Integración contínua
- # Diseño de entradas y salidas
	- ## Objetivos del Diseño de salidas
		- Servir al propósito
		- Ajustarla al usuario
		- Entregar la cantidad apropiada de salida
		- Asegurar se que la salida esté donde se necesite
		- Proveer la salida en forma oportuna (en cuanto al tiempo)
		- Elegir el método de salida correcto
	- ## Tecnologías de salida
		- ![image.png](../assets/image_1753208336878_0.png)
		- ### Diseño de salida impresa
			- Detallados
			- Por excepciones
			- Sintetizados
		- ### Diseño de salida por pantalla
			- Es efímera
			- Puede estar orientada al usuario de una manera mas específica
			- **4 lineamientos para el diseño de pantallas**
				- Mantener la pantalla simplificada
				  logseq.order-list-type:: number
				- mantener la presentación consistenente
				  logseq.order-list-type:: number
				- Facilitar el movimiento del usuario entre la salida qu se muestra en la pantalla
				  logseq.order-list-type:: number
				- Crear una pantalla atractiva y agradable
				  logseq.order-list-type:: number
	- ## Diseño de entrada efectiva
		- ### 4 lineamientos para formularios bien diseñados
			- Fáciles de llenar
			  logseq.order-list-type:: number
			- Que cumplan con su propósito
			  logseq.order-list-type:: number
			- Que contribuyan a que sean rellenados con precisión
			  logseq.order-list-type:: number
			- Atractivos
			  logseq.order-list-type:: number
- # Diseño de interfaces gráficas
	- Subconjunto de un campo de estudio llamdo Interacción Humano-Computador (**HCI** en inglés)
		- Cómo las personas y las computadoras trabajan juntos
	- ## Elementos de una buena UI
		- Distribución
		  logseq.order-list-type:: number
			- Layouts y plantillas
		- Tipografía
		  logseq.order-list-type:: number
		- Jerarquía
		  logseq.order-list-type:: number
		- Legibilidad
		  logseq.order-list-type:: number
		- Aspectos estéticos
		  logseq.order-list-type:: number
	- ## Estilos de interacción
		- ### Línea de comnados
		- ### Selección de menú
		- ### Formularios de Entrada
		- ### Manipulación directa
			- **Tipos de manipulación directa**
				- Débil
				- Media
				- Fuerte
				- Inmersiva
		- ### Antropomórfico
		- ### Ventajas y desventajas de c/u
	- ## Manipulación directa
	- ## Elementos de la UI
		- Cuadros de texto
		- Casillas de verificación
		- Botones de opción
		- Cuadros de lista desplegable
		- Cuadros de diálogo con controlles en pestañas
		- Mapas de imagen
		- Áreas de texto
		- Botones de comando
	- ## 8 reglas de oro Shneiderman
		- **Esforzarse por la consistencia**
		  logseq.order-list-type:: number
		- **Buscar la usabilidad universal**
		  logseq.order-list-type:: number
		- **Ofrecer comentarios informativos**
		  logseq.order-list-type:: number
		- **Diseñar diálogos para producir un cierre**
		  logseq.order-list-type:: number
		- **Prevenir errores**
		  logseq.order-list-type:: number
		- **Permitir la reversión de acciones**
		  logseq.order-list-type:: number
		- **Mantener a los usuarios en control**
		  logseq.order-list-type:: number
		- **Reducir la carga de la memoria a corto plazo**
		  logseq.order-list-type:: number
	- ## Usabilidad
		- Es un atributo de la calidad
		- Evalúa cuan fácil es de usar una interfaz de ususario/
		- ### 5 componentes de calidad
			- Aprendizaje
			- Eficiencia
			- Memorability (recordar)
			- Errores
			- Satisfacción
		- ### Métricas de la usabilidad
			- **Porcentaje de trabajo completado**
			  logseq.order-list-type:: number
			- **Porcentaje de trabajo complletado por unidad de tiempo (velocidad)**
			  logseq.order-list-type:: number
			- **Relación entre éxitos y fracasos**
			  logseq.order-list-type:: number
			- **Tiempo dedicado a errores**
			  logseq.order-list-type:: number
			- **Porcentaje de número de errores**
			  logseq.order-list-type:: number
			- **Frecuencia de uso de la ayuda o la documentación**
			  logseq.order-list-type:: number
			- **Tiempo dedicado al uso de ayuda o documentación**
			  logseq.order-list-type:: number
			- logseq.order-list-type:: number
	- ## Experiencia de usuario
		- Son las percepciones y respuestas de una persona que resultan de luso de un producto, sistema o servicio
		- Abarca todos los aspectos de la interacción del ususario final con la empresa, sus servicios y productos
		- ### 7 facetas de experiencia de usuario (Peter Morville)
			- **Útil**
			  logseq.order-list-type:: number
			- **Usable**
			  logseq.order-list-type:: number
			- **Deseable**
			  logseq.order-list-type:: number
			- **Encontrable**
			  logseq.order-list-type:: number
			- **Creíble**
			  logseq.order-list-type:: number
			- **Accesible**
			  logseq.order-list-type:: number
			- **Valioso**
			  logseq.order-list-type:: number
		- ### Top 10 errores de diseño de interfaces
			- **Búsqueda deficiente**
			  logseq.order-list-type:: number
			- **PDF para lectura en línea**
			  logseq.order-list-type:: number
			- **No cambiar los colores de los links visitados**
			  logseq.order-list-type:: number
			- **Texto no explorable**
			  logseq.order-list-type:: number
			- **Tamaño fijo de fuente**
			  logseq.order-list-type:: number
			- **Títulos con poca visibilidad para los buscadores**
			  logseq.order-list-type:: number
			- **Algo que luzca como aviso**
			  logseq.order-list-type:: number
			- **Violar convenciones de diseño**
			  logseq.order-list-type:: number
			- **Abrir nuevas ventanas de exploración**
			  logseq.order-list-type:: number
			- **No contestar a las preguntas del usuario**
			  logseq.order-list-type:: number
	- ## Diseño de interfaces web
		- ### GUI vs Diseño de páginas web
			- Dispositivos
			- Foco de usuario
			- Elementos
			- Navegación
			- Tiempo de respuesta
			- Eficiencia en teareas
			- Seguridad
			- Fiabilidad
		- ### Principios de diseño de interfaz de usuario
			- **Accesibilidad**
				- Ser usables sin modificación por tantas personas como sea posibel
			- **Compatible**
				- Apropiado y compatible con las necesidades del usuario
			- **Consistencia**
				- Que las pantallas tengan coherencia entre ellas
			- **Control**
				- Que el usuario sea capaz de determinar qué hacer y cómo hacerlo
			- **Flexiblidad**
				- Responder a diferencias individuales de las diferentes personas
			- **Perdón**
				- Capacidad de tolerar errores humanos
- # Diseño estructurado
	- ## Estructura de programa
	- modularidad
	- Coplamiento y cohesión
	- fan-in y fan-out
-