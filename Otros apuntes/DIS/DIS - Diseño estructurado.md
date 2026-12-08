---
aliases: ["dis/diseño estructurado"]
materia: DIS
tags: ["dis"]
---

- Definición
	- El diseño estructurado busca organizar un sistema dividiéndolo en módulos con responsabilidades claras y definiendo cómo se comunican entre sí, para lograr sistemas más claros, mantenibles y modulares.
		- El diseño estructurado no le da el mismo significado a la palabra módulo, que los contextos en los que comúnmente la usamos hoy en día
	- Se utilizaba en los 70 y 80
	- Es previo a UML y la orientación a objetos
- Objetivos del diseño estructurado
	- Como objetivo general tiene formalizar el proceso de desarrollo de sw. Pasar de una práctica artesanal a una disciplina de la ingeniería.
	1. Eficiencia
	2. Mantenibiliada
	3. Modificalidad
	4. Flexibilidad
	5. Generalidad
		- Se refiere a poder hacer código que sea reutilizable y cubra varias situaciones
	6. Utilidad
- Principios del diseño estructurado
	1. Refinamiento sucesivo
	2. Modularidad
	3. Arquitectura del software
		1. Estructura jerárquica de los módulos
		2. Estructura de datos
	4. Jerarquía de control --> qué modulo llama a quién
	5. Procedimiento del software
	6. Ocultamiento de la información
		- Principio de caja negra
	7. Particionamiento y Organización
	8. El concepto de cajas negras

	   > [!question] Consideración
	   > Se solapa con el punto 6 (ocultamiento de la información / principio de caja negra): parece el mismo principio listado dos veces. Aclarar si son distintos o unificar.

	9. Manejo de la complejidad
		- ![[DIS - Diseño estructurado - 01.png]]
		1. Intramodular
		2. Intermodular
- Diagramas
	1. De flujo (visión algorítimica)
		- Secuencia que realiza el programa a través del tiempo
	2. estructurada (visión estructural)
		- Modela la jerarquía de control
		- Existe un módulo raíz de cual dependen todos los demás
- Acoplamiento por contenido
	1. Solapamiento parcial
	2. Inclusión lexicográfica

	   > [!todo] Consideración
	   > Solo se desarrolla el acoplamiento por contenido (el más fuerte). Faltan los demás tipos (común, externo, de control, de marca/sello, de datos) y sin ellos la lista de niveles de cohesión queda sin su contraparte; ver también "Coplamiento y cohesión" en [[DIS - Apunte de Feli]].

- Niveles de cohesión
	1. Casual
	2. Lógica
	3. Temporal
	4. De procedimiento
	5. De comunicación
	6. Secuencial
	7. Funcional
- Heurística de diseño
	1. Amplitud
	2. Profundidad

	   > [!question] Consideración
	   > Sin definir. [[DIS - Apunte de Feli]] menciona fan-in y fan-out como parte del diseño estructurado: aclarar la relación con amplitud y profundidad (la amplitud suele asociarse al fan-out).

- ![[DIS - Diseño estructurado - 02.png]]
- Estructuras balanceadas y desbalanceadas
	- Estructuras desbalanceadas
		- Estructuras ==*input-driven*==
			- Sistema entero predominantemente **eferente**
		- Estructuras ==*output-driven*==
			- Módulos **aferentes**

			  > [!warning] Consideración
			  > Parece invertido: las ramas aferentes son las de entrada y las eferentes las de salida, así que *input-driven* debería predominar en aferentes y *output-driven* en eferentes. Verificar contra el material de la cátedra.

	- Estructuras balanceadas
		- Altamente factorizado
		- Las ramas aferentes y eferentes están balanceadas
		- Predomina la transformación
- Conexiones
	1. Normales
	2. Patológicas
		- Son los *go to*
