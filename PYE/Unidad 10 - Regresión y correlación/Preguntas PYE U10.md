---
tags: [pye-u10, examen]
aliases: [Checklist U10 PYE]
---
# ✅ Checklist U10 — regresión y correlación

*Las preguntas siguen la presentación U10, la sección "Regresión y correlación" del `T-PREGUNTERO` (15 ejercicios), los parciales 2020-2021 y la guía TP4.*

## Regresión lineal simple

- [ ] **Variable independiente vs dependiente**; por qué se empieza por el **diagrama de dispersión** → [[Regresión lineal simple]]
- [ ] Los **4 supuestos** (normalidad, homocedasticidad, independencia, linealidad) → [[Regresión lineal simple]]
- [ ] ¿Por qué **no se puede predecir fuera del rango** de $x$? (ej. TP4-10: 2 % de hidrocarburos) → [[Regresión lineal simple]]
- [ ] ¿Qué es la **media dinámica** $\hat Y$? → [[Regresión lineal simple]]

## Mínimos cuadrados y semipromedios

- [ ] ¿Qué **minimiza** el método de mínimos cuadrados y por qué los errores se elevan al cuadrado? → [[Método de mínimos cuadrados]]
- [ ] **Ecuaciones normales de Gauss** (¿qué son? T-PREGUNTERO ej. 3) → [[Método de mínimos cuadrados]]
- [ ] Calcular **$a$ y $b$** y **interpretar** la pendiente (variación promedio de $Y$ por unidad de $X$, ej. 4) → [[Método de mínimos cuadrados]]
- [ ] $\sum(Y_i-\hat Y_i)=0$ siempre (ej. 5) → [[Método de mínimos cuadrados]]
- [ ] **Semipromedios:** pasos y qué hacer si $n$ es impar → [[Método de semipromedios]]
- [ ] ¿Por qué semipromedios **no da la mejor recta**? → [[Método de semipromedios]]

## Variaciones y error

- [ ] Definir **VT, VE y VNE** (SCT, SCR, SCE) y la identidad $VT=VE+VNE$ → [[Sumas de cuadrados y variación explicada]]
- [ ] Pendiente nula ⟹ $VE=0$ (ej. 2; 1er parcial teórico P4: $VNE=VT$) → [[Sumas de cuadrados y variación explicada]]
- [ ] $VE=VT$ ⟹ $Y_i$ coinciden con la recta (ej. 11) → [[Sumas de cuadrados y variación explicada]]
- [ ] **Error estándar de la estimación** y por qué se divide por $n-2$ → [[Error estándar de la estimación en regresión]]

## Correlación

- [ ] Fórmula e **interpretación de $r$** (signo, magnitud, $-1\le r\le1$) → [[Coeficiente de correlación de Pearson]]
- [ ] $r=0$: ¿implica ausencia de relación? (no lineal) → [[Coeficiente de correlación de Pearson]]
- [ ] **Covarianza**: $COV(XY)=COV(YX)$ (ej. 13); covarianza nula ⟹ $b=0$, $a=\bar y$ (parcial teórico P6) → [[Coeficiente de correlación de Pearson]]
- [ ] $\sum x_iy_i=\sum x_iY_i$ con variables centradas (ej. 6-7) → [[Coeficiente de correlación de Pearson]]
- [ ] $V(x-y)=V(x)+V(y)$ ⟹ $r=0$ (ej. 15) → [[Coeficiente de correlación de Pearson]]
- [ ] **$r^2$**: definición y **cuadro de calidad** del ajuste → [[Coeficiente de determinación]]
- [ ] Si $r=0{,}707$ → VE = VNE (ej. 8); $r=-0{,}60$ → VE < VNE (ej. 9); VE = VNE ⟹ $\lvert r\rvert>0{,}50$ (ej. 10) → [[Coeficiente de determinación]]
- [ ] Si el modelo explica el **95 %** de la variabilidad, ¿qué se puede decir? → [[Coeficiente de determinación]]
- [ ] **Correlación vs causalidad**: ejemplo y variable oculta → [[Correlación no implica causalidad]]

## Las dos rectas

- [ ] **Rectas $Y$ y $X$ estimadas**: ¿dónde se cruzan? $(\bar X,\bar Y)$ (ej. 1) → [[Rectas de regresión de Y sobre X y de X sobre Y]]
- [ ] **Producto de pendientes $=r^2$** y mismo signo → [[Rectas de regresión de Y sobre X y de X sobre Y]]
- [ ] Ej. 12: $VE=4320$, $VNE=1680$, pendiente $X$ estimada $=-0{,}80$ ⟹ pendiente $Y$ estimada $=-0{,}90$ → [[Rectas de regresión de Y sobre X y de X sobre Y]]
- [ ] Ej. 14: pendiente $Y$ estimada $=0$ ⟹ $r=0$ → [[Rectas de regresión de Y sobre X y de X sobre Y]]

## Inferencia y Excel

- [ ] ¿Por qué un **test de hipótesis para $\beta$**? Plantear $H_0:\beta=0$, estadístico y **$\nu=n-2$** → [[Inferencia para la pendiente]]
- [ ] Qué se concluye si **no se rechaza** $H_0:\beta=0$ → [[Inferencia para la pendiente]]
- [ ] **IC para $\beta$** → [[Inferencia para la pendiente]]
- [ ] Obtener $a$, $b$, $r$, $R^2$ y el pronóstico en **Excel** (funciones y salida de Regresión) → [[Regresión y correlación en Excel]]
- [ ] Resolver los **problemas integradores** (pH, motores, trazabilidad) → [[Problemas integradores de regresión]]

## Ejercicios de práctica sugeridos (cálculo)

- [ ] **Curtiembre (U10 p.4):** $x=0{,}5;1;1{,}5;2;2{,}5$ / $y=5;8;12;13;16$ ⟹ $\hat y=2{,}7+5{,}4x$; $S_E=0{,}796$; $r^2=0{,}975$; $t=10{,}73$ → [[Problemas integradores de regresión]]
- [ ] **Par_1A_07, ítem 3 (autos):** $x=2,7,9,1,5$ / $y=13,21,23,14,15$ ⟹ $\hat y=11{,}18+1{,}2545x$; $\hat y(8)=21{,}2$; $r=0{,}934$; $r^2=0{,}8725$ → muy bueno → [[Método de mínimos cuadrados]]
- [ ] **TP4-2 (CPU):** $x=1..5$ / $y=2,5,4,9,10$ ⟹ $\hat y=2x$; $\hat y(3{,}5)=7$; $r^2=0{,}8696$ → [[Coeficiente de determinación]]
- [ ] **TP4-7 (viscosidad del aceite y desgaste):** $r=-0{,}9378$, $r^2=0{,}8794$, $\hat y(30)=128{,}8$ → [[Coeficiente de determinación]]
- [ ] **Primer parcial práctico 2021, P6:** $n=5$, $\sum x=104$, $\sum y=30$, $\sum xy=572$, $\sum x^2=1000$ ⟹ $\bar x=20{,}8$, $\bar y=6$ (la recta **pasa por $(20{,}8;\ 6)$**), $b=\dfrac{5\cdot572-104\cdot30}{5\cdot1000-104^2}=0{,}0447>0$ → **al aumentar $x$ aumenta $y$**; $a=6-0{,}0447\cdot20{,}8\approx5{,}07$ → [[Método de mínimos cuadrados]]
- [ ] **T-PREGUNTERO ej. 12:** $VE=4320$, $VNE=1680$, $b_{X/Y}=-0{,}80$ ⟹ $b_{Y/X}=-0{,}90$ → [[Rectas de regresión de Y sobre X y de X sobre Y]]
