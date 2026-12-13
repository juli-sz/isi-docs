---
tags: [pye-u10, regresion, concepto]
aliases: [Regresión lineal, Ajustamiento lineal, Modelo de regresión lineal, Diagrama de dispersión, Supuestos de la regresión]
---
# 📈 Regresión lineal simple

*(U10 p.2-7, p.10; Apunte 2020 pp.46-47; TP4; "Para resolver ejercicios" TP.4.)*

## ¿Qué es? (p.3-4)

- Se busca **predecir** el valor de una **variable dependiente** $Y$ en función de **una sola** variable independiente $X$ → regresión **simple**. Si la relación es una **recta** → regresión **lineal**.
- **Variable independiente / explicativa / de entrada ($x$):** se observa **sin error** (o con error despreciable) y se puede **fijar**.
- **Variable dependiente / explicada / de respuesta ($y$):** **variable aleatoria**; su distribución depende de $x$. Para un mismo $x$ pueden darse $y$ distintos (errores de medición y otras variables no controladas).
- La relación entre $x$ y la **media** de $Y$ se llama **curva de regresión de $Y$ sobre $x$**. Para cada $x$ las "campanas" de $Y$ se suponen con **igual dispersión** (**homocedasticidad**).
- En **correlación** (otro enfoque) $x$ e $y$ son **ambas aleatorias** ([[Coeficiente de correlación de Pearson]]).

> [!example] El caso base de la unidad (p.4)
> Curtiembre: ¿cómo depende la **viscosidad** del baño (cP) de la **concentración de polímero** (%)?
> $x$: 0,5 · 1 · 1,5 · 2 · 2,5 → $y$: 5 · 8 · 12 · 13 · 16.

## Pasos de un análisis de regresión

1. **Diagrama de dispersión** (siempre primero): $x$ en abscisas, $y$ en ordenadas. Muestra si los puntos se ubican alrededor de una **línea imaginaria** (p.4).
2. **Ajustar la recta** por [[Método de mínimos cuadrados]] (o [[Método de semipromedios]], solo aproximado).
3. **Evaluar el ajuste:** [[Sumas de cuadrados y variación explicada]], [[Error estándar de la estimación en regresión]], $r$ y [[Coeficiente de determinación]].
4. **Inferencia:** ¿la pendiente es distinta de cero? → [[Inferencia para la pendiente]].
5. **Predecir** dentro del rango de $x$.

> [!note] El modelo (p.6-7)
> **Poblacional:** $Y=\alpha+\beta x+\xi$ (parte determinística $\alpha+\beta x$ + error aleatorio $\xi$).
> **Muestral (estimada):** $\hat Y=a+bx$. El "sombrerito" indica **valor estimado**; $\hat Y$ es una **media dinámica** (no constante, depende de $x$).
> El apunte de la cátedra escribe $\hat Y_i=a_1+b_1X_i$.

## Supuestos (condiciones) del análisis (p.7)

| Supuesto | Significa |
|---|---|
| **1. Normalidad** | el error $\xi$ es variable aleatoria **normal** (errores $+$ y $-$ alrededor de la recta) |
| **2. Homocedasticidad** | la **varianza de $y$ es la misma** para todo $x$ |
| **3. Independencia** | los errores son **independientes** entre sí |
| **4. Linealidad** | las **medias $\mu_{y/x}$** quedan sobre una **recta** |

## Usos y límites

- **Predicción:** reemplazar $x$ en $\hat y=a+bx$ (p.10). Ej.: con $x=2{,}25\,\%$ → $\hat y=2{,}7+5{,}4\cdot2{,}25=14{,}85$ cP.
- ⚠️ **Solo dentro del intervalo de $x$ estudiado** (p.10-11): *"nada se puede decir del comportamiento de la variable más allá de esos límites"* (extrapolar no vale). Ej. de TP4-10: con 2 % de hidrocarburos el jefe de producción **no** puede calcular la pureza, porque ese valor **no entra en el intervalo analizado**.
- **Ajustar ≠ interpolar:** el ajuste lineal **no pasa por todos los puntos** (interpolación sí); **cualquier** diagrama de dispersión admite un ajuste lineal, pero que **sea bueno** lo dice $r$, no el cálculo de la recta (Apunte 2020, p.46).
- Si los puntos **no** siguen una disposición lineal (exponencial, elíptica…) el ajuste lineal **no** es apropiado (Apunte 2020, fig. 3.3).

## 🔗 Relacionado
[[Método de mínimos cuadrados]] · [[Método de semipromedios]] · [[Sumas de cuadrados y variación explicada]] · [[Coeficiente de correlación de Pearson]] · [[Inferencia para la pendiente]] · [[Regresión y correlación en Excel]]
