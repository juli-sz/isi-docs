---
tags: [pye-u10, regresion, excel]
aliases: [Regresión en Excel, Excel regresión y correlación, Análisis de datos regresión, Línea de tendencia]
---
# 🖥️ Regresión y correlación en Excel

*(U10 p.17-19.)*

## 1. Con el gráfico: línea de tendencia (p.17)

1. Cargar $x$ e $y$ en **dos columnas**; seleccionarlas → **Insertar → Gráficos → Dispersión**.
2. Clic derecho sobre un punto → **Agregar línea de tendencia**.
3. En el panel: tildar **Mostrar ecuación** y **Mostrar valor de R²**.

> [!note] Excel muestra solo $R^2$
> Para obtener $r$ hay que hacer **$r=\sqrt{R^2}$**, y **ponerle el signo de la pendiente** (la raíz da siempre positivo). Las **sumas de cuadrados** se obtienen con una planilla de cálculo.

## 2. Con funciones, sin gráfico (p.18)

| Qué se obtiene | Función |
|---|---|
| Pendiente $b$ | `PENDIENTE(datos y; datos x)` |
| Ordenada $a$ | `INTERSECCION.EJE(datos y; datos x)` |
| Coeficiente $r$ | `COEF.DE.CORREL(datos x; datos y)` |
| Pronóstico de $Y$ | `PRONOSTICO(valor de x; datos y; datos x)` — en Excel 365: `PRONOSTICO.LINEAL(...)` |

(Las dos de pronóstico equivalen a calcular $a+b\,x$.) La presentación nombra las funciones con "datos de $x$ e $y$"; el **orden de los argumentos** en `PENDIENTE`, `INTERSECCION.EJE` y `PRONOSTICO` es **(y conocidos; x conocidos)** — verificarlo en el asistente de la función.

## 3. Test de hipótesis: Datos → Análisis de datos → Regresión (p.18-19)

Completar la plantilla (rango $Y$, rango $X$) y Excel abre una hoja **SUMMARY OUTPUT**. Con los datos de viscosidad vs concentración:

| Bloque | Valores (p.19) | Qué es |
|---|---|---|
| **Multiple R** | $0{,}98722$ | $\lvert r\rvert$ (siempre $\ge0$) |
| **R Square** | $0{,}97460$ | $r^2$ |
| Adjusted R Square | $0{,}96613$ | $R^2$ ajustado por el número de variables |
| **Standard Error** | $0{,}79582$ | $S_E$ ([[Error estándar de la estimación en regresión]]) |
| Observations | $5$ | $n$ |

**ANOVA:**

| | gl | SS | MS | F | Significance F |
|---|:--:|:--:|:--:|:--:|:--:|
| **Regresión** | 1 | $72{,}9$ | $72{,}9$ | $115{,}105$ | $0{,}00173$ |
| **Residual** | 3 | $1{,}9$ | $0{,}6333$ | | |
| **Total** | 4 | $74{,}8$ | | | |

**Coeficientes:**

| | Coeficiente | Error estándar | Estadístico $t$ | Valor-p | Inferior 95 % | Superior 95 % |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| **Intercepción** ($a$) | $2{,}7$ | $0{,}8347$ | $3{,}235$ | $0{,}0480$ | $0{,}0437$ | $5{,}3563$ |
| **X Variable 1** ($b$) | $5{,}4$ | $0{,}5033$ | $10{,}729$ | $0{,}00173$ | $3{,}7982$ | $7{,}0018$ |

> [!tip] Cómo leer la salida
> - El **valor-p de "X Variable 1"** es el del **test para la pendiente**: $0{,}00173<0{,}05$ → **se rechaza $H_0:\beta=0$** ([[Inferencia para la pendiente]]).
> - **SS regresión $=$ SCR, SS residual $=$ SCE, SS total $=$ SCT** ([[Sumas de cuadrados y variación explicada]]).
> - $F=t^2$ para regresión simple ($115{,}1=10{,}73^2$) y su "Significance F" **es el mismo valor-p**.
> - Los límites "Inferior/Superior 95 %" de la pendiente son el **IC de $\beta$**.

## 🔗 Relacionado
[[Método de mínimos cuadrados]] · [[Coeficiente de determinación]] · [[Inferencia para la pendiente]] · [[Regresión lineal simple]]
