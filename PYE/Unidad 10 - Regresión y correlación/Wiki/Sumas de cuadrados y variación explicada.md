---
tags: [pye-u10, regresion, sumas-de-cuadrados]
aliases: [SCT SCE SCR, Variación total explicada y no explicada, VT VE VNE, Sxx Syy Sxy]
---
# ➕ Sumas de cuadrados y variación explicada

*(U10 p.5-6, anexo p.29-30; Apunte 2020 pp.59-63; T-PREGUNTERO, regresión.)*

## Definiciones (p.5-6)

Sobre el gráfico: datos empíricos $y_i$, recta ajustada ($\hat y_i$ sobre la recta) y la media $\bar y$ como **horizontal** constante.

| Nombre (U10) | Nombre (cátedra / parciales) | Fórmula | Significado |
|---|---|---|---|
| **SCT** $=S_{yy}$ | **VT** — variación total | $\displaystyle\sum(y_i-\bar y)^2=\sum y_i^2-\frac{(\sum y_i)^2}{n}$ | variabilidad **total** de $Y$ |
| **SCR** | **VE** — variación **explicada** | $\displaystyle\sum(\hat y_i-\bar y)^2=\frac{S_{xy}^2}{S_{xx}}$ | la que **explica la recta** |
| **SCE** | **VNE** — variación **no explicada** (residual) | $\displaystyle\sum(y_i-\hat y_i)^2=S_{yy}-\frac{S_{xy}^2}{S_{xx}}$ | la que **queda sin explicar** (errores $e_i=y_i-\hat y_i$) |

Y las sumas auxiliares:

$$S_{xx}=\sum(x_i-\bar x)^2=\sum x_i^2-\frac{(\sum x_i)^2}{n}\qquad S_{xy}=\sum(x_i-\bar x)(y_i-\bar y)=\sum x_iy_i-\frac{\sum x_i\sum y_i}{n}$$

> [!important] Identidad fundamental
> $$\text{SCT}=\text{SCE}+\text{SCR}\qquad\Longleftrightarrow\qquad VT=VE+VNE$$
> Se cumple gracias a las **ecuaciones normales** ($\sum e_i=0$ y $\sum e_i x_i=0$): el término cruzado se anula (Apunte 2020, p.62).

- **Para pensar (p.6):** si estas sumas se dividen por $n$ se obtienen **varianzas**: $VT/n=S_y^2$ y $S_{xy}/n$ = **covarianza**; miden el alejamiento medio respecto de la media.
- ⚠️ **Nombres que se pisan:** la U10 llama a $S_{yy}$ "SCT" y a la **variación sin explicar** "SCE"; en parciales y pregunteros se usa **VE** (explicada) y **VNE** (no explicada). Son lo mismo: **SCR = VE**, **SCE = VNE**, **SCT = VT**. (En el apunte 2020 la extracción de texto pierde la "N" y VNE aparece como "VE".)

## Propiedades (Apunte 2020 pp.60-64)

- Las tres son **positivas** (sumas de cuadrados).
- **$VE=0$** cuando los puntos teóricos coinciden con $\bar y$ (**pendiente nula**) → $VNE=VT$, $r=0$.
- **$VNE=0$** cuando los puntos empíricos coinciden con la recta → $VE=VT$, $r=\pm1$.
- **"Variación explicada"** porque intervienen solo puntos teóricos y la media (explicados por una ecuación); **"no explicada"** porque intervienen los datos empíricos, sujetos al azar.
- **Coeficiente de determinación:** $r^2=\dfrac{VE}{VT}$ ([[Coeficiente de determinación]]).

> [!example] Curtiembre: viscosidad vs concentración (p.9, p.14)
> $S_{xx}=2{,}5$; $S_{xy}=13{,}5$; $S_{yy}=74{,}8$.
> $\text{SCR}=\dfrac{13{,}5^2}{2{,}5}=72{,}9$ · $\text{SCE}=74{,}8-72{,}9=1{,}9$ · $r^2=\dfrac{72{,}9}{74{,}8}=0{,}975$ (el **97,5 %** de la variabilidad la explica el modelo). *(Coincide con la tabla ANOVA de Excel: SS regresión $72{,}9$, residual $1{,}9$, total $74{,}8$.)*

## Preguntas típicas (T-PREGUNTERO, regresión)

| Dato | Conclusión |
|---|---|
| Pendiente **nula** ($\hat Y=\bar Y$) | $VE=\sum(\hat Y_i-\bar Y)^2=0$ (ej. 2); y $VNE=VT$ (parcial teórico, P4) |
| **VE = VT** | $VNE=0$: los $Y_i$ **coinciden con la recta** $\hat Y$ (ej. 11) |
| $\sum(Y_i-\hat Y_i)=0$ | es **siempre** verdadera (primera ecuación normal) (ej. 5) |
| $r=0{,}707107$ | $r^2=0{,}5$ → **VE = VNE** (ej. 8) |
| $r=-0{,}60$ | $r^2=0{,}36$ → **VE < VNE** (ej. 9) |
| **VE = VNE** | $r^2=0{,}5\Rightarrow\lvert r\rvert=0{,}707>0{,}50$ → **$r$ es mayor que 0,50** (ej. 10) |
| $VE=4320$, $VNE=1680$ y pendiente de $X$ estimada $=-0{,}80$ | $r^2=\frac{4320}{6000}=0{,}72$; pendiente de $Y$ estimada $=\frac{0{,}72}{-0{,}80}=\mathbf{-0{,}90}$ (ej. 12; ver [[Rectas de regresión de Y sobre X y de X sobre Y]]) |

## 🔗 Relacionado
[[Método de mínimos cuadrados]] · [[Error estándar de la estimación en regresión]] · [[Coeficiente de determinación]] · [[Coeficiente de correlación de Pearson]] · [[Regresión lineal simple]]
