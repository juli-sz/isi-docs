---
tags: [pye-u8, estimacion, varianza]
aliases: [Sc2, Varianza corregida Sc, Corrección del sesgo, Estimador no viciado de la varianza]
---
# 🔧 Varianza corregida

*(U8 p.4-5 y Anexo 1 p.32-33; TP9 ej. 1d, 7d; parcial 2020 preg. 9; recuperatorio teoría.)*

## Fórmulas

$$S_x^2=\frac1n\sum(x_i-\bar x)^2\qquad S_c^2=\frac1{n-1}\sum(x_i-\bar x)^2=\frac{n}{n-1}\,S_x^2\qquad S_c=\sqrt{S_c^2}$$

Relación útil: $n\,S_x^2=(n-1)\,S_c^2=\sum(x_i-\bar x)^2$.

## Por qué hay que corregir

- $E(S_x^2)=\sigma^2\,\dfrac{n-1}{n}$ ⟹ $S_x^2$ **subestima sistemáticamente** $\sigma^2$ (es **sesgado**).
- $E(S_c^2)=\sigma^2$ ⟹ $S_c^2$ es **insesgado** (Anexo 1: se pasa el coeficiente $\tfrac{n-1}{n}$ al otro miembro).
- $\dfrac n{n-1}>1$ ⟹ siempre $S_c^2>S_x^2$; si $n\to\infty$, el factor $\to1$ y la diferencia desaparece.

## ¿Cuándo corregir?

| Muestra | Regla de la cátedra |
|---|---|
| **Pequeña** | **usar $S_c^2$** |
| **Grande** | $S_x^2\approx\sigma^2$, **no se corrige** |

> [!warning] ⚠️ Umbral $n=30$ ambiguo
> p.4 dice "$n<30$ → $S_c^2$; $n\ge30$ → $S_x^2$"; el Anexo 1 (p.33) y el apunte 2020 dicen "$n\le30$ pequeña, $n>30$ grande". En los ejemplos de la presentación el **problema A** ($n=30$) se trata como **pequeña** y el **B** ($n=30$) como **grande**. Seguí el criterio de la consigna; ante la duda en $n=30$, indicá cuál adoptás.

## Ejemplos resueltos

> [!example] Problema A (p.4)
> $n=30,\ S_x^2=3{,}3433$: $S_c^2=\dfrac{30}{29}\cdot3{,}3433=3{,}4586$ fallas²; $S_c=1{,}8597$. La corrección sube $S_x^2$ un **3,4 %** ($\tfrac1{29}$).

> [!example] Parcial 2020, preg. 9
> $n=20,\ CV=32{,}5\ \%,\ \sum x=240$: $\bar x=12$; $S_x=0{,}325\cdot12=3{,}9$; $S_x^2=15{,}21$; $S_c^2=15{,}21\cdot\dfrac{20}{19}=\mathbf{16{,}01}$.

> [!example] Recuperatorio teoría
> $n=10,\ S_x^2=255$ ⟹ estimación puntual no viciada de $\sigma^2$: $255\cdot\dfrac{10}{9}=\mathbf{283{,}33}$.
> $E(S_c^2)=\sigma^2$ (opción a).

> [!tip] Pregunta para razonar (p.5)
> Si $n$ pasa de 30 a 300: $\dfrac{300}{299}=1{,}0033$ ⟹ la diferencia entre $S_x^2$ y $S_c^2$ ya **no es relevante**.

## 🔗 Relacionado
[[Estimación puntual y propiedades de los estimadores]] · [[Intervalo de confianza para la media (muestra pequeña, t de Student)]] · [[Intervalo de confianza para la varianza (chi cuadrado)]]
