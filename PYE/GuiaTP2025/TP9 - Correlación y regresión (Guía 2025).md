---
title: TP9 — Correlación simple y regresión lineal (Guía 2025)
description: Resolución del TP9 de la Guía de TP ISI 2025 de Probabilidad y Estadística (págs. 46-53) — correlación, mínimos cuadrados, r y r², test de la pendiente, Conclusión Caso I, Problema Integrador (U7-U8-U9) y Problema Integrador Final.
tags: [pye, guia-tp-2025, pye-u10, pye-u9, pye-u8, pye-u7, pye-u2]
aliases: [TP9 2025, TP9 Correlación y regresión 2025, Guía 2025 TP9, Integrador final PYE]
---

# 📝 TP9 — Correlación simple y regresión lineal (Guía 2025)

*(Guía TP ISI 2025, págs. 46-53 · teoría: [[U10 Regresion y Correlacion.pdf|U10]] y [[Unidad 10 Garber.pdf|Garber (U10)]] · integradores: [[U8 Estimación.pdf|U8]], [[U9 Test Hip.pdf|U9]], [[U2 Descriptiva.pdf|U2]] · apuntes: [[Unidad 10 - Regresión y correlación/index|Unidad 10]])*

> [!info] Cómo está resuelto
> - **Fuentes de la cátedra:** U10 (Cáceres) para sumas de cuadrados, mínimos cuadrados, $S_E$, $r$, $r^2$ y test de la pendiente; Garber (U10) para el criterio de calidad del ajuste; U8 + `Tablas-Unidad 7 y 8` (IC de la media, muestra grande; tamaño de muestra); U9 (6 pasos del test, valor $p$); U2 (tabla de frecuencias, $\bar x$, $S$, $Me$); tablas **Nº 1 (normal, áreas de 0 a $z$)** y **Nº 2 ($t$)** de la Guía (págs. 54-56).
> - **Convenciones:** $a$, $b$, $r$ y $S_E$ se calculan **sin redondear** y se informan con 4 decimales; $S_E$ con divisor **$n-2$** (U10 p.8-9; Guía p.46), no con $n$ (Garber usa $n$). **Tabla $t$:** el encabezado trae el $NC$ **bilateral**; para una **cola** con nivel $\alpha$ se lee la columna del percentil $t_{1-\alpha}$ (p. ej. $\alpha=0{,}05$ una cola → columna $NC=0{,}90$ = $t_{0,95}$). Los valores de tabla se informan con 2-3 decimales; el exacto (Python) se menciona si difiere.
> - **Regla de decisión del test de la pendiente:** $\lvert t\rvert\ge t_c(\alpha/2,\,n-2)$ (bilateral). Para una cola se usa la regla de U9 p.5: cola derecha $t\ge t_c$; cola izquierda $t\le -t_c$.
> - **Gráficos:** el diagrama de dispersión se hace en **Excel** (Insertar → Dispersión → línea de tendencia, "mostrar ecuación y $R^2$", U10 p.17); aquí se **describe** y se da la tabla de puntos. Funciones de Excel: `PENDIENTE`, `INTERSECCION.EJE`, `COEF.DE.CORREL`, `PRONOSTICO` (p.18).
> - **Leyenda:** ✔️ resuelto · 🔧 método explicado (falta dato) · ⚠️ a confirmar con la cátedra.

## 🧮 Fórmulas de la cátedra

| Concepto | Fórmula | Fuente |
|---|---|---|
| Sumas de cuadrados | $S_{xx}=\sum x^2-\frac{(\sum x)^2}{n}$ · $S_{yy}=\sum y^2-\frac{(\sum y)^2}{n}$ · $S_{xy}=\sum xy-\frac{\sum x\sum y}{n}$ | Guía p.46; U10 p.6 |
| Recta de mínimos cuadrados | $\hat y=a+bx$ ; $b=\dfrac{S_{xy}}{S_{xx}}$ ; $a=\bar y-b\bar x$ | U10 p.7-8; Guía p.46 |
| Error estándar de la estimación | $S_E^2=\dfrac{S_{yy}-S_{xy}^2/S_{xx}}{n-2}$ ; $S_E=\sqrt{S_E^2}$ | U10 p.9 |
| Correlación y determinación | $r=\dfrac{S_{xy}}{\sqrt{S_{xx}S_{yy}}}$ ; $r^2=\dfrac{S_{xy}^2}{S_{xx}S_{yy}}$ ($=SCR/SCT$) | U10 p.12-14 |
| Test de la pendiente | $H_0:\beta=0$ ; $t=\dfrac{b}{S_E}\sqrt{S_{xx}}$, $\nu=n-2$ | U10 p.15; Guía p.46 |
| IC para la media (muestra grande) | $\bar x\pm z_1\dfrac{S_x}{\sqrt n}$ ; $z_1=1{,}645;\,1{,}96;\,2{,}58$ ($NC=0{,}90;\,0{,}95;\,0{,}99$) | U8 p.6; Tabla U7-8 |
| Tamaño de muestra (media) | $n=\dfrac{z_1^2\sigma^2}{d^2}$ ; $d$ = porcentaje de la media; se redondea hacia arriba | U8 p.15; U1 |
| Test de la media (muestra grande) | $z_1=\dfrac{\bar x-\mu_0}{S_x/\sqrt n}$ ; derecha $z_1\ge z_c$ ; izquierda $z_1\le -z_c$ | U9 p.4-5, p.8 |

**Criterio para regresión y correlación** (Guía p.51; Garber p.19; ver [[Coeficiente de determinación]]):

| $\lvert r\rvert$ | $r^2$ | % explicado | Calidad del ajuste |
|:--:|:--:|:--:|:--:|
| 0,90 – 1,00 | 0,81 – 1,00 | 81 % – 100 % | **Muy bueno** |
| 0,80 – 0,90 | 0,64 – 0,81 | 64 % – 81 % | **Bueno** |
| 0,70 – 0,80 | 0,49 – 0,64 | 49 % – 64 % | **Regular** |
| 0,60 – 0,70 | 0,36 – 0,49 | 36 % – 49 % | **Malo** |
| menos de 0,60 | menos de 0,36 | menos del 36 % | **Muy malo** |

Notas atómicas: [[Regresión lineal simple]] · [[Método de mínimos cuadrados]] · [[Sumas de cuadrados y variación explicada]] · [[Error estándar de la estimación en regresión]] · [[Coeficiente de correlación de Pearson]] · [[Inferencia para la pendiente]] · [[Correlación no implica causalidad]] · [[Regresión y correlación en Excel]] · [[Problemas integradores de regresión]].

> [!tip] Plantilla de resolución (la misma para todos los ejercicios del TP)
> 1) tabla de $x,y,xy,x^2,y^2$ y sumas → 2) $S_{xx},S_{yy},S_{xy}$ → 3) $b$ y $a$ → 4) $r$, $r^2$ y calidad (cuadro p.51) → 5) $S_E$ → 6) $t$ y comparación con $t_c(\nu=n-2)$ → 7) predicción **solo dentro del rango de $x$** (U10 p.10-11).

---

## Ejercicio 1 — Caso I: carga del servidor y tiempo de respuesta (p.46-47)

> [!note] ⚠️ El título de la Guía ("Impacto del Ancho de Cuchilla en el Espesor Final de la Piel") **no corresponde** al texto (servidor SCADA, solicitudes/segundo): se resuelve el texto.

**Datos** ($n=10$): $X$ = solicitudes/segundo (en cientos de unidades) $=1{,}4;\,1{,}3;\,1{,}2;\,1{,}1;\,1;\,0{,}95;\,0{,}9;\,0{,}85;\,0{,}8;\,1{,}05$ · $Y$ = tiempo de respuesta (s) $=3{,}6;\,3{,}4;\,3{,}2;\,3;\,2{,}8;\,2{,}7;\,2{,}6;\,2{,}55;\,2{,}4;\,2{,}9$.

**Resolución**

Sumas: $\sum x=10{,}55$; $\sum y=29{,}15$; $\sum xy=31{,}4375$; $\sum x^2=11{,}4775$; $\sum y^2=86{,}3225$; $\bar x=1{,}055$; $\bar y=2{,}915$.

$$S_{xx}=11{,}4775-\tfrac{10{,}55^2}{10}=0{,}34725;\quad S_{yy}=86{,}3225-\tfrac{29{,}15^2}{10}=1{,}35025;\quad S_{xy}=31{,}4375-\tfrac{10{,}55\cdot29{,}15}{10}=0{,}68425$$

**a)** Diagrama de dispersión (Excel): eje $x$ = solicitudes/s (cientos), eje $y$ = tiempo (s). Los 10 puntos van de $(0{,}80;\,2{,}40)$ a $(1{,}40;\,3{,}60)$ y quedan **prácticamente alineados sobre una recta ascendente** (relación lineal directa).

**b)** $r=\dfrac{0{,}68425}{\sqrt{0{,}34725\cdot1{,}35025}}=\mathbf{+0{,}9993}$. Signo $+$: al aumentar una variable aumenta la otra; $\lvert r\rvert\ge0{,}90$ → relación lineal **muy buena** (U10 p.12-13). **Sí confirma la sospecha**: a menos solicitudes por segundo, menor tiempo de respuesta (en el rango estudiado).

**c)** $b=\dfrac{0{,}68425}{0{,}34725}=1{,}9705$ ; $a=2{,}915-1{,}9705\cdot1{,}055=0{,}8361$ ⟹ $\boxed{\hat y=0{,}8361+1{,}9705\,x}$.
- **Pendiente:** por cada **100 solicitudes/s más**, el tiempo de respuesta **promedio aumenta 1,97 s**; es la pérdida de capacidad del sistema por cada incremento de carga (U10 p.8).
- **Ordenada:** $0{,}8361$ s sería el tiempo con $x=0$, valor **fuera del rango estudiado** ($0{,}8$–$1{,}4$): solo sirve como constante de la recta (U10 p.10-11).

**d)** $r^2=0{,}9986$ → el modelo lineal **explica el 99,86 %** de la variabilidad del tiempo de respuesta; queda sin explicar 0,14 % (calidad: **muy buena**, Guía p.51).

**e)** $H_0:\beta=0$ ; $H_1:\beta\neq0$ ; $\alpha=0{,}05$ ; $\nu=8$.
$S_E^2=\dfrac{1{,}35025-0{,}68425^2/0{,}34725}{8}=0{,}000243$ ; $S_E=0{,}0156$ s ;
$t=\dfrac{1{,}9705}{0{,}0156}\sqrt{0{,}34725}=74{,}42$ ; $t_c=2{,}31$ (tabla Nº 2, $\nu=8$, $NC=0{,}95$; exacto $2{,}306$).
$\lvert t\rvert=74{,}42\ge2{,}31$ → **se rechaza $H_0$**: existe relación lineal significativa.

**f)** $\hat y\le2{,}75\Rightarrow x\le\dfrac{2{,}75-0{,}8361}{1{,}9705}=0{,}9713$ → **≈ 97 solicitudes/segundo** (dentro del rango $80$–$140$).
*Limitaciones (conceptuales, U10 p.3, p.10-11, p.14):* la recta vale **solo en el intervalo estudiado**; $y$ también depende de **otras variables no controladas** (capacidad del hardware, latencia de red, concurrencia de procesos), que el modelo no incluye; $r^2$ alto no prueba causa-efecto por sí solo ([[Correlación no implica causalidad]]), aunque acá las 10 pruebas fueron **controladas** (se varió $x$).

> [!success] Respuesta
> $r=+0{,}9993$ (muy buena, confirma la sospecha) · $\hat y=0{,}8361+1{,}9705x$ · $r^2=99{,}86\,\%$ · $t=74{,}42>2{,}31$ → **se rechaza $\beta=0$** · máximo recomendado $\approx$ **97 solicitudes/s**.

---

## Ejercicio 2 — Caso I: meses sin actualizar e incidentes de seguridad (p.47)

> [!note] ⚠️ Otro título desajustado ("Impacto del Desgaste de la Cuchilla en la Precisión del Corte"): el texto trata de aplicaciones críticas e incidentes de seguridad.

**Datos** ($n=10$): $X$ = meses sin actualización mayor $=10;\,25;\,40;\,55;\,70;\,85;\,100;\,115;\,130;\,145$ · $Y$ = incidentes promedio por mes $=0{,}08;\,0{,}12;\,0{,}15;\,0{,}18;\,0{,}22;\,0{,}25;\,0{,}28;\,0{,}31;\,0{,}34;\,0{,}38$.

**Resolución**

$\sum x=775$; $\sum y=2{,}31$; $\sum xy=219{,}3$; $\sum x^2=78\,625$; $\sum y^2=0{,}6211$; $\bar x=77{,}5$; $\bar y=0{,}231$.
$S_{xx}=18\,562{,}5$ ; $S_{yy}=0{,}08749$ ; $S_{xy}=40{,}275$.

**a)** Dispersión: puntos con **tendencia ascendente casi recta** de $(10;\,0{,}08)$ a $(145;\,0{,}38)$ (a más meses sin actualizar, más incidentes).

**b)** $r=\dfrac{40{,}275}{\sqrt{18\,562{,}5\cdot0{,}08749}}=\mathbf{+0{,}9994}$ → correlación lineal **positiva, muy buena** (casi perfecta).

**c)** $b=\dfrac{40{,}275}{18\,562{,}5}=0{,}002170$ ; $a=0{,}231-0{,}002170\cdot77{,}5=0{,}0628$ ⟹ $\boxed{\hat y=0{,}0628+0{,}00217\,x}$.
- **Pendiente:** por **cada mes más** sin actualizar, el promedio de incidentes reportados por mes **aumenta 0,00217** (≈ 0,022 por cada 10 meses).
- **Ordenada:** $0{,}0628$ incidentes/mes con $x=0$ (recién actualizada; $x=0$ está fuera del rango $10$–$145$).

**d)** $r^2=0{,}9988$ → **99,88 %** de la variabilidad de los incidentes es explicada por los meses de operación sin actualizar (muy bueno).

**e)** $H_0:\beta=0$ ; $H_1:\beta\neq0$ ; $\alpha=0{,}05$ ; $\nu=8$ ; $t_c=2{,}31$.
$S_E=0{,}00363$ ; $t=\dfrac{0{,}002170}{0{,}00363}\sqrt{18\,562{,}5}=81{,}42\ge2{,}31$ → **se rechaza $H_0$**: relación lineal significativa.

**f)** $0{,}0628+0{,}00217\,x\le0{,}30\Rightarrow x\le\dfrac{0{,}30-0{,}0628}{0{,}00217}=109{,}3$ → **≈ 109 meses** (≈ 9 años), valor **dentro del rango observado** ($10$–$145$).
*Uso para el plan de actualización:* programar la actualización mayor **antes de ≈ 109 meses de operación** (con margen, para no llegar justo al límite de 0,30 incidentes/mes), priorizando las aplicaciones que ya se acercan a ese tiempo.

> [!success] Respuesta
> $r=+0{,}9994$ · $\hat y=0{,}0628+0{,}00217x$ · $r^2=99{,}88\,\%$ · $t=81{,}42>2{,}31$ → **se rechaza $\beta=0$** · incidentes $\le0{,}30$ si **$x\le109$ meses**.

---

## Conclusión Caso I (p.48)

> [!example] Informe a la Dirección de TI (con los datos de la Guía)
> **Contexto (TP2, datos del Caso I):** las solicitudes registradas en 12 periodos tienen $\bar x=34{,}42$ solicitudes/s, **fuera** de la especificación $15\pm5$ (10 a 20): el servidor opera **por encima de su carga de diseño**. El tiempo de respuesta de 10 transacciones tiene $\bar x=2{,}80$ s y $S=0{,}52$ s frente a $3\pm0{,}5$ s: la media está **dentro**, pero la dispersión supera 0,5 s y hay transacciones de 3,6 y 3,7 s fuera de especificación.
> **Regresión (TP9):**
> 1. **Carga ↔ tiempo de respuesta:** relación lineal **muy fuerte y significativa** ($r=+0{,}9993$; $\hat y=0{,}8361+1{,}9705x$; $t=74{,}42>2{,}31$). Cada 100 solicitudes/s adicionales suman ≈ 1,97 s de respuesta; para $\le2{,}75$ s conviene limitar la carga a **≈ 97 solicitudes/s**. Como las pruebas fueron controladas, la carga es una **causa creíble** de la latencia.
> 2. **Antigüedad sin actualizar ↔ incidentes de seguridad:** relación lineal **muy fuerte y significativa** ($r=+0{,}9994$; $t=81{,}42>2{,}31$): +0,00217 incidentes/mes por cada mes sin actualizar; para $\le0{,}30$ incidentes/mes, actualizar antes de **≈ 109 meses**. Al ser datos de observación entre aplicaciones, es **asociación**, no prueba de causa (U10 p.14).
> **Recomendaciones:** (i) intervenir el balanceo de carga para mantener el servidor dentro del rango en que se probó el modelo; (ii) fijar un **plan de actualizaciones** por antigüedad; (iii) controlar la **variabilidad** (no solo la media) del tiempo de respuesta; (iv) usar las rectas **solo dentro de los rangos estudiados** y completarlas con más variables (hardware, red, concurrencia).

> [!warning] ⚠️ Rangos distintos
> El ensayo del Ejercicio 1 se hizo con $80$–$140$ solicitudes/s, mientras que los 12 periodos de monitoreo del TP2 (Caso I) registran $24$–$40$ solicitudes/s. Aplicar el modelo a la carga habitual sería **extrapolar**. La Guía no aclara si las unidades son comparables (otro punto para el docente). La conclusión de la Guía pide integrar "los temas desarrollados": las partes de TP3-TP8 se resuelven en sus propias notas.

---

## Ejercicio 3 — Desempeño en calidad (semanas empleadas y lotes inspeccionados) (p.48)

**Datos** ($n=6$): $x$ (semanas) $=2;\,7;\,9;\,1;\,5;\,12$ · $y$ (lotes) $=13;\,21;\,23;\,14;\,15;\,21$.

**Resolución**

$\sum x=36$; $\sum y=107$; $\sum xy=721$; $\sum x^2=304$; $\sum y^2=2001$; $\bar x=6$; $\bar y=17{,}8333$.
$S_{xx}=304-\tfrac{36^2}{6}=88$ ; $S_{yy}=2001-\tfrac{107^2}{6}=92{,}8333$ ; $S_{xy}=721-\tfrac{36\cdot107}{6}=79$.

**a)** Dispersión: 6 puntos con **tendencia creciente** (de $(1;\,14)$ a $(12;\,21)$), con cierta dispersión alrededor de la recta.

**b)** $b=\dfrac{79}{88}=0{,}8977$ ; $a=17{,}8333-0{,}8977\cdot6=12{,}4470$ ⟹ $\boxed{\hat y=12{,}4470+0{,}8977\,x}$.

**c)** $x=8$: $\hat y=12{,}4470+0{,}8977\cdot8=19{,}63$ → **≈ 20 lotes** por semana (8 está dentro del rango $1$–$12$).

**d)** $r=\dfrac{79}{\sqrt{88\cdot92{,}8333}}=\mathbf{+0{,}8740}$ → correlación **positiva**; $\lvert r\rvert$ entre 0,80 y 0,90 → ajuste **bueno**.

**e)** $r^2=0{,}7640$ → el modelo lineal explica el **76,40 %** de la variación total (64 %–81 %: bueno).

**f)** $H_0:\beta=0$ ; $H_1:\beta<0$ ; $\alpha=0{,}05$ ; $\nu=4$ ; cola izquierda: se rechaza si $t\le-t_c$.
$S_E^2=\dfrac{92{,}8333-79^2/88}{4}=5{,}478$ ; $S_E=2{,}3406$ ; $t=\dfrac{0{,}8977}{2{,}3406}\sqrt{88}=3{,}60$ ; $t_c=2{,}13$ (tabla Nº 2, $\nu=4$, $NC=0{,}90$).
$t=+3{,}60>-2{,}13$ → **no se rechaza $H_0$**: la muestra **no** respalda una pendiente negativa (la pendiente estimada es positiva).

> [!success] Respuesta
> $\hat y=12{,}4470+0{,}8977x$ · $\hat y(8)\approx19{,}63$ lotes · $r=+0{,}8740$ (bueno) · $r^2=76{,}40\,\%$ · $t=+3{,}60$; $t_c=-2{,}13$ → **no se rechaza** $\beta=0$ frente a $\beta<0$.

---

## Problemas complementarios

### Complementario 1 — Trabajos de cómputo y tiempo de CPU (p.48)

**Datos** ($n=5$): $x=1;2;3;4;5$ · $y=2;5;4;9;10$.
$\sum x=15$; $\sum y=30$; $\sum xy=110$; $\sum x^2=55$; $\sum y^2=226$; $\bar x=3$; $\bar y=6$. $S_{xx}=10$; $S_{yy}=46$; $S_{xy}=20$.

- **a)** Dispersión: 5 puntos crecientes, con un leve desvío en $x=3$ ($y=4$).
- **b)** $b=\dfrac{20}{10}=2$ ; $a=6-2\cdot3=0$ ⟹ $\boxed{\hat y=2x}$.
- **c)** $x=3{,}5$: $\hat y=2\cdot3{,}5=\mathbf{7{,}0}$ de tiempo de CPU medio.
- **d)** $r=\dfrac{20}{\sqrt{10\cdot46}}=\mathbf{+0{,}9325}$ → positiva, **muy buena**.
- **e)** $r^2=0{,}8696$ → **86,96 %** de la variación total explicada.
- **f)** $H_0:\beta=0$ ; $H_1:\beta>0$ ; $\alpha=0{,}05$ ; $\nu=3$. $S_E^2=\dfrac{46-20^2/10}{3}=2$ ; $S_E=1{,}4142$ ; $t=\dfrac{2}{1{,}4142}\sqrt{10}=4{,}47$ ; $t_c=2{,}35$ (tabla Nº 2, $\nu=3$, $NC=0{,}90$). $4{,}47\ge2{,}35$ → **se rechaza $H_0$**.

> [!success] Respuesta
> $\hat y=2x$ · $\hat y(3{,}5)=7{,}0$ · $r=0{,}9325$ · $r^2=86{,}96\,\%$ · $t=4{,}47>2{,}35$ → **se rechaza** $\beta=0$.

### Complementario 2 — Velocidad del aire y evaporación de gotas (p.48-49)

**Datos** ($n=10$): $x=20;60;100;140;180;220;260;300;340;380$ cm/s · $y=0{,}18;\,0{,}37;\,0{,}35;\,0{,}78;\,0{,}56;\,0{,}75;\,1{,}18;\,1{,}36;\,1{,}17;\,1{,}65$ mm²/s.
$\sum x=2000$; $\sum y=8{,}35$; $\sum xy=2175{,}4$; $\sum x^2=532\,000$; $\sum y^2=9{,}1097$; $\bar x=200$; $\bar y=0{,}835$. $S_{xx}=132\,000$; $S_{yy}=2{,}13745$; $S_{xy}=505{,}4$.

- **a)** Dispersión: nube creciente, algo más abierta en los valores altos de $x$.
- **b)** $b=\dfrac{505{,}4}{132\,000}=0{,}003829$ ; $a=0{,}835-0{,}003829\cdot200=0{,}0692$ ⟹ $\boxed{\hat y=0{,}0692+0{,}003829\,x}$.
- **c)** $x=190$: $\hat y=0{,}0692+0{,}003829\cdot190=\mathbf{0{,}797}$ mm²/s.
- **d)** $r=\dfrac{505{,}4}{\sqrt{132\,000\cdot2{,}13745}}=\mathbf{0{,}9515}$ ; $r^2=0{,}9053$ → **90,53 %** explicado (muy bueno).
- **e)** $H_0:\beta=0$ ; $H_1:\beta\neq0$ ; $\alpha=0{,}05$ ; $\nu=8$ ; $t_c=2{,}31$. $S_E=0{,}1591$ ; $t=\dfrac{0{,}003829}{0{,}1591}\sqrt{132\,000}=8{,}75\ge2{,}31$ → **se rechaza $H_0$**.

> [!success] Respuesta
> $\hat y=0{,}0692+0{,}003829x$ · $\hat y(190)=0{,}797$ · $r=0{,}9515$, $r^2=90{,}53\,\%$ · $t=8{,}75>2{,}31$ → **se rechaza** $\beta=0$.

### Complementario 3 — Distancia y tiempo de entrega de embarques (p.49)

**Datos** ($n=10$): $x$ (km) $=825;215;1070;550;480;920;1350;325;670;1215$ · $y$ (días) $=3{,}5;1;4;2;1;3;4{,}5;1{,}5;3;5$.
$\sum x=7620$; $\sum y=28{,}5$; $\sum xy=26\,370$; $\sum x^2=7\,104\,300$; $\sum y^2=99{,}75$; $\bar x=762$; $\bar y=2{,}85$. $S_{xx}=1\,297\,860$; $S_{yy}=18{,}525$; $S_{xy}=4653$.

- **a)** Dispersión: nube creciente (de $(215;\,1)$ a $(1350;\,4{,}5)$).
- **b)** $b=\dfrac{4653}{1\,297\,860}=0{,}003585$ ; $a=2{,}85-0{,}003585\cdot762=0{,}1181$ ⟹ $\boxed{\hat y=0{,}1181+0{,}003585\,x}$.
- **c)** $x=1000$: $\hat y=0{,}1181+3{,}585=\mathbf{3{,}70}$ días.
  **¿Sirve para 2500 km?** **No es recomendable**: 2500 km está **fuera del rango observado** ($215$–$1350$ km) y las predicciones solo valen dentro del intervalo estudiado (U10 p.10-11). (Aplicar la fórmula daría $\hat y\approx9{,}08$ días, pero sería **extrapolar**.)
- **d)** $r=\dfrac{4653}{\sqrt{1\,297\,860\cdot18{,}525}}=\mathbf{0{,}9489}$ ; $r^2=0{,}9005$ → **90,05 %** explicado (muy bueno).
- **e)** $H_0:\beta=0$ ; $H_1:\beta\neq0$ ; $\alpha=0{,}05$ ; $\nu=8$ ; $t_c=2{,}31$. $S_E=0{,}4800$ ; $t=\dfrac{0{,}003585}{0{,}4800}\sqrt{1\,297\,860}=8{,}51\ge2{,}31$ → **se rechaza $H_0$**.

> [!success] Respuesta
> $\hat y=0{,}1181+0{,}003585x$ · $\hat y(1000)=3{,}70$ días · para 2500 km no (extrapolación) · $r=0{,}9489$, $r^2=90{,}05\,\%$ · $t=8{,}51>2{,}31$ → **se rechaza** $\beta=0$.

### Complementario 4 — Semanas de experiencia y rechazos (p.49)

> [!note] ⚠️ El encabezado de la tabla dice "Semanas de experiencia (x) **km**": es un error de tipeo (las unidades son semanas).

**Datos** ($n=12$): $x=7;9;6;14;8;12;10;4;2;11;1;8$ · $y=26;20;28;16;23;18;24;26;38;22;32;25$.
$\sum x=92$; $\sum y=298$; $\sum xy=2048$; $\sum x^2=876$; $\sum y^2=7798$; $\bar x=7{,}6667$; $\bar y=24{,}8333$. $S_{xx}=170{,}667$; $S_{yy}=397{,}667$; $S_{xy}=-236{,}667$.

- **a)** Dispersión: nube **decreciente** (a más semanas de experiencia, menos rechazos).
- **b)** $b=\dfrac{-236{,}667}{170{,}667}=-1{,}3867$ ; $a=24{,}8333+1{,}3867\cdot7{,}6667=35{,}4648$ ⟹ $\boxed{\hat y=35{,}4648-1{,}3867\,x}$.
  Gráfico de la recta sobre la dispersión: se unen dos puntos, por ejemplo $(1;\,34{,}08)$ y $(14;\,16{,}05)$.
- **c)** $x=3$: $\hat y=35{,}4648-1{,}3867\cdot3=\mathbf{31{,}30}$ → **≈ 31 componentes rechazados**.
- **d)** $r=\dfrac{-236{,}667}{\sqrt{170{,}667\cdot397{,}667}}=\mathbf{-0{,}9085}$ ; $r^2=0{,}8253$ → **82,53 %** explicado (correlación negativa, muy buena).
- **e)** $H_0:\beta=0$ ; $H_1:\beta\neq0$ ; $\alpha=0{,}05$ ; $\nu=10$ ; $t_c=2{,}23$. $S_E=2{,}6358$ ; $t=\dfrac{-1{,}3867}{2{,}6358}\sqrt{170{,}667}=-6{,}87$ ; $\lvert t\rvert=6{,}87\ge2{,}23$ → **se rechaza $H_0$**: la pendiente poblacional es distinta de cero.

> [!success] Respuesta
> $\hat y=35{,}4648-1{,}3867x$ · $\hat y(3)\approx31{,}30$ · $r=-0{,}9085$, $r^2=82{,}53\,\%$ · $t=-6{,}87$, $\lvert t\rvert>2{,}23$ → **se rechaza** $\beta=0$.

### Complementario 5 — Horas de estudio y calificación (p.49-50)

**Datos** ($n=8$): $x=20;16;34;23;27;32;18;22$ · $y=64;61;84;70;88;92;72;77$.
$\sum x=192$; $\sum y=608$; $\sum xy=15\,032$; $\sum x^2=4902$; $\sum y^2=47\,094$; $\bar x=24$; $\bar y=76$. $S_{xx}=294$; $S_{yy}=886$; $S_{xy}=440$.

- **a)** Dispersión: nube creciente (más horas, mayor calificación).
- **b)** $b=\dfrac{440}{294}=1{,}4966$ ; $a=76-1{,}4966\cdot24=40{,}0816$ ⟹ $\boxed{\hat y=40{,}0816+1{,}4966\,x}$.
- **c)** $x=30$: $\hat y=40{,}0816+44{,}898=\mathbf{84{,}98}$ → **≈ 85 puntos**.
- **d)** $r=\dfrac{440}{\sqrt{294\cdot886}}=\mathbf{+0{,}8621}$ → correlación positiva; $0{,}80\le r<0{,}90$ → ajuste **bueno**.
- **e)** $r^2=0{,}7432$ → **74,32 %** de la variación total explicada.
- **f)** $H_0:\beta=0$ ; $H_1:\beta<0$ ; $\alpha=0{,}01$ ; $\nu=6$ ; cola izquierda ($t\le-t_c$). $S_E=6{,}1576$ ; $t=\dfrac{1{,}4966}{6{,}1576}\sqrt{294}=+4{,}17$ ; $t_c=3{,}14$ (tabla Nº 2, $\nu=6$, $NC=0{,}98$ = $t_{0,99}$). $t=+4{,}17>-3{,}14$ → **no se rechaza $H_0$** (los datos muestran pendiente positiva, no negativa).

> [!success] Respuesta
> $\hat y=40{,}0816+1{,}4966x$ · $\hat y(30)\approx85$ puntos · $r=0{,}8621$ (bueno) · $r^2=74{,}32\,\%$ · $t=+4{,}17$ → **no se rechaza** $\beta=0$ frente a $\beta<0$ ($\alpha=0{,}01$).

### Complementario 6 — Diámetro del punto de soldadura y resistencia al corte (p.50)

**Datos** ($n=10$): $x$ (0,001 pulg.) $=190;215;200;230;209;250;215;265;215;250$ · $y$ (lb) $=680;1025;800;1100;780;1030;885;1175;975;1300$.
$\sum x=2239$; $\sum y=9750$; $\sum xy=2\,219\,370$; $\sum x^2=506\,581$; $\sum y^2=9\,836\,800$; $\bar x=223{,}9$; $\bar y=975$. $S_{xx}=5268{,}9$; $S_{yy}=330\,550$; $S_{xy}=36\,345$.

- **a)** Dispersión: nube creciente (soldaduras de mayor diámetro resisten más).
- **b)** $b=\dfrac{36\,345}{5268{,}9}=6{,}8980$ ; $a=975-6{,}8980\cdot223{,}9=-569{,}4676$ ⟹ $\boxed{\hat y=-569{,}4676+6{,}8980\,x}$.
- **c)** ⚠️ **El enunciado dice "diámetro … de 920 lb"** (unidad de fuerza, no de longitud), y $x=920$ (0,001 pulg.) está **muy fuera** del rango $190$–$265$. Se muestran las dos lecturas posibles, **a confirmar con la cátedra**:
  - *Lectura literal* ($x=920$): $\hat y=-569{,}47+6{,}898\cdot920=5776{,}7$ lb → **extrapolación sin sentido** (U10 p.10-11).
  - *Si 920 lb fuera la resistencia* ($y=920$): $x=\dfrac{920+569{,}47}{6{,}898}=215{,}9$ → diámetro ≈ **216** (0,001 pulg.), dentro del rango (no es una predicción de $y$ sobre $x$; es despejar $x$ de la recta).
- **d)** $r=\dfrac{36\,345}{\sqrt{5268{,}9\cdot330\,550}}=\mathbf{+0{,}8709}$ ; $r^2=0{,}7585$ → **75,85 %** explicado (bueno).
- **e)** $H_0:\beta=0$ ; $H_1:\beta>0$ ; $\alpha=0{,}05$ ; $\nu=8$. $S_E=99{,}90$ ; $t=\dfrac{6{,}8980}{99{,}90}\sqrt{5268{,}9}=5{,}01$ ; $t_c=1{,}86$ (tabla Nº 2, $\nu=8$, $NC=0{,}90$). $5{,}01\ge1{,}86$ → **se rechaza $H_0$**.

> [!success] Respuesta
> $\hat y=-569{,}4676+6{,}8980x$ · ítem c) ⚠️ ambiguo (ver arriba) · $r=0{,}8709$, $r^2=75{,}85\,\%$ · $t=5{,}01>1{,}86$ → **se rechaza** $\beta=0$.

> [!note] La numeración de la Guía salta del 6 al **8** (no hay "7"): se mantiene la numeración de la Guía.

### Complementario 8 — Tiempo de extracción y eficiencia (p.50)

**Datos** ($n=10$): $x$ (min) $=27;45;41;19;35;39;19;49;15;31$ · $y$ (%) $=57;64;80;46;62;72;52;77;57;68$.
$\sum x=320$; $\sum y=635$; $\sum xy=21\,275$; $\sum x^2=11\,490$; $\sum y^2=41\,395$; $\bar x=32$; $\bar y=63{,}5$. $S_{xx}=1250$; $S_{yy}=1072{,}5$; $S_{xy}=955$.

- **a)** Dispersión: nube creciente (más tiempo, mayor eficiencia).
- **b)** $b=\dfrac{955}{1250}=0{,}7640$ ; $a=63{,}5-0{,}7640\cdot32=39{,}0520$ ⟹ $\boxed{\hat y=39{,}0520+0{,}7640\,x}$.
- **c)** $x=220$ min: $\hat y=39{,}052+0{,}764\cdot220=207{,}13\ \%$ → **resultado imposible** (una eficiencia no puede superar 100 %): 220 min está **muy fuera del rango** ($15$–$49$ min), así que la recta **no puede usarse** para esa predicción (U10 p.10-11).
- **d)** $r=\dfrac{955}{\sqrt{1250\cdot1072{,}5}}=\mathbf{+0{,}8248}$ ; $r^2=0{,}6803$ → **68,03 %** explicado (bueno).
- **e)** $H_0:\beta=0$ ; $H_1:\beta\neq0$ ; $\alpha=0{,}01$ ; $\nu=8$ ; $t_c=3{,}36$ (tabla Nº 2, $NC=0{,}99$). $S_E=6{,}5468$ ; $t=\dfrac{0{,}7640}{6{,}5468}\sqrt{1250}=4{,}13$ ; $4{,}13\ge3{,}36$ → **se rechaza $H_0$** (al 1 %).

> [!success] Respuesta
> $\hat y=39{,}0520+0{,}7640x$ · $\hat y(220)=207\,\%$ ⟹ **no válido** (extrapolación) · $r=0{,}8248$, $r^2=68{,}03\,\%$ · $t=4{,}13>3{,}36$ → **se rechaza** $\beta=0$.

---

## Problema Integrador (Unidades 7, 8 y 9) (p.52)

> [!note] El título dice "Unidades 7, 8 y 9" pero el ítem 1 es de **regresión y correlación** (U10) y el ítem 2 es de **estimación y prueba de hipótesis** (U8-U9).

### Integrador 1 — Rendimiento, concentración y temperatura

**Datos** ($n=7$ lotes): concentración (g/L) $=13{,}54;\,14{,}31;\,14{,}39;\,14{,}52;\,14{,}59;\,14{,}70;\,15{,}37$ · rendimiento (%) $=26;44;15;23;16;39;54$ · temperatura (°C) $=250;140;400;270;330;210;100$.

**Resolución**

| | $\sum x$ | $\sum x^2$ | $\sum xy$ | $S_{xx}$ | $S_{xy}$ |
|---|:--:|:--:|:--:|:--:|:--:|
| $x$ = concentración | $101{,}42$ | $1471{,}21$ | $3168{,}21$ | $1{,}7743$ | $24{,}19$ |
| $x$ = temperatura | $1700$ | $478\,000$ | $43\,740$ | $65\,142{,}86$ | $-8960$ |

Común: $\sum y=217$; $\sum y^2=8059$; $\bar y=31$; $S_{yy}=8059-\tfrac{217^2}{7}=1332$.

**a)** $r_{\text{conc}}=\dfrac{24{,}19}{\sqrt{1{,}7743\cdot1332}}=+0{,}4976$ ; $r_{\text{temp}}=\dfrac{-8960}{\sqrt{65\,142{,}86\cdot1332}}=-0{,}9619$.
El rendimiento se correlaciona **más** con la **temperatura** ($\lvert-0{,}9619\rvert>\lvert0{,}4976\rvert$), y de forma **inversa** (a mayor temperatura, menor rendimiento).

**b)** Con la temperatura: $\lvert r\rvert=0{,}9619\ge0{,}90$ → ajuste **muy bueno** (cuadro p.51); $r^2=0{,}9252$ → el modelo lineal explica el **92,52 %** de la variación total del rendimiento. *(Con la concentración: $r^2=0{,}2476$, "muy malo".)*

**c)** $b=\dfrac{-8960}{65\,142{,}86}=-0{,}1375$ ; $a=31+0{,}1375\cdot242{,}857=64{,}4035$ ⟹ $\boxed{\hat y=64{,}4035-0{,}1375\,T}$ (rendimiento en % y $T$ en °C): cada **°C más** baja el rendimiento ≈ 0,14 puntos porcentuales.

**d)** $S_{xy}$(concentración, rendimiento) $=+24{,}19>0$ → la **covarianza es positiva** (misma dirección que $r=+0{,}4976$; covarianza $=S_{xy}/n=3{,}456$).

**e)** $H_0:\beta=0$ ; $H_1:\beta\neq0$ ; $\alpha=0{,}05$ ; $\nu=5$ ; $t_c=2{,}57$ (tabla Nº 2, $NC=0{,}95$).
$S_E^2=\dfrac{1332-8960^2/65\,142{,}86}{5}=19{,}92$ ; $S_E=4{,}4633$ ; $t=\dfrac{-0{,}1375}{4{,}4633}\sqrt{65\,142{,}86}=-7{,}87$ ; $\lvert t\rvert=7{,}87\ge2{,}57$ → **se rechaza $H_0$**: la pendiente es distinta de cero (la ingeniera puede afirmar que existe relación lineal).

**f)** $T=300$: $\hat y=64{,}4035-0{,}1375\cdot300=\mathbf{23{,}14\,\%}$ (300 °C está dentro del rango $100$–$400$ °C, así que es una predicción válida). ⚠️ El enunciado dice "temperatura de la **habitación**": se interpreta como la temperatura del proceso/reactor.

> [!success] Respuesta
> a) mayor correlación con la **temperatura** ($r=-0{,}9619$; con concentración $r=+0{,}4976$) · b) **muy bueno**, **92,52 %** · c) $\hat y=64{,}4035-0{,}1375T$ · d) covarianza **positiva** · e) $t=-7{,}87$, $\lvert t\rvert>2{,}57$ → **se rechaza** $\beta=0$ · f) $\hat y(300)\approx23{,}14\,\%$.

### Integrador 2 — Consumo de detergentes sólidos

**Datos** ($n=36$ días): $\bar x=45{,}80$ kg; $Me=45{,}50$; $Mo=45{,}20$; **variancia $=256$** (se toma como $S_x^2$ de la muestra; $S_x=16$ kg).
Como $n\ge30$ es **muestra grande**: se usa **$z$** y **$S_x$ sin corrección** (U8 p.4 y p.6; U9 p.8). Error estándar: $\dfrac{S_x}{\sqrt n}=\dfrac{16}{6}=2{,}6667$.

**a) IC para $\mu$ con $NC=90\,\%$** ($z_1=1{,}645$, U8 p.6; tabla Nº 1: área $0{,}45$):
$$\bar x\pm z_1\frac{S_x}{\sqrt n}=45{,}80\pm1{,}645\cdot2{,}6667=45{,}80\pm4{,}39\ \Rightarrow\ P(41{,}41\le\mu\le50{,}19)=0{,}90$$
Error máximo de la estimación: $4{,}39$ kg.

**b) Tamaño de muestra** con tolerancia del $10\,\%$ de la media y $NC=90\,\%$ (U8 p.15; "$d$ como porcentaje de la media", U1):
$d=0{,}10\cdot45{,}80=4{,}58$ ; $n=\dfrac{z_1^2S_x^2}{d^2}=\dfrac{1{,}645^2\cdot256}{4{,}58^2}=33{,}02\to\mathbf{n=34}$ (se redondea hacia arriba). La muestra de 36 días **ya alcanza**.

**c) Prueba de hipótesis** (6 pasos, U9 p.3-5): el consumo "ha aumentado" respecto del histórico de $41$ kg.
1. $H_0:\mu=41$ kg.
2. $H_1:\mu>41$ kg → **unilateral derecha**.
3. $n=36\ge30$ → **Normal $z$**; $\bar x=45{,}80$; $S_x=16$.
4. $z_1=\dfrac{45{,}80-41}{16/\sqrt{36}}=\dfrac{4{,}80}{2{,}6667}=1{,}80$.
5. Se interpreta "nivel de significancia del 95 %" como **$\alpha=0{,}05$** (⚠️ ver abajo): $z_c=1{,}645$ (área $0{,}45$ en tabla Nº 1).
6. $z_1=1{,}80\ge1{,}645$ → **se rechaza $H_0$**.
*Valor $p$* (U9 p.13-15): $p=P(Z\ge1{,}80)=0{,}5-0{,}4641=0{,}0359<0{,}05$ → misma decisión. *Coherencia con a):* el límite inferior del IC al 90 % ($41{,}41$) queda por encima de $41$.

> [!warning] ⚠️ A confirmar con la cátedra
> - "Nivel de significancia del **95 %**" mezcla dos conceptos: la U9 define $\alpha$ (0,05) como **nivel de significación** y el 95 % como **nivel de confianza**. Se tomó $\alpha=0{,}05$.
> - La "variancia $=256$" figura **en kg** (debería ser kg²) y no aclara si es $S_x^2$ o $\sigma^2$. Se tomó como $S_x^2$ (resumen de la muestra). Si se corrigiera ($S_c^2=256\cdot\frac{36}{35}$, $S_c=16{,}23$) el IC sería $[41{,}35;\ 50{,}25]$ y $z_1=1{,}77$: **mismas conclusiones**, pero la cátedra indica **no corregir con $n\ge30$** (U8 p.4).

> [!success] Respuesta
> a) $IC_{90\%}=[41{,}41;\ 50{,}19]$ kg · b) $n=34$ · c) $z_1=1{,}80\ge z_c=1{,}645$ → **se rechaza $H_0$**: hay evidencia (con $\alpha=0{,}05$) de que el consumo **aumentó** respecto de 41 kg.

---

## Problema Integrador Final (p.53) — Carlos y el rendimiento de los lotes

**Datos (ojiva de $F_i$ vs. $VL_i$):** $VL_i=66;\,67{,}5;\,69;\,70{,}5;\,72;\,73{,}5$ ↔ $F_i=2;\,10;\,29;\,46;\,55;\,58$.

**Cómo se lee la ojiva** (U2 p.10): cada valor de $F_i$ es la frecuencia acumulada **hasta el final de esa clase** (el punto se ubica sobre el $VL_i$ de la clase). Entonces $n=58$ lotes, 6 clases de amplitud $c=1{,}5$ y la variable (rendimiento %) es **continua**, así que $VL_i=LI_i$. ⚠️ El gráfico no muestra el límite superior de la última clase: se supone $75$ (misma amplitud). Tabla reconstruida ($f_i=F_i-F_{i-1}$; $X_i$ = marca de clase, U2 p.16):

| Clase $[VL_i;\ VL_{i+1})$ | $f_i$ | $F_i(-)$ | $X_i$ | $h_i\%$ | $H_i\%$ | $X_if_i$ | $X_i^2f_i$ |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| 66 – 67,5 | 2 | 2 | 66,75 | 3,45 | 3,45 | 133,50 | 8911,13 |
| 67,5 – 69 | 8 | 10 | 68,25 | 13,79 | 17,24 | 546,00 | 37 264,50 |
| 69 – 70,5 | 19 | 29 | 69,75 | 32,76 | 50,00 | 1325,25 | 92 436,19 |
| 70,5 – 72 | 17 | 46 | 71,25 | 29,31 | 79,31 | 1211,25 | 86 303,44 |
| 72 – 73,5 | 9 | 55 | 72,75 | 15,52 | 94,83 | 654,75 | 47 633,06 |
| 73,5 – 75 | 3 | 58 | 74,25 | 5,17 | 100 | 222,75 | 16 539,19 |
| **Total** | **58** | | | 100 | | **4093,50** | **289 085,63** |

$\bar x=\dfrac{4093{,}5}{58}=70{,}5776\ \%$ ; $S^2=\dfrac{289\,085{,}63}{58}-70{,}5776^2=3{,}0392$ ; $S=1{,}7433\ \%$ (divisor $n$, U2 p.19-21). $Me=69+1{,}5\cdot\dfrac{29-10}{19}=70{,}5$ (U2 p.17).

### a) Lotes para cada cliente

- **Cliente 1 (rendimiento $<69\,\%$):** $69$ es límite de clase ⟹ $F(69)=\mathbf{10}$ lotes.
- **Cliente 2 (rendimiento $\ge70\,\%$):** $70$ **cae dentro** de la clase $[69;70{,}5)$ (19 lotes). Se **interpola linealmente en la ojiva** (los datos se reparten uniformemente en la clase): lotes en $[70;70{,}5)\approx19\cdot\dfrac{0{,}5}{1{,}5}=6{,}33$; más $17+9+3=29$ ⟹ $6{,}33+29\approx\mathbf{35}$ lotes. (Equivale a $58-F(70)=58-[10+19\cdot\tfrac{1}{1{,}5}]=35{,}3$.)

> [!warning] ⚠️ Aproximación
> Con solo la ojiva no se conocen los datos individuales: "≥ 70 %" **no es un límite de clase**, por eso es una **estimación por interpolación**. Con los datos originales el número podría diferir en 1 o 2 lotes. Los dos grupos **no se superponen** ($10+35=45\le58$).

> [!success] Respuesta a)
> **10 lotes** para el cliente que compra con rendimiento $<69\,\%$ y **≈ 35 lotes** para el que compra $\ge70\,\%$.

### b) Producción frente a la especificación $72\pm1{,}5\,\%$ ($\bar x\pm S$)

Especificación: media objetivo **72 %** con dispersión de $\pm1{,}5$; es decir, $[70{,}5;\ 73{,}5]$. La producción actual es $\bar x\pm S=70{,}58\pm1{,}74\,\%$ ($CV=2{,}47\,\%$).
- **Centrado:** $\bar x=70{,}58<72$ → la media está **1,42 puntos por debajo** del objetivo.
- **Variabilidad:** $S=1{,}74>1{,}5$ → la dispersión **supera** la tolerada.
- **Dentro de $[70{,}5;\ 73{,}5]$** (son límites de clase, lectura exacta): $F(73{,}5)-F(70{,}5)=55-29=26$ lotes ⟹ $\dfrac{26}{58}=44{,}8\,\%$; el $50{,}0\,\%$ ($29$) está **por debajo de $70{,}5$** y $5{,}2\,\%$ ($3$) por encima de $73{,}5$.

> [!success] Respuesta b)
> **No cumple** la especificación: la producción está **descentrada hacia abajo** (70,58 frente a 72) y es **más dispersa** de lo permitido ($S=1{,}74>1{,}5$); solo el **44,8 %** de los lotes cae en $[70{,}5;\ 73{,}5]$.

### c) $P(\text{rendimiento}<69\ \text{o}\ \ge72)$

- $A$: rendimiento $<69$ → $F(69)=10$ lotes ; $B$: rendimiento $\ge72$ → $58-F(72)=58-46=12$ lotes.
- $A$ y $B$ son **mutuamente excluyentes** ($A\cap B=\varnothing$) ⟹ regla de la adición ([[Tipos de eventos]]):
$$P(A\cup B)=P(A)+P(B)=\frac{10}{58}+\frac{12}{58}=\frac{22}{58}=\mathbf{0{,}3793}$$
- **Concepto de probabilidad:** se elige **un lote entre 58** y se cuentan casos favorables sobre casos posibles ⟹ **definición clásica** (Laplace, $P=h/n$, con lotes equiprobables; U3 p.6). Numéricamente coincide con la **frecuencia relativa** observada ($f/n$, U3 p.7). ⚠️ El material no indica cuál de las dos espera la cátedra como "el concepto".
- **¿Cumplen la ley (condición) de cierre?** **No.** La condición de cierre exige que la suma de las probabilidades de **todo el campo de variación** sea $1$ (U4 p.5). Acá $P(A)+P(B)=0{,}3793\ne1$: faltan los lotes con $69\le$ rendimiento $<72$ ($36$ lotes, $P=0{,}6207$); con ese tercer suceso las probabilidades suman $1$.

> [!success] Respuesta c)
> $P=\dfrac{22}{58}=0{,}3793$ ; concepto **clásico** (o frecuencial, a confirmar) ; **no cumplen el cierre** porque $0{,}3793\neq1$ (los sucesos no cubren todo el campo de variación).

### d) Cómo estimar el promedio poblacional (tipos de estimación, U8)

- **Puntual** (un solo valor): $\hat\mu=\bar x=\mathbf{70{,}58\,\%}$. Es **insesgado** (U8 p.4); la $Me=70{,}5$ y la $Mo=70{,}27$ también podrían usarse pero son estimadores **sesgados** de $\mu$.
- **Por intervalo de confianza:** $n=58\ge30$ → muestra grande, $\sigma$ desconocida: $\bar x\pm z_1\dfrac{S_x}{\sqrt n}$ (U8 p.6; tabla U7-8). El $NC$ lo fija quien encarga el estudio; con $NC=95\,\%$ ($z_1=1{,}96$):
$$70{,}58\pm1{,}96\cdot\frac{1{,}7433}{\sqrt{58}}=70{,}58\pm0{,}45\ \Rightarrow\ P(70{,}13\le\mu\le71{,}03)=0{,}95$$
  (con $NC=90\,\%$: $[70{,}20;\ 70{,}95]$; con $99\,\%$: $[69{,}99;\ 71{,}17]$). A mayor $NC$, mayor amplitud y menor precisión (U8 p.7).
- Además, podría calcularse el **tamaño de muestra** necesario para una tolerancia dada ([[Tamaño de muestra para la media]]).

> [!success] Respuesta d)
> Carlos pudo responder con una **estimación puntual** ($\bar x=70{,}58\,\%$) y/o una **estimación por intervalo** (p. ej. $IC_{95\%}=[70{,}13;\ 71{,}03]$), que informa además el error (0,45) y la confianza.

### e) ¿Está disminuyendo el rendimiento histórico $\mu=68\,\%$? ($\alpha=0{,}05$)

1. $H_0:\mu=68\,\%$.
2. $H_1:\mu<68\,\%$ → **unilateral izquierda** (Carlos sospecha una disminución).
3. $n=58\ge30$ → **Normal $z$**; $\bar x=70{,}58$; $S_x=1{,}7433$.
4. $z_1=\dfrac{70{,}58-68}{1{,}7433/\sqrt{58}}=\dfrac{2{,}58}{0{,}2289}=+11{,}26$.
5. $\alpha=0{,}05$ unilateral izquierda → $z_c=-1{,}645$ (U9 p.5).
6. $z_1=+11{,}26>-1{,}645$ → **no se rechaza $H_0$** (el estadístico no cae en la zona de rechazo de la cola izquierda).

> [!success] Respuesta e)
> **No hay evidencia** (con $\alpha=0{,}05$) de que el rendimiento promedio esté **disminuyendo**: la media muestral ($70{,}58$) está **por encima** de 68 (si algo, la diferencia indica un valor mayor). "No rechazar $H_0$" **no equivale a aceptar** que $\mu=68$ (U9 p.6).

### Anexo — ítems del Modelo de examen final de la cátedra que **no** están en la Guía

> [!note] ⚠️ La Guía (p.53) solo trae los ítems a) a e). El **Modelo de examen final** de la cátedra (`Modelofinal-cATEDRA.docx`) agrega los siguientes con los mismos datos de la ojiva; se resuelven como práctica, sin respuesta oficial en el material.

- **Q2 menor que 70,5:** $n/2=29$ → clase $[69;70{,}5)$ ($F_i=29\ge29$). $Me=69+1{,}5\cdot\dfrac{29-10}{19}=\mathbf{70{,}5}$. Como la especificación pide $Q_2<70{,}5$ y $Q_2=70{,}5$ (no es menor): **NO cumple** (queda exactamente en el límite). ⚠️ Es un caso de borde: conviene dejar planteada la consulta.
- **Tiempo de producción** ($N(\mu=9;\ \sigma=1{,}2)$ h; tiempo normal $\le8$ h): $z=\dfrac{8-9}{1{,}2}=-0{,}83$ ; $A(0{,}83)=0{,}2967$ (tabla Nº 1) ⟹ $P(X\le8)=0{,}5-0{,}2967=\mathbf{0{,}2033}$ → **≈ 20,3 %** de los lotes en tiempo normal.
- **Controladores** (94 circuitos; fallan 8 de cada 125 por año): tasa anual por circuito $8/125=0{,}064$ ⟹ $\lambda_{\text{año}}=94\cdot0{,}064=6{,}016$ ; para **un trimestre** (proporcionalidad de $\lambda$, U5-6 p.11) $\lambda=6{,}016\cdot\tfrac14=1{,}504$ ⟹ $P(X\ge1)=1-e^{-1{,}504}=\mathbf{0{,}7778}$. Condiciones de **Poisson**: sucesos independientes, probabilidad constante y proporcional al intervalo (U5-6 p.8). $E(X)=V(X)=\lambda=1{,}504$. ⚠️ El modelo (Poisson vs. binomial con $n=94$, $p=0{,}016$ → $0{,}7804$) no está explicitado en el enunciado.

---

## ✅ Tabla de respuestas

| Ejercicio | Resultado final |
|---|---|
| 1 (Caso I, solicitudes/tiempo) | $\hat y=0{,}8361+1{,}9705x$; $r=+0{,}9993$; $r^2=99{,}86\,\%$; $t=74{,}42>2{,}31$ → rechaza $\beta=0$; máx. ≈ 97 solic./s |
| 2 (Caso I, meses/incidentes) | $\hat y=0{,}0628+0{,}00217x$; $r=+0{,}9994$; $r^2=99{,}88\,\%$; $t=81{,}42>2{,}31$ → rechaza; $x\le109$ meses |
| Conclusión Caso I | Informe: carga ↔ latencia y antigüedad ↔ incidentes, ambas relaciones lineales muy fuertes y significativas |
| 3 (calidad) | $\hat y=12{,}4470+0{,}8977x$; $\hat y(8)\approx19{,}63$; $r=0{,}8740$; $r^2=76{,}40\,\%$; $t=3{,}60$ → **no** rechaza ($\beta<0$) |
| Comp. 1 (CPU) | $\hat y=2x$; $\hat y(3{,}5)=7{,}0$; $r=0{,}9325$; $86{,}96\,\%$; $t=4{,}47>2{,}35$ → rechaza |
| Comp. 2 (evaporación) | $\hat y=0{,}0692+0{,}003829x$; $\hat y(190)=0{,}797$; $r=0{,}9515$; $90{,}53\,\%$; $t=8{,}75>2{,}31$ → rechaza |
| Comp. 3 (embarques) | $\hat y=0{,}1181+0{,}003585x$; $\hat y(1000)=3{,}70$; 2500 km: extrapolación; $r=0{,}9489$; $90{,}05\,\%$; $t=8{,}51$ → rechaza |
| Comp. 4 (rechazos) | $\hat y=35{,}4648-1{,}3867x$; $\hat y(3)\approx31{,}30$; $r=-0{,}9085$; $82{,}53\,\%$; $t=-6{,}87$ → rechaza |
| Comp. 5 (estudio) | $\hat y=40{,}0816+1{,}4966x$; $\hat y(30)\approx85$; $r=0{,}8621$; $74{,}32\,\%$; $t=+4{,}17$ → **no** rechaza ($\beta<0$, $\alpha=0{,}01$) |
| Comp. 6 (soldadura) | $\hat y=-569{,}4676+6{,}8980x$; c) ⚠️ ambiguo; $r=0{,}8709$; $75{,}85\,\%$; $t=5{,}01>1{,}86$ → rechaza |
| Comp. 8 (extracción) | $\hat y=39{,}0520+0{,}7640x$; $\hat y(220)=207\,\%$ no válido; $r=0{,}8248$; $68{,}03\,\%$; $t=4{,}13>3{,}36$ → rechaza |
| Integrador 1 | mayor $\lvert r\rvert$ con temperatura ($-0{,}9619$; muy bueno; $92{,}52\,\%$); $\hat y=64{,}4035-0{,}1375T$; cov. $>0$; $t=-7{,}87$ → rechaza; $\hat y(300)=23{,}14\,\%$ |
| Integrador 2 | a) $[41{,}41;\ 50{,}19]$; b) $n=34$; c) $z_1=1{,}80>1{,}645$ → rechaza $H_0$ (consumo aumentó) |
| Integrador Final | a) 10 y ≈ 35 lotes; b) no cumple ($70{,}58\pm1{,}74$ vs 72 ± 1,5; 44,8 % en especificación); c) $22/58=0{,}3793$, no cierra; d) $\bar x=70{,}58$ e $IC_{95\%}=[70{,}13;\ 71{,}03]$; e) $z=+11{,}26$ → no rechaza $H_0$ |

## 🔗 Relacionado

- Unidades: [[Unidad 10 - Regresión y correlación/index|Unidad 10]] · [[Unidad 8 - Estimación de parámetros/index|Unidad 8]] · [[Unidad 9 - Prueba de hipótesis/index|Unidad 9]] · [[Unidad 2 - Estadística descriptiva/index|Unidad 2]]
- Súper Resumen: [[PYE U10 - Regresión y correlación (Súper Resumen)]] · Checklist: [[Preguntas PYE U10]]
- Notas para el integrador: [[Intervalo de confianza para la media (muestra grande)]] · [[Tamaño de muestra para la media]] · [[Estimación puntual y propiedades de los estimadores]] · [[Pasos del test de hipótesis]] · [[Prueba de hipótesis para la media]] · [[Método del valor p]] · [[Frecuencias acumuladas]] · [[Distribución de frecuencias]] · [[Media, mediana y moda]] · [[Medidas de dispersión]] · [[Definiciones de probabilidad]] · [[Proporcionalidad en Poisson]] · [[Manejo de la tabla normal (casos)]]
- [[Formulario PYE]] · [[Guías de ejercicios PYE]] · [[Modelos de examen PYE]]
