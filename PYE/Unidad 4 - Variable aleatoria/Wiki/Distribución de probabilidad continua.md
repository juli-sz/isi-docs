---
tags: [pye-u4, continua, funcion-de-densidad]
aliases: [Función de densidad, Densidad de probabilidad, Probabilidad como área, Condición de cierre continua]
---
# 📈 Distribución de probabilidad continua

*(U4 p.7-8; Apunte 2020 §5.1; TP6; parcial 2do teórico 2021 P7.)* Para una variable **continua** no se asigna probabilidad a un punto: la probabilidad tiene sentido **solo en intervalos** y es un **área**.

## Función de densidad $f(x)$ (p.7)

Idea: es **análoga al histograma**. Si los datos se miden con precisión creciente, los intervalos se vuelven infinitesimales y el histograma se convierte en una **curva continua**; el **área total** bajo ella es 1 (como la suma de las frecuencias relativas). Esa curva es la **función de densidad de probabilidad** $f(x)$.

$$P(a\le X\le b)=\int_a^b f(x)\,dx\qquad\qquad f(x)\ge0\ \ \forall x$$

> [!important] Condición de cierre
> $$\int_{-\infty}^{+\infty}f(x)\,dx=1$$
> El **área total** bajo la curva es 1 y $f(x)$ **nunca es negativa**. Se llama «de densidad» porque la probabilidad se **condensa en áreas**, no en puntos.

## Diferencia clave: discreta vs. continua (p.7-8)

- **Discreta:** $P(X=x_i)=p_i>0$ tiene sentido.
- **Continua:** $P(X=x_0)=0$ **siempre**, para cualquier punto exacto (la probabilidad de que el espesor sea exactamente 2,500000… mm es cero).
- **Por eso** agregar o quitar extremos no cambia el área:

$$P(a\le X\le b)=P(a<X<b)=P(a<X\le b)$$

| Característica | **Discreta** | **Continua** |
|---|---|---|
| Símbolo | $p_i$ o $p(x)$, en un punto $x_i$ | $f(x)$, en un intervalo $[a,b]$ |
| Probabilidad | vale $p_i$ (bastón) o cero | vale $A$ (**área** bajo la curva) |
| Cálculo | $P(X=x_u)=p_u$ | $P(x_1\le X\le x_2)=\int f(x)\,dx=A$ |
| Cierre | $\sum p_i=1$ | $\int f(x)\,dx=1$ (todo el campo) |
| Gráfico | de **bastones** | de **áreas** (función continua) |
| Nombre genérico | **función de probabilidad** | **función de densidad** |

## Ejemplo: cromo en el efluente (IQ, p.7-8)

La concentración $X$ (mg/L) de Cr$^{3+}$ tiene densidad

$$f(x)=\begin{cases}2kx & 0\le x\le3\\ 6k & 3<x\le5\\ 0 & \text{en otro caso}\end{cases}$$

**Hallar $k$ (condición de cierre):**

$$\int_0^3 2kx\,dx+\int_3^5 6k\,dx=k\,[x^2]_0^3+6k\,[x]_3^5=9k+12k=21k=1\ \Longrightarrow\ k=\frac1{21}\approx0{,}04762$$

**Probabilidad (p.8):**

$$P(X\le1)=\int_0^1\frac{2}{21}\,x\,dx=\frac1{21}\,[x^2]_0^1=\frac1{21}\approx0{,}0476$$

Solo hay un **4,76 %** de probabilidad de que la concentración sea $\le1$ mg/L.

> [!tip] Una más con la misma $f(x)$ (cálculo propio)
> $P(3<X\le5)=\int_3^5\tfrac{6}{21}\,dx=\tfrac{6\cdot2}{21}=\tfrac{12}{21}\approx0{,}571$; y $P(X\le3)=\tfrac{9}{21}$: **suman 1** ✔️.

> [!warning] ⚠️ $f(x)\ge0$ o $f(x)>0$
> La presentación (p.7) exige $f(x)\ge0$; el Apunte 2020 escribe $f(x)>0$. Vale **$\ge0$**: la densidad puede ser **cero** fuera del campo de variación (como en el ejemplo).

> [!note] En el parcial (2do teórico 2021, P7)
> Pregunta: «en una función de densidad, ¿cuál de estas condiciones **no** se cumple?». Las condiciones a verificar son las de arriba: $f(x)\ge0$ y $\int_{-\infty}^{+\infty}f(x)\,dx=1$ (las opciones son imágenes no transcriptas).

## 🔗 Relacionado
[[Variable aleatoria]] · [[Distribución de probabilidad discreta]] · [[Función de distribución acumulada]] · [[Esperanza matemática]] · [[Preguntas PYE U4]]
