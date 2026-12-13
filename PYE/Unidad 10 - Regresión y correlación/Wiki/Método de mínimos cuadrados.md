---
tags: [pye-u10, regresion, minimos-cuadrados]
aliases: [Mínimos cuadrados, Ecuaciones normales de Gauss, Recta de regresión, Recta de mínimos cuadrados, Método abreviado]
---
# 🧮 Método de mínimos cuadrados

*(U10 p.5-9, anexo p.28; Apunte 2020 pp.47-54; TP4; T-PREGUNTERO ej. 3-5.)*

## Idea (p.5-8)

- A mano alzada se pueden trazar **muchas rectas**; interesa **la que minimiza la distancia a todos los puntos** (no la que pasa sobre todos).
- **Error** (residuo) de un punto: $e_i=Y_i-\hat Y_i$. Su suma es cercana a 0 (hay $+$ y $-$), por eso se **minimiza la suma de los cuadrados**:

$$\min\ \sum e_i^2=\min\ \sum\big(Y_i-a-bX_i\big)^2$$

- **Solo hay una recta** que cumple la condición (criterio de Gauss, 1809).

## Ecuaciones normales de Gauss

Derivando respecto de $a$ y de $b$ e igualando a 0 (Anexo p.28; Apunte 2020 p.48-49):

$$\sum Y_i=n\,a+b\sum X_i\qquad\qquad\sum X_iY_i=a\sum X_i+b\sum X_i^2$$

(Las **"ecuaciones de Gauss"**, o **ecuaciones normales**: se aplican al cálculo del ajuste lineal — T-PREGUNTERO ej. 3.) La primera implica $\sum(Y_i-\hat Y_i)=0$: la recta se comporta como una **media dinámica**.

## Fórmulas de trabajo (p.8, p.26)

$$b=\frac{\frac1n\sum x_iy_i-\bar x\,\bar y}{\frac1n\sum x_i^2-\bar x^{\,2}}=\frac{S_{xy}}{S_{xx}}=\frac{n\sum x_iy_i-\sum x_i\sum y_i}{n\sum x_i^2-\left(\sum x_i\right)^2}\qquad a=\bar y-b\,\bar x$$

- Se organiza con una **tabla** de $x_i,\ y_i,\ x_i^2,\ x_iy_i$ (y $y_i^2$ si se pide $r$).
- **Interpretación:**
  - **$a$** = cantidad **promedio** de $Y$ para $X=0$ (ordenada al origen).
  - **$b$** = **variación promedio** de $Y$ por **cada unidad de variación** de $X$ (pendiente). *(T-PREGUNTERO ej. 4, opción c.)*
- La recta **siempre pasa por $(\bar x,\ \bar y)$**.
- Relación con la correlación: $b=r\,\dfrac{S_y}{S_x}$ ([[Coeficiente de correlación de Pearson]]).

> [!example] Viscosidad del baño vs concentración de polímero (p.9)
> $n=5$; $\sum x=7{,}5$; $\sum y=54$; $\sum x^2=13{,}75$; $\sum xy=94{,}5$; $\sum y^2=658$.
> $S_{xx}=13{,}75-\frac{7{,}5^2}{5}=2{,}5$; $S_{xy}=94{,}5-\frac{7{,}5\cdot54}{5}=13{,}5$.
> $b=\dfrac{13{,}5}{2{,}5}=\mathbf{5{,}4}$; $a=10{,}8-5{,}4\cdot1{,}5=\mathbf{2{,}7}$ → $\hat y=2{,}7+5{,}4\,x$.
> **Interpretación:** con 0 % de polímero la viscosidad media sería 2,7 cP; **por cada 1 % más** de concentración, la viscosidad **sube en promedio 5,4 cP**. Predicción: $x=2{,}25\Rightarrow\hat y=14{,}85$ cP.
> ⚠️ La presentación escribe las unidades de $b$ como "%/cP"; lo correcto es **cP por %**.

> [!example] Ejercicio de parcial: autos inspeccionados (Par_1A_07, ítem 3)
> $x$ (semanas): 2, 7, 9, 1, 5 · $y$ (autos): 13, 21, 23, 14, 15 → $\sum x=24$, $\sum y=86$, $\sum x^2=160$, $\sum y^2=1560$, $\sum xy=469$.
> $b=\dfrac{5\cdot469-24\cdot86}{5\cdot160-24^2}=\dfrac{281}{224}=1{,}2545$; $a=\dfrac{86-1{,}2545\cdot24}{5}=11{,}18$ → $\hat y=11{,}18+1{,}2545\,x$. Con $x=8$ semanas: $\hat y=21{,}2$ autos.
> ⚠️ La resolución del archivo da "86 %" para el ajuste y "1,46 autos por día" para la predicción: el $86\,\%$ sale de **redondear $r$ a 0,93 antes de elevarlo**; con $r=0{,}934$ da **87,25 %** (cuenta directa: $\frac{281^2}{224\cdot404}$). La predicción "81,18/56 = 1,46" no se corresponde con la recta.

## Método abreviado (Apunte 2020 pp.52-53)

Con la variable **centrada** $x_i=X_i-\bar X$ las ecuaciones se simplifican ($\sum x_i=0$): $a'=\bar Y$ y $b'=\dfrac{\sum x_iY_i}{\sum x_i^2}$. La pendiente **no cambia** ($b'=b$) y la ordenada se recupera con $a=\bar Y-b\bar X$.

## Cuidados

- Usar **una tabla ordenada** y no redondear de más en pasos intermedios (cambia $r^2$).
- Verificar que **$x$ es la variable independiente** (la que explica); invertirlas da **otra recta** ([[Rectas de regresión de Y sobre X y de X sobre Y]]).
- Predecir **solo dentro del rango** de $x$.

## 🔗 Relacionado
[[Regresión lineal simple]] · [[Sumas de cuadrados y variación explicada]] · [[Método de semipromedios]] · [[Error estándar de la estimación en regresión]] · [[Regresión y correlación en Excel]]
