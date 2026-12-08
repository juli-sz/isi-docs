---
aliases: ["iop/Programación geométrica"]
materia: IOP
tags: ["iop"]
---

- Generalmente son problemas de dimensiones físicash
- Es un tipo de problema de optimización no linear cuyo objetivo y restricciones tienen una forma particular
- Las variables de desición tienen que ser estrictamente positivas (xi > 0)
- La función objetivo y las inecuaciones están conformadas or monomios y posymoniales
	- En el contexto de la PG, un monomio es definido como:
		- ![[IOP - Programación geométrica - 01.png]]
		- Donde
			1. C es una constante positiva
			2. xi...n son variables de decisión
			3. a1...n son exponentes reales
	- ![[IOP - Programación geométrica - 02.png]]
		- La función objetivo debe ser un posimonial y debe ser minimizada
		- Las restricciones de igualdades, solo pueden tener la forma de un monomio igual a 1
		- Las restricciones de desigualdades, solo pueden tener la forma de un posimonial menor o igual a 1.
		- Podemos tener restricciones que naturalmente tengan otra forma y utilizando métodos algebraicos, darle las formas necesarias para que se pueda plantear como un problema de programación geométrica
- El secreto de resolver problemas de programación geométrica de manera eficienta está en convertirlos a un problema de optimización no linear pero convexo
	- La conversión a un problema convexo está basado en un algoritmo de cambio de variables, y una transformación logarítmica de la función objetivo y las restricciones.
		- *yi* = *logxi* -->  *xi* = *e^yi*
		- En vez de minimizar la función objetifo f0, minimizamos su logaritmo *log f0*
		- Reemplazamos las inecuaciones *fi* <= 1 con *log fi* <= 0
		- Reemplazamos las restricciones *gi* = 1 con *log gi* = 0
		- ![[IOP - Programación geométrica - 03.png]]
- Es importante destacar que en la mayoría de los casos, el modelador de un problema de programación geométrica no necesita saber como es resuelto el problema.
	- La transformación a un problema convexo  es manejada completamente por el resolvedor (software) y es totalmente transparente al usuario.
		- Para el modelador, puede ser pensado como una caja negra confiable
- **Características** (video exposición México)
	1. Uno de los varios métodos para resolver problemas de programación no lineal
	2. Problemas de diseño de la ingeniería.
	3. Estas funciones, por lo general no son ni cóncavas ni convexas. (Como por ejemplo la función cúbica)
	4. La programación geométrica fue ==diseñada por Duffin, Peterson y Zener==.
		- Es una de las técnicas mas recientes de optimización matemática

	  > [!question] Consideración
	  > Dato relativo: Duffin, Peterson y Zener la desarrollaron en los años 60 (libro de 1967), así que conviene fechar la afirmación en lugar de "reciente".

- A la organización de todas las expresiones descritas mediante monomios y posinomios, cuyas variables se desea conocer aplicando programación geométrica, se le conoce como **programa geométrico**.
- La lógica de la programación geométrica ase basa en la desigualdad de Cauchy (desigualdad de media aritmética - geométrica)

> [!question] Consideración
> Ambigüedad de nombre: la media aritmética-geométrica (AM-GM) no es la desigualdad de Cauchy-Schwarz. Conviene nombrarla como AM-GM (a veces "de Cauchy" en la bibliografía clásica de PG) para no confundirla.

- Se llama programación geométrica porque las funciones que intervienen tienen estructura multiplicativa, parecida a la media geométrica, lo que permite transformarlas en problemas convexos usando logaritmos.
- ---

## Guión para la exposición

- Ahora la pregunta es: ¿cómo se resuelve un problema de programación geométrica?
- Lo que haremos será convertirlo en un problema de programación no lineal pero convexo, modificando un poco la forma del modelo.
- ---

## Evaluación 2do parcial teórico

## Grupo 2

> [!todo] Consideración
> Faltan el guión de la exposición (solo hay dos frases) y la sección "Evaluación 2do parcial teórico / Grupo 2", que está vacía.
