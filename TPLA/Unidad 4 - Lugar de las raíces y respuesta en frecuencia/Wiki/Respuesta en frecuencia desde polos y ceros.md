---
tags: [tpla-u4, frecuencia, polos-y-ceros]
aliases: [Método gráfico polos y ceros, Respuesta en frecuencia geométrica]
---
# 📐 Respuesta en frecuencia a partir del patrón de polos y ceros

*(T4 f.78-87; Ogata §7-1.)* La **magnitud** y la **fase** de $G(j\omega)$ se pueden hallar **gráficamente** desde las posiciones de los polos y ceros en el plano $s$ (f.78).

## Idea (f.78-80)

Si $G(s)=\dfrac{K(s-z_1)\cdots(s-z_m)}{(s-p_1)\cdots(s-p_n)}$ y la entrada es senoidal, $s=j\omega$ es un **punto sobre el eje imaginario**. Cada factor $(j\omega-p)$ es un **vector** que va **del polo (o cero) al punto $j\omega$**:

- su **longitud** es el **módulo** del factor,
- su **ángulo** con el eje real es la **fase** del factor.

## Procedimiento (f.82-83)

1. **Graficar** la posición de cada polo y cada cero.
2. **Marcar** el punto $j\omega$ (para el $\omega$ de interés).
3. **Dibujar** una línea de **cada polo y cada cero** a ese punto.
4. **Medir** longitudes $\ell_{z_i},\ \ell_{p_j}$ y ángulos $\theta_{z_i},\ \theta_{p_j}$.

$$\boxed{\lvert G(j\omega)\rvert=K\,\frac{\prod \ell_{z_i}}{\prod \ell_{p_j}}}\qquad\boxed{\angle G(j\omega)=\sum\theta_{z_i}-\sum\theta_{p_j}}$$

(**Suma de ángulos de los ceros menos suma de ángulos de los polos**, f.83.)

## Ejemplo mínimo (un polo real $G=\dfrac{1}{s+a}$)

El vector del polo $-a$ al punto $j\omega$ tiene longitud $\sqrt{a^2+\omega^2}$ y ángulo $\arctan(\omega/a)$:

$$\lvert G\rvert=\frac{1}{\sqrt{a^2+\omega^2}},\quad\angle G=-\arctan\frac{\omega}{a}$$

Para $\omega=0$: $\lvert G\rvert=1/a$, fase $0^\circ$. Para $\omega\to\infty$: $\lvert G\rvert\to0$, fase $\to-90^\circ$. Es el mismo resultado que el algebraico ([[Respuesta en frecuencia y función de transferencia senoidal]]).

## Qué se aprende al mirar el plano $s$

- Un **polo cerca del eje $j\omega$** hace que su vector sea **corto** ⇒ **pico de magnitud** (resonancia) cuando $\omega$ pasa cerca de $\operatorname{Im}(p)$.
- Un **cero cerca del eje** hace que $\lvert G\rvert$ **caiga** cerca de esa frecuencia.
- Un **cero en el semiplano derecho** aporta **fase negativa** (de "fase no mínima"), lo que **empeora** el [[Márgenes de ganancia y de fase|margen de fase]].

## 🔗 Relacionado
[[Polos y ceros]] · [[Diagrama de Bode]] · [[Diagrama polar y de Nyquist]]
