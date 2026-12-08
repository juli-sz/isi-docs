---
aliases: ["iop"]
materia: IOP
tags: ["iop"]
---

### Intepretación de la tabla óptima del simplex

- En la fila Z, la columna de las slacks,  muestra el costo marginal asociado al recurso que representa la slack.
- Me indica cuánto va a incrementar mi función objetivo (maximización), si consigo aumentar en una unidad el recurso representado por la slack.
- También indica cuanto disminuiría si hubiese tenido una unidad menos

> [!question] Consideración
> El costo marginal (precio sombra) solo vale dentro del rango de factibilidad de la base actual (análisis de sensibilidad del lado derecho). Fuera de ese rango cambia la base y deja de ser válido. Conviene aclararlo.

- También puede aparecer el costo de oportunidad. Indiica cuánto diminuiría mi ganancia o función objetivo, si fuerzo la producción de un producto que no aparece en mi solución óptima
- Las columnas de las variables artificiales van a tener un -1 arriba
- Si la slack es >= 0, el costo marginal es 0

> [!warning] Consideración
> Toda slack es >= 0, así que la condición no discrimina. Lo correcto (holgura complementaria): si la slack es **básica y > 0** (sobra recurso), su costo marginal es 0; si la slack vale 0 (restricción activa), el costo marginal suele ser > 0.

- **Problema infactible**
	- En la tabla final, hay variables artificiales en la línea base
- **Región no acotada, pero objetivo acotado**
	- No se tiene una tabla óptima, pero no se puede seguir iterando porque, todos los números en la columna seleccionada como pivote son negativos. Cuando para definir la fila pivote, debo seleccionar el tita positivo mas pequeñon

	  > [!warning] Consideración
	  > Si todos los coeficientes de la columna pivote son <= 0 no hay fila pivote y el **objetivo es no acotado** (la solución mejora indefinidamente), no "acotado". El título mezcla los casos: región no acotada con objetivo acotado sí tiene óptimo y el simplex termina normalmente.

- **Restricciones redundantes** (óptima degenerada)
	- En el método simplex no hay una forma sencilla de darse cuenta si una restricción no forma parte del área óptima.
	- Pero si se puede concluir por ejemplo que si el límite superior de nuestra restricción es 6, y nuestro valor final del slack asociado a esa restricción es 3, estamos teniendo un sobrante del 50%, lo cual es un valor bastante alto

	  > [!warning] Consideración
	  > Un sobrante de recurso indica una restricción **no activa (no saturada)**, no necesariamente redundante. Redundante es la que no afecta la región factible. Tampoco es sinónimo de "óptima degenerada", que es cuando una variable básica vale 0 (empates en el test del cociente).

- **Múltiples soluciones**
	- Una variable que no aparece en la base, tiene costo de oportunidad 0
	- El método simplex solo me permite hallar las soluciones, en los puntos que conforman el segmento óptimo
	- Lo mismo puede pasar con una slack que no aparece en la línea base (es decir que ese recurso fue totalmente consumido) que no tiene costo marginal asociado
	- Para cualquier solución alternativa el valor de z debe ser el mismo
- **Dudas primer parcial**
	- En varios lados vi que se menciona una variable artificial cuando tenemos restricciones del tipo >=. Por qué nosotros no la utilizamos
	- A qué se refiere con base?
	- Por qué hay veces que la z no aparece en las columnas?
	- Cb es lo mismo que Cr?

	  > [!todo] Consideración
	  > Respuestas: (1) las variables artificiales se usan en restricciones >= e = (Gran M o dos fases) para tener una base inicial; si no las usaron, solo vieron casos con <=. (2) Base: conjunto de variables que valen distinto de 0 en la solución actual (tantas como restricciones). (3) Z no aparece como columna cuando se omite por ser siempre la columna (1,0,...,0). (4) Cb son los coeficientes en la función objetivo de las variables básicas; Cr probablemente sea el costo reducido (cj - zj), que no es lo mismo.

	- ![[IOP - Interpretación de la tabla óptima del simplex - 01.png]]
		- Qué es P0 en esa tabla

		  > [!todo] Consideración
		  > P0 suele ser la columna de términos independientes (lado derecho / valores de las variables básicas y de Z). Verificar contra la imagen.

## Exposición 2do parcial

> [!todo] Consideración
> La sección "Exposición 2do parcial" está vacía.
