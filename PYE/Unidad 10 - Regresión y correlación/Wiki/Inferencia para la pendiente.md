---
tags: [pye-u10, regresion, inferencia, hipotesis]
aliases: [Test de hipótesis para la pendiente, Prueba t para beta, Intervalo de confianza para la pendiente, Inferencia para beta]
---
# 🔬 Inferencia para la pendiente

*(U10 p.15-16, p.19, resumen p.26.)*

## ¿Por qué? (p.15)

Si la pendiente **poblacional** $\beta$ (real pero desconocida) fuera **cero**, **no habría relación** entre las variables. Pero una muestra puede **sugerir falsamente** una relación lineal. Por eso se hace un **test de hipótesis para la pendiente** (misma lógica que la [[Pasos del test de hipótesis|prueba de hipótesis de la U9]]).

$$H_0:\ \beta=0\qquad H_1:\ \beta\neq0$$

## Estadístico (p.15)

No se conoce la varianza poblacional → se usa **$t$ con $n-2$ grados de libertad**:

$$t=\frac{b-\beta}{S_E/\sqrt{S_{xx}}}\ \xrightarrow{\ \beta=0\ }\ t=\frac{b}{S_E}\sqrt{S_{xx}}$$

- $S_E/\sqrt{S_{xx}}$ = **error estándar del coeficiente de regresión**; $S_E$ = **error estándar de la estimación** ([[Error estándar de la estimación en regresión]]).
- **Criterio de rechazo** (bilateral): $\lvert t\rvert\ge t_c(\alpha/2,\ n-2)$ → se rechaza $H_0$. De **una cola**: $\lvert t\rvert\ge t_c(\alpha,\ n-2)$. ⚠️ La presentación escribe "$t\ge t_c$" sin valor absoluto: con pendiente negativa $t$ es negativo.
- **Si se rechaza $H_0$:** hay relación lineal entre las variables al nivel $\alpha$; conviene dar un **intervalo de confianza** para $\beta$.
- **Si no se rechaza:** se concluye que **no se relacionan** → **descartar el modelo** y elegir otra variable explicativa.

## Intervalo de confianza para $\beta$ (p.16)

$$\beta=b\pm t_c\,\frac{S_E}{\sqrt{S_{xx}}}\qquad(\nu=n-2)$$

## Ejemplo de la unidad (viscosidad vs concentración)

> [!example] Datos
> $b=5{,}4$; $S_E=0{,}796$; $S_{xx}=2{,}5$; $n=5\Rightarrow\nu=3$; $\alpha=0{,}05$.
> $t=\dfrac{5{,}4\sqrt{2{,}5}}{0{,}796}=\mathbf{10{,}73}$ → **muy superior** a cualquier crítico razonable → **se rechaza $H_0:\beta=0$**: al 5 % existe relación entre la concentración y la viscosidad.
> Error estándar del coeficiente: $\dfrac{0{,}796}{\sqrt{2{,}5}}=0{,}503$ (Excel: $0{,}5033$).

> [!warning] ⚠️ Valores de la tabla $t$ mal citados en la presentación
> - **Crítico de la prueba (p.15):** la presentación usa $t_c(\text{gr}=3;\ \alpha/2=0{,}025)=2{,}78$. Para $\nu=3$ el valor es **$3{,}182$** ($2{,}78$ corresponde a $\nu=4$).
> - **IC (p.16):** usa $t=2{,}16$ y obtiene $[4{,}32;\ 6{,}49]$ (el $2{,}16$ es el de $\nu=13$). Con $t=3{,}182$: $5{,}4\pm3{,}182\cdot0{,}503=5{,}4\pm1{,}60\Rightarrow$ **$[3{,}80;\ 7{,}00]$**, que **coincide con los "Lower/Upper 95 %" de Excel** ($3{,}798$ y $7{,}002$, p.19).
> - La **decisión (rechazar $H_0$) no cambia**. En el examen, usar siempre **$\nu=n-2$**.

## Los tres problemas integradores (p.20-25)

Mismo procedimiento con $n=10$ ($\nu=8$; $t_c=2{,}306$ bilateral, $\alpha=0{,}05$):

| Problema | $b$ | $S_E$ | $t$ | Decisión |
|---|:--:|:--:|:--:|---|
| pH → resistencia a la tracción | $10{,}7176$ | $1{,}5295$ | $31{,}82$ | **Rechaza** $H_0$ |
| Volumen procesado → consumo eléctrico | $0{,}18321$ | $4{,}72165$ | $70{,}49$ | **Rechaza** $H_0$ |
| Registros RFID → tiempo de respuesta | $0{,}08267$ | $1{,}12546$ | $66{,}72$ | **Rechaza** $H_0$ |

Detalle en [[Problemas integradores de regresión]].

## Lectura en Excel (p.19)

En la salida de **Análisis de datos → Regresión**, el **p-valor de "X Variable 1"** es el del test para la pendiente: aquí $0{,}00173<0{,}05$ → **se rechaza $\beta=0$**. Además $t^2=10{,}73^2=115{,}1=F$ ("Significance F" $=0{,}00173$, el mismo p-valor) ([[Regresión y correlación en Excel]]).

## 🔗 Relacionado
[[Error estándar de la estimación en regresión]] · [[Coeficiente de determinación]] · [[Método del valor p]] · [[Regresión y correlación en Excel]] · [[Problemas integradores de regresión]] · [[Intervalo de confianza para la media (muestra pequeña, t de Student)]] (la $t$ de Student, U8)
