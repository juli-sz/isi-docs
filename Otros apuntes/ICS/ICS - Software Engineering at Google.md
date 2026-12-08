---
aliases: ["ics/Ing de sw Google"]
materia: ICS
tags: ["ics"]
---

## Capitulo 1 - qué es la ingeniería de software?

- 3 diferencias críticas con la programación
	1. En la IS tenemos que estar mas conscientes sobre el paso del tiempo y la eventual necesidad de cambio
	2. Necesitamos estar mas conscientes sobre la escala y la eficiencia
		- Tanto para el software que producimos como para la empresa que lo está produciendo
	3. Como ingenieros de software se nos pide que hagamos decisiones mas complejas y arriesgadas. A menudo con estimaciones imprecisas sobre tiempo y crecimiento.
- "*La ingeniería se sw es programación integrada sobre el tiempo*"
- Las actividades de la programación son desarrollo mientras que las de la is son desarrollo, modificación, mantenimiento
- Cuando sos fundamentalmente incapaz de reaccionar al cambio de la tecnología subyacente o en la dirección del producto, estás realizando una apuesta muy riesgosa en la esperanza de que dicho cambio nunca se torne crítico
- Dos dimensiones
	- **Tiempo y cambio**
		- Cuando la duración de un proyecto empieza a ser de décadas, la necesidad de actualización y mantenimiento crece exponencialmente
		- Para cualquier proyecto que no fue planeado para actualizaciones desde el inicio, esa transición es bastante dolorosa por 3 razones
			1. Estás realizando una tarea que nunca fue hecha para este proyecto
			2. Los ingenieros tratando de hacer la actualización son menos probable de tner experiencia en este tipo de tareas
			3. El tamaño de la actualización generalmente es mas grande de lo usual, ya que se hace años de actualización de una
		- **Ley de Hyrum**: Eso funciona vs es mantenible
			- Con un número suficiente de usuarios de una API, no importa lo que promete en el contrato: alguien depende de todos los comportamientos observables de su sistema.
			- Quiere decir que si algo es útil para un numero significativo de personas, alguien intentará hacerlo e forma mas fácil para todos

			  > [!warning] Consideración
			  > Interpretación incorrecta de la Ley de Hyrum: no habla de que alguien lo vuelva más fácil, sino de que, con suficientes usuarios, alguien dependerá de cualquier comportamiento observable (documentado o no), así que cualquier cambio puede romper a alguien.

			- También otra forma de verlo es que a medida que nuestra API tenga mas usuarios, cualquier cambio que hagamos en ellas, afectara a ellos usuarios y habrá que tener eso en cuenta a la hora de hacer los cambio
			- Se la nombra acá como para tener en cuenta que desde un inicio hay que tener en cuenta todo el tiempo de vida de nuestro sistema y las consecuencias de no planificar bien los cambios n''
		- "*Para la mayoría de los proyectos, con un período de tiempo lo suficientemente largo, todo puede llegar a necesitar ser cambiado*"
		- El cambio no es inherentemente bueno. pero aún así debemos ser capaces de cambiar de ser necesario.
	- **Escala y eficiencia**
		- Así como el software en sí necesita escalar con recursos tradicionales, el desarrollo de ese software también necesita escalar, tanto en térmnos de tiempo humano involucrado, como de los recursos de cómputo que alimentan  el flujo de trabajo del desarrollo.
		- Factores que afectan la flexibilidad de una base de código
			1. Expertos
			2. Estabilidad
			3. Conformidad
			4. familiaridad
			5. Políticas
	- La meta es un consenso, no unanimidad
	- ==Paradoja de Jevons:== el consumo de un recurso puede aumentar como respuesta a una mayor eficiencia en su uso
- Programar es el acto inmediato de producir código. Ingeniería de software  es un conjunto de políticas, prácticas y herramientas que son necesarias para hacer ese código útil por el tiempo que necesite ser usado y permbitiendo colaboración en el equipo.

## Capitulo 16 - control de versiones

- Aunque implica una cierta sobrecarga, el valor que proporciona (incluida la reducción de riesgos) justifica ampliamente su uso, incluso en proyectos pequeños que duran solo uno o dos días.
- **Administración de sucursales (Branch management)**
	- Enrealidad está mal la traducción. Sería adminsitración de ramas.
	- **Monorepo**
		- Único repositorio monolítico que contiene la mayor parte del código de la empresa.
		- Facilita la consistencia en als herramientas , técnicas y bibliotecas utilizadas a través del código.
		- Facilita la búsqueda de código (cose search) en toda la base de código.
- **Desarrolo basado en troncales (trunk-based development)**
	- Ramas de desarrollo mínimas o de muy corta duración.
	- Las **ramas de lanzamiento** (*realease*) pueden ser utilizxadas para representar el seleccionar correcciones críticas sobre el tronco
- **Análisis estático (tricoder)**
	- Es como un linter pero mas potente y con otras funcionalidades.
- **Pruebas**
	- Unitarias y de integración
	- Principio DAMP (Descriptive and MEaningful Phrases)
- **Code search (Kythe)**
	- Facilita la comprensión de la base de  código al buscar definiciones y referencias.
- **Revisión de código (Critique)**
- **Cambios a gran escala (LSC - Large-Scale Changes)**

> [!question] Consideración
> Revisión de código (Critique) y LSC quedaron solo con el título. Además, análisis estático, pruebas, code search y revisión de código son de otros capítulos del libro, no del Capítulo 16 (control de versiones): conviene separarlos por capítulo.

- **VCS centralizados:**
	- Subversion, RCS
	- Antes se usaban mas
	- Lo implementa google para su uso interno

	  > [!question] Consideración
	  > Ambiguo: aclarar qué implementa Google (su sistema centralizado interno, Piper, sobre un monorepo) y cuál es el sentido de "lo implementa" en un ítem sobre VCS centralizados.

	- En las primeras versiones se bloqueaba y evitaba múltiples ediciones simultáneas.
	- Todo el repositorio se encuentra en un servidor central
	- Necesitas estar conectado al servidor para hacer cambios
- **VCS distribuidos:**
	- git, mercurial, fossil
	- Cada desarrollador tiene una copia completa del proyecto y de todo su historial en su máquina local
	- Podés hacer cambios offlne porque todo está en tu máquina
	- Como todos tienen una copia, es mucho mas dificil perder la historia
	- Mucho mas flexible
		- Funciona bien cuando las organizaciones y sus fuentes de la vedad son jerárquicas (e invisibles para quienes está fuera de la organización); ese es quizá el efecto más útil en la práctica del modelo DVCS
- **Única "Fuente de la Verdad"**
	- En un VCS centralizado es mucho mas fácil determinar la única fuetne de la verdad porque va a ser la versión mas reciente.
	- En un VCS distribuido esto distinción se dificulta un poco mas por lo que se deben establecer políticas de cuál será la rama que se va a tomar como única fuente de la verdad (rama de producción)
		- Esto quiere decir que no todo el mundo (dentro de la organización) tiene por qué ver toco. Y desde fuera solo se ve el reopassitorio público oficial, no todo el ecosistema interno de coias, pruebas, ramas privadas, etc.
- Además de toda la tecnología detrás del control de versiones, existe una cantidad casi igual de políticas y convención de uso que van de la mano.
- Cualquier trabajo en proceso es una divergencia inherente y es equivalente a una nueva rama.
	- Todo esto lleva a evitar las ramas de larga duración para que no se acumulen grandes cambios ni muchas ramas
