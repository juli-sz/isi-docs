---
tags: [tpla-u3, respuesta]
aliases: [Respuesta transitoria, Régimen estable, Parámetros de la respuesta transitoria]
---
# 📈 Respuesta transitoria y estable

*(T3 f.2-11; Ogata §5-1 a §5-3, pp. 159-180.)*

Si el sistema es **estable**, ante una entrada su salida pasa **secuencialmente** por dos etapas:

1. **Respuesta transitoria:** parte de la respuesta total que **tiende a desaparecer** con el tiempo. Su duración se relaciona con la **rapidez de respuesta**.
2. **Respuesta en estado estable (permanente):** la que **permanece** cuando el transitorio ya desapareció; se relaciona con la **precisión** (ahí ya no intervienen las alteraciones del período de transición).

## Parámetros del transitorio (f.7-10)

Típicamente: un **tiempo de subida** que lleva a un **sobreimpulso**, que se **amortigua** hasta estabilizarse en el valor requerido.

| Parámetro | Definición |
|---|---|
| **Máximo sobreimpulso $M_p$** (%) | **Valor pico máximo** de la curva medido **desde el valor final**: $M_p=\dfrac{c_{\max}-c_\infty}{c_\infty}\cdot100\,\%$ |
| **Tiempo de subida $t_r$** | Intervalo en que la señal pasa del **10 % al 90 %** de su valor final (según la filmina) |
| **Tiempo de establecimiento $t_s$** | Intervalo para que **finalice el transitorio** y la salida quede dentro de una **banda** (típicamente **2 %** o **5 %**) del valor final |

> [!warning] ⚠️ Filmina vs libro
> Ogata (§5-3, p. 170) define $t_r$ como del **10 al 90 %**, del **5 al 95 %** o del **0 al 100 %**: para **sistemas subamortiguados de segundo orden** se usa normalmente **0-100 %**; el **10-90 %** es para **sobreamortiguados**. Además define **tiempo de retardo $t_d$** (50 %) y **tiempo pico $t_p$** (primer pico).

## Complemento: sistema de segundo orden estándar (Ogata §5-3)

$$\frac{C}{R}=\frac{\omega_n^2}{s^2+2\zeta\omega_ns+\omega_n^2}\quad(0<\zeta<1)$$

| Magnitud | Fórmula |
|---|---|
| Sobreimpulso | $M_p = e^{-\pi\zeta/\sqrt{1-\zeta^2}}\cdot100\,\%$ (depende **solo de $\zeta$**) |
| Tiempo pico | $t_p=\dfrac{\pi}{\omega_n\sqrt{1-\zeta^2}}$ |
| Establecimiento (2 %) | $t_s\approx\dfrac{4}{\zeta\omega_n}$ (5 %: $\dfrac{3}{\zeta\omega_n}$) |

> [!note] No está en las filminas
> Se incluye porque los parámetros $M_p$ y $t_s$ de la filmina se **calculan** así en los ejercicios de diseño con polos dominantes ([[LGR - concepto y condiciones|lugar de las raíces]]).

## Relación con el diseño

La rapidez ($t_r$, $t_s$) y el amortiguamiento ($M_p$) se negocian con la precisión y la estabilidad relativa: [[Parámetros de diseño de un sistema de control]].

## 🔗 Relacionado
[[Error en estado estable]] · [[Estabilidad de sistemas lineales]] · [[Polos y ceros]]
