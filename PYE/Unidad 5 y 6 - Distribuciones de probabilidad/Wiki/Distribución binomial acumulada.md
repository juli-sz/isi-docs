---
tags: [pye-u5-6, binomial, discretas, acumulada]
aliases: [Binomial acumulada, Probabilidad acumulada discreta, Al menos y como máximo]
---
# ➕ Distribución binomial acumulada

*(U5-6 p.4-6; TP7 ej.1, 2, 5, 6; Guía TP 2025 TP5.)* En una variable discreta no solo se pide $P(X=x)$: también **intervalos** de valores ("a lo sumo", "al menos"…). Se resuelven **sumando** probabilidades puntuales, o por el **complemento** cuando es más corto.

## Traducción del lenguaje a símbolos (p.4)

| Se dice | Se escribe | Cómo se calcula |
|---|:--:|---|
| **exactamente** $k$ | $x=k$ | una sola fórmula binomial |
| **como máximo** $k$ · **a lo sumo** $k$ · **no más que** $k$ | $x\le k$ | $P(0)+P(1)+\dots+P(k)$ |
| **al menos** $k$ · **como mínimo** $k$ | $x\ge k$ | $1-P(x<k)=1-[P(0)+\dots+P(k-1)]$ |
| **más de** $k$ | $x>k$ | $1-P(x\le k)$ |
| **menos de** $k$ | $x<k$ | $P(0)+\dots+P(k-1)$ |
| **entre** $a$ y $b$ (inclusive) | $a\le x\le b$ | $P(a)+\dots+P(b)$ |

> [!tip] Regla del complemento
> Se **resta de 1 (el universo)** las probabilidades de los valores que **no** entran en la pregunta. Con "al menos 1" siempre conviene: $P(X\ge1)=1-P(X=0)$.

> [!example] Ejemplo de la presentación (p.4)
> Cuero defectuoso con $p=0{,}1$, se inspeccionan $n=5$:
> - **como máximo 2 defectos:** $P(x\le2)=P(0)+P(1)+P(2)$ (cada término con su fórmula binomial)
> - **al menos 2 defectos:** $1-P(x<2)=1-[P(0)+P(1)]$
> - **a lo sumo 2:** es lo mismo que "como máximo 2".
>
> *(Con números, calculado aquí: $P(0)=0{,}5905$; $P(1)=0{,}3281$; $P(2)=0{,}0729$ ⟹ $P(x\le2)\approx0{,}9914$ y $P(x\ge2)\approx0{,}0815$.)*

## En Excel (p.5)

`DISTR.BINOM.N(x; n; p; VERDADERO)` devuelve $P(X\le x)$; con `FALSO`, $P(X=x)$.

> [!warning] ⚠️ Imprecisión de la presentación
> La p.5 dice que `VERDADERO` sirve "si se quiere calcular en un intervalo". En rigor devuelve **solo la acumulada desde 0 hasta $x$** ($P(X\le x)$); para un intervalo $a\le x\le b$ hay que **restar** dos acumuladas: $P(X\le b)-P(X\le a-1)$.

## Ejemplos resueltos

> [!example] TP7 ej.1 (personas que viajan, $p=0{,}4$, $n=5$)
> - **Más que dos** ($x=3,4,5$): $0{,}2304+0{,}0768+0{,}0102=\mathbf{0{,}3174}$
> - **No más que dos** ($x=0,1,2$): $0{,}07776+0{,}2592+0{,}3456=\mathbf{0{,}6826}$
> - Control: $0{,}3174+0{,}6826=1$ (son complementarios).

> [!example] TP7 ej.2 (8 bits, $p=0{,}5$)
> - Todos 1: $P(8)=0{,}0039$; exactamente 3: $0{,}2188$.
> - **Al menos 6:** $P(6)+P(7)+P(8)=0{,}10938+0{,}03125+0{,}00391=\mathbf{0{,}1445}$.
> - **Al menos 2:** $1-P(0)-P(1)=1-0{,}00391-0{,}03125=\mathbf{0{,}9648}$.

> [!example] TP7 ej.5-6 (naranjas "sin ombligo", $p=\tfrac12$, $n=4$) y cuántas muestras esperar
> - Al menos una: $1-P(0)=1-0{,}0625=0{,}9375$ · exactamente dos: $0{,}375$ · ninguna: $0{,}0625$ · una o dos: $P(1)+P(2)$.
> - Con **2000 muestras**, la cantidad esperada es **2000 × probabilidad**: $2000\cdot0{,}9375=1875$; $2000\cdot0{,}375=750$; $2000\cdot0{,}0625=125$.

> [!example] ⚙️ Toma de decisión (p.6)
> Si $P(X>2)$ en $n=10$ supera 10 %, se retiene el lote. Con $p=0{,}12$: $P(X>2)=1-P(X\le2)\approx0{,}1087>10\ \%$ ⟹ **se retiene**. Con $p=0{,}06$: $\approx0{,}0188<10\ \%$ ⟹ **no se retiene**. *(Cálculo propio; la presentación solo plantea la consigna.)*

## 🔗 Relacionado
[[Distribución binomial]] · [[Distribución de Poisson]] · [[Distribución hipergeométrica]] · [[Cómo elegir la distribución]]
