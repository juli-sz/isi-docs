---
tags: [pye-u2, posicion, tendencia-central]
aliases: [Media, Mediana, Moda, Modo, Medidas de posición, Medidas de tendencia central, Media aritmética]
---
# 🎯 Media, mediana y moda

*(U2 p.11-14 y p.16-17; TP2 (otros años); Guía TP ISI 2025 TP2 (teoría breve); pregunterio "Medidas de tendencia central" #1, #3, #4, #5; parciales 2012/2020/2021.)*

Son las **medidas de posición central**: resumen **dónde se ubica** el centro de los datos.

| Medida | Qué es | Variables | Sensible a atípicos |
|---|---|---|---|
| **Moda** ($Mo$) | Valor **más frecuente** | Todas (incluidas cualitativas) | No |
| **Mediana** ($Me$) | Valor que deja **50 % a cada lado** (datos ordenados) | Ordinales y cuantitativas | **No** (robusta) |
| **Media** ($\bar x$) | **Promedio**, centro de gravedad | Cuantitativas | **Sí** |

## Datos sin agrupar

**Moda:** el valor con mayor $f_i$. Puede no existir (todos iguales), ser **bimodal** o multimodal.

**Mediana** (datos **ordenados**):

$$Me=\begin{cases}x_{\frac{n+1}{2}} & n\ \text{impar}\\[4pt] \dfrac{x_{n/2}+x_{n/2+1}}{2} & n\ \text{par}\end{cases}$$

**Media:**

$$\bar x=\frac{\sum x_i}{n}=\frac{\sum x_i f_i}{n}\qquad(\text{con tabla})$$

> [!example] Fallas por cuero (n = 30; p.11-13)
> Tabla: $x_i=0\dots6$ con $f_i=2,3,3,4,5,8,5$.
> - **Moda:** 5 fallas (8 veces).
> - **Mediana:** posiciones 15 y 16 caen en $x=4$ ($F=12<15\le17$) ⟹ $Me=4$.
> - **Media:** $\sum x_if_i=111$ ⟹ $\bar x=111/30=3{,}7$.
> Interpretación: ~**3,7 fallas por cuero** en promedio; la mitad tiene 4 o menos... y el valor más común es 5. (Ojo: $Me>\bar x$ ⟹ asimetría **negativa**, ver [[Asimetría]].)

## Datos agrupados (p.16-17)

Con **marca de clase** $X_i$ ([[Distribución de frecuencias]]):

$$\bar x=\frac{\sum X_i f_i}{n}$$

**Mediana:** se busca el **intervalo mediano** (primero con $F_i\ge n/2$) y se **interpola**:

$$Me=LI+c\cdot\frac{\dfrac n2-F_a}{f_m}$$

con $LI$ = límite inferior del intervalo mediano, $F_a$ = acumulada **anterior** a ese intervalo, $f_m$ = su frecuencia, $c$ = amplitud.

**Moda:** intervalo de **mayor frecuencia** ($f_m$) y fórmula de **diferencias**:

$$Mo=LI+c\cdot\frac{\Delta_1}{\Delta_1+\Delta_2}\qquad \Delta_1=f_m-f_{ant},\quad \Delta_2=f_m-f_{post}$$

> [!example] Caudal de pintura (n = 30, c = 0,3; p.16-17)
> $f_i=3,5,10,8,3,1$; $X_i=0{,}51;\,0{,}81;\,1{,}11;\,1{,}41;\,1{,}71;\,2{,}01$.
> - **Media:** $\sum X_if_i=35{,}10\Rightarrow\bar x=35{,}10/30=\mathbf{1{,}170}$ l/min.
> - **Mediana:** $n/2=15$ ⟹ intervalo $[0{,}96-1{,}26)$ ($F_a=8$, $f_m=10$): $Me=0{,}96+0{,}3\cdot\dfrac{15-8}{10}=\mathbf{1{,}170}$.
> - **Moda:** $\Delta_1=10-5=5$; $\Delta_2=10-8=2$: $Mo=0{,}96+0{,}3\cdot\dfrac57=\mathbf{1{,}174}$.
> Como $\bar x\approx Me\approx Mo$ ⟹ distribución **simétrica**.

> [!warning] ⚠️ Fórmula de mediana en los TP
> Los TP y el apunte 2020 usan $VLI$ en vez de $LI$ y la escriben $Me=VLI+c\,\dfrac{n/2-F_a}{f_{Me}}$: es **la misma fórmula**. En variable **discreta agrupada**, $VLI$ es el **verdadero límite** (media de $LS_{i-1}$ y $LI_i$): ejemplo del tiempo perdido, $VLI=22{,}5$ y no 23.

## Propiedades y elección de la medida

- La **media usa todos los datos** pero la **arrastran los atípicos**; con **asimetría marcada** conviene la **mediana**.
- En distribuciones **abiertas** (sin límite en un extremo) no se puede calcular la media con marcas: usar **mediana**.
- Variables **ordinales**: **mediana o moda**; **nominales**: solo **moda**.
- **Simétrica:** $\bar x=Me=Mo$ · **asimétrica positiva** (cola a la derecha): $Mo<Me<\bar x$ · **negativa**: $\bar x<Me<Mo$.
- La media de las desviaciones respecto de $\bar x$ es **cero**.
- Cambio de variable: [[Propiedades de media y varianza]].

## Resueltos adicionales

> [!example] Tiempo de ignición (n = 40; parcial modelo, fi = 5, 15, 10, 6, 4; VLI = 0, 5, 10, 15, 20; c = 5)
> $\bar x=11{,}125$ ; $Me=10$ ; $Mo=8{,}33$ ⟹ $Mo<Me<\bar x$: asimetría **positiva**.

> [!example] TP2 ej. 7 (ignición, n = 65)
> $\bar x=79{,}76$ ; $Me=79{,}06$ ; $Mo=77{,}5$.

## Pregunterio ("Medidas de tendencia central")

| # | Enunciado | Respuesta |
|:--:|---|---|
| 1 | $Me>\bar x$; comparar $A=\frac1n\sum(x_i-Me)^2$ con $B=\frac1n\sum(x_i-\bar x)^2$ | $B$ es el **mínimo** posible (propiedad de la media) ⟹ **A > B** (b) |
| 3 | $Me<\bar x$: ¿se cumple $\sum(x_i-Me)^2=\text{mínimo}$? | **Nunca** (b): el mínimo se da en $\bar x$ |
| 4 | $Mo>\bar x$: ¿se cumple $\sum(x_i-Mo)=0$? | **Nunca** (a): la suma de desvíos es 0 **solo** respecto de $\bar x$ |
| 5 | La mediana está a la derecha del punto medio del intervalo: $\dfrac{n/2-F_a}{f_m}$ | **Mayor que 1/2** (a) |
| 9 | $\sum(x_i-A)^2=\min$ ¿para qué $A$? | $A=\bar x$ (a) |

> [!tip] Las dos propiedades de la media
> $\sum(x_i-\bar x)=0$ y $\sum(x_i-\bar x)^2=\text{mínimo}$. Ninguna vale para la mediana o la moda (salvo que coincidan con $\bar x$). La **mediana** minimiza $\sum\lvert x_i-Me\rvert$.

## 🔗 Relacionado
[[Distribución de frecuencias]] · [[Cuartiles, deciles y percentiles]] · [[Medidas de dispersión]] · [[Asimetría]] · [[Propiedades de media y varianza]] · [[Preguntas PYE U2]]
