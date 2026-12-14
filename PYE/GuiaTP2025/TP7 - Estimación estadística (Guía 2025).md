---
title: TP7 - Estimación estadística (Guía 2025)
description: Resolución de la Guía de TP ISI 2025, TP7 (págs. 38-41) de Probabilidad y Estadística, con las fórmulas, tablas y convenciones de la cátedra.
tags: [pye, guia-tp-2025, pye-u8]
aliases: [TP7 2025, TP7 Estimación 2025]
---
# 📝 TP7 — Estimación estadística (Guía 2025)

*(Guía TP ISI 2025, págs. 38-41 · teoría: [[U8 Estimación.pdf|U8]] · apunte campus: [[Unidad 8.pdf|Unidad 8 (Garber)]] · cuadro: [[Tablas-Unidad 7 y 8.pdf|Tablas Unidad 7 y 8]] · apuntes: [[Unidad 8 - Estimación de parámetros/index|Unidad 8]])*

> [!info] Cómo está resuelto
> - **Fórmulas:** las del recuadro de la guía (p.38) y de [[U8 Estimación.pdf|U8]] (resumen p.27). Notación de la cátedra: $S_x^2$ = varianza **con $n$** (sesgada), $S_c^2=\dfrac{n}{n-1}S_x^2$ = varianza corregida ($=\hat\sigma^2$), $\bar x=\hat\mu$.
> - **Coeficientes $z$ (U8 p.6):** NC 0,90 → $z=1{,}645$ · NC 0,95 → $z=1{,}96$ · NC 0,99 → $z=2{,}58$.
> - **Tablas:** valores de **Tabla Nº 2** ($t$, columna NC = nivel de confianza bilateral, $\nu=n-1$) y **Tabla Nº 3** ($\chi^2$, percentiles $\chi^2_{p}$ con $p$ = probabilidad acumulada). Se usa el valor **de tabla** (2 decimales en $t$; 3 cifras en $\chi^2$); el valor exacto (scipy) se menciona solo si difiere.
> - **Muestra grande / pequeña:** grande $n>30$ ($z$); pequeña $n\le 30$ ($t$, $\chi^2$) (Garber U8 p.6 y p.10; U9 p.20). ⚠️ la guía p.38 escribe $n<30$ y U8 p.4 dice "$n\ge30$ grande"; **solo afecta a $n=30$ exacto** (ejercicio 6).
> - **"Desviación estándar de la muestra" = $S_x$** (divisor $n$), como en los ejemplos de U8/U9; por eso el IC de $\mu$ usa $S_x/\sqrt{n-1}$.
> - **Tamaño de muestra:** $n=\dfrac{z^2S_x^2}{d^2}$ (población infinita; $S_x^2$ de la muestra reemplaza a $\sigma^2$, U8 p.15), $d=$ % de $\bar x$, **siempre redondeado hacia arriba**.
> - **Error de la estimación** = máximo error posible $=z_1\dfrac{S_x}{\sqrt n}$ ó $t_1\dfrac{S_x}{\sqrt{n-1}}$ (U8 p.7-8).
> - Leyenda: ✔️ resuelto · 🔧 se explica el método · ⚠️ a confirmar con la cátedra.

## Fórmulas de la cátedra (guía p.38 · U8)

| Caso | Intervalo (NC) | Fuente |
|---|---|---|
| Puntual | $\hat\mu=\bar x$ (insesgado) · $\hat\sigma^2=S_c^2=\dfrac{n}{n-1}S_x^2$ (insesgado) · $S_x^2$ y $Me$, $Mo$ son **sesgados** · $\hat p=h$ | U8 p.4 |
| $\mu$, $n>30$ | $\bar x\pm z_1\dfrac{S_x}{\sqrt n}$ | U8 p.6 |
| $\sigma$ y $\sigma^2$, $n>30$ | $\sigma:\ S_x\pm z_1\dfrac{S_x}{\sqrt{2n}}$; $\sigma^2$: **elevar al cuadrado** los límites | U8 p.9 |
| $\mu$, $n\le 30$ | $\bar x\pm t_1\dfrac{S_x}{\sqrt{n-1}}$, $\nu=n-1$ | U8 p.11 |
| $\sigma^2$, $n\le 30$ | $\dfrac{nS_x^2}{\chi^2_{(1+NC)/2}}\le\sigma^2\le\dfrac{nS_x^2}{\chi^2_{(1-NC)/2}}$, $\nu=n-1$ ($\sigma$: raíz de los límites) | U8 p.13 |
| $n$ | $n=\dfrac{z_1^2\sigma^2}{d^2}$ (infinita) · $n=\dfrac{z_1^2\sigma^2N}{d^2(N-1)+z_1^2\sigma^2}$ (finita) | U8 p.15 |

Detalle: [[Estimación puntual y propiedades de los estimadores]] · [[Varianza corregida]] · [[Intervalo de confianza para la media (muestra grande)]] · [[Intervalo de confianza para la media (muestra pequeña, t de Student)]] · [[Intervalo de confianza para el desvío (muestra grande)]] · [[Intervalo de confianza para la varianza (chi cuadrado)]] · [[Tamaño de muestra para la media]] · [[Error estándar, confianza y precisión]] · [[Cuadro resumen de intervalos de confianza]].

> [!note] Proporción
> La guía TP7 **no trae ejercicios de proporción** (el recuadro la menciona: $h\pm z_1\sqrt{h(1-h)/n}$). Teoría en [[Intervalo de confianza para la proporción]].

---

## Ejercicio 1 — Evaluación del juego axial en ejes ✔️

**Datos:** retardo (ms): 6,33 · 6,37 · 6,36 · 6,32 · 6,37 ($n=5$).

**Resolución**

- **a) No viciada de $\mu$:** $\hat\mu=\bar x=\dfrac{6{,}33+6{,}37+6{,}36+6{,}32+6{,}37}{5}=\dfrac{31{,}75}{5}=6{,}35$ ms.
- **b) Viciadas de $\mu$:** la **mediana** y la **moda** (U8 p.4: $Me$ y $Mo$ son estimadores sesgados). Ordenados: 6,32 · 6,33 · **6,36** · 6,37 · 6,37 → $Me=6{,}36$ ms; $Mo=6{,}37$ ms.
- **c) Varianza (sesgada):** $\sum(x_i-\bar x)^2=(-0{,}03)^2+(-0{,}02)^2+0{,}01^2+0{,}02^2+0{,}02^2=0{,}0022$
  $$S_x^2=\frac{0{,}0022}{5}=0{,}00044\ \text{ms}^2\quad(S_x=0{,}0210)$$
- **d) Corrección ($n\le30$):**
  $$S_c^2=\frac{n}{n-1}S_x^2=\frac{5}{4}\cdot0{,}00044=0{,}00055\ \text{ms}^2\quad(\hat\sigma=0{,}0235)$$

> [!success] Respuesta
> a) $\hat\mu=6{,}35$ ms · b) $Me=6{,}36$ y $Mo=6{,}37$ (sesgadas) · c) $S_x^2=0{,}00044$ ms² · d) $\hat\sigma^2=S_c^2=0{,}00055$ ms² (insesgada).

---

## Ejercicio 2 — Problema 1 (TP2): ¿Está saturado el servicio de aplicaciones? ✔️

**Datos (TP2 Caso I, prob. 1):** solicitudes/s en 12 períodos: 40, 32, 37, 30, 24, 40, 38, 35, 40, 28, 32, 37 ($n=12$).

**Estadísticos:** $\sum x_i=413$ → $\bar x=34{,}4167$; $S_x^2=25{,}0764$ ($S_x=5{,}0076$); $S_c^2=\frac{12}{11}\cdot25{,}0764=27{,}3561$ ($\hat\sigma=5{,}2303$); $Me=36$, $Mo=40$.

**Resolución**

- **a) Puntual de $\mu$:** no sesgada $\hat\mu=\bar x=34{,}42$ sol/s; sesgadas: $Me=36$ y $Mo=40$ (**Fundamento:** $E(\bar x)=\mu$, U7/U8 p.4; $Me$ y $Mo$ no cumplen esa propiedad).
- **b) IC 95 % de $\mu$:** $n=12\le30$, $\sigma$ desconocido → $t$ de Student, $\nu=11$, NC 0,95 → $t_1=2{,}20$ (tabla Nº 2).
  $$\text{Error}=t_1\frac{S_x}{\sqrt{n-1}}=2{,}20\cdot\frac{5{,}0076}{\sqrt{11}}=2{,}20\cdot1{,}5099=3{,}32$$
  $$IC_{95\%}=34{,}42\pm3{,}32=[31{,}09\ ;\ 37{,}74]\ \text{sol/s}$$
- **c) Varianza puntual:** sesgada $S_x^2=25{,}08$ sol²/s²; insesgada $S_c^2=27{,}36$ sol²/s².
- **d) IC 95 % de $\sigma^2$:** $\nu=11$: $\chi^2_{0{,}975}=21{,}9$ y $\chi^2_{0{,}025}=3{,}82$ (tabla Nº 3); $nS_x^2=12\cdot25{,}0764=300{,}92$.
  $$LI=\frac{300{,}92}{21{,}9}=13{,}74\qquad LS=\frac{300{,}92}{3{,}82}=78{,}77\qquad IC_{95\%}(\sigma^2)=[13{,}74\ ;\ 78{,}77]\ \text{sol}^2/\text{s}^2$$
  (asimétrico respecto de $S_x^2$: propio de $\chi^2$, U8 p.14).

> [!success] Respuesta
> a) $\hat\mu=34{,}42$ (viciadas: $Me=36$, $Mo=40$) · b) $[31{,}09;\,37{,}74]$, error $3{,}32$ · c) $S_x^2=25{,}08$; $S_c^2=27{,}36$ · d) $[13{,}74;\,78{,}77]$.

> [!warning] ⚠️ Dato de la guía
> TP2 p.6 dice que el servidor "debería manejar 15 ± 5 sol/s" y TP8 p.43 habla de "$\mu=20$ ±5". No afecta a este TP.

---

## Ejercicio 3 — Problema 2 (TP2): ¡No te pases del tiempo de respuesta! ✔️

**Datos (TP2 Caso I, prob. 2):** 2,9 · 3,1 · 2,5 · 2,3 · 3,6 · 2,4 · 3,7 · 2,2 · 3,0 · 2,3 s ($n=10$).

**Estadísticos:** $\bar x=2{,}80$; $S_x^2=0{,}27$ ($S_x=0{,}5196$); $S_c^2=\frac{10}{9}\cdot0{,}27=0{,}30$; $Me=2{,}7$ (ordenados: 2,2 2,3 2,3 2,4 2,5 2,9 3,0 3,1 3,6 3,7); $Mo=2{,}3$.

**Resolución**

- **a)** No sesgada $\hat\mu=2{,}80$ s; sesgadas $Me=2{,}7$ y $Mo=2{,}3$ s.
- **b) IC 99 %:** $\nu=9$, NC 0,99 → $t_1=3{,}25$ (tabla Nº 2).
  $$\text{Error}=3{,}25\cdot\frac{0{,}5196}{\sqrt{9}}=0{,}563\qquad IC_{99\%}=2{,}80\pm0{,}563=[2{,}237\ ;\ 3{,}363]\ \text{s}$$
- **c)** $S_x^2=0{,}27$ s² (sesgada); $S_c^2=0{,}30$ s² (insesgada).
- **d) IC 99 % de $\sigma^2$:** $\nu=9$: $\chi^2_{0{,}995}=23{,}6$ y $\chi^2_{0{,}005}=1{,}73$; $nS_x^2=2{,}70$.
  $$LI=\frac{2{,}70}{23{,}6}=0{,}114\qquad LS=\frac{2{,}70}{1{,}73}=1{,}561\qquad IC_{99\%}(\sigma^2)=[0{,}114\ ;\ 1{,}561]\ \text{s}^2$$

> [!success] Respuesta
> a) $\hat\mu=2{,}80$ s ($Me=2{,}7$; $Mo=2{,}3$ viciadas) · b) $[2{,}237;\,3{,}363]$ s, error $0{,}563$ s · c) $0{,}27$ y $0{,}30$ s² · d) $[0{,}114;\,1{,}561]$ s².

---

## Ejercicio 4 — Problema 6 (TP2): Despliegues y desempeño (throughput) 🔧⚠️

**Datos (TP2 Caso II, prob. 6):** clases 30-35 … 55-60 (marcas 32,5 … 57,5), $c=5$.

| Clase | 30-35 | 35-40 | 40-45 | 45-50 | 50-55 | 55-60 | $\sum f$ |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| $f$ antes | 3 | 5 | 8 | 14 | 12 | 5 | **47** |
| $f$ después | 1 | 3 | 6 | 10 | 14 | 9 | **43** |

> [!warning] ⚠️ Inconsistencia de la guía
> El enunciado dice "50 mediciones" antes y después, pero las frecuencias suman **47** y **43**. **Uso $n=\sum f$** (los datos que figuran). Con $n=50$ el error del IC sería $2{,}47$ (antes) y $2{,}33$ (después): casi igual; no cambia ninguna conclusión. Ambas muestras son **grandes** ($n>30$ → $z$).

**Estadísticos** (fórmulas de TP2 p.5, $\bar x=\sum x_if_i/n$; $S_x^2=\sum x_i^2f_i/n-\bar x^2$):

| | $n$ | $\bar x$ | $Me$ | $Mo$ | $S_x^2$ | $S_x$ | $S_c^2$ |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Antes | 47 | 46,9681 | 47,6786 | 48,75 | 45,9937 | 6,7819 | 46,9935 |
| Después | 43 | 49,4767 | 50,5357 | 52,2222 | 40,8599 | 6,3922 | 41,8328 |

**Resolución** (para cada muestra)

- **a) Puntual de $\mu$:** no sesgada $\bar x$ (46,97 antes; 49,48 después); sesgadas: $Me$ y $Mo$ de la tabla. **Fundamento:** $E(\bar x)=\mu$; $Me$, $Mo$ son sesgadas (U8 p.4).
- **b) IC 99 % de $\mu$** ($z_1=2{,}58$):
  - Antes: $e=2{,}58\cdot\dfrac{6{,}7819}{\sqrt{47}}=2{,}552$ → $IC=[44{,}42\ ;\ 49{,}52]$
  - Después: $e=2{,}58\cdot\dfrac{6{,}3922}{\sqrt{43}}=2{,}515$ → $IC=[46{,}96\ ;\ 51{,}99]$

  **Error en la estimación** = $z_1S_x/\sqrt n$: **2,55** (antes) y **2,51** (después) transacciones/s.
- **c) Varianza puntual:** antes $S_x^2=45{,}99$ (sesgada), $S_c^2=46{,}99$ (insesgada); después $S_x^2=40{,}86$, $S_c^2=41{,}83$.
- **d) IC 99 % de $\sigma^2$ (muestra grande):** primero $\sigma$: $S_x\pm z_1\dfrac{S_x}{\sqrt{2n}}$, luego se eleva al cuadrado.
  - Antes: $\dfrac{6{,}7819}{\sqrt{94}}=0{,}6995$; $\sigma\in[6{,}7819\mp1{,}8047]=[4{,}977\ ;\ 8{,}587]$ → $\sigma^2\in[24{,}77\ ;\ 73{,}73]$
  - Después: $\dfrac{6{,}3922}{\sqrt{86}}=0{,}6893$; $\sigma\in[4{,}614\ ;\ 8{,}171]$ → $\sigma^2\in[21{,}29\ ;\ 66{,}76]$
- **e) Tamaño de muestra** (NC 90 %, $z=1{,}645$; $d=8\,\%\,\bar x$):
  - Antes: $d=0{,}08\cdot46{,}9681=3{,}757$ → $n=\dfrac{1{,}645^2\cdot45{,}9937}{3{,}757^2}=8{,}82\to\mathbf{9}$
  - Después: $d=0{,}08\cdot49{,}4767=3{,}958$ → $n=\dfrac{1{,}645^2\cdot40{,}8599}{3{,}958^2}=7{,}06\to\mathbf{8}$

  Con las muestras tomadas (47 y 43) **sobra** muestra.
- **f) Conclusión:** la media puntual pasó de 46,97 a 49,48 y la dispersión bajó ($S_x$ de 6,78 a 6,39), en el sentido esperado; **pero los IC 99 % de $\mu$ se solapan** ($[44{,}42;\,49{,}52]$ y $[46{,}96;\,51{,}99]$) y los de $\sigma^2$ también, así que con esta estimación no se puede asegurar la mejora. La decisión formal está en la prueba de hipótesis ([[TP8 - Teoría de la decisión estadística (Guía 2025)|TP8]], ej. 4).

> [!success] Respuesta
> a) 46,97 → 49,48 (sesgadas: $Me$ 47,68/50,54; $Mo$ 48,75/52,22) · b) $[44{,}42;49{,}52]$ y $[46{,}96;51{,}99]$ (errores 2,55 y 2,51) · c) $S_x^2$ 45,99/40,86; $S_c^2$ 46,99/41,83 · d) $[24{,}77;73{,}73]$ y $[21{,}29;66{,}76]$ · e) $n=9$ y $n=8$ · f) mejora puntual, no concluyente por los IC.

---

## Ejercicio 5 — Problema 7 (TP2): ¿Optimización excesiva, demasiados errores? 🔧

**Datos:** los **histogramas** de TP2 p.9 (se leen las alturas; clases de amplitud 30, marcas 65, 95, …, 215).

| Clase | 50-80 | 80-110 | 110-140 | 140-170 | 170-200 | 200-230 | $\sum f$ |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| A (habitual) | 6 | 12 | 24 | 9 | 6 | 3 | **60** |
| B (ajustada) | 0 | 2 | 20 | 26 | 8 | 4 | **60** |

> [!warning] ⚠️ Lectura de la figura
> Las alturas se leyeron del gráfico: en B no hay barra en 50-80 y la primera barra (altura 2) arranca en 80. Es la lectura más directa; si la cátedra usa otra, cambian los números.

$n=60>30$ → muestra grande ($z$).

| | $\bar x$ | $Me$ | $Mo$ | $S_x^2$ | $S_x$ | $S_c^2$ |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| A | 128 | 125 | 123,33 | 1431 | 37,8286 | 1455,25 |
| B | 151 | 149,23 | 147,5 | 764 | 27,6405 | 776,95 |

**Resolución**

- **a)** No sesgada: $\hat\mu_A=128$; $\hat\mu_B=151$ transacc./h. Sesgadas: $Me$ y $Mo$ de la tabla.
- **b) IC 99 % de $\mu$** ($z_1=2{,}58$):
  - A: $e=2{,}58\cdot\dfrac{37{,}8286}{\sqrt{60}}=12{,}60$ → $[115{,}40\ ;\ 140{,}60]$
  - B: $e=2{,}58\cdot\dfrac{27{,}6405}{\sqrt{60}}=9{,}21$ → $[141{,}79\ ;\ 160{,}21]$

  **Error:** 12,60 (A) y 9,21 (B).
- **c)** A: $S_x^2=1431$, $S_c^2=1455{,}25$ · B: $S_x^2=764$, $S_c^2=776{,}95$.
- **d) IC 99 % de $\sigma^2$:**
  - A: $\dfrac{37{,}8286}{\sqrt{120}}=3{,}4533$; $\sigma\in[28{,}92\ ;\ 46{,}74]$ → $\sigma^2\in[836{,}3\ ;\ 2184{,}4]$
  - B: $\dfrac{27{,}6405}{\sqrt{120}}=2{,}5232$; $\sigma\in[21{,}13\ ;\ 34{,}15]$ → $\sigma^2\in[446{,}5\ ;\ 1166{,}3]$
- **e) Tamaño de muestra** (NC 90 %, $d=8\,\%\,\bar x$): A: $d=10{,}24$ → $n=\dfrac{1{,}645^2\cdot1431}{10{,}24^2}=36{,}93\to\mathbf{37}$; B: $d=12{,}08$ → $n=\dfrac{1{,}645^2\cdot764}{12{,}08^2}=14{,}17\to\mathbf{15}$.
- **f) Conclusión:** B tiene media mayor y **menor dispersión**; ambos IC de $\mu$ quedan sobre la especificación ($\ge110$), pero el de B está más alejado ($LI=141{,}79$ vs $115{,}40$). El IC de $\sigma^2$ de B queda en gran parte por debajo del de A (se solapan: $[446{,}5;1166{,}3]$ y $[836{,}3;2184{,}4]$). Para decidir formalmente: [[TP8 - Teoría de la decisión estadística (Guía 2025)|TP8]], ej. 5.

> [!success] Respuesta
> a) 128 y 151 · b) $[115{,}40;140{,}60]$ y $[141{,}79;160{,}21]$ · c) $S_x^2$ 1431 / 764 · d) $[836{,}3;2184{,}4]$ y $[446{,}5;1166{,}3]$ · e) $n=37$ y $n=15$.

---

## Ejercicio 6 — Problema 8 (TP2): Tiempo de inactividad de aplicaciones 🔧⚠️

**Datos (TP2 p.9):** clases 15-17 (4), 17-19 (6), 19-21 (16), 21-23 (3), 23-26 (1); marcas 16; 18; 20; 22; 24,5; $n=30$.

**Estadísticos:** $\bar x=19{,}4167$ h; $Me=19{,}625$; $Mo=19{,}87$; $S_x^2=3{,}6681$ ($S_x=1{,}9152$); $S_c^2=\frac{30}{29}\cdot3{,}6681=3{,}7945$.

> [!warning] ⚠️ ¿$n=30$ es grande o pequeña?
> **El material de la cátedra no es uniforme para $n=30$:** Garber (U8 p.6/10), U9 p.20 y la tabla de TP8 p.42 ponen $n\le30$ **pequeña**; U8 p.4/p.6 dice "$n\ge30$ grande" (aunque su Problema A con $n=30$ lo resuelve como pequeño). **Resuelvo como pequeña ($t$, $\chi^2$)** y muestro entre paréntesis el resultado como grande ($z$). Consultar al docente.

**Resolución**

- **a)** No sesgada $\hat\mu=19{,}42$ h; sesgadas $Me=19{,}63$, $Mo=19{,}87$.
- **b) IC 99 % de $\mu$:** $t$, $\nu=29$, NC 0,99 → $t_1=2{,}76$ (tabla Nº 2).
  $$e=2{,}76\cdot\frac{1{,}9152}{\sqrt{29}}=0{,}982\qquad IC=[18{,}44\ ;\ 20{,}40]\ \text{h}$$
  (como grande: $e=2{,}58\cdot1{,}9152/\sqrt{30}=0{,}902$ → $[18{,}51;\,20{,}32]$)
- **c)** $S_x^2=3{,}67$ h² (sesgada) · $S_c^2=3{,}79$ h² (insesgada).
- **d) IC 99 % de $\sigma^2$:** $\nu=29$: $\chi^2_{0{,}995}=52{,}3$; $\chi^2_{0{,}005}=13{,}1$; $nS_x^2=110{,}04$.
  $$LI=\frac{110{,}04}{52{,}3}=2{,}10\qquad LS=\frac{110{,}04}{13{,}1}=8{,}40\qquad IC=[2{,}10\ ;\ 8{,}40]\ \text{h}^2$$
  (como grande: $\sigma\in[1{,}277;\,2{,}553]$ → $\sigma^2\in[1{,}63;\,6{,}52]$)
- **e) Tamaño de muestra** (NC 90 %, $d=8\,\%\cdot19{,}4167=1{,}553$): $n=\dfrac{1{,}645^2\cdot3{,}6681}{1{,}553^2}=4{,}11\to\mathbf{5}$.
- **f) Conclusión:** el IC de $\mu$ $[18{,}44;\,20{,}40]$ queda **completamente dentro** del rango adecuado (16 a 21,5 h): el tiempo medio de inactividad cumple la especificación (criterio de U8 p.26: IC entero dentro → conforme). La muestra ($n=30$) sobra para esa precisión.

> [!success] Respuesta
> a) 19,42 h (viciadas: 19,63 y 19,87) · b) $[18{,}44;20{,}40]$ h, error 0,98 · c) 3,67 y 3,79 h² · d) $[2{,}10;8{,}40]$ h² · e) $n=5$ · f) cumple 16-21,5 h.

---

## Ejercicio 7 — Concentración de zinc ✔️

**Datos:** $n=36$, $\bar x=2{,}6$ g/mL, $S_x=0{,}3$. $n>30$ → $z$; $\sigma$ desconocido → $S_x$.

$$\frac{S_x}{\sqrt n}=\frac{0{,}3}{6}=0{,}05$$
- **95 %** ($z_1=1{,}96$): $2{,}6\pm1{,}96\cdot0{,}05=2{,}6\pm0{,}098$ → $[2{,}502\ ;\ 2{,}698]$
- **99 %** ($z_1=2{,}58$): $2{,}6\pm2{,}58\cdot0{,}05=2{,}6\pm0{,}129$ → $[2{,}471\ ;\ 2{,}729]$

> [!success] Respuesta
> $IC_{95\%}=[2{,}502;\,2{,}698]$ y $IC_{99\%}=[2{,}471;\,2{,}729]$ g/mL. Mayor NC ⇒ mayor amplitud ⇒ menor precisión (U8 p.7).

---

## Ejercicio 8 — Desgaste de cuchillas de descarnado ✔️

**Datos:** $n=17$ (pequeña), $\bar x=3{,}42$ g, $S_x=0{,}68$ g, NC 99 %. $\nu=16$ → $t_1=2{,}92$ (tabla Nº 2).

$$e=2{,}92\cdot\frac{0{,}68}{\sqrt{17-1}}=2{,}92\cdot0{,}17=0{,}496\qquad IC_{99\%}=3{,}42\pm0{,}496=[2{,}92\ ;\ 3{,}92]\ \text{g}$$

> [!success] Respuesta
> Con 99 % de confianza la pérdida media de peso está entre **2,92 g y 3,92 g** (error 0,50 g).

> [!note] Si "0,68" fuera $S_c$
> Se tomó como $S_x$ (convención de la cátedra). Si fuera $S_c$, el divisor sería $\sqrt n$ (U8 p.11, forma equivalente) y el IC sería $3{,}42\pm2{,}92\cdot0{,}68/\sqrt{17}=[2{,}94;\,3{,}90]$.

---

## Ejercicio 9 — Semillas de girasol (1 kg) ✔️⚠️

**Datos:** $n=41$ (grande), $S_x=1{,}6$ g.

- **a) IC 95 % de $\sigma$** (muestra grande, U8 p.9): $z_1=1{,}96$.
  $$\frac{S_x}{\sqrt{2n}}=\frac{1{,}6}{\sqrt{82}}=0{,}1767\qquad \sigma\in1{,}6\pm1{,}96\cdot0{,}1767=[1{,}254\ ;\ 1{,}946]\ \text{g}$$
- **b)** La especificación "no varíe más que el 0,2 % de su peso" se lee como $\sigma\le0{,}2\,\%\cdot1000\ \text{g}=2$ g. El límite superior del IC (1,946) es **menor que 2 g**: el IC queda entero dentro de la especificación ⇒ el lote **cumple** con 95 % de confianza (criterio U8 p.26).

> [!success] Respuesta
> a) $\sigma\in[1{,}254;\ 1{,}946]$ g (95 %). b) $LS=1{,}946<2$ g: el lote cumple la especificación de variabilidad.

> [!warning] ⚠️ Interpretación
> La cátedra no define cómo traducir "no varíe más que 0,2 %" a un parámetro; se tomó $\sigma\le2$ g (desvío en gramos, igual que $S_x$). Confirmar con el docente.

---

## Ejercicio 10 — Datos de los problemas complementarios de la guía 2 🔧⚠️

> [!warning] ⚠️ Consigna ambigua
> La guía no dice **cuál** de los problemas complementarios de TP2 (9 a 24) usar. Se resuelven **todos los que traen datos completos** (9, 10, 11, 12, 13, 14, 15, 16, 21, 22, 23 A y B). Los 17-20 y 24 solo dan $\bar x$ y $S$ (sin $n$) o una figura: **no se pueden estimar**. En el 14 el intervalo "30 - 25" se tomó como 30-35 (errata evidente).

**Método (igual en todos):**
- a) $\hat\mu=\bar x$ · b) viciadas: $Me$ y $Mo$ · c) $S_x^2$ · d) $S_c^2=\frac{n}{n-1}S_x^2$.
- e) IC 99 % de $\mu$: $n\le30$ → $\bar x\pm t_1\frac{S_x}{\sqrt{n-1}}$ (tabla Nº 2, $\nu=n-1$, NC 0,99); $n>30$ → $\bar x\pm2{,}58\frac{S_x}{\sqrt n}$.
- f) IC 95 % de $\sigma^2$: $n\le30$ → $nS_x^2/\chi^2$ (tabla Nº 3); $n>30$ → $(S_x\pm1{,}96\,S_x/\sqrt{2n})^2$.
- g) $n=\dfrac{1{,}645^2S_x^2}{d^2}$, $d=5\,\%\,\bar x$, redondeo hacia arriba.

**Resultados a) a d)** (datos de TP2: prob. 9 = 23 cajas; 10 = salarios; 11 = horas extras; 12, 14, 15, 16 = tablas agrupadas (fórmulas TP2 p.5); 13 = 37 fallas; 21 = 50 servidores; 22 = 28 días; 23 = métodos A y B):

| Prob. | $n$ | a) $\bar x$ | b) $Me$ / $Mo$ | c) $S_x^2$ | d) $S_c^2$ |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 9 | 23 | 3,2174 | 3 / 3 | 4,7788 | 4,9960 |
| 10 | 10 | 800,5 | 800 / sin moda | 3502,25 | 3891,39 |
| 11 | 15 | 6,9333 | 7 / 7 | 2,8622 | 3,0667 |
| 12 | 65 | 79,7692 | 79,06 / 77,5 | 243,41 | 247,21 |
| 13 | 37 | 3,7027 | 5 / 5 | 7,0738 | 7,2703 |
| 14 | 100 | 20,5 | 20,28 / 19,82 | 25,0000 | 25,2525 |
| 15 | 100 | 18,25 | 18,21 / 18,08 | 23,6875 | 23,9268 |
| 16 | 36 | 16,1306 | 16,10 / 15,85 | 0,1636 | 0,1683 |
| 21 | 50 | 12,26 | 12,5 / 13,5 | 1,9852 | 2,0257 |
| 22 | 28 | 89,3929 | 82 / 82 | 336,60 | 349,06 |
| 23 A | 10 | 32,6 | 31 / sin moda | 58,44 | 64,93 |
| 23 B | 10 | 31,5 | 28,5 / 24 | 67,65 | 75,17 |

**Resultados e) a g):**

| Prob. | Tabla usada | e) $IC_{99\%}(\mu)$ | f) $IC_{95\%}(\sigma^2)$ | g) $d$ y $n$ |
|:-:|---|---|---|---|
| 9 | $t_1=2{,}82$; $\chi^2$ 36,8 y 11,0 | [1,903 ; 4,532] | [2,987 ; 9,992] | $d=0{,}161$ → 499,7 → **500** |
| 10 | $t_1=3{,}25$; $\chi^2$ 19,0 y 2,70 | [736,4 ; 864,6] | [1843 ; 12 971] | $d=40{,}03$ → 5,92 → **6** |
| 11 | $t_1=2{,}98$; $\chi^2$ 26,1 y 5,63 | [5,586 ; 8,281] | [1,645 ; 7,626] | $d=0{,}347$ → 64,45 → **65** |
| 12 | $z$ | [74,78 ; 84,76] | [166,9 ; 334,3] | $d=3{,}989$ → 41,41 → **42** |
| 13 | $z$ | [2,575 ; 4,831] | [4,218 ; 10,665] | $d=0{,}185$ → 558,5 → **559** |
| 14 | $z$ | [19,21 ; 21,79] | [18,55 ; 32,41] | $d=1{,}025$ → 64,39 → **65** |
| 15 | $z$ | [16,99 ; 19,51] | [17,58 ; 30,71] | $d=0{,}9125$ → 76,98 → **77** |
| 16 | $z$ | [15,957 ; 16,305] | [0,0967 ; 0,2479] | $d=0{,}807$ → 0,68 → **1** |
| 21 | $z$ | [11,746 ; 12,774] | [1,283 ; 2,840] | $d=0{,}613$ → 14,30 → **15** |
| 22 | $t_1=2{,}77$; $\chi^2$ 43,2 y 14,6 | [79,61 ; 99,17] | [218,2 ; 645,5] | $d=4{,}470$ → 45,59 → **46** |
| 23 A | $t_1=3{,}25$; $\chi^2$ 19,0 y 2,70 | [24,32 ; 40,88] | [30,76 ; 216,4] | $d=1{,}63$ → 59,52 → **60** |
| 23 B | $t_1=3{,}25$; $\chi^2$ 19,0 y 2,70 | [22,59 ; 40,41] | [35,61 ; 250,6] | $d=1{,}575$ → 73,80 → **74** |

**Ejemplo desarrollado — Problema 9 (válvulas defectuosas, $n=23$)**

Datos ordenados: 0 0 1 1 1 2 2 2 2 3 3 3 3 3 3 4 4 4 5 6 6 7 9; $\sum x=74$, $\sum x^2=348$.
- a) $\bar x=74/23=3{,}2174$ · b) $Me=3$ (valor 12°), $Mo=3$ (6 veces) — viciadas.
- c) $S_x^2=\dfrac{348}{23}-3{,}2174^2=15{,}1304-10{,}3516=4{,}7788$ · d) $S_c^2=\dfrac{23}{22}\cdot4{,}7788=4{,}9960$.
- e) $n=23\le30$ → $t$, $\nu=22$, NC 0,99 → $t_1=2{,}82$: $e=2{,}82\cdot\dfrac{2{,}1861}{\sqrt{22}}=1{,}314$ → $[1{,}903\ ;\ 4{,}532]$.
- f) $\nu=22$: $\chi^2_{0{,}975}=36{,}8$; $\chi^2_{0{,}025}=11{,}0$; $nS_x^2=109{,}91$ → $\left[\dfrac{109{,}91}{36{,}8};\dfrac{109{,}91}{11{,}0}\right]=[2{,}987\ ;\ 9{,}992]$.
- g) $d=0{,}05\cdot3{,}2174=0{,}1609$; $n=\dfrac{1{,}645^2\cdot4{,}7788}{0{,}1609^2}=499{,}7\to500$.

> [!warning] ⚠️ Observaciones
> - Prob. 16: la variabilidad es tan chica respecto de la media que la fórmula da $n<1$ ⇒ $n=1$ (resultado matemático, sin sentido práctico).
> - Usé $S_x^2$ en la fórmula de $n$ (U8 p.15). Con $S_c^2$ los $n$ de muestras chicas suben (p. ej. prob. 9: 523; prob. 23 B: 82).
> - Los IC de $\mu$ y $\sigma^2$ en **muestras con distribución muy asimétrica** (prob. 9, 13, 22) suponen normalidad (U8 p.11): la cátedra no dice qué hacer si no se cumple.

> [!success] Respuesta
> Ver tablas: puntuales a)–d) y por intervalos e)–f), $n$ en g) para cada problema complementario con datos completos.

---

## Ejercicio 11 — Monedas de 25 centavos (nuevo equipo) ✔️

**Datos:** equipo anterior $\sigma=0{,}062$ g; muestra nueva $n=24$, $S_x=0{,}049$ g. $n\le30$ → $\chi^2$, $\nu=23$, NC 95 %.

- $nS_x^2=24\cdot0{,}049^2=24\cdot0{,}002401=0{,}057624$
- $\chi^2_{0{,}975}=38{,}1$ y $\chi^2_{0{,}025}=11{,}7$ (tabla Nº 3)
  $$\sigma^2\in\left[\frac{0{,}057624}{38{,}1}\ ;\ \frac{0{,}057624}{11{,}7}\right]=[0{,}001512\ ;\ 0{,}004925]\ \text{g}^2$$
- Raíz de los límites (U8 p.13): $\sigma\in[0{,}0389\ ;\ 0{,}0702]$ g.

**Comparación:** el desvío del equipo viejo (0,062 g) **está dentro** del intervalo $[0{,}0389;\,0{,}0702]$. Con 95 % de confianza **no se puede afirmar** que el nuevo equipo tenga menor desvío: el resultado es **indeterminado** (U8 p.26). Se necesitaría más muestra (o una prueba de hipótesis: [[TP8 - Teoría de la decisión estadística (Guía 2025)|TP8]] ej. 11).

> [!success] Respuesta
> $IC_{95\%}(\sigma)=[0{,}0389;\ 0{,}0702]$ g; incluye 0,062 g ⇒ no hay evidencia suficiente de que el nuevo equipo reduzca la variación.

---

## ✅ Tabla de respuestas

| Ej. | Resultado |
|:-:|---|
| 1 | $\hat\mu=6{,}35$; viciadas $Me=6{,}36$, $Mo=6{,}37$; $S_x^2=0{,}00044$; $S_c^2=0{,}00055$ |
| 2 | $\hat\mu=34{,}42$; $IC_{95}=[31{,}09;37{,}74]$ (error 3,32); $S_x^2=25{,}08$; $S_c^2=27{,}36$; $IC_{95}(\sigma^2)=[13{,}74;78{,}77]$ |
| 3 | $\hat\mu=2{,}80$; $IC_{99}=[2{,}237;3{,}363]$ (error 0,563); $S_x^2=0{,}27$; $S_c^2=0{,}30$; $IC_{99}(\sigma^2)=[0{,}114;1{,}561]$ |
| 4 ⚠️ | antes/después ($n=47/43$): $\bar x$ 46,97/49,48; $IC_{99}$ $[44{,}42;49{,}52]$/$[46{,}96;51{,}99]$; $n=9/8$ |
| 5 🔧 | A/B: $\bar x$ 128/151; $IC_{99}$ $[115{,}40;140{,}60]$/$[141{,}79;160{,}21]$; $n=37/15$ |
| 6 ⚠️ | $\bar x=19{,}42$; $IC_{99}=[18{,}44;20{,}40]$; $IC_{99}(\sigma^2)=[2{,}10;8{,}40]$; $n=5$ |
| 7 | $[2{,}502;2{,}698]$ (95 %) y $[2{,}471;2{,}729]$ (99 %) |
| 8 | $[2{,}92;\ 3{,}92]$ g (99 %) |
| 9 | $\sigma\in[1{,}254;1{,}946]$ g; $LS<2$ g ⇒ cumple |
| 10 ⚠️ | tablas de resultados por problema |
| 11 | $\sigma\in[0{,}0389;0{,}0702]$ g, incluye 0,062 |

## 🔗 Relacionado

- Unidad: [[Unidad 8 - Estimación de parámetros/index|Unidad 8]] · Súper Resumen: [[PYE U8 - Estimación de parámetros (Súper Resumen)]] · checklist: [[Preguntas PYE U8]]
- Datos de origen: TP2 (Caso I y II, complementarios) en la Guía 2025.
- Siguiente TP: [[TP8 - Teoría de la decisión estadística (Guía 2025)|TP8 — Teoría de la decisión]]
- [[Formulario PYE]] · [[Guías de ejercicios PYE]] · [[Modelos de examen PYE]]
