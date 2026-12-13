---
tags: [pye-u2, resumen]
aliases: [Súper Resumen U2 PYE, Resumen U2 PYE]
---
# PYE · U2 — Estadística descriptiva (Súper Resumen)

> [!info] Datos de la unidad
> **Materia:** Probabilidad y Estadística (PYE) — UTN FRRe, ISI. Docente: Dra. Ing. Mariel Cáceres.
> **Fuentes:** presentación [[U2 Descriptiva.pdf|U2]] (`p.N` = página de la presentación) · complementos: [[TP1-Estadistica Descriptiva.docx|TP1]], [[TP2-Medidas de Posicion.docx|TP2]] y [[TP3-Medidas de Dispersión.docx|TP3]] de otros años, [[CampusPYE-2025/Guia TP ISI 2025.pdf|Guía TP ISI 2025]] (TP2), [[T-PREGUNTERO.pdf|pregunterio]], [[Otros años/Prob_Estad-T-2020 APUNTE.pdf|apunte 2020]] y parciales de `modelos`. Detalle en [[Bibliografía PYE]].
> **Cómo leerlo:** los `⚠️` marcan inconsistencias del material. Ejemplos principales: **fallas por cuero** (discreta, n = 30) y **caudal de pintura** (continua, n = 30).

## 🗺️ Mapa de la unidad

```mermaid
mindmap
  root((U2: Descriptiva))
    Organizar
      Tabla de frecuencias
        fi hi Fi Hi
        Sturges y amplitud c
        Marca de clase
      Gráficos
        Barras y circular
        Histograma y polígono
        Ojiva
    Resumir posición
      Media mediana moda
      Cuartiles deciles percentiles
    Resumir dispersión
      Rango y desvío medio
      Varianza y desvío
      CV
      Propiedades y z
    Forma
      Asimetría
      Boxplot
    Excel
```

> [!tip] El hilo conductor
> Una muestra de datos se **ordena y agrupa** (tabla + gráfico) y luego se **resume con tres números**: **dónde está el centro** (posición), **cuánto se dispersan** (dispersión) y **cómo se reparten** (asimetría). Esa "tarjeta de presentación" decide **qué medida usar**: con **simetría y CV bajo** → media y $S$; con **asimetría o atípicos** → mediana y $R_i$.

---

# 1. Organización de datos

Detalle: [[Distribución de frecuencias]] · [[Frecuencias acumuladas]].

| Símbolo | Significado | Fórmula |
|---|---|---|
| $f_i$ | absoluta | conteo |
| $h_i$ ; $h_i\%$ | relativa ; porcentual | $f_i/n$ ; $100\,h_i$ |
| $F_i$ ; $H_i\%$ | acumuladas | $F_i=F_{i-1}+f_i$ ; $100\,F_i/n$ |

- **Verificar:** $\sum f_i=n$, $\sum h_i=1$, último $F_i=n$.
- **Cualitativa:** tabla por categoría. **Discreta con pocos valores** (rango < 10, n < 20): sin agrupar. **Continua / muchos valores:** agrupar.
- **Agrupar (p.8-9):** $R=M-m$ → **Sturges** $N_i=1+3{,}3\log n$ (**redondeo arriba**, 5 a 12 intervalos) → $c=R/N_i$ (**redondeo arriba**) → intervalos $[L_i-L_s)$ desde el mínimo → **marca de clase** $X_i=\dfrac{L_i+L_s}{2}$.
- TP y apunte 2020: **verdaderos límites** ($VL=L_I$ continua; $VL=\frac{L_{S_{i-1}}+L_{I_i}}{2}$ discreta); $c=\lvert VL_i-VL_{i+1}\rvert$.
- $F_i$ **creciente** = menores o iguales que un **$L_S$**; $F_i(+)$ **decreciente** = mayores o iguales que un **$L_I$**.

> [!example] Caudal (n = 30; $R=1{,}64$; Sturges 5,87 ⟹ 6; $c=0{,}3$)
> $f_i=3,5,10,8,3,1$ ; $H_i\%=10,27,60,87,97,100$.

# 2. Gráficos

Detalle: [[Gráficos de datos]].

- **Cualitativa:** barras (separadas) o circular. **Discreta:** barras/bastones. **Continua:** **histograma** (barras pegadas) y **polígono** (puntos medios). **Acumuladas:** **ojiva** ($F_i$ sobre $L_S$).

# 3. Medidas de posición

Detalle: [[Media, mediana y moda]] · [[Cuartiles, deciles y percentiles]].

| Medida | Sin agrupar | Agrupados |
|---|---|---|
| **Media** | $\bar x=\dfrac{\sum x_if_i}{n}$ | $\bar x=\dfrac{\sum X_if_i}{n}$ |
| **Mediana** | dato central (n impar) o promedio de los 2 centrales | $Me=LI+c\,\dfrac{n/2-F_a}{f_m}$ |
| **Moda** | valor más frecuente | $Mo=LI+c\,\dfrac{\Delta_1}{\Delta_1+\Delta_2}$ ; $\Delta_1=f_m-f_{ant}$, $\Delta_2=f_m-f_{post}$ |
| **Cuartiles** | 3 métodos: mitades · $(n+1)$ · $(n+1)$ con interpolación | $Q_k=LI+c\,\dfrac{kn/4-F_a}{f_{Q_k}}$ |

- **Media** usa todos los datos pero la **arrastran los atípicos**; **mediana** es robusta; $\sum(x_i-\bar x)=0$ y $\sum(x_i-\bar x)^2=\min$.
- **Simétrica:** $\bar x=Me=Mo$ · **positiva:** $Mo<Me<\bar x$ · **negativa:** $\bar x<Me<Mo$.
- $R_i=Q_3-Q_1$ (50 % central).

> [!example] Caudal agrupado
> $\bar x=1{,}170$ ; $Me=0{,}96+0{,}3\cdot\frac{15-8}{10}=1{,}170$ ; $Mo=0{,}96+0{,}3\cdot\frac57=1{,}174$ ; $Q_1=0{,}93$ ; $Q_3=1{,}429$.

# 4. Medidas de dispersión

Detalle: [[Medidas de dispersión]] · [[Coeficiente de variación]].

$$S^2=\frac{\sum(x_i-\bar x)^2f_i}{n}=\frac{\sum x_i^2f_i}{n}-\bar x^2\qquad S=\sqrt{S^2}\qquad DM=\frac{\sum\lvert x_i-\bar x\rvert f_i}{n}\qquad CV=\frac{S}{\bar x}$$

- **Divisor $n$** en la cátedra (Excel usa $n-1$). **CV ≤ 20 %** = variabilidad relativa adecuada; **menor CV = más preciso**; sirve para comparar variables con **distinta unidad o media**.

> [!example] Fallas ($\bar x=3{,}7$)
> $DM=1{,}56$ ; $S^2=3{,}34$ ; $S=1{,}83$ ; $CV=49\%$.

# 5. Propiedades de media y varianza y variable estandarizada

Detalle: [[Propiedades de media y varianza]] · [[Variable estandarizada]].

| $d=$ | $\bar d$ | $S_d^2$ | CV |
|---|---|---|---|
| $x\pm A$ | $\bar x\pm A$ | $S_x^2$ | cambia |
| $c\,x$ | $c\,\bar x$ | $c^2S_x^2$ | igual |
| $\frac{x-A}{c}$ | $\frac{\bar x-A}{c}$ | $S_x^2/c^2$ | — |

- **$z=\dfrac{x-\bar x}{S}$**: media 0 y varianza 1; compara valores de **variables distintas** (mayor $\lvert z\rvert$ = más extremo).

# 6. Asimetría y boxplot

Detalle: [[Asimetría]] · [[Diagrama de cajas y bigotes]].

- **Pearson:** $As=\dfrac{3(\bar x-Me)}{S}$ (por defecto) ; $As_1=\dfrac{\bar x-Mo}{S}$ ; **Bowley:** $As_q=\dfrac{Q_3-2Q_2+Q_1}{Q_3-Q_1}$.
- **$\lvert As\rvert\le0{,}2$** ⟹ simétrica, **la media es representativa**; si no, **mediana**.
- **Boxplot:** caja $Q_1$–$Q_3$, línea en $Q_2$; límites $Q_1-1{,}5R_i$ y $Q_3+1{,}5R_i$; fuera de ellos = **atípicos**.

> [!example] Fallas
> $As=\frac{3(3{,}7-4)}{1{,}83}=-0{,}49$ (negativa) ; $Q_1=2$, $Q_3=5$ ⟹ límites $-2{,}5$ y $9{,}5$: **sin atípicos**.

# 7. Excel

Detalle: [[Estadística descriptiva con Excel]].

- **Datos → Análisis de datos → Estadística descriptiva** (cargar antes el complemento). Ojo: **varianza con $n-1$**, **una sola moda**, asimetría distinta de la de Pearson.

---

## ✅ Qué tenés que saber hacer

1. **Armar una tabla de frecuencias** (sin agrupar y agrupada) con Sturges, $c$, límites y marcas, y **verificar** los totales.
2. **Calcular e interpretar** $\bar x$, $Me$, $Mo$, $Q_1$, $Q_3$ en datos agrupados y sin agrupar.
3. **Calcular $S^2$, $S$, $CV$** y decidir si la media es representativa.
4. **Aplicar las propiedades** de media y varianza ante un cambio de variable, y **estandarizar** para comparar.
5. **Calcular la asimetría**, **dibujar el boxplot** con atípicos y **elegir la medida adecuada**.

## ⚠️ Errores típicos de examen

- **Redondear la amplitud o los intervalos hacia el lado equivocado** (siempre **hacia arriba**).
- Usar $L_i$ en lugar de $L_s$ para la **ojiva** y confundir $F_i$ creciente con decreciente.
- Olvidar el **divisor $n$** y mezclar con $n-1$ (Excel).
- Decir que **mayor CV = más preciso** (es al revés).
- Creer que **sumar una constante** cambia la varianza (no cambia; multiplicar la cambia por $c^2$).
- Responder por la **media** con asimetría marcada o atípicos.
- Confundir **dispersión relativa** (CV) con **absoluta** ($S$).

→ Checklist: [[Preguntas PYE U2]] · Fórmulas: [[Formulario PYE]] · Anterior: [[Unidad 1 - Fundamentos de la Estadística/index|Unidad 1]] · Siguiente: [[Unidad 3 - Teoría de la probabilidad/index|Unidad 3]].
