---
tags: [pye-u9, hipotesis, valor-p]
aliases: [Valor p, Valor-p, p-value, Nivel de significación observado, Método clásico vs método p]
---
# 🎲 Método del valor p

*(U9 p.13-16.)*

## ¿Qué es el valor p? (p.13)

El método clásico da una respuesta **binaria** (rechaza / no rechaza). El **valor-p** (o *nivel de significación observado*) **cuantifica con qué fuerza los datos contradicen a $H_0$**.

> [!info] Definición
> **Valor-p = probabilidad de obtener un estadístico igual o más extremo que el observado, SUPONIENDO que $H_0$ es verdadera.**
> $$p=P\big(\lvert Z\rvert\ge\lvert z_1\rvert\mid H_0\text{ verdadera}\big)\quad(\text{caso bilateral})$$
> **Cuanto más chico $p$, más evidencia contra $H_0$.**

## Regla de decisión (p.13)

| Resultado | Decisión |
|---|---|
| $p\le\alpha$ | **RECHAZAR $H_0$** (la evidencia alcanza el nivel exigido) |
| $p>\alpha$ | **NO RECHAZAR $H_0$** |

Es **equivalente al método clásico**: ambos dan **siempre la misma decisión** para un mismo $\alpha$. La diferencia es que el valor-p dice además **cuánto margen** hay sobre $\alpha$.

## Cómo calcularlo según el tipo de prueba (p.14, con $Z$)

| Prueba | Valor-p | Descripción |
|---|---|---|
| **Unilateral derecha** ($H_1:\mu>\mu_0$) | $p=P(Z\ge z_1)$ | área a la derecha de $z_1$ |
| **Unilateral izquierda** ($H_1:\mu<\mu_0$) | $p=P(Z\le z_1)$ | área a la izquierda de $z_1$ |
| **Bilateral** ($H_1:\mu\neq\mu_0$) | $p=2\cdot P(Z\ge\lvert z_1\rvert)$ | **doble** del área en la cola extrema |

- A mano conviene **solo con la Normal** (tablas más completas); las tablas $t$ son limitadas y no dan el valor exacto. Los programas (Excel, etc.) lo calculan solos.
- Con la tabla del área $0\to z$: $P(Z\ge z)=0{,}5-\text{área}(z)$.

## Método clásico vs método p (p.14)

| Clásico (valor crítico) | Valor-p |
|---|---|
| Compara $z_1$ con $z_c$ (o $t_1$ con $t_c$) | Calcula la **probabilidad exacta** del resultado |
| Respuesta **binaria** | Dice **cuánto margen** hay sobre $\alpha$ |
| Hay que **fijar $\alpha$ antes** y buscar un único valor crítico | Permite juzgar la **fuerza de la evidencia** |
| Fácil con tablas impresas | Más natural con **software** |
| "Rechazamos con $\alpha=0{,}05$" | "$p=0{,}031$: se rechaza con $\alpha=0{,}05$ pero **no** con $\alpha=0{,}01$" |

> [!warning] El valor-p NO es la probabilidad de que $H_0$ sea verdadera (p.14)
> Es el **error de interpretación más frecuente**. No dice "hay un 3 % de probabilidad de que $H_0$ sea cierta"; dice: *"si $H_0$ fuera verdadera, habría solo un 3 % de probabilidad de obtener un resultado tan extremo como el observado"*. **$H_0$ es verdadera o falsa: no tiene probabilidad.** El valor-p mide la **compatibilidad de los datos con $H_0$**.

## Ejemplos del material

> [!example] Unilateral derecha: ciclo del tambor (p.15)
> $n=40$, $\bar x=47{,}8$, $S_x=6{,}2$, $z_1=2{,}856$; $H_0:\mu=45$, $H_1:\mu>45$.
> $p=P(Z\ge2{,}856)\approx P(Z\ge2{,}86)=0{,}5-0{,}4979=\mathbf{0{,}0021}$.
> - $\alpha=0{,}05$: $0{,}0021<0{,}05$ → **rechazar**. $\alpha=0{,}01$: $0{,}0021<0{,}01$ → **rechazar** (con mayor exigencia).
> - El **nivel mínimo de $\alpha$ para rechazar** es apenas $0{,}21\,\%$: evidencia **muy fuerte**; solo habría 0,21 % de probabilidad de observar $\bar x\ge47{,}8$ si el ciclo real fuera 45 min.

> [!example] Bilateral: espesor del cuero (p.15-16)
> $n=50$, $\bar x=2{,}53$, $S_x=0{,}18$, $z_1=1{,}179$; $H_0:\mu=2{,}50$, $H_1:\mu\neq2{,}50$; $\alpha=0{,}05$.
> $p=2\cdot P(Z\ge1{,}179)=2\cdot0{,}1193=\mathbf{0{,}2386}$ → $0{,}2386>0{,}05$ → **no rechazar**: los datos son **perfectamente compatibles con $H_0$**; la diferencia $2{,}53$ vs $2{,}50$ se explica por la variabilidad normal. El espesor cumple la especificación del cliente.

> [!warning] ⚠️ Detalles del material
> - El ejemplo de p.15 está titulado "Problema del **tiempo de respuesta del ERP**", pero **los datos son los del ciclo del tambor** ($n=40$, $\bar x=47{,}8$, 45 min).
> - $z_1$ aparece como $2{,}85$ y como $2{,}856$; la tabla se lee en $2{,}86$ (redondeo): $0{,}0021$.

## 🔗 Relacionado
[[Nivel de significación y región crítica]] · [[Pasos del test de hipótesis]] · [[Prueba de hipótesis para la media]] · [[Errores tipo I y II y potencia]]
