---
tags: [pye-u8, estimacion, tamano-de-muestra]
aliases: [Tamaño de muestra, Tamaño óptimo de la muestra, Cálculo de n, Tolerancia]
---
# 📦 Tamaño de muestra para la media

*(U8 p.15-17 y Anexo 1 p.38-40; TP9 ej. 2c, 3c, 7g; preguntero y recuperatorio; parcial 2020 preg. 13.)*

## El problema

Antes de un estudio de campo hay que saber **cuántas mediciones** hacer: si $n$ es chico el IC es inútil; si es grande se desperdician recursos. $n$ equilibra **variabilidad** ($\sigma^2$), **confianza** ($z_1$) y **precisión exigida** ($d$ = tolerancia = margen de error admisible).

## Fórmulas

Del error máximo $d=z_1\dfrac{\sigma}{\sqrt n}$ se despeja $n$:

| Población | Fórmula |
|---|---|
| **Infinita** (o con reposición) | $$n=\frac{z_1^2\,\sigma^2}{d^2}$$ |
| **Finita $N$** (sin reposición) | $$n=\frac{z_1^2\,\sigma^2\,N}{d^2(N-1)+z_1^2\,\sigma^2}$$ |

- Si $\sigma^2$ es desconocida se reemplaza por $S_x^2$ de una **muestra piloto** o estudio anterior (la *muestra piloto* sirve para obtener información desconocida que permita calcular $n$).
- **Relación entre ambas:** $n_{fin}=\dfrac{n_{inf}\,N}{N-1+n_{inf}}$; si $N\to\infty$ la finita converge a la infinita.
- $d$ se expresa **en las unidades de la variable**; si viene como porcentaje de la media, $d=\%\cdot\bar x$ (ej. TP9: "tolerancia del 8 % sobre el promedio").
- **Siempre se redondea hacia arriba.**

## De qué depende $n$ (Anexo 1)

| Factor | Efecto |
|---|---|
| Variabilidad $\sigma^2$ | **directo** (más variabilidad ⟹ más $n$) |
| Confianza ($z_1$) | **directo** (NC = 1 ⟹ $n=\infty$) |
| Tolerancia $d$ | **inverso** (si $d\to0$, $n\to\infty$, equivale a $n=N$) |

⟹ **Reducir $d$ a la mitad cuadruplica $n$.** Si aumenta el coeficiente de variación (con la media fija), **$n$ aumenta**.

## Ejemplos resueltos (Caso B, caudal; $S_x^2=0{,}1775$, NC 95 %, $z=1{,}96$)

| Tolerancia $d$ | Cálculo | $n$ (infinita) |
|:--:|---|:--:|
| 0,10 | $3{,}8416\cdot0{,}1775/0{,}0100=68{,}19$ | **69** |
| 0,05 | $3{,}8416\cdot0{,}1775/0{,}0025=272{,}78$ | **273** |
| 0,15 | $3{,}8416\cdot0{,}1775/0{,}0225=30{,}31$ | **31** |

**Lote finito $N=200$ (p.16):**
- $d=0{,}10$: $n_{fin}=\dfrac{69\cdot200}{200-1+69}=\dfrac{13\,800}{268}=51{,}49\to\mathbf{52}$ (−25 %).
- $d=0{,}05$: $n_{fin}=\dfrac{273\cdot200}{472}=115{,}68\to\mathbf{116}$ (−58 %).
- Cuanto más chico $N$ respecto de $n_{inf}$, mayor el ahorro; $n_{fin}\approx n_{inf}$ cuando $n_{inf}\ll N$ (es decir $n/N$ pequeño).

> [!example] Decisión de ingeniería (p.16)
> Laboratorio máximo 50 mediciones/turno; con $d=0{,}10$ y 95 % hacen falta 69 ⟹ **no alcanza**. Opciones: bajar NC a 90 % ($1{,}645^2\cdot0{,}1775/0{,}01=48{,}03$); aceptar $d=0{,}12$ ($47{,}36$); $d=0{,}11$ da $56{,}36\to57$ (insuficiente). Se negocia **$d$ vs. capacidad**, manteniendo el NC acordado.
> ⚠️ La presentación escribe $n=48$ y $n=47$ (redondea al entero más cercano); por la regla "siempre hacia arriba" serían **49 y 48**: conclusión igual (factibles).

> [!example] Preguntas de examen
> - Preguntero: variabilidad ⟹ **directa**; error tolerado ⟹ **inversa**; "tolerancia aumenta ⟹ $n$ **disminuye**" (parcial 2021).
> - Recuperatorio: $n_1$ con NC 90 %, $\sigma^2=100$, $d=5$ y $n_2$ con NC 95 %, $\sigma^2=75$, $d=8$ — la clave marca $n_1=n_2$. ⚠️ Con $n=z^2\sigma^2/d^2$ da $n_1\approx10{,}8$ y $n_2\approx4{,}5$: **no coinciden**; revisar el enunciado antes de confiar en la clave.
> - Parcial 2020, preg. 13: $n$ fijo; $d$ pasa de 9,5 a 12,5 ⟹ $z_2=1{,}96\cdot\dfrac{12{,}5}{9{,}5}=2{,}58$ ⟹ **NC = 99 %**.
> - TP9 ej. 2c ($S_x^2=12{,}4224,\ \bar x=9{,}74$, NC 90 %, $d=8\ \%$ de $\bar x=0{,}779$): $n=\dfrac{1{,}65^2\cdot12{,}4224}{0{,}779^2}=55{,}7\to56>50$ ⟹ **muestra insuficiente**.

## 🔗 Relacionado
[[Tamaño de muestra para la proporción]] · [[Error estándar, confianza y precisión]] · [[Muestreo sin reposición y factor de corrección]] · [[Intervalo de confianza para la media (muestra grande)]] · [[Cuadro resumen de intervalos de confianza]]
