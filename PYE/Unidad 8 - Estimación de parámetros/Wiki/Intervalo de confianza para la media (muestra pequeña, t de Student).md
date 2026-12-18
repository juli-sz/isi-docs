---
tags: [pye-u8, estimacion, intervalo-confianza, media, t-student]
aliases: [IC media muestra pequeña, IC media t, t de Student]
---
# 🎓 Intervalo de confianza para la media (muestra pequeña, t de Student)

*(U8 p.11-12 y Anexo 1 p.36-37; TP9 ej. 5, 7; parcial 2020 preg. 7.)*

## Por qué no alcanza la Normal

Con $n$ pequeña ($n<30$ en la presentación) $\sigma$ es desconocida y al reemplazarla por $S_x$ (una **variable**) se agrega incertidumbre: la distribución ya no es Normal, tiene **colas más pesadas**. **Gosset (1908, "Student")** demostró que, **si la variable original es Normal**,

$$t=\frac{\bar x-\mu}{S_x/\sqrt{n-1}}=\frac{\bar x-\mu}{S_c/\sqrt n}\ \text{ sigue una t de Student con }\ \nu=n-1\ \text{grados de libertad}$$

- **Grados de libertad $\nu=n-1$:** al usar $\bar x$ para calcular $S_x$ se "consume" un dato; quedan $n-1$ valores libres.
- **Cuanto menor $\nu$, más pesadas las colas ⟹ mayor $t_1$ ⟹ IC más ancho.**
- Si $\nu\ge30$, $t_1\approx z_1$ (converge a la Normal). Es **simétrica**.

## Fórmula

$$IC:\ \bar x\pm t_1\frac{S_x}{\sqrt{n-1}}\qquad P\!\left(\bar x-t_1\frac{S_x}{\sqrt{n-1}}\le\mu\le\bar x+t_1\frac{S_x}{\sqrt{n-1}}\right)=NC$$

- **Equivalente con varianza corregida:** $\bar x\pm t_1\dfrac{S_c}{\sqrt n}$ (**idénticas**, porque $S_c=S_x\sqrt{n/(n-1)}$).
- $t_1$ se busca en la **tabla t de Student** con $\nu=n-1$ y el NC pedido ($t_{\nu;\,NC}$).
- ⚠️ **No mezclar:** con $S_x$ se divide por $\sqrt{n-1}$; con $S_c$, por $\sqrt n$.

## Valores de la tabla citados

| $\nu$ |  NC 90 %  |     NC 95 %      |  NC 99 %  | Fuente                          |
| :---: | :-------: | :--------------: | :-------: | ------------------------------- |
|  29   | **1,699** |    **2,045**     | **2,756** | U8 p.11-12                      |
|  24   |   1,71    |        —         |     —     | parcial 2020, preg. 7           |
|  22   |     —     |        —         |   2,82    | TP9 ej. 7                       |
|  16   |     —     |        —         |   2,92    | TP9 ej. 5                       |
|  17   |     —     | **2,110** (95 %) |     —     | integrador U8 p.25: $t(\nu=17)$ |

## Ejemplo: fallas por cuero (Caso A, p.11-12)

$\bar x=3{,}70,\ S_x=1{,}8285,\ n=30\ (\nu=29)$ ⟹ $\dfrac{S_x}{\sqrt{n-1}}=\dfrac{1{,}8285}{\sqrt{29}}=\dfrac{1{,}8285}{5{,}385}=0{,}3395$.

|  NC  | $t_1$ | Error $t_1\cdot0{,}3395$ |    IC (fallas/cuero)    |
| :--: | :---: | :----------------------: | :---------------------: |
| 90 % | 1,699 |          0,5769          | $[3{,}1231;\ 4{,}2769]$ |
| 95 % | 2,045 |          0,6942          | $[3{,}0058;\ 4{,}3942]$ |
| 99 % | 2,756 |          0,9357          | $[2{,}7643;\ 4{,}6357]$ |

**Interpretación (95 %):** si la especificación exige $\mu\le3$ fallas, el $LI=3{,}01>3{,}00$ ⟹ el proceso **NO cumple**, con 95 % de confianza ⟹ criterio del jefe de calidad ("si el LI supera 3, se detiene el proceso") ⟹ **detener y ajustar**. Con $\bar x=2{,}5$ y el mismo $S_x$: $IC_{95\%}=[1{,}80;\ 3{,}19]$, $LI<3$ ⟹ cumpliría.
En la comparación con la Normal: $t_1=2{,}045$ vs $z=1{,}96$ ⟹ el IC con $t$ es $\dfrac{2{,}045}{1{,}96}-1\approx4{,}3\ \%$ **más ancho**.

> [!example] TP9 ej. 5 — aspas de molino
> $n=17,\ \bar x=3{,}42$ g, $S_x=0{,}68$, NC 99 %, $\nu=16$, $t=2{,}92$: $\dfrac{0{,}68}{\sqrt{16}}=0{,}17$; error $=2{,}92\cdot0{,}17=0{,}4964$ ⟹ $IC=[2{,}92;\ 3{,}92]$ g.

> [!example] Parcial 2020, preg. 7
> $n=25,\ S_x=0{,}08$ mm, NC 90 %, $\nu=24,\ t=1{,}71$: error $=1{,}71\cdot\dfrac{0{,}08}{\sqrt{24}}=0{,}0279$ ⟹ $IC=[4{,}022;\ 4{,}078]$ (centro $\bar x=4{,}05$).

> [!warning] ⚠️ Supuesto
> La $t$ exige variable **Normal**. En el caso A (fallas, discreta y asimétrica) la presentación la usa igual (pregunta 3, p.12); se justifica porque la $t$ es **robusta** a apartamientos moderados de la normalidad, pero no es un resultado exacto.

## 🔗 Relacionado
[[Intervalo de confianza para la media (muestra grande)]] · [[Varianza corregida]] · [[Intervalo de confianza para la varianza (chi cuadrado)]] · [[Cuadro resumen de intervalos de confianza]]
