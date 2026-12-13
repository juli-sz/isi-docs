---
tags: [pye-u5-6, normal, continuas]
aliases: [Normal, Distribución de Gauss-Laplace, Campana de Gauss, Curva normal]
---
# 🔔 Distribución normal (Gauss-Laplace)

*(U5-6 p.15-16 y p.19-21; Apunte 2020 p.113-115; TP8 ej.1-8; Guía TP 2025 TP6.)* Es el modelo de **distribución de probabilidad continua más importante** de la estadística.

## Origen y cuándo se aplica (p.15)

- **Gauss y Laplace** la descubrieron al estudiar los **errores de medición**: aunque eran aleatorios, tendían a acumularse cerca del valor verdadero formando una **campana**.
- Hoy se aplica a **cualquier variable continua generada por la suma de muchos factores pequeños e independientes**: espesor de cuero, concentración de tanino, tiempo de proceso, resistencia mecánica…

## Función de densidad (p.15)

$$f(x)=\frac{1}{\sqrt{2\pi}\,\sigma_x}\;e^{-\frac12\left(\frac{x-\mu_x}{\sigma_x}\right)^{2}}\qquad(-\infty\le x\le+\infty)$$

| Parámetro | Significado |
|:--:|---|
| $\mu=E(x)$ | **media** (centro de la campana) |
| $\sigma^2=V(x)$ | **varianza** |
| $\sigma=DS(x)$ | **desvío estándar** |

**Notación abreviada:** $X\sim N(\mu,\sigma^2)$ — **el segundo parámetro es la varianza**, no el desvío.

> [!warning] Leer bien el segundo parámetro
> En la presentación, $X\sim N(\mu=2{,}5\ \text{mm},\ \sigma^2=0{,}04\ \text{mm}^2)$ equivale a $\sigma=0{,}2$ mm (p.20). Si el enunciado da la **varianza**, hay que sacar la **raíz** antes de estandarizar (TP8 ej.1: $\sigma^2=64\Rightarrow\sigma=8$).

## Probabilidad = área bajo la curva (p.15)

$$P(x_1\le X\le x_2)=A=\int_{x_1}^{x_2}f(x)\,dx$$

- **No se calcula en un punto** sino como **área entre dos valores**.
- En una continua $P(X=x_0)=0$ ⟹ pedir $P(X\le x_0)$ **sí tiene sentido** (es un área); $P(X<x_0)$ y $P(X\le x_0)$ **coinciden**.
- **Condición de cierre:** $\int_{-\infty}^{+\infty}f(x)\,dx=1$. Con el cambio $z=\dfrac{x-\mu}{\sigma\sqrt2}$ la integral se reduce a la de **Gauss-Poisson**, $\int e^{-z^2}dz=\sqrt{\pi}/2$ (la presentación lo escribe así), y el total da 1.
- En la práctica **no se integra**: se usa la **tabla** de la normal estándar ([[Variable estandarizada z]], [[Manejo de la tabla normal (casos)]]).

## Propiedades útiles

- **Simétrica** respecto de $\mu$: $P(X<\mu)=P(X>\mu)=0{,}50$.
- Estandarizada: $E(z)=0$ y $V(z)=1$, con densidad $f(z)=\frac{1}{\sqrt{2\pi}}e^{-z^2/2}$ (Apunte 2020 p.114-115).
- **Áreas alrededor de la media** (tomadas de la Tabla Nº 1, [[Tabla normal estándar de la cátedra]]):

| Intervalo | Área | Dónde aparece |
|---|:--:|---|
| $\mu\pm1\sigma$ | $2\cdot0{,}3413=\mathbf{0{,}6826}$ | TP8 ej.1a |
| $\mu\pm2\sigma$ | $2\cdot0{,}4772=\mathbf{0{,}9544}$ | p.20 (espesor) |
| $\mu\pm3\sigma$ | $2\cdot0{,}4987=\mathbf{0{,}9974}$ | calculado de la tabla |

> [!info] "Tres sigmas"
> El material de la cátedra **no nombra** explícitamente la "regla de los tres sigmas" ni los porcentajes 68-95-99,7; los valores de la tabla salen de **aplicar $z=\pm1,\pm2,\pm3$**. Lo que sí figura son los **valores críticos** $z=1{,}65;\ 1{,}96;\ 2{,}58$ ([[Manejo de la tabla normal (casos)]]).

## Ejemplos del material

> [!example] Espesor del cuero terminado (p.20): $X\sim N(\mu=2{,}5;\ \sigma=0{,}2)$ mm, especificación 2,1 a 2,9 mm
> - $z_1=\frac{2{,}1-2{,}5}{0{,}2}=-2{,}00$; $z_2=\frac{2{,}9-2{,}5}{0{,}2}=+2{,}00$ ⟹ $P(-2\le Z\le2)=2\cdot0{,}4772=\mathbf{0{,}9544}$ (95,44 % cumple).
> - **Demasiado delgado** ($x<2{,}1$): $P(Z<-2)=0{,}50-0{,}4772=\mathbf{0{,}0228}$ (2,28 % de rechazo).

> [!example] Vida útil de correas (p.20): $X\sim N(\mu=1800;\ \sigma=150)$ h
> - **Más de 2000 h:** $z=\frac{2000-1800}{150}=1{,}33$ ⟹ $P(Z\ge1{,}33)=0{,}50-0{,}4082=\mathbf{0{,}0918}$.
> - **¿A qué hora reemplazar para que solo el 5 % falle antes?** $P(Z\le z_0)=0{,}05\Rightarrow P(0\le Z\le\lvert z_0\rvert)=0{,}45\Rightarrow z_0=-1{,}645$ ⟹ $x_0=\mu+z_0\sigma=1800-1{,}645\cdot150\approx\mathbf{1553}$ h.

> [!example] Servidor ERP, SLA < 2 s (p.21): $X\sim N(\mu=1{,}2;\ \sigma=0{,}3)$ s
> $z=\frac{2{,}0-1{,}2}{0{,}3}=2{,}67\Rightarrow P(Z\le2{,}67)=0{,}50+0{,}4962=\mathbf{0{,}9962}$. Si $\mu$ sube a 1,5 s: $z=1{,}67\Rightarrow0{,}50+0{,}4525=\mathbf{0{,}9525}$ (el cumplimiento baja de 99,62 % a 95,25 %).

> [!example] ⚙️ Toma de decisión (p.21): ¿qué $\sigma$ máximo tolera el proceso para que ≥ 99 % esté en 2,1-2,9 mm con $\mu=2{,}5$?
> Hay que lograr $P(-z\le Z\le z)=0{,}99$ ⟹ $z\approx2{,}575$ y $z=\dfrac{2{,}9-2{,}5}{\sigma}\Rightarrow\sigma=\dfrac{0{,}4}{2{,}575}\approx\mathbf{0{,}155}$ mm. *(Resolución propia; la presentación solo plantea la consigna.)*

## Preguntas para razonar de la presentación (p.21)

- **¿Por qué $P(X=x_0)=0$?** Porque en una continua la probabilidad es un **área** y el área bajo un punto es nula; por eso sí se pregunta por $P(X\le x_0)$.
- **Correas con $\sigma=100$ h:** $x_0=1800-1{,}645\cdot100=1635{,}5$ h (el reemplazo se **atrasa**: con menos dispersión se puede esperar más). *(Cálculo propio.)*
- **Binomial → normal:** la presentación solo propone investigar la regla $np\ge5$ y $nq\ge5$ ([[Aproximaciones entre distribuciones]]).

> [!warning] ⚠️ Un detalle de la demostración (p.15)
> La presentación dice que $\int e^{-z^2}dz=\sqrt{\pi}/2$ y de ahí concluye que la integral total es 1. Esa cantidad ($\sqrt\pi/2$) es la integral **en $(0,\infty)$**; sobre toda la recta vale $\sqrt\pi$ y es la que, multiplicada por $\frac{1}{\sqrt\pi}$, da 1. El resultado (cierre = 1) no se altera.

## 🔗 Relacionado
[[Variable estandarizada z]] · [[Manejo de la tabla normal (casos)]] · [[Tabla normal estándar de la cátedra]] · [[Cómo elegir la distribución]] · [[Problema integrador de distribuciones]]
