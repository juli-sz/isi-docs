---
tags: [pye-u10, correlacion, determinacion]
aliases: [r cuadrado, R2, Calidad del ajustamiento lineal, Porcentaje de variación explicada]
---
# 📊 Coeficiente de determinación

*(U10 p.13-14, p.19; Apunte 2020 p.63; Guía TP 2020 p.16; TP4; "Para resolver ejercicios" TP.4.)*

## Definición (p.13-14)

Para que la recta dé un buen ajuste, la **suma de cuadrados de la regresión** $S_{xy}^2/S_{xx}$ debe ser una **proporción sustancial** de la total $S_{yy}$:

$$r^2=\frac{\text{SCR}}{\text{SCT}}=\frac{S_{xy}^2}{S_{xx}\,S_{yy}}=\frac{VE}{VT}\qquad\Longrightarrow\qquad r=\pm\sqrt{\frac{VE}{VT}}$$

- Da la **fuerza de la relación lineal medida como proporción del modelo que explica la variabilidad** de los datos. $0\le r^2\le1$.
- Expresado en **%** ($r^2\cdot100$) = **porcentaje de la variación total explicado por el modelo lineal**; el resto $(1-r^2)$ **no está explicado** por ningún modelo.
- **$r^2=1$** ⟺ $VNE=0$: los puntos están **sobre la recta**. **$r^2=0$** ⟺ $VE=0$: la recta es la horizontal $\bar y$.

## Calidad del ajustamiento lineal (cuadro de la cátedra)

| $\lvert r\rvert$ | $r^2$ | % explicado | Calidad del ajuste |
|:--:|:--:|:--:|:--:|
| 0,90 – 1,00 | 0,81 – 1,00 | 81 % – 100 % | **Muy bueno** |
| 0,80 – 0,90 | 0,64 – 0,81 | 64 % – 81 % | **Bueno** |
| 0,70 – 0,80 | 0,49 – 0,64 | 49 % – 64 % | **Regular** |
| 0,60 – 0,70 | 0,36 – 0,49 | 36 % – 49 % | **Malo** |
| menos de 0,60 | menos de 0,36 | menos del 36 % | **Muy malo** |

> [!warning] ⚠️ Cuadro con la extracción desalineada
> En el apunte 2020 y en la Guía de TP (p.16) las etiquetas de calidad salen **corridas una fila** respecto de los porcentajes. Se realineó con la columna "% explicado" (que tiene cinco entradas) y con las **resoluciones de TP4**: $r^2=0{,}76$ (64–81 %) → **BUENO**; $r^2=0{,}87$ (81–100 %) → **MUY BUENO**. El cuadro de la **U10 (p.13) es una imagen no transcripta**: si difiere, manda la presentación. Es un criterio **solo orientativo**.

> [!example] Viscosidad vs concentración (p.14)
> $r^2=\dfrac{13{,}5^2}{2{,}5\cdot74{,}8}=0{,}975$ → **el modelo lineal explica el 97,5 %** de la variabilidad de los datos (ajuste **muy bueno**). *(Excel: "R Square" $=0{,}97460$.)*

> [!example] Resultados de TP/parciales (calculados con los datos de la guía)
> - **Par_1A_07 (autos):** $r=0{,}934$; $r^2=0{,}8725$ → **87 %**, muy bueno.
> - **TP4-2 (CPU):** $r=0{,}93$; $r^2=0{,}8696$ → muy bueno. · **TP4-4 (elasticidad):** $r^2=0{,}8859$. · **TP4-7 (viscosidad–desgaste):** $r=-0{,}9378$; $r^2=0{,}8794$ → muy bueno (con pendiente **negativa**).
> - **TP4-9 (helado):** $r^2\approx0{,}04$ → **muy malo**: casi nada de la pérdida de peso se explica por el tiempo.
> - 1er parcial práctico 2020 (intento resuelto): $r=0{,}01$ → el intento escribe "ajustamiento malo"; según el cuadro ($r^2<0{,}36$) correspondería **muy malo**.

## Pistas de examen

- *"Si el porcentaje de variabilidad total explicado por un modelo lineal es del 95 %"* → la **calidad del ajustamiento es muy buena** (1er parcial práctico 2020, P7; no se puede afirmar el signo de la pendiente).
- **Redondeo:** calcular $r^2$ con $r$ **sin redondear** (en Par_1A_07, $0{,}93^2=0{,}865$ vs. $0{,}8725$).
- **Excel** muestra solo $R^2$ en el gráfico; $r=\sqrt{R^2}$ **con el signo de la pendiente** ([[Regresión y correlación en Excel]]).
- $r^2$ alto **no demuestra causa-efecto** ([[Correlación no implica causalidad]]).

## 🔗 Relacionado
[[Coeficiente de correlación de Pearson]] · [[Sumas de cuadrados y variación explicada]] · [[Error estándar de la estimación en regresión]] · [[Inferencia para la pendiente]]
