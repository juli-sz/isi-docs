---
tags: [pye-u5-6, hipergeometrica, discretas]
aliases: [Hipergeométrica, Muestreo sin reposición, Factor de corrección para poblaciones finitas]
---
# 🧺 Distribución hipergeométrica

*(U5-6 p.12-14 y Anexo p.31-35; Guía TP 2025 TP5; TP7 ej.13-16, 19, 21.)* Es la **versión "sin reposición" de la binomial**: se extrae una **muestra de un lote finito** y el tamaño de la muestra es **significativo** respecto del lote, por lo que **la probabilidad cambia en cada extracción** (los sucesos son **condicionales**). Es el modelo estándar en **auditoría** y **muestreo de aceptación**.

## Parámetros del modelo (p.12)

| Símbolo | Significado |
|:--:|---|
| $N$ | tamaño del **lote** (población total) |
| $X$ | cantidad de elementos **con la característica** de interés **en el lote** |
| $n$ | tamaño de la **muestra** extraída |
| $x$ | cantidad de elementos con la característica **en la muestra** (variable aleatoria) |

> [!warning] Mayúscula vs. minúscula
> $X$ (mayúscula) es **de la población**; $x$ (minúscula) es **de la muestra**. Es un error clásico mezclarlas. Además $p=\dfrac{X}{N}$ y $q=\dfrac{N-X}{N}$.

## Fórmula (p.12)

$$P(x)=\frac{\dbinom{X}{x}\,\dbinom{N-X}{n-x}}{\dbinom{N}{n}}$$

- **Numerador:** formas de elegir $x$ elementos con la característica entre los $X$ del lote (**combinatoria de éxitos**) **por** formas de elegir los $n-x$ restantes entre los $N-X$ que no la tienen (**combinatoria de fracasos**).
- **Denominador:** todas las formas de elegir $n$ elementos entre $N$ (**combinatoria total**).
- **Debe cumplirse:** $N>0$ · $0\le X\le N$ · $1\le n\le N$ · $0\le x\le n$ y $x\le X$.
- **Origen:** mismo razonamiento de secuencias que la binomial, pero con probabilidades condicionales (no se repone); al simplificar, los factoriales se reconocen como números combinatorios (Anexo p.31-33).
- **Condición de cierre:** se demuestra con $(u+v)^{A+B}=(u+v)^A(u+v)^B$ ⟹ $\sum_x\binom{X}{x}\binom{N-X}{n-x}=\binom{N}{n}$ (Anexo p.33).

## Parámetros (p.13)

$$E(x)=n\,\frac{X}{N}=n\,p\qquad V(x)=n\,p\,q\,\frac{N-n}{N-1}$$

El factor $\dfrac{N-n}{N-1}$ es el **factor de corrección para poblaciones finitas** (FCF). Si $n$ es chico respecto de $N$ ($n/N<0{,}05$), el FCF $\approx1$ y la hipergeométrica **converge a la binomial** ([[Aproximaciones entre distribuciones]]).

## En Excel (p.13)

`DISTR.HIPERGEOM.N(muestra_éxito; núm_de_muestra; población_éxito; núm_de_población; acumulado)` = $(x;\ n;\ X;\ N;\ \text{acum.})$.

## Con reposición vs. sin reposición (p.13)

| | Modelo | Probabilidades | Sucesos |
|---|---|---|---|
| **Con reposición** | [[Distribución binomial]] | **constantes** | independientes |
| **Sin reposición** | **Hipergeométrica** | **cambian** | condicionales |

## Ejemplos del material

> [!example] Auditoría de lote de cueros por proveedor (p.13-14)
> $N=50$, $X=8$ (del proveedor problemático), $n=10$ sin reposición. ¿$P(x=2)$?
> $$P(x=2)=\frac{\binom82\binom{42}{8}}{\binom{50}{10}}=\frac{28\cdot118\,030\,185}{10\,272\,278\,170}=\mathbf{0{,}32172}$$
> $p=\frac{8}{50}$, $q=\frac{42}{50}$. $E(x)=10\cdot\frac{8}{50}=\mathbf{1{,}6}$ cueros del proveedor en la muestra.
> $V(x)=10\cdot\frac{8}{50}\cdot\frac{42}{50}\cdot\frac{40}{49}\approx1{,}097$ ⟹ $DS\approx1{,}047$.

> [!example] Selección de repuestos (p.14): $N=30$ válvulas, $X=5$ fuera de especificación, $n=6$
> $P(x\ge1)=1-P(x=0)=1-\dfrac{\binom50\binom{25}{6}}{\binom{30}{6}}=1-\dfrac{177\,100}{593\,775}\approx\mathbf{0{,}70}$ ⟹ ~70 % de detectar al menos una válvula problemática revisando solo 6 de 30.
> *(La presentación escribe $1-0{,}2981=0{,}7019$; con el cociente exacto $0{,}2983$ da $0{,}7017$: diferencia de redondeo.)*

> [!example] TP7 ej.13: 20 estudiantes, 15 insatisfechos, muestra de 4
> $P(x=3)=\dfrac{\binom{15}{3}\binom{5}{1}}{\binom{20}{4}}=\dfrac{455\cdot5}{4845}=\mathbf{0{,}4696}$ (la resolución de la carpeta redondea 0,4695).

> [!example] TP7 ej.14: 12 equipos, 5 anteriores a 1970, se descomponen 6
> $N=12$, $X=5$, $n=6$. **a)** ninguno anterior ($x=0$): $\frac{\binom50\binom76}{\binom{12}{6}}=\frac{7}{924}\approx0{,}0076$. **b)** al menos uno: $1-0{,}0076=0{,}9924$. **c)** todos los anteriores ($x=5$): $\frac{\binom55\binom71}{\binom{12}{6}}=\frac{7}{924}\approx0{,}0076$.

> [!example] TP7 ej.21: 12 alfajores, 4 con falla, se empaquetan 3
> **a)** solo 1 sin falla ⟹ $x=2$ con falla: $\frac{\binom42\binom81}{\binom{12}{3}}=\frac{48}{220}\approx0{,}2182$. **b)** al menos uno con falla: $1-\frac{\binom83}{\binom{12}{3}}=1-\frac{56}{220}\approx0{,}7455$. **c)** esperados sin falla: $3\cdot\frac{8}{12}=2$. *(Cálculo propio.)*

## Preguntas para razonar de la presentación (p.14)

- **$n/N=0{,}03$:** $FCF=\frac{N-n}{N-1}\approx1-\frac{n}{N}\approx0{,}97$ ⟹ casi 1; como $n/N<0{,}05$, **se justifica** usar la binomial.
- **Auditoría con $n=40$ (de $N=50$):** $FCF=\frac{10}{49}\approx0{,}204$ (antes $\frac{40}{49}\approx0{,}816$) ⟹ la varianza **cae mucho** respecto de la binomial ($5{,}376$ → $1{,}097$): casi no queda incertidumbre porque se revisó casi todo el lote. *(Deducido.)*
- **¿Por qué en lotes chicos conviene la hipergeométrica?** Porque al no reponer, cada extracción **cambia** la composición del lote ⟹ los ensayos **no son independientes** y la binomial deja de valer.

## 🔗 Relacionado
[[Distribución binomial]] · [[Aproximaciones entre distribuciones]] · [[Cómo elegir la distribución]] · [[Problema integrador de distribuciones]]
