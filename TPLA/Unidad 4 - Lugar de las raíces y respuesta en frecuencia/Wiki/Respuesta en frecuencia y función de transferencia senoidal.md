---
tags: [tpla-u4, frecuencia]
aliases: [Respuesta en frecuencia, Función de transferencia senoidal, FT senoidal]
---
# 〰️ Respuesta en frecuencia y función de transferencia senoidal

*(T4 f.57-77; Guía 4 §1.3 a-b; Ogata cap. 7 §7-1.)*

## Qué es

**Respuesta en frecuencia** = **respuesta en estado estable** de un sistema a una **entrada senoidal**, **monitoreada sobre un intervalo de frecuencias** (f.58-59). Es lo que **queda** cuando los transitorios ya decayeron a cero (f.59).

> [!question] Si los sistemas de control no se diseñan para senoidales, ¿para qué sirve?
> Porque la **forma en que el sistema responde a una senoidal** es una **fuente muy útil de información** para el **análisis y diseño** (f.60): da **estabilidad**, **estabilidad relativa** y **ancho de banda**, y se puede **medir experimentalmente** sin conocer el modelo.

## Qué le pasa a la senoidal (f.61-62)

Si a un sistema **lineal estable** se aplica una senoidal:

- La salida es **otra senoidal de la misma frecuencia**.
- Puede **diferir en amplitud** y en **fase**:
  - **Magnitud** (razón de amplitud, ganancia) = $\dfrac{\text{amplitud de salida}}{\text{amplitud de entrada}}$.
  - **Fase** = corrimiento de la salida respecto de la entrada.
- La variación de magnitud y fase con $\omega$ es la **respuesta en frecuencia**.

## La función de transferencia senoidal (f.63-69)

Con $G(s)$ y entrada $x(t)=X\sin\omega t$, se descompone la salida en fracciones parciales: **términos transitorios** (desaparecen si el sistema es estable) + **términos de estado estable**. Queda:

$$y_{ss}(t)=X\,\lvert G(j\omega)\rvert\,\sin\!\big(\omega t+\phi\big),\qquad \phi=\angle G(j\omega)$$

Se obtiene reemplazando **$s=j\omega$**: $G(j\omega)$ es la **función de transferencia senoidal** (o **función de respuesta en frecuencia**). Se la separa en **parte real e imaginaria** (multiplicando numerador y denominador por el conjugado del denominador) o en **módulo y fase**:

$$G(j\omega)=\operatorname{Re}+j\operatorname{Im}=M(\omega)\,e^{j\phi(\omega)},\quad M=\sqrt{\operatorname{Re}^2+\operatorname{Im}^2},\ \ \phi=\operatorname{atan2}(\operatorname{Im},\operatorname{Re})$$

> [!important] Idea clave
> **$G(j\omega)$ es $G(s)$ evaluada sobre el eje imaginario.** Se "lee" la FT a lo largo del eje $j\omega$ del plano $s$.

> [!tip] Cálculo de la fase
> $\angle\dfrac{N}{D}=\angle N-\angle D$ y $\angle(AB)=\angle A+\angle B$. Para $a+jb$: $\operatorname{atan2}(b,a)$ (cuidar el **cuadrante**: $-5+j3$ no es $\arctan(-3/5)$).

## Ejemplo clásico: circuito RC (f.76-77)

$$G(s)=\frac{1}{RCs+1}\Rightarrow G(j\omega)=\frac{1}{1+j\omega T}\ (T=RC)$$

$$\lvert G\rvert=\frac{1}{\sqrt{1+\omega^2T^2}},\qquad \phi=-\arctan(\omega T)$$

- $\omega\ll1/T$: $\lvert G\rvert\approx1$ (0 dB), fase $\approx0^\circ$ (pasa todo).
- $\omega=1/T$ (**frecuencia de corte**): $\lvert G\rvert=\dfrac{1}{\sqrt2}$ ($-3$ dB), fase $-45^\circ$.
- $\omega\gg1/T$: $\lvert G\rvert\approx\dfrac{1}{\omega T}$ (cae **20 dB por década**), fase $\to-90^\circ$. Es un **filtro pasa-bajos**.

## Representaciones gráficas (Guía 4 §1.3 b)

| Representación | Qué muestra |
|---|---|
| **Diagrama de Bode** | Dos gráficas: **magnitud (dB)** y **fase (°)** vs. $\log\omega$ → [[Diagrama de Bode]] |
| **Diagrama polar / de Nyquist** | **Una sola gráfica**: $G(j\omega)$ en el plano complejo, $\omega$ como parámetro → [[Diagrama polar y de Nyquist]] |
| **Diagrama de magnitud-fase (Nichols)** | Magnitud (dB) en función de la fase; se menciona en Ogata, **no** está en las filminas |

## Conceptos útiles (Guía 4 §1.3 d)

- **Decibel:** $\;\lvert G\rvert_{dB}=20\log_{10}\lvert G\rvert$.
- **Octava:** intervalo entre $\omega$ y $2\omega$. **Década:** entre $\omega$ y $10\omega$. **$20$ dB/década $=6$ dB/octava**.
- **Frecuencia de corte** (quiebre): donde la asíntota cambia de pendiente ($\omega=1/T$ en un polo/cero real); en un pasa-bajos, donde la magnitud cae **3 dB**.
- **Ancho de banda:** el rango de frecuencias hasta la **frecuencia de corte** (magnitud $3$ dB por debajo de la de baja frecuencia): indica **qué tan rápido** responde el sistema y cuánto **ruido** deja pasar.

## 🔗 Relacionado
[[Respuesta en frecuencia desde polos y ceros]] · [[Diagrama de Bode]] · [[Diagrama polar y de Nyquist]] · [[Modelado de circuitos eléctricos (RC y RLC)]]
