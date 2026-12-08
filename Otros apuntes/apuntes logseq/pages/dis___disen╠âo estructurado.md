- Definición
	- El diseño estructurado busca organizar un sistema dividiéndolo en módulos con responsabilidades claras y definiendo cómo se comunican entre sí, para lograr sistemas más claros, mantenibles y modulares.
		- El diseño estructurado no le da el mismo significado a la palabra módulo, que los contextos en los que comúnmente la usamos hoy en día
	- Se utilizaba en los 70 y 80
	- Es previo a UML y la orientación a objetos
- Objetivos del diseño estructurado
	- Como objetivo general tiene formalizar el proceso de desarrollo de sw. Pasar de una práctica artesanal a una disciplina de la ingeniería.
	- Eficiencia 
	  logseq.order-list-type:: number
	- Mantenibiliada
	  logseq.order-list-type:: number
	- Modificalidad
	  logseq.order-list-type:: number
	- Flexibilidad
	  logseq.order-list-type:: number
	- Generalidad 
	  logseq.order-list-type:: number
		- Se refiere a poder hacer código que sea reutilizable y cubra varias situaciones
	- Utilidad
	  logseq.order-list-type:: number
- Principios del diseño estructurado
	- Refinamiento sucesivo
	  logseq.order-list-type:: number
	- Modularidad
	  logseq.order-list-type:: number
	- Arquitectura del software
	  logseq.order-list-type:: number
		- Estructura jerárquica de los módulos
		  logseq.order-list-type:: number
		- Estructura de datos
		  logseq.order-list-type:: number
	- Jerarquía de control --> qué modulo llama a quién
	  logseq.order-list-type:: number
	- Procedimiento del software
	  logseq.order-list-type:: number
	- Ocultamiento de la información
	  logseq.order-list-type:: number
		- Principio de caja negra
	- Particionamiento y Organización
	  logseq.order-list-type:: number
	- El concepto de cajas negras
	  logseq.order-list-type:: number
	- Manejo de la complejidad
	  logseq.order-list-type:: number
		- ![image.png](../assets/image_1753565293629_0.png)
		- Intramodular
		  logseq.order-list-type:: number
		- Intermodular
		  logseq.order-list-type:: number
- Diagramas
	- De flujo (visión algorítimica)
	  logseq.order-list-type:: number
		- Secuencia que realiza el programa a través del tiempo
	- estructurada (visión estructural)
	  logseq.order-list-type:: number
		- Modela la jerarquía de control
		- Existe un módulo raíz de cual dependen todos los demás
- Acoplamiento por contenido
	- Solapamiento parcial
	  logseq.order-list-type:: number
	- Inclusión lexicográfica
	  logseq.order-list-type:: number
- Niveles de cohesión
	- Casual
	  logseq.order-list-type:: number
	- Lógica
	  logseq.order-list-type:: number
	- Temporal
	  logseq.order-list-type:: number
	- De procedimiento
	  logseq.order-list-type:: number
	- De comunicación
	  logseq.order-list-type:: number
	- Secuencial
	  logseq.order-list-type:: number
	- Funcional
	  logseq.order-list-type:: number
- Heurística de diseño
	- Amplitud
	  logseq.order-list-type:: number
	- Profundidad
	  logseq.order-list-type:: number
- ![image.png](../assets/image_1753564333752_0.png)
- Estructuras balanceadas y desbalanceadas
	- Estructuras desbalanceadas
		- Estructuras ==*input-driven*==
			- Sistema entero predominantemente **eferente**
		- Estructuras ==*output-driven*==
			- Módulos **aferentes**
	- Estructuras balanceadas
		- Altamente factorizado
		- Las ramas aferentes y eferentes están balanceadas
		- Predomina la transformación
- Conexiones
	- Normales
	  logseq.order-list-type:: number
	- Patológicas
	  logseq.order-list-type:: number
		- Son los *go to*