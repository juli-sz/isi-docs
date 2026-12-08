---
aliases: ["video 2"]
materia: ICS
tags: ["ics"]
---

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

> [!question] Consideración
> No se entiende a qué se refiere "Son" (¿criterios de aceptación y DoD, o los estándares?). Aclarar el sujeto. Además, este webcast está duplicado en [[ICS - Unidad 4 - Videos]].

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
