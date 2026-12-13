---
tags: [pye-u2, asimetria, forma]
aliases: [Coeficiente de asimetría, Asimetría de Pearson, Asimetría de Bowley, Sesgo, Asimetría por cuartiles]
---
# ↔️ Asimetría

*(U2 p.22-24; apunte 2020 §2.4; TP2/TP3 (otros años); Guía TP ISI 2025 TP2 (teoría breve); pregunterio "Distribución de frecuencias" #2 y "Medidas…" #1; parciales 2012/2020/2021.)*

Mide **cuánto se aparta de la simetría** la forma de la distribución y sirve para decidir **si la media es una medida representativa**.

| Forma | Posición de las medidas | Cola | Mayor frecuencia |
|---|---|---|---|
| **Simétrica** | $\bar x=Me=Mo$ | pareja | centro |
| **Asimétrica positiva** (a la derecha) | $Mo<Me<\bar x$ | **larga a la derecha** | a la **izquierda** |
| **Asimétrica negativa** (a la izquierda) | $\bar x<Me<Mo$ | **larga a la izquierda** | a la **derecha** |

> [!question] Pregunterio
> - **Distribución #2:** asimetría **positiva** ⟹ la **mayor frecuencia** está a la **izquierda** (a).
> - **Medidas #1:** $Me>\bar x$ ⟹ asimetría **negativa**.
> - **Parcial 2020:** asimetría negativa ⟹ $\bar x<Me$.

## Coeficientes

**De Pearson** (la cátedra usa por defecto la que emplea la **mediana**):

$$As=\frac{3(\bar x-Me)}{S}\qquad\qquad As_1=\frac{\bar x-Mo}{S}$$

**De Bowley (por cuartiles; apunte 2020 y TP):**

$$As_q=\frac{Q_3-2Q_2+Q_1}{Q_3-Q_1}$$

| Valor | Interpretación |
|---|---|
| $As=0$ | **simétrica** |
| $As>0$ | asimetría **positiva** |
| $As<0$ | asimetría **negativa** |
| $\lvert As\rvert\le0{,}2$ | **asimetría leve**: la **media es representativa** |
| $\lvert As\rvert>0{,}2$ | asimetría **marcada**: conviene la **mediana** |

> [!important] Criterio de la cátedra
> Con $\lvert As\rvert\le0{,}2$ se usa la **media** (junto con $S$); si es mayor, **mediana** (junto con $R_i$), porque la media se ve arrastrada por la cola. También ayuda el [[Diagrama de cajas y bigotes]].

## Ejemplos resueltos

| Caso | Cálculo | Resultado |
|---|---|---|
| **Caudal** (p.23; $\bar x=1{,}170$, $Me=1{,}170$, $S=0{,}367$) | $As=\dfrac{3(1{,}170-1{,}170)}{0{,}367}$ | **0** ⟹ simétrica ⟹ usar la **media** |
| **Fallas por cuero** (p.23; $\bar x=3{,}7$, $Me=4$, $S=1{,}83$) | $As=\dfrac{3(3{,}7-4)}{1{,}83}$ | **−0,49** ⟹ asimetría **negativa**, $>0{,}2$ en valor absoluto ⟹ usar la **mediana** |
| **Fallas, por cuartiles** ($Q_1=2$, $Q_2=4$, $Q_3=5$) | $As_q=\dfrac{5-8+2}{3}$ | **−0,33** (también negativa; cálculo propio) |
| **Ignición n=40** (parcial modelo; $\bar x=11{,}125$, $Mo=8{,}33$, $Me=10$) | $As_1=0{,}48$ ; $As=0{,}58$ | **positiva**, media **no** representativa |
| **Tiempo perdido n=50** | $As=0{,}09$ | prácticamente **simétrica**; media representativa |
| **TP3 ej. 3 (ignición, n=65; mismos datos del TP2 ej. 7)** | $As_1=0{,}145$ ; $As_q=0{,}039$ | $<0{,}2$ ⟹ usar la **media** |

> [!warning] ⚠️ Qué fórmula de Pearson usar
> La presentación y la guía 2025 usan **$3(\bar x-Me)/S$** por defecto; las **resoluciones de TP y parciales viejos** usan **$(\bar x-Mo)/S$** (con moda) y/o Bowley. Son valores **distintos** (p. ej. TP3 ej. 3: 0,145 con moda). Usá la que **pida el enunciado**; si no dice, la de la **mediana**.

## Asimetría y problemas de proceso (Guía TP ISI 2025)

- En un **boxplot**: la **mediana pegada a $Q_1$** y bigote superior largo ⟹ asimetría **positiva** (tiempos de respuesta con **picos de demora**).
- Con **atípicos altos** (paquetes perdidos de la conexión B: 55, 110, 63 %) la media (36,5) se aleja de la mediana (28) ⟹ $As\approx0{,}91$: **positiva marcada**; para resumir ese grupo conviene $Me$ y $R_i$.

## 🔗 Relacionado
[[Media, mediana y moda]] · [[Cuartiles, deciles y percentiles]] · [[Diagrama de cajas y bigotes]] · [[Medidas de dispersión]] · [[Preguntas PYE U2]]
