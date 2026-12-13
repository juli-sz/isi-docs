---
tags: [pye-u8, estimacion, intervalo-confianza, media]
aliases: [IC media muestra grande, IC media z, Intervalo para la media con z]
---
# 📏 Intervalo de confianza para la media (muestra grande)

*(U8 p.6-8 y Anexo 1 p.33-35; TP9 ej. 2, 3, 4; parcial 2021 práctico, preg. 1.)*

## Cuándo se usa

**Muestra grande ($n\ge30$)**: por el TCL (U7) $\bar x$ es Normal. Si $\sigma$ es **desconocida**, se reemplaza **directamente por $S_x$ sin corregir**.

## Fórmula

$$IC:\ \bar x\pm z_1\frac{S_x}{\sqrt n}\qquad P\!\left(\bar x-z_1\frac{S_x}{\sqrt n}\le\mu\le\bar x+z_1\frac{S_x}{\sqrt n}\right)=NC$$

- $z_1$ tal que $P(-z_1\le Z\le z_1)=NC$: **0,90 → 1,645 · 0,95 → 1,96 · 0,99 → 2,58**.
- Si $\sigma$ **fuera conocida**: $\bar x\pm z_1\dfrac{\sigma}{\sqrt n}$ (cuadro resumen de otros años).
- **Error** (semiancho) $=z_1\dfrac{S_x}{\sqrt n}$; $LI=\bar x-\text{error}$, $LS=\bar x+\text{error}$.

### Deducción (Anexo 1, p.34)

$z_i=\dfrac{\bar x-\mu}{\sigma/\sqrt n}$ ⟹ $P(-z_1\le z_i\le z_1)=NC$ ⟹ se despeja $\mu$ en el centro ⟹ $P\!\left(\bar x-z_1\frac\sigma{\sqrt n}\le\mu\le\bar x+z_1\frac\sigma{\sqrt n}\right)=NC$.

## Ejemplo: caudal de la pistola Airless (Caso B, p.6)

$\bar x=1{,}1263$ l/min, $S_x=0{,}4213$, $n=30$ ⟹ error estándar $\dfrac{0{,}4213}{\sqrt{30}}=0{,}0769$.

| NC | $z_1$ | Intervalo (l/min) |
|:--:|:--:|:--:|
| 90 % | 1,645 | $[0{,}9999;\ 1{,}2527]$ |
| 95 % | 1,96 | $[0{,}9756;\ 1{,}2771]$ |
| 99 % | 2,58 | $[0{,}9279;\ 1{,}3248]$ |

**Interpretación (95 %):** el caudal medio real está entre 0,976 y 1,277 l/min; la especificación nominal de **1,00 queda dentro** ⟹ **no hay evidencia** de que el proceso esté desregulado. Si la especificación fuera $\mu\le1{,}10$, el $LS=1{,}2771>1{,}10$: **no puede descartarse** que la media real la supere.

> [!example] TP9 ej. 4 — zinc en el río
> $n=36,\ \bar x=2{,}6,\ S_x=0{,}3$ ⟹ error estándar $0{,}05$. 95 %: $2{,}6\pm1{,}96\cdot0{,}05=[2{,}502;\ 2{,}698]$. 99 %: $2{,}6\pm2{,}58\cdot0{,}05=[2{,}471;\ 2{,}729]$.

> [!example] Correas (p.23): $n=40,\ \bar x=1820$ h, $S_x=310$ h
> $n\ge30$ ⟹ **grande**. $\dfrac{310}{\sqrt{40}}=49{,}0$; $95\ \%$: $1820\pm1{,}96\cdot49{,}0=[1723{,}9;\ 1916{,}1]$ h. La garantía de **1800 h queda dentro** ⟹ **no se rechaza**. Más casos en [[Problemas aplicados de estimación (resueltos)]].

> [!example] Examen 2021: ¿con qué NC?
> IC para $\sigma$ con límite superior $9{,}65$, $S_x^2=64$, $n=32$: $8+z\cdot\dfrac{8}{\sqrt{64}}=9{,}65\Rightarrow z=1{,}65\Rightarrow NC=\mathbf{90\ \%}$ (ver [[Intervalo de confianza para el desvío (muestra grande)]]).

## Propiedades y decisión

- Intervalo **simétrico** en torno a $\bar x$; mayor NC ⟹ más ancho ([[Error estándar, confianza y precisión]]).
- **Criterio de la cátedra:** declarar **NO CONFORME** solo si **todo** el IC queda fuera de la especificación; si cruza el límite es zona gris ⟹ **ampliar $n$** (o decidir con riesgo conocido).
- Duplicar $n$ achica el intervalo por $\sqrt2$ (no a la mitad).

## 🔗 Relacionado
[[Intervalo de confianza para la media (muestra pequeña, t de Student)]] · [[Tamaño de muestra para la media]] · [[Teorema central del límite]] · [[Cuadro resumen de intervalos de confianza]]
