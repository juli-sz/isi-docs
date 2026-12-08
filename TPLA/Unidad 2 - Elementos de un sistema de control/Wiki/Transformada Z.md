---
tags: [tpla-u2, transformada-z, discreto]
aliases: [Transformada Z, Transformada Zeta, Antitransformada Z]
---
# 🔁 Transformada Z

*(T2 f.159-219.)* Es a los sistemas de **tiempo discreto** lo que **Laplace** es a los de tiempo continuo (f.166): convierte **ecuaciones en diferencias** lineales e invariantes en **ecuaciones algebraicas** en el plano $z$ (f.165).

## Definición (f.191-193)

Se parte del tren de impulsos de una señal muestreada, $x^*(t)=\sum x(kT)\delta(t-kT)$, se aplica Laplace ($\delta(t-kT)\to e^{-kTs}$) y se hace el **cambio de variable** $z=e^{sT}$:

$$\boxed{F(z) = \mathcal{Z}\{f(kT)\} = \sum_{k=0}^{\infty} f(kT)\,z^{-k}}$$

Cada período de retardo da un impulso multiplicado por $z^{-k}$.

## Propiedades y teoremas (f.194-200)

Se supone $f(t)=0$ para $t<0$.

| Propiedad | Fórmula |
|---|---|
| **Linealidad** | $\mathcal{Z}\{af+bg\}=aF(z)+bG(z)$ |
| **Desplazamiento (retardo)** | $\mathcal{Z}\{f(t-nT)\}=z^{-n}F(z)$ — **dividir por $z$ = retardo $T$** |
| **Desplazamiento (adelanto)** | $\mathcal{Z}\{f(t+nT)\}=z^{n}\left[F(z)-\sum_{k=0}^{n-1}f(kT)z^{-k}\right]$ — **multiplicar por $z$ = adelanto $T$** |
| **Traslación compleja** | $\mathcal{Z}\{e^{-at}f(t)\}=F(ze^{aT})$ |
| **Valor inicial** | $f(0)=\displaystyle\lim_{z\to\infty}F(z)$ (si existe) |
| **Valor final** | $f(\infty)=\displaystyle\lim_{z\to1}(1-z^{-1})F(z)$, **si $(1-z^{-1})F(z)$ no tiene polos fuera ni sobre el círculo unitario** (condición de estabilidad) |

## Funciones básicas (f.201-204)

**Escalón unitario** $f(kT)=1$: serie geométrica $\sum z^{-k}=\dfrac{1}{1-z^{-1}}=\dfrac{z}{z-1}$ (converge si $|z|>1$).
**Rampa muestreada** $f(kT)=kT$: $\displaystyle\sum kT\,z^{-k}=\frac{T\,z^{-1}}{(1-z^{-1})^2}=\frac{Tz}{(z-1)^2}$.

| $f(t)$ | $F(s)$ | $F(z)$ |
|---|---|---|
| $\delta(t)$ | $1$ | $1$ |
| $u(t)$ | $\dfrac1s$ | $\dfrac{z}{z-1}$ |
| $t$ | $\dfrac1{s^2}$ | $\dfrac{Tz}{(z-1)^2}$ |
| $e^{-at}$ | $\dfrac1{s+a}$ | $\dfrac{z}{z-e^{-aT}}$ |
| $\sin\omega t$ | $\dfrac{\omega}{s^2+\omega^2}$ | $\dfrac{z\sin\omega T}{z^2-2z\cos\omega T+1}$ |
| $\cos\omega t$ | $\dfrac{s}{s^2+\omega^2}$ | $\dfrac{z(z-\cos\omega T)}{z^2-2z\cos\omega T+1}$ |

*(Las filminas 208-211 presentan las tablas como imagen; estas filas son las estándar.)*

## Antitransformada Z (f.205-207)

- Da la **secuencia** $f(kT)$, **solo en los instantes de muestreo**: es **única** la secuencia, pero **no** la $f(t)$ (hay infinitas $f(t)$ con las mismas muestras).
- **Métodos:** (1) **fracciones parciales**, (2) **división directa** (desarrollo en potencias de $z^{-1}$), (3) **computacional**.

> [!example] Ejemplo (fracciones parciales y división)
> $F(z)=\dfrac{z}{(z-1)(z-0{,}5)}$. Se divide por $z$: $\dfrac{F}{z}=\dfrac{2}{z-1}-\dfrac{2}{z-0{,}5}\ \Rightarrow\ F=\dfrac{2z}{z-1}-\dfrac{2z}{z-0{,}5}\ \Rightarrow\ f(k)=2\left(1-0{,}5^{\,k}\right)$.
> **División directa:** $F=z^{-1}+1{,}5z^{-2}+1{,}75z^{-3}+\cdots$ ✓ ($f(1)=1,\ f(2)=1{,}5,\ f(3)=1{,}75$).
> **Verificación:** valor inicial $f(0)=\lim_{z\to\infty}F=0$ ✓; valor final $\lim_{z\to1}(1-z^{-1})F=\dfrac{1}{0{,}5}=2$ ✓.

## Procedimiento general con un sistema discreto (ejemplos 1-3 de la cátedra, f.212-219)

1. Función de transferencia $H(z)$ (de la ecuación de diferencias o del diagrama con retardos $z^{-1}$).
2. Para **impulso unitario**, $Y(z)=H(z)\cdot1$.
3. **Dividir** (o fracciones parciales) → **antitransformada Z** → $y(kT)$ ([[Ecuación de diferencias y sistemas discretos]]).

## 🔗 Relacionado
[[Transformada de Laplace]] · [[Muestreo y conversión A-D]] · [[Ecuación de diferencias y sistemas discretos]]
