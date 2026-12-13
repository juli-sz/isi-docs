---
tags: [pye-u9, hipotesis, concepto]
aliases: [Lógica del test de hipótesis, De la estimación a la decisión, Teoría de la decisión estadística]
---
# 🧭 Lógica de la prueba de hipótesis

*(U9 p.2, p.6; Apunte 2020 pp.145-150; TP10.)*

## De la estimación a la decisión (p.2)

| Aspecto | Estimación (U8) | Decisión / Prueba de hipótesis (U9) |
|---|---|---|
| **Pregunta** | ¿Cuánto vale el parámetro? | ¿El parámetro puede valer $\mu_0$? |
| **Punto de partida** | Parámetro **desconocido** | Valor supuesto $\mu_0$ **conocido** (proveedor, norma, historial) |
| **Resultado** | **Intervalo de confianza** | **Rechazar / no rechazar** $H_0$ |
| **Herramienta** | $\bar x,\ S_x,\ z,\ t,\ \chi^2$ | $z_1$ o $t_1$ calculado **vs.** $z_c$ o $t_c$ crítico |

- En la **U8** se construye un intervalo; en la **U9** alguien da un valor ($\mu_0$) y los datos **deciden si sigue siendo compatible** con lo observado.
- Siempre hay: un **valor supuesto**, **datos muestrales** y una **decisión binaria**.

> [!example] Las dos situaciones de la curtiembre (p.2)
> - **A (rodillos):** el proveedor garantiza vida media de **1.500 h**; el jefe de mantenimiento sospecha fallas prematuras → ¿dice la verdad?
> - **B (pH):** la norma exige **pH = 3,80**; se midieron 25 muestras → ¿el proceso está centrado o se descentró?

## La idea de fondo

1. Se **supone cierto** el valor $\mu_0$ ($H_0$) y se calcula **cuán lejos** cae $\bar x$ de $\mu_0$, **medido en errores estándar** (estadístico de prueba).
2. Si el estadístico cae **"lejos"** (zona de rechazo) → es muy improbable que la diferencia sea azar → se **rechaza** $H_0$ (la diferencia es **significativa**).
3. Si cae **"cerca"** → la diferencia se explica por la variabilidad normal del muestreo → **no se rechaza** (Apunte 2020, 4º paso: "lejos" y "cerca" se objetivan con el **valor crítico** que fija $\alpha$).

$$\text{estadístico}=\frac{\text{estimador}-\text{valor supuesto en }H_0}{\text{error estándar}}$$

## Vocabulario correcto (p.6)

> [!warning] Nunca "aceptar H₀"
> - Se dice **"rechazar $H_0$"** o **"no rechazar $H_0$"**.
> - **No rechazar** no significa que $H_0$ sea verdadera: significa que los datos **no alcanzan para refutarla**.
> - $\alpha$ lo fija **quien encarga la prueba, ANTES** de calcular el estadístico; si se fija después se puede manipular la conclusión.

> [!example] Por qué "no rechazar" ≠ "aceptar" (pregunta 3 de p.7)
> En el pH de la U9, con $\alpha=0{,}01$ el estadístico $t_1=-2{,}296$ **no** supera el crítico $2{,}797$: no se rechaza $\mu=3{,}80$, pero eso **no prueba** que el pH sea 3,80; con $n=25$ y esa dispersión, los datos simplemente no alcanzan a refutarlo.

## 🔗 Relacionado
[[Hipótesis nula y alternativa]] · [[Pasos del test de hipótesis]] · [[Nivel de significación y región crítica]] · [[Errores tipo I y II y potencia]] · [[Unidad 8 - Estimación de parámetros/index|Unidad 8]] · [[Cuadro resumen de intervalos de confianza]]
