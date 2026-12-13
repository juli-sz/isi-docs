---
tags: [pye-u9, hipotesis, media]
aliases: [Prueba para la media, Test de hipótesis para la media, Prueba z para la media, Prueba t para la media]
---
# 📏 Prueba de hipótesis para la media

*(U9 p.3-5, p.8-10, p.20; TP10-1, 3, 4; Apunte 2020 pp.146-152.)*

Se prueba $H_0:\ \mu=\mu_0$ con los **mismos 6 pasos** ([[Pasos del test de hipótesis]]). Cambia solo el **estadístico** y la **tabla** según el tamaño de muestra (misma regla que en la U8 para el IC de la media).

## Estadísticos de prueba (p.4, p.20)

| Muestra | Estadístico | Distribución |
|---|---|---|
| **Grande** ($n\ge30$) | $\displaystyle z_1=\frac{\bar x-\mu_0}{S_x/\sqrt{n}}$ | **Normal $Z$** |
| **Pequeña** ($n<30$) | $\displaystyle t_1=\frac{\bar x-\mu_0}{S_x/\sqrt{n-1}}$ | **$t$ de Student**, $\nu=n-1$ |

- Mide **cuán lejos está $\bar x$ de $\mu_0$ en errores estándar**: cuanto mayor el valor absoluto, más probable rechazar $H_0$.
- Región de rechazo y valores críticos: [[Nivel de significación y región crítica]] · tabla completa en [[Cuándo usar z, t o chi cuadrado en pruebas]].

> [!warning] ⚠️ Qué es $S_x$ en estas fórmulas
> La presentación no lo aclara, pero **$S_x$ es el desvío con divisor $n$** ($S_x^2=\frac1n\sum x_i^2-\bar x^2$, como en la U2/U8): por eso en $t$ el denominador es $\sqrt{n-1}$ (con $S_x=0{,}32$, $n=25$: $0{,}32/\sqrt{24}$ da $t_1=-2{,}296$, el valor del material).
> Si te dan el **desvío corregido $S_c$** ($S_c=S_x\sqrt{n/(n-1)}$), la misma cuenta es $t_1=\dfrac{\bar x-\mu_0}{S_c/\sqrt n}$. **Es el mismo número**; no mezclar.

> [!warning] ⚠️ Umbral "grande / pequeña"
> El texto de la U9 dice **$n\ge30$ grande** (p.4) pero en p.8 escribe "$n>30$" y en el resumen (p.20) "$n>30$ / $n\le30$"; el Apunte 2020 usa **$n>30$ / $n\le30$**. **Con $n=30$ exacto las fuentes no coinciden**. Criterio de estos apuntes: **$n\ge30\to z$; $n<30\to t$** (pasos de la U9, p.4-5). En el examen, seguir lo que diga la consigna.

> [!note] Complemento: $\sigma$ conocido
> Si $\sigma$ fuese **conocido**, se usa $z=\dfrac{\bar x-\mu_0}{\sigma/\sqrt n}$ con la Normal para cualquier $n$ (el esquema de decisión de "formulas gigantes.pdf", en `Otros años`, distingue $\sigma$ conocido de desconocido; la presentación U9 **no trata** este caso).

## Ejemplos resueltos del material

> [!example] Muestra pequeña, bilateral: pH del baño (p.3-5)
> $\mu_0=3{,}80$; $n=25$, $\bar x=3{,}65$, $S_x=0{,}32$; $\alpha=0{,}05$; $H_1:\mu\neq3{,}80$.
> $t_1=\dfrac{3{,}65-3{,}80}{0{,}32/\sqrt{24}}=-2{,}296$; $t_c=\pm2{,}064$ ($\nu=24$) → $2{,}296\ge2{,}064$ → **rechazar $H_0$**.

> [!example] Muestra grande, unilateral derecha: ciclo del tambor (p.8)
> $\mu_0=45$ min; $n=40$, $\bar x=47{,}8$, $S_x=6{,}2$; $\alpha=0{,}05$; $H_1:\mu>45$.
> $z_1=\dfrac{47{,}8-45}{6{,}2/\sqrt{40}}=2{,}856$; $z_c=1{,}645$ → **rechazar**: el ciclo real superó los 45 min.
> *Acción de ingeniería (p.9):* revisar calefacción del tambor, temperatura del baño y caudal de cromo.

> [!example] Muestra pequeña, unilateral derecha: respuesta del ERP (p.9)
> $\mu_0=2{,}00$ s; $n=20$, $\bar x=2{,}38$, $S_x=0{,}74$; $\alpha=0{,}01$; $H_1:\mu>2{,}00$.
> $t_1=\dfrac{2{,}38-2{,}00}{0{,}74/\sqrt{19}}=2{,}238$; $t_c(\nu=19;\ \alpha=0{,}01)=2{,}539$ → $2{,}238<2{,}539$ → **no rechazar**.
> **La conclusión depende de $\alpha$:** con $\alpha=0{,}05$, $t_c=1{,}729$ y $2{,}238>1{,}729$ → se **rechazaría**.

> [!example] TP10-1: scrap de la máquina nueva
> $H_0:\mu=50$; $H_1:\mu<50$; $n=36$, $\bar x=49$, $S=2$; $\alpha=0{,}05$ → $z_1=\dfrac{49-50}{2/\sqrt{36}}=-3$; $z_c=-1{,}645$ → $\lvert-3\rvert\ge1{,}645$ → **se rechaza**: la máquina reduce el scrap.

> [!example] TP10-3: vitamina del alimento (bilateral)
> $H_0:\mu=85$ g; $n=64$, $\sum x_i=5120$, $\sum x_i^2=449600$ → $\bar x=80$; $S_x^2=\frac{449600}{64}-80^2=625\Rightarrow S_x=25$.
> $z_1=\dfrac{80-85}{25/8}=-1{,}6$; $\alpha=0{,}05\Rightarrow z_c=\pm1{,}96$ → $1{,}6<1{,}96$ → **no se rechaza**: no hay evidencia contra el dato del fabricante.

> [!example] TP10-4: listón, $n$ chico, un solo lado
> $H_0:\mu=180$; $H_1:\mu<180$; $n=5$, $\bar x=169{,}5$, $S=5{,}7$; $\alpha=0{,}01$.
> $t_1=\dfrac{169{,}5-180}{5{,}7/\sqrt{4}}=-3{,}68$; $t_c(\nu=4)=-3{,}75$ → $3{,}68<3{,}75$ → **no se rechaza**.
> ⚠️ La guía mezcla unidades (N/m² en $H_0$, "libras" en el desvío): se resuelve como si fueran las mismas.

## 🔗 Relacionado
[[Pasos del test de hipótesis]] · [[Hipótesis nula y alternativa]] · [[Prueba de hipótesis para la varianza]] · [[Método del valor p]] · [[Cuándo usar z, t o chi cuadrado en pruebas]] · [[Problemas aplicados de prueba de hipótesis]]

De la U8 (no se duplican acá): [[Intervalo de confianza para la media (muestra grande)]] · [[Intervalo de confianza para la media (muestra pequeña, t de Student)]] · [[Varianza corregida]]
