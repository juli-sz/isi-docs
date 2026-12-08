---
tags: [tpla-u2, modelado, circuitos]
aliases: [Circuito RC, Circuito RLC, Ejemplo del circuito eléctrico]
---
# 🔌 Modelado de circuitos eléctricos (RC y RLC)

*(T2 f.36-37, 41, 92-158; Guía 1 §3, ejercicios 1 y 4-6 con circuitos y ejercicios 2-3 mecánicos.)* Es **el ejemplo conductor** de la unidad: de la ley de Kirchhoff a los polos y la respuesta en el tiempo.

## 1. Circuito RC (f.36-37, 41)

**Kirchhoff de tensiones:** la suma de caídas en un circuito serie es igual a la tensión aplicada.

$$e_1(t) = R\,i(t) + \frac{1}{C}\int i(t)\,dt \qquad e_2(t) = \frac{1}{C}\int i(t)\,dt$$

Con Laplace ($i \to I(s)$, $\int \to 1/s$): $E_1 = \left(R + \dfrac{1}{Cs}\right)I$, $E_2 = \dfrac{1}{Cs}I$ ⟹

$$\boxed{\frac{E_2(s)}{E_1(s)} = \frac{1}{RCs + 1}}\qquad \text{polo en } s=-\frac{1}{RC}$$

Respuesta al **escalón unitario**: $e_2(t) = 1 - e^{-t/RC}$ (**constante de tiempo** $\tau = RC$). Transitorio → régimen estable en $t \approx 4\tau$.

## 2. Circuito RLC serie (f.92-142)

$$e(t) = L\frac{di}{dt} + R\,i(t) + \frac{1}{C}\int i(t)\,dt$$

- **Salida = tensión en el capacitor:**

$$\frac{V_C(s)}{V(s)} = \frac{1}{LCs^2 + RCs + 1} = \frac{\omega_n^2}{s^2 + 2\zeta\omega_n s + \omega_n^2},\quad \omega_n=\frac{1}{\sqrt{LC}},\ \zeta = \frac{R}{2}\sqrt{\frac{C}{L}}$$

- **Salida = corriente:** $\dfrac{I(s)}{V(s)} = \dfrac{Cs}{LCs^2+RCs+1} = \dfrac{s}{Ls^2+Rs+1/C}$ (un **cero en el origen**).

**Los polos** son las raíces del denominador:

$$s_{1,2} = -\frac{R}{2L} \pm \sqrt{\left(\frac{R}{2L}\right)^2 - \frac{1}{LC}}$$

| Discriminante $\left(\frac{R}{2L}\right)^2 - \frac{1}{LC}$ | Polos | Respuesta |
|---|---|---|
| **> 0** | **reales distintos** (negativos) | **sobreamortiguada**: suma de exponenciales decrecientes |
| **= 0** | **doble real** | **críticamente amortiguada** |
| **< 0** ("es negativo", f.131) | **complejos conjugados** $-\sigma \pm j\omega_d$ | **subamortiguada**: senoidal × exponencial decreciente |

Siempre $\operatorname{Re}(s)<0$ si $R>0$ ⟹ **estable**.

### Cómo se obtiene la respuesta en el tiempo (f.100-158)

1. Entrada $V(s)$ (escalón $1/s$, senoide $\omega/(s^2+\omega^2)$…).
2. $V_C(s) = G(s)\,V(s)$.
3. **Hallar las raíces del denominador** (polos).
4. **[[Antitransformada y fórmula de Heaviside|Heaviside]]**: $v_C(t)=\sum \dfrac{P(p_k)}{Q'(p_k)}e^{p_kt}$ — **residuos** reales para polos reales; para **pares conjugados** los residuos también son conjugados y la suma da **senos/cosenos** (f.153-155).
5. Con **entrada senoidal** aparecen, además de los polos del sistema, los polos $\pm j\omega$ de la entrada: la respuesta = **transitorio** (polos del sistema) + **régimen estable senoidal** (polos de la entrada) (f.150-155).

## 3. Sistema mecánico (Guía 1, ejercicio 2)

$$u(t) = k\,y(t) + m\frac{d^2y}{dt^2} + b\frac{dy}{dt} \;\Rightarrow\; \frac{Y(s)}{U(s)} = \frac{1}{ms^2 + bs + k}$$

Es el **mismo modelo** que el RLC con $m\leftrightarrow L$, $b \leftrightarrow R$, $k \leftrightarrow 1/C$ ([[Modelos matemáticos y función de transferencia#Analogía eléctrico-mecánica (isomorfismo)|analogía]]).

> [!warning] ⚠️ Ejercicios con figura
> Los ejercicios eléctricos 1, 4, 5 y 6 y el mecánico 3 de la Guía 1 dependen de **figuras** (o de una ecuación cuya agrupación no se distingue en el texto del PDF), así que **no se resuelven acá**. El método es el de esta nota: **ecuación de cada componente → Laplace → despejar → diagrama de bloques**.

## 🔗 Relacionado
[[Modelos matemáticos y función de transferencia]] · [[Polos y ceros]] · [[Transformada de Laplace]]
