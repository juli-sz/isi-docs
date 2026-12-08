---
title: Formulario de TPLA
description: Todas las fórmulas clave de las 4 unidades de TPLA en una sola página.
tags: [tpla, formulario]
---

# 🧮 Formulario TPLA

Cada bloque enlaza a la nota donde está explicado y demostrado.

## U1 · Lazo y diagramas de bloques

| Concepto | Fórmula |
|---|---|
| Lazo cerrado (realim. negativa) | $\dfrac{C}{R}=\dfrac{G}{1+GH}$ |
| Señal de error actuante | $E=R-HC$ |
| Serie / paralelo | $G_1G_2$ / $G_1\pm G_2$ |
| Realim. no unitaria → unitaria | $G_{eq}=\dfrac{G}{1+G(H-1)}$ |
| Superposición (perturbación $D$ entre $G_1$ y $G_2$) | $C=\dfrac{G_1G_2}{1+G_1G_2H}R+\dfrac{G_2}{1+G_1G_2H}D$ |
| **Mason** | $T=\dfrac{\sum_kP_k\Delta_k}{\Delta}$, $\ \Delta=1-\sum L_i+\sum L_iL_j-\cdots$ |

→ [[Álgebra de diagramas de bloques]] · [[Fórmula de Mason]] · [[Sistemas con entradas múltiples]]

## U2 · Modelos, Laplace y discreto

| Concepto | Fórmula |
|---|---|
| Función de transferencia | $G(s)=\dfrac{Y(s)}{U(s)}$ (c.i. nulas) |
| RC (salida $v_C$) | $\dfrac{1}{RCs+1}$ |
| RLC (salida $v_C$) | $\dfrac{1}{LCs^2+RCs+1}$ |
| Laplace | $F(s)=\int_0^\infty f(t)e^{-st}dt$ |
| Derivada / integral | $s^nF(s)$ / $\dfrac{F(s)}{s}$ |
| Retardo $T$ | $e^{-sT}F(s)$ |
| Valor final | $\lim_{t\to\infty}f=\lim_{s\to0}sF(s)$ |
| Heaviside (raíces simples) | $f(t)=\sum\dfrac{P(p_k)}{Q'(p_k)}e^{p_kt}$ |
| Sensibilidad lazo abierto / cerrado | $1:1$ / $\div(1+GH)$ |
| Nyquist (muestreo) | $f_s\ge2f_{\max}$ |
| Transformada Z | $F(z)=\sum_{k=0}^\infty f(kT)z^{-k}$, $z=e^{sT}$ |
| Escalón / rampa (Z) | $\dfrac{z}{z-1}$ / $\dfrac{Tz}{(z-1)^2}$ |

→ [[Modelos matemáticos y función de transferencia]] · [[Transformada de Laplace]] · [[Antitransformada y fórmula de Heaviside]] · [[Transformada Z]]

## U3 · Estabilidad y error

| Concepto | Fórmula |
|---|---|
| Error en estado estable | $e_{ss}=\lim_{s\to0}\dfrac{sR(s)}{1+G(s)}$ |
| $K_p,\ K_v,\ K_a$ | $\lim G,\ \lim sG,\ \lim s^2G$ ($s\to0$) |
| Tipo 0 · escalón | $\dfrac{A}{1+K_p}$ |
| Tipo 1 · rampa | $\dfrac{A}{K_v}$ |
| Tipo 2 · parábola | $\dfrac{A}{K_a}$ |
| Perturbación escalón $d$ | $e_{ss,D}=-\dfrac{d\,G_2(0)}{1+G_1(0)G_2(0)}$ |
| Sobreimpulso (2º orden) | $M_p=e^{-\pi\zeta/\sqrt{1-\zeta^2}}$ |
| Establecimiento (2 %) | $t_s\approx\dfrac{4}{\zeta\omega_n}$ |
| **Routh**: 1ª columna | $b_1=\dfrac{a_1a_2-a_0a_3}{a_1}$, $c_1=\dfrac{b_1a_3-a_1b_2}{b_1}$ |
| Estabilidad | cambios de signo en la 1ª columna = raíces a la derecha |
| **PID** | $G_c=K_p\left(1+\dfrac{1}{T_is}+T_ds\right)$ |

→ [[Error en estado estable]] · [[Tipo de sistema y constantes de error]] · [[Criterio de estabilidad de Routh]] · [[Acciones de control P, I y PID]]

## U4 · LGR

| Concepto | Fórmula |
|---|---|
| Ecuación característica | $1+G(s)H(s)=0$ |
| Condición de magnitud | $\lvert GH\rvert=1$, $\ K=\dfrac{\prod\lvert s-p_j\rvert}{\prod\lvert s-z_i\rvert}$ |
| Condición de ángulo | $\angle GH=\pm180^\circ(2k+1)$ |
| Eje real | a la **derecha** nº **impar** de polos+ceros |
| Ángulos de asíntotas | $\alpha_k=\dfrac{180^\circ(2k+1)}{n-m}$ |
| Centroide | $\sigma_A=\dfrac{\sum p-\sum z}{n-m}$ |
| Ruptura | $\dfrac{dK}{ds}=0$ (validar LGR y $K>0$) |
| Ángulo de salida (polo) | $180^\circ-\sum\theta_p+\sum\theta_z$ |
| Cruce $j\omega$ | $s=j\omega$ o Routh ⇒ $K_{crit},\omega_{crit}$ |

→ [[LGR - concepto y condiciones]] · [[LGR - pasos de trazado]] · [[LGR - ejemplo resuelto de la cátedra]]

## U4 · Respuesta en frecuencia

| Concepto | Fórmula |
|---|---|
| Respuesta senoidal | $y_{ss}=X\lvert G(j\omega)\rvert\sin(\omega t+\angle G(j\omega))$ |
| Decibel | $20\log_{10}\lvert G\rvert$ |
| Por polos y ceros | $\lvert G\rvert=K\dfrac{\prod\ell_z}{\prod\ell_p}$, $\ \angle G=\sum\theta_z-\sum\theta_p$ |
| Pendiente | $20$ dB/dec $=6$ dB/oct |
| Polo real $\dfrac{1}{1+j\omega T}$ | quiebre $1/T$ · $-20$ dB/dec · fase $-45^\circ$ en $1/T$ · error $3$ dB |
| Origen ($1/s$ / $s$) | $\mp20$ dB/dec · $\mp90^\circ$ |
| 2º orden: resonancia | $M_r=\dfrac{1}{2\zeta\sqrt{1-\zeta^2}}$, $\omega_r=\omega_n\sqrt{1-2\zeta^2}$ |
| **Nyquist** | $Z=N+P$ (estable ⇔ $Z=0$ ⇔ $N=-P$) |
| Margen de ganancia | $MG=\dfrac{1}{\lvert GH(j\omega_{cf})\rvert}$, $\ MG_{dB}=-20\log\lvert GH(j\omega_{cf})\rvert$ |
| Margen de fase | $MF=180^\circ+\angle GH(j\omega_{cg})$ |
| Cruce de ganancia / de fase | $\lvert GH\rvert=1$ / $\angle GH=-180^\circ$ |
| Diseño | $MF$ $30^\circ$–$60^\circ$ · $MG>6$ dB |
| $\dfrac{K(s+a)}{s^2}$ con MF dado | $\omega_{cg}=a\tan MF$, $\ K=\dfrac{\omega_{cg}^2}{\sqrt{\omega_{cg}^2+a^2}}$ |

→ [[Respuesta en frecuencia y función de transferencia senoidal]] · [[Diagrama de Bode]] · [[Criterio de estabilidad de Nyquist]] · [[Márgenes de ganancia y de fase]]

## Comprobación cruzada: $\dfrac{K}{s(s+1)(s+2)}$

| Método | Resultado |
|---|---|
| **Routh** ($s^3+3s^2+2s+K$) | $0<K<6$; en $K=6$: $\omega=\sqrt2$ |
| **LGR** | cruza el eje $j\omega$ en $\pm j\sqrt2$ con $K=6$; ruptura en $-0{,}4226$ |
| **Nyquist** | $\omega_{cf}=\sqrt2$, $\lvert G\rvert=K/6$ ⇒ $MG=6/K$ |

Los tres coinciden: **$K_{crit}=6$**.
