---
tags: [tpla-u4, frecuencia, nyquist]
aliases: [Diagrama polar, Diagrama de Nyquist, Traza polar, Plano GH]
---
# 🌀 Diagrama polar y de Nyquist

*(T4 f.109-125; Guía 4 §1.3 c, g y §1.4 a; Ogata §7-3, pp. 427-443.)* **Harry Nyquist** propuso mostrar la **misma información del Bode en un solo gráfico** (f.109).

## Qué es

El **diagrama polar** (o **traza polar**) grafica $G(j\omega)$ en el **plano complejo** (parte real en el eje horizontal, imaginaria en el vertical) **para $\omega$ de $0$ a $\infty$**: cada punto tiene **módulo** $\lvert G(j\omega)\rvert$ y **ángulo** $\angle G(j\omega)$; $\omega$ es el **parámetro** que recorre la curva (f.110-111).

> [!note] Polar vs. Nyquist
> Las filminas llaman **diagrama de Nyquist** a la **traza polar** ($\omega:0\to\infty$). Para aplicar el [[Criterio de estabilidad de Nyquist|criterio]] hace falta el **contorno completo** $\omega:-\infty\to+\infty$: la parte de $\omega<0$ es el **espejo** respecto del eje real (conjugado).

## Los 4 puntos clave (f.112)

Al trazarlo se calculan **cuatro puntos**:

| Punto | Cómo se obtiene |
|---|---|
| **Inicio** | $\omega\to0$: $\ G(j0)$ |
| **Fin** | $\omega\to\infty$ |
| **Cruce con el eje real** | $\operatorname{Im}\,G(j\omega)=0$ (equivale a **fase $-180^\circ$** o $0^\circ$) |
| **Cruce con el eje imaginario** | $\operatorname{Re}\,G(j\omega)=0$ (fase $\pm90^\circ$) |

**Inicio y fin según el tipo** (Ogata §7-3), con $G=\dfrac{K(\dots)}{s^N(\dots)}$, $n$ polos y $m$ ceros:

| | $\omega\to0$ | $\omega\to\infty$ |
|---|---|---|
| **Tipo 0** | punto **finito** en el eje real $K$ | módulo $\to0$ con ángulo $-90^\circ(n-m)$ |
| **Tipo 1** | módulo $\to\infty$, ángulo $-90^\circ$ (asíntota vertical) | idem |
| **Tipo 2** | módulo $\to\infty$, ángulo $-180^\circ$ | idem |

*(Cada **integrador** agrega $-90^\circ$ al comienzo; cada **polo de más que ceros** agrega $-90^\circ$ al final.)*

## Ejemplos de formas

- **Un polo real** $\dfrac{1}{1+j\omega T}$: **semicircunferencia** inferior de $1$ a $0$, pasando por $\tfrac12-\tfrac12j$ en $\omega=1/T$.
- **Integrador + un polo** $\dfrac{1}{s(s+1)}$: viene de $-\infty j$ (con asíntota $\operatorname{Re}=-1$) y termina en el origen con ángulo $-180^\circ$.
- **Tres polos** $\dfrac{K}{s(s+1)(s+2)}$: cruza el eje real negativo en $\omega=\sqrt2$, en el punto $-K/6$ ⇒ pasa por $-1$ cuando $K=6$ (límite de estabilidad).

## Plano $GH$ vs. plano $1+GH$ (Guía 4 §1.3 g)

La ecuación característica es $1+GH=0$. Graficar $1+GH$ **desplaza** la curva **una unidad a la derecha** respecto de $GH$:

- En el **plano $1+GH$**, el punto crítico es el **origen**.
- En el **plano $GH$**, el punto crítico es **$-1+j0$**.

Es lo mismo: **encerrar el origen en $1+GH$ ⇔ encerrar $-1+j0$ en $GH$**. Se prefiere $GH$ porque se **construye** directamente de la respuesta en frecuencia de lazo abierto (y de ahí se lee el efecto de $K$: el diagrama solo **se escala**).

## Polos de $GH$ sobre el eje imaginario

Si $GH$ tiene polos en el eje $j\omega$ (p. ej. un integrador en el origen) el contorno de Nyquist **se desvía** con una **semicircunferencia infinitesimal** hacia el semiplano derecho; en el plano $GH$ eso agrega un **arco de radio infinito**, de **$-180^\circ$ por cada integrador** (horario) que hay que **cerrar** para contar las vueltas alrededor de $-1$ (Guía 4 §1.1 b).

## 🔗 Relacionado
[[Criterio de estabilidad de Nyquist]] · [[Diagrama de Bode]] · [[Márgenes de ganancia y de fase]] · [[Bode y Nyquist con MATLAB y SciLab]] · [[Preguntas TPLA U4]]
