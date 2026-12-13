---
tags: [pye-u4, distribucion-acumulada]
aliases: [F(x), Distribución acumulada, Función acumulada, Función escalera]
---
# 📶 Función de distribución acumulada

*(U4 p.9-11; Apunte 2020 §5.1; parcial 2do teórico 2021 P4 y P5.)* **Acumula** la probabilidad hasta un valor: responde «¿cuál es la probabilidad de que $X$ sea **menor o igual** que $x$?».

## Definición (p.9)

$$F(x)=P(X\le x)$$

$F(x)$ es **monótona no decreciente** y está **siempre entre 0 y 1**.

| | **Caso discreto** | **Caso continuo** |
|---|---|---|
| **Fórmula** | $F(x_u)=\sum_{i=1}^{u}p_i=p_1+\dots+p_u$ | $F(x_u)=\int_{-\infty}^{x_u}f(t)\,dt$ |
| **Gráfico** | **escalera**: constante entre valores y **salta $p_i$** en cada $x_i$ | **curva suave** que crece de 0 a 1 (asintótica a 1) |
| **Continuidad** | continua **a la derecha**, con saltos | continua y **derivable**: $F'(x)=f(x)$ |

## Propiedades (p.11)

- **Monótona no decreciente:** $x_1<x_2\Rightarrow F(x_1)\le F(x_2)$.
- $F(-\infty)=0$ y $F(+\infty)=1$ (en discreta y en continua).
- **Probabilidad en un intervalo** (en ambos casos): $P(a<X\le b)=F(b)-F(a)$.
- **Complemento:** $P(X>x)=1-F(x)$.

## Caso discreto: fallas eléctricas por turno (EM, p.9)

| $x_i$ (fallas) | $p(x_i)$ | $F(x_i)=P(X\le x_i)$ | Interpretación |
|:--:|:--:|:--:|---|
| 0 | 0,35 | 0,35 | 35 % de los turnos sin ninguna falla |
| 1 | 0,30 | 0,65 | 65 % con **a lo sumo** 1 falla |
| 2 | 0,20 | 0,85 | 85 % con a lo sumo 2 |
| 3 | 0,10 | 0,95 | 95 % con a lo sumo 3 |
| 4 | 0,05 | 1,00 | 100 % con a lo sumo 4 |

**Chequeo:** la acumulada en el **último valor** debe ser **1,00** ✔️. Uso práctico: en el 85 % de los turnos no habrá más de 2 fallas → dimensionar la guardia nocturna.

> [!example] Preguntas para razonar (p.11; respuestas propias con la tabla de arriba)
> - **Exactamente 2 fallas:** $P(X=2)=F(2)-F(1)=0{,}85-0{,}65=0{,}20$. **Más de 2:** $P(X>2)=1-F(2)=0{,}15$.
> - **Si $F(x_0)=0{,}65$** (es decir $x_0=1$): $P(X>x_0)=1-0{,}65=0{,}35$ y $P(X=x_0)$ = **salto** de $F$ en $x_0$ $=0{,}30$.
> - **En el caso continuo no hay «salto» en $x_0$** porque $P(X=x_0)=0$: en su lugar está la **derivada**, $F'(x)=f(x)$ (la densidad).

## Caso continuo: cromo en el efluente (IQ, p.10-11)

Con $f(x)=\tfrac{2}{21}x$ en $[0,3]$ y $f(x)=\tfrac{6}{21}$ en $(3,5]$ ([[Distribución de probabilidad continua]]):

$$F(x)=\begin{cases}0 & x<0\\[2pt] \dfrac{x^2}{21} & 0\le x\le3\\[6pt] \dfrac{9}{21}+\dfrac{6}{21}\,(x-3) & 3<x\le5\\[6pt] 1 & x>5\end{cases}$$

- $F(3)=\tfrac{9}{21}\approx0{,}4286$: el **42,86 %** de las muestras tiene $\le3$ mg/L.
- $F(5)=\tfrac9{21}+\tfrac{12}{21}=1$: como la norma exige $\le5$ mg/L, el proceso **cumple en el 100 %** de los casos.
- **Chequeo con la derivada:** $F'(x)=\tfrac{2x}{21}$ en $[0,3]$ y $\tfrac6{21}$ en $(3,5]$ = $f(x)$ ✔️.

## En el parcial (2do teórico 2021)

> [!example] P4: el dado
> $X$ = cara de un dado legal. Verdadera: **$F(0)<\tfrac16$** (en realidad $F(0)=0$). Falsas: $P(X<6)=\tfrac56\ne1$ y $F(6)=1\ne\tfrac16$.

> [!example] P5: «$F(x)$ siempre mayor o igual que $p(x)$»
> Es **verdadera**: $F(x)=\sum_{x_i\le x}p_i\ge p(x)$ porque es una suma de términos $\ge0$ que incluye a $p(x)$.

> [!warning] ⚠️ Mal rotulado en el Apunte 2020
> El gráfico de la fig. 5.2 del apunte dice «$F(x)=P(X<x)$», pero su definición (ec. 5.1) y la presentación U4 usan **$F(x)=P(X\le x)$**. Para variables **discretas** la diferencia importa ($P(X<x)$ **no** incluye el salto en $x$); se usa **$\le$**.

## 🔗 Relacionado
[[Distribución de probabilidad discreta]] · [[Distribución de probabilidad continua]] · [[Variable aleatoria]] · [[Preguntas PYE U4]]
