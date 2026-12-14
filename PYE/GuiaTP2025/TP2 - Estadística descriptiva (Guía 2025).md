---
title: TP2 — Estadística descriptiva (Guía 2025)
description: Resolución del TP2 de la Guía de TP ISI 2025 de PYE (casos I y II, problemas complementarios 9 a 24 y problema integrador de las unidades 1 y 2). Tablas de frecuencias, medidas de posición, dispersión, asimetría de Pearson y diagramas de cajas.
tags: [pye, guia-tp-2025, pye-u2, pye-u1]
aliases: [TP2 2025, Guía 2025 TP2, Resolución TP2 PYE 2025]
---

# 📝 TP2 — Estadística descriptiva (Guía 2025)

*(Guía TP ISI 2025, págs. 4-16 y problema integrador U1-U2 de la pág. 21 · teoría: [[U2 Descriptiva.pdf|U2]] y [[Unidad 2.pdf|apunte del campus 2025, Unidad 2]] · apuntes: [[Unidad 2 - Estadística descriptiva/index|Unidad 2]])*

> [!info] Cómo está resuelto
> - **Fuentes de la cátedra:** presentación **U2** (tablas p.6-10; posición p.11-18; dispersión p.19-22; asimetría p.22-24; cajas p.24-26; Excel p.26-28), apunte del campus 2025 (Unidad 2), recuadro de fórmulas de la propia guía (págs. 4-5) y `Para resolver ejercicios` (TP.1 a TP.3). Para el integrador, además U1 (variables) y U3 (definiciones de probabilidad).
> - **Convenciones aplicadas** (todas de la cátedra): intervalos $[L_i-L_s)$; $c=R/N_i$ **redondeado hacia arriba**; **Sturges** $N_i=1+3{,}3\log n$ (también redondeado hacia arriba; la presentación aclara que "usaremos generalmente la de Sturges", U2 p.8); marca de clase $x_i=\frac{L_i+L_s}{2}$; en variable **continua** $VL_i=L_i$ (en discreta $VL_i=\frac{LS_{i-1}+LI_i}{2}$); **varianza con divisor $n$**: $S^2=\frac{\sum x_i^2 f_i}{n}-\bar{x}^2$; asimetría **por defecto** $A_s=\frac{3(\bar{x}-Me)}{S}$ (U2 p.24); criterio: $\lvert A_s\rvert\le 0{,}2$ la media sigue siendo representativa, $\lvert A_s\rvert>0{,}2$ pasan a serlo la mediana o la moda; $C_v\le 20\,\%$ = variabilidad relativa adecuada (U2 p.21).
> - **Redondeo:** medias, desvíos y cuartiles con 2 decimales (más si hace falta); todo verificado con Python.
> - **Gráficos:** se describen (ejes, marcas, forma) y los diagramas de cajas se dibujan en texto; en Excel se hacen con *Insertar → gráficos* (histograma/barras) y el diagrama de cajas (U2 p.25-26).
> - Leyenda: ✔️ resuelto · 🔧 se explica el método (falta dato/figura) · ⚠️ a confirmar con la cátedra.

> [!warning] ⚠️ Tres criterios que la cátedra no fija del todo (se usan en varios ejercicios)
> 1. **Cuartiles de datos sin agrupar.** U2 p.15 presenta tres métodos (**mitades**, **$(n+1)$** y **$(n+1)$ con interpolación**) y no elige uno. Aquí se usa el **método de las mitades** (el que U2 califica de "simple y muy usado"; con $n$ impar se excluye la mediana de las mitades, porque la presentación solo muestra un ejemplo con $n$ par) y, donde difieren, se indica el resultado de los otros métodos. Con datos en tabla de frecuencias, U2 p.14 usa "$n/4$ → primer $F_i$ que lo contiene". Para **datos agrupados** rige la fórmula de la mediana aplicada a $n/4$ y $3n/4$ (U2 p.18).
> 2. **"Cumple la especificación $\bar{x}\pm S$ = $a\pm b$".** El material no define cuándo se cumple. Se muestran los dos criterios razonables: **(1)** $\bar{x}$ cercana al valor $a$ y $S\le b$; **(2)** el intervalo $[\bar{x}-S;\ \bar{x}+S]$ contenido en $[a-b;\ a+b]$.
> 3. **Errores de la guía** (se resuelven con los datos tal como están y se señalan en cada ejercicio): fórmula de $A_s$ con "$/n$" en vez de "$/S$" (pág. 4); ej. 6 con $n=47$ y $43$ en vez de $50$; ej. 14 con el intervalo "30-25"; ej. 17 con "$\bar{X}_A$" repetido; ej. 4 con porcentajes mayores que 100; ej. 3 ítem c) y ej. 22 con texto sobrante de otros problemas.

## Resumen de fórmulas de la cátedra

| Medida | Datos sin agrupar | Datos agrupados (fuente) |
| --- | --- | --- |
| Media | $\bar{x}=\dfrac{\sum x_i}{n}$ | $\bar{x}=\dfrac{\sum x_i f_i}{n}$ (U2 p.13, 16) |
| Mediana | valor central; con $n$ par, semisuma de los dos centrales | $Me=VL_i+c\,\dfrac{n/2-F_a}{f_m}$ (U2 p.17) |
| Moda | valor de mayor $f_i$ (amodal si no hay repetidos) | $Mo=VL_i+c\,\dfrac{\Delta_1}{\Delta_1+\Delta_2}$, $\Delta_1=f_{max}-f_{ant}$, $\Delta_2=f_{max}-f_{post}$ (U2 p.17) |
| Cuartiles | ver ⚠️ 1 | $Q_k=VL_i+c\,\dfrac{kn/4-F_a}{f_{Q_k}}$ (U2 p.18) |
| Rango, $R_i$ | $R=x_{max}-x_{min}$ ; $R_i=Q_3-Q_1$ | — |
| Varianza | $S^2=\dfrac{\sum (x_i-\bar{x})^2}{n}$ | $S^2=\dfrac{\sum x_i^2 f_i}{n}-\bar{x}^2$ (U2 p.19, 22) |
| Desvío, $C_v$ | $S=\sqrt{S^2}$ ; $C_v=\dfrac{S}{\bar{x}}$ | ídem con marcas de clase (U2 p.21-22) |
| Asimetría de Pearson | $A_s=\dfrac{3(\bar{x}-Me)}{S}$ (por defecto) ó $A_s=\dfrac{\bar{x}-Mo}{S}$ | ídem (U2 p.22-24) |
| Caja y bigotes | bigotes hasta $Q_1-1{,}5R_i$ y $Q_3+1{,}5R_i$; fuera de ellos, atípicos | con $x_{min}$ y $x_{max}$ de los intervalos (U2 p.24-25) |
| Propiedades | $d_i=c\,x_i\Rightarrow\bar{d}=c\bar{x},\ S_d=\lvert c\rvert S_x$ ; $d_i=x_i\pm A\Rightarrow\bar{d}=\bar{x}\pm A,\ S_d=S_x$ | U2 p.14, 20 |

Notas Wiki: [[Distribución de frecuencias]] · [[Frecuencias acumuladas]] · [[Media, mediana y moda]] · [[Cuartiles, deciles y percentiles]] · [[Medidas de dispersión]] · [[Coeficiente de variación]] · [[Asimetría]] · [[Diagrama de cajas y bigotes]] · [[Gráficos de datos]] · [[Propiedades de media y varianza]] · [[Variable estandarizada]] · [[Estadística descriptiva con Excel]] · [[Tipos de variables]].

> [!tip] Plan de trabajo (Para resolver ejercicios, TP.1-TP.3)
> Clasificar la variable → ordenar → $R$, $N_i$ (Sturges), $c$ → tabla ($f_i$, $VL$, $F_i$, $x_i$, $h_i$, $H_i$, $x_if_i$, $x_i^2f_i$) → posición → dispersión → asimetría → gráfico → **interpretar**.

---

## Caso introductorio — Registros SCADA (pág. 5-6)

**Datos:** *Clasificación* ($n=40$ pieles; códigos S, B, R, Re) · *Fallas* ($n=30$) · *Zonas con poca sal* ($n=35$).

**Resolución**

**a) Tablas.** *Clasificación* = **cualitativa ordinal** (Superior > Buena > Regular > Rechazada; U1 p.14). *Fallas* y *zonas con poca sal* = **cuantitativas discretas** (conteo), pocos valores distintos → tabla **sin agrupar** (U2 p.6).

| Clasificación | $f_i$ | $h_i$ | $h_i\%$ | $F_i$ | $H_i\%$ |
| --- | :-: | :-: | :-: | :-: | :-: |
| Superior (S) | 14 | 0,350 | 35,0 | 14 | 35,0 |
| Buena (B) | 17 | 0,425 | 42,5 | 31 | 77,5 |
| Regular (R) | 7 | 0,175 | 17,5 | 38 | 95,0 |
| Rechazada (Re) | 2 | 0,050 | 5,0 | 40 | 100,0 |
| **Total** | **40** | **1,000** | **100** | | |

| Fallas $x_i$ | $f_i$ | $h_i$ | $h_i\%$ | $F_i$ | | Zonas c/poca sal $x_i$ | $f_i$ | $h_i$ | $h_i\%$ | $F_i$ |
| :-: | :-: | :-: | :-: | :-: | --- | :-: | :-: | :-: | :-: | :-: |
| 1 | 4 | 0,133 | 13,3 | 4 | | 0 | 5 | 0,143 | 14,3 | 5 |
| 2 | 7 | 0,233 | 23,3 | 11 | | 1 | 11 | 0,314 | 31,4 | 16 |
| 3 | 13 | 0,433 | 43,3 | 24 | | 2 | 12 | 0,343 | 34,3 | 28 |
| 4 | 6 | 0,200 | 20,0 | 30 | | 3 | 7 | 0,200 | 20,0 | 35 |
| **Total** | **30** | **1,000** | **100** | | | **Total** | **35** | **1,000** | **100** | |

(Verificación: $\sum f_i=n$, $\sum h_i=1$, último $F_i=n$; la suma de $h_i$ puede diferir en una milésima por redondeo.)

**b) Gráficos** (U2 p.4-5, 7). *Clasificación*: **gráfico de barras** y **circular** (cualitativa). *Fallas* y *zonas*: **diagrama de barras** (eje horizontal $x_i$, vertical $f_i$) o histograma. En Excel: *Insertar → Columnas agrupadas / Circular*.

```
Clasificación        Fallas por piel       Zonas con poca sal
S  ██████████████ 14   1 ████ 4            0 █████ 5
B  █████████████████ 17 2 ███████ 7        1 ███████████ 11
R  ███████ 7           3 █████████████ 13  2 ████████████ 12
Re ██ 2                4 ██████ 6          3 ███████ 7
```

**c) Interpretación.**
- *Clasificación:* la **moda** es **Buena** (42,5 %); **Superior + Buena = 77,5 %**; solo **5 %** rechazadas. (La mediana no se calcula: se aplica solo a variables cuantitativas, U2 p.12.)
- *Fallas:* $Mo=3$ fallas (43,3 %); $\bar{x}=\frac{81}{30}=2{,}70$; $Me=3$. El 80 % de las pieles tiene **3 o menos** fallas ($F_i=24$) y ninguna tiene 0.
- *Zonas con poca sal:* $Mo=2$ (34,3 %); $\bar{x}=\frac{56}{35}=1{,}60$; $Me=2$. El 45,7 % tiene 0 o 1 zona pobre en sal, y el 20 % tiene 3.

**d) Utilidad.** Resumir y ordenar los datos crudos permite **ver la distribución** (dónde se concentran), calcular proporciones y acumuladas (p. ej. % de pieles aceptables), comparar y **tomar decisiones basadas en evidencia** (U2 p.2, 6).

> [!success] Respuesta
> Clasificación: ordinal, $Mo=$ Buena (42,5 %). Fallas: discreta, $Mo=3$, $\bar{x}=2{,}70$. Zonas con poca sal: discreta, $Mo=2$, $\bar{x}=1{,}60$. Estado: ✔️

---

# Caso I — ¡Optimizando el rendimiento! (págs. 6-7)

## Ejercicio 1 — ¿Está saturado el servicio de aplicaciones?

**Datos:** 12 periodos, solicitudes/seg: 40, 32, 37, 30, 24, 40, 38, 35, 40, 28, 32, 37. Especificación: $15\pm5$ (carga estable).

**Resolución**

**a)** Variable: **cantidad de solicitudes procesadas por segundo** → **cuantitativa discreta** (se cuenta; U1 p.13).

**b)** Especificación: $[10;\ 20]$. Datos ordenados: 24, 28, 30, 32, 32, 35, 37, 37, 38, 40, 40, 40. Con $\bar{x}=\frac{413}{12}=34{,}42$, $Me=\frac{35+37}{2}=36$, $Mo=40$ y $S^2=\frac{300{,}92}{12}=25{,}08$, $S=5{,}01$ ($C_v=14{,}6\,\%$): **ningún** dato (mínimo 24) entra en $[10;20]$ y $\bar{x}-S=29{,}41>20$. **No cumple.**

**c)** Reducir todas las solicitudes un 50 % es $d_i=0{,}5\,x_i$. Por la propiedad de la media (U2 p.14): $\bar{d}=0{,}5\cdot34{,}42=\mathbf{17{,}21}$, que **queda dentro** de $15\pm5$. El desvío también se reduce: $S_d=0{,}5\cdot5{,}01=2{,}50$.

**d)** $A_s=\dfrac{3(34{,}42-36)}{5{,}01}=-0{,}95$ (con la moda: $\frac{34{,}42-40}{5{,}01}=-1{,}11$). Como $\lvert A_s\rvert>0{,}2$ y es **negativa**: **asimetría negativa** ($\bar{x}<Me<Mo$); la media **no es representativa**, lo son $Me=36$ o $Mo=40$ (U2 p.24).

**e) Conclusión técnica.** La carga real (mediana 36; el 100 % de los periodos > 20) es **más del doble** de la nominal (15) y se concentra en valores altos (40 en 3 de 12 periodos), con cola hacia valores menores.

**f)** Sí, hay que **intervenir** el balanceo de carga (todos los periodos están fuera de especificación). Desde lo estadístico: reducir a la mitad la carga llevaría la media a 17,2 (dentro de 15 ± 5) y el desvío a 2,5; monitorear $\bar{x}$, $S$ y $C_v$ tras el cambio. *(Recomendación de aplicación; la cátedra no fija criterios de ingeniería.)*

> [!success] Respuesta
> Discreta · no cumple (0 de 12 en $[10;20]$) · $\bar{d}=17{,}21$ (dentro) · $A_s=-0{,}95$ (negativa; usar $Me=36$) · hay que intervenir. Estado: ✔️

## Ejercicio 2 — ¡No te pases de tiempo de respuesta!

**Datos:** $n=10$: 2,9; 3,1; 2,5; 2,3; 3,6; 2,4; 3,7; 2,2; 3,0; 2,3 s. Especificación $3\pm0{,}5$ ($\bar{x}\pm S$).

**Resolución**

Ordenados: 2,2; 2,3; 2,3; 2,4; 2,5; 2,9; 3,0; 3,1; 3,6; 3,7. $\bar{x}=\frac{28}{10}=2{,}80$ s; $\sum(x_i-\bar{x})^2=2{,}70\Rightarrow S^2=0{,}270$, $S=\mathbf{0{,}52}$ s. $Me=\frac{2{,}5+2{,}9}{2}=2{,}70$; $Mo=2{,}3$.

**a)** $\bar{x}\pm S=2{,}80\pm0{,}52$ frente a $3\pm0{,}5$. Criterio (1): $\bar{x}=2{,}80$ está dentro de $[2{,}5;3{,}5]$ pero $S=0{,}52>0{,}5$. Criterio (2): $[2{,}28;\ 3{,}32]\not\subset[2{,}5;\ 3{,}5]$. **No cumple** (por poco). ⚠️ (criterio no definido por la cátedra, ver arriba)

**b)** $A_s=\dfrac{3(2{,}80-2{,}70)}{0{,}52}=+0{,}58>0{,}2$: asimetría **positiva**; la media **no es representativa** (la mediana 2,70 es mejor). Además la media está **0,2 s por debajo** del centro de la especificación (3,0): no está centrada.

**c)** Absoluta: $S=0{,}52$ s. Relativa: $C_v=\frac{0{,}52}{2{,}80}=18{,}6\,\%\le20\,\%$ → variabilidad relativa **adecuada** (U2 p.21).

**d) Caja:** $Q_1=2{,}3$, $Me=2{,}7$, $Q_3=3{,}1$, $R_i=0{,}8$; límites $2{,}3-1{,}2=1{,}1$ y $3{,}1+1{,}2=4{,}3$ → **sin atípicos**. (Otros métodos: $(n+1)$ da $2{,}3/3{,}1$; con interpolación $2{,}3/3{,}225$.)

```
|-[=========#=========]--------------|      (barras: mín 2,2 · Q1 2,3 · Me 2,7 · Q3 3,1 · máx 3,7)
2.0                                  4.0
```

Las dos mitades de la caja son iguales (0,4 y 0,4) pero el bigote derecho (0,6) es mucho más largo que el izquierdo (0,1): **cola hacia valores altos** (asimetría positiva). **Conclusión:** el proceso responde en torno a 2,7-2,8 s, con algunos tiempos altos (3,6 y 3,7) que explican la asimetría y que $S$ exceda levemente 0,5.

> [!success] Respuesta
> $\bar{x}=2{,}80$ s, $S=0{,}52$ s, $C_v=18{,}6\,\%$; no cumple $3\pm0{,}5$ (por poco); $A_s=+0{,}58$; $Q_1/Me/Q_3=2{,}3/2{,}7/3{,}1$, sin atípicos. Estado: ✔️ (⚠️ criterio de cumplimiento)

## Ejercicio 3 — El algoritmo bajo sospecha

**Datos:** complejidad: 0,6; 1,2; 0,9; 1,0; 0,6; 0,8 ($n=6$). Especificación $1{,}1\pm0{,}2$.

**Resolución**

Ordenados: 0,6; 0,6; 0,8; 0,9; 1,0; 1,2. $\bar{x}=\frac{5{,}1}{6}=0{,}85$; $\sum(x_i-\bar{x})^2=0{,}275$, $S^2=0{,}0458$, $S=0{,}214$; $Me=\frac{0{,}8+0{,}9}{2}=0{,}85$; $Mo=0{,}6$.

**Cumplimiento:** $\bar{x}=0{,}85\notin[0{,}9;1{,}3]$ y $S=0{,}214>0{,}2$; $[0{,}64;1{,}06]\not\subset[0{,}9;1{,}3]$ → **no cumple**. ⚠️

**a)** Los tiempos (s) y la complejidad (unidades arbitrarias) tienen **unidades distintas**: no se pueden comparar con $S$; se elige el **coeficiente de variación** (adimensional, U2 p.21). $C_{v}^{resp}=18{,}6\,\%$ y $C_{v}^{alg}=\frac{0{,}214}{0{,}85}=25{,}2\,\%$: la **complejidad varía relativamente más**.

**b) Caja:** $Q_1=0{,}6$, $Me=0{,}85$, $Q_3=1{,}0$, $R_i=0{,}4$; límites $0{,}0$ y $1{,}6$: sin atípicos. ($(n+1)$: igual; con interpolación $Q_3=1{,}05$.)

```
          [===========#======]---------|    (mín 0,6 = Q1 · Me 0,85 · Q3 1,0 · máx 1,2)
0.4                                  1.4
```

La caja es **ancha** ($R_i=0{,}4$ = 2/3 del rango) y se ubica **por debajo** del centro de la especificación (1,1): 3 de las 6 versiones (50 %) tienen complejidad < 0,9. La forma sugiere versiones **poco homogéneas** y por debajo de lo especificado (interpretación; la cátedra no trae criterio).

**c)** *(El enunciado habla de "máquina" y "ancho de cuchilla": es texto sobrante de otro problema; se responde para la complejidad.)* $A_s=\frac{3(0{,}85-0{,}85)}{0{,}214}=0$ → simétrica según Pearson con la mediana; con la moda $A_s=\frac{0{,}85-0{,}6}{0{,}214}=+1{,}17$ (hay dos valores repetidos en 0,6). En la caja, $Q_1$–$Me=0{,}25$ y $Me$–$Q_3=0{,}15$.

**d) Conclusión.** La versión actual **no cumple** $1{,}1\pm0{,}2$: media baja (0,85), dispersión relativa alta (25 %); conviene revisar las versiones con complejidad 0,6.

> [!success] Respuesta
> $\bar{x}=0{,}85$, $S=0{,}214$, $C_v=25{,}2\,\%$ (> 18,6 % del tiempo de respuesta); no cumple; $A_s=0$. Estado: ✔️ (⚠️ ítem c con texto sobrante)

## Ejercicio 4 — ¡Conexiones inestables, datos erróneos!

**Datos** (% de paquetes perdidos, $n=11$ c/u):
A: 12, 14, 14, 16, 19, 20, 21, 22, 24, 25, 28 · B: 12, 14, 19, 20, 21, 28, 29, 30, 55, 110, 63. Especificación $20\pm5\,\%$.

**Resolución**

**a)** Variable: **porcentaje de paquetes perdidos** → cuantitativa **continua** (U1 p.13). ⚠️ En B hay valores de 110 % y 63 %: un porcentaje de pérdida no puede superar 100; se usan tal cual vienen.

**b)** Estadísticos:

| | $\bar{x}$ | $\sum(x_i-\bar{x})^2$ | $S^2$ | $S$ | $C_v$ | $Me$ | $Mo$ | $R$ |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| A | 19,55 | 260,73 | 23,70 | 4,87 | 24,9 % | 20 | 14 | 16 |
| B | 36,45 | 8 542,73 | 776,61 | 27,87 | 76,5 % | 28 | amodal | 98 |

- **A:** $19{,}55\pm4{,}87$ frente a $20\pm5$: criterio (1) **cumple** ($\bar{x}\approx20$, $S\le5$); criterio (2): $[14{,}68;24{,}41]$ sobresale 0,32 por abajo de 15 → apenas fuera. ⚠️
- **B:** $36{,}45\pm27{,}87$: **no cumple** con ningún criterio.

**c) Cajas** ($n=11$ impar, mitades sin la mediana):

| | mín | $Q_1$ | $Me$ | $Q_3$ | máx | $R_i$ | límites | atípicos |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| A | 12 | 14 | 20 | 24 | 28 | 10 | $-1$ ; $39$ | ninguno |
| B | 12 | 19 | 28 | 55 | 110 | 36 | $-35$ ; $109$ | **110** |

(Con la mediana incluida en las mitades: A $15/20/23$; B $19{,}5/28/42{,}5$; en B el **110 sigue siendo atípico** con cualquier método.)

```
A (escala 10-30)                          B (escala 0-120; * = atípico)
     |----[=============#=========]---------|     |--[==#==========]---|          *
10                                       30       0                                  120
```

**d)** **B** tiene mayor variabilidad: $S=27{,}87$ vs $4{,}87$; $C_v=76{,}5\,\%$ vs $24{,}9\,\%$; $R=98$ vs $16$; $R_i=36$ vs $10$.

**e) Asimetría:** A: $\frac{3(19{,}55-20)}{4{,}87}=-0{,}28$ (ligeramente **negativa**, $\lvert A_s\rvert>0{,}2$; caja con $Q_1$–$Me=6>Me$–$Q_3=4$). B: $\frac{3(36{,}45-28)}{27{,}87}=+0{,}91$ (**positiva** marcada: la media 36,45 supera a la mediana 28; cola larga a la derecha).

**f)** **B** tiene un atípico (110). Efecto: arrastra la media (sin él, $\bar{x}=29{,}1$ y $S=16{,}1$ en vez de $36{,}45$ y $27{,}87$) y **infla la dispersión**: para B conviene resumir con $Me$ y $R_i$.

**g) Conclusión.** La conexión **A** está en torno a la especificación (media 19,6 %, poca dispersión); la **B** pierde muchos más paquetes y de forma muy irregular. Los datos **no respaldan** la sospecha inicial sobre la Base A; conviene revisar la Base B (y la validez del 110 %).

> [!success] Respuesta
> A: $19{,}55\pm4{,}87$ (cumple, con matiz); B: $36{,}45\pm27{,}87$ (no cumple) · $Q_1/Me/Q_3$: A $14/20/24$, B $19/28/55$ · atípico: 110 (B) · mayor variabilidad: B · $A_s$: A $-0{,}28$, B $+0{,}91$. Estado: ✔️ (⚠️ criterio y datos > 100 %)

## Ejercicio 5 — Configuración de caché en el ojo del huracán

**Datos:** 12,4; 12,6; 12,4; 12,9; 13,0; 12,5; 12,8; 12,5; 12,3; 12,2 s ($n=10$). Esperado: $12{,}5\pm0{,}3$.

**Resolución**

Ordenados: 12,2; 12,3; 12,4; 12,4; 12,5; 12,5; 12,6; 12,8; 12,9; 13,0. $\bar{x}=\frac{125{,}6}{10}=12{,}56$; $S^2=\frac{0{,}624}{10}=0{,}0624$; $S=0{,}25$; $C_v=2{,}0\,\%$; $Me=12{,}5$; $Mo=12{,}4$ y $12{,}5$ (bimodal).

**a)** $12{,}56\pm0{,}25$ frente a $12{,}5\pm0{,}3$: criterio (1) **cumple** ($\bar{x}\approx12{,}5$, $S\le0{,}3$); criterio (2): $[12{,}31;12{,}81]$ excede por 0,01 el límite superior 12,8. Pero **2 de las 10 mediciones** (12,9 y 13,0) caen fuera de $[12{,}2;12{,}8]$. En promedio está **bajo control**, con una cola alta que merece vigilancia. ⚠️

**b) Caja:** $Q_1=12{,}4$, $Me=12{,}5$, $Q_3=12{,}8$, $R_i=0{,}4$; límites $11{,}8$ y $13{,}4$: sin atípicos. $A_s=\frac{3(12{,}56-12{,}5)}{0{,}25}=+0{,}72>0{,}2$: **positiva** (caja con $Me$–$Q_3=0{,}3>Q_1$–$Me=0{,}1$).

```
        |-------[===#============]-------|     (mín 12,2 · Q1 12,4 · Me 12,5 · Q3 12,8 · máx 13,0)
12.0                                    13.2
```

Variabilidad **muy baja** ($C_v=2\,\%$) y asimetría hacia tiempos altos: el cacheo es estable y **probablemente no** sea la causa principal de los errores, salvo por los dos valores altos.

> [!success] Respuesta
> $\bar{x}=12{,}56$ s, $S=0{,}25$ s, $C_v=2{,}0\,\%$ · bajo control en promedio (2/10 valores fuera) · $A_s=+0{,}72$ · $Q_1/Me/Q_3=12{,}4/12{,}5/12{,}8$. Estado: ✔️ (⚠️ criterio)

---

# Caso II — Rendimiento del sistema bajo la lupa (págs. 8-9)

## Ejercicio 6 — Despliegues y desempeño (throughput)

**Datos** (clases de 5, continua; $[L_i-L_s)$): antes $f=3,5,8,14,12,5$; después $f=1,3,6,10,14,9$. ⚠️ **El enunciado dice 50 mediciones cada una, pero la tabla suma $n_{antes}=47$ y $n_{despues}=43$.** Se trabaja con la tabla.

**Resolución**

**a) Tablas** ($c=5$; $VL_i=L_i$; $x_i$ = marca):

| $[L_i-L_s)$ | $x_i$ | $f$ antes | $F$ antes | $h\%$ antes | $x_if_i$ | $x_i^2f_i$ | $f$ desp. | $F$ desp. | $h\%$ desp. | $x_if_i$ | $x_i^2f_i$ |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 30-35 | 32,5 | 3 | 3 | 6,4 | 97,5 | 3 168,75 | 1 | 1 | 2,3 | 32,5 | 1 056,25 |
| 35-40 | 37,5 | 5 | 8 | 10,6 | 187,5 | 7 031,25 | 3 | 4 | 7,0 | 112,5 | 4 218,75 |
| 40-45 | 42,5 | 8 | 16 | 17,0 | 340 | 14 450 | 6 | 10 | 14,0 | 255 | 10 837,5 |
| 45-50 | 47,5 | 14 | 30 | 29,8 | 665 | 31 587,5 | 10 | 20 | 23,3 | 475 | 22 562,5 |
| 50-55 | 52,5 | 12 | 42 | 25,5 | 630 | 33 075 | 14 | 34 | 32,6 | 735 | 38 587,5 |
| 55-60 | 57,5 | 5 | 47 | 10,6 | 287,5 | 16 531,25 | 9 | 43 | 20,9 | 517,5 | 29 756,25 |
| **Total** | | **47** | | | **2 207,5** | **105 843,75** | **43** | | | **2 127,5** | **107 018,75** |

**b) Posición.**

| | $\bar{x}$ | $Me$ (intervalo, $F_a$, $f_m$) | $Mo$ ($\Delta_1,\Delta_2$) |
| --- | :-: | --- | --- |
| Antes | $\frac{2207{,}5}{47}=46{,}97$ | $45+5\,\frac{23{,}5-16}{14}=47{,}68$ (45-50; 16; 14) | $45+5\,\frac{6}{6+2}=48{,}75$ |
| Después | $\frac{2127{,}5}{43}=49{,}48$ | $50+5\,\frac{21{,}5-20}{14}=50{,}54$ (50-55; 20; 14) | $50+5\,\frac{4}{4+5}=52{,}22$ |

La **media aumentó** $+2{,}51$ trans/seg (≈ 5,3 %); mediana y moda también suben: **mejora del nivel**.

**c) Variabilidad:** antes $S^2=\frac{105\,843{,}75}{47}-46{,}97^2=45{,}99$, $S=6{,}78$, $C_v=14{,}4\,\%$; después $S^2=\frac{107\,018{,}75}{43}-49{,}48^2=40{,}86$, $S=6{,}39$, $C_v=12{,}9\,\%$. La variabilidad **disminuyó** (absoluta −0,39; relativa −1,5 puntos).

**d) Histogramas** (eje horizontal: $L_i$ 30…55; vertical: $f_i$): antes, barras 3-5-8-**14**-12-5 (máximo en 45-50); después, 1-3-6-10-**14**-9 (máximo en 50-55): el histograma **se desplazó a la derecha** y quedó algo más concentrado.

**e) Asimetría:** antes $A_s=\frac{3(46{,}97-47{,}68)}{6{,}78}=-0{,}31$; después $A_s=\frac{3(49{,}48-50{,}54)}{6{,}39}=-0{,}50$. Ambas **negativas** y $>0{,}2$ en valor absoluto: la media no es representativa (conviene $Me$/$Mo$), y la asimetría **se acentuó** (no mejoró, contra lo esperado en el enunciado).

**f)** Sí **mejoró**: más throughput (media, mediana y moda suben) y menos variabilidad; queda la cola hacia valores bajos (asimetría negativa más marcada). Cuartiles (informativos): antes $Q_1=42{,}34$, $Q_3=52{,}19$; después $45{,}38$ y $54{,}38$.

> [!success] Respuesta
> Media $46{,}97\to49{,}48$ (aumentó) · $S$ $6{,}78\to6{,}39$, $C_v$ $14{,}4\to12{,}9\,\%$ · $A_s$ $-0{,}31\to-0{,}50$ · la nueva configuración mejoró el throughput. Estado: ✔️ (⚠️ $n$ de la tabla $\ne$ 50)

## Ejercicio 7 — ¿Optimización excesiva, demasiados errores?

**Datos:** histogramas A y B (🔧 leídos de la figura de la pág. 9; ambos suman $n=60$, lo que confirma la lectura). Clases de 30, límites 50-80-110-140-170-200-230. Especificación: $\ge110$ transacciones/hora sin errores.

**a) y b) Tablas con marcas:**

| $[L_i-L_s)$ | $x_i$ | $f_A$ | $F_A$ | $f_B$ | $F_B$ | $x_if_A$ | $x_i^2f_A$ | $x_if_B$ | $x_i^2f_B$ |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 50-80 | 65 | 6 | 6 | 0 | 0 | 390 | 25 350 | 0 | 0 |
| 80-110 | 95 | 12 | 18 | 2 | 2 | 1 140 | 108 300 | 190 | 18 050 |
| 110-140 | 125 | 24 | 42 | 20 | 22 | 3 000 | 375 000 | 2 500 | 312 500 |
| 140-170 | 155 | 9 | 51 | 26 | 48 | 1 395 | 216 225 | 4 030 | 624 650 |
| 170-200 | 185 | 6 | 57 | 8 | 56 | 1 110 | 205 350 | 1 480 | 273 800 |
| 200-230 | 215 | 3 | 60 | 4 | 60 | 645 | 138 675 | 860 | 184 900 |
| **Total** | | **60** | | **60** | | **7 680** | **1 068 900** | **9 060** | **1 413 900** |

**c) Medidas aproximadas** (marcas de clase):

| | $\bar{x}$ | $Me$ | $Mo$ | $S^2$ | $S$ | $C_v$ | $A_s$ |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| A | $\frac{7680}{60}=128{,}0$ | $110+30\frac{30-18}{24}=125{,}0$ | $110+30\frac{12}{12+15}=123{,}33$ | $\frac{1068900}{60}-128^2=1431$ | 37,83 | 29,6 % | $\frac{3(128-125)}{37{,}83}=+0{,}24$ |
| B | $\frac{9060}{60}=151{,}0$ | $140+30\frac{30-22}{26}=149{,}23$ | $140+30\frac{6}{6+18}=147{,}5$ | $\frac{1413900}{60}-151^2=764$ | 27,64 | 18,3 % | $\frac{3(151-149{,}23)}{27{,}64}=+0{,}19$ |

Cuartiles: A $Q_1=102{,}5$, $Q_3=150$; B $Q_1=129{,}5$, $Q_3=166{,}54$. **B** tiene mejor nivel (+23 en la media) y **menos dispersión**.

**d) Comparación de gráficos:** A es más **ancho** (50 a 230, con máximo en 110-140 = 24) y tiene 6+12 = 18 lotes (30 %) debajo de 110; B comienza en 80, tiene 2 lotes (3,3 %) debajo de 110, y su máximo está en 140-170 (26): el histograma **se corrió a la derecha y se estrechó**.

**e) Asimetría:** A: $+0{,}24>0{,}2$ → asimetría **positiva**, la media no es representativa (usar $Me$); B: $+0{,}19\le0{,}2$ → la media **sigue siendo representativa** (casi simétrica). **Sí hubo cambio**: la asimetría disminuyó y cruzó el umbral 0,2.

**f) Especificación.** Con "$\ge110$": A cumple en el **70 %** de las horas y B en el **96,7 %**. Con B la especificación actual quedaría **holgada** ($\bar{x}-S=123{,}4>110$), así que podría **ajustarse**. Propuesta en la forma $\bar{x}\pm S$ de la guía: **$151\pm28$ transacciones/hora** (B), manteniendo $\ge110$ como mínimo individual. ⚠️ *(Es una propuesta; la cátedra no fija una única respuesta.)*

> [!success] Respuesta
> A: $\bar{x}=128$, $S=37{,}83$, $A_s=+0{,}24$ · B: $\bar{x}=151$, $S=27{,}64$, $A_s=+0{,}19$ · B más alto, menos disperso y casi simétrico · nueva especificación propuesta $151\pm28$. Estado: ✔️ (🔧 datos leídos del gráfico)

## Ejercicio 8 — Tiempo de inactividad de aplicaciones

**Datos:** clases 15-17 (4), 17-19 (6), 19-21 (16), 21-23 (3), 23-26 (1); $n=30$. Adecuado: 16 a 21,5 h/mes. ⚠️ **El último intervalo tiene amplitud 3** (los demás 2): la cátedra solo usa intervalos de igual amplitud (U2 p.8); se usa la tabla tal cual con marca 24,5.

**a) Tabla** (continua, $VL_i=L_i$):

| $[L_i-L_s)$ | $x_i$ | $f_i$ | $F_i$ | $h_i\%$ | $x_if_i$ | $x_i^2f_i$ |
| --- | :-: | :-: | :-: | :-: | :-: | :-: |
| 15-17 | 16 | 4 | 4 | 13,3 | 64 | 1 024 |
| 17-19 | 18 | 6 | 10 | 20,0 | 108 | 1 944 |
| 19-21 | 20 | 16 | 26 | 53,3 | 320 | 6 400 |
| 21-23 | 22 | 3 | 29 | 10,0 | 66 | 1 452 |
| 23-26 | 24,5 | 1 | 30 | 3,3 | 24,5 | 600,25 |
| **Total** | | **30** | | | **582,5** | **11 420,25** |

Gráfico: **histograma** (la clase 23-26 es más ancha; en rigor se grafica densidad). La moda está en 19-21.

**b)** **No** se puede saber **exactamente** cuántas veces salieron de especificación: los datos están agrupados y los límites 16 y 21,5 caen dentro de intervalos. En forma **aproximada**, suponiendo los datos repartidos **uniformemente** en cada intervalo (la misma hipótesis de interpolación de la fórmula de la mediana): por debajo de 16: $\frac{17-16}{2}\cdot 4=2$; por encima de 21,5: $\frac{23-21{,}5}{2}\cdot 3+1=3{,}25$. Total fuera $\approx5{,}25\approx5$ de 30 (≈ 17,5 %); dentro $\approx25$ (≈ 82,5 %). ⚠️ *(La cátedra no explicita este método; es la lectura directa de la consigna "forma aproximada".)*

**c) Medidas:** $\bar{x}=\frac{582{,}5}{30}=19{,}42$ h; $Me=19+2\,\frac{15-10}{16}=19{,}63$; $Mo=19+2\,\frac{10}{10+13}=19{,}87$; $S^2=\frac{11420{,}25}{30}-19{,}42^2=3{,}67$, $S=1{,}92$; $C_v=9{,}9\,\%$. $\bar{x}\pm S=[17{,}50;\ 21{,}33]\subset[16;21{,}5]$: **la media y el desvío están dentro** de lo adecuado; el comportamiento es estable ($C_v<20\,\%$).

**d)** $A_s=\frac{3(19{,}42-19{,}63)}{1{,}92}=-0{,}33<-0{,}2$: asimetría **negativa**, la media **no es representativa** ($Me=19{,}63$, $Mo=19{,}87$). El problema real no está en la cola baja, sino en el ≈ 11 % de los meses que supera 21,5 h.

**e) Conclusión.** La inactividad típica (≈ 19,6-19,9 h) es adecuada y poco variable; solo unos pocos meses (≈ 3 de 30) exceden 21,5 h. Mejorar: **programar el mantenimiento** para que no supere el límite y revisar los meses de 21-26 h.

> [!success] Respuesta
> $\bar{x}=19{,}42$ h, $Me=19{,}63$, $Mo=19{,}87$, $S=1{,}92$, $C_v=9{,}9\,\%$, $A_s=-0{,}33$ · fuera de especificación ≈ 5 de 30 (aprox., no exacto). Estado: ✔️ (⚠️ amplitud desigual y estimación aproximada)

---

# Problemas complementarios (págs. 10-16)

## Ejercicio 9 — ¡A encontrar la defectuosa!

**Datos:** 23 cajas de 300 válvulas; defectuosas por caja: 2, 2, 0, 3, 1, 4, 3, 0, 6, 4, 6, 2, 7, 3, 5, 3, 1, 3, 2, 3, 1, 9, 4.

**Variable:** **cantidad de válvulas defectuosas por caja** → **cuantitativa discreta** (conteo).

**a)** De mayor a menor: 9, 7, 6, 6, 5, 4, 4, 4, 3, 3, 3, 3, 3, 3, 2, 2, 2, 2, 1, 1, 1, 0, 0.

**b)** $x_{min}=0$; $x_{max}=9$; $R=9-0=9$.

**c)** Tabla sin agrupar:

| $x_i$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 9 | Total |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| $f_i$ | 2 | 3 | 4 | 6 | 3 | 1 | 2 | 1 | 1 | 23 |
| $F_i$ | 2 | 5 | 9 | 15 | 18 | 19 | 21 | 22 | 23 | |
| $x_if_i$ | 0 | 3 | 8 | 18 | 12 | 5 | 12 | 7 | 9 | 74 |
| $x_i^2f_i$ | 0 | 3 | 16 | 54 | 48 | 25 | 72 | 49 | 81 | 348 |

$\bar{x}=\frac{74}{23}=\mathbf{3{,}22}$ · $Me$: posición 12 → $x=3$ · $Mo=3$ ($f=6$).

**d)** $Q_1=2$, $Q_3=4$, $R_i=2$ (mitades; el método de $(n+1)$ y el de la tabla, $n/4=5{,}75\to F_i=9$ y $3n/4=17{,}25\to F_i=18$, dan lo mismo).

**e) Caja:** límites $2-3=-1$ y $4+3=7$ → el **9 es atípico**; bigote superior hasta 7.

```
|---------[====#====]-------------|         *     (mín 0 · Q1 2 · Me 3 · Q3 4 · máx sin atípico 7 · atípico 9)
0                                              10
```

**f)** $S^2=\frac{348}{23}-3{,}22^2=4{,}78$; $S=2{,}19$; $C_v=\frac{2{,}19}{3{,}22}=67{,}9\,\%$ (variabilidad relativa **alta**, $>20\,\%$).

**g)** $A_s=\frac{3(3{,}22-3)}{2{,}19}=+0{,}30>0{,}2$ → asimetría **positiva** (cola hacia cajas con muchas defectuosas); la media **no es representativa**: conviene la **mediana** (o la moda), $Me=Mo=3$.

> [!success] Respuesta
> Discreta · $R=9$ · $\bar{x}=3{,}22$, $Me=3$, $Mo=3$ · $Q_1=2$, $Q_3=4$, $R_i=2$ · atípico: 9 · $S=2{,}19$, $C_v=67{,}9\,\%$ · $A_s=+0{,}30$ → usar $Me$. Estado: ✔️

## Ejercicio 10 — Valorando el trabajo

**Datos:** salarios (miles de $): 830, 760, 700, 770, 880, 740, 810, 820, 790, 905.

**a)** **Salario mensual** → **cuantitativa continua** (valor monetario; criterio de la cátedra "costos → continua").
**b)** De mayor a menor: 905, 880, 830, 820, 810, 790, 770, 760, 740, 700.
**c)** $x_{min}=700$; $x_{max}=905$; $R=205$.
**d)** $\bar{x}=\frac{8005}{10}=\mathbf{800{,}5}$; $Me=\frac{790+810}{2}=\mathbf{800}$; **amodal** (ningún valor se repite).
**e)** Mitades: $Q_1=760$, $Q_3=830$, $R_i=70$. (Otros métodos: $(n+1)$: igual; con interpolación $755$ y $842{,}5$.)
**f) Caja:** límites $760-105=655$ y $830+105=935$: sin atípicos.

```
    |-----------[=======#======]--------------|     (mín 700 · Q1 760 · Me 800 · Q3 830 · máx 905)
680                                          920
```

**g)** $\sum(x_i-\bar{x})^2=35\,022{,}5$ → $S^2=3\,502{,}25$ (miles de pesos al cuadrado); $S=59{,}18$ ($C_v=7{,}4\,\%$).
**h)** $A_s=\frac{3(800{,}5-800)}{59{,}18}=+0{,}03$, $\lvert A_s\rvert\le0{,}2$ → distribución **simétrica**; la **media** es representativa y es la medida más conveniente (coincide con la mediana).

> [!success] Respuesta
> Continua · $R=205$ · $\bar{x}=800{,}5$, $Me=800$, amodal · $Q_1=760$, $Q_3=830$ · $S^2=3\,502{,}25$, $S=59{,}18$ · $A_s=0{,}03$ → la media. Estado: ✔️

## Ejercicio 11 — ¿Se pagan horas extras?

**Datos** ($n=15$): 5, 6, 6, 8, 7, 7, 9, 5, 4, 8, 11, 6, 7, 8, 7. Ordenados: 4, 5, 5, 6, 6, 6, 7, 7, 7, 7, 8, 8, 8, 9, 11.

**a)** **Horas extras** → magnitud de tiempo, **cuantitativa continua** (registrada en horas enteras).
**b)** $\bar{x}=\frac{104}{15}=\mathbf{6{,}93}$; $Me=7$ (8.º dato); $Mo=7$ ($f=4$).
**c)** $Q_1=6$, $Q_3=8$, $R_i=2$ (todos los métodos coinciden).
**d) Caja:** límites $6-3=3$ y $8+3=11$; el 11 **no supera** el límite → sin atípicos (justo en el borde).

```
     |----------[=====#====]----------------|     (mín 4 · Q1 6 · Me 7 · Q3 8 · máx 11)
3                                           12
```

**e)** $S^2=\frac{42{,}93}{15}=2{,}86$; $S=1{,}69$; $A_s=\frac{3(6{,}93-7)}{1{,}69}=-0{,}12$, $\lvert A_s\rvert\le0{,}2$ → **simétrica**; la **media** es la medida más conveniente (representativa).

> [!success] Respuesta
> Continua · $\bar{x}=6{,}93$, $Me=7$, $Mo=7$ · $Q_1=6$, $Q_3=8$, $R_i=2$ · sin atípicos · $A_s=-0{,}12$ → la media. Estado: ✔️

## Ejercicio 12 — Cuidado con el fuego

**Datos:** clases de 10 (50 a 120), $f$: 8, 10, 16, 14, 10, 5, 2; $n=65$. Unidad: centésimas de segundo.

**a)** **Tiempo de ignición** → **continua**. **b)** $c=10$.

**c) Tabla** ($VL_i=L_i$):

| $[L_i-L_s)$ | $x_i$ | $f_i$ | $h_i$ | $h_i\%$ | $F_i$ | $H_i\%$ | $x_if_i$ | $x_i^2f_i$ |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 50-60 | 55 | 8 | 0,123 | 12,3 | 8 | 12,3 | 440 | 24 200 |
| 60-70 | 65 | 10 | 0,154 | 15,4 | 18 | 27,7 | 650 | 42 250 |
| 70-80 | 75 | 16 | 0,246 | 24,6 | 34 | 52,3 | 1 200 | 90 000 |
| 80-90 | 85 | 14 | 0,215 | 21,5 | 48 | 73,8 | 1 190 | 101 150 |
| 90-100 | 95 | 10 | 0,154 | 15,4 | 58 | 89,2 | 950 | 90 250 |
| 100-110 | 105 | 5 | 0,077 | 7,7 | 63 | 96,9 | 525 | 55 125 |
| 110-120 | 115 | 2 | 0,031 | 3,1 | 65 | 100 | 230 | 26 450 |
| **Total** | | **65** | | | | | **5 185** | **429 425** |

**d) Gráficos:** histograma (eje horizontal $L_i$ 50…110, vertical $f_i$; barras juntas; la más alta, 70-80) y polígono (une los puntos $(x_i,f_i)$ y cierra en el eje en $45$ y $125$). Forma: **ligeramente alargada a la derecha**.

**e)** Menor a 80: $F_i=34$ → $\frac{34}{65}=\mathbf{52{,}3\,\%}$ (es $H_i\%$ del intervalo 70-80).
**f)** Menor de 100 y al menos 60: intervalos 60-100 → $10+16+14+10=50$ → $\frac{50}{65}=\mathbf{76{,}9\,\%}$ (= $F(100)-F(60)=58-8$).

**g)** $\bar{x}=\frac{5185}{65}=\mathbf{79{,}77}$ · $Me=70+10\,\frac{32{,}5-18}{16}=\mathbf{79{,}06}$ (70-80) · $Mo=70+10\,\frac{16-10}{(16-10)+(16-14)}=\mathbf{77{,}5}$.
**h)** $Q_1=60+10\,\frac{16{,}25-8}{10}=\mathbf{68{,}25}$ · $Q_3=90+10\,\frac{48{,}75-48}{10}=\mathbf{90{,}75}$ ; $R_i=22{,}5$.
**i) Caja:** límites $68{,}25-33{,}75=34{,}5$ y $90{,}75+33{,}75=124{,}5$; extremos de clase 50 y 120 → sin atípicos.

```
     |---------[=====#======]---------------|     (mín 50 · Q1 68,25 · Me 79,06 · Q3 90,75 · máx 120)
40                                          130
```

**j)** $S^2=\frac{429425}{65}-79{,}77^2=243{,}41$ cs$^2$; $S=\mathbf{15{,}60}$ cs (absoluta); $C_v=\frac{15{,}60}{79{,}77}=\mathbf{19{,}6\,\%}$ (relativa; $\le20\,\%$, adecuada).
**k)** $A_s=\frac{3(79{,}77-79{,}06)}{15{,}60}=+0{,}14$, $\lvert A_s\rvert\le0{,}2$: **prácticamente simétrica**, con leve asimetría **positiva** ($Mo<Me<\bar{x}$): significa que hay algo más de dispersión hacia tiempos largos, pero la **media sigue siendo representativa**.

> [!success] Respuesta
> Continua · $c=10$ · $<80$: 52,3 % · $[60;100)$: 76,9 % · $\bar{x}=79{,}77$, $Me=79{,}06$, $Mo=77{,}5$ · $Q_1=68{,}25$, $Q_3=90{,}75$ · $S=15{,}60$, $C_v=19{,}6\,\%$ · $A_s=+0{,}14$. Estado: ✔️

## Ejercicio 13 — Problema con las máquinas

**Datos** ($n=37$, ya ordenados): 0 (×9), 1 (×2), 2, 3 (×3), 4, 5 (×15), 6 (×2), 8 (×3), 9. La grilla de la guía tiene dos celdas vacías ("-").

**a)** **Cantidad de fallas por turno** → **cuantitativa discreta**.

**b) Tabla con $N_i=5$:** $R=9-0=9$; $c=\frac{9}{5}=1{,}8\to\mathbf{2}$ (hacia arriba; discreta, entero). Intervalos $LI-LS$ con $LS=LI+c-1$; $VL_i=\frac{LS_{i-1}+LI_i}{2}$ ($-0{,}5;\,1{,}5;\,3{,}5\dots$); $x_i=\frac{VL_i+VL_{i+1}}{2}$ (Para resolver ejercicios, TP.1).

| $LI-LS$ | $VL$ | $x_i$ | $f_i$ | $F_i$ | $h_i\%$ | $H_i\%$ | $x_if_i$ | $x_i^2f_i$ |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 0-1 | $-0{,}5$ | 0,5 | 11 | 11 | 29,7 | 29,7 | 5,5 | 2,75 |
| 2-3 | 1,5 | 2,5 | 4 | 15 | 10,8 | 40,5 | 10 | 25 |
| 4-5 | 3,5 | 4,5 | 16 | 31 | 43,2 | 83,8 | 72 | 324 |
| 6-7 | 5,5 | 6,5 | 2 | 33 | 5,4 | 89,2 | 13 | 84,5 |
| 8-9 | 7,5 | 8,5 | 4 | 37 | 10,8 | 100 | 34 | 289 |
| **Total** | (9,5) | | **37** | | | | **134,5** | **725,25** |

**c) Gráfico:** histograma (eje horizontal: $VL$ $-0{,}5$ a $9{,}5$; vertical: $f_i$): barras 11-4-**16**-2-4.

**d) Conclusión:** las fallas se concentran en dos grupos: **0-1** (29,7 %) y **4-5** (43,2 %); más del 83 % de los turnos tiene 5 o menos. La máquina funciona sin fallas o con ≈ 5 por turno, hay **poca estabilidad** (ver $C_v$ más abajo) y una cola de 4 turnos con 8-9 fallas.

**e) Posición** (agrupados): $\bar{x}=\frac{134{,}5}{37}=\mathbf{3{,}64}$ · $Me=3{,}5+2\,\frac{18{,}5-15}{16}=\mathbf{3{,}94}$ · $Mo=3{,}5+2\,\frac{16-4}{(16-4)+(16-2)}=\mathbf{4{,}42}$.
**f)** $Q_1=-0{,}5+2\,\frac{9{,}25-0}{11}=\mathbf{1{,}18}$ · $Q_3=3{,}5+2\,\frac{27{,}75-15}{16}=\mathbf{5{,}09}$ ; $R_i=3{,}91$.
**g) Caja:** límites $-4{,}68$ y $10{,}96$; extremos 0 y 9 → sin atípicos.

```
    |-----[===========#====]-----------------|     (mín 0 · Q1 1,18 · Me 3,94 · Q3 5,09 · máx 9)
-1                                          10
```

**h)** $S^2=\frac{725{,}25}{37}-3{,}64^2=6{,}39$; $S=2{,}53$; $C_v=69{,}5\,\%$ (muy alta). $A_s=\frac{3(3{,}64-3{,}94)}{2{,}53}=-0{,}36$: **negativa** y $\lvert A_s\rvert>0{,}2$ → la media **no es representativa** ($Me$ o $Mo$).

**i) Excel (Análisis de datos → Estadística descriptiva, U2 p.27-28)** con los 37 datos:

| Media | Error típico | Mediana | Moda | Desv. estándar | Varianza muestra | Curtosis | Coef. asimetría | Rango | Mín | Máx | Suma | Cuenta |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 3,70 | 0,44 | 5 | 5 | 2,70 | 7,27 | −0,96 | −0,09 | 9 | 0 | 9 | 137 | 37 |

*Diferencias con lo anterior:* (1) la **media** (3,70) es casi igual a la agrupada (3,64) pero **mediana y moda exactas valen 5**, mientras que agrupadas dieron 3,94 y 4,42: con 15 datos repetidos en 5, la interpolación dentro del intervalo 4-5 los reparte y **subestima**. (2) Excel usa **$n-1$** en la varianza y el desvío (2,70 vs 2,53 con $n$; es la varianza corregida de U8); lo mismo ocurre en U2 p.28 (0,4285 de Excel vs 0,367 agrupado). (3) El "coeficiente de asimetría" de Excel es otro estadístico (basado en momentos) y **no** el de Pearson de la cátedra: con datos exactos Pearson daría $\frac{3(3{,}70-5)}{2{,}66}=-1{,}46$. *(Puntos (2) y (3): verificación propia.)* ⚠️

> [!success] Respuesta
> Discreta · $c=2$ (5 intervalos) · $\bar{x}=3{,}64$, $Me=3{,}94$, $Mo=4{,}42$ · $Q_1=1{,}18$, $Q_3=5{,}09$ · $S=2{,}53$, $C_v=69{,}5\,\%$ · $A_s=-0{,}36$ (negativa; usar $Me$). Estado: ✔️

## Ejercicio 14 — ¡Alerta de humedad!

**Datos:** humedad (%): 5-10 (1), 10-15 (10), 15-20 (37), 20-25 (36), 25-30 (13), "30-25" (2), 35-40 (1); $n=100$. ⚠️ **"30-25" es un error de tipeo: se toma 30-35** (secuencia de clases de 5; con ese intervalo $n=100$).

**a)** **Humedad (%)** → **continua**. **b)/c)** Tabla ($c=5$, $VL_i=L_i$):

| $[L_i-L_s)$ | $x_i$ | $f_i$ | $h_i\%$ | $F_i$ | $x_if_i$ | $x_i^2f_i$ |
| --- | :-: | :-: | :-: | :-: | :-: | :-: |
| 5-10 | 7,5 | 1 | 1 | 1 | 7,5 | 56,25 |
| 10-15 | 12,5 | 10 | 10 | 11 | 125 | 1 562,5 |
| 15-20 | 17,5 | 37 | 37 | 48 | 647,5 | 11 331,25 |
| 20-25 | 22,5 | 36 | 36 | 84 | 810 | 18 225 |
| 25-30 | 27,5 | 13 | 13 | 97 | 357,5 | 9 831,25 |
| 30-35 | 32,5 | 2 | 2 | 99 | 65 | 2 112,5 |
| 35-40 | 37,5 | 1 | 1 | 100 | 37,5 | 1 406,25 |
| **Total** | | **100** | | | **2 050** | **44 525** |

**d) Gráficos:** histograma y polígono (picos en 15-20 y 20-25, casi igual altura; cola corta a la derecha).
**e)** $\bar{x}=\frac{2050}{100}=\mathbf{20{,}5}$ · $Me=20+5\,\frac{50-48}{36}=\mathbf{20{,}28}$ · $Mo=15+5\,\frac{37-10}{(37-10)+(37-36)}=\mathbf{19{,}82}$.
**f)** $Q_1=15+5\,\frac{25-11}{37}=\mathbf{16{,}89}$ · $Q_3=20+5\,\frac{75-48}{36}=\mathbf{23{,}75}$ ; $R_i=6{,}86$.
**g) Caja:** límites $16{,}89-10{,}29=6{,}60$ y $23{,}75+10{,}29=34{,}04$. Con las marcas de clase, el dato de 35-40 (marca 37,5) queda **fuera** del bigote → **atípico alto**; los dos de 30-35 quedan en el borde (no se puede decidir sin los datos). Bigote inferior hasta 5.

```
      |--------------[===#===]------------|   *     (mín ≈ 5 · Q1 16,89 · Me 20,28 · Q3 23,75 · bigote 34,04 · atípico ≈ 37,5)
0                                          40
```

**h)** $S^2=\frac{44525}{100}-20{,}5^2=25{,}0$; $S=5{,}0$; $A_s=\frac{3(20{,}5-20{,}28)}{5{,}0}=+0{,}13$, $\lvert A_s\rvert\le0{,}2$: **casi simétrica** (la media es representativa).
**i)** Se reprocesan los de humedad **< 25 %**: $F(25)=84$. Se **recuperaron sin reprocesar** los de humedad $\ge25\,\%$: $13+2+1=\mathbf{16}$ pieles (16 %); 84 deben reprocesarse.

> [!success] Respuesta
> Continua · $\bar{x}=20{,}5$, $Me=20{,}28$, $Mo=19{,}82$ · $Q_1=16{,}89$, $Q_3=23{,}75$ · $A_s=+0{,}13$ · sin reprocesar: **16 pieles**. Estado: ✔️ (⚠️ intervalo "30-25" leído como 30-35)

## Ejercicio 15 — Cuestión de superficie: ¿cuánto rinde este lote?

**Datos:** superficie (ft²): 5-10 (5), 10-15 (18), 15-20 (42), 20-25 (27), 25-30 (8); $n=100$.

**a)** **Superficie** → **continua**. **b)/c)** Tabla ($c=5$):

| $[L_i-L_s)$ | $x_i$ | $f_i$ | $h_i\%$ | $F_i$ | $H_i\%$ | $x_if_i$ | $x_i^2f_i$ |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 5-10 | 7,5 | 5 | 5 | 5 | 5 | 37,5 | 281,25 |
| 10-15 | 12,5 | 18 | 18 | 23 | 23 | 225 | 2 812,5 |
| 15-20 | 17,5 | 42 | 42 | 65 | 65 | 735 | 12 862,5 |
| 20-25 | 22,5 | 27 | 27 | 92 | 92 | 607,5 | 13 668,75 |
| 25-30 | 27,5 | 8 | 8 | 100 | 100 | 220 | 6 050 |
| **Total** | | **100** | | | | **1 825** | **35 675** |

**d)** Histograma y polígono: barras 5-18-**42**-27-8, forma de campana.
**e)** $\bar{x}=18{,}25$ · $Me=15+5\,\frac{50-23}{42}=\mathbf{18{,}21}$ · $Mo=15+5\,\frac{42-18}{(42-18)+(42-27)}=\mathbf{18{,}08}$.
**f)** $Q_1=15+5\,\frac{25-23}{42}=\mathbf{15{,}24}$ · $Q_3=20+5\,\frac{75-65}{27}=\mathbf{21{,}85}$ ; $R_i=6{,}61$.
**g) Caja:** límites $5{,}33$ y $31{,}77$; extremos 5 y 30 → sin atípicos (por marcas de clase).

```
        |----------------[====#=====]------------|     (mín 5 · Q1 15,24 · Me 18,21 · Q3 21,85 · máx 30)
0                                              30
```

**h)** $S^2=\frac{35675}{100}-18{,}25^2=23{,}69$; $S=4{,}87$; $A_s=\frac{3(18{,}25-18{,}21)}{4{,}87}=+0{,}02$ → **simétrica** (la media es representativa). ($C_v=26{,}7\,\%$: confirma la "alta variabilidad" del enunciado, $>20\,\%$.)
**i)** Superficie **superior a 20 ft²**: $27+8=\mathbf{35}$ cueros. Superficie aproximada con las marcas de clase: $27\cdot22{,}5+8\cdot27{,}5=827{,}5$ ft² → $827{,}5\cdot2=\mathbf{US\$1\,655}$ (aprox.). ⚠️ *(Es una estimación con marcas de clase; la cátedra no trae este tipo de cálculo.)*

> [!success] Respuesta
> Continua · $\bar{x}=18{,}25$, $Me=18{,}21$, $Mo=18{,}08$ · $Q_1=15{,}24$, $Q_3=21{,}85$ · $A_s=+0{,}02$ · cliente: 35 cueros ≈ **US\$1 655** (aprox.). Estado: ✔️

## Ejercicio 16 — Agua segura, ¡proceso sano!

**Datos:** marcas $x_i$ (ppm) y $f_i$: 15,325 (2); 15,575 (1); 15,825 (12); 16,075 (5); 16,325 (9); 16,575 (2); 16,825 (5); $n=36$.

**Variable:** **nivel de cloro (ppm)** → **continua**.

**a) Tabla.** La marca está dada: amplitud $c=15{,}575-15{,}325=0{,}25$; $L_i=x_i-\frac{c}{2}$ (15,325 − 0,125 = 15,20).

| $[L_i-L_s)$ | $x_i$ | $f_i$ | $h_i$ | $F_i$ | $H_i\%$ | $x_if_i$ | $x_i^2f_i$ |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 15,20-15,45 | 15,325 | 2 | 0,056 | 2 | 5,6 | 30,650 | 469,711 |
| 15,45-15,70 | 15,575 | 1 | 0,028 | 3 | 8,3 | 15,575 | 242,581 |
| 15,70-15,95 | 15,825 | 12 | 0,333 | 15 | 41,7 | 189,900 | 3 005,168 |
| 15,95-16,20 | 16,075 | 5 | 0,139 | 20 | 55,6 | 80,375 | 1 292,028 |
| 16,20-16,45 | 16,325 | 9 | 0,250 | 29 | 80,6 | 146,925 | 2 398,551 |
| 16,45-16,70 | 16,575 | 2 | 0,056 | 31 | 86,1 | 33,150 | 549,461 |
| 16,70-16,95 | 16,825 | 5 | 0,139 | 36 | 100 | 84,125 | 1 415,403 |
| **Total** | | **36** | **1,000** | | | **580,700** | **9 372,903** |

**b) Histogramas:** el de $f_i$ (barras 2-1-**12**-5-9-2-5) y el de $h_i$ (mismas formas, eje 0 a 0,333). Distribución con pico en 15,70-15,95 y otro máximo secundario en 16,20-16,45.
**c)** $\bar{x}=\frac{580{,}7}{36}=\mathbf{16{,}13}$ · $Me=15{,}95+0{,}25\,\frac{18-15}{5}=\mathbf{16{,}10}$ · $Mo=15{,}70+0{,}25\,\frac{12-1}{(12-1)+(12-5)}=\mathbf{15{,}85}$.
**d)** $Q_1=15{,}70+0{,}25\,\frac{9-3}{12}=\mathbf{15{,}83}$ · $Q_3=16{,}20+0{,}25\,\frac{27-20}{9}=\mathbf{16{,}39}$ ; $R_i=0{,}57$.
**e) Caja:** límites $14{,}97$ y $17{,}25$; extremos 15,20 y 16,95 → sin atípicos.

```
     |--------------[======#======]-------------|     (mín 15,2 · Q1 15,83 · Me 16,10 · Q3 16,39 · máx 16,95)
15                                              17
```

**f)** $S^2=\frac{9372{,}903}{36}-16{,}13^2=0{,}164$ ppm$^2$; $S=\mathbf{0{,}40}$ ppm (absoluta); $C_v=\frac{0{,}40}{16{,}13}=\mathbf{2{,}5\,\%}$ (relativa; muy baja).
**g)** $A_s=\frac{3(16{,}13-16{,}10)}{0{,}40}=+0{,}23>0{,}2$ → **asimetría positiva**; la media **no es representativa** en sentido estricto.
**h)** Según $A_s$ (0,23 $>$ 0,2) y la comparación $Mo(15{,}85)<Me(16{,}10)<\bar{x}(16{,}13)$, la medida más conveniente es la **mediana** ($Me=16{,}10$ ppm): no la afectan los valores altos (16,7-16,95) que la arrastran. *(La guía no da el valor exigido por el Servicio de Salud: no se puede evaluar cumplimiento.)*

> [!success] Respuesta
> Continua · $c=0{,}25$ · $\bar{x}=16{,}13$, $Me=16{,}10$, $Mo=15{,}85$ · $Q_1=15{,}83$, $Q_3=16{,}39$ · $S=0{,}40$, $C_v=2{,}5\,\%$ · $A_s=+0{,}23$ → usar $Me$. Estado: ✔️

## Ejercicio 17 — Evaluación del rendimiento (servidores A y B)

**Datos:** $\bar{x}_A=4958$ ms, $S_A=130$ ms; $\bar{x}_B=5191$ ms, $S_B=154$ ms. ⚠️ El enunciado escribe "$\bar{X}_A$" dos veces; el segundo es $\bar{X}_B$.

**a)** Se mide **tiempo de respuesta**: menor es mejor. A responde en promedio $5191-4958=233$ ms **menos** (≈ 4,5 %): **A es más eficiente**.
**b)** Absoluta: $S_B=154>S_A=130$ → **B** varía más. Relativa: $C_{v,A}=\frac{130}{4958}=2{,}62\,\%$; $C_{v,B}=\frac{154}{5191}=2{,}97\,\%$ → también **B**.
**c)** Se elige **A**: más rápido y más estable (menor $S$ y menor $C_v$); ambos con $C_v\ll20\,\%$.

> [!success] Respuesta
> A más eficiente (4958 < 5191 ms); mayor variabilidad absoluta y relativa en B ($154$ y $2{,}97\,\%$ vs $130$ y $2{,}62\,\%$) → elegir **A**. Estado: ✔️

## Ejercicio 18 — Precisión en el área de gestión de recursos

**Datos:** Gestión de stock $\bar{x}=240$, $S=12{,}85$; Trazabilidad del cuero $\bar{x}=1{,}05$, $S=0{,}16$ (GB/transacción).

$C_{v,stock}=\frac{12{,}85}{240}=\mathbf{5{,}35\,\%}$ ; $C_{v,traz}=\frac{0{,}16}{1{,}05}=\mathbf{15{,}24\,\%}$.

El $C_v$ es **adimensional** y mide la dispersión **relativa** (U2 p.21). Menor $C_v$ = más precisión relativa.

> [!success] Respuesta
> **Gestión de stock** es relativamente más precisa ($5{,}35\,\%<15{,}24\,\%$), aunque su $S$ absoluto sea mayor (12,85 vs 0,16), porque su media es mucho mayor. Estado: ✔️

## Ejercicio 19 — Temperatura de equipos de datos

**Datos:** UPS A: $x=45$ °C, media 43, $S=10$; UPS B: $x=48$ °C, media 45, $S=8$.

Se compara la posición **relativa** con la **variable estandarizada** $z=\frac{x-\bar{x}}{S}$: $z_A=\frac{45-43}{10}=0{,}20$ ; $z_B=\frac{48-45}{8}=0{,}375$.

> [!success] Respuesta
> **UPS B** ("Ácido") tuvo la temperatura relativamente más alta ($z_B=0{,}375>z_A=0{,}20$): su temperatura está más desvíos estándar por encima de su propio promedio. Estado: ✔️

> [!warning] ⚠️ Fuente del método
> La estandarización no está en la presentación U2: la cátedra la desarrolla en el apunte 2020 (§2.4, "Variable estandarizada") y U5-6 (§4.3, normal estándar); aquí se aplica esa fórmula. Ver [[Variable estandarizada]].

## Ejercicio 20 — ¡Ahora ustedes!

Estadística: 84 puntos, media 76, $S=10$ → $z=\frac{84-76}{10}=0{,}80$. Física: 90 puntos, media 82, $S=16$ → $z=\frac{90-82}{16}=0{,}50$.

> [!success] Respuesta
> Sobresalió más en **Estadística** ($z=0{,}80>0{,}50$), aunque en Física tuvo mayor puntaje absoluto. Estado: ✔️ (método de [[Variable estandarizada]])

## Ejercicio 21 — Rendimiento promedio de los servidores de producción

**Datos:** 50 servidores, operaciones/watt (planilla de la pág. 14, 5 filas × 10). Especificación del fabricante: al menos **11,6**.

**a) Excel** (*Datos → Análisis de datos → Estadística descriptiva → Resumen de estadísticas*, U2 p.27-28):

| Media | Error típico | Mediana | Moda | Desv. estándar | Varianza muestra | Curtosis | Coef. asimetría | Rango | Mín | Máx | Suma | Cuenta |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 12,26 | 0,201 | 12,5 | 13,5 | 1,423 | 2,026 | −0,819 | −0,455 | 5,4 | 9,2 | 14,6 | 613 | 50 |

(Con la fórmula de la cátedra, divisor $n$: $S^2=\frac{99{,}26}{50}=1{,}985$ y $S=1{,}41$; Excel entrega la versión con $n-1$.)

**b) Diagrama de cajas en Excel** (*Insertar → Estadística → Cajas y bigotes*). Valores con el método de las mitades: $Q_1=11{,}3$, $Me=12{,}5$, $Q_3=13{,}5$, $R_i=2{,}2$; bigotes: mín 9,2 y máx 14,6 (límites 8,0 y 16,8). Con interpolación $Q_1$ da 11,23 (ver ⚠️ de cuartiles).

```
       |------------[=======#=====]-----|     (mín 9,2 · Q1 11,3 · Me 12,5 · Q3 13,5 · máx 14,6)
8                                       16
```

**c)** $A_s=\frac{3(12{,}26-12{,}5)}{1{,}41}=-0{,}51$: **negativa** y $\lvert A_s\rvert>0{,}2$ → la media **no es representativa**; es más conveniente la **mediana** $12{,}5$ (la moda, 13,5, también). *(Es la fórmula de Pearson de la cátedra; difiere del coeficiente de Excel, $-0{,}455$.)*

**d)** Variabilidad: $R=5{,}4$, $R_i=2{,}2$, $C_v=\frac{1{,}41}{12{,}26}=11{,}5\,\%$ ($\le20\,\%$: **baja**). Asimetría: $Q_1$–$Me=1{,}2>Me$–$Q_3=1{,}0$ y el bigote inferior ($2{,}1$) es más largo que el superior ($1{,}1$): **asimetría negativa**. Sin atípicos.

**e) Interpretación.** El **promedio** (12,26) y la mediana (12,5) **superan** 11,6: en media la especificación se cumple. Pero $Q_1=11{,}3<11{,}6$ y 15 de los 50 servidores (**30 %**) quedan por debajo de 11,6, y $\bar{x}-S=10{,}85<11{,}6$: la especificación se cumple **en promedio, no servidor por servidor**; la cola está en los valores bajos (9,2-11,5).

> [!success] Respuesta
> $\bar{x}=12{,}26$, $Me=12{,}5$, $Mo=13{,}5$, $S=1{,}41$ ($n$) / $1{,}42$ (Excel) · $Q_1/Q_3=11{,}3/13{,}5$ · $A_s=-0{,}51$ → usar $Me$ · cumple en promedio pero el 30 % de los servidores está bajo 11,6. Estado: ✔️ (🔧 el gráfico se hace en Excel)

## Ejercicio 22 — Errores sistema SCADA

**Datos** ($n=28$ días): 70, 110, 135, 110, 77, 82, 118, 93, 82, 77, 77, 82, 110, 110, 75, 82, 75, 82, 70, 75, 118, 75, 120, 77, 77, 82, 92, 70 (los guiones del enunciado son separadores). ⚠️ Los ítems están rotulados f) a n) (continúan los de la pág. 15) y el texto habla de "rechazos" aunque el dato son "errores".

**f)** **Cantidad de errores por día** → **cuantitativa discreta**.
**g)** De mayor a menor: 135, 120, 118, 118, 110, 110, 110, 110, 93, 92, 82 (×6), 77 (×5), 75 (×4), 70 (×3).
**h)** $x_{min}=70$; $x_{max}=135$; $R=65$.
**i)** $\bar{x}=\frac{2503}{28}=\mathbf{89{,}39}$ · $Me$: promedio de los datos 14.º y 15.º $=\frac{82+82}{2}=\mathbf{82}$ · $Mo=\mathbf{82}$ ($f=6$).
**j) Caja** (mitades): $Q_1=\frac{75+77}{2}=76$, $Q_3=110$, $R_i=34$; límites $25$ y $161$ → **sin atípicos** (el 135 no los supera). (Con la regla de la tabla de frecuencias, $n/4=7\to F_i=7$, resulta $Q_1=75$; $(n+1)$: 75; con interpolación 75,5.)

```
      |---[==#=================]--------------|     (mín 70 · Q1 76 · Me 82 · Q3 110 · máx 135)
60                                            140
```

**k)** $\sum(x_i-\bar{x})^2=9\,424{,}68$ → $S^2=\frac{9424{,}68}{28}=\mathbf{336{,}60}$; $S=\mathbf{18{,}35}$; $C_v=\frac{18{,}35}{89{,}39}=\mathbf{20{,}5\,\%}$ (apenas $>20\,\%$: variabilidad relativa **algo alta**).
**l)** $A_s=\frac{3(89{,}39-82)}{18{,}35}=+1{,}21$.
**m)** $A_s>0{,}2$: asimetría **positiva** fuerte; la media **no es representativa**: conviene la **mediana** (o la moda), $Me=Mo=82$.
**n) Interpretación.** El día típico tiene ≈ 82 errores, pero algunos días (110-135) arrastran la media a 89,4: hay una **cola hacia días de muchos errores**. La caja es compacta abajo ($Q_1$–$Me=6$) y muy abierta arriba ($Me$–$Q_3=28$). Conviene investigar los días de 110-135 errores (8 de 28 días, 28,6 %, tienen 110 errores o más).

> [!success] Respuesta
> Discreta · $R=65$ · $\bar{x}=89{,}39$, $Me=82$, $Mo=82$ · $Q_1=76$, $Q_3=110$ · $S^2=336{,}60$, $S=18{,}35$, $C_v=20{,}5\,\%$ · $A_s=+1{,}21$ → usar $Me$. Estado: ✔️

## Ejercicio 23 — Menor variabilidad

**Datos** ($n=10$ c/u): A: 35, 38, 32, 28, 30, 29, 27, 19, 48, 40 · B: 39, 24, 24, 34, 26, 41, 29, 48, 28, 22.

Ordenados: A: 19, 27, 28, 29, 30, 32, 35, 38, 40, 48 · B: 22, 24, 24, 26, 28, 29, 34, 39, 41, 48.

| | $\bar{x}$ | $S$ | $C_v$ | mín | $Q_1$ | $Me$ | $Q_3$ | máx | $R$ | $R_i$ | límites | $A_s$ |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| A | 32,6 | 7,64 | 23,4 % | 19 | 28 | 31 | 38 | 48 | 29 | 10 | 13 ; 53 | +0,63 |
| B | 31,5 | 8,23 | 26,1 % | 22 | 24 | 28,5 | 39 | 48 | 26 | 15 | 1,5 ; 61,5 | +1,09 |

(Otros métodos: A $27{,}75/38{,}5$ y B $24/39{,}5$ con interpolación; las conclusiones no cambian.)

**a) Cajas** (misma escala; sin atípicos en ninguno):

```
A      |--------[==#=====]---------|
B         |-[===#=========]--------|
10                                60
```

**b) Mayor amplitud** (rango): **A** ($29$ vs $26$).
**c) Mayor variabilidad intercuartílica:** **B** ($R_i=15$ vs $10$).
**d) Concentración:** en ambos las medidas están más **concentradas entre $Q_1$ y $Me$** (A: 3; B: 4,5) que entre $Me$ y $Q_3$ (A: 7; B: 10,5): **mayor variabilidad en la mitad superior de la caja**. No se comportan igual: la caja de B es 1,5 veces más ancha.
**e) Asimetría:** **positiva** en ambos (media $>$ mediana; $Me$ más cerca de $Q_1$ que de $Q_3$): A $+0{,}63$, B $+1{,}09$ → la media no es representativa y la asimetría es mayor en B. Significa que hay valores altos que estiran la cola derecha (48 en ambos).
**f) Elección:** con el criterio "**menor variabilidad**", conviene el método **A**: menor $S$ ($7{,}64<8{,}23$), menor $C_v$ ($23{,}4<26{,}1\,\%$) y menor $R_i$ ($10<15$); solo el rango total le favorece a B (26 < 29) por los extremos 19 y 48 de A.

> [!success] Respuesta
> Mayor amplitud: A · mayor $R_i$: B · ambos con asimetría positiva (B más) · elegir **A** (menor $S$, $C_v$ y $R_i$). Estado: ✔️

## Ejercicio 24 — Buena elección

**Datos:** figura de la pág. 16 (🔧 valores **leídos del gráfico**, aproximados): diagrama de cajas de la dimensión crítica de 20 piezas por máquina. Se necesita un lote **muy homogéneo**.

| | $Q_1$ | $Me=Q_2$ | $Q_3$ | $R_i$ | bigotes | atípicos |
| --- | :-: | :-: | :-: | :-: | :-: | :-: |
| Máquina 1 | ≈ 97,5 | ≈ 99,5 | ≈ 100,5 | ≈ 3 | ≈ 96 a 103 | **uno**, ≈ 108 |
| Máquina 2 | ≈ 93,5 | ≈ 100 | ≈ 106,5 | ≈ 13 | ≈ 86 a 115 | ninguno |

**a) Se elige la máquina 1.**

**b) Informe para el gerente.** Ambas máquinas tienen **mediana** parecida (≈ 99,5-100), es decir, producen en el mismo valor central; la diferencia está en la **variabilidad**. La caja de la máquina 1 va de $Q_1\approx97{,}5$ a $Q_3\approx100{,}5$ ($R_i\approx3$): el **50 % central** de sus piezas está en 3 unidades; en la máquina 2, el **cuartil 1** ($\approx93{,}5$) y el **cuartil 3** ($\approx106{,}5$) abren el $R_i$ a ≈ 13, más de cuatro veces. El **cuartil 2** (mediana) de la máquina 2 está centrado en la caja (**simétrica**), mientras que en la máquina 1 está algo desplazado hacia $Q_3$ (leve asimetría negativa en la caja) y el **outlier** de ≈ 108 (por encima de $Q_3+1{,}5R_i\approx105$) indica una pieza aislada, que puede revisarse o descartarse sin afectar la caja. Como el cliente exige **homogeneidad**, se recomienda la **máquina 1**, de variabilidad mucho menor (amplitud total ≈ 7 sin el atípico, frente a ≈ 29).

> [!success] Respuesta
> Máquina 1: misma mediana, $R_i\approx3$ vs $\approx13$, un outlier aislado, caja casi simétrica. Estado: 🔧 (valores aproximados leídos de la figura)

---

# Problema integrador (Unidad 1 y 2) — pág. 21

> [!note] Ubicación en la guía
> Este problema aparece en la **pág. 21**, al final del TP3 (probabilidad), pero está rotulado "**Problema integrador (Unidad 1 y 2)**" y usa variables, tablas de frecuencias, medidas y especificaciones; solo el ítem d) toca **probabilidad** (U3). Por eso se resuelve aquí. Es el mismo problema del modelo de final de la cátedra (con otros enunciados en a y d).

**Datos:** rendimiento porcentual de $58$ lotes de cereales azucarados; solo se dispone del gráfico de **ojiva** (🔧 leído de la figura de la pág. 21): eje horizontal $VL_i$ = 66; 67,5; 69; 70,5; 72; 73,5 (amplitud $c=1{,}5$); eje vertical $F_i$ = 2; 10; 29; 46; 55; 58.

**Variable (U1):** **rendimiento porcentual** → **cuantitativa continua** (se mide).

> [!warning] ⚠️ Lectura de la ojiva
> Cada barra lleva el $F_i$ **del intervalo** que empieza en $VL_i$ (el último valor, 58, es $n$). Así $F_i$ cuenta los datos menores que el límite superior del intervalo (definición de U2 p.9) y se obtiene $f_i=F_i-F_{i-1}$.

**Tabla de frecuencias reconstruida** ($VL_i=L_i$ por ser continua):

| $[L_i-L_s)$ | $x_i$ | $f_i$ | $F_i$ | $h_i\%$ | $H_i\%$ | $x_if_i$ | $x_i^2f_i$ |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 66-67,5 | 66,75 | 2 | 2 | 3,4 | 3,4 | 133,50 | 8 911,13 |
| 67,5-69 | 68,25 | 8 | 10 | 13,8 | 17,2 | 546,00 | 37 264,50 |
| 69-70,5 | 69,75 | 19 | 29 | 32,8 | 50,0 | 1 325,25 | 92 436,19 |
| 70,5-72 | 71,25 | 17 | 46 | 29,3 | 79,3 | 1 211,25 | 86 301,56 |
| 72-73,5 | 72,75 | 9 | 55 | 15,5 | 94,8 | 654,75 | 47 633,06 |
| 73,5-75 | 74,25 | 3 | 58 | 5,2 | 100 | 222,75 | 16 539,19 |
| **Total** | | **58** | | | | **4 093,50** | **289 085,63** |

**a) Lotes para cada cliente.**
- **Cliente A** (rendimiento $<69\,\%$): 69 es límite de intervalo → exacto: $F(69)=\mathbf{10}$ lotes.
- **Cliente B** ($\ge70\,\%$): el 70 cae **dentro** del intervalo 69-70,5 ($f=19$), así que **no se puede saber exactamente**; aproximado (reparto uniforme en el intervalo, ver ej. 8 b): $19\cdot\frac{70{,}5-70}{1{,}5}+17+9+3=6{,}33+29\approx\mathbf{35}$ lotes. ⚠️
- Quedan sin cliente los de $69\le r<70$: $\approx12{,}7$ lotes.

**b) Especificación $72\pm1{,}5$ ($\bar{x}\pm S$).** $\bar{x}=\frac{4093{,}5}{58}=\mathbf{70{,}58}$; $S^2=\frac{289085{,}63}{58}-70{,}58^2=3{,}04$; $S=\mathbf{1{,}74}$ ($C_v=2{,}5\,\%$). $\bar{x}\pm S=70{,}58\pm1{,}74$ frente a $72\pm1{,}5$: la media está **1,42 puntos por debajo** de 72 y el desvío **supera** 1,5 (criterio 1); $[68{,}84;72{,}32]\not\subset[70{,}5;73{,}5]$ (criterio 2). **No cumple**: producción **menos rendidora y más dispersa** que lo requerido. ⚠️ (criterio de cumplimiento, ver arriba)

**c) Cuartil 2.** $n/2=29$ → intervalo 69-70,5 ($F_a=10$, $f_m=19$): $Q_2=Me=69+1{,}5\,\frac{29-10}{19}=\mathbf{70{,}5}$. La especificación pide $Q_2<70{,}5$: $70{,}5\not<70{,}5$ → **NO cumple** (está exactamente en el límite: justo la mitad de los lotes rinde menos de 70,5). Cuartiles: $Q_1=69{,}36$, $Q_3=71{,}78$. Además $A_s=\frac{3(70{,}58-70{,}5)}{1{,}74}=+0{,}13$ (media representativa).

**d) Probabilidad de que un lote elegido al azar sea de A o de B.**
- **i) Concepto:** la **definición clásica** (regla de Laplace): $P=\frac{\text{casos favorables}}{\text{casos posibles}}$, con 58 lotes igualmente posibles al elegir uno al azar (U3 p.6); los casos favorables salen de la tabla de frecuencias (equivale a la lectura **frecuencial**, U3 p.7). Ver [[Definiciones de probabilidad]]. ⚠️
- **ii) Tipo de sucesos:** A ($r<69$) y B ($r\ge70$) son **mutuamente excluyentes** (no pueden ocurrir a la vez; $P(A\cap B)=0$); por eso $P(A\cup B)=P(A)+P(B)$ ([[Tipos de eventos]], [[Regla de la adición]]).
- **Cálculo:** $P(A)=\frac{10}{58}=0{,}172$; $P(B)\approx\frac{35{,}3}{58}=0{,}609$; $P(A\cup B)\approx0{,}172+0{,}609=\mathbf{0{,}78}$ (con 35 lotes: $\frac{45}{58}=0{,}776$).
- **iii) Ley de cierre:** **No la cumplen.** Para que se cumpliera, $A$ y $B$ tendrían que ser **opuestos** (complementarios, cubrir todo el espacio muestral) y $P(A)+P(B)=1$. Aquí $P(A)+P(B)\approx0{,}78\ne1$: son excluyentes **pero no exhaustivos**, queda sin cubrir $69\le r<70$ (≈ 22 % de los lotes), cuya probabilidad es $1-0{,}78\approx0{,}22$.

> [!success] Respuesta
> Tabla: $f=2,8,19,17,9,3$ · a) A: **10** lotes; B: ≈ **35** (aprox.) · b) $\bar{x}\pm S=70{,}58\pm1{,}74$ → **no cumple** $72\pm1{,}5$ · c) $Q_2=70{,}5$ → **no** es $<70{,}5$ · d) clásica; mutuamente excluyentes; $P\approx0{,}78$; **no** cumplen la ley de cierre. Estado: ✔️ (🔧 ojiva leída de la figura; ⚠️ criterios)

---

## ✅ Tabla de respuestas

| Ejercicio | Resultado |
| --- | --- |
| Intro SCADA | Clasificación ordinal, $Mo=$ B (42,5 %) · fallas $Mo=3$, $\bar{x}=2{,}70$ · zonas $Mo=2$, $\bar{x}=1{,}60$ |
| 1 | Discreta · no cumple $15\pm5$ · $\bar{d}=17{,}21$ · $A_s=-0{,}95$ · intervenir |
| 2 | $2{,}80\pm0{,}52$ no cumple $3\pm0{,}5$ · $C_v=18{,}6\,\%$ · $A_s=+0{,}58$ |
| 3 | $0{,}85\pm0{,}21$ no cumple $1{,}1\pm0{,}2$ · $C_v=25{,}2\,\%$ · $A_s=0$ |
| 4 | A: $19{,}55\pm4{,}87$ (cumple) · B: $36{,}45\pm27{,}87$ (no) · atípico 110 en B |
| 5 | $12{,}56\pm0{,}25$ bajo control (2/10 valores fuera) · $A_s=+0{,}72$ |
| 6 | Media $46{,}97\to49{,}48$ · $C_v$ $14{,}4\to12{,}9\,\%$ · $A_s$ $-0{,}31\to-0{,}50$ · mejoró |
| 7 | A: $128$, $S=37{,}83$, $A_s=+0{,}24$ · B: $151$, $S=27{,}64$, $A_s=+0{,}19$ |
| 8 | $\bar{x}=19{,}42$, $Me=19{,}63$, $Mo=19{,}87$, $S=1{,}92$, $A_s=-0{,}33$; fuera ≈ 5 de 30 |
| 9 | $\bar{x}=3{,}22$, $Me=Mo=3$, $Q=2$ y $4$, atípico 9, $A_s=+0{,}30$ |
| 10 | $\bar{x}=800{,}5$, $Me=800$, $Q=760$ y $830$, $S=59{,}18$, $A_s=0{,}03$ |
| 11 | $\bar{x}=6{,}93$, $Me=Mo=7$, $Q=6$ y $8$, $A_s=-0{,}12$ |
| 12 | 52,3 % $<80$ · 76,9 % en $[60;100)$ · $\bar{x}=79{,}77$, $Q=68{,}25$ y $90{,}75$, $C_v=19{,}6\,\%$, $A_s=+0{,}14$ |
| 13 | $c=2$ · $\bar{x}=3{,}64$, $Me=3{,}94$, $Mo=4{,}42$, $Q=1{,}18$ y $5{,}09$, $A_s=-0{,}36$ |
| 14 | $\bar{x}=20{,}5$, $Me=20{,}28$, $Q=16{,}89$ y $23{,}75$, $A_s=+0{,}13$ · sin reprocesar: 16 |
| 15 | $\bar{x}=18{,}25$, $Q=15{,}24$ y $21{,}85$, $A_s=+0{,}02$ · 35 cueros ≈ US\$1 655 |
| 16 | $\bar{x}=16{,}13$, $Me=16{,}10$, $S=0{,}40$, $C_v=2{,}5\,\%$, $A_s=+0{,}23$ → $Me$ |
| 17 | Elegir A ($C_v$ $2{,}62\,\%<2{,}97\,\%$, y más rápido) |
| 18 | Gestión de stock ($C_v$ $5{,}35\,\%$ vs $15{,}24\,\%$) |
| 19 | UPS B ($z=0{,}375$ vs $0{,}20$) |
| 20 | Estadística ($z=0{,}80$ vs $0{,}50$) |
| 21 | $\bar{x}=12{,}26$, $Me=12{,}5$, $A_s=-0{,}51$ · el 30 % bajo 11,6 |
| 22 | $\bar{x}=89{,}39$, $Me=Mo=82$, $S=18{,}35$, $C_v=20{,}5\,\%$, $A_s=+1{,}21$ |
| 23 | Mayor amplitud A; mayor $R_i$ B; asimetría positiva en ambos; elegir A |
| 24 | Máquina 1 (🔧 figura) |
| Integrador U1-U2 | A: 10 lotes; B ≈ 35 · $70{,}58\pm1{,}74$ no cumple · $Q_2=70{,}5$ no cumple · $P\approx0{,}78$, no cumplen ley de cierre |

## 🔗 Relacionado

- Unidad: [[Unidad 2 - Estadística descriptiva/index|Unidad 2]] · [[PYE U2 - Estadística descriptiva (Súper Resumen)]] · [[Preguntas PYE U2]] · integrador: [[Unidad 1 - Fundamentos de la Estadística/index|Unidad 1]] · [[Preguntas PYE U1]]
- Notas: [[Distribución de frecuencias]] · [[Media, mediana y moda]] · [[Cuartiles, deciles y percentiles]] · [[Medidas de dispersión]] · [[Coeficiente de variación]] · [[Asimetría]] · [[Diagrama de cajas y bigotes]] · [[Estadística descriptiva con Excel]] · [[Tipos de variables]] · [[Definiciones de probabilidad]]
- Material general: [[Formulario PYE]] · [[Guías de ejercicios PYE]] · [[Modelos de examen PYE]]

