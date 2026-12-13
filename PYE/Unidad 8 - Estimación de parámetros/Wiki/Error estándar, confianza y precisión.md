---
tags: [pye-u8, estimacion, error, confianza]
aliases: [Error estándar, Nivel de confianza, Precisión de un intervalo, Error máximo de estimación]
---
# ⚖️ Error estándar, confianza y precisión

*(U8 p.6-8 y Anexo 1 p.34-35; parcial teórico 2021, preg. 3.)*

## Error estándar de un estimador (p.7)

El **error estándar** de un estimador es **su desvío estándar** (de su distribución muestral).

| Estimador | Error estándar |
|---|---|
| $\bar x$ | $\sigma_{\bar x}=\dfrac{\sigma}{\sqrt n}$ (se estima con $S_x/\sqrt n$) |
| $S_x$ | $\dfrac{\sigma}{\sqrt{2n}}$ (se estima con $S_x/\sqrt{2n}$) |
| $\hat p$ | $\sqrt{\dfrac{p\,q}{n}}$ (se estima con $\sqrt{\hat p\hat q/n}$) |

## Error máximo y tolerancia

En un IC, el **error** es la distancia $\lvert\bar x-\mu\rvert$. Con confianza NC se puede asegurar que **no excederá**

$$E=z_1\,\frac{\sigma}{\sqrt n}\quad(\text{máximo error posible})\ =\ d\ \text{(tolerancia)}$$

El valor $z_1$ "traduce" el NC a un múltiplo del error estándar.

## Nivel de confianza (NC) (p.6)

- Lo fija **quien encarga el trabajo** (jefe de proceso, auditor), **no** quien construye el intervalo. Valores usuales: **0,90 · 0,95 · 0,99**.
- **Interpretación correcta:** de cada 100 intervalos construidos con el mismo método, **NC×100** contienen al verdadero parámetro; hay una probabilidad de error $=1-NC$.
- **NC = 1 es imposible**: exigiría $z_1=\infty$ y un intervalo infinito.

## Confianza vs. precisión

> [!important] Tensión confianza-precisión
> **Mayor NC ⟹ mayor $z_1$ ⟹ intervalo más ancho ⟹ menor precisión.** La **precisión** es **inversa** al tamaño del intervalo (parcial 2021, preg. 3: relación **inversa**).

- A **mayor $n$** ⟹ error estándar menor ⟹ intervalo más angosto (más preciso).
- Los $\pm z_1$ **simétricos** dan el IC de **mínima amplitud** para un NC dado.
- Para ganar precisión sin perder confianza hay que **aumentar $n$** → [[Tamaño de muestra para la media]].

## Valores críticos usados

| NC | $z_1$ (presentación) | Otras fuentes |
|:--:|:--:|:--:|
| 0,90 | **1,645** | 1,65 (TP9 resuelto) |
| 0,95 | **1,96** | 1,96 |
| 0,99 | **2,58** | 2,575 (apunte / TP9 resuelto) |

> [!warning] ⚠️ Diferencias de redondeo
> La presentación usa 1,645 / 1,96 / 2,58; los TP resueltos de otros años usan 1,65 y 2,575. Los límites cambian en la 3ª decimal; usá los de la presentación y mostrá el $z$ que usaste.

> [!example] Comparar NC (caudal, p.6, $\hat\mu=1{,}1263$, error estándar $0{,}0769$)
> 90 %: $[0{,}9999;\ 1{,}2527]$ (ancho $0{,}253$) · 95 %: $[0{,}9756;\ 1{,}2771]$ (ancho $0{,}302$) · 99 %: $[0{,}9279;\ 1{,}3248]$ (ancho $0{,}397$). Más confianza ⟹ **intervalo más ancho**.

## ⚠️ Interpretación frecuentista

Decir "con NC 0,90, de 100 muestras 90 tendrán una media dentro del intervalo" (p.6) es **impreciso**: lo correcto (p.7) es que **90 de cada 100 intervalos** construidos contendrán a **$\mu$** (la media muestral de cada muestra está siempre en el centro de su propio intervalo). El parámetro es **fijo**; lo aleatorio es el intervalo.

## 🔗 Relacionado
[[Intervalo de confianza para la media (muestra grande)]] · [[Tamaño de muestra para la media]] · [[Cuadro resumen de intervalos de confianza]] · [[Distribución muestral de la media]]
