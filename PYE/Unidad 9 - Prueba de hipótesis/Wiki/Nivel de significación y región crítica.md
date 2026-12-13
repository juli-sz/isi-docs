---
tags: [pye-u9, hipotesis, alfa]
aliases: [Nivel de significación, Alfa, Región crítica, Zona de rechazo, Valor crítico, Regla de decisión]
---
# 🎯 Nivel de significación y región crítica

*(U9 p.5; Apunte 2020 pp.149-150; TP10; 3er parcial teórico 2021 P7-P8.)*

## Nivel de significación $\alpha$ (paso 5)

- $\alpha$ = **probabilidad de rechazar $H_0$ siendo verdadera** (**error de tipo I**).
- Lo fija **quien encarga la prueba, antes de realizarla**, nunca el analista.
- Valores usuales: **0,01 · 0,05 · 0,10**.
- Con $\alpha$ y el tipo de prueba se obtiene el **valor crítico** ($z_c$ o $t_c$ o $\chi^2_c$), que divide el eje en **zona de no rechazo** y **zona de rechazo** (región crítica).

## Zona de rechazo según $H_1$ (p.5)

| Tipo de prueba | Zona de rechazo | Cómo se obtiene el valor crítico |
|---|---|---|
| **Unilateral derecha** ($H_1:\mu>\mu_0$) | $z_1\ge z_c$ (cola derecha) | $z_c$ = valor con **área $\alpha$ a la derecha** |
| **Unilateral izquierda** ($H_1:\mu<\mu_0$) | $z_1\le -z_c$ (cola izquierda) | $-z_c$ = valor con **área $\alpha$ a la izquierda** |
| **Bilateral** ($H_1:\mu\neq\mu_0$) | $\lvert z_1\rvert\ge z_c$ (ambas colas) | $z_c$ con **área $\alpha/2$ a cada lado** |

(Con $t$ idéntico, usando la tabla $t$ con $\nu=n-1$.)

## Regla de decisión universal (paso 6, p.5)

| Si… | Decisión | Lectura |
|---|---|---|
| $\lvert\text{estadístico}\rvert\ \ge\ \lvert\text{valor crítico}\rvert$ | **RECHAZAR $H_0$** | La diferencia **es significativa** |
| $\lvert\text{estadístico}\rvert\ <\ \lvert\text{valor crítico}\rvert$ | **NO RECHAZAR $H_0$** | La diferencia **no es significativa** |

## Valores críticos de la normal que se usan

| $\alpha$ | Unilateral | Bilateral ($\alpha/2$ por cola) |
|:--:|:--:|:--:|
| **0,10** | $1{,}28$ | $1{,}645$ |
| **0,05** | $1{,}645$ | $1{,}96$ |
| **0,01** | $2{,}33$ | $2{,}58$ |

> [!note] De dónde salen
> $1{,}645$ (unilateral, $\alpha=0{,}05$: p.5 y p.8), $\pm1{,}96$ (bilateral $\alpha=0{,}05$: TP10-3), $2{,}33$ (unilateral $\alpha=0{,}01$: Apunte 2020 p.153), $1{,}28$ (3er parcial 2020, ítem 8) y $2{,}58$ (NC 99 %: U9 p.18). Con la **tabla del área $0\to z$** se busca $0{,}5-\alpha$ (unilateral) o $0{,}5-\alpha/2$ (bilateral): p. ej. $0{,}5-0{,}05=0{,}45\to z_c=1{,}645$ (TP10-1).

## Qué pasa al cambiar $\alpha$

- **$\alpha$ más chico** ⇒ la zona de rechazo **se achica** (el valor crítico se aleja) ⇒ **es más difícil rechazar $H_0$**. Esa relación vale **siempre** (3er parcial teórico 2021 P7: "si la probabilidad de rechazar una hipótesis verdadera disminuye, la zona de rechazo disminuye" → **siempre**).
- **La conclusión puede depender de $\alpha$** (p.9): ERP, $t_1=2{,}238$ → con $\alpha=0{,}01$ ($t_c=2{,}539$) **no se rechaza**; con $\alpha=0{,}05$ ($t_c=1{,}729$) **sí se rechaza**.
- Costo: bajar $\alpha$ **sube $\beta$** (más difícil detectar un problema real) → ver [[Errores tipo I y II y potencia]].

> [!example] Ejercicio tipo: ¿con qué $\alpha$ se trabajó? (3er parcial teórico 2021 P8 = 3er parcial 2020, ítem 10)
> $H_0:\mu=350$ vs $H_1:\mu>350$; $n=36$, $\sum x_i=13123{,}8$, $S_x=45$; $z_1-z_c=0{,}30$.
> $\bar x=13123{,}8/36=364{,}55$ → $z_1=\dfrac{364{,}55-350}{45/6}=1{,}94$ → $z_c=1{,}94-0{,}30=1{,}64\approx1{,}645$ → en la tabla, área $0{,}4495$ → $\alpha=0{,}5-0{,}4495\approx\mathbf{0{,}05}$.

## 🔗 Relacionado
[[Pasos del test de hipótesis]] · [[Errores tipo I y II y potencia]] · [[Método del valor p]] · [[Cuándo usar z, t o chi cuadrado en pruebas]]
