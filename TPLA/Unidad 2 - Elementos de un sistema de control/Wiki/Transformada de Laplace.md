---
tags: [tpla-u2, laplace]
aliases: [Laplace, Transformada de Laplace aplicada a control]
---
# 🔄 Transformada de Laplace

*(T2 f.68-84; Guía 1 §1.1 y §1.3; Ogata cap. 2.)*

## Para qué sirve en control (Guía 1 §1.3)

Los sistemas se describen con **ecuaciones diferenciales** (dominio del tiempo), de **difícil solución** cuando el circuito se complica. La transformada las convierte en **ecuaciones algebraicas** en el dominio de $s$ (**polinomios**), que se resuelven con operaciones sencillas; después se **antitransforma** y se obtiene la **respuesta en el tiempo** (f.69-72). Transforma **derivar → multiplicar por $s$** e **integrar → dividir por $s$**, y una ecuación diferencial de orden $N$ en un polinomio de grado $N$.

```mermaid
flowchart LR
    A["Ecuación diferencial<br/>(dominio del tiempo)"] -->|"Laplace"| B["Ecuación algebraica<br/>(dominio de s)"]
    B -->|"resolver"| C["Y(s)"]
    C -->|"antitransformada"| D["y(t)<br/>solución en el tiempo"]
```

## Definición (f.73-74)

$$F(s) = \mathcal{L}\{f(t)\} = \int_0^{\infty} f(t)\,e^{-st}\,dt,\qquad s = \sigma + j\omega\ \text{(variable compleja)}$$

Se multiplica cada término por $e^{-st}$ y se integra de $0$ a $\infty$.

## Propiedades básicas (f.75-78)

| Propiedad | Fórmula |
|---|---|
| **Linealidad (suma)** | $\mathcal{L}\{f_1\pm f_2\} = F_1(s)\pm F_2(s)$ |
| **Producto por constante** | $\mathcal{L}\{a f(t)\} = a\,F(s)$ |
| **Retardo** $T$ | $\mathcal{L}\{f(t-T)\,u(t-T)\} = e^{-sT}F(s)$ |
| **Derivada $n$-ésima** | $\mathcal{L}\{f^{(n)}(t)\} = s^nF(s) - s^{n-1}f(0) - \cdots - f^{(n-1)}(0)$ |
| **Integral** | $\mathcal{L}\left\{\displaystyle\int f\,dt\right\} = \dfrac{F(s)}{s}$ (+ término de condición inicial) |
| **Teorema del valor final** | $\displaystyle\lim_{t\to\infty}f(t) = \lim_{s\to 0}sF(s)$ (si existe) → [[Error en estado estable]] |

Con **condiciones iniciales nulas**: derivada ⟹ $s^nF(s)$; integral ⟹ $F(s)/s$.

## Funciones básicas (f.81-84) y tabla

| $f(t)$ | $F(s)$ |
|---|---|
| **Impulso unitario** $\delta(t)$ | $1$ |
| **Impulso de valor $a$** | $a$ |
| **Escalón unitario** $u(t)$ | $\dfrac{1}{s}$ |
| **Rampa** $t$ | $\dfrac{1}{s^2}$ |
| $\dfrac{t^n}{n!}$ | $\dfrac{1}{s^{n+1}}$ |
| **Exponencial** $e^{-at}$ | $\dfrac{1}{s+a}$ |
| **Seno** $\sin\omega t$ | $\dfrac{\omega}{s^2+\omega^2}$ |
| **Coseno** $\cos\omega t$ | $\dfrac{s}{s^2+\omega^2}$ |
| $e^{-at}\sin\omega t$ | $\dfrac{\omega}{(s+a)^2+\omega^2}$ |
| $e^{-at}\cos\omega t$ | $\dfrac{s+a}{(s+a)^2+\omega^2}$ |

> [!note] Alcance de la tabla
> La filmina 79-80 muestra la tabla como imagen (derivada de orden $k$ ↔ polinomio de grado $k$; integral ↔ $1/s$). Las filas de $e^{-at}$, coseno y amortiguadas son las **estándar de cualquier tabla de Laplace**.

## Resolver una ecuación diferencial LTI (Guía 1 §1.3)

1. **Transformar** cada término (con condiciones iniciales).
2. **Despejar** $Y(s)$ (álgebra).
3. **Antitransformar** ([[Antitransformada y fórmula de Heaviside]]): por **tabla**, **fracciones parciales / Heaviside** o con **software** (MATLAB).

> [!example] Ejemplo: $\dot y + 2y = 1$ con $y(0)=0$
> $sY + 2Y = \dfrac{1}{s} \Rightarrow Y=\dfrac{1}{s(s+2)} = \dfrac{1/2}{s} - \dfrac{1/2}{s+2} \Rightarrow y(t) = \dfrac12\left(1 - e^{-2t}\right)$.

## 🔗 Relacionado
[[Modelos matemáticos y función de transferencia]] · [[Polos y ceros]] · [[Transformada Z]] (su análoga discreta)
