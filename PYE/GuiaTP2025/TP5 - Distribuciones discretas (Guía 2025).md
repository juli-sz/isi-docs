---
title: "TP5 — Distribuciones de probabilidad discretas (Guía 2025)"
description: "Resolución completa del TP5 de la Guía de TP ISI 2025 de Probabilidad y Estadística: binomial, Poisson e hipergeométrica (caso I, II, III y problemas complementarios 6 a 25)."
tags: [pye, guia-tp-2025, pye-u5-6]
aliases: [TP5 2025, TP5 Guía 2025, Guía TP5 distribuciones discretas, TP5 PYE 2025]
---
# 📝 TP5 — Distribuciones de probabilidad discretas (Guía 2025)

*(Guía TP ISI 2025, págs. 26-31 · teoría: [[U5 y 6 Distrib probab_.pdf|U5 y 6]] · apuntes: [[CampusPYE-2025/Unidad 5 y 6.pdf|Unidad 5 y 6 (Garber)]] · [[Unidad 5 y 6 - Distribuciones de probabilidad/index|Unidades 5 y 6]] · guía: [[Fuentes/Guia TP ISI 2025.pdf|Guía TP ISI 2025]])*

> [!info] Cómo está resuelto
> - **Fuentes de la cátedra:** presentación [[U5 y 6 Distrib probab_.pdf|U5 y 6]] (binomial p.3-6, Poisson p.7-11, hipergeométrica p.12-14, resumen p.23), apunte de Garber ([[CampusPYE-2025/Unidad 5 y 6.pdf|Unidad 5 y 6]]), recuadro de fórmulas de la propia guía (p.26) y *Para resolver ejercicios* (TP.7: criterio para elegir modelo).
> - **Modelo en cada ejercicio:** se elige con las condiciones de aplicación de la cátedra ([[Cómo elegir la distribución]]): *con reposición / $p$ constante* → binomial; *sin reposición, lote finito* → hipergeométrica; *evento raro en intervalo continuo (o $n$ grande y $p$ chica)* → Poisson.
> - **Redondeo:** probabilidades a **4 decimales**, como en los ejemplos de la presentación; $e^{-\lambda}$ y las combinatorias se calculan con calculadora (la cátedra **no** trae tabla de Poisson ni de binomial; en Excel existen las funciones de distribución binomial, de Poisson e hipergeométrica, p.5, 9 y 13). Todos los cálculos fueron verificados con Python.
> - **Leyenda:** ✔️ resuelto · 🔧 se explica el método (falta dato o figura) · ⚠️ a confirmar con la cátedra. En este TP: **25 ejercicios ✔️** (1 al 25; el 5c lleva ⚠️ por un dato que no da el enunciado).
> - **Numeración:** la guía numera de corrido los casos (1 a 5) y los complementarios (6 a 25); acá se respeta. En los 7 y 23 la guía repite letras (a, a, b, c): se resuelven en el orden en que aparecen.

## Resumen de fórmulas de la cátedra

| Modelo | $P(X=x)$ | $E(x)$ | $V(x)$ | Fuente |
|---|---|:--:|:--:|---|
| **Binomial** (con reposición, $p$ constante) | $\binom{n}{x}\,p^{x}\,q^{\,n-x}$, $q=1-p$ | $np$ | $npq$ | p.3-4; guía p.26 |
| **Poisson** (evento raro, intervalo continuo) | $\dfrac{e^{-\lambda}\,\lambda^{x}}{x!}$, $\lambda=np$ | $\lambda$ | $\lambda$ | p.7-10; guía p.26 |
| **Hipergeométrica** (sin reposición) | $\dfrac{\binom{X}{x}\binom{N-X}{n-x}}{\binom{N}{n}}$ | $n\,\dfrac{X}{N}=np$ | $npq\,\dfrac{N-n}{N-1}$ | p.12-13; guía p.26 |

- **Acumuladas (p.4):** *como máximo / a lo sumo $k$* $=P(x\le k)$; *al menos $k$* $=1-P(x<k)$ (se resta al universo lo que no entra); *más de $k$* $=1-P(x\le k)$.
- **Proporcionalidad de $\lambda$ en Poisson (p.9-10):** si el proceso dura $T$ con tasa $\lambda$, para un intervalo $t$ se usa $\lambda'=\lambda\,\dfrac{t}{T}$ (también con superficies). Ver [[Proporcionalidad en Poisson]].
- **Condiciones de la hipergeométrica (p.12):** $N>0$, $0\le X\le N$, $1\le n\le N$, $0\le x\le n$ y $x\le X$.
- **Aproximaciones ([[Aproximaciones entre distribuciones]]):** hipergeométrica → binomial si $n/N<0{,}05$ (p.13); binomial → Poisson si $n>100$ **y** $p<0{,}01$, o $n\,p\le10$ (p.7), con $\lambda=np$.

> [!warning] ⚠️ El criterio de Poisson no es el mismo en todas las fuentes
> La presentación (p.7) usa **$n>100$ y $p<0{,}01$, o $np\le10$**; el resumen de alumno *Para resolver ejercicios* (TP.7) dice "$n>30$ y $np<5$". Los ejercicios 13, 16 y 24 de este TP ($n=400$, $1200$, $3000$; $p\le0{,}008$) cumplen **ambos**; el 8 ($n=60$) **no** cumple $n>100$, por eso se resuelve con la **binomial exacta**.

Notas de apoyo: [[Distribución binomial]] · [[Distribución binomial acumulada]] · [[Distribución de Poisson]] · [[Distribución hipergeométrica]] · [[Cómo elegir la distribución]].

---

# Caso I — Fiabilidad del sistema de monitoreo y control en la Máquina de Rebajado

## Ejercicio 1 — Detección automatizada de fallas en turnos de producción

**Datos:** en cada turno $P(\text{se activa la protección térmica})=8\,\%$; se observan **20 turnos consecutivos** (independientes).

**Modelo:** ensayos **dicotómicos** (se activa / no), **independientes**, con $p$ **constante** ⟹ **binomial** con $n=20$, $p=0{,}08$, $q=0{,}92$ (p.3). Sea $X$ = cantidad de turnos (de 20) con activación.

**a) Ningún turno con activación:**

$$P(X=0)=\binom{20}{0}\,0{,}08^{0}\,0{,}92^{20}=0{,}92^{20}=0{,}1887$$

**b) Más de 3 eventos** ($x>3$; no se incluye el 3). Se resta al universo lo que no entra (p.4):

$$P(X>3)=1-\left[P(0)+P(1)+P(2)+P(3)\right]$$

| $x$ | Cuenta | $P(X=x)$ |
|:--:|---|:--:|
| 0 | $0{,}92^{20}$ | 0,1887 |
| 1 | $20\cdot0{,}08\cdot0{,}92^{19}$ | 0,3282 |
| 2 | $190\cdot0{,}08^{2}\cdot0{,}92^{18}$ | 0,2711 |
| 3 | $1140\cdot0{,}08^{3}\cdot0{,}92^{17}$ | 0,1414 |

$$P(X\le3)=0{,}1887+0{,}3282+0{,}2711+0{,}1414=0{,}9294\;\Rightarrow\;P(X>3)=1-0{,}9294=0{,}0706$$

> [!success] Respuesta
> **a)** $P(X=0)=\mathbf{0{,}1887}$ (18,87 % de que no haya ninguna activación en 20 turnos).
> **b)** $P(X>3)=\mathbf{0{,}0706}$ (≈ 7,06 %: la alerta crítica es poco frecuente).
> (Referencia: $E(x)=np=1{,}6$ activaciones esperadas en 20 turnos.)

## Ejercicio 2 — Gestión de alertas por fallas eléctricas (sector Ribera)

**Datos:** en promedio **2,5 fallas eléctricas por cada 100 horas** de operación.

**Modelo:** evento **raro** que ocurre en un **intervalo continuo** (tiempo), con tasa media conocida ⟹ **Poisson** con $\lambda=2{,}5$ por 100 h (p.7). La ventana pedida (100 h) coincide con la de la tasa: **no hace falta reescalar** $\lambda$ ([[Proporcionalidad en Poisson]]).

**a) Ninguna falla en 100 h:**

$$P(X=0)=\frac{e^{-2{,}5}\cdot2{,}5^{0}}{0!}=e^{-2{,}5}=0{,}0821$$

**b) 4 o más fallas en 100 h:**

$$P(X\ge4)=1-\left[P(0)+P(1)+P(2)+P(3)\right]$$

| $x$ | $P(X=x)=\dfrac{e^{-2{,}5}\,2{,}5^{x}}{x!}$ |
|:--:|:--:|
| 0 | 0,0821 |
| 1 | 0,2052 |
| 2 | 0,2565 |
| 3 | 0,2138 |

$$P(X\le3)=0{,}7576\;\Rightarrow\;P(X\ge4)=1-0{,}7576=0{,}2424$$

> [!success] Respuesta
> **a)** $\mathbf{0{,}0821}$ (8,21 %). **b)** $\mathbf{0{,}2424}$ (24,24 % de emitir la orden de revisión técnica).

# Caso II — Calidad de la piel cruda y clasificación de lotes

## Ejercicio 3 — Inspección de pieles crudas

**Datos:** lote de $N=50$ pieles; $X=8$ tienen defectos significativos; el sistema elige **al azar y sin reemplazo** $n=10$ pieles.

**Modelo:** **sin reposición** en un **lote finito** y con muestra grande respecto del lote ($n/N=10/50=0{,}20>0{,}05$, no se puede pasar a binomial) ⟹ **hipergeométrica** con $N=50$, $X=8$, $n=10$ (p.12-13). $x$ = cantidad de pieles defectuosas en la muestra.

**a) Exactamente 2 con defectos:**

$$P(x=2)=\frac{\binom{8}{2}\binom{42}{8}}{\binom{50}{10}}=\frac{28\cdot118\,030\,185}{10\,272\,278\,170}=0{,}3217$$

(coincide con el caso de la presentación, p.14: $0{,}32172$).

**b) Más de 3 con defectos:** $P(x>3)=1-\left[P(0)+P(1)+P(2)+P(3)\right]$.

| $x$ | $P(x)=\dfrac{\binom{8}{x}\binom{42}{10-x}}{\binom{50}{10}}$ |
|:--:|:--:|
| 0 | 0,1432 |
| 1 | 0,3473 |
| 2 | 0,3217 |
| 3 | 0,1471 |

$$P(x\le3)=0{,}9593\;\Rightarrow\;P(x>3)=1-0{,}9593=0{,}0407$$

> [!success] Respuesta
> **a)** $\mathbf{0{,}3217}$. **b)** $\mathbf{0{,}0407}$ (≈ 4,07 %: es poco probable ver más de 3 pieles defectuosas en la muestra si el lote es "típico").
> Parámetros (referencia): $E(x)=10\cdot\frac{8}{50}=1{,}6$.

## Ejercicio 4 — Combinando detección de defectos y monitoreo de procesos

**Datos:** $P(\text{porosidad excesiva})=10{,}5\,\%$ por piel; una hora típica procesa **15 pieles**.

**a) Modelo binomial** ($n=15$ ensayos independientes, $p=0{,}105$ constante, $q=0{,}895$). Exactamente 1 con porosidad:

$$P(X=1)=\binom{15}{1}\,0{,}105^{1}\,0{,}895^{14}=15\cdot0{,}105\cdot0{,}2116=0{,}3333$$

**b) Aproximación con Poisson** (lo pide la consigna: "evento raro e independiente a lo largo de un turno de 8 horas").
- La tasa es **0,8 eventos por cada 5 pieles**; el turno procesa **60 pieles** = 12 bloques de 5 ⟹ por proporcionalidad ([[Proporcionalidad en Poisson]]):

$$\lambda'=0{,}8\cdot\frac{60}{5}=9{,}6\ \text{eventos por turno}$$

- Más de 2 eventos: $P(X>2)=1-\left[P(0)+P(1)+P(2)\right]$ con $P(x)=\dfrac{e^{-9{,}6}\,9{,}6^{x}}{x!}$:

| $x$ | 0 | 1 | 2 |
|:--:|:--:|:--:|:--:|
| $P(X=x)$ | 0,0001 (6,77·10⁻⁵) | 0,0007 | 0,0031 |

$$P(X\le2)=0{,}0038\;\Rightarrow\;P(X>2)=1-0{,}0038=0{,}9962$$

> [!success] Respuesta
> **a)** $\mathbf{0{,}3333}$ (binomial). **b)** $\mathbf{0{,}9962}$ (Poisson, $\lambda'=9{,}6$): en un turno casi seguro habrá **más de 2** eventos de porosidad (el promedio esperado es 9,6).

> [!info] Comparación (no pedida)
> Con la binomial exacta ($n=60$, $p=0{,}16$) $P(X>2)=0{,}9978$: la aproximación de Poisson da prácticamente lo mismo. *(Comparación propia, no figura en el material.)*

# Caso III — Fiabilidad del sistema de deshumidificación

## Ejercicio 5 — ¿Podemos confiar en el nuevo sistema de deshumidificación?

**Datos:** se prueban **10 pieles** de distintos lotes; **8 de 10** no se deterioraron. Con el sistema antiguo, $P(\text{no deteriorarse})=0{,}5$.

**Modelo:** 10 pieles independientes ("de distintos lotes"), resultado dicotómico (se deteriora / no), $p$ constante ⟹ **binomial**, $n=10$. Sea $X$ = pieles **sin deterioro**.

**a) Validación de la mejora** (sistema **no efectivo** ⟹ $p=0{,}5$): $P(X\ge8)=P(8)+P(9)+P(10)$.

$$P(8)=\binom{10}{8}0{,}5^{10}=\frac{45}{1024},\quad P(9)=\frac{10}{1024},\quad P(10)=\frac{1}{1024}\;\Rightarrow\;P(X\ge8)=\frac{56}{1024}=0{,}0547$$

**b) Al menos 2 sin deterioro** (mismas condiciones, $p=0{,}5$):

$$P(X\ge2)=1-\left[P(0)+P(1)\right]=1-\frac{1+10}{1024}=1-0{,}0107=0{,}9893$$

**c) Sabiendo que el sistema funciona.** El enunciado **no da** el nuevo valor de $p$.

> [!warning] ⚠️ Falta el dato de $p$ en el ítem c
> El material de la cátedra no indica qué $p$ usar "si el sistema funciona". La aplicación más directa es tomar la **frecuencia relativa observada**, $p=8/10=0{,}8$ (enfoque de frecuencia relativa de U3). **Hay que confirmarlo con la cátedra**; con otro $p$ (p. ej. 0,9) cambian los números.

Con $p=0{,}8$, $q=0{,}2$:
- $P(X\ge8)=P(8)+P(9)+P(10)=\binom{10}{8}0{,}8^{8}0{,}2^{2}+\binom{10}{9}0{,}8^{9}0{,}2+0{,}8^{10}=0{,}3020+0{,}2684+0{,}1074=0{,}6778$
- $P(X\ge2)=1-\left[0{,}2^{10}+10\cdot0{,}8\cdot0{,}2^{9}\right]=1-0{,}0000-0{,}0000\approx1{,}0000$ (exacto: $0{,}999996$).

**Comparación:**

| Ítem | Sistema **no** efectivo ($p=0{,}5$) | Sistema que **funciona** ($p=0{,}8$) |
|---|:--:|:--:|
| $P(X\ge8)$ | 0,0547 | 0,6778 |
| $P(X\ge2)$ | 0,9893 | ≈ 1,0000 |

> [!success] Respuesta
> **a)** $\mathbf{0{,}0547}$ · **b)** $\mathbf{0{,}9893}$ · **c)** ⚠️ con $p=0{,}8$: $\mathbf{0{,}6778}$ y $\approx\mathbf{1{,}0000}$.
> **Conclusión:** si el sistema **no** sirviera, ver 8 o más pieles sanas de 10 sería raro (≈ 5,5 %); si funciona, es lo esperable (≈ 68 %). El resultado observado **respalda la mejora**. El ítem b casi no discrimina (con $p=0{,}5$ ya es muy probable), así que no sirve para validar nada. Esta lógica se formaliza en la [[Unidad 9 - Prueba de hipótesis/index|prueba de hipótesis]].

---

# Problemas complementarios

## Ejercicio 6 — Probabilidad de que una persona viaje

**Datos:** $p=0{,}4$ de que una persona viaje; grupo de $n=5$. **Modelo:** binomial, $q=0{,}6$.

| $x$ | 0 | 1 | 2 | 3 | 4 | 5 |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| $P(X=x)$ | 0,0778 | 0,2592 | 0,3456 | 0,2304 | 0,0768 | 0,0102 |

- **a)** $P(X=2)=\binom{5}{2}0{,}4^{2}0{,}6^{3}=10\cdot0{,}16\cdot0{,}216=0{,}3456$
- **b)** *Más que dos*: $P(X>2)=P(3)+P(4)+P(5)=0{,}2304+0{,}0768+0{,}0102=0{,}3174$
- **c)** *No más que dos*: $P(X\le2)=0{,}0778+0{,}2592+0{,}3456=0{,}6826$ (también $1-0{,}3174$)
- **d)** $E(x)=np=5\cdot0{,}4=2$ ; $V(x)=npq=5\cdot0{,}4\cdot0{,}6=1{,}2$

> [!success] Respuesta
> a) **0,3456** · b) **0,3174** · c) **0,6826** · d) $E(x)=\mathbf{2}$ personas, $V(x)=\mathbf{1{,}2}$ (desvío $\approx1{,}10$).

## Ejercicio 7 — Patrón aleatorio de ocho bits

**Datos:** 8 bits independientes, cada uno con la misma probabilidad de ser 0 o 1 ⟹ $p=0{,}5$. **Modelo:** binomial, $n=8$, $p=q=0{,}5$ (todos los términos son $\binom{8}{x}/2^{8}=\binom{8}{x}/256$).

- **a)** Todos 1: $P(X=8)=0{,}5^{8}=\dfrac{1}{256}=0{,}0039$
- **a')** Exactamente 3 de 8: $\dfrac{\binom{8}{3}}{256}=\dfrac{56}{256}=0{,}2188$
- **b)** Al menos 6: $P(6)+P(7)+P(8)=\dfrac{28+8+1}{256}=\dfrac{37}{256}=0{,}1445$
- **c)** Al menos 2: $1-\left[P(0)+P(1)\right]=1-\dfrac{1+8}{256}=\dfrac{247}{256}=0{,}9648$

> [!success] Respuesta
> **0,0039** · **0,2188** · **0,1445** · **0,9648** (en el orden en que aparecen los ítems en la guía).

## Ejercicio 8 — Tubos defectuosos en los condensadores

**Datos:** un condensador tiene $n=60$ tubos, cada uno defectuoso con $p=0{,}04$ (independientes). **Modelo:** binomial, $n=60$. (Como $n=60$ **no** supera 100, se usa la binomial exacta y no Poisson, ver el cuadro de criterios.)

- **a)** Ningún tubo defectuoso: $P(X=0)=0{,}96^{60}=0{,}0864$
- **b)** Con $p=0{,}01$: $P(X=0)=0{,}99^{60}=0{,}5472$
- **c)** Segunda gama: $0<X\le10$ con $p=0{,}04$:
  $$P(1\le X\le10)=P(X\le10)-P(X=0)=1-P(0)-P(X>10)$$
  y $P(X>10)\approx0{,}00002$ (despreciable), con lo que $P(1\le X\le10)=1-0{,}0864=0{,}9136$.

> [!success] Respuesta
> a) **0,0864** · b) **0,5472** (mejora de ≈ 8,6 % a ≈ 54,7 %) · c) **0,9136**.

## Ejercicio 9 — Facturación en instalaciones de calefacción solar

**Datos:** en el 60 % de las instalaciones la factura baja al menos un tercio ⟹ $p=0{,}6$; $n=5$ instalaciones. **Modelo:** binomial, $q=0{,}4$.

- **a)** Exactamente 4 de 5: $\binom{5}{4}0{,}6^{4}\cdot0{,}4=5\cdot0{,}1296\cdot0{,}4=0{,}2592$
- **b)** Al menos 4 de 5: $P(4)+P(5)=0{,}2592+0{,}6^{5}=0{,}2592+0{,}0778=0{,}3370$

> [!success] Respuesta
> a) **0,2592** · b) **0,3370**.

## Ejercicio 10 — Naranjas de variedad Blanca ("sin ombligo")

**Datos:** muestra de $n=4$ naranjas; $p=\tfrac12$ de que sea Blanca (sin ombligo). **Modelo:** binomial, $n=4$, $p=q=0{,}5$ ⟹ $P(x)=\binom{4}{x}/16$.

| $x$ | 0 | 1 | 2 | 3 | 4 |
|:--:|:--:|:--:|:--:|:--:|:--:|
| $P(X=x)$ | 1/16 = 0,0625 | 4/16 = 0,25 | 6/16 = 0,375 | 4/16 = 0,25 | 1/16 = 0,0625 |

- **a)** Como mínimo una Blanca: $1-P(0)=1-0{,}0625=0{,}9375$
- **b)** Exactamente dos Blancas: $0{,}3750$
- **c)** Ninguna Blanca: $0{,}0625$
- **d)** Una o dos **sin ombligo** (= Blancas, el enunciado las identifica): $P(1)+P(2)=0{,}25+0{,}375=0{,}6250$

> [!success] Respuesta
> a) **0,9375** · b) **0,3750** · c) **0,0625** · d) **0,6250**.

## Ejercicio 11 — Cantidad esperada de muestras (partiendo del ejercicio 10)

**Datos:** 2000 muestras de 4 naranjas. Con probabilidad $p_i$ para cada suceso, la cantidad esperada de muestras es $2000\cdot p_i$ (esperanza de una binomial con $n=2000$ muestras, $E=np$).

| Ítem | Probabilidad (ej. 10) | Muestras esperadas |
|---|:--:|:--:|
| a) al menos una Blanca | 0,9375 | $2000\cdot0{,}9375=$ **1875** |
| b) exactamente dos Blancas | 0,3750 | $2000\cdot0{,}375=$ **750** |
| c) ninguna Blanca | 0,0625 | $2000\cdot0{,}0625=$ **125** |
| d) una o dos sin ombligo | 0,6250 | $2000\cdot0{,}625=$ **1250** |

> [!success] Respuesta
> a) **1875** · b) **750** · c) **125** · d) **1250** muestras (de 2000).

## Ejercicio 12 — Rayos gamma emitidos por una sustancia radioactiva

**Datos:** número de rayos gamma por segundo ~ Poisson con $\lambda=5{,}8$; el detector **deja de operar** cuando hay **más de 2** rayos en un segundo. **Modelo:** Poisson (dado), la ventana (1 s) es la de $\lambda$.

$$P(X>2)=1-\left[P(0)+P(1)+P(2)\right],\qquad P(x)=\frac{e^{-5{,}8}\,5{,}8^{x}}{x!}$$

| $x$ | 0 | 1 | 2 |
|:--:|:--:|:--:|:--:|
| $P(X=x)$ | 0,0030 | 0,0176 | 0,0509 |

$$P(X\le2)=0{,}0715\;\Rightarrow\;P(X>2)=1-0{,}0715=0{,}9285$$

> [!success] Respuesta
> $P(\text{el detector deja de funcionar})=\mathbf{0{,}9285}$ (≈ 92,85 %).

## Ejercicio 13 — Fusibles defectuosos

**Datos:** 0,8 % de los fusibles están defectuosos ($p=0{,}008$); muestra aleatoria de $n=400$.

**a) Variable:** $X$ = **cantidad de fusibles defectuosos** en la muestra de 400. Es **discreta** y, con ensayos independientes y $p$ constante, **binomial** con $n=400$, $p=0{,}008$, $q=0{,}992$:

$$E(x)=np=400\cdot0{,}008=3{,}2\qquad V(x)=npq=400\cdot0{,}008\cdot0{,}992=3{,}1744$$

Como $n>100$ y $p<0{,}01$ (y $np=3{,}2\le10$), se cumple el criterio de la cátedra para **aproximar con Poisson**, $\lambda=np=3{,}2$ (con $E=V=\lambda=3{,}2$).

**b) Exactamente 4 defectuosos:**

$$P(X=4)\approx\frac{e^{-3{,}2}\,3{,}2^{4}}{4!}=\frac{0{,}0408\cdot104{,}8576}{24}=0{,}1781$$

(con la binomial exacta: $\binom{400}{4}0{,}008^{4}0{,}992^{396}=0{,}1788$; la aproximación es muy buena).

> [!success] Respuesta
> a) Binomial($n=400$, $p=0{,}008$), aproximable por Poisson($\lambda=3{,}2$): $E(x)=\mathbf{3{,}2}$ fusibles; $V(x)=\mathbf{3{,}17}$ (binomial; con Poisson $V=\lambda=3{,}2$).
> b) $P(X=4)\approx\mathbf{0{,}1781}$ (Poisson) · $0{,}1788$ (binomial exacta).

## Ejercicio 14 — Cargamentos de frutas que llegan por hora

**Datos:** en promedio **3 cargamentos por hora**; se piden probabilidades **en dos horas**. **Modelo:** Poisson con proporcionalidad (p.9-10):

$$\lambda'=3\cdot\frac{2\ \text{h}}{1\ \text{h}}=6\ \text{cargamentos en 2 horas}$$

- **a)** Ninguno: $P(0)=e^{-6}=0{,}0025$
- **b)** Exactamente tres: $P(3)=\dfrac{e^{-6}\,6^{3}}{3!}=0{,}0892$
- **c)** Más de dos: $P(X>2)=1-\left[0{,}0025+0{,}0149+0{,}0446\right]=1-0{,}0620=0{,}9380$

> [!success] Respuesta
> a) **0,0025** · b) **0,0892** · c) **0,9380**.

## Ejercicio 15 — Imperfecciones en la placa de hojalata

**Datos:** en promedio **0,2 imperfecciones por minuto** ⟹ $\lambda$ proporcional al tiempo $t$: $\lambda'=0{,}2\,t$. **Modelo:** Poisson.

- **a)** 3 min ⟹ $\lambda'=0{,}6$: $P(X=1)=e^{-0{,}6}\cdot0{,}6=0{,}3293$
- **b)** 5 min ⟹ $\lambda'=1$: $P(X\ge2)=1-\left[P(0)+P(1)\right]=1-\left[e^{-1}+e^{-1}\right]=1-0{,}7358=0{,}2642$
- **c)** 15 min ⟹ $\lambda'=3$: *a lo sumo una* $=P(0)+P(1)=e^{-3}+3e^{-3}=0{,}0498+0{,}1494=0{,}1991$ (exacto $4e^{-3}=0{,}19915$)

> [!success] Respuesta
> a) **0,3293** · b) **0,2642** · c) **0,1991**.

## Ejercicio 16 — Personas alérgicas a un alimento

**Datos:** 0,1 % de la población es alérgica ⟹ $p=0{,}001$; se prueba con $n=1200$ personas. **Modelo:** ensayos independientes con $n=1200>100$ y $p=0{,}001<0{,}01$ ⟹ criterio de la cátedra para **Poisson**, $\lambda=np=1{,}2$.

- **a)** Exactamente dos: $P(X=2)=\dfrac{e^{-1{,}2}\,1{,}2^{2}}{2!}=0{,}3012\cdot0{,}72=0{,}2169$
- **b)** Más de dos: $P(X>2)=1-\left[P(0)+P(1)+P(2)\right]=1-\left[0{,}3012+0{,}3614+0{,}2169\right]=1-0{,}8795=0{,}1205$

(binomial exacta: $0{,}2170$ y $0{,}1204$).

> [!success] Respuesta
> a) **0,2169** · b) **0,1205**.

## Ejercicio 17 — Manchas en el pulido de un lente

**Datos:** promedio de **2 defectos por cm²**; el lente es defectuoso si tiene **3 o más** manchas; lente de **4 cm²**. **Modelo:** Poisson en una **superficie continua** con proporcionalidad:

$$\lambda'=2\cdot4=8\ \text{defectos en el lente}$$

*No defectuoso* ⟺ $X\le2$:

$$P(X\le2)=e^{-8}\left(1+8+\frac{8^{2}}{2}\right)=41\,e^{-8}=0{,}0003+0{,}0027+0{,}0107=0{,}0138$$

> [!success] Respuesta
> $P(\text{lente no defectuoso})=\mathbf{0{,}0138}$ (≈ 1,4 %: con 8 defectos esperados, casi todos los lentes de 4 cm² serían rechazados).

## Ejercicio 18 — Estudiantes insatisfechos con el libro de texto

**Datos:** clase de $N=20$; $X=15$ insatisfechos; muestra de $n=4$ (sin repetir estudiantes). **Modelo:** **hipergeométrica** ($n/N=0{,}20>0{,}05$). Exactamente $x=3$ insatisfechos:

$$P(x=3)=\frac{\binom{15}{3}\binom{5}{1}}{\binom{20}{4}}=\frac{455\cdot5}{4845}=0{,}4696$$

> [!success] Respuesta
> $P(x=3)=\mathbf{0{,}4696}$.

## Ejercicio 19 — Grabadoras defectuosas

**Datos:** $N=20$ grabadoras, $X=5$ defectuosas; se escogen $n=10$ al azar para revisión. **Modelo:** hipergeométrica. Exactamente $x=2$ defectuosas:

$$P(x=2)=\frac{\binom{5}{2}\binom{15}{8}}{\binom{20}{10}}=\frac{10\cdot6435}{184\,756}=0{,}3483$$

> [!success] Respuesta
> $P(x=2)=\mathbf{0{,}3483}$.

## Ejercicio 20 — Equipo de trabajo con ingenieros

**Datos:** equipo de $N=14$ personas con $X=5$ ingenieros; se eligen $n=5$ al azar. **Modelo:** hipergeométrica.

- **a)** Al menos un ingeniero:

$$P(x\ge1)=1-P(0)=1-\frac{\binom{5}{0}\binom{9}{5}}{\binom{14}{5}}=1-\frac{126}{2002}=1-0{,}0629=0{,}9371$$

- **b)** Exactamente tres:

$$P(x=3)=\frac{\binom{5}{3}\binom{9}{2}}{\binom{14}{5}}=\frac{10\cdot36}{2002}=0{,}1798$$

> [!success] Respuesta
> a) **0,9371** · b) **0,1798**.

## Ejercicio 21 — Partículas radiactivas sobre un blanco

**Datos:** tasa de **3 partículas por minuto**; se pide en **un minuto** (ventana igual a la de la tasa ⟹ $\lambda=3$). **Modelo:** Poisson.

$$P(X=2)=\frac{e^{-3}\,3^{2}}{2!}=\frac{0{,}0498\cdot9}{2}=0{,}2240$$

> [!success] Respuesta
> $P(X=2)=\mathbf{0{,}2240}$.

## Ejercicio 22 — Graduación de estudiantes ingresantes

**Datos:** $p=0{,}4$ de que un ingresante se gradúe; $n=5$ estudiantes. **Modelo:** binomial, $q=0{,}6$.

- **a)** Ninguno: $0{,}6^{5}=0{,}0778$
- **b)** Uno: $\binom{5}{1}0{,}4\cdot0{,}6^{4}=5\cdot0{,}4\cdot0{,}1296=0{,}2592$
- **c)** Al menos uno: $1-P(0)=1-0{,}0778=0{,}9222$
- **d)** Todos: $0{,}4^{5}=0{,}0102$

> [!success] Respuesta
> a) **0,0778** · b) **0,2592** · c) **0,9222** · d) **0,0102**.

## Ejercicio 23 — Departamento de Sistemas: analistas al interior del país

**Datos:** $N=10$ profesionales; $X=6$ con **menos de cinco años** de antigüedad (y 4 con más de cinco); se forma al azar un grupo de $n=3$ **sin repetir personas**. **Modelo:** hipergeométrica, $x$ = cantidad de analistas del grupo con menos de 5 años; $\binom{10}{3}=120$.

- **a)** Viajan 3 con menos de 5 años: $P(x=3)=\dfrac{\binom{6}{3}\binom{4}{0}}{120}=\dfrac{20}{120}=0{,}1667$
- **b)** Exactamente 2: $P(x=2)=\dfrac{\binom{6}{2}\binom{4}{1}}{120}=\dfrac{60}{120}=0{,}5000$
- **c)** Como mínimo 2: $P(x\ge2)=P(2)+P(3)=0{,}5000+0{,}1667=0{,}6667$
- **d)** Al menos uno: $P(x\ge1)=1-P(0)=1-\dfrac{\binom{6}{0}\binom{4}{3}}{120}=1-\dfrac{4}{120}=0{,}9667$
- **e)** Variable: $x$ = nº de analistas con menos de cinco años en el grupo de 3 (hipergeométrica, $x=0,1,2,3$). Con $p=X/N=0{,}6$, $q=0{,}4$:

$$E(x)=n\,p=3\cdot0{,}6=1{,}8\qquad V(x)=n\,p\,q\,\frac{N-n}{N-1}=3\cdot0{,}6\cdot0{,}4\cdot\frac{7}{9}=0{,}56$$

> [!success] Respuesta
> a) **0,1667** · b) **0,5000** · c) **0,6667** · d) **0,9667** · e) hipergeométrica; $E(x)=\mathbf{1{,}8}$ analistas, $V(x)=\mathbf{0{,}56}$ (desvío $\approx0{,}75$).

## Ejercicio 24 — Seguros médicos mayores (enfermedad rara)

**Datos:** $p=0{,}001$ de tener la enfermedad; grupo asegurado de $n=3000$. **Modelo:** evento **raro** con $n=3000>100$ y $p=0{,}001<0{,}01$ ⟹ **Poisson** con $\lambda=np=3$ (la binomial es el modelo "de fondo", $E=np$).

- **a)** Número esperado: $E(x)=\lambda=np=3000\cdot0{,}001=3$ personas.
- **b)** Ninguna: $P(X=0)=e^{-3}=0{,}0498$
- **c)** Al menos una: $P(X\ge1)=1-e^{-3}=1-0{,}0498=0{,}9502$

(con la binomial exacta: $0{,}0497$ y $0{,}9503$).

> [!success] Respuesta
> a) **3** personas · b) **0,0498** · c) **0,9502**.

## Ejercicio 25 — Alfajores con falla de tamaño

**Datos:** $N=12$ alfajores, de los cuales **4 tienen falla** (y 8 no); se toman $n=3$ para empaquetar (sin reposición). **Modelo:** hipergeométrica, $\binom{12}{3}=220$.

- **a)** *Solo un alfajor sin falla* = exactamente 1 sin falla y 2 con falla. Tomando como característica "con falla" ($X=4$, $x=2$):

$$P=\frac{\binom{4}{2}\binom{8}{1}}{\binom{12}{3}}=\frac{6\cdot8}{220}=0{,}2182$$

- **b)** *Al menos uno con falla:* $1-P(\text{ninguno con falla})=1-\dfrac{\binom{4}{0}\binom{8}{3}}{220}=1-\dfrac{56}{220}=1-0{,}2545=0{,}7455$
- **c)** Esperanza de alfajores **sin falla** (característica "sin falla": $X=8$): $E(x)=n\dfrac{X}{N}=3\cdot\dfrac{8}{12}=2$

> [!success] Respuesta
> a) **0,2182** · b) **0,7455** · c) **2** alfajores sin falla.

---

## ✅ Tabla de respuestas

| Ej. | Modelo | Resultado |
|:--:|---|---|
| 1 | Binomial $n=20$, $p=0{,}08$ | a) 0,1887 · b) 0,0706 |
| 2 | Poisson $\lambda=2{,}5$ | a) 0,0821 · b) 0,2424 |
| 3 | Hipergeométrica $N=50$, $X=8$, $n=10$ | a) 0,3217 · b) 0,0407 |
| 4 | a) Binomial $n=15$ · b) Poisson $\lambda'=9{,}6$ | a) 0,3333 · b) 0,9962 |
| 5 | Binomial $n=10$ | a) 0,0547 · b) 0,9893 · c) ⚠️ ($p=0{,}8$) 0,6778 y ≈ 1,0000 |
| 6 | Binomial $n=5$, $p=0{,}4$ | 0,3456 · 0,3174 · 0,6826 · $E=2$, $V=1{,}2$ |
| 7 | Binomial $n=8$, $p=0{,}5$ | 0,0039 · 0,2188 · 0,1445 · 0,9648 |
| 8 | Binomial $n=60$ | 0,0864 · 0,5472 · 0,9136 |
| 9 | Binomial $n=5$, $p=0{,}6$ | 0,2592 · 0,3370 |
| 10 | Binomial $n=4$, $p=0{,}5$ | 0,9375 · 0,3750 · 0,0625 · 0,6250 |
| 11 | $2000\cdot P$ del ej. 10 | 1875 · 750 · 125 · 1250 |
| 12 | Poisson $\lambda=5{,}8$ | 0,9285 |
| 13 | Binomial $n=400$ (≈ Poisson $\lambda=3{,}2$) | $E=3{,}2$, $V=3{,}17$ · 0,1781 (exacta 0,1788) |
| 14 | Poisson $\lambda'=6$ | 0,0025 · 0,0892 · 0,9380 |
| 15 | Poisson $\lambda'=0{,}6;\,1;\,3$ | 0,3293 · 0,2642 · 0,1991 |
| 16 | Poisson $\lambda=1{,}2$ | 0,2169 · 0,1205 |
| 17 | Poisson $\lambda'=8$ | 0,0138 |
| 18 | Hipergeométrica $N=20$, $X=15$, $n=4$ | 0,4696 |
| 19 | Hipergeométrica $N=20$, $X=5$, $n=10$ | 0,3483 |
| 20 | Hipergeométrica $N=14$, $X=5$, $n=5$ | 0,9371 · 0,1798 |
| 21 | Poisson $\lambda=3$ | 0,2240 |
| 22 | Binomial $n=5$, $p=0{,}4$ | 0,0778 · 0,2592 · 0,9222 · 0,0102 |
| 23 | Hipergeométrica $N=10$, $X=6$, $n=3$ | 0,1667 · 0,5000 · 0,6667 · 0,9667 · $E=1{,}8$, $V=0{,}56$ |
| 24 | Poisson $\lambda=3$ | $E=3$ · 0,0498 · 0,9502 |
| 25 | Hipergeométrica $N=12$, $X=4$, $n=3$ | 0,2182 · 0,7455 · $E=2$ |

## 🔗 Relacionado

[[Unidad 5 y 6 - Distribuciones de probabilidad/index|Unidades 5 y 6]] · [[PYE U5-6 - Distribuciones de probabilidad (Súper Resumen)]] · [[Preguntas PYE U5-6]] · [[Formulario PYE]] · [[Guías de ejercicios PYE]] · [[Modelos de examen PYE]] · siguiente: [[TP6 - Distribuciones continuas (Guía 2025)]]
