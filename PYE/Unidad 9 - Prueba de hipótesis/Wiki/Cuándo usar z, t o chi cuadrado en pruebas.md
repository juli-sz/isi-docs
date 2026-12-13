---
tags: [pye-u9, hipotesis, tabla-resumen]
aliases: [Qué estadístico usar, Tabla resumen de pruebas, z t o chi cuadrado, Regiones de rechazo]
---
# 🧭 Cuándo usar z, t o chi cuadrado en pruebas

*(U9 p.4, p.5, p.11-12, resumen p.20; Apunte 2020 pp.148-154.)*

## 1. Qué estadístico usar

| Parámetro | Tamaño | Estadístico calculado | Distribución | Valor crítico |
|---|---|---|---|---|
| **Media $\mu$** | $n\ge30$ | $\displaystyle z_1=\frac{\bar x-\mu_0}{S_x/\sqrt n}$ | **Normal $Z$** | $z_c$ de tabla $Z$ |
| **Media $\mu$** | $n<30$ | $\displaystyle t_1=\frac{\bar x-\mu_0}{S_x/\sqrt{n-1}}$ | **$t$ de Student**, $\nu=n-1$ | $t_c$ de tabla $t$ |
| **Desvío $\sigma$** | $n\ge30$ | $\displaystyle z_1=\frac{S_x-\sigma_0}{\sigma_0/\sqrt{2n}}$ | **Normal $Z$** | $z_c$ de tabla $Z$ |
| **Varianza $\sigma^2$** | $n<30$ | $\displaystyle \chi_1^2=\frac{n\,S_x^2}{\sigma_0^2}$ | **Chi-cuadrado**, $\nu=n-1$ | $\chi_c^2$ de tabla $\chi^2$ |

> [!warning] ⚠️ Umbral $n=30$
> El texto de la U9 dice "grande $n\ge30$" (p.4); el resumen de p.20 y el Apunte 2020 dicen "$n>30$ / $n\le30$". Con **$n=30$ exacto** las fuentes no coinciden (la U8 también usa $n=30$ como "pequeña" y como "grande"). En estos apuntes: **$n\ge30\to z$; $n<30\to t/\chi^2$**.

## 2. Regiones de rechazo según $H_1$

**Para $z$ y $t$** (media; desvío con $n$ grande). $z_c$ y $t_c$ se toman **positivos** de la tabla:

| $H_1$ | Tipo | Se rechaza $H_0$ si… | Valor crítico |
|---|---|---|---|
| $\mu>\mu_0$ | Unilateral **derecha** | $z_1\ge z_c$ ($t_1\ge t_c$) | área $\alpha$ a la derecha |
| $\mu<\mu_0$ | Unilateral **izquierda** | $z_1\le -z_c$ ($t_1\le -t_c$) | área $\alpha$ a la izquierda |
| $\mu\neq\mu_0$ | **Bilateral** | $\lvert z_1\rvert\ge z_c$ ($\lvert t_1\rvert\ge t_c$) | área $\alpha/2$ en cada cola |

**Para $\chi^2$** (varianza, $n<30$; $\chi^2(\nu;p)$ = valor con **área $p$ a la izquierda**):

| $H_1$ | Tipo | Se rechaza $H_0$ si… |
|---|---|---|
| $\sigma^2>\sigma_0^2$ | Unilateral **derecha** | $\chi_1^2\ge\chi^2(\nu;\,1-\alpha)$ |
| $\sigma^2<\sigma_0^2$ | Unilateral **izquierda** | $\chi_1^2\le\chi^2(\nu;\,\alpha)$ |
| $\sigma^2\neq\sigma_0^2$ | **Bilateral** | $\chi_1^2\le\chi^2(\nu;\,\alpha/2)$ **o** $\chi_1^2\ge\chi^2(\nu;\,1-\alpha/2)$ |

> [!note] Solo el caso derecho está en la presentación
> La U9 resuelve la varianza únicamente **hacia la derecha** (p.12: $\chi_c^2=36{,}42$ con $\nu=24$, $\alpha=0{,}05$). Los casos izquierdo y bilateral siguen la misma lógica con la tabla $\chi^2$ (TP10-5 es de cola izquierda).

## 3. Regla única de decisión

$$\lvert\text{estadístico}\rvert\ \ge\ \lvert\text{valor crítico}\rvert\ \Rightarrow\ \text{rechazar }H_0$$

(Con $\chi^2$ no hay valor absoluto: se mira **en qué cola cae** el estadístico.)

## 4. Cómo decidir en 3 preguntas

1. **¿Qué parámetro prueba el enunciado?** media → $z/t$; varianza o desvío → $\chi^2/z$.
2. **¿Cuánto vale $n$?** $\ge30$ → **Normal**; $<30$ → **$t$** (media) o **$\chi^2$** (varianza).
3. **¿Qué dice $H_1$?** $>$ derecha · $<$ izquierda · $\neq$ bilateral → define **dónde** está la zona de rechazo y **si $\alpha$ se divide por 2**.

## Valores críticos que aparecen en el material

| Prueba | $\alpha$ | $\nu$ | Crítico | Fuente |
|---|:--:|:--:|:--:|---|
| $t$ bilateral | 0,05 | 24 | $\pm2{,}064$ | p.5 (pH) |
| $z$ derecha | 0,05 | — | $1{,}645$ | p.8, p.11 |
| $t$ derecha | 0,01 | 19 | $2{,}539$ | p.9 (ERP) |
| $t$ derecha | 0,05 | 19 | $1{,}729$ | p.9 (nota didáctica) |
| $\chi^2$ derecha | 0,05 | 24 | $36{,}42$ | p.12 |
| $z$ bilateral | 0,05 | — | $\pm1{,}96$ | TP10-3 |
| $t$ izquierda | 0,01 | 4 | $-3{,}75$ | TP10-4 |
| $\chi^2$ derecha | 0,05 | 14 | $23{,}7$ | TP10-6 |

## 🔗 Relacionado
[[Prueba de hipótesis para la media]] · [[Prueba de hipótesis para la varianza]] · [[Nivel de significación y región crítica]] · [[Pasos del test de hipótesis]] · [[Hipótesis nula y alternativa]] · [[Cuadro resumen de intervalos de confianza]] (equivalente en estimación)
