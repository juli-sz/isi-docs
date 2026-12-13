---
tags: [pye-u4, discreta, funcion-de-probabilidad]
aliases: [Función de probabilidad, Condición de cierre discreta, Gráfico de bastones, Distribución discreta]
---
# 📊 Distribución de probabilidad discreta

*(U4 p.5-6; Apunte 2020 §5.1; TP6.)* Describe **todos los valores** de una variable aleatoria discreta ([[Variable aleatoria]]) **junto con la probabilidad** de cada uno.

## Función de probabilidad (p.5)

- Si hay **pocos** valores, se expresa en una **tabla**; si hay muchos, con una **fórmula**.
- Las probabilidades se notan $p_i$ o $p(x)$.
- En cualquier punto $x_i$ la probabilidad vale $p_i$ (si $x_i$ es un valor de la variable) o **0** (si no coincide con ninguno).
- El gráfico es de **bastones**: la probabilidad solo existe en **puntos aislados** del eje.
- Se calcula con las reglas de la probabilidad clásica ([[Regla de la adición]], etc.) o con **fórmulas de cada modelo** (U5-6).

> [!important] Condición de cierre
> $$\sum p_i=p_1+p_2+\dots+p_n=1$$
> Todo $p_i\ge0$ y **la suma total vale 1**. Es el primer chequeo de cualquier distribución dada.

## Ejemplo con tabla (IQ, p.5-6)

Defectos por cuero en el sector de acabado:

| $x_i$ (defectos) | Resultado | $p(x_i)$ |
|:--:|---|:--:|
| 0 | Sin defecto | 0,40 |
| 1 | Defecto leve | 0,30 |
| 2 | Defecto moderado | 0,20 |
| 3 | Defecto grave | 0,10 |

**Cierre:** $0{,}40+0{,}30+0{,}20+0{,}10=1{,}00$ ✔️. En forma funcional: $p(x)=0{,}40;\,0{,}30;\,0{,}20;\,0{,}10$ para $x=0,1,2,3$ y **$p(x)=0$ de lo contrario**.

> [!example] Preguntas para razonar (p.6; respuestas propias)
> - **¿Qué significa $p(x)=0$ «de lo contrario»?** Que fuera de los valores listados la probabilidad es nula: **$x=5$ defectos no puede observarse** en esta distribución (no figura en la tabla).
> - **¿«Hay 70 % de probabilidad de a lo sumo 1 defecto»?** **Sí**: $P(X\le1)=p(0)+p(1)=0{,}40+0{,}30=0{,}70$ (es el valor de la acumulada $F(1)$, ver [[Función de distribución acumulada]]).

## Ejemplo con fórmula: la geométrica (p.6)

Se controlan cueros consecutivos hasta hallar el **primer defecto grave**; $p=P(\text{defecto grave})$, observaciones **independientes**. $X$ = número de cueros inspeccionados hasta encontrarlo:

$$P(X=1)=p,\quad P(X=2)=(1-p)\,p,\quad P(X=3)=(1-p)^2\,p$$

$$p(x)=(1-p)^{\,x-1}\,p\quad\text{para }x=1,2,3,\dots\qquad p(x)=0\ \text{de lo contrario}$$

Es la **distribución geométrica**: probabilidad de que la **primera ocurrencia** sea en el $x$-ésimo intento. (Con $p=0{,}10$, por ejemplo, $P(X=3)=0{,}9^2\cdot0{,}10=0{,}081$; cálculo propio.)

## Relación con la estadística descriptiva (Apunte 2020)

La distribución de probabilidad es la **forma teórica o ideal** (límite) de una distribución de **frecuencias relativas** cuando el número de observaciones es muy grande: se asocia con la **población**, mientras que la de frecuencias relativas es la de una **muestra**.

## 🔗 Relacionado
[[Variable aleatoria]] · [[Distribución de probabilidad continua]] · [[Función de distribución acumulada]] · [[Esperanza matemática]] · [[Preguntas PYE U4]]
