---
aliases: ["tpa/unidad 4"]
materia: TPA
tags: ["tpa"]
---

- Los polos de lazo cerrado son los ceros de lazo abierto?

> [!question] Consideración
> No, en general no. Los polos de lazo cerrado son las raíces de 1 + G(s)H(s) = 0, es decir D(s) + K·N(s) = 0, y dependen de K. Con K = 0 coinciden con los polos de lazo abierto y cuando K tiende a infinito tienden a los ceros de lazo abierto (o al infinito). Los ceros de lazo abierto solo se alcanzan en ese límite. Ver [[TPA - Lugar de las raíces]].

## Desarrollos/temas importantes

### Método lugar de las raíces

#### Criterio de estabiliad de Routh

- Se hace una matríz con la ecuación característica (tabla de Routh)
	- ![[TPA - Unidad 4 - 01.png]]
- La segunda columna es de la primera de la misma fila -2

> [!todo] Consideración
> Incompleto y poco claro: falta enunciar el criterio (el número de cambios de signo en la primera columna de la tabla de Routh es el número de raíces en el semiplano derecho; estable si no hay cambios) y cómo se arma cada fila. Además Routh no es parte del método del lugar de las raíces, aunque se use junto con él para hallar el K crítico.

### Análisis derespuesta en frecuencia

#### Diagrama de Bode

#### Diargama de Nyquist

#### Criterio de estabilidad de Nyquist

> [!todo] Consideración
> Las secciones de Bode, Nyquist y criterio de Nyquist son solo títulos, sin contenido.
