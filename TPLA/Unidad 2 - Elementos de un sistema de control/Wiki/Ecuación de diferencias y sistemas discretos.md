---
tags: [tpla-u2, discreto, ecuacion-de-diferencias]
aliases: [Ecuación de diferencias, Sistema causal]
---
# 🔢 Ecuación de diferencias y sistemas discretos

*(T2 f.181-190, 216-219.)*

## Clasificación (f.181-184)

| Tipo | Definición | Expresión |
|---|---|---|
| **Causal** | La salida en $k$ depende de la entrada **actual** y de las **pasadas** (inmediata anterior…). Responde a los sistemas **secuenciales** (ej.: **flip-flop**) | $y(k)=\sum_i b_i\,u(k-i)$ con $i\ge0$ |
| **Estrictamente causal** | La salida depende **solo de entradas pasadas** (inmediatas o no) | igual, con $i\ge1$ |

Ambos son **no anticipativos**: la salida **no anticipa** valores futuros de la entrada.

## Ecuación de diferencias

Relación **entrada-salida** de un sistema en tiempo discreto: es el **análogo discreto de la ecuación diferencial**. Resolverla = hallar la respuesta directamente entre señales discretas → [[Transformada Z]] (f.185-186).

Forma general (con realimentación): $\;y(k)=\sum_{i=0}^{m}b_i\,u(k-i)-\sum_{j=1}^{n}a_j\,y(k-j)$.

## Diagrama de bloques discreto (f.186-189)

| Bloque | Símbolo | Función |
|---|---|---|
| **Retardo unitario** | $t-1$ (en $z$: $z^{-1}$) | Entrega la entrada **un período antes** |
| **Amplificación** | constante $A$ | Multiplica "cantidad de veces" |
| **Punto suma** | $+/-$ | Suma entradas y salidas |

Configuraciones: **con realimentación** (la salida retardada vuelve al sumador) y **con prealimentación** (la entrada retardada va hacia adelante).

### Ejemplo propio de apoyo: sistema de primer orden

$y(k)=u(k)+0{,}5\,y(k-1)$ → bloques: un sumador, un **retardo unitario** y una ganancia $0{,}5$ en la realimentación.
Con $Z$: $Y(z)=U(z)+0{,}5z^{-1}Y(z)\Rightarrow \dfrac{Y(z)}{U(z)}=\dfrac{1}{1-0{,}5z^{-1}}=\dfrac{z}{z-0{,}5}$ (**polo en $z=0{,}5$**).
Para **impulso unitario** ($U=1$): $y(k)=0{,}5^k$ → $1;\,0{,}5;\,0{,}25;\dots$

## Pasos para "dado el diagrama, hallar la respuesta" (f.190, 216-219)

1. Escribir la **ecuación de diferencias** leyendo el diagrama (cada retardo = $y(k-1)$…).
2. Aplicar $Z$ → $H(z)=Y(z)/U(z)$ (**retardo = $z^{-1}$**).
3. Elegir la entrada ($\delta \to U=1$; escalón $\to \frac{z}{z-1}$).
4. $Y(z)=H(z)U(z)$ → **dividir** o **fracciones parciales** → **antitransformada Z** → secuencia $y(k)$.

Inverso ("dada la ecuación, dibujar el diagrama", f.219): un **retardo por cada término $u(k-i)$ o $y(k-j)$**, una **ganancia por coeficiente** y **sumadores**.

## 🔗 Relacionado
[[Transformada Z]] · [[Muestreo y conversión A-D]] · [[Álgebra de diagramas de bloques]]
