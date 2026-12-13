---
tags: [pye-u5-6, aproximaciones, binomial, poisson, hipergeometrica, normal]
aliases: [Aproximación de Poisson a la binomial, Aproximación binomial a hipergeométrica, Aproximación binomial normal]
---
# 🔁 Aproximaciones entre distribuciones

*(U5-6 p.7, p.13, p.21; "Para resolver ejercicios" TP.7; TP7 ej.8, 11, 20; Guía TP 2025 TP5 caso II.4b.)* El material **solo trata dos aproximaciones con reglas explícitas**; la tercera aparece como pregunta abierta.

```mermaid
flowchart LR
    H["Hipergeométrica<br/>(sin reposición)"] -->|"n/N menor que 0,05"| B["Binomial"]
    B -->|"n mayor que 100 y p menor que 0,01<br/>o n·p ≤ 10"| P["Poisson<br/>λ = n·p"]
    B -.->|"n·p ≥ 5 y n·q ≥ 5<br/>(solo planteada)"| N["Normal"]
```

## 1. Hipergeométrica → Binomial (p.13)

- **Regla práctica:** si $\dfrac{n}{N}<0{,}05$, se puede usar **Binomial** como aproximación **aunque el muestreo sea sin reposición**.
- **Por qué:** el factor de corrección $\dfrac{N-n}{N-1}\approx1$ y la probabilidad casi no cambia entre extracciones; con $p=X/N$ queda $E=np$ y $V\approx npq$.
- Pregunta de la p.14: con $n/N=0{,}03$ el FCF $\approx0{,}97$ ⟹ **se justifica** la binomial.

## 2. Binomial → Poisson (p.7)

- **Criterio de la cátedra:** $n>100$ **y** $p<0{,}01$, **o** $n\cdot p\le10$, cuando el evento no ocurre en un espacio/tiempo continuo. El parámetro es $\lambda=n\cdot p$.
- **Por qué:** con $n\to\infty$ y $p\to0$ la fórmula binomial **tiende** a la de Poisson (deducción en p.7-9 y Anexo).

> [!example] TP7 ej.8: 0,8 % de fusibles defectuosos, muestra de 400; $P(x=4)$
> $\lambda=400\cdot0{,}008=3{,}2$ ⟹ $P(4)=\dfrac{e^{-3{,}2}\cdot3{,}2^4}{4!}=\mathbf{0{,}178}$. Con la binomial exacta: $\binom{400}{4}0{,}008^4\,0{,}992^{396}=0{,}1788$ ⟹ la aproximación es muy buena. *(Comparación propia.)*

> [!example] Otros usos de $\lambda=np$ con $n$ grande y $p$ chica
> - TP7 ej.11: $p=0{,}001$, $n=1200$ ⟹ $\lambda=1{,}2$; $P(2)=0{,}2168$; $P(x>2)=1-0{,}3011-0{,}3614-0{,}2168=\mathbf{0{,}1207}$.
> - TP7 ej.20: $p=0{,}001$, $n=3000$ ⟹ $\lambda=3$; $E=3$; $P(0)=e^{-3}=0{,}0498$; $P(x\ge1)=0{,}9502$.
> - Guía 2025 TP5 II.4b: porosidad "como evento raro", aproximando con Poisson ($\lambda=9{,}6$ en el turno).

> [!warning] ⚠️ Los criterios de la cátedra no coinciden entre fuentes
> - **Presentación U5-6 (p.7):** $n>100$ y $p<0{,}01$, o $np\le10$.
> - **Resumen de alumno ("Para resolver ejercicios", TP.7):** $n>30$ y $np<5$.
> - Los ejercicios del TP7 (ej.8 con $n=400$; ej.20 con $n=3000$) caen **dentro de ambas** reglas. Para el examen, **usar la de la presentación actual** y, ante la duda, justificar con "$n$ grande, $p$ chica".

## 3. Binomial → Normal (solo planteada, p.21)

- La presentación **no desarrolla** esta aproximación: la deja como **pregunta para razonar** ("investigue la regla $np\ge5$ y $nq\ge5$ y aplíquela al caso con $n=10$, $p=0{,}12$").
- Aplicando esa regla: $np=1{,}2<5$ ⟹ **no corresponde** aproximar con normal (la distribución es muy asimétrica). *(Resultado de aplicar la regla enunciada; no hay resolución en el material.)*
- La normalidad para sumas/promedios se retoma con el **Teorema Central del Límite** en la Unidad 7.

> [!info] Qué **no** trata el material
> No hay aproximación de Poisson a normal ni **corrección por continuidad**; no inventarlas en un examen de esta cátedra si no figuran en la teoría.

## 🔗 Relacionado
[[Distribución binomial]] · [[Distribución de Poisson]] · [[Distribución hipergeométrica]] · [[Distribución normal]] · [[Cómo elegir la distribución]]
