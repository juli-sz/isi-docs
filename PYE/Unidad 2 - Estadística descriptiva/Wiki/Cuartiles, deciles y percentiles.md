---
tags: [pye-u2, posicion, cuartiles]
aliases: [Cuartiles, Deciles, Percentiles, Medidas de posición no central, Rango intercuartílico]
---
# ✂️ Cuartiles, deciles y percentiles

*(U2 p.14-15 y p.18; apunte 2020 §2.2; TP2 (otros años); pregunterio "Medidas de tendencia central" #10; parciales 2012/2020/2021.)*

Los **cuantiles** dividen los datos **ordenados** en partes con igual cantidad de observaciones.

| Medida | Deja por debajo | Equivale a |
|---|---|---|
| **$Q_1$** | 25 % | percentil 25 |
| **$Q_2$** | 50 % | **mediana**, decil 5, percentil 50 |
| **$Q_3$** | 75 % | percentil 75 |
| **$D_i$** | $10\,i$ % | $i=1\dots9$ |
| **$P_i$** | $i$ % | $i=1\dots99$ |

**Rango intercuartílico:** $R_i=Q_3-Q_1$ (contiene el **50 % central**). Rango semi-intercuartílico (apunte 2020): $R_q=\dfrac{Q_3-Q_1}{2}$.

## Datos sin agrupar: tres métodos (p.14-15)

Los métodos **dan resultados distintos**; hay que **aclarar cuál** se usa. Ejemplo con $n=8$: **2, 4, 5, 5, 6, 7, 8, 9**.

| Método | Regla | $Q_1$ | $Q_2$ | $Q_3$ |
|---|---|:--:|:--:|:--:|
| **1. Mitades** | $Q_2$ = mediana; $Q_1$ y $Q_3$ = medianas de la mitad inferior y superior | 4,5 | 5,5 | 7,5 |
| **2. Posición $(n+1)$** | $Q_1$ en la posición $\frac{n+1}{4}=2{,}25$ → se toma el **2.º** dato; $Q_3$ en $\frac{3(n+1)}{4}=6{,}75\to$ **7.º** | 4 | 5,5 | 8 |
| **3. $(n+1)$ con interpolación** | Se interpola entre los datos vecinos de la posición | 4,25 | 5,5 | 7,75 |

(Interpolación: $Q_1=x_2+0{,}25(x_3-x_2)=4+0{,}25\cdot1=4{,}25$; $Q_3=x_6+0{,}75(x_7-x_6)=7+0{,}75\cdot1=7{,}75$.)

> [!warning] ⚠️ Qué método usa Excel
> La p.15 dice que el método 3 ($(n+1)$ con interpolación) es el que usan **Excel y Python**. Pero `QUARTILE`/`QUARTILE.INC` de Excel (y el `numpy.percentile` por defecto) usan la posición $(n-1)p+1$: con estos datos dan **$Q_1=4{,}75$ y $Q_3=7{,}25$**. La posición $(n+1)p$ es la de `QUARTILE.EXC`. (Verificación propia, no figura en las fuentes.) Para el examen: **usar el método que indique el enunciado/cátedra** y, si no dice, las **fórmulas de agrupados** o el método de la mitad.

## Datos agrupados (p.18; apunte 2020)

Se busca el **intervalo** del cuartil (primer $F_i\ge \frac{k\,n}{4}$) y se interpola **igual que la mediana**:

$$Q_k=LI+c\cdot\frac{\dfrac{k\,n}{4}-F_a}{f_{Q_k}}\qquad k=1,2,3$$

$$D_i=VLI+c\cdot\frac{\dfrac{i\,n}{10}-F_a}{f_{D_i}}\qquad P_i=VLI+c\cdot\frac{\dfrac{i\,n}{100}-F_a}{f_{P_i}}$$

- $Q_1$: $n/4$ (posición) · $Q_3$: $3n/4$.
- Para el intervalo de $Q_3$ se usa $F(-)\ge\frac34 n$ (pregunterio #10, respuesta **c**).

> [!example] Caudal de pintura (n = 30; p.18)
> - $Q_1$: $n/4=7{,}5$ ⟹ intervalo $[0{,}66-0{,}96)$ ($F_a=3$, $f=5$): $Q_1=0{,}66+0{,}3\cdot\dfrac{7{,}5-3}{5}=\mathbf{0{,}93}$.
> - $Q_3$: $3n/4=22{,}5$ ⟹ intervalo $[1{,}26-1{,}56)$ ($F_a=18$, $f=8$): $Q_3=1{,}26+0{,}3\cdot\dfrac{22{,}5-18}{8}=\mathbf{1{,}429}$.
> - $R_i=1{,}429-0{,}93=0{,}499$.

> [!example] Fallas por cuero (sin agrupar, n = 30; p.14)
> $Q_1=2$ ; $Q_2=4$ ; $Q_3=5$ ⟹ $R_i=3$ (para los límites del boxplot: ver [[Diagrama de cajas y bigotes]]).

> [!example] Tiempo de ignición (n = 40, parcial modelo)
> $Q_1=6{,}67$ ; $Q_3=15$.

## Para qué sirven

- Resumen **robusto** (no depende de atípicos): **mediana + rango intercuartílico**.
- Base del [[Diagrama de cajas y bigotes]] y de la **asimetría por cuartiles** (Bowley): ver [[Asimetría]].
- **Percentiles** para especificaciones del tipo "el 90 % de las solicitudes se resuelve en menos de X min".

## 🔗 Relacionado
[[Media, mediana y moda]] · [[Frecuencias acumuladas]] · [[Diagrama de cajas y bigotes]] · [[Asimetría]] · [[Preguntas PYE U2]]
