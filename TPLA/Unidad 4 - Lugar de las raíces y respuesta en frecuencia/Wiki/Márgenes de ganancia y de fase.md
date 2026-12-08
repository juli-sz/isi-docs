---
tags: [tpla-u4, frecuencia, margenes]
aliases: [Margen de ganancia, Margen de fase, Estabilidad relativa, Frecuencia de cruce]
---
# 📏 Márgenes de ganancia y de fase

*(T4 f.136-145; Guía 4 §1.2 b-c; Ogata §7-7, pp. 462-477.)* Miden la **estabilidad relativa**: **qué tan lejos** está el sistema de volverse inestable. Se definen sobre el lazo abierto $G(j\omega)H(j\omega)$.

## Frecuencias de cruce

| Frecuencia | Símbolo | Condición |
|---|---|---|
| **Cruce de ganancia** | $\omega_{cg}$ | $\lvert G(j\omega)H(j\omega)\rvert=1$ ($0$ dB) |
| **Cruce de fase** | $\omega_{cf}$ | $\angle G(j\omega)H(j\omega)=-180^\circ$ |

## Margen de ganancia (MG) (f.136-137)

**Factor** en que se puede **aumentar la ganancia** antes de llegar a la inestabilidad: cuánto debe crecer la magnitud en $\omega_{cf}$ para llegar a $1$.

$$\boxed{K_g=\frac{1}{\lvert G(j\omega_{cf})H(j\omega_{cf})\rvert}},\qquad MG_{dB}=-20\log\lvert G(j\omega_{cf})H(j\omega_{cf})\rvert$$

## Margen de fase (MF) (f.138-139)

**Ángulo** adicional de atraso que llevaría al sistema al límite: **ángulo que debe girar la traza** para que el punto de **magnitud unitaria** pase por $-1$.

$$\boxed{MF=\gamma=180^\circ+\angle G(j\omega_{cg})H(j\omega_{cg})}$$

## Cómo se leen y qué signo tienen

| | **Bode** | **Polar** | Estable si |
|---|---|---|---|
| **MG** | distancia en dB **entre $0$ dB y la curva de magnitud**, medida en $\omega_{cf}$ | $\dfrac{1}{\text{distancia al origen del punto donde la traza corta el eje real negativo}}$ | **$MG>0$ dB** (curva **por debajo** de $0$ dB en $\omega_{cf}$; corte **entre $0$ y $-1$**) |
| **MF** | distancia **entre la curva de fase y $-180^\circ$** en $\omega_{cg}$ | ángulo entre el eje real negativo y el punto donde la traza **corta la circunferencia unitaria** | **$MF>0$** (fase **por encima** de $-180^\circ$ en $\omega_{cg}$) |

- **Ambos positivos ⇒ estable** (para sistemas de **fase mínima**, sin polos de lazo abierto a la derecha).
- **Ambos nulos ⇒ límite** de la estabilidad ($G H$ pasa justo por $-1$).
- **Alguno negativo ⇒ inestable**.
- **Si $\omega_{cf}$ no existe** (la fase nunca llega a $-180^\circ$) **⇒ $MG=\infty$**.

> [!tip] Diseño típico (Ogata p. 467)
> Para buen comportamiento: **MF entre $30^\circ$ y $60^\circ$** y **MG $>6$ dB**. Sirve además como **pauta**: en un sistema de segundo orden $\zeta\approx MF/100$ (para $\zeta\le0{,}6$): más MF ⇒ **más amortiguamiento** ⇒ **menos sobreimpulso**.

> [!warning] ⚠️ MG "$>1$" en MATLAB
> `margin` de **MATLAB** devuelve el **MG en valor absoluto** (veces), **no en dB**: $20\log_{10}(Gm)$ para pasarlo. **SciLab** (`g_margin`) lo da en **dB**. → [[Bode y Nyquist con MATLAB y SciLab]]

## Cálculo analítico (como lo hace la cátedra)

1. **$\omega_{cg}$ a partir del MF dado:** de $\angle GH(j\omega)=-180^\circ+MF$.
2. **$K$:** de $\lvert GH(j\omega_{cg})\rvert=1$.
3. **$\omega_{cf}$:** de $\angle GH(j\omega)=-180^\circ$.
4. **MG:** $\dfrac{1}{\lvert GH(j\omega_{cf})\rvert}$.

Ejemplo completo: [[Ejemplo resuelto de márgenes (cátedra)]].

## 🔗 Relacionado
[[Criterio de estabilidad de Nyquist]] · [[Diagrama de Bode]] · [[Diagrama polar y de Nyquist]] · [[Parámetros de diseño de un sistema de control]] · [[Preguntas TPLA U4]]
