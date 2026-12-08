---
aliases: ["ics/unidad 4/videos"]
materia: ICS
tags: ["ics"]
---

## Entendiendo testing ágil y el QA ágil

- El testing en el siglo XX fue muy complicado (época *pre-ágil*)
	- El que se dedicaba al testing era pq no puedo ser programador
	- Casi nadie se dedicaba a la calidad
- La agilidad es un camino (medio) no un fin
	- Ese fin es hacer un producto y proceso de calidad
- Se decía mucho "para qué voy a hacer calidad si nadie la paga?"
- Se pensaba que la calidad es un lujo
	- Esto se heredó de la producción en otras industrias en donde la calidad se agrega como última características cuando se cuenta con el capital suficiente
	- No fue muy buena la elección de esa palabra para el ámbito del sw. La gente interpreta que es algo que se puede saltear
- NO es cuestión de escelencia. Si lo tengo estoy bien y si no, estoy mal. Es blanco o negro
- Estamos en una época similar a al medicina hace varios siglos. La gente (el código) moría y nadie sabía por qué. Ahora se sabe que eran virus (falta de calidad)
	- La diferencia con la medicina es que el sw (los proyectos) no mueren. Nunca se comienzan de 0 por falta de calidad.
		- Se producen los "código zombies"
- Disminuía la calidad por falta de mantenibilidad y nadie entendía el por qué ni se encontraba la causalidad
	- Como se disminuía la productividad, se optaba por añadir mas gente al proyecto.
	- Como se tenía menos margen porque no se le subía el precio al cliente, se añadía gente mas barata. Gente que tenía menos calidad incorporada
	- Por lo que era un círculo vicioso

	  > [!question] Consideración
	  > Se relaciona con la Ley de Brooks (agregar gente a un proyecto atrasado lo atrasa más). Vale nombrarla para fijar el concepto.

- La agilidad no es solo incremental, en el sentido de que agrega constante funcionalidad al producto, sino que limpia constantemente el código para mejorar la calidad
- También era una cuestión de que en los 80 90 se ganaba mas plata haciendo sw sin calidad
	- Se ahorraba en el personal (y sucedía lo mencionado mas arriba)
	- Se fidelizaba mucho a los clientes porque se escribía tan mal el código que solo él que  escribió el código, podía tocarlo
		- Aumentaban las tarifas  justamente or eso
- En la agilidad los errores aparecen muy rápido
- Un equipo ágil es muy parecido a un equipo de futbol
	- Existe una persona con un rol (delantero) pero también puede ayuar en otras cosas si hace falta (bajar a defender)
	- Se le dan las directrices generales pero dentro de la cancha todos saben qué hacer (autoorganiados)
- *No estar en producción es gastar dinero sin hacer dinero* - Kent Beck
	- se refiere a que un código producido que no está en producción es inútil y no trae ningún beneficio
	- Por eso hay que agilizar al máximo el proceso de incluir nuevos cambios
	- De ahí nace el devOps, la integración contínua, etc
- En un equipo ágil no debe existir un Rambo (alguien que sea el único que sepa hacer algo y cada vez que se quiera hacer eso, se dependa de él)
- Además del *pair programming*, está el *pair review* (mas light), y el *mob programming* (todo el equipo programa en un solo monitor para entender cosas muy puntuales)
- Mas allá de cualquier certificación, la calidad es el código bien hecho, producto de un diseño bien hecho
	- Antes la calidad era solo papel

## Webcasto sobre Tecnologías y Herramientas de Calidad de sw

- Desde la perspectiva del producto:
	- La calidad o los requisitos de calidad están mas determinado por los requisitos no funcionales
- Desde la perspectiva del proceso
	- Aplicar buenas prácticas
	- Mejor planificación del proyecto
- La agilidad va muy de la mano con conseguir un producto de calidad
	- Estamos constantemente en contacto con nuestros clientes
	- Por lo tanto ellos mismos nos van transmitiendo sus necesidades de rendimiento, seguridad, usabilidad (requisitos no funcionales) a medida que avanza el proyecto
	- Además de las HU, es muy importante revisar los criterios de aceptación, ya que son en base a estos que se desarrollan los tests de aceptación (Acceptance Test Driven Development)
	- También entra en juego el DoD (definition of done) en donde también se puede especificar ciertos requisitos de calidad para que las historias realizadas deban cumplir ciertos requisitos
- Son muy útiles para incluir la calidad desde el minuto 0
- Los estándares (para los que se certifica) no son mas que buenas prácticas. No son leyes ni nada obligatorio
	- El seguir estándares se basa en seguir buenas prácticas ya probadas
- Una certificación, verifica (o certifica) que seguimos cierto estándar.
	- Para que la certifiación tenga valor, debe ser por un tercero y acreditado
	- Es una forma de asegurarles a nuestros clientes que nuestro producto o proceso es de calidad
	- Qué certificación busquemos (si de proceso o producto), dependerá de la naturaleza de neustra empresa y del interés de nuestros clientes
- Está cambiando el enfoque. Ahora el "departamento" o el encargado de la calidad, se encuentra dentro del mismo equipo ágil
- Se pueden testesar y hasta automatizar tests de aspectos o mas no funcionales como mantenibildiad, seguridad, etc
- Existen herramientas que permiten analizar código para determinar qué tanto cumplen con x estándar o indicadores de calidad
	- Por ejemplo en java existen estándares de Oracle
- Hay estándares que exigen que los tests se encuentren incluidos en el proceso de integración contínua
- El precio de la no calidad es la dificultad para seguir desarrollando
	- Puede ocurrir que la deuda técnica sea tan grande que se nos haga imposible agregar una funcionalidad mas a nuestro sistema
- Es muy importante reconocer nuestros requisitos de calidad
	- Ver los riesgos que puede suponer no cubrir esos requisitos de calidad
	- Por ejemplo si tenemos una app financiera en donde su fuerte no es la seguridad, de ser hackeada perderá toda credibilidad y nosotros todo el tiempo y dinero invertido en ella
- Ahora se está intentando, no solo alcanzar la calidad de producto y calidad de proceso, software sino también alcanzar calidad de producto y calidad de proceso, datos
	- Una de las características que se tienen en cuenta sobre la calidad de los datos, es la seguridad de los mismos
	- se incluye el concepto de *cyber-data* que es la cyberseguridad en los datos
- También intentar medir la calidad en cuanto a seguridad
- Hay herramientas que monitorean el uso de códido en producción y nos permiten ver qué partes del código se utilizan muy poco o directamente no se utilizan

> [!warning] Consideración
> Esta sección está duplicada: es idéntica a [[ICS - Webcast Tecnologías y herramientas de calidad de software]]. Conviene dejar una sola.

## moises - estándares y certificaciones

- La calidad del sw representa un 20% del presupuesto TI
- Para certificar o evaluar el software existen 2 dimensiones
	- Proceso
		- CMMI
		- Spice
		- ISO 33000
		- ISO/IEC 29110
		- ==Mejora de la calidad de los procesos de sw==
			- Modelo de referencia de procesos
				- Define el conjunto de prácticas que se pueden llevar a cabo
				- Nos dicen el *qué*. El *cómo* nos dice nuestra metodología
				- ISO/IEC 12207
				- CMMI-DEV/ACQ/SVC
				- COMPETISOFT
			1. Modelo de evaluación
				- Define el conjunto a actividades a realizar, para poder evaluar qué bien se están haciendo los procesos, definidos en el modelo de referencia de procesos (punto de arriba)
					- Un modelo de evaluación está relacionado con 1 o más modelos de referencia de procesos
				- ISO/IEC 15504
				- ISO/IEC 33000
				- SCAMPI

				  > [!question] Consideración
				  > SPICE e ISO/IEC 15504 son el mismo estándar y ISO/IEC 33000 lo reemplazó. Aparecen como si fueran tres cosas distintas (en "Proceso" y en "Modelo de evaluación"). Aclarar la relación; ver [[ICS - Mapa Pressman]].

		- Modelo de madurez de la inggeniería de sw
			- Lasm empresas van subiendo de nivel a medida que definen mas procesos
	1. Producto
		- CISQ
			- Herramienta: ==cast==
		- ISO 25000
			- ISO 25010
				- 8 características de calidad

				  > [!todo] Consideración
				  > Faltan listar las 8 características de ISO 25010: adecuación funcional, eficiencia de desempeño, compatibilidad, usabilidad, fiabilidad, seguridad, mantenibilidad y portabilidad.

			- ISO/IEC 25040
				- Proceso de evaluación
					1. Establecer requisitos de la evaluación
					2. Especificar la evaluación
					3. Diseñar la evaluación
					4. Ejecutar la evaluación
					5. Concluir la evaluación
		- Herramientas de medición:
			- ==Sonarqube==
			- ==Kiuwan==
		- Elementos para evAluación de calidad del producto sw
			- Modelo de calidad
			- Proceso de evaluación
			- Herramienta de soporte
- ![[ICS - Unidad 4 - Videos - 01.png]]
	- Las empesas recurren a consultores (externos o internos) que hacen uso de hyerramientas para asegurar la calidad del producto. Una vez que están seguros de la calidad de su producto, pueden presentarse a un tercero para que su calidad sea evaluada y luego otra organización emite una certificación.
	- La mayor ventaja de seguir estas buenas prácticas es la trazabilidad entre la calidad de procesos de desarrollo y la calidad del producto de sw
- Lo importante no es la certificación. Es seguir las buenas prácticas establecidas por estos estándares. La certificación es para además obtener un reconocimiento
