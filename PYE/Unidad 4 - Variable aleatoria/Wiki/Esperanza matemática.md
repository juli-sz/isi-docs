---
tags: [pye-u4, esperanza]
aliases: [Esperanza, E(x), Valor esperado, Media poblacional, Número esperado]
---
# 🎯 Esperanza matemática

*(U4 p.12-14; Apunte 2020 §5.1; TP6 ej. 1-4.)* Es el **valor promedio** que esperaríamos obtener si repitiéramos el experimento **infinitas veces**.

## Definición e interpretación (p.12)

- Es el **equivalente teórico o poblacional** de la media aritmética muestral $\bar x$.
- $\bar x$ se calcula con **datos reales observados** (empírica); $E(x)$ se calcula con la **distribución de probabilidad conocida** (teórica).
- Por eso se escribe también $E(x)=\mu_x$: la **media poblacional** de la variable aleatoria. En el Apunte 2020 también se la llama **número esperado**.
- Si en $\sum x_i p_i$ las probabilidades se reemplazan por frecuencias relativas $f_i/n$, se obtiene la media muestral $\bar x$; al crecer $n$ las frecuencias relativas tienden a las probabilidades.

## Fórmulas

| Caso | Fórmula | Condición |
|---|---|---|
| **Discreto** | $E(x)=\sum_i x_i\,p_i=x_1p_1+x_2p_2+\dots+x_np_n$ | $\sum p_i=1$ |
| **Continuo** | $E(x)=\int_{-\infty}^{\infty}x\,f(x)\,dx$ | $\int f(x)\,dx=1$ |

> [!tip] Método para el caso discreto
> Armar la tabla con **tres columnas**: $x_i$, $p(x_i)$ y $x_i\,p(x_i)$. La **suma** de la tercera es $E(x)$. Conviene sumar de una vez una cuarta, $x_i^2\,p(x_i)$, que se necesita para la [[Varianza de una variable aleatoria|varianza]].

## Ejemplos de la presentación (p.12-13)

> [!example] IQ — defectos por cuero
> | $x_i$ | $p(x_i)$ | $x_ip(x_i)$ | $x_i^2p(x_i)$ |
> |:--:|:--:|:--:|:--:|
> | 0 | 0,40 | 0,00 | 0,00 |
> | 1 | 0,30 | 0,30 | 0,30 |
> | 2 | 0,20 | 0,40 | 0,80 |
> | 3 | 0,10 | 0,30 | 0,90 |
> | **Σ** | 1,00 | **1,00** | 2,00 |
>
> $E(x)=0+0{,}30+0{,}40+0{,}30=\mathbf{1{,}00}$ defecto por cuero: con infinitos cueros del mismo proceso, el promedio sería exactamente 1 defecto por cuero.

> [!example] EM — fallas eléctricas por turno
> Con $p=0{,}35;\,0{,}30;\,0{,}20;\,0{,}10;\,0{,}05$ para $x=0,\dots,4$: $E(x)=0+0{,}30+0{,}40+0{,}30+0{,}20=\mathbf{1{,}20}$ fallas por turno ($\sum x_i^2p_i=2{,}80$).

> [!example] ISI — errores de carga en el ERP por turno
> Con $p=0{,}50;\,0{,}30;\,0{,}15;\,0{,}05$ para $x=0,\dots,3$: $E(x)=0+0{,}30+0{,}30+0{,}15=\mathbf{0{,}75}$ errores por turno ($\sum x_i^2p_i=1{,}35$).

**Decisión de ingeniería (p.14):**

- **IQ:** $E=1{,}00$ defecto/cuero; si la especificación admite **máximo 0,80** → el proceso está **fuera de especificación** → revisar el acabado.
- **EM:** $E=1{,}20$ fallas/turno; si el contrato cubre hasta 1,5 → hay margen; si la guardia atiende **1** falla/turno → hay **riesgo**.
- **ISI:** $E=0{,}75$ errores/turno; con SLA de 1 error promedio → **cumple**, con 25 % de margen.

## Caso continuo: cromo en el efluente (cálculo propio con la $f(x)$ de p.7)

Con $f(x)=\tfrac2{21}x$ en $[0,3]$ y $\tfrac6{21}$ en $(3,5]$ ([[Distribución de probabilidad continua]]):

$$E(x)=\int_0^3x\cdot\frac2{21}x\,dx+\int_3^5x\cdot\frac6{21}\,dx=\frac{2}{21}\cdot9+\frac6{21}\cdot8=\frac{66}{21}=\frac{22}{7}\approx3{,}143\ \text{mg/L}$$

## En el TP6

- **Ej. 1** (valores 0-3 con $\tfrac18,\tfrac38,\tfrac38,\tfrac18$): $E=\tfrac{12}8=1{,}5$.
- **Ej. 2** (dado, valores 1-6 equiprobables): $E=\tfrac{21}6=3{,}5$.
- **Ej. 3** (períodos de «caída» del sistema por semana: 4 a 9 con $0{,}01;\,0{,}08;\,0{,}29;\,0{,}42;\,0{,}14;\,0{,}06$): $E=0{,}04+0{,}40+1{,}74+2{,}94+1{,}12+0{,}54=\mathbf{6{,}78}$.
- **Ej. 4** (valores $-8,12,16,24,34$ con $\tfrac18,\tfrac16,\ ?,\tfrac38,\tfrac16$): falta $p(16)=1-\tfrac{20}{24}=\tfrac16$ (**por la condición de cierre**) ⟹ $E=\tfrac{55}{3}\approx18{,}33$ y $E(X^2)=\tfrac{1450}{3}\approx483{,}33$.

> [!warning] Cuidado
> $E(X^2)\ne[E(X)]^2$: $E(X^2)=\sum x_i^2p_i$ (cuarta columna de la tabla). La diferencia entre ambos es justamente la **varianza** ([[Varianza de una variable aleatoria]]).

## 🔗 Relacionado
[[Propiedades de la esperanza y la varianza]] · [[Varianza de una variable aleatoria]] · [[Decisiones con esperanza matemática]] · [[Distribución de probabilidad discreta]] · [[Preguntas PYE U4]]
