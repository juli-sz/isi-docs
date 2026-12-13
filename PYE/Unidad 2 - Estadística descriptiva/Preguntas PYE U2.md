---
tags: [pye-u2, examen]
aliases: [Checklist U2 PYE]
---
# ✅ Checklist U2 — Estadística descriptiva

*Basado en la presentación U2, el [[T-PREGUNTERO.pdf|pregunterio]] (secciones "Distribución de frecuencias" y "Medidas de tendencia central… dispersión"), los TP y los parciales. Las respuestas del pregunterio están en cada nota.*

## Tablas de frecuencias

- [ ] ¿Cuándo se agrupa y cuándo no? (rango < 10, n < 20) → [[Distribución de frecuencias]]
- [ ] Construir una tabla ($f_i$, $h_i$, $h_i\%$, $F_i$, $H_i\%$) y **verificar totales** → [[Distribución de frecuencias]]
- [ ] **Regla de Sturges**, amplitud $c=R/N_i$ (redondeo **arriba**) y **marca de clase** → [[Distribución de frecuencias]]
- [ ] Equiespaciada: relación **inversa** entre $c$ y $N_i$ (pregunterio #5); $c$ a partir de puntos medios (#1, #4, #6) y del rango (#9) → [[Distribución de frecuencias]]
- [ ] **Verdadero límite** continuo vs. discreto → [[Distribución de frecuencias]]
- [ ] Definición de **$F_i$ creciente** y **decreciente** (pregunterio #7, #8) → [[Frecuencias acumuladas]]
- [ ] Ubicar el **intervalo del modo** a partir de $H_i$ (pregunterio #10: 12, 35, 68, 82, 92, 100 → 3.er intervalo) → [[Frecuencias acumuladas]]
- [ ] Interpretar "el % de datos menor que…" con $H_i\%$ → [[Frecuencias acumuladas]]

## Gráficos

- [ ] Elegir el gráfico según el tipo de variable → [[Gráficos de datos]]
- [ ] Diferenciar **histograma** (barras pegadas), **polígono** y **ojiva** → [[Gráficos de datos]]
- [ ] Pasar de **ojiva a tabla** y comparar dos distribuciones → [[Frecuencias acumuladas]]

## Medidas de posición

- [ ] Definir y calcular **media, mediana y moda** (sin agrupar y agrupados) → [[Media, mediana y moda]]
- [ ] ¿Qué medida usar con asimetría o distribución **abierta**? → [[Media, mediana y moda]]
- [ ] Propiedades de la media: $\sum(x_i-\bar x)=0$ y $\sum(x_i-\bar x)^2=\min$ (pregunterio #3, #4, #9) → [[Media, mediana y moda]]
- [ ] Posición de la mediana en el intervalo (pregunterio #5) → [[Media, mediana y moda]]
- [ ] **Cuartiles**: los 3 métodos para datos sin agrupar y la fórmula agrupada (pregunterio #10) → [[Cuartiles, deciles y percentiles]]
- [ ] **Deciles y percentiles**; $R_i$ y $R_q$ → [[Cuartiles, deciles y percentiles]]

## Medidas de dispersión

- [ ] Rango, desvío medio, **varianza** (definición y fórmula de trabajo) y desvío estándar → [[Medidas de dispersión]]
- [ ] Por qué **divisor $n$** y qué cambia con Excel → [[Medidas de dispersión]]
- [ ] **CV**: fórmula, criterio del 20 %, comparación de precisión (pregunterio #2, #11) → [[Coeficiente de variación]]
- [ ] ¿Por qué mayor CV ⟹ **menos preciso**? → [[Coeficiente de variación]]

## Propiedades y estandarización

- [ ] Efecto de $d=x\pm A$, $d=c\,x$, $d=\frac{x-A}{c}$ sobre media, varianza y CV (pregunterio #6, #7, #12, #13, #14, #15) → [[Propiedades de media y varianza]]
- [ ] **Puntaje $z$**: propiedades y comparación de dos valores (pregunterio #8) → [[Variable estandarizada]]

## Asimetría y boxplot

- [ ] Relacionar $\bar x$, $Me$, $Mo$ con el **tipo de asimetría** (pregunterio "Distribución" #2 y "Medidas" #1) → [[Asimetría]]
- [ ] Calcular **Pearson** y **Bowley** y aplicar el criterio $\lvert As\rvert\le0{,}2$ → [[Asimetría]]
- [ ] Dibujar un **boxplot**, calcular los **límites** e identificar **atípicos** → [[Diagrama de cajas y bigotes]]
- [ ] Leer la forma de la distribución en el boxplot → [[Diagrama de cajas y bigotes]]

## Excel

- [ ] Cargar el complemento y obtener el **resumen de estadísticas**; reconocer diferencias con el cálculo a mano → [[Estadística descriptiva con Excel]]

## Ejercicios de práctica sugeridos (cálculo)

- [ ] **Caudal (U2 p.8-22, n = 30):** armar la tabla agrupada y calcular $\bar x$, $Me$, $Mo$, $Q_1$, $Q_3$, $S$, $CV$ y $As$ → $\bar x=1{,}170$ ; $Me=1{,}170$ ; $Mo=1{,}174$ ; $Q_1=0{,}93$ ; $Q_3=1{,}429$ ; $S=0{,}367$ ; $CV=31{,}3\%$ ; $As=0$ → [[Media, mediana y moda]] · [[Medidas de dispersión]]
- [ ] **Cuartiles n = 8** (2, 4, 5, 5, 6, 7, 8, 9): por los 3 métodos → $Q_1=4{,}5\,/\,4\,/\,4{,}25$ ; $Q_3=7{,}5\,/\,8\,/\,7{,}75$ ; además $\bar x=5{,}75$ ; $S^2=4{,}44$ → [[Cuartiles, deciles y percentiles]]
- [ ] **TP3 ej. 1 (rechazos, n = 28, $\sum x=2503$):** $\bar x=89{,}39$ ; $Me=82$ ; $S^2=336{,}6$ ; $S=18{,}35$ ; $CV=20{,}5\%$; ¿qué pasa con un **−10 %**? → $\bar x=80{,}45$, $S=16{,}51$, $S^2=272{,}64$, CV igual → [[Propiedades de media y varianza]]
- [ ] **TP3 ej. 2 (complejidad del algoritmo, $n=6$)** y especificación 1,1 ± 0,2 → $\bar x=0{,}85$ ; $S=0{,}214$ ; $CV=25{,}2\%$ ; la media queda **fuera** de [0,9 ; 1,3] → [[Medidas de dispersión]] · [[Coeficiente de variación]]
- [ ] **Comparar con $z$** (parcial 1H, pollo/ternera; 1A/1F, sobrepeso) → $z=-0{,}27$ vs. $-0{,}53$ (ternera relativamente más barata) ; $z=2{,}2$ vs. $1{,}95$ → [[Variable estandarizada]]
- [ ] **Guía TP ISI 2025, TP2 prob. 6 (throughput antes/después):** tabla, medidas y asimetría de ambas muestras → antes: $\bar x\approx46{,}97$, $Me\approx47{,}68$, $S\approx6{,}78$, $CV\approx14{,}4\%$, $As\approx-0{,}31$ ; después: $\bar x\approx49{,}48$, $Me\approx50{,}54$, $S\approx6{,}39$, $CV\approx12{,}9\%$, $As\approx-0{,}50$ (la **media sube** y la **variabilidad baja**; la asimetría negativa se acentúa). ⚠️ La guía dice 50 mediciones por muestra pero las frecuencias suman **47 y 43** → [[Media, mediana y moda]] · [[Asimetría]]
- [ ] **Guía TP ISI 2025, TP2 prob. 4 (paquetes perdidos A y B):** boxplot, variabilidad, asimetría y atípicos → B: $\bar x=36{,}5$, $Me=28$, $S\approx27{,}9$, $CV\approx76\%$, atípico 110 (por mitades) → [[Diagrama de cajas y bigotes]]
- [ ] **Guía TP ISI 2025, TP2 prob. 1 (solicitudes, $n=12$; spec 15 ± 5):** $\bar x=34{,}4$ (**fuera** de especificación), $S=5{,}0$, $CV=14{,}6\%$, $As\approx-0{,}95$ ; con −50 % la media y $S$ se dividen por 2 → [[Propiedades de media y varianza]] · [[Asimetría]]
