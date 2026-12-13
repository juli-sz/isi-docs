---
tags: [pye-u10, correlacion, pearson]
aliases: [Coeficiente de correlación, Correlación lineal, r de Pearson, Covarianza y correlación]
---
# 🔗 Coeficiente de correlación de Pearson

*(U10 p.12-14; Apunte 2020 pp.55-65; T-PREGUNTERO ej. 6-7, 13-15; T1-M1 P4.)*

## Qué mide (p.12)

- En **correlación lineal** se supone que **ambas variables son aleatorias**: el par $(x_i,y_i)$ es un par de variables aleatorias.
- El **coeficiente de correlación lineal $r$** mide la **cercanía de la dispersión a la recta**: es la relación entre la **covarianza** y el producto de los desvíos estándar.

$$r=\frac{\text{Cov}(x,y)}{S_xS_y}=\frac{S_{xy}}{\sqrt{S_{xx}\,S_{yy}}}\qquad\text{con}\quad\text{Cov}(x,y)=\frac1n\sum(x_i-\bar x)(y_i-\bar y)$$

- La covarianza sola **tendría unidades**; al dividirla por los desvíos, $r$ es **adimensional**.
- **$-1\le r\le+1$** siempre. La **magnitud** describe la **fortaleza** de la relación lineal; el **signo**, la **dirección**.
- El **signo de $r$** es el de $S_{xy}$ (el denominador es una raíz): lo fija el numerador.
  - Si la mayoría de los pares tienen **ambas coordenadas arriba o ambas abajo de sus medias**, los productos son positivos → $r>0$ (patrón **suroeste → noreste**).

## Valores especiales (p.13)

| $r$ | Significado |
|:--:|---|
| $+1$ | todos los pares **exactamente sobre una recta de pendiente positiva** |
| $r>0$ | pendiente **positiva** (al crecer una, crece la otra) |
| $r<0$ | pendiente **negativa** |
| $-1$ | todos los pares **exactamente sobre una recta de pendiente negativa** |
| $0$ | **sin correlación lineal** (puede existir una relación **no lineal**) |

- Si $r=0$: las dos rectas de ajuste ($Y$ sobre $X$ y $X$ sobre $Y$) **se cruzan a 90°** (Apunte 2020, p.56) y $b=0$.
- La **calidad** del ajuste según $r$ y $r^2$: [[Coeficiente de determinación]].

## Relación con la regresión (p.13)

- Pendiente: $b=\dfrac{S_{xy}}{S_{xx}}=r\,\dfrac{S_y}{S_x}$ → **otra forma de hallar $b$**; $r$ y $b$ tienen **siempre el mismo signo**.
- $r$ en función de las pendientes de las dos rectas: $r=\pm\sqrt{b_1b_2}$ ([[Rectas de regresión de Y sobre X y de X sobre Y]]).
- $r^2=\dfrac{S_{xy}^2}{S_{xx}S_{yy}}$ = proporción explicada por el modelo.
- **Fórmula de trabajo:** $r=\dfrac{\frac1n\sum x_iy_i-\bar x\bar y}{\sqrt{\left(\frac1n\sum x_i^2-\bar x^2\right)\left(\frac1n\sum y_i^2-\bar y^2\right)}}$ (Apunte 2020, p.57).

> [!example] Viscosidad vs concentración (p.14)
> $S_{xx}=2{,}5$; $S_{xy}=13{,}5$; $S_{yy}=74{,}8$ → $r^2=\dfrac{13{,}5^2}{2{,}5\cdot74{,}8}=0{,}975$ y $r=\sqrt{0{,}975}=\mathbf{0{,}987}$.
> **Interpretación:** signo positivo → pendiente positiva (si una variable aumenta, también la otra); valor → relación lineal **muy buena**.
> *(Excel: "Multiple R" $=0{,}98722$.)*

## Pistas de examen (T-PREGUNTERO y parciales)

- **Covarianza**: $\text{COV}(XY)=\frac1n\sum(X_i-\bar X)(Y_i-\bar Y)$ es **siempre igual** a $\text{COV}(YX)$ (ej. 13).
- Con las variables **centradas** ($x_i=X_i-\bar X$, $y_i=Y_i-\bar Y$): $\sum x_iy_i=\sum x_iY_i=\sum X_iy_i$ → **iguales** (ej. 6 y 7), porque $\sum x_i=\sum y_i=0$.
- Si $V(x_i-y_i)=V(x_i)+V(y_i)$ ⟹ $\text{Cov}=0$ ⟹ **$r=0$** (ej. 15).
- **Covarianza nula** ⟹ $b=0$ ⟹ $a=\bar y$: el único conjunto coherente es $a_1=\bar Y=8$, $\bar X=5$ (1er parcial teórico 2020, P6).
- **Pendiente de $Y$ estimada $=0$ ⟹ $r=0$** (ej. 14c). Pendiente de $X$ estimada $>0$ ⟹ $r>0$ (no $r<0$).
- $r$ **no varía** si se multiplican $X$ e $Y$ por constantes del **mismo signo** (T1-M1, P4: "demostrar que el coeficiente de correlación no varía").
- El ajuste **no cambia** de calidad por **cambiar de variable independiente**: $r$ es el mismo para $Y/X$ y $X/Y$.

## 🔗 Relacionado
[[Coeficiente de determinación]] · [[Correlación no implica causalidad]] · [[Sumas de cuadrados y variación explicada]] · [[Rectas de regresión de Y sobre X y de X sobre Y]] · [[Regresión y correlación en Excel]]
