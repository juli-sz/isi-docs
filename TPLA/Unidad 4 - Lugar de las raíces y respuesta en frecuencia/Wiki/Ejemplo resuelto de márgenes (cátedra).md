---
tags: [tpla-u4, frecuencia, margenes, ejemplo]
aliases: [Ejemplo márgenes cátedra, Ejercicio de ejemplo respuesta en frecuencia]
---
# 📝 Ejemplo resuelto de márgenes (cátedra) y práctica de la Guía 4

*(U4-Ejercicio de Ejemplo – Respuesta en Frecuencia; Guía 4 §2.)* Teoría: [[Márgenes de ganancia y de fase]].

## A. Ejemplo de la cátedra

**Dato:** $G(s)=\dfrac{K(s+2.7)}{s^2}$, $H(s)=1$, **MF $=28^\circ$.** Hallar $\omega_{cg}$, $K$, $\omega_{cf}$ y MG.

### a) $\omega_{cg}$ (condición de **ángulo**)

Se usa $\angle G(j\omega)=-180^\circ+MF$ con $s=j\omega$:

$$\angle K+\angle(j\omega+2{,}7)-\angle(j\omega)^2=-180^\circ+28^\circ=-152^\circ$$

- $\angle K=0^\circ$ ($K>0$); $\ \angle(j\omega+2{,}7)=\arctan\dfrac{\omega}{2{,}7}$; $\ \angle(j\omega)^2=2\cdot90^\circ=180^\circ$.
- $\arctan\dfrac{\omega}{2{,}7}-180^\circ=-152^\circ\ \Rightarrow\ \arctan\dfrac{\omega}{2{,}7}=28^\circ$

$$\omega_{cg}=2{,}7\cdot\tan28^\circ=\mathbf{1{,}44}\ \text{rad/s}$$

### b) $K$ (condición de **magnitud**)

$$\left\lvert\frac{K(j\omega+2{,}7)}{(j\omega)^2}\right\rvert=1\Rightarrow K=\frac{\omega_{cg}^2}{\sqrt{\omega_{cg}^2+2{,}7^2}}=\frac{1{,}44^2}{\sqrt{1{,}44^2+2{,}7^2}}=\frac{2{,}07}{3{,}06}\approx\mathbf{0{,}67}$$

### c) $\omega_{cf}$

$\arctan\dfrac{\omega}{2{,}7}-180^\circ=-180^\circ\Rightarrow\omega=0$ ⇒ **$\omega_{cf}=0$**.

### d) MG

Como $\omega_{cf}=0$ **no existe** en el intervalo analizado (la fase nunca vuelve a $-180^\circ$ para $\omega>0$) ⇒ **$MG=\infty$**.

> [!tip] Fórmula general para $G=\dfrac{K(s+a)}{s^2}$
> $\omega_{cg}=a\tan MF$ y $K=\dfrac{\omega_{cg}^2}{\sqrt{\omega_{cg}^2+a^2}}=a\,\sin MF\,\tan MF$.

## B. Guía 4 §2.2 (misma consigna: MF dado)

Todas con $H=1$ y $G=\dfrac{K(s+a)}{s^n}$.

### $n=2$ (ejercicios 1, 2, 7, 10): se resuelven **igual**

| Ej. | $a$ | MF | $\omega_{cg}=a\tan MF$ | $K=a\sin MF\tan MF$ | $\omega_{cf}$ | MG |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| 1 | $2{,}7$ | $38^\circ$ | $2{,}11$ | $1{,}30$ | $0$ | $\infty$ |
| 2 | $3{,}6$ | $48^\circ$ | $4{,}00$ | $2{,}97$ | $0$ | $\infty$ |
| 7 | $2{,}5$ | $26^\circ$ | $1{,}22$ | $0{,}53$ | $0$ | $\infty$ |
| 10 | $2{,}2$ | $51^\circ$ | $2{,}72$ | $2{,}11$ | $0$ | $\infty$ |

*(Valores calculados aquí con la fórmula anterior; el ejemplo de la cátedra reproduce $1{,}44$ y $0{,}67$ para $a=2{,}7$, MF $=28^\circ$.)*

### $n=6$ (ejercicios 5, 6, 11, 12)

La fase de $s^6$ es $-540^\circ\equiv-180^\circ$ (mod $360^\circ$), así que $\omega_{cg}=a\tan MF$ **igual que $n=2$**; cambia el módulo:

$$K=\frac{\omega_{cg}^{6}}{\sqrt{\omega_{cg}^2+a^2}}$$

con $\omega_{cf}=0$ y $MG=\infty$. (Se resuelve igual; no se tabulan aquí.)

### $n=4$ (ejercicios 3, 4, 8, 9)

> [!warning] ⚠️ A confirmar con la cátedra
> Con $s^4$ la fase de $G$ es $\arctan\dfrac\omega a-360^\circ\equiv\arctan\dfrac\omega a$, que **está entre $0^\circ$ y $90^\circ$**: el margen de fase resultante es $MF=180^\circ+\arctan\dfrac\omega a-360^\circ=\arctan\dfrac\omega a-180^\circ<0$ **para todo $\omega$**. Un **$MF$ positivo** (54°, 56°, 31°, 26°) **no tiene solución con $K>0$**. Si la consigna espera aplicar la **misma fórmula** que en $n=2$ ($\omega_{cg}=a\tan MF$) se obtiene un resultado **formal**, pero **no cumple la condición de ángulo**. **Consultar con el docente** antes de entregarlo.

## C. Guía 4 §2.1: Bode con ecuación conocida (resolución analítica)

Las figuras de §2.1 y §2.3 **no se pudieron leer** en este apunte; para los que **traen la FT en el título** se calcula directamente:

| Ejercicio | $G(s)$ | $\omega_{cg}$ | MF | $\omega_{cf}$ / MG | Conclusión |
|---|---|---|---|---|---|
| **1** | $\dfrac{25}{s^2+4s+25}$ | $\sqrt{34}=5{,}83$ | $\approx68{,}9^\circ$ | no existe ($\infty$) | **Estable** |
| **3 (arriba)** | $\dfrac{1}{s^2+0{,}8s+1}$ | $\sqrt{1{,}36}=1{,}17$ | $\approx68{,}9^\circ$ | no existe ($\infty$) | **Estable** |
| **3 (abajo)** | $\dfrac{1}{s(s+1)}$ | $0{,}786$ | $\approx51{,}8^\circ$ | no existe ($\infty$) | **Estable** |

Ejemplo del cálculo (ej. 1): $\lvert G\rvert=1\Rightarrow(25-\omega^2)^2+16\omega^2=625\Rightarrow\omega^2=34$; en ese $\omega$ el denominador vale $-9+j\,23{,}3$ (ángulo $111^\circ$) ⇒ $\angle G=-111^\circ$ ⇒ $MF=69^\circ$.

> [!note] Cómo se leen los márgenes en las figuras (para el resto)
> **MG:** a la frecuencia donde la fase cruza $-180^\circ$, **cuántos dB faltan para llegar a $0$ dB** (positivo si la curva está por debajo de $0$ dB). **MF:** a la frecuencia donde la magnitud cruza $0$ dB, **cuántos grados separan la fase de $-180^\circ$** (positivo si está por encima). **Estable** si ambos son positivos; **límite** si son nulos; **inestable** si alguno es negativo. En el **polar**: el MG se mide donde la traza corta el eje real negativo (¿entre $0$ y $-1$ o más allá?), el MF donde corta la circunferencia unitaria.

## 🔗 Relacionado
[[Márgenes de ganancia y de fase]] · [[Criterio de estabilidad de Nyquist]] · [[Diagrama de Bode]] · [[Preguntas TPLA U4]]
