---
tags: [pye-u5-6, integrador, binomial, poisson, hipergeometrica, normal]
aliases: [Problema integrador, Caso integrador curtiembre, Cueros del Norte]
---
# 🏭 Problema integrador de distribuciones

*(U5-6 p.24; Guía TP 2025 "Problema integrador (Unidades 3, 4, 5, 6 y 7)".)* Consigna: **indicar qué distribución aplica y por qué** en cada ítem. La presentación **no trae las respuestas**: lo de abajo es **resolución propia** (con la Tabla Nº 1 de la cátedra), para chequear el método.

## Datos (curtiembre "Cueros del Norte", p.24)

| Bloque | Datos |
|---|---|
| **Lote de cueros** | $N=80$; 10 con defecto no visible ⟹ $p=\frac{10}{80}=0{,}125$ |
| **Bombeo** | 4 bombas **independientes**, $P(\text{falla en un turno})=0{,}05$ c/u |
| **Microcortes** | Poisson con $\lambda=1{,}5$ por turno |
| **ERP** | guía de despacho $X\sim N(\mu=45\ \text{s};\ \sigma=8\ \text{s})$; plazo máximo 60 s |

## Resolución

**1) 12 cueros con reposición, exactamente 1 con defecto** → **Binomial** (con reposición ⟹ independencia, $p=0{,}125$ constante): $n=12$.
$P(X=1)=12\cdot0{,}125\cdot0{,}875^{11}\approx\mathbf{0{,}3453}$ · $E=12\cdot0{,}125=\mathbf{1{,}5}$ · $DS=\sqrt{12\cdot0{,}125\cdot0{,}875}\approx\mathbf{1{,}146}$.

**2) 15 cueros sin reposición, 2 defectuosos** → **Hipergeométrica** ($N=80$, $X=10$, $n=15$, $x=2$). No puede usarse la binomial **directamente** porque al no reponer, $p$ **cambia** en cada extracción (sucesos condicionales) y además $n/N=\frac{15}{80}=0{,}19>0{,}05$.
$P(x=2)=\dfrac{\binom{10}{2}\binom{70}{13}}{\binom{80}{15}}\approx\mathbf{0{,}3219}$.
$FCF=\dfrac{N-n}{N-1}=\dfrac{65}{79}\approx0{,}823$ ⟹ $V_{hiper}=15\cdot0{,}125\cdot0{,}875\cdot0{,}823\approx\mathbf{1{,}350}$ frente a $V_{binom}=15\cdot0{,}125\cdot0{,}875=\mathbf{1{,}641}$: la hipergeométrica tiene **menos variabilidad** (al no reponer se "agota" la incertidumbre).

**3) Las 4 bombas** → **Binomial** ($n=4$, $p=0{,}05$, independientes).
$P(\text{ninguna falla})=0{,}95^4\approx\mathbf{0{,}8145}$ · $P(\text{al menos 1})=1-0{,}8145\approx\mathbf{0{,}1855}$.

**4) Microcortes** → **Poisson** ($\lambda=1{,}5$ por turno).
$P(X=2)=\dfrac{e^{-1{,}5}\cdot1{,}5^2}{2!}\approx\mathbf{0{,}2510}$ · $P(X>3)=1-[P(0)+P(1)+P(2)+P(3)]\approx\mathbf{0{,}0656}$.

**5) Guía de despacho** → **Normal** (variable continua, tiempo).
$z=\dfrac{60-45}{8}=1{,}875\approx1{,}88$ ⟹ $P(X\le60)=0{,}50+A(1{,}88)=0{,}50+0{,}4699\approx\mathbf{0{,}970}$ (97,0 %).
Con $\mu=52$: $z=\dfrac{60-52}{8}=1{,}00$ ⟹ $0{,}50+0{,}3413=\mathbf{0{,}8413}$ (84,1 %).

**6) Integrador** (los eventos se consideran **independientes**, por lo que se **multiplican**):

$$P(\text{todo bien})=P(0\text{ bombas})\cdot P(0\text{ o }1\text{ microcortes})\cdot P(\text{guía}\le60)\cdot P(0\text{ o }1\text{ defectuosos en }12)$$

| Factor | Valor |
|---|:--:|
| 0 bombas falladas | $0{,}8145$ |
| 0 o 1 microcortes: $e^{-1{,}5}(1+1{,}5)$ | $0{,}5578$ |
| Guía dentro del plazo | $0{,}9699$ |
| 0 o 1 defectuosos en 12 (binomial, $p=0{,}125$): $0{,}875^{12}+0{,}3453$ | $0{,}5467$ |
| **Producto** | $\mathbf{\approx0{,}241}$ |

⟹ **≈ 24 %**: el lote **no está en condiciones de despacharse** con garantía.

> [!warning] ⚠️ Ambigüedad en el ítem 6
> La consigna dice "0 o 1 defectuosos en una muestra de 12" **sin aclarar** si es con o sin reposición. Con **hipergeométrica** ($N=80$, $X=10$, $n=12$) el factor vale $0{,}5358$ y el producto $\approx0{,}236$. **En ambos casos < 50 %**, así que la conclusión no cambia.

> [!example] ⚙️ Toma de decisión (seguro de exportación: "todo bien" > 50 %)
> **No se cumple** ($\approx24\,\%<50\,\%$). ¿Qué mejora tiene más impacto? Llevando **cada factor a 1** de a uno: bomba → $0{,}296$; ERP → $0{,}248$; **calidad del cuero → $0{,}441$**. La **calidad del cuero** (el factor más bajo de los tres) es la que más eleva la probabilidad compuesta; mejorar el ERP casi no cambia nada (ya está en 0,97). Ni siquiera con calidad perfecta se llega al 50 %: habría que mejorar **también** los microcortes (factor 0,558).

## Variante de la Guía 2025: problema integrador (U3-7)

| Planteo | Modelo | Resultado (calculado) |
|---|---|---|
| 10 computadoras, software ineficiente ($p=0{,}5$ de no infectarse): $P(x\ge8)$ | Binomial | $\frac{56}{1024}=\mathbf{0{,}0547}$ |
| $P(x\ge2)$ con las mismas condiciones | Binomial | $1-\frac{11}{1024}=\mathbf{0{,}9893}$ |
| 20 empleados, 6 sin calzado, inspectores eligen 5: $P(x=3)$ sin calzado | Hipergeométrica | $\frac{\binom63\binom{14}{2}}{\binom{20}{5}}=\mathbf{0{,}1174}$ |
| $P(\text{todos usan calzado})$ ($x=0$) · $E(x)$ | Hipergeométrica | $\mathbf{0{,}1291}$ · $5\cdot\frac{6}{20}=\mathbf{1{,}5}$ |
| Llamadas $N(\mu=240;\ \sigma=40)$ s: $P(X<180)$ | Normal | $z=-1{,}5$ ⟹ $0{,}50-0{,}4332=\mathbf{0{,}0668}$ |
| $P(180\le X\le300)$ | Normal | $z=\mp1{,}5$ ⟹ $2\cdot0{,}4332=\mathbf{0{,}8664}$ |

El 6,68 % de llamadas < 180 s es **menor** que el 25 % que acumula el cuartil 1 ⟹ el área de las llamadas < 180 s es **menor** que el área de $Q_1$ (el $Q_1$ está en $z\approx-0{,}67$, es decir en $\approx213$ s).

## 🔗 Relacionado
[[Cómo elegir la distribución]] · [[Distribución binomial]] · [[Distribución de Poisson]] · [[Distribución hipergeométrica]] · [[Distribución normal]] · [[Manejo de la tabla normal (casos)]]
