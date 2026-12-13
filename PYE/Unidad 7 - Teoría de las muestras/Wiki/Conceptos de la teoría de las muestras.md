---
tags: [pye-u7, muestras]
aliases: [Teoría de las muestras, Distribución muestral, Estadístico muestral]
---
# 🧪 Conceptos de la teoría de las muestras

*(U7 p.2-3; Apunte 2020 cap. 6.1.)*

## Idea central

La **teoría de las muestras** estudia qué relaciones existen entre una **población** y el **conjunto de todas las muestras posibles** que pueden extraerse de ella. Su objetivo es saber **cuánto varía un estadístico** (por ejemplo $\bar x$) **de muestra a muestra** y **qué forma** tiene esa variación cuando $n$ crece.

- **Parámetro** (poblacional): fijo y desconocido → $\mu,\ \sigma^2,\ \sigma$.
- **Estadístico** (muestral): **variable aleatoria**, porque su valor depende de qué elementos integran la muestra → $\bar x,\ S_x^2,\ S_x$.
- **Distribución muestral** de un estadístico = distribución de **todos** sus valores posibles sobre las $M$ muestras posibles.

## Cantidad de muestras posibles (p.3 y p.5)

| Muestreo | Cantidad de muestras de tamaño $n$ |
|---|---|
| **Con reposición** (población infinita) | $M=N^{\,n}$ |
| **Sin reposición** (población finita) | $M=\binom{N}{n}$ |

## Las seis conclusiones (con reposición)

1. $M=N^n$ muestras posibles.
2. En la práctica **alcanza con una sola muestra** de tamaño $n$ bien elegida (ni es necesario ni posible extraer las $M$).
3. $\bar x$ es una **variable aleatoria** (vale para cualquier estadístico).
4. $E(\bar x)=\mu$ → $\bar x$ es **estimador insesgado** de $\mu$.
5. $V(\bar x)=\sigma^2/n$; error estándar $\sigma_{\bar x}=\sigma/\sqrt n$.
6. Si $n\to\infty$, $\bar x\sim N(\mu;\sigma^2/n)$ (**TCL**).

Detalle de cada una: [[Distribución muestral de la media]] · [[Teorema central del límite]].

> [!example] Problema base de la cátedra (p.2)
> Población de $N=5$ cueros del tambor, espesor en mm: $2{,}0;\ 2{,}5;\ 3{,}0;\ 3{,}5;\ 4{,}0$.
> $\mu=\dfrac{15{,}0}{5}=3{,}0$ mm · $\sigma^2=\dfrac{2{,}5}{5}=0{,}50$ mm² · $\sigma=\sqrt{0{,}50}\approx0{,}707$ mm.
> Se estudian las muestras de $n=2$: **25** con reposición, **10** sin reposición.

> [!tip] Por qué importa
> Es el puente entre la probabilidad (U5-6) y la inferencia (U8-9): como $\bar x$ tiene una distribución conocida, se pueden **calcular probabilidades sobre $\bar x$**, **armar intervalos de confianza** y **tomar decisiones** (pruebas de hipótesis).

## 🔗 Relacionado
[[Distribución muestral de la media]] · [[Muestreo sin reposición y factor de corrección]] · [[Distribución muestral de la varianza y del desvío]] · [[Teorema central del límite]]
