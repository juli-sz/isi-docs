---
title: Formulario de PYE
description: Todas las fórmulas clave de Probabilidad y Estadística (U2 a U10) en una sola página, con la notación de la cátedra y guía de qué tabla usar.
tags: [pye, formulario]
---

# 🧮 Formulario PYE

Cada bloque enlaza a la nota donde está explicado. Notación de la cátedra: **$S_x$ y $S_x^2$ con divisor $n$**; $S_c^2$ con divisor $n-1$. Los **⚠️** marcan fórmulas donde el material tiene versiones distintas o contradicciones (el detalle está en la nota enlazada). Ruta: [[Ruta de estudio PYE]].

## U1 · Fundamentos

| Concepto | Fórmula |
|---|---|
| Muestreo sistemático (progresión) | $p=\dfrac{N}{n}$ (si no es entero: entero más próximo); arranque $a$ entre $1$ y $p$; elegidos $a,\ a+p,\ a+2p,\dots$ |
| Tamaño de muestra | ver [[#U8 · Estimación]] (crece con la variabilidad y baja con la tolerancia $d$) |

→ [[Muestreo sistemático]] · [[Tamaño de muestra y muestra piloto]]

## U2 · Estadística descriptiva

| Concepto | Fórmula |
|---|---|
| Frecuencias | $h_i=\dfrac{f_i}{n}$ · $F_i=F_{i-1}+f_i$ · $H_i\%=100\,\dfrac{F_i}{n}$ |
| Intervalos (Sturges) | $R=M-m$ · $N_i=1+3{,}3\log n$ (redondeo arriba) · $c=\dfrac{R}{N_i}$ (arriba) |
| Marca de clase | $X_i=\dfrac{L_i+L_s}{2}$ |
| Media | $\bar x=\dfrac{\sum x_if_i}{n}$ ; agrupados $\bar x=\dfrac{\sum X_if_i}{n}$ |
| Mediana (agrupados) ⚠️ | $Me=LI+c\,\dfrac{n/2-F_a}{f_m}$ (TP: $VLI$ en lugar de $LI$; en discreta agrupada es el verdadero límite) |
| Moda (agrupados) | $Mo=LI+c\,\dfrac{\Delta_1}{\Delta_1+\Delta_2}$ ; $\Delta_1=f_m-f_{ant}$, $\Delta_2=f_m-f_{post}$ |
| Cuartiles (agrupados) ⚠️ | $Q_k=LI+c\,\dfrac{kn/4-F_a}{f_{Q_k}}$ (Excel `CUARTIL.INC` no coincide con el cálculo a mano) |
| Rango intercuartil | $R_i=Q_3-Q_1$ |
| Varianza ⚠️ | $S^2=\dfrac{\sum(x_i-\bar x)^2f_i}{n}=\dfrac{\sum x_i^2f_i}{n}-\bar x^2$ (Excel usa $n-1$) |
| Desvío · desvío medio | $S=\sqrt{S^2}$ · $DM=\dfrac{\sum\lvert x_i-\bar x\rvert f_i}{n}$ |
| Coeficiente de variación | $CV=\dfrac{S}{\bar x}$ ($\le20\,\%$ = variabilidad adecuada; menor CV = más preciso) |
| Cambio de variable | $d=x\pm A$: $\bar d=\bar x\pm A$, $S_d^2=S_x^2$ · $d=c\,x$: $\bar d=c\bar x$, $S_d^2=c^2S_x^2$ |
| Variable estandarizada | $z=\dfrac{x-\bar x}{S}$ (media $0$, varianza $1$) |
| Asimetría de Pearson ⚠️ | $As=\dfrac{3(\bar x-Me)}{S}$ (por defecto) · $As_1=\dfrac{\bar x-Mo}{S}$ (TP viejos: usar la que pida el enunciado) |
| Asimetría de Bowley | $As_q=\dfrac{Q_3-2Q_2+Q_1}{Q_3-Q_1}$ |
| Simétrica si | $\lvert As\rvert\le0{,}2$ |
| Boxplot: atípicos fuera de | $[\,Q_1-1{,}5R_i;\ Q_3+1{,}5R_i\,]$ |

→ [[Distribución de frecuencias]] · [[Media, mediana y moda]] · [[Cuartiles, deciles y percentiles]] · [[Medidas de dispersión]] · [[Coeficiente de variación]] · [[Propiedades de media y varianza]] · [[Variable estandarizada]] · [[Asimetría]] · [[Diagrama de cajas y bigotes]]

## U3 · Probabilidad

| Concepto | Fórmula |
|---|---|
| Clásica (equiprobables) | $P(A)=\dfrac hn$ |
| Frecuencial | $P(A)=\lim\limits_{n_i\to\infty}\dfrac{f_i}{n_i}$ |
| Axiomas / complemento | $P(A)\ge0$ · $P(S)=1$ · $P(\bar A)=1-P(A)$ |
| **Adición** («A o B») | $P(A\ \text{o}\ B)=P(A)+P(B)-P(A\ \text{y}\ B)$ (excluyentes: sin el último término) |
| **Condicional** | $P(A/B)=\dfrac{P(A\cap B)}{P(B)}$ |
| Independencia | $P(A\cap B)=P(A)\,P(B)$ |
| **Multiplicación**, indep., orden fijo | $P(A_1)\,P(B_2)$ |
| Multiplicación, indep., sin orden | $P(A_1)P(B_2)+P(B_1)P(A_2)$ |
| Multiplicación, condicionales, orden fijo | $P(A_1)\,P(B_2/A_1)$ |
| Multiplicación, condicionales, sin orden | $P(A_1)P(B_2/A_1)+P(B_1)P(A_2/B_1)$ |
| «Al menos uno» | $1-P(\text{ninguno})$ |
| **Probabilidad total** | $P(A)=\sum_i P(A/E_i)\,P(E_i)$ |
| **Bayes** | $P(E_i/A)=\dfrac{P(A/E_i)\,P(E_i)}{\sum_jP(A/E_j)\,P(E_j)}$ |

→ [[Definiciones de probabilidad]] · [[Regla de la adición]] · [[Probabilidad condicional e independencia]] · [[Regla de la multiplicación]] · [[Probabilidad total]] · [[Teorema de Bayes]]

## U4 · Variable aleatoria

| Concepto | Fórmula |
|---|---|
| Cierre discreta / continua | $\sum p_i=1$ / $\int_{-\infty}^{+\infty}f(x)\,dx=1$ |
| Probabilidad continua | $P(a\le X\le b)=\int_a^bf(x)\,dx$ ; $P(X=x_0)=0$ |
| Acumulada | $F(x)=P(X\le x)$ ; $F(x_u)=\sum_{i\le u}p_i$ / $\int_{-\infty}^{x_u}f(t)\,dt$ |
| Uso de $F$ | $P(a<X\le b)=F(b)-F(a)$ · $P(X>x)=1-F(x)$ |
| **Esperanza** | $E(x)=\sum x_ip_i$ / $\int x\,f(x)\,dx$ |
| **Varianza** | $V(x)=\sum x_i^2p_i-[E(x)]^2$ / $\int[x-E(x)]^2f(x)\,dx$ ; $DS=\sqrt{V}$ |
| Propiedades de $E$ | $E(a+x)=a+E(x)$ · $E(ax)=aE(x)$ · $E(x+y)=E(x)+E(y)$ |
| Propiedades de $V$ ⚠️ | $V(x\pm A)=V(x)$ · $V(cx)=c^2V(x)$ (la U4 no las enuncia: valen las de la U2) |
| Decidir | comparar $E$ con el valor mínimo / el costo (ej.: $E<6$ ⟹ no conviene presentarse) |

→ [[Distribución de probabilidad discreta]] · [[Distribución de probabilidad continua]] · [[Función de distribución acumulada]] · [[Esperanza matemática]] · [[Varianza de una variable aleatoria]] · [[Propiedades de la esperanza y la varianza]] · [[Decisiones con esperanza matemática]]

## U5 y 6 · Distribuciones

| Concepto | Fórmula |
|---|---|
| **Binomial** | $P(X=x)=\dbinom nx p^xq^{n-x}$ ; $E=np$ ; $V=npq$ |
| Binomial acumulada | «a lo sumo $k$»: $\sum_{x\le k}$ · «al menos $k$»: $1-P(x<k)$ · «más de $k$»: $1-P(x\le k)$ |
| **Poisson** | $P(X=x)=\dfrac{e^{-\lambda}\lambda^x}{x!}$ ; $E=V=\lambda$ ; $\lambda=np$ |
| Proporcionalidad de $\lambda$ | $\lambda'=\lambda\cdot\dfrac tT$ (reescalar $\lambda$ y recién ahí aplicar la fórmula) |
| **Hipergeométrica** ⚠️ | $P(x)=\dfrac{\binom Xx\binom{N-X}{n-x}}{\binom Nn}$ ; $E=n\dfrac XN$ ; $V=npq\,\dfrac{N-n}{N-1}$ (el cuadro de p.23 omite el FCF) |
| **Normal** | $f(x)=\dfrac{1}{\sqrt{2\pi}\,\sigma}e^{-\frac12\left(\frac{x-\mu}{\sigma}\right)^2}$ ; $X\sim N(\mu,\sigma^2)$ (**2.º parámetro = varianza**) |
| **Estandarizada** | $z=\dfrac{x-\mu}{\sigma}\sim N(0,1)$ ; $x=\mu+z\,\sigma$ |
| Valores críticos | $0{,}90\to1{,}65$ · $0{,}95\to1{,}96$ · $0{,}99\to2{,}58$ |
| Hipergeométrica → binomial | $n/N<0{,}05$ |
| Binomial → Poisson ⚠️ | $n>100$ y $p<0{,}01$, o $np\le10$ (otras fuentes: $n>30$ y $np<5$; usar la de la presentación) |

Áreas con la Tabla Nº 1 ($A(z)=P(0\le Z\le z)$, solo $z\ge0$):

| Se pide | Área |
|---|---|
| $P(0\le Z\le a)=P(-a\le Z\le0)$ | $A(a)$ |
| $P(-a\le Z\le a)$ | $2A(a)$ |
| Signos opuestos $P(-a\le Z\le b)$ | $A(a)+A(b)$ |
| Mismo signo $P(a\le Z\le b)$ | $A(b)-A(a)$ |
| $P(Z\ge a)=P(Z\le-a)$ | $0{,}50-A(a)$ |
| $P(Z\le a)=P(Z\ge-a)$ | $0{,}50+A(a)$ |

→ [[Distribución binomial]] · [[Distribución binomial acumulada]] · [[Distribución de Poisson]] · [[Proporcionalidad en Poisson]] · [[Distribución hipergeométrica]] · [[Distribución normal]] · [[Variable estandarizada z]] · [[Manejo de la tabla normal (casos)]] · [[Cómo elegir la distribución]] · [[Aproximaciones entre distribuciones]]

## U7 · Teoría de las muestras

| Concepto | Fórmula |
|---|---|
| Muestras posibles | con reposición $N^n$ · sin reposición $\dbinom Nn$ |
| Media muestral (con reposición) | $E(\bar x)=\mu$ ; $V(\bar x)=\dfrac{\sigma^2}{n}$ ; $\sigma_{\bar x}=\dfrac{\sigma}{\sqrt n}$ |
| Media muestral (sin reposición) | $V(\bar x)=\dfrac{\sigma^2}{n}\cdot\dfrac{N-n}{N-1}$ ; $\sigma_{\bar x}=\dfrac{\sigma}{\sqrt n}\sqrt{\dfrac{N-n}{N-1}}$ |
| Cuándo usar el factor de corrección | si $n/N\ge0{,}05$ se incluye; si $n/N<0{,}05$ se omite |
| Desvío muestral ⚠️ | $E(S_x)=\sigma$ ; $V(S_x)=\dfrac{\sigma^2}{2n}$ ; $DS(S_x)=\dfrac{\sigma}{\sqrt{2n}}$ (insesgado solo aproximado, $n$ grande) |
| **TCL** | $\bar x\sim N\!\left(\mu;\ \dfrac{\sigma^2}{n}\right)$ si $n\ge30$ (simétrica: $n\ge15$; normal original: cualquier $n$) |
| Probabilidad sobre $\bar x$ | $z=\dfrac{\bar x-\mu}{\sigma_{\bar x}}$ y Tabla Nº 1 |

→ [[Conceptos de la teoría de las muestras]] · [[Distribución muestral de la media]] · [[Muestreo sin reposición y factor de corrección]] · [[Distribución muestral de la varianza y del desvío]] · [[Teorema central del límite]] · [[Cálculo de probabilidades con la media muestral]]

## U8 · Estimación

**Puntual y errores estándar**

| Concepto | Fórmula |
|---|---|
| Varianza corregida ⚠️ | $S_c^2=\dfrac{n}{n-1}S_x^2$ (umbral «pequeña»: $n<30$ o $n\le30$, según la fuente) |
| Insesgadez | $\bar x$, $\hat p$, $S_c^2$ insesgados · $S_x^2$ sesgado: $E=\sigma^2\dfrac{n-1}{n}$ |
| Error estándar | $\bar x$: $\dfrac{\sigma}{\sqrt n}$ · $S_x$: $\dfrac{\sigma}{\sqrt{2n}}$ · $\hat p$: $\sqrt{\dfrac{pq}{n}}$ |

**Cuadro de intervalos de confianza**

| Parámetro | Muestra | Distribución | Intervalo |
|---|---|:--:|---|
| $\mu$ | grande | $z$ | $\bar x\pm z_1\dfrac{S_x}{\sqrt n}$ |
| $\mu$ | pequeña | $t$, $\nu=n-1$ | $\bar x\pm t_1\dfrac{S_x}{\sqrt{n-1}}=\bar x\pm t_1\dfrac{S_c}{\sqrt n}$ |
| $\sigma$ | grande | $z$ | $S_x\pm z_1\dfrac{S_x}{\sqrt{2n}}$ ($\sigma^2$: elevar los límites al cuadrado) |
| $\sigma^2$ | pequeña | $\chi^2$, $\nu=n-1$ | $\left[\dfrac{nS_x^2}{\chi_2^2};\ \dfrac{nS_x^2}{\chi_1^2}\right]$ (el $\chi^2$ mayor va en el límite inferior) |
| $p$ | $n\hat p\ge5$, $n\hat q\ge5$ | $z$ | $\hat p\pm z_1\sqrt{\dfrac{\hat p\hat q}{n}}$ , $\hat p=\dfrac xn$ |

**Tamaño de muestra** (redondear **hacia arriba**; $d$ = tolerancia)

| Caso | Fórmula |
|---|---|
| Media, población infinita | $n=\dfrac{z_1^2\sigma^2}{d^2}$ |
| Media, población finita ⚠️ | $n=\dfrac{z_1^2\sigma^2N}{d^2(N-1)+z_1^2\sigma^2}$ (el cuadro oficial la rotula «con reposición»: es sin reposición) |
| Proporción, $\hat p$ conocido | $n=\dfrac{z_1^2\hat p\hat q}{d^2}$ |
| Proporción, $p$ desconocido | $n=\dfrac{z_1^2\cdot0{,}25}{d^2}$ |

- Valores críticos: NC $0{,}90\ \to\ z_1=1{,}645$ · $0{,}95\to1{,}96$ · $0{,}99\to2{,}58$; $t_{29}$: $1{,}699$ · $2{,}045$ · $2{,}756$.
- Efecto: $d$ a la mitad ⟹ $n\times4$; más NC ⟹ IC más ancho y más $n$.
- Decisión: **no conforme** solo si **todo** el IC queda fuera de la especificación; si la cruza, **indeterminado** ⟹ ampliar $n$.

→ [[Estimación puntual y propiedades de los estimadores]] · [[Varianza corregida]] · [[Error estándar, confianza y precisión]] · [[Cuadro resumen de intervalos de confianza]] · [[Intervalo de confianza para la media (muestra grande)]] · [[Intervalo de confianza para la media (muestra pequeña, t de Student)]] · [[Intervalo de confianza para el desvío (muestra grande)]] · [[Intervalo de confianza para la varianza (chi cuadrado)]] · [[Intervalo de confianza para la proporción]] · [[Tamaño de muestra para la media]] · [[Tamaño de muestra para la proporción]]

## U9 · Prueba de hipótesis

**Estadísticos de prueba**

| Parámetro | $n$ | Estadístico | Distribución |
|---|---|---|---|
| Media $\mu$ ($H_0:\mu=\mu_0$) ⚠️ | $\ge30$ | $z_1=\dfrac{\bar x-\mu_0}{S_x/\sqrt n}$ | Normal |
| Media $\mu$ | $<30$ | $t_1=\dfrac{\bar x-\mu_0}{S_x/\sqrt{n-1}}$ | $t$, $\nu=n-1$ |
| Desvío $\sigma$ | $\ge30$ | $z_1=\dfrac{S_x-\sigma_0}{\sigma_0/\sqrt{2n}}$ | Normal |
| Varianza $\sigma^2$ | $<30$ | $\chi_1^2=\dfrac{n\,S_x^2}{\sigma_0^2}$ | $\chi^2$, $\nu=n-1$ |

⚠️ Umbral $n=30$: las fuentes no coinciden (el texto dice $n\ge30$ grande; el resumen y el apunte 2020, $n>30$). Con $S_c$: $t_1=\dfrac{\bar x-\mu_0}{S_c/\sqrt n}$ (mismo número).

**Regiones de rechazo**

| $H_1$ | $z$ / $t$ | $\chi^2$ |
|---|---|---|
| Derecha ($>$) | $z_1\ge z_c$ | $\chi_1^2\ge\chi^2(\nu;1-\alpha)$ |
| Izquierda ($<$) | $z_1\le-z_c$ | $\chi_1^2\le\chi^2(\nu;\alpha)$ |
| Bilateral ($\neq$) | $\lvert z_1\rvert\ge z_c$ (área $\alpha/2$ por cola) | fuera de $[\chi^2(\nu;\alpha/2);\ \chi^2(\nu;1-\alpha/2)]$ |

| Concepto | Fórmula |
|---|---|
| Regla universal | $\lvert\text{estadístico}\rvert\ge\lvert\text{valor crítico}\rvert$ ⟹ rechazar $H_0$ |
| Error tipo I / II | $\alpha=P(\text{rechazar }H_0\ \text{verdadera})$ · $\beta=P(\text{no rechazar }H_0\ \text{falsa})$ |
| Potencia ⚠️ | $1-\beta$ (la presentación la menciona pero no la desarrolla) |
| Valor-p | derecha $P(Z\ge z_1)$ · izquierda $P(Z\le z_1)$ · bilateral $2\,P(Z\ge\lvert z_1\rvert)$ ; $p\le\alpha$ ⟹ rechazar |

→ [[Lógica de la prueba de hipótesis]] · [[Hipótesis nula y alternativa]] · [[Pasos del test de hipótesis]] · [[Nivel de significación y región crítica]] · [[Errores tipo I y II y potencia]] · [[Prueba de hipótesis para la media]] · [[Prueba de hipótesis para la varianza]] · [[Cuándo usar z, t o chi cuadrado en pruebas]] · [[Método del valor p]]

## U10 · Regresión y correlación

| Concepto | Fórmula |
|---|---|
| Sumas de cuadrados | $S_{xx}=\sum x^2-\dfrac{(\sum x)^2}{n}$ · $S_{xy}=\sum xy-\dfrac{\sum x\sum y}{n}$ · $S_{yy}=\sum y^2-\dfrac{(\sum y)^2}{n}$ |
| Partición de la variación | $\text{SCT}=\text{SCR}+\text{SCE}$ (VT = VE + VNE) ; $\text{SCR}=\dfrac{S_{xy}^2}{S_{xx}}$ ; $\text{SCE}=S_{yy}-\dfrac{S_{xy}^2}{S_{xx}}$ |
| **Pendiente** | $b=\dfrac{S_{xy}}{S_{xx}}=\dfrac{n\sum xy-\sum x\sum y}{n\sum x^2-(\sum x)^2}$ |
| **Ordenada** | $a=\bar y-b\,\bar x$ ; recta $\hat y=a+bx$ (pasa por $(\bar x,\bar y)$) |
| Ecuaciones normales | $\sum Y=na+b\sum X$ · $\sum XY=a\sum X+b\sum X^2$ |
| **Correlación** | $r=\dfrac{S_{xy}}{\sqrt{S_{xx}S_{yy}}}$ ; $-1\le r\le1$ ; $b=r\dfrac{S_y}{S_x}$ |
| **Determinación** | $r^2=\dfrac{\text{SCR}}{\text{SCT}}=\dfrac{S_{xy}^2}{S_{xx}S_{yy}}$ (no redondear $r$ antes de elevarlo) |
| Error estándar ⚠️ | $S_E^2=\dfrac{\text{SCE}}{n-2}$ , $S_E=\sqrt{S_E^2}$ (el apunte 2020 usa VNE$/n$; para tests vale $n-2$) |
| Dos rectas | $b_1b_2=r^2$ ; se cortan en $(\bar X,\bar Y)$ ; $r=\pm\sqrt{b_1b_2}$ |
| Test de la pendiente ⚠️ | $H_0:\beta=0$ ; $t=\dfrac{b}{S_E}\sqrt{S_{xx}}$ , $\nu=n-2$ ; rechazar si $\lvert t\rvert\ge t_c(\alpha/2,\ n-2)$ (la presentación cita mal los valores de $t_c$) |
| IC de la pendiente | $\beta=b\pm t_c\dfrac{S_E}{\sqrt{S_{xx}}}$ |
| Semipromedios | dos mitades ordenadas por $x$ ⟹ un punto promedio por mitad ⟹ recta por dos puntos |

→ [[Regresión lineal simple]] · [[Sumas de cuadrados y variación explicada]] · [[Método de mínimos cuadrados]] · [[Error estándar de la estimación en regresión]] · [[Método de semipromedios]] · [[Coeficiente de correlación de Pearson]] · [[Coeficiente de determinación]] · [[Rectas de regresión de Y sobre X y de X sobre Y]] · [[Inferencia para la pendiente]]

---

## 📊 Qué tabla usar

Tablas de la cátedra: [[PYE/Fuentes/Tablas estadisticas.pdf|Tablas estadísticas]].

| Tabla | Distribución | Cómo se entra | Cuándo |
|---|---|---|---|
| **Tabla Nº 1** | Normal estándar | **área de 0 a $z$**, solo $z\ge0$ (fila: entero y 1.er decimal; columna: 2.º decimal); para $z<0$ usar $\lvert z\rvert$ | probabilidades normales, TCL sobre $\bar x$, valor crítico $z$ (IC y tests con $n$ grande), valor-p |
| **Tabla Nº 2** | $t$ de Student | columnas por **NC** ($0{,}99$ · $0{,}98$ · $0{,}95$ · $0{,}90$…), filas por $\nu$ ($1$ a $30$, $40$, $60$, $120$, $\infty$) | IC y tests de $\mu$ con muestra pequeña ($\nu=n-1$); pendiente ($\nu=n-2$) |
| **Tabla Nº 3** | $\chi^2$ | columnas por **percentil** ($0{,}995$ … $0{,}005$), filas por $\nu$ | IC y tests de $\sigma^2$ con muestra pequeña ($\nu=n-1$) |

- **Tabla Nº 1:** $P(Z\le z)$ con $z>0$ ⟹ sumar $0{,}50$ · colas ⟹ restar de $0{,}50$ · caso inverso: buscar el área en el cuerpo de la tabla.
- **Tabla Nº 2:** como las columnas son por **NC**, en un **IC** se entra con el NC; en un **test bilateral** con $\alpha$ el NC es $1-\alpha$; en uno **unilateral**, $1-2\alpha$ (deducción propia a partir de que la tabla es de dos colas; verificar con el ejemplo antes de confiar).
- **Tabla Nº 3:** para un IC con NC se usan los percentiles $\dfrac{1-NC}{2}$ (da $\chi_1^2$) y $\dfrac{1+NC}{2}$ (da $\chi_2^2$); para un test, $\alpha$, $1-\alpha$ o $\alpha/2$ y $1-\alpha/2$ según la región de rechazo.
- **Grados de libertad:** $t$ y $\chi^2$: $\nu=n-1$ · regresión: $\nu=n-2$.

→ [[Tabla normal estándar de la cátedra]] · [[Manejo de la tabla normal (casos)]] · [[Cuadro resumen de intervalos de confianza]] · [[Cuándo usar z, t o chi cuadrado en pruebas]]

Otros recursos: [[Guías de ejercicios PYE]] · [[Modelos de examen PYE]] · [[Bibliografía PYE]] · [[PYE/index|PYE]]
