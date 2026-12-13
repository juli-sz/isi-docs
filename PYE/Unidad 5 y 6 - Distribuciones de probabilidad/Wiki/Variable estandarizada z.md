---
tags: [pye-u5-6, normal, continuas, estandarizacion]
aliases: [z, Tipificación, Normal estándar, Variable tipificada, Estandarizar]
---
# 🎯 Variable estandarizada z

*(U5-6 p.16; Apunte 2020 p.114-115; "Para resolver ejercicios" TP.8; TP8 ej.1-8.)* Como la densidad normal depende de $\mu$ y $\sigma$, que **cambian según el proceso**, se usa una **tabla universal**. Para eso se transforma cada valor $x$ en una variable $Z$ de **media 0 y varianza 1**.

## Fórmula

$$z=\frac{x-\mu}{\sigma}\qquad\Longleftrightarrow\qquad x=\mu+z\,\sigma$$

- $Z\sim N(0,1)$: $E(z)=0$, $V(z)=1$, $DS(z)=1$.
- **$z$ mide cuántos desvíos estándar** se aleja $x$ de la media: $z=+2$ es dos desvíos **por encima**; $z=-1{,}5$ es uno y medio **por debajo**.
- La tabla ([[Tabla normal estándar de la cátedra]]) da **directamente** el área entre 0 y $z$: $P(0\le Z\le z)$. **Cualquier probabilidad en cualquier normal** se calcula **combinando esas áreas** ([[Manejo de la tabla normal (casos)]]).

## Procedimiento (resumen)

1. **Identificar** $\mu$ y $\sigma$ (si dan la varianza $\sigma^2$, sacar la **raíz**).
2. **Estandarizar** cada límite: $z_i=\dfrac{x_i-\mu}{\sigma}$, **redondeando a 2 decimales** (la tabla tiene centésimas).
3. **Dibujar** la campana, ubicar $\mu\leftrightarrow0$ y sombrear el área pedida.
4. **Combinar** áreas de tabla según el caso.
5. Si se pide un **valor** $x$ dada una probabilidad: buscar $z$ en la tabla y **desestandarizar**: $x=\mu+z\sigma$.

## Ejemplos del material

| Situación | Cuenta | $z$ |
|---|---|:--:|
| Espesor $\le2{,}1$ mm ($\mu=2{,}5$; $\sigma=0{,}2$) (p.20) | $\frac{2{,}1-2{,}5}{0{,}2}$ | $-2{,}00$ |
| Espesor $\ge2{,}9$ mm (p.20) | $\frac{2{,}9-2{,}5}{0{,}2}$ | $+2{,}00$ |
| Correa $>2000$ h ($\mu=1800$; $\sigma=150$) (p.20) | $\frac{2000-1800}{150}$ | $1{,}33$ |
| SLA $<2$ s ($\mu=1{,}2$; $\sigma=0{,}3$) (p.21) | $\frac{2{,}0-1{,}2}{0{,}3}$ | $2{,}67$ |
| SLA con $\mu=1{,}5$ (p.21) | $\frac{2{,}0-1{,}5}{0{,}3}$ | $1{,}67$ |
| TP8 ej.1a: $\mu=20$; $\sigma^2=64\Rightarrow\sigma=8$; $12\le x\le28$ | $\frac{12-20}{8};\ \frac{28-20}{8}$ | $-1$ ; $+1$ |
| TP8 ej.2: $\mu=11{,}6$; $\sigma=3{,}3$; $x\ge8$ | $\frac{8-11{,}6}{3{,}3}$ | $-1{,}09$ |

> [!example] Desestandarizar (caso inverso) — TP8 ej.4
> Alcance de mujeres: $\mu=27$ pulg., $\sigma=1{,}3$ pulg. Con $z=-1{,}645$: $h=27+(-1{,}645)(1{,}3)=\mathbf{24{,}86}$ pulg.

> [!example] Parcial 3ro 2020, pregunta 8 (el enunciado no figura en el material; se conserva la resolución)
> $\mu=210$ g, $\sigma=12$ g; área $0{,}5-0{,}1=0{,}4$ ⟹ $z=1{,}28$ ⟹ $x=1{,}28\cdot12+210\approx225$ g (por la cuenta $0{,}5-0{,}1$, se trata presumiblemente del valor superado por el 10 % de las piezas).

> [!warning] ⚠️ "Normal estándar" mal usada en el enunciado de TP8 ej.1
> Los TP (2020 y 2025) dicen "variable con distribución **normal estándar** con media $\mu=20$ y $\sigma^2=64$". La **normal estándar** tiene $\mu=0$ y $\sigma=1$; el ejercicio se refiere a una **normal cualquiera** $N(20;64)$ que hay que **estandarizar**.

> [!tip] Chequeo de signos
> $x<\mu\Rightarrow z<0$ · $x>\mu\Rightarrow z>0$ · $x=\mu\Rightarrow z=0$. Si el signo de $z$ no coincide con el lado de la media donde está $x$, hay un error de cuenta.

## 🔗 Relacionado
[[Distribución normal]] · [[Manejo de la tabla normal (casos)]] · [[Tabla normal estándar de la cátedra]] · [[Problema integrador de distribuciones]]
