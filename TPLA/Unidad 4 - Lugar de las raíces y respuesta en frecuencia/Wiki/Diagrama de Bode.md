---
tags: [tpla-u4, frecuencia, bode]
aliases: [Bode, Diagramas de Bode, Traza de Bode, Decibel]
---
# 📉 Diagrama de Bode

*(T4 f.88-108; Guía 4 §1.2 a, §1.3 c-d; Ogata §7-2.)* Nombrado por **Hendrik W. Bode**. Caracteriza la respuesta en frecuencia con **dos gráficas** (f.89-91):

1. **Magnitud:** $20\log_{10}\lvert G(j\omega)\rvert$ **(dB)** vs. $\omega$ en **escala logarítmica**.
2. **Fase:** $\angle G(j\omega)$ **(grados o rad)** vs. $\omega$ en **escala logarítmica**.

## Por qué decibeles y escala logarítmica (Guía 4 §1.2 a)

- **Productos → sumas:** $\lvert G\rvert=\lvert G_1\rvert\lvert G_2\rvert\cdots\Rightarrow 20\log\lvert G\rvert=\sum20\log\lvert G_i\rvert$ (f.93-94). La traza de un sistema **se arma sumando** las de sus elementos; igual con la **fase** (f.95).
- **Gran intervalo** de magnitudes y de frecuencias en un solo gráfico (f.95).
- Conduce a **aproximaciones asintóticas por rectas** (f.95), fáciles de trazar a mano.

| Magnitud | dB |
|---|---|
| $1$ | $0$ |
| $2$ | $\approx6$ |
| $10$ | $20$ |
| $0{,}1$ | $-20$ |
| $\tfrac{1}{\sqrt2}\approx0{,}707$ | $\approx-3$ |

## Elementos básicos (f.96-108)

Se **descompone** $G(j\omega)$ en estos elementos y se **suman** sus trazas.

| Elemento | Magnitud (dB) | Fase |
|---|---|---|
| **Ganancia $K$** | $20\log K$ (**recta horizontal**) | $0^\circ$ (si $K>0$) |
| **Polo en el origen** $\dfrac1{j\omega}$ | $-20\log\omega$: recta de **$-20$ dB/dec**, pasa por $0$ dB en $\omega=1$ | **$-90^\circ$** constante |
| **Cero en el origen** $j\omega$ | $+20\log\omega$: **$+20$ dB/dec**, $0$ dB en $\omega=1$ | **$+90^\circ$** |
| **Polo real** $\dfrac{1}{1+j\omega T}$ | $\approx0$ dB para $\omega<1/T$; **$-20$ dB/dec** para $\omega>1/T$ | $0^\circ\to-90^\circ$; **$-45^\circ$ en $\omega=1/T$** |
| **Cero real** $1+j\omega T$ | $0$ dB hasta $1/T$; luego **$+20$ dB/dec** | $0^\circ\to+90^\circ$; $+45^\circ$ en $1/T$ |

**Polo real (f.103-106):**
- La **frecuencia de corte o de quiebre** es $\omega=1/T$ (donde se cortan las dos asíntotas).
- Las **dos rectas** son la **aproximación asintótica**; el **error máximo** está **en el quiebre** y vale **$\approx3$ dB** (exactamente $-3{,}01$ dB).
- Fase: $-\arctan(\omega T)$: $\to0^\circ$ a baja frecuencia, $\to-90^\circ$ a alta, $-45^\circ$ en el quiebre.
- El **cero real** es el **espejo** del polo (magnitud y fase con signo opuesto).

> [!note] Complemento (Ogata §7-2; no está en las filminas)
> **Polo complejo** $\dfrac{\omega_n^2}{s^2+2\zeta\omega_ns+\omega_n^2}$: asíntota $0$ dB y luego **$-40$ dB/dec** desde $\omega_n$; fase $0^\circ\to-180^\circ$ (**$-90^\circ$ en $\omega_n$**). Con $\zeta<0{,}707$ aparece un **pico de resonancia** $M_r=\dfrac{1}{2\zeta\sqrt{1-\zeta^2}}$ en $\omega_r=\omega_n\sqrt{1-2\zeta^2}$.

## Cómo trazar un Bode a mano

1. Escribir $G(j\omega)$ en **forma estándar** (cada factor como $1+j\omega T$, ganancia $K$ aparte).
2. Marcar las **frecuencias de quiebre** $1/T_i$ sobre el eje.
3. **Magnitud:** empezar con la pendiente de baja frecuencia (según nº de integradores $N$: $-20N$ dB/dec) pasando por $20\log K$ (en $\omega=1$); en cada quiebre de **polo**: $-20$ dB/dec más; de **cero**: $+20$ dB/dec.
4. **Fase:** sumar las contribuciones de cada elemento (suave: $\pm45^\circ$ en cada quiebre).
5. Corregir con el $\pm3$ dB en los quiebres (si hace falta).

## Utilidad para el diseño

Del Bode se leen directamente los [[Márgenes de ganancia y de fase|márgenes de ganancia y de fase]], las **frecuencias de cruce** y el **ancho de banda**. Un sistema es **estable** (lazo cerrado, si $G$ de lazo abierto es de fase mínima) si el **margen de fase** y el **de ganancia** son **positivos**: se cruza $0$ dB **antes** de que la fase llegue a $-180^\circ$.

## 🔗 Relacionado
[[Respuesta en frecuencia y función de transferencia senoidal]] · [[Diagrama polar y de Nyquist]] · [[Bode y Nyquist con MATLAB y SciLab]] · [[Preguntas TPLA U4]]
