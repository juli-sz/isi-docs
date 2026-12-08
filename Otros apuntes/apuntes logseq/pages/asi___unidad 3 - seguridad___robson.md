# Capitulo 13
	- ## 3 aspectos del management responsable de SI
		- ### Punto de vista organizacional/técnico
		- ### Punto de vista social/ético
		- ### Punto de vista judicial/legal
	- **Falla en la seguridad. pérdida en uno de los siguientes aspectos (o de todos)**
		- Disponibilidad
		  logseq.order-list-type:: number
		- Integridad
		  logseq.order-list-type:: number
		- Confiabilidad (confidencialidad)
		  logseq.order-list-type:: number
	- ## 4 etapas del *management* de la seguridad de los SI
		- ### Identificación de los riesgos
			- En esta etapa se define
				- Fuentes de amenazas potenciales
				- Activos que son vulnerables a la pérdida
				- Ubicación de esos riesgos
			- Tipos de amenaza
				- Físicas y lógicas
				- Deliberadas y accidentalees
		- ### Análisis de los riesgos
			- Análisis de su impacto potencial
			- *Pérdida esperada* = *pérdida potencial* x *frecuencia de pérdida*
			- **Perdidas**
				- Todas las pérdidas se relacionan con los atributos de valor agregado de la información:
					- pérdida de disponibildad
					  logseq.order-list-type:: number
					- Falla en la integridad/precisión
					  logseq.order-list-type:: number
					- Pérdida de confidencialidad/seguridad
					  logseq.order-list-type:: number
				- Pérdidas primarias
					- Díficiles de cuantificar
				- Pérdidas secundarias
					- Consecuencias de las pérdidas primarias
					- Aún mas difíciles de cuantificar que las primaerias
		- ### Manejo de los riesgos
			- **4 estrategias genéricas para el manejo del riesgo**
				- Prevenir el riesgo
				  logseq.order-list-type:: number
				- Reducir el riesgo
				  logseq.order-list-type:: number
				- Asumir el riesgo
				  logseq.order-list-type:: number
				- Transferir el riesgo
				  logseq.order-list-type:: number
					- Apropiada para las amenazas de alto costo y baja probabilidad
			- **Ley de disminución de ganancias** --> mientras más alto sea el nivel *actual* de seguridad, mas costará el próximo paso
			- **Controles y contramedidas**
				- Las estrategias de manejo de riesgo se implementan a través de controles y contramedidas
					- ==Pertenecen a las estrategias de prevención y reducción==
					- **Dos tipos de control**
						- contramedidas generales
							- para todas las actividades
						- controles de aplicacion
							- Área específica
						- Ambos conforman la ==**política de seguridad**==
				- **Factores de los SI que influyen en llos cont4roles**
					- *Plataforma de hardware*
						- Tipo y cantidad de controles disponibles
					- *Grado de distribución*
						- Énfasis de los controles requeridos
					- *Integración de la infraestructura*
						- Naturaleza de las amenazas
				- **Líneas de defensa de los controles y contra medidas**
					- Primera línea de defensa --> prevención
					- Segunda línea de defensa --> detección
					- Tercera línea de defensa --> recuperación
				- Al igual que las amenazas, las contramedidas seleccionadas pueden ser
					- *lógicas*
						- Son las medidas adoptadas para asegurarse de que el desarrollo, la integridad de los datos y las operaciones continúen sin tropiezos.
					- *Físicas*
						- Generan mas costos, son menos efectivas y más propensas a producir resentimiento
						- Su uso debe ser cuidadosamente evaluado
			- La seguridad de los SI es un tema estratégico que atañe a toda la organización y que requiere participación activa de la gerencia senior.
		- ### Recuperación del desastre
			- **Planificación de contingencias**
				- Primera etapa
					- Incerementar la seguridad, minimizar los daños y facilitar el regreso al trabajo
				- Segunda etapa
					- Minimizar los efectos segundarios del desastre.
				- Términos relacionados con estas etapas
					- Tiempo de inhabilitación
					- Respaldo o mantenimiento
					- Reinstalación
				- Por supuesto el management de riesgo busca prevenir los casos en que esto es posible, pero también debe prepararse para lo desastres.
				- El primer paso de toda planificación de contingencias consiste en clasificar los sistemas y las aplicaciones de acuerdo con la necesidad de las operaciones empresariales.
					- **Cronograma de prioridades**
					- Los esfuerzos se canalizan del modo mas productivo
			- ==Soluciones de mantenimietno==
				- ***Soluciones de emergencia***
					- Todo lo que posibilita el funcionamiento de los SI ya está instalado
					- Operatividad inmediata, siempre que se cuente con backup de datos
				- ***Instalaciones intermedias***
					- Centro de datos vacío pero equipado
					- Propósitos generales
					- Menos costoso
					- Preparación post-desastre
				- ***Instalaciones móviles***
					- Vehículos o edificaciones prefabricadas, semi-móviles
					- Rapidamente compartidas