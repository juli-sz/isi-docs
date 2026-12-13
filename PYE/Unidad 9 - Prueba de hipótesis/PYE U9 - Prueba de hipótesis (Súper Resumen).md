---
tags: [pye-u9, resumen]
aliases: [Súper Resumen U9 PYE, Resumen U9 PYE]
---
# PYE · U9 — Prueba de hipótesis (Súper Resumen)

> [!info] Datos de la unidad
> **Materia:** Probabilidad y Estadística (PYE) — ISI, UTN FRRe. Docente: Dra. Ing. Mariel Cáceres.
> **Fuentes:** presentación [[U9 Test Hip.pdf|U9 Test Hip]] (`p.N` = página) · guía de TP 10 ([[TP10-Teoria de la Decision Estadistica.docx]]) · apunte de cátedra 2020 (`Otros años/Prob_Estad-T-2020 APUNTE.pdf`, cap. 7) · parciales 2020-2021. Detalle en [[Bibliografía PYE]].
> **Cómo leerlo:** donde el material se contradice o es ambiguo queda marcado con `⚠️`. Convención de la cátedra: $S_x$ = desvío con divisor $n$.

## 🗺️ Mapa de la unidad

```mermaid
mindmap
  root((U9: Prueba<br/>de hipótesis))
    Lógica
      Valor supuesto mu0
      Rechazar o no rechazar H0
    Hipótesis
      H0 siempre igualdad
      H1 mayor menor o distinto
    6 pasos
      Datos y estadístico
      alfa y valor crítico
      Regla de decisión
    Errores
      Tipo I alfa se controla
      Tipo II beta
      Potencia 1 menos beta
    Pruebas
      Media z o t
      Varianza z o chi cuadrado
    Valor p
      p menor o igual a alfa rechaza
```

> [!tip] El hilo conductor
> En la **U8** el parámetro era desconocido y se **estimaba**; en la **U9** alguien da un valor $\mu_0$ y se **decide** si los datos lo contradicen. Se **supone cierto $H_0$**, se mide **cuán lejos** cae la muestra (en errores estándar) y se compara con un **valor crítico** fijado por $\alpha$. Resultado: **rechazar** o **no rechazar** $H_0$ (**nunca "aceptar"**), sabiendo que se puede cometer un **error de tipo I** ($\alpha$) o de **tipo II** ($\beta$).

---

# 1. De la estimación a la decisión (p.2)

Detalle: [[Lógica de la prueba de hipótesis]].

- **Estimación (U8):** parámetro desconocido → **intervalo de confianza**. **Decisión (U9):** valor supuesto $\mu_0$ conocido → **rechazar / no rechazar $H_0$**.
- Herramienta: $z_1$ o $t_1$ calculado **vs.** $z_c$ o $t_c$ crítico.
- **Vocabulario (p.6):** "rechazar" o "no rechazar" $H_0$, **nunca "aceptar"**; $\alpha$ se fija **antes** y lo fija **quien encarga** la prueba.

# 2. Hipótesis nula y alternativa (p.3)

Detalle: [[Hipótesis nula y alternativa]].

- $H_0:\ \mu=\mu_0$ → **siempre igualdad**, con el valor supuesto.
- $H_1$ → mismo número, solo cambia el signo:

| $H_1$ | Prueba | Se quiere detectar |
|---|---|---|
| $\mu>\mu_0$ | Unilateral **derecha** | un **aumento** |
| $\mu<\mu_0$ | Unilateral **izquierda** | una **disminución** |
| $\mu\neq\mu_0$ | **Bilateral** | desvío en **cualquier** dirección (especificaciones: pH, peso) |

- **Parcial:** mejora de productividad **sin postular nuevo parámetro** → $H_1:\mu>\mu_0$.

# 3. Los 6 pasos (p.3-5, p.20)

Detalle: [[Pasos del test de hipótesis]].

1. **$H_0$** · 2. **$H_1$** · 3. **Datos muestrales** (y elegir $Z$ / $t$ / $\chi^2$) · 4. **Estadístico de prueba** · 5. **Criterio objetivo** ($\alpha$ y valor crítico) · 6. **Decisión**.

> [!example] pH del baño de curtido (p.3-5)
> $H_0:\mu=3{,}80$; $H_1:\mu\neq3{,}80$; $n=25$, $\bar x=3{,}65$, $S_x=0{,}32$; $\alpha=0{,}05$.
> $t_1=\dfrac{3{,}65-3{,}80}{0{,}32/\sqrt{24}}=-2{,}296$; $t_c=\pm2{,}064$ ($\nu=24$) → $2{,}296\ge2{,}064$ → **rechazar $H_0$**: el pH ya no es 3,80.

# 4. Nivel de significación y región crítica (p.5)

Detalle: [[Nivel de significación y región crítica]].

- $\alpha=P(\text{rechazar }H_0\mid H_0\text{ verdadera})$ · usuales **0,01 · 0,05 · 0,10**.
- **Regla universal:** $\lvert\text{estadístico}\rvert\ge\lvert\text{valor crítico}\rvert$ → **rechazar** ("la diferencia es significativa").
- **$\alpha$ menor ⇒ zona de rechazo menor** (siempre) ⇒ cuesta más rechazar. La conclusión **puede depender de $\alpha$** (ERP, p.9).

# 5. Errores tipo I y II y potencia (p.7)

Detalle: [[Errores tipo I y II y potencia]].

| | $H_0$ verdadera | $H_0$ falsa |
|---|---|---|
| **No rechazar** | ✓ correcto | **Error tipo II ($\beta$)** |
| **Rechazar** | **Error tipo I ($\alpha$)** | ✓ correcto |

- **Tipo I ($\alpha$):** se **fija de antemano** (el que se controla). **Tipo II ($\beta$):** no se fija a la vez que $\alpha$.
- **$\alpha\downarrow\Rightarrow\beta\uparrow$.** Para bajar $\beta$ sin tocar $\alpha$: **aumentar $n$**.
- **Potencia $=1-\beta$** ⚠️ figura en la portada pero **la presentación no la desarrolla**.

# 6. Prueba para la media (p.4, p.8-9)

Detalle: [[Prueba de hipótesis para la media]].

- $n\ge30$: $z_1=\dfrac{\bar x-\mu_0}{S_x/\sqrt n}$ · $n<30$: $t_1=\dfrac{\bar x-\mu_0}{S_x/\sqrt{n-1}}$, $\nu=n-1$.
- Ejemplos: **tambor** $z_1=2{,}856>1{,}645$ → rechaza · **ERP** $t_1=2{,}238<2{,}539$ ($\alpha=0{,}01$) → **no** rechaza.

# 7. Prueba para la varianza (p.11-12)

Detalle: [[Prueba de hipótesis para la varianza]].

- $n\ge30$: $z_1=\dfrac{S_x-\sigma_0}{\sigma_0/\sqrt{2n}}$ · $n<30$: $\chi_1^2=\dfrac{n\,S_x^2}{\sigma_0^2}$, $\nu=n-1$ (**asimétrica, solo valores positivos**).
- Ejemplos: tambor $z_1=2{,}147>1{,}645$ → rechaza · pH $\chi_1^2=12{,}80<36{,}42$ → no rechaza.

# 8. ¿Qué estadístico usar? ¿Dónde se rechaza? (p.20)

Detalle: [[Cuándo usar z, t o chi cuadrado en pruebas]].

| Parámetro | $n$ | Estadístico | Distribución |
|---|---|---|---|
| Media $\mu$ | $\ge30$ | $z_1=\dfrac{\bar x-\mu_0}{S_x/\sqrt n}$ | Normal |
| Media $\mu$ | $<30$ | $t_1=\dfrac{\bar x-\mu_0}{S_x/\sqrt{n-1}}$ | $t$, $\nu=n-1$ |
| Desvío $\sigma$ | $\ge30$ | $z_1=\dfrac{S_x-\sigma_0}{\sigma_0/\sqrt{2n}}$ | Normal |
| Varianza $\sigma^2$ | $<30$ | $\chi_1^2=\dfrac{n\,S_x^2}{\sigma_0^2}$ | $\chi^2$, $\nu=n-1$ |

| $H_1$ | Región de rechazo ($z$ / $t$) | Región de rechazo ($\chi^2$) |
|---|---|---|
| **Derecha** ($>$) | $z_1\ge z_c$ | $\chi_1^2\ge\chi^2(\nu;1-\alpha)$ |
| **Izquierda** ($<$) | $z_1\le-z_c$ | $\chi_1^2\le\chi^2(\nu;\alpha)$ |
| **Bilateral** ($\neq$) | $\lvert z_1\rvert\ge z_c$ (área $\alpha/2$ por cola) | fuera de $[\chi^2(\nu;\alpha/2);\ \chi^2(\nu;1-\alpha/2)]$ |

⚠️ Umbral: el texto dice $n\ge30$ grande; el resumen (p.20) y el apunte 2020 dicen $n>30$ / $n\le30$.

# 9. Método del valor p (p.13-16)

Detalle: [[Método del valor p]].

- **Valor-p** = $P(\text{estadístico igual o más extremo}\mid H_0\text{ verdadera})$. Derecha $P(Z\ge z_1)$ · izquierda $P(Z\le z_1)$ · bilateral $2\,P(Z\ge\lvert z_1\rvert)$.
- **$p\le\alpha\Rightarrow$ rechazar.** Misma decisión que el método clásico, pero informa **cuánto margen** hay.
- ⚠️ **$p$ NO es la probabilidad de que $H_0$ sea verdadera.**
- Tambor: $p=0{,}0021$ (rechaza hasta con $\alpha=0{,}01$) · espesor: $p=0{,}2386$ (no rechaza).

# 10. Problemas aplicados e integrador (p.17-19)

Detalle: [[Problemas aplicados de prueba de hipótesis]].

- Cr$^{3+}$ en efluente, rodillos del proveedor y ERP: media (z/t) **y** varianza ($\chi^2$/z).
- Integrador: espesor (bilateral, no rechaza), fallas ($\mu<3{,}70$, rechaza por poco), carga del ERP ($\mu>4{,}00$, no rechaza). ⚠️ Las consignas de p.18 son de estimación (U8).

---

## ✅ Qué tenés que saber hacer

1. **Formular $H_0$ y $H_1$** a partir del enunciado y decidir si es **uni o bilateral**.
2. Aplicar los **6 pasos** para una **media** ($z$ o $t$) y una **varianza** ($\chi^2$ o $z$), y **concluir con $\alpha$** en palabras.
3. **Definir error I y II**, saber **cuál se controla**, qué pasa con $\beta$ al bajar $\alpha$ y que la **potencia es $1-\beta$**.
4. Calcular el **valor-p** y decidir con $p\le\alpha$; **interpretarlo bien**.
5. Reconocer cuándo **la decisión cambia con $\alpha$**.

## ⚠️ Errores típicos de examen

- Decir **"se acepta $H_0$"** (correcto: "no se rechaza").
- **Fijar $\alpha$ después** de ver el estadístico.
- $H_1$ **mal orientada** (tiempos que deben bajar → $\mu<\mu_0$; límite que no debe superarse → $\mu>\mu_0$).
- **No dividir $\alpha$ por 2** en la bilateral.
- Usar $\sqrt n$ en lugar de **$\sqrt{n-1}$** en $t$ con $S_x$; o $\nu=n$ en lugar de $n-1$.
- Usar $\sigma_0$ en vez de **$\sigma_0^2$** en $\chi^2$.
- Interpretar el valor-p como **probabilidad de $H_0$**.

→ Checklist de preguntas: [[Preguntas PYE U9]] · Todas las fórmulas: [[Formulario PYE]] · Siguiente: [[Unidad 10 - Regresión y correlación/index|Unidad 10]].
