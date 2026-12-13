---
tags: [pye-u2, boxplot, atipicos]
aliases: [Boxplot, Diagrama de cajas, Caja y bigotes, Valores atípicos, Outliers, Diagrama de caja]
---
# 📦 Diagrama de cajas y bigotes

*(U2 p.24-26; Guía TP ISI 2025 TP2 (casos I, complementarios); parcial teórico 2020 (elementos del boxplot); TP2/TP3 (otros años).)*

Resume la distribución con **cinco números**: mínimo, $Q_1$, mediana, $Q_3$ y máximo, y **marca los atípicos**. Muy útil para **comparar grupos**.

## Elementos

| Elemento | Qué es |
|---|---|
| **Caja** | De $Q_1$ a $Q_3$: contiene el **50 % central**; su largo es $R_i=Q_3-Q_1$ |
| **Línea dentro de la caja** | La **mediana** ($Q_2$) |
| **Bigotes** | Llegan al **dato más extremo que está dentro de los límites** (no necesariamente al mínimo/máximo) |
| **Puntos aislados** | **Valores atípicos** (outliers), fuera de los límites |

**Límites (cercas):**

$$L_{inf}=Q_1-1{,}5\,R_i\qquad L_{sup}=Q_3+1{,}5\,R_i$$

Es **atípico** todo dato **menor que $L_{inf}$ o mayor que $L_{sup}$**. El bigote llega hasta el **último dato dentro** de $[L_{inf};L_{sup}]$.

## Cómo construirlo (p.24-25)

1. Ordenar los datos y calcular $Q_1$, $Q_2$, $Q_3$ ([[Cuartiles, deciles y percentiles]]).
2. $R_i=Q_3-Q_1$; calcular $L_{inf}$ y $L_{sup}$.
3. Dibujar la caja y la mediana.
4. Trazar los **bigotes** hasta los datos extremos **dentro** de los límites.
5. Marcar los **atípicos**.

> [!example] Fallas por cuero (n = 30; p.25)
> $Q_1=2$ ; $Q_2=4$ ; $Q_3=5$ ; $R_i=3$ ⟹ $L_{inf}=2-4{,}5=-2{,}5$ ; $L_{sup}=5+4{,}5=9{,}5$. Mínimo 0 y máximo 6 **están dentro**: **no hay atípicos**; bigotes de 0 a 6.
> Como el bigote inferior (de $Q_1=2$ a 0) es **más largo** que el superior (de $Q_3=5$ a 6) y la mediana (4) está **cerca de $Q_3$** ⟹ asimetría **negativa** (coincide con $As=-0{,}49$, [[Asimetría]]).

> [!warning] ⚠️ Contradicciones en la presentación (p.25-26)
> - La p.25 dice "bigote izquierdo **más corto** que el derecho" y la p.26 "inferior **más largo** que el superior". Con los datos (mín 0, $Q_1=2$, $Q_3=5$, máx 6) el **inferior mide 2 y el superior 1**: tiene razón la **p.26**.
> - La p.25 habla de "cargar los **32** datos", pero la muestra es de **30**.

## Lectura de la forma

| Se observa | Interpretación |
|---|---|
| Mediana **centrada** y bigotes parejos | **Simétrica** |
| Mediana **cerca de $Q_1$**, bigote superior largo | Asimetría **positiva** |
| Mediana **cerca de $Q_3$**, bigote inferior largo | Asimetría **negativa** |
| Caja **ancha** | **Mucha variabilidad** del 50 % central |
| **Puntos aislados** | Atípicos: revisar si son **errores de medición** o **fallas reales** del proceso |

> [!example] Guía TP ISI 2025, caso I prob. 4 (paquetes perdidos, B)
> Datos B: 12, 14, 19, 20, 21, 28, 29, 30, 55, 110, 63 (%). Por el método de mitades: $Q_1=19$ ; $Q_2=28$ ; $Q_3=55$ ; $R_i=36$ ⟹ $L_{sup}=55+54=109$: el **110** es un **atípico** (y 63 queda dentro). Con atípicos así, la **media (36,5)** engaña y conviene **mediana y $R_i$**. (Resolución propia; el valor de los cuartiles depende del método elegido.)

## Para comparar dos grupos (TPI 2025: servidor turnos A y B)

Dos boxplots **en la misma escala** muestran de un vistazo **posición** (medianas), **variabilidad** (largo de la caja) y **atípicos**; se contrasta además con el **límite de especificación** (3,6 %): qué fracción de la caja lo supera.

## 🔗 Relacionado
[[Cuartiles, deciles y percentiles]] · [[Asimetría]] · [[Gráficos de datos]] · [[Medidas de dispersión]] · [[Preguntas PYE U2]]
