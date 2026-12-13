---
tags: [pye-u2, estandarizacion, z]
aliases: [Puntaje z, Variable tipificada, Estandarización, Valor z]
---
# 🧮 Variable estandarizada (puntaje z)

*(No está en la presentación U2: viene del apunte 2020 (§2), TP3 (otros años), parciales 2012/2020/2021, pregunterio #8 y Guía TP ISI 2025 TP2 (UPS, exámenes). Es la base de la normal en U5.)*

Expresa cada valor **en cantidad de desvíos estándar respecto de la media**, sin unidades:

$$z_i=\frac{x_i-\bar x}{S}$$

| Propiedad | Valor |
|---|---|
| Media de $z$ | **0** |
| Varianza (y desvío) de $z$ | **1** |
| Unidades | **ninguna** (adimensional) |
| $z>0$ | el dato está **por encima** de la media |
| $z<0$ | **por debajo** de la media |
| Despeje | $x=\bar x+z\,S$ |

(Es el caso $d=\dfrac{x-A}{c}$ con $A=\bar x$, $c=S$: [[Propiedades de media y varianza]].)

## Para qué sirve

- **Comparar valores de variables distintas** (otra escala, otra media) o **de distintos grupos**: gana el que tiene **mayor $\lvert z\rvert$** (más alejado de su propia media).
- **Detectar atípicos**: $\lvert z\rvert>3$ (criterio habitual) suele indicar valor extremo.

## Ejemplos resueltos

| Problema | Cálculo | Conclusión |
|---|---|---|
| **Sobrepeso** (parciales 1A y 1F: dos hombres en dieta; pesos 178 y 204 lb; tipo 1: media 145, $S=15$; tipo 2: media 165, $S=20$) | $z=\dfrac{178-145}{15}=2{,}2$ ; $z=\dfrac{204-165}{20}=1{,}95$ | El **primero** tiene el sobrepeso **relativo más grave** ($z$ mayor) |
| **Pollo vs. ternera** (parcial 1H; \$1,09 con media \$1,12 y $S=0{,}11$; \$7,69 con media \$8,18 y $S=0{,}92$) | $z_{pollo}=-0{,}27$ ; $z_{ternera}=-0{,}53$ | La **ternera** es **relativamente más barata** ($z$ más negativo) |
| **TP3 ej. 8** (examen de estadística: 84, media 76, $S=10$; de física: 90, media 82, $S=16$) | $z_{est}=0{,}8$ ; $z_{fís}=0{,}5$ | Sobresalió más en **Estadística** |
| **TP3 ej. 7** (temperatura de reacción de dos compuestos: 45 con media 43 y $S=10$; 48 con media 45 y $S=8$) | $0{,}2$ vs. $0{,}375$ | El segundo compuesto (en la resolución, "el ácido") tiene la mayor temperatura **relativa** |

> [!question] Pregunterio #8
> $x_i=64$ da $z_i=-2$ con $S_x^2=16$ ($S_x=4$): $\bar x=x-zS=64+2\cdot4=\mathbf{72}$ (opción **a**).
>
> ⚠️ La clave del Moodle indica 56, que **solo sería correcta si $z=+2$** ($64-2\cdot4$). Con $z=-2$ la respuesta es **72**.

## 🔗 Relacionado
[[Propiedades de media y varianza]] · [[Medidas de dispersión]] · [[Coeficiente de variación]] · [[Preguntas PYE U2]]
