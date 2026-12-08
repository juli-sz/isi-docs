---
aliases: ["tpa/Lugar de las raíces"]
materia: TPA
tags: ["tpa"]
---

- Es la representaci'\on gráfica del lugar geométrico de los polos en una función de trnasferencia a medida que se varía un parámetro en un determinado intervalo.
	- Típicamente, el pará metro corresponde con la ganancia *K* de un control proporcional
- Es un conjunto de curvas qeu segrafican en el plano complejo S
- Representan las distintas posiciones d las raíces del denominador (polos) de una función de transferencia al variar los parámetros del sistema.
- Permite determinar la posición de los polos de la f. de transferencia a lazo cerrado para valores de ganancia K en el rango [0, inf] a partir de la función de transferencia de lazo abierto
- ![[TPA - Lugar de las raíces - 01.png]]
	- Llamaremos ==ecuación característica== a ldenominador de la función de transferencia de lazo cerrado --> 1 + G(s)H(s)
		- Por lo tanto , sus raíces serán los valores de s que satisfagan: 1 + G(s)H(s) = 0
	- Los valores de s que satisfacen esa ecuación son al mismo tiempo
		1. Las raíces de la ecuación característica
		2. Polos de lazo cerrado, ya que los ceros o raíces de la ecuación característica hacen indeterminada a la función de transferencia de lazo cerrado.

		  > [!warning] Consideración
		  > Imprecisión: las raíces de la ecuación característica anulan el **denominador** de lazo cerrado, por eso son sus polos (la función tiende a infinito). No son "ceros" de la función de transferencia de lazo cerrado.

- ![[TPA - Lugar de las raíces - 02.png]]
- Lo primero que se debe hace es elegir un punto de prueba y debemos averiguar si pertenece al espacio geométrico de las raíces de mi función de lazo cerrado. Para ello se toma una raíz y un cero y se verifica si se cumple la ==condición de ángulo o fase==

	  > [!warning] Consideración
	  > Se toman **todos** los polos y ceros de lazo abierto (no "una raíz y un cero"): la condición de fase es suma de ángulos de los ceros menos suma de ángulos de los polos hacia el punto de prueba = ±180°(2k+1). También conviene aclarar que "raíz" aquí significa polo.

	- ![[TPA - Lugar de las raíces - 03.png]]
	- ![[TPA - Lugar de las raíces - 04.png]]
- **Ramas del diagrama**
	- Las ramas son los "caminos" que siguen los polos al variar K
- **Reconocer puntos en el lugar de las raíces**
	- Primero reconozco los polos y raíces en el eje real, si exiten debo determinar cuáles son los segmentos del eje real que son parte del lugar de las raíces
	- Un punto forma parte del lugar de las raíces sobre el eje real si al contar la cantidad de polos y ceros de lazo abierto a su izquierda dicho número es impar. De lo contrario, ese punto no forma parte del lugar de las raíces.
	- Un punto forma parte del lugar de las raíces sobre el eje real si al contar la cantidad de polos y ceros de lazo abierto a su izquierda dicho número es impar. De lo contrario, ese punto no forma parte del lugar de las raíces

	  > [!warning] Consideración
	  > Esta regla (y la línea anterior, duplicada) está invertida: un punto del eje real pertenece al lugar de las raíces (K >= 0) si el número de polos y ceros reales de lazo abierto a su **derecha** es impar.

	- Un segmento del lugar de las raíces sobre el eje real va desde un polo o cero de lazo abierto hasta otro polo o cero.
	- El lugar de las raíces comienza en un polo de lazo abierto y termina en un cero de lazo abierto o en el infinito, ==donde se supone que hay otro cero== Esto se cumple tanto sobre el eje real como sobre el plano complejo s.

> [!todo] Consideración
> Faltan reglas básicas del trazado: número de ramas (igual al orden del sistema), asíntotas (ángulos y centroide), puntos de ruptura/ingreso, ángulos de salida/llegada y cruces con el eje imaginario. La sección "Ramas del diagrama" tiene una sola línea. Ver también [[TPA - Unidad 4]].
