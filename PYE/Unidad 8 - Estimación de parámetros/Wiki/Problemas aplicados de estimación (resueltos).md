---
tags: [pye-u8, estimacion, integrador, problemas]
aliases: [Problemas aplicados U8, Integrador U8, Auditoría estadística de cierre de turno]
---
# 🧩 Problemas aplicados de estimación (resueltos)

*(U8 p.23-26 y TP9.)* Resolución **propia** con las fórmulas de la unidad (el material solo da los enunciados). Valores de tablas que **no figuran** en la presentación ($t$ y $\chi^2$ con $\nu=24$ y $19$) se tomaron con más decimales que la Tabla N° 2 / N° 3 de la cátedra ([[PYE/Fuentes/Tablas estadisticas.pdf]]: $t_{24;95\%}=2{,}06$; $t_{19;95\%}=2{,}09$; $\chi^2_{24}=36{,}4$ y $13{,}8$; $\chi^2_{19}=30{,}1$ y $10{,}1$): los límites cambian en la 3ª decimal.

## A. Efluente de cromo (p.23): $n=25,\ \sum x=120{,}5,\ \sum x^2=587{,}8$; norma $\mu\le5{,}0$

1. $\bar x=\dfrac{120{,}5}{25}=4{,}82$; $S_x^2=\dfrac{587{,}8}{25}-4{,}82^2=0{,}2796$; $S_x=0{,}5288$.
2. $S_c^2=0{,}2796\cdot\dfrac{25}{24}=0{,}2912$; $S_c=0{,}5397$ (necesaria: $n<30$, $S_x^2$ subestima $\sigma^2$).
3. $t_{24;95\%}=2{,}064$: error $=2{,}064\cdot\dfrac{0{,}5288}{\sqrt{24}}=0{,}2228$ ⟹ $IC_{95\%}=[4{,}597;\ 5{,}043]$.
4. El **LS = 5,043 > 5,0**: **no puede afirmarse** que cumple la norma (indeterminado); el límite **decisivo** es el **superior**.
5. $IC_{90\%}\ \sigma^2=\left[\dfrac{25\cdot0{,}2796}{36{,}415};\ \dfrac{25\cdot0{,}2796}{13{,}848}\right]=[0{,}192;\ 0{,}505]$.
6. $n=\dfrac{1{,}96^2\cdot0{,}2796}{0{,}20^2}=26{,}85\to\mathbf{27}$.

## B. Correas del tambor (p.23): $n=40,\ \bar x=1820$ h, $S_x=310$ h; garantía 1800 h

1. $n\ge30$ ⟹ **grande** ($z$): $\pm1{,}96\cdot\dfrac{310}{\sqrt{40}}=\pm96{,}1$ ⟹ $IC_{95\%}=[1723{,}9;\ 1916{,}1]$ h.
2. 1800 queda **dentro** ⟹ **no se rechaza** la garantía.
3. $IC_\sigma$: error estándar $\dfrac{310}{\sqrt{80}}=34{,}66$; $310\pm1{,}96\cdot34{,}66=[242{,}1;\ 377{,}9]$ h (variabilidad considerable entre correas: $\sigma$ de 242 a 378 h).
4. Percentil 5 con las estimaciones puntuales: $1820-1{,}645\cdot310=\mathbf{1310}$ h (reemplazo preventivo).
5. $N=80$, $d=50$, 99 %: $n_{inf}=\dfrac{2{,}58^2\cdot310^2}{50^2}=255{,}9$; $n_{fin}=\dfrac{2{,}58^2\cdot310^2\cdot80}{50^2\cdot79+2{,}58^2\cdot310^2}=61{,}1\to\mathbf{62}$.

## C. Trazabilidad del ERP (p.24): $n=36,\ \bar x=2{,}14$ s, $S_x=0{,}68$ s; SLA: $\mu\le2{,}50$ y $\sigma\le0{,}50$

| NC | $z_1$ | Error | $IC$ para $\mu$ |
|:--:|:--:|:--:|:--:|
| 90 % | 1,645 | 0,186 | $[1{,}954;\ 2{,}326]$ |
| 95 % | 1,96 | 0,222 | $[1{,}918;\ 2{,}362]$ |
| 99 % | 2,58 | 0,292 | $[1{,}848;\ 2{,}432]$ |

- Más NC ⟹ más ancho. Con 95 %, $LS=2{,}362<2{,}50$ ⟹ el SLA de tiempo medio **se cumple** (CONFORME).
- $IC_{95\%}\ \sigma$: error estándar $\dfrac{0{,}68}{\sqrt{72}}=0{,}0801$ ⟹ $[0{,}523;\ 0{,}837]$ s ⟹ $LI>0{,}50$ ⟹ **NO cumple** $\sigma\le0{,}50$.
- Con $\bar x=2{,}35$: $IC_{95\%}=[2{,}128;\ 2{,}572]$ ⟹ el $LS>2{,}50$ ⟹ **INDETERMINADO** (zona gris).
- $d=0{,}10$, 99 %: $n=\dfrac{2{,}58^2\cdot0{,}68^2}{0{,}10^2}=307{,}8\to\mathbf{308}$ consultas.

## D. Integrador (p.25-26): auditoría de cierre de turno

| Sector | Datos | Distribución | IC | Especificación | Resultado |
|---|---|:--:|---|---|---|
| **Espesor** | $n=20,\ \sum x=49{,}6,\ \sum x^2=123{,}64$ ⟹ $\bar x=2{,}48,\ S_x^2=0{,}0316,\ S_c^2=0{,}0333$ | $t$ ($\nu=19$; 2,093) | $IC_{95\%}\ \mu=[2{,}395;\ 2{,}565]$ | $\mu\in[2{,}3;\ 2{,}7]$ | **CONFORME** (todo dentro) |
| **Temperatura** | $n=50,\ \bar x=38{,}2,\ S_x=2{,}1$ | $z$ (2,58) | $IC_{99\%}\ \mu=[37{,}43;\ 38{,}97]$ | $\mu\le40$ | **CONFORME** ($LS<40$) |
| **ERP** | $n=18,\ \sum x=61{,}2,\ \sum x^2=214{,}8$ ⟹ $\bar x=3{,}40,\ S_x^2=0{,}3733$ | $t$ ($\nu=17$; 2,110) | $IC_{95\%}\ \mu=[3{,}087;\ 3{,}713]$ | $\mu\le4{,}00$ | **CONFORME** |

Resto de consignas:
- **5.** $IC_{90\%}\ \sigma^2_{esp}=\left[\dfrac{20\cdot0{,}0316}{30{,}144};\ \dfrac{20\cdot0{,}0316}{10{,}117}\right]=[0{,}0210;\ 0{,}0625]$ ⟹ $\sigma\in[0{,}14;\ 0{,}25]$ mm: proceso **estable**.
- **6.** $IC_{95\%}\ \sigma_{temp}=2{,}1\pm1{,}96\cdot\dfrac{2{,}1}{\sqrt{100}}=[1{,}69;\ 2{,}51]$ °C (baño razonablemente uniforme).
- **7.** Espesor, $d=0{,}05$, 95 %, $S_x^2=0{,}0316$: **a)** infinita $n=\dfrac{3{,}8416\cdot0{,}0316}{0{,}0025}=48{,}6\to\mathbf{49}$; **b)** $N=150$: $n=36{,}9\to\mathbf{37}$ (partiendo de $n_{inf}=49$ redondeado, $\frac{49\cdot150}{149+49}=37{,}1\to38$).
- **8. Recomendación:** las tres líneas son **conformes** ⟹ **despachar** el lote (el espesor es el más ajustado a la especificación: IC bien dentro de [2,3; 2,7]).

> [!example] TP9 ej. 7 — $n=23$ (pequeña), $\bar x=3{,}22,\ S_x^2=4{,}78$
> $S_c^2=4{,}78\cdot\dfrac{23}{22}=4{,}997$; $t_{22;99\%}=2{,}82$: $IC=3{,}22\pm2{,}82\cdot\dfrac{2{,}186}{\sqrt{22}}=[1{,}91;\ 4{,}53]$; $IC_{95\%}\ \sigma^2=[2{,}99;\ 9{,}99]$; tamaño con $d=5\ \%\cdot3{,}22=0{,}161$ y NC 90 %: $n=\dfrac{1{,}645^2\cdot4{,}78}{0{,}161^2}\approx499$ ⟹ $>23$: **muestra insuficiente** (el TP resuelto usa $z=1{,}64$ y obtiene 496).

> [!warning] ⚠️ Material
> U8 repite como "14. Problema integrador" (p.28-29) el integrador de U7 → [[Problema integrador U7 - curtiembre]]. Los TP resueltos de otros años contienen errores (ej. 6 mezcla datos): usar solo como guía.

## 🔗 Relacionado
[[Cuadro resumen de intervalos de confianza]] · [[Intervalo de confianza para la media (muestra grande)]] · [[Intervalo de confianza para la media (muestra pequeña, t de Student)]] · [[Intervalo de confianza para la varianza (chi cuadrado)]] · [[Tamaño de muestra para la media]]
