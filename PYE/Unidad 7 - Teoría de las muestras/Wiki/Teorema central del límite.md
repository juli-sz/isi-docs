---
tags: [pye-u7, muestras, tcl]
aliases: [TCL, Teorema Central del Límite]
---
# 🔔 Teorema central del límite

*(U7 p.4 y p.9-10; Apunte 2020 cap. 6.1.)*

## Enunciado

Cuando $n\to\infty$, la distribución muestral de las medias se aproxima a una **Normal**, **independientemente de la forma de la distribución original** de $x_i$:

$$\bar x\sim N\!\left(\mu;\ \frac{\sigma^2}{n}\right)\ \text{si } n\ \text{es suficientemente grande}$$

En muestreo **sin reposición**: $\bar x\sim N\!\left(\mu;\ \dfrac{\sigma^2}{n}\cdot\dfrac{N-n}{N-1}\right)$.

> [!info] Forma "de la suma" (apunte 2020)
> Si $X_1,\dots,X_n$ son independientes e idénticamente distribuidas, $S_n=\sum X_i$ es aproximadamente $N(n\mu;\,n\sigma^2)$. Estandarizando: $Z=\dfrac{S_n-n\mu}{\sqrt n\,\sigma}=\dfrac{\bar x-\mu}{\sigma/\sqrt n}\to N(0;1)$.

## ¿Qué tan grande debe ser $n$? (p.9)

| Distribución original | $n$ suficiente |
|---|---|
| **Normal** | el resultado es **exacto** para cualquier $n\ge1$ |
| Simétrica y unimodal (no Normal) | $n\ge15$ suele alcanzar |
| Asimétrica o de colas pesadas | se recomienda $n\ge30$ |
| **Regla general** de consenso en ingeniería | **$n\ge30$** |

> [!tip] Por qué vale oro en ingeniería
> Permite usar la **Normal** para calcular probabilidades (y armar IC) sobre $\bar x$ aunque la variable original (tiempo entre fallas, contenido de cromo, nº de errores) sea **asimétrica, discreta o desconocida**.

## Ejemplos de la cátedra

> [!example] Tanino en el baño de curtido (p.9) — original asimétrica
> $\mu=12{,}0$ g/L, $\sigma=2{,}5$ g/L, $n=36$ ⟹ $\sigma_{\bar x}=\dfrac{2{,}5}{6}=0{,}417$ g/L ⟹ $\bar x\sim N(12{,}0;\,0{,}174)$.
> $P(\bar x<11{,}5)$: $z=\dfrac{11{,}5-12{,}0}{0{,}417}=-1{,}20$ ⟹ $0{,}50-0{,}3849=\mathbf{0{,}1151}$.

> [!example] Tiempo entre fallas, exponencial (p.9-10)
> $\mu=\sigma=80$ h, $n=40$ ⟹ $\sigma_{\bar x}=\dfrac{80}{\sqrt{40}}\approx12{,}65$ h ⟹ $\bar x\sim N(80;\,160)$.
> $P(\bar x>100)$: $z=\dfrac{100-80}{12{,}65}=1{,}58$ ⟹ $0{,}50-0{,}4429=\mathbf{0{,}0571}$ (umbral para alertas de mantenimiento preventivo).

> [!warning] ⚠️ Cuidado con $n$ chico
> En el ejemplo de control de espesor (p.4) se aplica la Normal con $n=4$. Eso solo es legítimo si la variable original es **normal** (o casi simétrica); con $n=4$ el TCL **no** está garantizado. Por eso los demás ejemplos de la cátedra para variables asimétricas usan $n\ge36$ (tanino, tiempo de ciclo del integrador).

> [!example] Decisión de ingeniería (p.10)
> Para $\sigma_{\bar x}\le0{,}25$ g/L con $\sigma=2{,}5$ g/L: $\dfrac{2{,}5}{\sqrt n}\le0{,}25\Rightarrow\sqrt n\ge10\Rightarrow n\ge\mathbf{100}$. A 8 min por medición son $800$ min $\approx13{,}3$ h de laboratorio: hay que evaluar si es operativamente factible.

## 🔗 Relacionado
[[Distribución muestral de la media]] · [[Muestreo sin reposición y factor de corrección]] · [[Cálculo de probabilidades con la media muestral]] · [[Intervalo de confianza para la media (muestra grande)]]
