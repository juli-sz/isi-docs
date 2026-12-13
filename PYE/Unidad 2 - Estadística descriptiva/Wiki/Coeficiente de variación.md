---
tags: [pye-u2, dispersion, cv]
aliases: [CV, Coeficiente de variación, Dispersión relativa, Variabilidad relativa]
---
# ⚖️ Coeficiente de variación

*(U2 p.21; TP3 (otros años) ej. 5-8; Guía TP ISI 2025 TP2 (servidores A/B, RAM); parciales 2020/2021 (envasadoras, LED); pregunterio #2, #11, #14.)*

La desviación estándar depende de la **unidad** y de la **magnitud** de los datos. El **CV** la expresa **relativa a la media**: es **adimensional** (se da en %).

$$CV=\frac{S}{\lvert\bar x\rvert}\qquad CV\%=\frac{S}{\lvert\bar x\rvert}\cdot100$$

## Usos

1. **Comparar** la variabilidad de variables con **distinta unidad** (kg vs. mm) o **distinta media**.
2. **Juzgar** si la media es representativa: **CV ≤ 20 %** indica variabilidad relativa **adecuada** (criterio de la cátedra, p.21).
3. Comparar **precisión** entre procesos/instrumentos: **menor CV ⟹ más preciso/homogéneo**.

> [!important] Interpretación
> **Menor CV = menor variabilidad relativa = más preciso/regular.** CV mayor al 20 % → la **media no es tan representativa**; mirar asimetría y atípicos ([[Asimetría]]).

> [!example] Caudal de pintura (p.21)
> $S=0{,}367$ y $\bar x=1{,}17$ ⟹ $CV=0{,}313=\mathbf{31{,}3\%}$ ($>20\%$): variabilidad relativa **alta**.

> [!example] Fallas por cuero (p.21)
> $S=1{,}83$ y $\bar x=3{,}7$ ⟹ $CV=0{,}49=\mathbf{49\%}$.

## Comparaciones resueltas

| Problema | Cálculo | Conclusión |
|---|---|---|
| **TP3 ej. 5** (máquinas A y B: $S=130$ g con media 4958 g; $S=154$ g con media 5191 g) | $CV_A=0{,}0262$ ; $CV_B=0{,}0297$ | **B** tiene mayor dispersión absoluta **y** relativa; **A** es más precisa (menor CV) |
| **LED A y B** (parcial) | $CV_A=0{,}187$ ; $CV_B=0{,}165$ | **B** es más precisa |
| **TP3 ej. 6** (orégano vs. citronela) | $CV_{cit}=5{,}3\%$ ; $CV_{ore}=15{,}2\%$ | **Citronela** más homogénea |
| **TP3 ej. 1** (rechazos con −10 %) | $CV=20{,}5\%$ antes y después | El CV **no cambia** al multiplicar por una constante |

> [!warning] ⚠️ Error en la resolución del TP3 (ej. 6)
> La resolución dice que el orégano es "**más preciso porque tiene mayor CV**". Es **al revés**: a **menor CV mayor precisión**; la citronela (5,3 %) es la más precisa, el orégano (15,2 %) la menos.

## Cómo cambia el CV (pregunterio)

| # | Situación | Resultado |
|:--:|---|---|
| 11 | ¿Cuándo disminuye? | Si **disminuye la varianza** (c) |
| 14 | A todos los valores se les **suma una constante positiva** | **Menor** (b): $S$ no cambia pero $\bar x$ aumenta (con constante negativa aumentaría; el enunciado no da el signo, se interpreta positiva; resolución propia) |
| — | Todos los valores se **multiplican por $c$** | **No cambia** ($S$ y $\bar x$ se multiplican por $c$) |
| 2 | $CV=100\%$ | $S=\bar x$ |

> [!tip] Con media ≈ 0 el CV no sirve
> Si $\bar x$ es cercana a 0 (p.ej. temperaturas en °C) el CV **explota** y carece de sentido; el CV solo tiene sentido con variables en **escala de razón** ([[Escalas de medición]]).

> [!note] Tamaño de muestra
> Si **aumenta el CV** ⟹ **aumenta n** (recuperatorio 3er parcial, [[Tamaño de muestra y muestra piloto]]).

## 🔗 Relacionado
[[Medidas de dispersión]] · [[Variable estandarizada]] · [[Propiedades de media y varianza]] · [[Asimetría]] · [[Preguntas PYE U2]]
