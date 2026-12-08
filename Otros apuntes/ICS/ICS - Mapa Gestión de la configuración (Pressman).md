---
aliases: ["ics/mapa gestión de la config pressman"]
materia: ICS
tags: ["ics"]
mindmap-plugin: basic
---

- # Gestión de la configuración
- ## Actividad sombrilla
- ## Mejorar la facilidad con la que se gestionan los cambios y reducir el esfuerzo requerido para realizarlos
- ## Identifica, controla, audita  y reporta las modificaciones que ocurren inevitablemente dlurante el desarrollo del software y después de que se entrega a un cliente
- Se organiza de manera que permite un control ordenado del cambio
- ## Todos los productos de trabajo creados durante las fases de ingeniería de sw se vuelven parte de la configuración del software.
- ## Item de configuración de software (ICS)
- Toda o parte de un producto de trabajo, como un documento, una suite completa de caso de prueba o un componente de programa
- ## Proceso ACS
- 5 tareas ACS
	- Identificación
		- Identificar los cambios
	- Control de versión
		- Gestiona las versiones de los ICS y la general
		- 4 capacidades
			- Almacenar todos los objetos de configuración
			- Almacenar todas las versiones de un objeto de configuaricón
			- Recopilar todos los objetos de configuración relevantes y construir una versión específica del sw
			- Rastrear los conflictos asociados a cada objeto de configuración
				- Sub title
				- Sub title
				- Sub title
					- Sub title
						- Sub title
						- Sub title
						- Sub title
							- Sub title
							- Sub title
	- auditoría  de configuración
		- Garantizar que los cambios se hicieron correctamente y la configuración cumple con todos los requisitos
	- Reporte de estado (Contabilidad de Estado de Configuración - REC)
		- Reportar inforamción de los cambios y el estado de la configuración
- ## Elementos clave (según Susan Dart)
- Elementos componentes
- Elementos de proceso
	- Acciones y tareas para la gestión del cambio
- Elementos de contrucción
	- Herramientas que automatizan la construcción de sw, al asegurarse que se ensambló el conjunto adecuado de componentes validados
- Elementos humanos
	- Herramientas utilizados por el equipo para aplicar ACS
- ## Es el arte de coordinar el desarrollo de sw para minimizar la confusión
- ## NO es lo mismo que el apoyo al software
- ## También llamada gestión del cambio
- ## Conjunto de actividades diseñadas para administrar el cambio mediante la identificación de los productos de trabajo que es probable que cambien, el establecimiento de relaciones entre ellos, la definición de mecanismos para administrar diferentes versiones de cicohs productos de trabajo y el control de los cambios impuestos, así como la audioría y reporte cdelos cambios realizados
- ## El produco final es Un Plan de Administración de la Configuración del sw  que define la estrategia del proyecto para al gestión del cambio
- ## Los ítems que comprenden toda la información producida como parte del proceso de sw se llaman colectivamente configuración del software
- Programas de cómputo
	- Básicamente código entre otras cosas
- Productos de trabajo que describwen los programas de cómputo
	- Documentación y otros artefacts
- Datos o Contenido
	- Jsons, BD, etc
- ## 4 fuentes fundamentales de cambio
- Nuevas condiciones empresariales o de mercado
- Nuevas necesidades de los accionistas
- Reorganización o crecimiento/reducción de la empresa
- Restricciones presupuestales o de calendario
- ## Línea de referencia (línea base)
- Especificación o producto que se revisó formalmente y con el que se estuvo de acuerdo, que a partir de entonces sirve como base paa un mayor desarrollo y que puede cambiar sólo a través de procedimientos de control de cambio formal
	- Hito en el desarrollo de software
	- Se marca a lentregar yno o más ítems de configuración del sw que se aprobaron como consecuencia de una revisión técncica
- Cuando un miembro de una equipo quiere hacer una modificación a un ICS que se ha convertido en línea de referencia, se copia de la base de datos del proyecto (repositorio) en el espacio de trabajo privado
- ## Repositorio ACS
- Conjunto de mecanismos y estructuras de datos que permiten a un equipo de softwre administrar ele cambio en forma efectiva
- Metamodelo
	- Cómo se almacena la información
- ## Seguir la pista de todas las relaciones entre entidades y procesos empresariales
- ## Características ACS
- Versiones
- Rastreo de gependencia y gestión del cambio
- Rastreo de requerimientos
- Asdministración ade la configuración
- Ensayos de auditoría
- Sub title

> [!warning] Consideración
> Dice "5 tareas ACS" pero solo lista 4 (identificación, control de versión, auditoría y reporte de estado): falta el **control de cambios**, que es la tarea central de la gestión de la configuración. Además "rastrear los conflictos" corresponde al seguimiento de problemas/incidencias (issue tracking), no a conflictos de merge.

> [!todo] Consideración
> Hay ramas vacías ("Sub title") bajo el control de versión y al final del mapa, y "Elementos componentes" y "Características ACS" no tienen descripción. Ver [[ICS - Mapa Pressman]] (administración de la configuración como actividad sombrilla).
