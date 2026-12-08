---
tags: [tpla-u4, lgr]
aliases: [Lugar de las raíces, Lugar geométrico de las raíces, LGR, Root locus, Método de Evans]
---
# 🌿 Lugar de las raíces (LGR): concepto y condiciones

*(T4 f.2-24; Guía 3 §1.2; Ogata cap. 6 §6-1 y §6-2.)*

## Qué es

El **lugar de las raíces** es la **gráfica, en el plano $s$, de las posiciones de los polos de lazo cerrado** cuando **varía un parámetro** (típicamente la **ganancia $K$** de lazo abierto, de $0$ a $\infty$). Lo propuso **Walter R. Evans**; permite hallar los **polos de lazo cerrado a partir de la FT de lazo abierto** sin resolver el polinomio.

- Sirve para analizar el **transitorio** y la **estabilidad** de sistemas lineales **SISO** (f.6).
- La respuesta transitoria depende de **dónde están los polos de lazo cerrado**, y éstos dependen de $K$ (f.7) → ver **hasta qué $K$** el sistema se mantiene estable (f.2-3).

> [!question] ¿Por qué hace falta un método?
> Resolver la ecuación característica a mano para cada $K$ es **imposible a partir de grado 4** (f.23), y graficar las raíces en función de varios parámetros a la vez es inmanejable (f.9). Se condensan todos los parámetros en **uno solo, $K$** (f.10).

## La ecuación característica y las dos condiciones

Con lazo cerrado $\dfrac{C}{R}=\dfrac{G}{1+GH}$, la **ecuación característica** es el denominador igualado a cero:

$$1+G(s)H(s)=0\quad\Longleftrightarrow\quad G(s)H(s)=-1$$

Como $s$ es **compleja**, esta igualdad son **dos condiciones** (f.14-17):

| Condición | Expresión |
|---|---|
| **De magnitud** | $\lvert G(s)H(s)\rvert=1$ |
| **De ángulo** (argumento) | $\angle G(s)H(s)=\pm180^\circ(2k+1)$, $\;k=0,1,2,\dots$ |

*(Equivalentes: parte real $=-1$ y parte imaginaria $=0$.)*

> [!important] Quién pertenece al LGR
> Un punto $s$ del plano pertenece al LGR **si y solo si cumple la condición de ángulo**. La condición de **magnitud** sirve después para **hallar el $K$** que corresponde a ese punto. Hay que **no confundir los dominios** (f.16): las raíces se dibujan en el **plano $s$**, pero las condiciones hablan de la imagen $G(s)H(s)$ en el **plano $GH$**, donde es un vector de **módulo 1 y argumento $-180^\circ$** (f.17-18).

## Forma estándar y singularidades

Se escribe (f.19-21)

$$G(s)H(s)=K\,\frac{(s-z_1)(s-z_2)\cdots(s-z_m)}{(s-p_1)(s-p_2)\cdots(s-p_n)}$$

- **Ceros de lazo abierto** $z_i$: hacen cero a $GH$. **Polos de lazo abierto** $p_j$: lo hacen infinito. Ambos juntos son las **singularidades** (Guía 3 §1.2 g).
- **$K$** (ganancia de lazo abierto) es el **parámetro principal** y el **único** que varía. Las **raíces** de la ecuación característica son los **polos de lazo cerrado**.
- Con las condiciones queda: $\;K=\dfrac{\prod\lvert s-p_j\rvert}{\prod\lvert s-z_i\rvert}$ en cualquier punto $s$ del LGR.

## Propiedades que se deducen

| Propiedad | Razón |
|---|---|
| El LGR **nace** (para $K=0$) en los **polos de lazo abierto** | De la condición de magnitud con $K\to0$ (f.32) |
| **Termina** (para $K\to\infty$) en los **ceros de lazo abierto** o en el **infinito** (ceros "en el infinito") | Idem con $K\to\infty$ |
| **Nº de ramas** = nº de raíces de la ecuación característica = **$n$** (si $n\ge m$) | Un polo de lazo cerrado por rama (f.26) |
| **Simétrico respecto del eje real** | Coeficientes **reales** ⇒ las raíces complejas vienen en **pares conjugados** (Guía 3 §1.2 d) |
| Las ramas **no se cruzan** (salvo en puntos de ruptura) | Raíces múltiples solo ahí |

> [!tip] Para qué se usa
> Para **ver cómo se mueven los polos con $K$**: dónde el sistema es estable (ramas en el semiplano izquierdo), **hasta qué $K$** lo es (cruce del eje $j\omega$), y qué **amortiguamiento y rapidez** tiene según la ubicación de los polos ([[Polos y ceros]], [[Respuesta transitoria y estable]]). Los **controladores** agregan polos y ceros que **deforman** el LGR ([[Acciones de control P, I y PID]]).

## 🔗 Relacionado
[[LGR - pasos de trazado]] · [[LGR - ejemplo resuelto de la cátedra]] · [[LGR con MATLAB y SciLab]] · [[Criterio de estabilidad de Routh]] · [[Preguntas TPLA U4]]
