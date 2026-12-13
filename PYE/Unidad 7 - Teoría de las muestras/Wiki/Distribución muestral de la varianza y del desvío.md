---
tags: [pye-u7, muestras, desvio-muestral]
aliases: [Distribución muestral del desvío estándar, Distribución muestral de la varianza, Error estándar del desvío]
---
# 📐 Distribución muestral de la varianza y del desvío

*(U7 p.7-8 y p.11; Apunte 2020 cap. 6.1, ec. 6.6.)* Igual que $\bar x$, el **desvío muestral $S_x$ es una variable aleatoria**: cada muestra da un valor distinto. Los parámetros siguientes valen para **poblaciones infinitas o muestreo con reposición**.

## Fórmulas

$$E(S_x)=\sigma_x\qquad V(S_x)=\frac{\sigma_x^2}{2n}\qquad DS(S_x)=\frac{\sigma_x}{\sqrt{2n}}\qquad S_x\sim N\!\left(\sigma_x;\ \frac{\sigma_x^2}{2n}\right)\ \text{si } n\to\infty$$

- $DS(S_x)=\sigma/\sqrt{2n}$ es el **error estándar del desvío**: usa $\sqrt{2n}$, mientras que el de la media usa $\sqrt n$.
- Mayor $n$ ⟹ estimación de $\sigma$ más precisa (la dispersión de $S_x$ cae con $\sqrt{2n}$).
- Se usa para armar el **IC del desvío con muestra grande** → [[Intervalo de confianza para el desvío (muestra grande)]].

> [!warning] ⚠️ Matiz sobre "insesgado"
> La presentación dice que $S_x$ es insesgado para $\sigma$ ($E(S_x)=\sigma$). Pero en U8 (p.4) se aclara que $S_x^2$ es **sesgado** para $\sigma^2$ ($E(S_x^2)=\sigma^2\tfrac{n-1}{n}$). Estas fórmulas son **aproximaciones para $n$ grande**; en muestras pequeñas la variable adecuada es $\chi^2$ (→ [[Intervalo de confianza para la varianza (chi cuadrado)]]).

## Ejemplos (p.7-8)

> [!example] Tiempo de arranque de bombas
> $\sigma=3{,}2$ s, $n=16$: $E(S_x)=3{,}2$ s; $DS(S_x)=\dfrac{3{,}2}{\sqrt{32}}=\dfrac{3{,}2}{5{,}657}\approx0{,}565$ s.
> Un $S_x=4{,}5$ s está a $\dfrac{4{,}5-3{,}2}{0{,}565}=2{,}30$ desvíos por encima de lo esperado ⟹ posible mayor variabilidad (desgaste, inestabilidad eléctrica).

> [!example] Tiempos de respuesta del ERP
> $\sigma=0{,}30$ s, $n=25$: $DS(S_x)=\dfrac{0{,}30}{\sqrt{50}}=\dfrac{0{,}30}{7{,}071}\approx0{,}0424$ s.
> Para $S_x=0{,}42$ s: $z=\dfrac{0{,}42-0{,}30}{0{,}0424}\approx2{,}83$ ⟹ $P(S_x\ge0{,}42)=0{,}50-0{,}4977=\mathbf{0{,}0023}$ (0,23 %) ⟹ **señal de aumento de la variabilidad**.

Preguntas de p.8: si $n$ pasa de 25 a 50, $DS(S_x)=0{,}30/\sqrt{100}=0{,}030$ s (baja por el factor $1/\sqrt2\approx0{,}71$): el costo de duplicar el monitoreo rinde menos de lo que se espera.

## Resumen comparativo (p.11)

| Variable | Media | Varianza | Desvío estándar |
|---|---|---|---|
| $\bar x$ | $E(\bar x)=\mu$ | $V(\bar x)=\sigma^2/n$ | $DS(\bar x)=\sigma/\sqrt n$ |
| $S_x$ | $E(S_x)=\sigma$ | $V(S_x)=\sigma^2/2n$ | $DS(S_x)=\sigma/\sqrt{2n}$ |

## 🔗 Relacionado
[[Distribución muestral de la media]] · [[Teorema central del límite]] · [[Varianza corregida]] · [[Intervalo de confianza para el desvío (muestra grande)]]
