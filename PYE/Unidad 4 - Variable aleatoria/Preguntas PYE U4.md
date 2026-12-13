---
tags: [pye-u4, examen]
aliases: [Checklist U4 PYE]
---
# ✅ Checklist U4 — Variable aleatoria

*Las preguntas siguen las «para razonar» de [[U4 Var Aleatoria.pdf|U4]], el [[TP6-Distribucion de Probabilidad.docx|TP6]] y el [[2do Examen parcial teórico 2021_ Revisión del intento.pdf|2do parcial teórico 2021]]. Mapa completo de exámenes: [[Modelos de examen PYE]]; de TP: [[Guías de ejercicios PYE]].*

## Variable aleatoria

- [ ] Definir **variable aleatoria** y explicar por qué es «variable» y por qué «aleatoria» → [[Variable aleatoria]]
- [ ] Notación: **$X$ (mayúscula)** vs. **$x$ (minúscula)** → [[Variable aleatoria]]
- [ ] Distinguir variable **discreta** de **continua** con ejemplos propios (IQ, EM, ISI) → [[Variable aleatoria]]
- [ ] Si se registra el **espesor exacto** de un cuero, ¿es del mismo tipo que $X=0/1$? → [[Variable aleatoria]]

## Distribución discreta

- [ ] ¿Qué es la **función de probabilidad** y qué significa $p(x)=0$ «de lo contrario»? → [[Distribución de probabilidad discreta]]
- [ ] Enunciar y **verificar la condición de cierre** $\sum p_i=1$ → [[Distribución de probabilidad discreta]]
- [ ] ¿Por qué el gráfico es de **bastones**? → [[Distribución de probabilidad discreta]]
- [ ] Deducir la **fórmula de la geométrica** $p(x)=(1-p)^{x-1}p$ → [[Distribución de probabilidad discreta]]
- [ ] Con $p(0)=0{,}40$ y $p(1)=0{,}30$, ¿cuál es la probabilidad de a lo sumo 1 defecto? → [[Distribución de probabilidad discreta]]

## Distribución continua

- [ ] ¿Qué es la **función de densidad** y por qué la probabilidad es un **área**? → [[Distribución de probabilidad continua]]
- [ ] Enunciar la **condición de cierre** $\int f=1$ y $f(x)\ge0$ (¿cuál condición no se cumple?, parcial P7) → [[Distribución de probabilidad continua]]
- [ ] ¿Por qué $P(X=x_0)=0$ y por qué $P(a\le X\le b)=P(a<X<b)$? → [[Distribución de probabilidad continua]]
- [ ] **Hallar la constante** $k$ de una densidad y calcular una probabilidad → [[Distribución de probabilidad continua]]
- [ ] Cuadro comparativo **discreta vs. continua** (símbolo, gráfico, cálculo, cierre) → [[Distribución de probabilidad continua]]

## Función de distribución acumulada

- [ ] Definir $F(x)=P(X\le x)$ y enunciar sus **propiedades** (no decreciente, 0 a 1) → [[Función de distribución acumulada]]
- [ ] **Construir $F(x)$** discreta (escalera) y continua (integral por tramos) → [[Función de distribución acumulada]]
- [ ] Calcular $P(X=2)$ y $P(X>2)$ con $F$ → [[Función de distribución acumulada]]
- [ ] Si $F(x_0)=0{,}65$, ¿cuánto valen $P(X>x_0)$ y $P(X=x_0)$? → [[Función de distribución acumulada]]
- [ ] ¿Qué hay en lugar del «salto» en el caso continuo? ($F'(x)=f(x)$) → [[Función de distribución acumulada]]
- [ ] Dado legal: ¿qué afirmación es correcta, $P(x<6)=1$, $F(6)=\tfrac16$ o $F(0)<\tfrac16$? (parcial P4) → [[Función de distribución acumulada]]
- [ ] ¿Es cierto que $F(x)\ge p(x)$ siempre? (parcial P5) → [[Función de distribución acumulada]]

## Esperanza y varianza

- [ ] Definir **esperanza** y relacionarla con la **media aritmética** ($\mu_x$ vs. $\bar x$) → [[Esperanza matemática]]
- [ ] Fórmulas de $E(x)$ para el caso **discreto** y **continuo** → [[Esperanza matemática]]
- [ ] Enunciar las **tres propiedades** de la esperanza → [[Propiedades de la esperanza y la varianza]]
- [ ] Definir **varianza** y **desvío estándar** de una variable aleatoria → [[Varianza de una variable aleatoria]]
- [ ] **Fórmula de definición** vs. **fórmula de trabajo** de $V(x)$ → [[Varianza de una variable aleatoria]]
- [ ] ¿Por qué $V(x)$ **nunca** es negativa? → [[Varianza de una variable aleatoria]]
- [ ] ¿Qué pasa con $E$ y $V$ al **sumar** o **multiplicar** la variable por una constante? → [[Propiedades de la esperanza y la varianza]]
- [ ] Usar la esperanza para **decidir** (examen, inversión, especificación) → [[Decisiones con esperanza matemática]]
- [ ] ¿Por qué un ingeniero de calidad necesita **$E$ y $DS$**? → [[Varianza de una variable aleatoria]]

## Ejercicios de práctica sugeridos (cálculo)

- [ ] **TP6 ej. 1** (valores 0-3 con $\tfrac18,\tfrac38,\tfrac38,\tfrac18$): $E=1{,}5$; $V=0{,}75$ → [[Esperanza matemática]] · [[Varianza de una variable aleatoria]]
- [ ] **TP6 ej. 2** (dado): $E=3{,}5$; $V\approx2{,}92$; $DS\approx1{,}71$ → [[Varianza de una variable aleatoria]]
- [ ] **TP6 ej. 3** (caídas del sistema): $E=6{,}78$; $E(X^2)=47$; $V\approx1{,}03$ → [[Varianza de una variable aleatoria]]
- [ ] **TP6 ej. 4** (falta $p(16)=\tfrac16$): $E=\tfrac{55}3\approx18{,}33$; $E(X^2)\approx483{,}33$; $V\approx147{,}22$ → [[Esperanza matemática]]
- [ ] **TP6 ej. 5 y 6** (inversor y paraguas): $E=60$ pesos (conviene); $E=4{,}80$ pesos → [[Decisiones con esperanza matemática]]
- [ ] **Cromo en el efluente** (U4 p.7-10): $k=\tfrac1{21}$; $P(X\le1)=\tfrac1{21}$; $F(3)=\tfrac9{21}$; $E=\tfrac{22}7$ → [[Distribución de probabilidad continua]] · [[Función de distribución acumulada]]
