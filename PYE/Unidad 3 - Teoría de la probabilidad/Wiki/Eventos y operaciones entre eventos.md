---
tags: [pye-u3, eventos]
aliases: [Eventos, Sucesos, Evento imposible, Evento seguro, Sistema completo, Leyes de De Morgan]
---
# 🧩 Eventos y operaciones entre eventos

*(U3 p.5, p.9-10; Apunte 2020 §4.2 para el álgebra de conjuntos.)* La presentación usa **evento** y el apunte 2020 usa **suceso**: es lo mismo.

## Evento (p.5)

Un **evento** $A$ es **cualquier subconjunto** del espacio muestral $S$ ([[Experimento aleatorio y espacio muestral]]): una colección de uno o más resultados.

| Evento | Qué contiene | Probabilidad |
|---|---|---|
| **Imposible** | ningún resultado ($\varnothing$) | $P=0$ |
| **Seguro** | todos los resultados ($S$) | $P=1$ |
| **Elemental** | exactamente un resultado | — |

## Operaciones (se leen igual que en teoría de conjuntos)

| Operación | Símbolo | Se lee | Dónde se calcula |
|---|---|---|---|
| **Complemento** | $\bar A$ (o $A'$) | «no $A$» | $P(\bar A)=1-P(A)$ → [[Tipos de eventos]] |
| **Unión** | $A\cup B$ | «$A$ **o** $B$ (o ambos)» | [[Regla de la adición]] |
| **Intersección** (ocurrencia conjunta) | $A\cap B$ | «$A$ **y** $B$» | [[Regla de la multiplicación]] |
| **Condicional** | $A/B$ | «$A$ dado $B$» | [[Probabilidad condicional e independencia]] |

**Leyes de De Morgan** (Apunte 2020 §4.2):

$$\overline{A\cup B}=\bar A\cap\bar B\qquad\overline{A\cap B}=\bar A\cup\bar B$$

**Sistema completo** de eventos $E_1,\dots,E_n$ (Apunte 2020 §4.4; U3 p.15): son **mutuamente excluyentes de a pares** y su unión es $S$ (la suma de sus probabilidades es 1). Es la hipótesis de [[Probabilidad total]] y [[Teorema de Bayes]].

> [!example] Ejemplo (dado de 6 caras, propio de apoyo)
> $A=\{2,4,6\}$ (par) y $B=\{3,6\}$ (múltiplo de 3). Entonces $A\cap B=\{6\}$ y $A\cup B=\{2,3,4,6\}$.
> Con la regla de la adición: $P(A\cup B)=\tfrac36+\tfrac26-\tfrac16=\tfrac46=\tfrac23$ ✔️ (coincide con contar los 4 casos favorables de 6).

> [!warning] «y» y «o» en los enunciados
> **«A y B»** = intersección = **ambos** ocurren. **«A o B»** = unión = ocurre **al menos uno** (incluye el caso en que ocurren los dos). Confundirlos es el error más común al leer un problema.

## 🔗 Relacionado
[[Tipos de eventos]] · [[Regla de la adición]] · [[Regla de la multiplicación]] · [[Preguntas PYE U3]]
