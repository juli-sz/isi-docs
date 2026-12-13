---
tags: [pye-u2, frecuencias, tablas]
aliases: [Tabla de frecuencias, Intervalos de clase, Amplitud de clase, Marca de clase, Regla de Sturges, Datos agrupados]
---
# 🗂️ Distribución de frecuencias

*(U2 p.3-9; TP1 de otros años; Guía TP ISI 2025 TP2; pregunterio "Distribución de frecuencias" #1, #4, #5, #6, #9; apunte 2020 §2.1.)*

Organizar los datos en una **tabla** es el primer paso de la descriptiva: los datos **pierden individualidad** y se presentan **agrupados** para poder resumirlos.

## 1. Frecuencias y verificación (p.4)

| Símbolo | Nombre | Cálculo |
|---|---|---|
| $f_i$ | Frecuencia **absoluta** | **cuántas veces** aparece cada valor/intervalo |
| $h_i$ | Frecuencia **relativa** | $h_i=\dfrac{f_i}{n}$ (proporción del total) |
| $h_i\%$ | Relativa **porcentual** | $h_i\%=h_i\cdot100$ |
| $F_i$, $H_i$ | **Acumuladas** | [[Frecuencias acumuladas]] |

> [!important] Verificación obligatoria
> $\sum f_i=n$ · $\sum h_i=1$ · $\sum h_i\%=100$. En la tabla agrupada además: **último $F_i=n$** y **último $H_i\%=100\%$**. **No se suman** las columnas $X_i$, $F_i$ y $H_i\%$.

## 2. ¿Cuándo agrupar? (p.6)

| Caso | Qué hacer |
|---|---|
| Variable **continua** | La dispersión natural hace inviable la tabla sin agrupar → **agrupar en intervalos** (si hay pocos datos, trabajar sin tabla) |
| **Discreta** con pocos valores (**rango < 10**, **n < 20**) | Tabla **sin agrupar** |
| **Discreta** con muchos valores o n grande | **Agrupar** |
| **Cualitativa** | Tabla por **categoría** |

## 3. Datos cualitativos (p.3-4)

Variable cualitativa nominal "tipo de defecto", 20 piezas:

| Defecto | $f_i$ | $h_i$ | $h_i\%$ |
|---|:--:|:--:|:--:|
| Burbujas | 4 | 0,20 | 20 % |
| Costras | 3 | 0,15 | 15 % |
| Estrías | 5 | 0,25 | 25 % |
| Manchas | 8 | 0,40 | 40 % |
| **Total** | **20** | **1,00** | **100 %** |

Lectura: el mayor porcentaje es **manchas (40 %)**; manchas y estrías superan el **50 %** de la muestra.

## 4. Cuantitativa discreta sin agrupar (p.6-7)

"Cantidad de fallas" por cuero, $n=30$ (**datos ordenados** antes de armar la tabla):

| $x_i$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | Total |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| $f_i$ | 2 | 3 | 3 | 4 | 5 | 8 | 5 | **30** |
| $h_i$ | 0,07 | 0,10 | 0,10 | 0,13 | 0,17 | 0,27 | 0,17 | 1,00 |
| $F_i$ | 2 | 5 | 8 | 12 | 17 | 25 | 30 | — |

Lectura: **5 fallas** es lo más frecuente (27 %); más del **60 %** de las piezas tiene entre 3 y 6 fallas.

## 5. Datos agrupados: paso a paso (p.8-9)

Variable **continua** "caudal de pintura" (l/min), $n=30$.

1. **Clasificar** la variable (continua) y **ordenar** de menor a mayor.
2. **Mínimo y máximo:** $m=0{,}36$ ; $M=2{,}00$.
3. **Rango:** $R=M-m=2{,}00-0{,}36=1{,}64$.
4. **Cantidad de intervalos** (**regla de Sturges**), **redondeando hacia arriba**:

$$N_i=1+3{,}3\,\log(n)=1+3{,}3\,\log(30)=5{,}87\ \Rightarrow\ N_i=6$$

5. **Amplitud:** $c=\dfrac{R}{N_i}=\dfrac{1{,}64}{6}=0{,}27\ \Rightarrow\ c=0{,}3$ (**se redondea hacia arriba**).
6. **Construir**: el primer $L_i$ es el **mínimo** (0,36) y se suma $c$ a cada límite inferior (0,66; 0,96; …).

- Se usan entre **5 y 12 intervalos**. Otra regla empírica: $N_i=\sqrt n$ (se usa generalmente Sturges). El apunte 2020 trae además la de **Rice**: $N_I=2\sqrt[3]{n}$.
- **Notación $[L_i-L_s)$:** cerrado a la izquierda y **abierto a la derecha**; el $L_s$ de un intervalo es el $L_i$ del siguiente → **cada dato cae en un solo intervalo**.
- **Marca de clase** (punto medio): $X_i=\dfrac{L_i+L_s}{2}$; la del primer intervalo es $\dfrac{0{,}36+0{,}66}{2}=0{,}51$ y las siguientes **suman $c$**.

| $[L_i-L_s)$ | $f_i$ | $h_i$ | $h_i\%$ | $X_i$ | $F_i$ | $H_i\%$ |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| 0,36 – 0,66 | 3 | 0,10 | 10 % | 0,51 | 3 | 10 % |
| 0,66 – 0,96 | 5 | 0,17 | 17 % | 0,81 | 8 | 27 % |
| 0,96 – 1,26 | 10 | 0,33 | 33 % | 1,11 | 18 | 60 % |
| 1,26 – 1,56 | 8 | 0,27 | 27 % | 1,41 | 26 | 87 % |
| 1,56 – 1,86 | 3 | 0,10 | 10 % | 1,71 | 29 | 97 % |
| 1,86 – 2,16 | 1 | 0,03 | 3 % | 2,01 | 30 | 100 % |
| **Total** | **30** | **1,00** | **100 %** | — | — | — |

> [!warning] ⚠️ Los conteos de la p.9 no respetan la notación $[L_i-L_s)$
> Con intervalos cerrados a la izquierda y abiertos a la derecha, el dato **1,56** pertenece a $[1{,}56-1{,}86)$, no a $[1{,}26-1{,}56)$. Recontando los 30 datos de la p.8 resulta $f_i=3,\ 5,\ 10,\ \mathbf{7},\ \mathbf{4},\ 1$ (la presentación dice 8 y 3). **Los cálculos posteriores de la presentación** (media 1,170; mediana 1,170; $S=0{,}367$…) **usan 8 y 3**; esta unidad los reproduce tal cual para que coincidan con el material.

## 6. Convención de los TP y del apunte 2020 (límites "discretizados")

Los TP de años anteriores y el apunte 2020 escriben los intervalos como **$L_I$–$L_S$ con el mismo número de decimales que el dato** (0,137–0,146; 0,147–0,156…) y usan **verdaderos límites (VL)**:

| Concepto | Fórmula |
|---|---|
| **Verdadero límite** (variable **continua**) | $VL_i=L_{I_i}$ |
| **Verdadero límite** (variable **discreta**) | $VL_i=\dfrac{L_{S_{i-1}}+L_{I_i}}{2}$ |
| **Amplitud** | $c=\lvert VL_i-VL_{i+1}\rvert$ (en la equiespaciada, $c$ constante) |
| **Relación** $R$, $c$, $N_I$ | $N_I=\dfrac{R}{c}\ \Leftrightarrow\ c=\dfrac{R}{N_I}$ |
| **Punto medio** | $x_i=\dfrac{VL_i+VL_{i+1}}{2}$ (cada siguiente = anterior $+c$) |

- El $L_I$ del primer intervalo debe ser **igual o menor** que el mínimo; $L_S$ es el valor **anterior** a alcanzar $L_I+c$.
- **Distribución abierta:** el primer o el último intervalo **sin límite definido**. Con puntos medios no se puede calcular la media; sí la **mediana** y los cuartiles (parcial teórico 2020).

> [!example] TP1 ej. 5 (tiempo de reacción de 50 operarios, variable continua)
> $R=0{,}218-0{,}137=0{,}081$ s; con $c=0{,}01$: $N_I=R/c=8{,}1\Rightarrow$ **9 intervalos** (redondeo hacia arriba).
>
> | $L_I$–$L_S$ | $f_i$ | $x_i$ | $F_i$ | $H_i\%$ |
> |---|:--:|:--:|:--:|:--:|
> | 0,137–0,146 | 3 | 0,142 | 3 | 6 |
> | 0,147–0,156 | 5 | 0,152 | 8 | 16 |
> | 0,157–0,166 | 6 | 0,162 | 14 | 28 |
> | 0,167–0,176 | 14 | 0,172 | 28 | 56 |
> | 0,177–0,186 | 10 | 0,182 | 38 | 76 |
> | 0,187–0,196 | 6 | 0,192 | 44 | 88 |
> | 0,197–0,206 | 3 | 0,202 | 47 | 94 |
> | 0,207–0,216 | 2 | 0,212 | 49 | 98 |
> | 0,217–0,226 | 1 | 0,222 | 50 | 100 |
>
> Apto = reacción **≤ 0,157 s**: $H\%=28\%$ aptos ⟹ **72 % no aptos** (resolución del TP).

> [!tip] Dos convenciones, un mismo resultado
> La presentación actual usa **$[L_i-L_s)$ con marca $X_i$**; los TP usan **$L_I$–$L_S$ con $VL$ y $x_i$**. Para variable **continua** los dos coinciden en el **límite inferior** ($VL=L_I$) y en la **fórmula de mediana, moda y cuartiles**.

## 7. Pregunterio resuelto

| # | Enunciado | Resolución |
|:--:|---|---|
| 1 | 1.er punto medio 16,5 y 3.º 22,5; $c$ (continua) | Dos intervalos entre ambos: $c=\dfrac{22{,}5-16{,}5}{2}=$ **3** |
| 4 | Verdadero límite inferior del 1.º = 40; 1.er punto medio = 45,50 | $x_1=VL_1+\dfrac c2\Rightarrow c=2(45{,}5-40)=$ **11** |
| 5 | Equiespaciada con $R$ fijo: relación entre $c$ y $N_I$ | **Inversa** (c): $c=R/N_I$ |
| 6 | 1.er punto medio 43,50; $c=12$; ¿6.º punto medio? | $43{,}5+5\cdot12=$ **103,5** |
| 9 | Mín. 225, máx. 2225, 10 intervalos | $R=2000\Rightarrow c\approx$ **200** |

## 🔗 Relacionado
[[Frecuencias acumuladas]] · [[Gráficos de datos]] · [[Media, mediana y moda]] · [[Tipos de variables]] · [[Preguntas PYE U2]]
