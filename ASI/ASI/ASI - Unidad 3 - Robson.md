---
aliases: ["asi/unidad 3 - seguridad/robson"]
materia: ASI
tags: ["asi"]
---

## Capitulo 13

### 3 aspectos del management responsable de SI

#### Punto de vista organizacional/técnico

> [!todo] Consideración
> Los puntos de vista organizacional/técnico y social/ético están vacíos (solo el judicial/legal tiene contenido). Completar; hay una aplicación a casos en [[ASI - Management seguro de SI-TI]].

#### Punto de vista social/ético

#### Punto de vista judicial/legal

- **Falla en la seguridad. pérdida en uno de los siguientes aspectos (o de todos)**
	1. Disponibilidad
	2. Integridad
	3. Confiabilidad (confidencialidad)

	   > [!warning] Consideración
	   > Confiabilidad (reliability) no es sinónimo de confidencialidad: la tríada clásica es disponibilidad, integridad y confidencialidad (más abajo figura "confidencialidad/seguridad"). Unificar el término. Además, este listado es la tríada general y está bajo el punto de vista judicial/legal: confirmar si pertenece a ese apartado o es introducción común a los tres.

### 4 etapas del *management* de la seguridad de los SI

#### Identificación de los riesgos

- En esta etapa se define
	- Fuentes de amenazas potenciales
	- Activos que son vulnerables a la pérdida
	- Ubicación de esos riesgos
- Tipos de amenaza
	- Físicas y lógicas
	- Deliberadas y accidentalees

#### Análisis de los riesgos

- Análisis de su impacto potencial
- *Pérdida esperada* = *pérdida potencial* x *frecuencia de pérdida*
- **Perdidas**
	- Todas las pérdidas se relacionan con los atributos de valor agregado de la información:
		1. pérdida de disponibildad
		2. Falla en la integridad/precisión
		3. Pérdida de confidencialidad/seguridad
	- Pérdidas primarias
		- Díficiles de cuantificar
	- Pérdidas secundarias
		- Consecuencias de las pérdidas primarias
		- Aún mas difíciles de cuantificar que las primaerias

#### Manejo de los riesgos

- **4 estrategias genéricas para el manejo del riesgo**
	1. Prevenir el riesgo
	2. Reducir el riesgo
	3. Asumir el riesgo
	4. Transferir el riesgo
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

			  > [!question] Consideración
			  > Afirmación general discutible: que las contramedidas físicas sean "menos efectivas" no vale siempre (control de acceso físico, protección del centro de datos y del personal son críticos; ver seguridad física y lógica en [[ASI - Unidad 3 - Auditoría - Videos]]). Precisar el criterio (costo/efectividad según el riesgo) o atribuirlo a Robson.

- La seguridad de los SI es un tema estratégico que atañe a toda la organización y que requiere participación activa de la gerencia senior.

#### Recuperación del desastre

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

		  > [!question] Consideración
		  > Equivale a la clasificación de sistemas por criticidad (críticos, vitales, sensibles, no críticos) de [[ASI - Unidad 3 - Lardent]], sección "Recuperación de desastres". Conviene enlazarlas y unificar criterios en lugar de duplicarlos.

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

  > [!question] Consideración
  > "Soluciones de mantenimiento" no es claro: el contenido describe sitios alternativos de recuperación. Emergencia equivale a un hot site, intermedias a un cold/warm site (centro vacío pero equipado) y móviles a sitios móviles. Aclarar estas equivalencias, y qué significan "respaldo o mantenimiento" y "tiempo de inhabilitación" (listados más arriba sin definir).

