---
tags: [pye-u2, dispersion, varianza]
aliases: [Dispersión, Variancia, Varianza, Desvío estándar, Desvío medio, Rango, Desviación estándar]
---
# 📐 Medidas de dispersión

*(U2 p.18-22 y Anexo p.31-33; TP3 (otros años); Guía TP ISI 2025 TP2; pregunterio "Medidas de tendencia central… dispersión" #2, #11; parciales 2012/2020/2021.)*

La media o la mediana **no alcanzan**: dos conjuntos con la misma media pueden ser muy distintos. La **dispersión** mide **cuánto se alejan los datos** del centro (variabilidad), concepto central de la estadística ([[Estadística y método estadístico]]).

| Medida | Fórmula (sin agrupar) | Unidad |
|---|---|---|
| **Rango** | $R=x_{\max}-x_{\min}$ | la de $x$ |
| **Rango intercuartílico** | $R_i=Q_3-Q_1$ ([[Cuartiles, deciles y percentiles]]) | la de $x$ |
| **Desvío medio** | $DM=\dfrac{\sum\lvert x_i-\bar x\rvert\,f_i}{n}$ | la de $x$ |
| **Varianza** | $S^2=\dfrac{\sum(x_i-\bar x)^2 f_i}{n}$ | **al cuadrado** |
| **Desvío estándar** | $S=\sqrt{S^2}$ | la de $x$ |

## Varianza

**Definición (divisor $n$, como en esta cátedra):**

$$S^2=\frac{\sum_{i}(x_i-\bar x)^2\,f_i}{n}$$

**Fórmula de trabajo** (más cómoda con calculadora):

$$S^2=\frac{\sum x_i^2\,f_i}{n}-\bar x^{\,2}$$

- La varianza resulta **siempre $\ge0$**; es 0 solo si **todos los datos son iguales**.
- Se eleva al cuadrado para que los desvíos **no se compensen** (la suma de desvíos es 0).
- Con **tabla agrupada**: se usan las marcas de clase $X_i$ en lugar de $x_i$.
- El **desvío estándar** $S$ vuelve a la **unidad original** y es la medida más usada: "los datos se alejan en promedio ~$S$ de la media".

> [!warning] Divisor $n$ vs $n-1$
> La presentación y los TP usan **$n$** (varianza **descriptiva** de la muestra). Excel (`Estadística descriptiva` o `VAR.S`/`DESVEST.M`) usa **$n-1$** (varianza **muestral**). Con $n=30$ la diferencia es el factor $30/29$. Si comparás con la herramienta, esto explica los valores distintos; en el examen: **divisor $n$**.

## Ejemplos

> [!example] Fallas por cuero (n = 30; $\bar x=3{,}7$)
> - $DM=\dfrac{46{,}8}{30}=\mathbf{1{,}56}$ fallas.
> - $\sum(x_i-\bar x)^2 f_i=100{,}3\Rightarrow S^2=\dfrac{100{,}3}{30}=\mathbf{3{,}34}$ ; $S=\sqrt{3{,}34}=\mathbf{1{,}83}$ fallas.
> Se registraron **3,7 fallas en promedio con un desvío estándar de 1,83**.

> [!example] Caudal de pintura agrupado (n = 30; $\bar x=1{,}17$; p.21-22)
> $S^2=\dfrac{\sum(X_i-\bar x)^2f_i}{n}\approx0{,}134\ (\text{l/min})^2$ ; $S=\mathbf{0{,}367}$ l/min.
> ⚠️ Estos valores se calculan con las frecuencias de la p.9 (8 y 3); con los datos originales: $\bar x=1{,}126$, $S^2=0{,}1775$ y $S=0{,}421$ (la U8 cita $0{,}1775$ "de la Unidad 2"). Ver [[Distribución de frecuencias]].

> [!example] TP3 ej. 2 (complejidad del algoritmo; datos 0,6 · 1,2 · 0,9 · 1,0 · 0,6 · 0,8)
> $\bar x=0{,}85$ ; $S^2=0{,}0458$ ; $S=0{,}214$ ⟹ $CV=25{,}2\%$.

> [!example] TP3 ej. 1 (rechazos, n = 28)
> $\bar x=89{,}39$ ; $S^2=336{,}60$ ; $S=18{,}35$ ; $DM=15{,}86$. Si todos bajan un **10 %**: $\bar x=80{,}45$, $S=16{,}51$, $S^2=336{,}60\cdot0{,}81=272{,}64$: el **CV no cambia** ([[Propiedades de media y varianza]]).

## Qué mide cada una (cuándo usar)

| Situación | Medida adecuada |
|---|---|
| Distribución **simétrica**, sin atípicos | $S$ junto a $\bar x$ |
| **Asimetría** o **atípicos** | $R_i$ junto a $Me$ |
| Comparar variabilidad entre variables con **distinta unidad o media** | **[[Coeficiente de variación]]** |
| Control rápido | $R$ (solo usa 2 datos; muy sensible a atípicos) |

## Pregunterio

| # | Enunciado | Respuesta |
|:--:|---|---|
| 2 | $CV=100\%$ | **(a)** $S_x$ es **igual** a la media |
| 11 | ¿Cuándo disminuye el CV? | **(c)** si **disminuye la varianza** (con media fija) |

## Anexo (p.31-33): demostraciones

- **$\sum(x_i-\bar x)=0$** y **$\sum(x_i-\bar x)^2$ es mínimo** respecto de cualquier otro $A$: la media es el punto de **equilibrio y de mínimo error cuadrático**.
- Derivación de $S^2=\overline{x^2}-\bar x^{\,2}$ (fórmula de trabajo).
- Demostración de las propiedades al cambiar de variable ([[Propiedades de media y varianza]]).

> [!warning] ⚠️ Error de cálculo en el Anexo (p.32)
> El ejemplo con los datos **3, 5, 7** y un cuarto dato **25** dice que la media pasa a **12,5**, pero $(3+5+7+25)/4=\mathbf{10}$. Sirve igual para ilustrar cómo un atípico **arrastra la media**.

## 🔗 Relacionado
[[Coeficiente de variación]] · [[Propiedades de media y varianza]] · [[Media, mediana y moda]] · [[Variable estandarizada]] · [[Diagrama de cajas y bigotes]] · [[Preguntas PYE U2]]
