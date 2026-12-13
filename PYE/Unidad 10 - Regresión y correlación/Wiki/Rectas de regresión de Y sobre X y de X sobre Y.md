---
tags: [pye-u10, regresion, rectas-inversas]
aliases: [Recta Y estimada y X estimada, Caso inverso, Dos rectas de regresión, Producto de pendientes]
---
# ↔️ Rectas de regresión de Y sobre X y de X sobre Y

*(Apunte 2020 pp.54-59, 63-64; T-PREGUNTERO, regresión ej. 1, 12-14. **No está en la presentación U10**: se incluye porque cae en el pregunta-repaso de la cátedra.)*

## Las dos rectas

Un mismo conjunto de datos admite **dos** ajustes, según qué variable se tome como independiente (el "caso inverso", solo posible en teoría: en un problema real se define de antemano cuál es la independiente):

| | **$Y$ estimada** | **$X$ estimada** |
|---|---|---|
| Ecuación | $\hat Y_i=a_1+b_1X_i$ | $\hat X_i=a_2+b_2Y_i$ |
| Pendiente | $b_1=\dfrac{S_{xy}}{S_{xx}}=\dfrac{\sum x_iy_i}{\sum x_i^2}$ | $b_2=\dfrac{S_{xy}}{S_{yy}}=\dfrac{\sum x_iy_i}{\sum y_i^2}$ |
| Ordenada | $a_1=\bar Y-b_1\bar X$ | $a_2=\bar X-b_2\bar Y$ |

(Con $x_i=X_i-\bar X$, $y_i=Y_i-\bar Y$.) Las ecuaciones normales de la segunda son las mismas con las variables cambiadas: $\sum X_i=n a_2+b_2\sum Y_i$ y $\sum X_iY_i=a_2\sum Y_i+b_2\sum Y_i^2$.

## Propiedades

1. **En general las rectas no coinciden** en el gráfico (en general $a_1\ne a_2$ y $b_1\ne b_2$, y por eso el trazado de $\hat Y$ no es el de $\hat X$).
2. **Se cruzan en $(\bar X;\ \bar Y)$**: ambas verifican la primera ecuación normal dividida por $n$ (T-PREGUNTERO ej. 1, opción c).
3. **Producto de pendientes:**
$$b_1\,b_2=\frac{S_{xy}^2}{S_{xx}S_{yy}}=r^2\quad\Longrightarrow\quad r=\pm\sqrt{b_1b_2}$$
4. Las dos pendientes tienen **el mismo signo** (o ambas son nulas) y **$r$ toma ese signo**.
5. **$r=0$** ⟹ rectas **perpendiculares** (se cruzan a 90°); **$\lvert r\rvert=1$** ⟹ **coinciden** y pasan por todos los puntos.
6. **$\text{COV}(XY)=\text{COV}(YX)$** siempre.

> [!example] T-PREGUNTERO ej. 12
> $VE=4320$, $VNE=1680$ ⟹ $VT=6000$; $r^2=\dfrac{VE}{VT}=0{,}72$. Pendiente de $X$ estimada $=-0{,}80$ ⟹ pendiente de $Y$ estimada $=\dfrac{r^2}{b_2}=\dfrac{0{,}72}{-0{,}80}=\mathbf{-0{,}90}$ (y $r=-\sqrt{0{,}72}=-0{,}849$).

> [!warning] Qué no es
> Las rectas $Y/X$ y $X/Y$ **no son despejes una de la otra** (salvo $\lvert r\rvert=1$): cada una minimiza **errores verticales** (la primera) u **horizontales** (la segunda). Para predecir $Y$ a partir de $X$ se usa **la de $Y$ estimada**.

## 🔗 Relacionado
[[Método de mínimos cuadrados]] · [[Coeficiente de correlación de Pearson]] · [[Coeficiente de determinación]] · [[Sumas de cuadrados y variación explicada]]
