---
tags: [tpla-u3, estabilidad, routh]
aliases: [Routh, Routh-Hurwitz, Criterio de Routh]
---
# 🧮 Criterio de estabilidad de Routh

*(T3 f.66-82; Ogata §5-6, pp. 212-218.)* Dice **si hay raíces inestables** en una ecuación polinómica **sin calcularlas**, directamente a partir de los **coeficientes** de la **ecuación característica** (denominador de la FT de lazo cerrado = 0). Solo para polinomios con **cantidad finita de términos**.

## Procedimiento

**1)** Escribir el polinomio con coeficientes reales:

$$a_0s^n + a_1s^{n-1} + \cdots + a_{n-1}s + a_n = 0,\qquad a_0>0$$

**2) Condición necesaria:** **todos los coeficientes positivos**. Si falta alguno o es negativo (con al menos uno positivo) ⟹ hay raíces **imaginarias o con parte real positiva** ⟹ **no estable** (no hace falta seguir si solo interesa la estabilidad absoluta).

**3)** Armar el **arreglo (array)** de Routh:

| | | | |
|:--|:--:|:--:|:--:|
| $s^n$ | $a_0$ | $a_2$ | $a_4\ \cdots$ |
| $s^{n-1}$ | $a_1$ | $a_3$ | $a_5\ \cdots$ |
| $s^{n-2}$ | $b_1$ | $b_2$ | $b_3\ \cdots$ |
| $s^{n-3}$ | $c_1$ | $c_2$ | $c_3\ \cdots$ |
| $\vdots$ | | | |
| $s^0$ | $\cdot$ | | |

$$b_1=\frac{a_1a_2-a_0a_3}{a_1},\quad b_2=\frac{a_1a_4-a_0a_5}{a_1},\ \dots \qquad c_1=\frac{b_1a_3-a_1b_2}{b_1},\quad c_2=\frac{b_1a_5-a_1b_3}{b_1},\ \dots$$

Se continúa hasta completar todas las filas (array **triangular**). Se puede **multiplicar o dividir una fila entera por un número positivo** para simplificar, sin alterar la conclusión.

**4) Conclusión:** el **número de raíces con parte real positiva** es igual al **número de cambios de signo** en la **primera columna**. **No hacen falta los valores**, solo los signos.

> [!important] Condición necesaria y suficiente (f.72)
> Todas las raíces están en el **semiplano izquierdo** ⟺ **los coeficientes son positivos** **y** **todos los términos de la primera columna son positivos**.

## Ejemplo (Ogata p. 215)

$s^4+2s^3+3s^2+4s+5=0$

| | | | |
|:--|:--:|:--:|:--:|
| $s^4$ | 1 | 3 | 5 |
| $s^3$ | 2 → **1** (÷2) | 4 → **2** | 0 |
| $s^2$ | 1 | 5 | |
| $s^1$ | **−6** | | |
| $s^0$ | 5 | | |

Primera columna: $1,\,1,\,1,\,-6,\,5$ ⟹ **2 cambios de signo** ⟹ **2 raíces en el semiplano derecho** ⟹ inestable.

## Rango de estabilidad de un parámetro (f.74-82)

Útil para **hallar el $K$ máximo**. Ejemplo propio de apoyo: $\;s^3+3s^2+2s+K=0$ (equivale a $G=\dfrac{K}{s(s+1)(s+2)}$ con realimentación unitaria).

| | | |
|:--|:--:|:--:|
| $s^3$ | 1 | 2 |
| $s^2$ | 3 | $K$ |
| $s^1$ | $\dfrac{6-K}{3}$ | |
| $s^0$ | $K$ | |

- Estable ⟺ $K>0$ y $\dfrac{6-K}{3}>0$ ⟹ **$0<K<6$**.
- **$K=6$ → estabilidad marginal:** fila $s^1$ nula; la **ecuación auxiliar** de la fila $s^2$ es $3s^2+6=0$ ⟹ $s=\pm j\sqrt2$ (**oscilación mantenida** de $\omega=\sqrt2$ rad/s, f.78). ✔️ $s^3+3s^2+2s+6=(s+3)(s^2+2)$.
- **$K>6$:** 2 cambios de signo ⟹ **2 polos a la derecha** ⟹ inestable.

> [!note] Utilidad y límite (f.74)
> Routh es de **utilidad limitada**: no sugiere **cómo mejorar** la estabilidad relativa ni **cómo estabilizar** un sistema inestable. Sí permite ver el **efecto de uno o dos parámetros**. También da los **cruces del lugar de las raíces con el eje imaginario** ([[LGR - pasos de trazado]], paso 6).

## Casos especiales (Ogata pp. 215-216; las filminas no los tratan)

| Caso | Qué hacer | Ejemplo |
|---|---|---|
| **Cero en la primera columna**, con el resto de la fila **no nulo** | Reemplazar el cero por un $\varepsilon>0$ muy pequeño y seguir. Si **no hay cambio de signo** alrededor de $\varepsilon$ ⟹ hay un **par de raíces imaginarias** | $s^3+2s^2+s+2$: primera columna $1,2,\varepsilon,2$ ⟹ raíces $\pm j$ y $-2$ |
| **Fila completa de ceros** | Hay raíces **simétricas** respecto del origen (radialmente opuestas: $\pm a$ y/o $\pm j\omega$). Armar el **polinomio auxiliar** $P(s)$ con la fila **anterior**, **derivarlo** y poner sus coeficientes en la fila de ceros; resolver $P(s)=0$ | $s^5+2s^4+24s^3+48s^2-25s-50$: $P(s)=2s^4+48s^2-50=2(s^2-1)(s^2+25)$ ⟹ $s=\pm1,\ \pm j5$ |

## 🔗 Relacionado
[[Estabilidad de sistemas lineales]] · [[LGR - pasos de trazado]] · [[Polos y ceros]] · [[Preguntas TPLA U3]]
