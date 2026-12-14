---
title: TP4 — Variables aleatorias (Guía 2025)
description: Resolución del TP4 de la Guía de TP ISI 2025 de PYE. Distribuciones de probabilidad discretas y continuas, función de probabilidad, función de densidad, función de distribución acumulada, esperanza y varianza.
tags: [pye, guia-tp-2025, pye-u4]
aliases: [TP4 2025, Guía 2025 TP4, Resolución TP4 PYE 2025]
---

# 📝 TP4 — Variables aleatorias (Guía 2025)

*(Guía TP ISI 2025, págs. 22-25 · teoría: [[U4 Var Aleatoria.pdf|U4]] y [[Unidad 4.pdf|apunte del campus 2025, Unidad 4]] · apuntes: [[Unidad 4 - Variable aleatoria/index|Unidad 4]])*

> [!info] Cómo está resuelto
> - **Fuentes de la cátedra:** el cuadro comparativo discreta/continua de la propia guía (pág. 22), la presentación U4 (función de probabilidad p.5; densidad p.7-8; $F(x)$ p.9-11; esperanza p.12; varianza p.15) y el apunte del campus. **Para la varianza continua se usa la fórmula de definición** de la cátedra (la fórmula de trabajo figura solo para el caso discreto).
> - **Redondeo:** las probabilidades exactas se dan como fracción o decimal; $E$, $V$ y desvío con 2-4 decimales. Todo verificado con Python (`scipy`, `fractions`).
> - Leyenda: ✔️ resuelto · 🔧 se explica el método · ⚠️ a confirmar con la cátedra.

## Resumen de fórmulas de la cátedra

| | **Discreta** | **Continua** |
| --- | --- | --- |
| Distribución | función de probabilidad $p_i$ o $p(x)$ (bastones) | función de densidad $f(x)$ (áreas) |
| Probabilidad | $P(x_i=x_u)=p_u$; en un punto | $P(x_1\le X\le x_2)=\int_{x_1}^{x_2}f(x)\,dx=A$; **en un punto no tiene sentido** ($P(X=x_0)=0$) |
| Condición de cierre | $\sum p_i=1$ | $\int_{-\infty}^{+\infty}f(x)\,dx=1$ (y $f(x)\ge0$) |
| Acumulada $F(x)=P(X\le x)$ | $F(x_u)=\sum_{i\le u}p_i$ (escalera) | $F(x_u)=\int_{-\infty}^{x_u}f(x)\,dx$ |
| Esperanza | $E(x)=\sum x_i\,p_i$ | $E(x)=\int x\,f(x)\,dx$ |
| Varianza | $V(x)=\sum[x_i-E(x)]^2p_i=\sum x_i^2p_i-[E(x)]^2$ | $V(x)=\int[x-E(x)]^2f(x)\,dx$ |
| Desvío | $DS(x)=\sigma_x=\sqrt{V(x)}$ | igual |

Propiedades de $F$ (U4 p.11): monótona no decreciente; $F(-\infty)=0$, $F(+\infty)=1$; $P(a<X\le b)=F(b)-F(a)$. La esperanza y la varianza valen **si se cumple la condición de cierre** (U4 p.12).

Notas: [[Variable aleatoria]] · [[Distribución de probabilidad discreta]] · [[Distribución de probabilidad continua]] · [[Función de distribución acumulada]] · [[Esperanza matemática]] · [[Varianza de una variable aleatoria]] · [[Propiedades de la esperanza y la varianza]] · [[Decisiones con esperanza matemática]].

---

## Ejercicio 1 — Control de fallas durante el pelambre ✔️

**Datos (pág. 22).** $X$ = n.º de pieles defectuosas en un lote de 10:

| $x$ | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| $p(x)$ | 0,10 | 0,25 | 0,30 | 0,20 | 0,10 | 0,05 |

**a) Validez.** Todas las $p(x)\ge0$ y **condición de cierre** (U4 p.5): $\sum p_i=0{,}10+0{,}25+0{,}30+0{,}20+0{,}10+0{,}05=1{,}00$ ✔️ ⇒ es una distribución de probabilidad válida.

**b) Esperanza.**
$$E(X)=\sum x_i p_i=0(0{,}10)+1(0{,}25)+2(0{,}30)+3(0{,}20)+4(0{,}10)+5(0{,}05)=0+0{,}25+0{,}60+0{,}60+0{,}40+0{,}25=2{,}10$$

**c) Dos o menos fallas:** $P(X\le2)=0{,}10+0{,}25+0{,}30=0{,}65$ (es $F(2)$).

**d) Más de 3 fallas:** $P(X>3)=p(4)+p(5)=0{,}10+0{,}05=0{,}15$.

> [!success] Respuesta
> a) Válida ($\sum p=1$). b) $E(X)=2{,}10$ pieles defectuosas por lote. c) $0{,}65$. d) $0{,}15$.

---

## Ejercicio 2 — Optimización del tratamiento de efluentes ✔️ ⚠️

**Datos (págs. 22-23).** Categorías de efluente: **Etapa Húmeda Crítica** (alta abrasividad) $45\,\%$; **Etapa Intermedia** (moderada) $40\,\%$; **Etapa Final** (baja) $15\,\%$. $X$ = categoría del próximo volumen.

> [!warning] ⚠️ La guía no asigna números a las categorías
> Una variable aleatoria **asigna un número real a cada resultado** (U4 p.3), pero el enunciado no dice qué valor toma $X$ en cada categoría. Se usó el orden en que figuran en la guía: $X=1$ (húmeda crítica, alta abrasividad), $X=2$ (intermedia), $X=3$ (final). Cualquier otra codificación da las mismas probabilidades.

**a) Función de probabilidad** (cierre: $0{,}45+0{,}40+0{,}15=1$ ✔️):
$$p(x)=\begin{cases}0{,}45 & x=1\\ 0{,}40 & x=2\\ 0{,}15 & x=3\\ 0 & \text{de lo contrario}\end{cases}$$

**b) Gráficas** (se hacen en Excel/papel):
- **Barras / bastones:** eje $x$ con 1, 2, 3; altura de cada bastón $=p(x)$.
- **Línea:** se unen con una poligonal los puntos $(1;0{,}45)$, $(2;0{,}40)$, $(3;0{,}15)$.

| $x$ | $p(x)$ | Bastón |
| :-: | :-: | --- |
| 1 | 0,45 | █████████ |
| 2 | 0,40 | ████████ |
| 3 | 0,15 | ███ |

**c) Al menos moderada abrasividad** (categorías 1 o 2, excluyentes): $P(X\le2)=0{,}45+0{,}40=0{,}85$.

**d) «Riesgo de alta abrasividad: ¿probabilidad de Etapa final?»** Literalmente se pide la Etapa Final: $P(X=3)=0{,}15$.

> [!warning] ⚠️ Inciso d: título y pregunta no coinciden
> «Riesgo de **Alta** Abrasividad» pero se pregunta por la **Etapa final**, que es de **baja** abrasividad. Se respondió lo que dice la pregunta ($0{,}15$). Si se buscaba la alta abrasividad (Etapa Húmeda Crítica), la respuesta sería $P(X=1)=0{,}45$. **Consulta para el docente.**

> [!success] Respuesta
> a) $p(1)=0{,}45$; $p(2)=0{,}40$; $p(3)=0{,}15$. c) $0{,}85$. d) $0{,}15$ (⚠️ $0{,}45$ si se refiere a alta abrasividad).

---

## Ejercicio 3 — Residuos sólidos: uso de $F(x)$ ✔️

**Datos (pág. 23).** $F(x)=0$ si $x<0$; $0{,}10$ ($0\le x<1$); $0{,}35$ ($1\le x<2$); $0{,}60$ ($2\le x<3$); $0{,}85$ ($3\le x<4$); $0{,}95$ ($4\le x<5$); $1{,}00$ ($x\ge5$). Se pide usar **solo** $F(x)$, con la propiedad $P(a<X\le b)=F(b)-F(a)$ (U4 p.11); en una discreta, $P(X=x)$ es el **salto** de $F$ en $x$.

| Inciso | Cálculo con $F$ | Resultado |
| --- | --- | :-: |
| a) $P(X=0)$ | $F(0)$ | $0{,}10$ |
| b) $P(X=2)$ | $F(2)-F(1)=0{,}60-0{,}35$ | $0{,}25$ |
| c) $P(X<3)$ | $=P(X\le2)=F(2)$ | $0{,}60$ |
| d) $P(X\ge1)$ | $1-P(X\le0)=1-F(0)=1-0{,}10$ | $0{,}90$ |
| e) $P(1\le X\le4)$ | $=P(0<X\le4)=F(4)-F(0)=0{,}95-0{,}10$ | $0{,}85$ |
| f) $P(X>3)$ | $1-F(3)=1-0{,}85$ | $0{,}15$ |

*(Control: los saltos dan $p(0..5)=0{,}10;\,0{,}25;\,0{,}25;\,0{,}25;\,0{,}10;\,0{,}05$, que suman $1$ ✔️.)*

> [!success] Respuesta
> a) $0{,}10$ · b) $0{,}25$ · c) $0{,}60$ · d) $0{,}90$ · e) $0{,}85$ · f) $0{,}15$.

---

## Ejercicio 4 — Temperatura de los servidores (uniforme 58-68 °C) ✔️ ⚠️

**Datos (pág. 23-24).** $f(x)=\dfrac{1}{68-58}=\dfrac1{10}$ para $58\le x\le68$ (en °C), $0$ en otro caso.

> [!warning] ⚠️ El título habla de humedad y la pregunta c) también
> El título es «Distribución de **humedad** después del remojo» y el inciso c) pregunta por «humedad entre 60 % y 64 %», pero el enunciado define $X$ como **temperatura** de los procesadores en °C. Además usa $f(y)$ y $E(Y)$ en vez de $X$, y la integral de la pág. 24 tiene los límites invertidos ($\int_{68}^{58}$). Se resolvió con la variable del enunciado ($X$ = temperatura en °C) y el intervalo $60$ a $64$. **Consulta para el docente.**

**a) Gráfica de $f(x)$:** un **rectángulo** de base $[58;68]$ y altura constante $0{,}1$; fuera del intervalo, $f=0$. Control de cierre: área $=10\times0{,}1=1$ ✔️.

**b) Esperanza** (fórmula de la cátedra, $E=\int x f(x)dx$):
$$E(X)=\int_{58}^{68}x\cdot\frac1{10}\,dx=\frac{1}{10}\cdot\frac{68^2-58^2}{2}=\frac{4624-3364}{20}=63$$
*Por geometría:* el rectángulo es simétrico, así que la esperanza es el **punto medio**: $\frac{58+68}{2}=63$ ✔️.

**c) Entre 60 y 64** (analítico):
$$P(60\le X\le64)=\int_{60}^{64}\frac1{10}\,dx=\frac{64-60}{10}=0{,}40$$
*Geométrico:* base $4$ × altura $0{,}1$ $=0{,}4$ ✔️.

> [!success] Respuesta
> a) Rectángulo de altura $0{,}1$ entre 58 y 68. b) $E=63$ °C. c) $P=0{,}40$.

---

## Ejercicio 5 — Tiempo de entrega (uniforme 5-10 días) ✔️

**Datos (pág. 24).** $f(x)=\dfrac15$ para $5\le x\le10$ (días).

**a) Validez:** $f(x)\ge0$ y $\displaystyle\int_5^{10}\frac15dx=\frac{10-5}{5}=1$ ✔️ ⇒ es una densidad válida.

**b) Antes de 7 días:** $P(X<7)=\displaystyle\int_5^7\frac15dx=\frac{2}{5}=0{,}40$.

**c) Entre 6,5 y 8,5:** $P=\dfrac{8{,}5-6{,}5}{5}=\dfrac25=0{,}40$.

**d) Después de 9 días:** $P(X>9)=\displaystyle\int_9^{10}\frac15dx=\frac15=0{,}20$.

**e) Tiempo esperado:**
$$E(X)=\int_5^{10}x\cdot\frac15\,dx=\frac15\cdot\frac{10^2-5^2}{2}=\frac{75}{10}=7{,}5\ \text{días}$$

**f) Varianza y desvío** (fórmula de definición para el caso continuo, U4 p.15, con $E=7{,}5$):
$$V(X)=\int_5^{10}(x-7{,}5)^2\cdot\frac15\,dx=\frac{1}{15}\Big[(x-7{,}5)^3\Big]_5^{10}=\frac{2{,}5^3+2{,}5^3}{15}=\frac{31{,}25}{15}=2{,}0833\ \text{días}^2$$
$$DS(X)=\sqrt{2{,}0833}=1{,}4434\ \text{días}$$

*Consejo de gestión:* «antes de 7 días» es el primer $40\,\%$ del rango $[5;10]$, y coincide con $P(X<7)=0{,}40$ del inciso b.

> [!success] Respuesta
> a) Válida. b) $0{,}40$. c) $0{,}40$. d) $0{,}20$. e) $E=7{,}5$ días. f) $V=2{,}0833$ días², $DS=1{,}4434$ días.

---

## Ejercicio 6 — Tiempo de estabilización de la base de datos ⚠️ (la densidad no cierra)

**Datos (pág. 24).** $Y$ = horas hasta estabilizarse; $g(y)=\tfrac38(2-y)$ si $0\le y\le2$, y $0$ en otro caso.

> [!warning] ⚠️ Tal como está impresa, $g(y)$ **no es una función de densidad**
> Condición de cierre de la cátedra (U4 p.7): $\int g(y)\,dy=1$. Aquí:
> $$\int_0^2\tfrac38(2-y)\,dy=\tfrac38\Big[2y-\tfrac{y^2}2\Big]_0^2=\tfrac38\cdot2=\tfrac34\ne1$$
> Además la cátedra solo define la esperanza «si se cumple $\int f=1$» (U4 p.12). Por eso los incisos **no tienen sentido estricto** con esta $g$. Se muestra (1) la **aplicación directa** de las fórmulas de la cátedra con la $g$ impresa, rotulada como tal, y (2) dos **hipótesis de corrección** para que el docente confirme cuál era la intención.

**(1) Aplicación directa con la $g$ impresa (⚠️ no válida como densidad):**

a) $P(Y<1)=\displaystyle\int_0^1\tfrac38(2-y)dy=\tfrac38\Big[2y-\tfrac{y^2}{2}\Big]_0^1=\tfrac38\cdot\tfrac32=\tfrac9{16}=0{,}5625$

b) $P(0{,}5\le Y\le1{,}5)=\tfrac38\Big[2y-\tfrac{y^2}{2}\Big]_{0{,}5}^{1{,}5}=\tfrac38(1{,}875-0{,}875)=\tfrac38=0{,}3750$

c) $E(Y)=\displaystyle\int_0^2y\cdot\tfrac38(2-y)dy=\tfrac38\Big[y^2-\tfrac{y^3}{3}\Big]_0^2=\tfrac38\cdot\tfrac43=0{,}5$ h

**(2) Hipótesis de corrección** (cálculo con la fórmula de la cátedra; ambas **sí** cierran en 1):

| Hipótesis | $g(y)$ | $\int_0^2 g$ | a) $P(Y<1)$ | b) $P(0{,}5\le Y\le1{,}5)$ | c) $E(Y)$ |
| --- | --- | :-: | :-: | :-: | :-: |
| H1: el exponente 2 quedó sin escribir | $\tfrac38(2-y)^2$ | 1 | $\tfrac78=0{,}8750$ | $\tfrac{13}{32}=0{,}4063$ | $0{,}5$ h |
| H2: la constante correcta es $\tfrac12$ | $\tfrac12(2-y)$ | 1 | $0{,}7500$ | $0{,}5000$ | $\tfrac23=0{,}6667$ h |

**Interpretación de $E(Y)$:** es el **tiempo medio** que tarda el rendimiento de la base de datos en estabilizarse tras el script (el promedio a largo plazo si se repitiera la operación muchas veces; U4 p.12).

> [!success] Respuesta
> Con la $g$ **impresa** (no válida, área $=0{,}75$): a) $0{,}5625$ · b) $0{,}375$ · c) $E=0{,}5$ h. Con H1: $0{,}875$; $0{,}4063$; $0{,}5$ h. Con H2: $0{,}75$; $0{,}5$; $0{,}6667$ h. **Consulta para el docente:** cuál es la $g(y)$ correcta.

---

## Ejercicio 7 — Variable discreta 0 a 3 (complementario) ✔️

**Datos (pág. 24).** $x=0,1,2,3$ con $p=\tfrac18,\tfrac38,\tfrac38,\tfrac18$ (suman $1$ ✔️).

| $x_i$ | $p_i$ | $x_ip_i$ | $x_i^2p_i$ |
| :-: | :-: | :-: | :-: |
| 0 | 1/8 | 0 | 0 |
| 1 | 3/8 | 3/8 | 3/8 |
| 2 | 3/8 | 6/8 | 12/8 |
| 3 | 1/8 | 3/8 | 9/8 |
| **Σ** | **1** | **12/8 = 1,5** | **24/8 = 3** |

$$E(X)=1{,}5\qquad V(X)=\sum x_i^2p_i-[E(X)]^2=3-1{,}5^2=0{,}75\qquad DS=\sqrt{0{,}75}=0{,}8660$$

> [!success] Respuesta
> $E(X)=1{,}5$; $V(X)=0{,}75$ ($DS=0{,}866$).

---

## Ejercicio 8 — Seis valores equiprobables (complementario) ✔️

**Datos (pág. 25).** $x=1,\dots,6$, cada uno con $p=\tfrac16$.

$$E(X)=\frac{1+2+3+4+5+6}{6}=\frac{21}{6}=3{,}5\qquad \sum x_i^2p_i=\frac{1+4+9+16+25+36}{6}=\frac{91}{6}=15{,}1667$$
$$V(X)=\frac{91}{6}-3{,}5^2=15{,}1667-12{,}25=2{,}9167=\frac{35}{12}\qquad DS=1{,}7078$$

> [!success] Respuesta
> $E(X)=3{,}5$; $V(X)=\dfrac{35}{12}=2{,}9167$ ($DS=1{,}7078$).

---

## Ejercicio 9 — Caídas del sistema de computación (complementario) ✔️

**Datos (pág. 25).** $X$ = n.º de períodos por semana en que el sistema se cae:

| $x_i$ | 4 | 5 | 6 | 7 | 8 | 9 |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| $p_i$ | 0,01 | 0,08 | 0,29 | 0,42 | 0,14 | 0,06 |

Cierre: $\sum p_i=1{,}00$ ✔️.

| $x_i$ | $x_ip_i$ | $x_i^2p_i$ |
| :-: | :-: | :-: |
| 4 | 0,04 | 0,16 |
| 5 | 0,40 | 2,00 |
| 6 | 1,74 | 10,44 |
| 7 | 2,94 | 20,58 |
| 8 | 1,12 | 8,96 |
| 9 | 0,54 | 4,86 |
| **Σ** | **6,78** | **47,00** |

a) **Número esperado de veces por semana que no trabaja:** $E(X)=6{,}78$.

b) **Varianza:** $V(X)=47{,}00-6{,}78^2=47{,}00-45{,}9684=1{,}0316$ ($DS=1{,}0157$).

> [!success] Respuesta
> a) $E(X)=6{,}78$ períodos por semana. b) $V(X)=1{,}0316$ ($DS=1{,}0157$).

---

## Ejercicio 10 — Distribución con un dato faltante (complementario) ✔️ ⚠️

**Datos (pág. 25).**

| $x$ | −8 | 12 | 16 | 24 | 34 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| $p(x)$ | 1/8 | 1/6 | **…** | 3/8 | 1/6 |

**Probabilidad faltante** (condición de cierre, $\sum p_i=1$):
$$p(16)=1-\Big(\frac18+\frac16+\frac38+\frac16\Big)=1-\frac{3+4+9+4}{24}=1-\frac{20}{24}=\frac{4}{24}=\frac16$$

| $x_i$ | $p_i$ | $x_ip_i$ | $x_i^2p_i$ |
| :-: | :-: | :-: | :-: |
| −8 | 1/8 | −1 | 8 |
| 12 | 1/6 | 2 | 24 |
| 16 | 1/6 | 8/3 | 128/3 |
| 24 | 3/8 | 9 | 216 |
| 34 | 1/6 | 17/3 | 578/3 |

a) $E(X)=-1+2+\tfrac83+9+\tfrac{17}3=\dfrac{55}{3}=18{,}3333$.
   $V(X)=E(X^2)-[E(X)]^2=\dfrac{1450}{3}-\Big(\dfrac{55}{3}\Big)^2=483{,}3333-336{,}1111=147{,}2222\ \Big(=\dfrac{1325}{9}\Big)$, $DS=12{,}1335$.

b) $E(X^2)=\sum x_i^2p_i=8+24+\tfrac{128}3+216+\tfrac{578}3=\dfrac{1450}{3}=483{,}3333$.

> [!warning] ⚠️ El valor faltante no está dado
> La guía deja $p(16)$ como «…»: se obtuvo por la **condición de cierre** (única información disponible), no se inventó ningún dato.

> [!success] Respuesta
> $p(16)=\tfrac16$. a) $E(X)=18{,}3333$; $V(X)=147{,}2222$ ($DS=12{,}13$). b) $E(X^2)=483{,}3333$.

---

## ✅ Tabla de respuestas

| Ejercicio | Resultado | Estado |
| --- | --- | :-: |
| 1 | Válida; $E=2{,}10$; $P(X\le2)=0{,}65$; $P(X>3)=0{,}15$ | ✔️ |
| 2 | $p=0{,}45;0{,}40;0{,}15$; $0{,}85$; $0{,}15$ (⚠️ $0{,}45$) | ✔️ ⚠️ |
| 3 | $0{,}10$; $0{,}25$; $0{,}60$; $0{,}90$; $0{,}85$; $0{,}15$ | ✔️ |
| 4 | Rectángulo de altura $0{,}1$; $E=63$; $P=0{,}40$ | ✔️ ⚠️ |
| 5 | Válida; $0{,}40$; $0{,}40$; $0{,}20$; $E=7{,}5$; $V=2{,}0833$; $DS=1{,}4434$ | ✔️ |
| 6 | $g$ impresa no cierra ($\int=0{,}75$): $0{,}5625$; $0{,}375$; $0{,}5$ (alternativas H1/H2 en la nota) | ⚠️ 🔧 |
| 7 | $E=1{,}5$; $V=0{,}75$ | ✔️ |
| 8 | $E=3{,}5$; $V=2{,}9167$ | ✔️ |
| 9 | $E=6{,}78$; $V=1{,}0316$ | ✔️ |
| 10 | $p(16)=\tfrac16$; $E=18{,}3333$; $V=147{,}2222$; $E(X^2)=483{,}3333$ | ✔️ |

## 🔗 Relacionado

- Unidad: [[Unidad 4 - Variable aleatoria/index|Unidad 4]] · [[PYE U4 - Variable aleatoria (Súper Resumen)]] · [[Preguntas PYE U4]]
- TP anteriores: [[TP1 - Los métodos estadísticos (Guía 2025)]] · [[TP3 - Teoría de probabilidad (Guía 2025)]]
- Material general: [[Formulario PYE]] · [[Guías de ejercicios PYE]] · [[Modelos de examen PYE]]
