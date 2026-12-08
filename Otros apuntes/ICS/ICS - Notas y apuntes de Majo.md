---
aliases: ["ics/notas apuntes majo"]
materia: ICS
tags: ["ics"]
---

## [[ICS - Historia de la ingeniería de software]]

### Década de los '50

- Se consideraba que el sw se podía desarrollar de la misma forma que el hw
- El costo del hw es mucho mayor que el del sw
- Los mismos ingenieros que desarrollaban el hardware eran quienes desarrollaban el software

### Década de los '60

- Se empieza a ver que el software no es lo mismo que el hardware
	- La principal diferencia es que es mucho más fácil de corregir
	- El sw no requiere de líneas de producción caras para realizar copias de producto
	- El sw no se desgasta por lo que se estimaba su confiabilidad y de manera imperfecta usando modelos de hw
- "Códigos espagueti"
- Enfoque *code and fix*
	- Diseñar el sistema y codificar sin mucho análisis o planificación previa
- IBM empezada a brindar servicios
- **Mejor infraestructura**
	- sistemas operativos de mainframe
		- Lenguajes de alto nivel como FORTRAN o COBOL
- Pequeñas aplicaciones
- Establecimiento de departamentos de ciencias de la computación e informática en universdades. con énfasis creciente en el software
- Comienzo de empresas de desarrollo con fines de lucro
- Gran brecha entre las necesidades de esos sistemas y las capacidades para realizarlos
	- En el 68 y 69 hubo una dos conferencias sobre la "crisis de software" y se brindó'una base sólida del estado de la práctica de la ingeniería de sw que la industria y organizaciones podían usar como base para determinar y desarrollar mejoras.

### Década de los '70

- Formalidad y procesos en cascada
- Se empezó a tomar lo mejor de la ingeniería en hw de los años '50 con técnicas orientadas al sw.
- Empiezan a aparecer los conceptos de **reutilización** y **arquitectura de sw**
- Programación estructurada
	- Métodos formales
	- Combinación técnicas y métodos de gestión
- Principios de modularidad
	- Conceptos de **acoplamiento** y **cohesión**
	- Técnicas de ocultamiento de información
	- datos abstractos
- Diseño estructurado
- A fines de la década el modelo de cascada y la formalidad empezaron a causar problemas
	- Era muy intenso, costoso y laborioso
- ==Crisis del sosftware:== fue un problema en donde no se sabía decir o cumplir con exactitud os requerimientos que se daba. Programar y corregir el código hasta que este se volvía inmanejable, y estimar los costos del mismo de manera errónea
	- Dificultades del desarrollo de frente al rápido crecimiento de la demanda por sw
	- Algunos síntomas fueron:
		1. Baja calidad del sw
		2. Tiempo y presupuesto excedido
		3. Confiabilidad cuestionable
		4. Altos requerimientos de personal para desarrollo y mantenimiento

### Década de los '80

- Se empezó a buscar soluciones para los problemas de los -90
	- Mejorar la productividad y la escalabilidad de la ingeniería de sw
- Se llegó a que se podrían reducir los costos invirtiendo en formación del personal, procesos, método, herramientas y reutilización de activos
- Los procesos de sofware mejorados contribuyeron a aumentos significativos en al productividad.
	- Sistemas expertos
	- Lenguajes de muy alto nivel
	- Poderosas estaciones de trabajo
	- Programación visual
- Reutilización de softwaere
- Auge de la programación orientaada a objeto
	- UML
	- Patrones de diseño
	- Arquitecturas de softwaer
- Desarrollo en modelo espiral
- Open Source
	- COmienaza el desarrollo de de código abierto
	- Surge Linux
- *Chaos Report*
	- Fue una investigación sobre por qué fracasaban los proyectos de sw
	- Su validez fue muy custionada
	- Muy criticado en la comunidad de sw

> [!warning] Consideración
> Duplicación y desorden: los ítems desde "Auge de la programación orientada a objeto" hasta "Chaos Report" aparecen acá, en la década del '80, y se repiten idénticos en la del '90. Pertenecen al '90 (ver [[ICS - Historia de la ingeniería de software]]).

### Década de los '90

- Auge de la programación orientada a objeto
- UML
- Patrones de diseño
- Arquitecturas de softwaer
- Desarrollo en modelo espiral
- Open Source
	- COmienaza el desarrollo de de código abierto
	- Surge Linux
- *Chaos Report*
	- Fue una investigación sobre por qué fracasaban los proyectos de sw
	- Su validez fue muy custionada
	- Muy criticado en la comunidad de sw

### Década de los '00

- Métodos ágiles
	- El más aceptado fue XP
	- Se define el manifiesto ágil
- Ingeniería de sw basada en el valor
	- La prioridad de los usuarios era mejorar la usabilidad y la relación costo-beneficio, a partir de una desarrollo incremental.
	- Tener tecnología que se adapte a las personas y no viceversa
- Programación orientada a componentes
- Desarrollo orientado a modelos

### Década de los '10

- Globalización
- Sistemas de sistemas
- Dinámica de trabajo
- Integración de sistemas
- Entrega contínua
- Mayor integración entre la ingeniería de software y la ingeniería de sistemas
- Se siguió avanzando en la implementación de metodologías ágiles , priorizando la entrega contínua y la mejora contínua

### Enfoque multicapas

- Cualquier proceso o cualquier desarrollo debe estar enfocado desde el punto de vista de la calidad

#### **Proceso**

- Define una estructura que debe establecerse pasra la obtención eficaz de tecnología de ingeniería de sosftware
- Conjunto de actividades para desarrollar el sw
- ==Definición Pressmann== conjunto de actividades, acciones y tareas que se ejecutan cuando va a crearse algún producto del trabajo
- **Actividad**
	- Busca lograr un objetivo amplio
	- Se desarrolla sin importar el dominio de la aplicación o tamaño del proyecto
	- Comunes a todos los proceso
- **Acción**
	- Conjunto de tareas que producen un producto
- **Tarea**
	- Objetivo pequeño pero bien definido.
	- Produce un resultado tangible
- El proceso  **no** es una prescripción rígida de cómo elaborar sw de cómputo. Por el contrario, es un enfoque adaptable que permite que las personas que hacen el trabajo busquen y elijan el conjunto apropiado de acciones y tareas para el trabajo
- **Modelos de procesos**
	- El proceso me define el ==QUÉ== debo hacer para desarrollar y mantener sw. El modelo de proceso me define el ==CÓMO== lo voy a hacer.
	- Es la implementación del proceso. Especifican las fases del proceso y el orden en el que se llevan a cabo
	- **Modelos predictivos**
		- Es posible identificar las variables de un proyecto y predecir su comportamiento
		- Entradas y salidas esperadas
		- Cada etapa intenta predecir lo que va a pasar en la siguiente
		- Se basan en la idea de que todo es predecible
		- Similar a una línea de producción
		- Útiles para entornos en donde los requerimientos practicamente no mutan
	- **Modelos empíricos**
		- Constantemete se miden los resultados y se adaptan los cambios a ellos
		- A  medida que se obtiene el *feedback* del cliente, se adapta el comportamiento del sistema
		- Se basan en la #idea de que los requerimientos evolucionan constantemente
	- Actividades sombrilla: se desarrollan a lo largo de todo el proyecto y durante todas las actividades estructurales. Seguimiento y control del proyecto, administración de riesgos, aseguramiento de la calidad, administración de la configuración, revisiones técnicas, etc.
	- **Flujos de trabajo**
		1. Flujo de proceso lineal
		2. Flujo de proceso iterativo
			- Repite una o más de las actividades antes de pasar a la siguiente
		3. Flujo de proceso evolutivo
			- Realiza las actividades de forma "circular"
			- Cada circuito lleva a una versión mas completa

		   > [!todo] Consideración
		   > Falta el flujo de proceso paralelo (Pressman define 4 flujos: lineal, iterativo, evolutivo y paralelo), que se menciona más abajo en el modelo incremental. Ver [[ICS - Mapa Pressman]].

	- Modelos del proceso prescriptivos
		1. Modelo cascada o secuencial
		2. Modelo incremental
			- Combina elementos de los flujos de proceso lineal y paralelo.
			- Primer modelo con parte empírica y predictiva
			- Me centro en un módulo, hago todo el poceso (en donde aplico el modelo de cascada), y al finalizarlo entrego el incremento al cliente
			- Secuencias lineales de forma escalonada
			- Los incrementos están bien planificados desde el principios.
				- Es como que se planifica entregar el sistema en "cuotas", pero sigue sin ser demasiado flexible en cuanto a los cambios en los requerimientos
				- Es iterativo en su construcción pero no en su diseño
			1. Modelo evolutivos
				- Sigue siendo incremental, pero permite que los requisitos cambien y evolucionen en base al feedback del cliente. Cada versión se construye en base a eso
				1. Modelo prototipado
				2. Modelo en espiral
					- Es un modelo evolutivo mas formal y estructurado en cuanto a las actividades que se tiene por cada iteración
					- Pone un fuerte énfasis en el análisis de riesgos
						- Se dice que está impulsado por el riesgo
					- Dos características
						1. Enfoque cíclico
						2. Puntos de referencia de anclaje puntual
			2. Modelo concurrente
				- Permite que un equipo de sw represente elementos iteraticos y concurrentes de cualquiera de los modelos de proceso descritos
				- Define una serie de eventos que desencadenan transiciones de un estado a otro para cada una de las actividades, accioneso tareas de la ing. de sw. Define una red del proceso
			3. Modelo por subproyectos
				- Tengo varios equipos trabajando en distintas módulos (totalmente independientes) de manera paralela. Se raliza cada subproyecto y luego se integran cada parte para formar el sistema.
				- **RAD** *rapid application development*
	- **RUP - Proceso Unificado de sw**
		- Iterativo e incremental

#### **Métodos**

- Proporcionan la experiencia técnica para elaborar sw
- Conjunto amplio de tareas, como comunicación, análisis de requerimientos, modelación del diseño, construcción, pruebas y apoyo
- Métodos clásicos (prescriptivos)
	- Más reglas
- Métodos ágiles
	- Empíricos
	- Menos reglas
- Ayudan a implementar los procesos. Guía de acrtividades, orden en el que se realizarán y quienes las harán

#### **Herramientas**

- Apoyo automatizado o semi automatizado para el proceso y los métodos
- Disciplinas de las ing. de sw
	1. Técnicas
		- Desarrollo de sw
		- Herramientas
		- Entornos que me ayudan a desarrollar el sw
	2. Gestión
		- Involucrado todo el equipo o directivo
		- Gestión y control de proyectos
		- Definir los pasos a realizar
	3. Soporte
		- Dar soporte desde el punto de vista  del equipo y del sistema una vez q esté instalado

### Gestión de proyectos

- Es la planificación, supervisión y control del personal, el proceso y los eventos que ocurren mientras el sw evoluciona desde una idea preliminar hasta una implementación operativa.
- **Las 4P**
	1. **Persona**
		- Es la más dificil de controlar
		- ==CMMI-SW== --> estándar  qeu als empresas deben cumplir para certificar calidad

		  > [!warning] Consideración
		  > Dudoso: en la dimensión "persona" Pressman cita el **People-CMM** (madurez de capacidades del personal; ver [[ICS - Mapa Pressman]]). CMMI es un modelo de madurez de procesos y no es obligatorio ("deben cumplir"): se evalúa (SCAMPI), no es una ley (ver [[ICS - Webcast Tecnologías y herramientas de calidad de software]]).

		- Participantes
			1. Gerentes ejecutivos
				- Definen cuestiones empresariales pertinentes en el proyecto
			2. Gerentes de proyectos (técnicos)
				- Deben planificar, motivar, organizar y controlar a los profesionales que hacen el trabajo de sw.
			3. Profesionales
				- Aportan habilidades y conocimiento técnico
			4. Clientes
				- Especifican los requerimientos para el sw
			5. Usuarios
				- Interactuan con el sistema entregado
		- **Organigramas del equipo**
			- **Descentralizado democrático (DD)**
				- ![[ICS - Notas y apuntes de Majo - 01.png]]
				- Sin líder de grupo permanente. Se nombra en función de la tarea
				- Decisiones por consenso
				- Comunicación horizontal
			- **Descentralizado controlado (DC)**
				- ![[ICS - Notas y apuntes de Majo - 02.png]]
				- Líder de grupo permanente, jefes secundarios en subtareas
				- Subtareas asignadas por el líder
				- Comunicación horizontal entre subgrupos e individuos
				- Comunicación vertical en la jerarquiá de control
			- **Centralizado controlado (CC)**
				- ![[ICS - Notas y apuntes de Majo - 03.png]]
				- Líder de grupo permanente. Resolución de problemas de lato nivel y coordinación interna
				- Comunicación vertical
				- Menos comunicación
		- **Paradigams de organización de equipos**
			1. Paradigma cerrado
				- Jerarquiá tradicional. Similar a CC
			2. Paradigma aleatorio
				- Estructura libre
				- Depende de la iniciativa de las personas innovación y avances tecnológicos.
				- Problemas con rendimiento ordenado
			3. Paradigma abierto.
				- Estructura con controles del primero e innovación del segundo.
				- Comunicación y toma de decisiones consensuadas
			4. Paradigma sincronizado
				- Partición natural de un problema
				- Se divide el equipo para trabajar en esas partes
				- Poca comunicación entre los subequipos
		- Appelo dice que mas allá de la estructura, lo que importa son las personas que conforman el equipo y la confianza que exista en el mismo. La estructura se adapta a las personas.
		- Prácticas de equipos de alto rendimiento
			1. buscan a los miembros mas adecuados, los retienen y motivan
			2. Trabajan en un entorno de productividad
			3. Conocen el impacto de la NO calidad. El equipo debe ser maduro técnicamente
			4. Equipos pequeños
			5. Equipos multifuncionales
			6. Equipos autoorganizados
	2. **Proceso**
		- El proceso condiciona la manera de gestionar el proyecto y va a condicionar la manera en al cual voy a construir el producto
			- Todo gira en torno al proyecto
	3. **Producto**
		- Debo determinar el ámbito. Definir qué quiero lograr con el producto. Qué voy a hacer y qué no.
		1. Contexto: conocer qué otro sistema estará involucrado. Si voy a necesitar conectarme con sistemas externos
		2. Información: de entrada y salida
		3. Conjunto de funcionalidad
		4. Rendimiento: si voy a tener alguna necesidad especial con respecto al rendimiento.
	4. **Proyecto**
		- En un proyecto estamos obligados a controlar estas 4 variables
			1. Costo
			2. Tiempo
			3. Calidad
			4. Alcance
		- **Curva de Boehm**

		  > [!todo] Consideración
		  > Solo está el título. Falta explicar qué muestra: el costo de corregir un error crece de forma exponencial a medida que avanza la fase del proyecto en que se detecta.

- Características de los equipos ágiles
	1. Multifuncionales
	2. Autogestionados
	3. Pequeños
