---
tags: [pye-u8, estimacion, intervalo-confianza, desvio, varianza]
aliases: [IC desvío muestra grande, IC varianza muestra grande, IC sigma con z]
---
# 📐 Intervalo de confianza para el desvío (muestra grande)

*(U8 p.9-10 y Anexo 1 p.35-36; TP9 ej. 6; parcial 2021 práctico, preg. 1-2.)* Con **muestra grande** $S_x$ es aproximadamente Normal (U7: $S_x\sim N(\sigma;\ \sigma^2/2n)$), por lo que el IC se arma como el de la media.

## Fórmulas

$$IC\ \text{para }\sigma:\ S_x\pm z_1\frac{S_x}{\sqrt{2n}}\qquad IC\ \text{para }\sigma^2:\ \text{elevar al cuadrado los límites del IC de }\sigma$$

- El error estándar de $S_x$ usa **$\sqrt{2n}$** (no $\sqrt n$): [[Distribución muestral de la varianza y del desvío]].
- Anexo 1: $P\!\left(S_x-z_1\frac{S_x}{\sqrt{2n}}\le\sigma\le S_x+z_1\frac{S_x}{\sqrt{2n}}\right)=NC$ y luego se eleva al cuadrado.
- El IC para $\sigma^2$ **no es simétrico** alrededor de $S_x^2$ (por el cuadrado).

## Ejemplo: desvío del caudal (Caso B, p.9)

$S_x=0{,}4213,\ n=30$ ⟹ error estándar $\dfrac{0{,}4213}{\sqrt{60}}=\dfrac{0{,}4213}{7{,}746}=0{,}0544$ l/min.

| NC | $z_1$ | IC para $\sigma$ (l/min) | IC para $\sigma^2$ ((l/min)²) |
|:--:|:--:|:--:|:--:|
| 95 % | 1,96 | $[0{,}3147;\ 0{,}5279]$ | $[0{,}0991;\ 0{,}2786]$ |
| 99 % | 2,58 | $[0{,}2810;\ 0{,}5617]$ | $[0{,}0790;\ 0{,}3155]$ |

**Interpretación:** con 95 %, el desvío real está entre 0,31 y 0,53 l/min; frente a un nominal de 1,00 l/min es una variabilidad de hasta **±53 %** ⟹ proceso **bastante impreciso**. Si el estándar exige $\sigma\le0{,}30$, el $LI=0{,}3147>0{,}30$ ⟹ **no cumple**.

> [!example] Examen 2021 (práctico, preg. 1)
> $LS_\sigma=9{,}65,\ S_x^2=64\ (S_x=8),\ n=32$: $S_x+z\dfrac{S_x}{\sqrt{2n}}=8+z\cdot\dfrac{8}{8}$ ⟹ $z=1{,}65$ ⟹ **NC = 90 %**.

> [!example] TP9 ej. 6 — paquetes de semillas
> $n=41,\ S_x=1{,}6$ g, NC 95 %: error estándar $\dfrac{1{,}6}{\sqrt{82}}=0{,}1767$; $IC_\sigma=1{,}6\pm1{,}96\cdot0{,}1767=[1{,}25;\ 1{,}95]$ g (cálculo propio; el TP resuelto de otros años mezcla los datos). Con una especificación de variación de $0{,}2\ \%$ de 1 kg ($=2$ g): $LS=1{,}95<2$ ⟹ el lote cumple (interpretación del enunciado, que es ambiguo).

> [!warning] ⚠️ Examen 2021, preg. 2 (n = 60)
> Con $CV=38\ \%$ e ingresos $750\,000$ (suma, $\bar x=12\,500$), $S_x=4750$: la fórmula de la presentación da $4750\pm1{,}96\cdot\dfrac{4750}{\sqrt{120}}=[3900;\ 5600]$, pero la clave del examen es $[3932{,}32;\ 5567{,}68]$. No pude reproducir la clave con estas fórmulas (diferencia ≈ 0,8 %); el planteo es el mismo.

## ¿Y con muestra pequeña?

Se usa la distribución $\chi^2$ (asimétrica) → [[Intervalo de confianza para la varianza (chi cuadrado)]]. Preg. 3 del práctico 2021 ($n=25$): $P(9080{,}86\le\sigma\le16186{,}91)=95\ \%$ (planteo $\chi^2$ con $\nu=24$).

## 🔗 Relacionado
[[Intervalo de confianza para la varianza (chi cuadrado)]] · [[Distribución muestral de la varianza y del desvío]] · [[Intervalo de confianza para la media (muestra grande)]] · [[Cuadro resumen de intervalos de confianza]]
