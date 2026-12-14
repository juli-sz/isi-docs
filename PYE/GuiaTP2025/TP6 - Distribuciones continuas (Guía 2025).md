---
title: "TP6 — Distribuciones de probabilidad continuas (Guía 2025)"
description: "Resolución completa del TP6 de la Guía de TP ISI 2025 de Probabilidad y Estadística: distribución normal con la Tabla Nº 1 (áreas de 0 a z), búsqueda directa e inversa, problemas complementarios y problema integrador de Martín."
tags: [pye, guia-tp-2025, pye-u5-6, pye-u4]
aliases: [TP6 2025, TP6 Guía 2025, Guía TP6 distribuciones continuas, TP6 PYE 2025, Problema integrador Martín]
---
# 📝 TP6 — Distribuciones de probabilidad continuas (Guía 2025)

*(Guía TP ISI 2025, págs. 32-37 · teoría: [[U5 y 6 Distrib probab_.pdf|U5 y 6]] · apuntes: [[CampusPYE-2025/Unidad 5 y 6.pdf|Unidad 5 y 6 (Garber)]] · [[Unidad 5 y 6 - Distribuciones de probabilidad/index|Unidades 5 y 6]] · guía: [[Fuentes/Guia TP ISI 2025.pdf|Guía TP ISI 2025]] · tabla: [[Fuentes/Tablas estadisticas.pdf|Tablas estadisticas.pdf]])*

> [!info] Cómo está resuelto
> - **Fuentes de la cátedra:** [[U5 y 6 Distrib probab_.pdf|U5 y 6]] p.15-22 (normal, variable estandarizada, casos de manejo de tabla, Tabla Nº 1), recuadro de la propia guía (p.32), *Para resolver ejercicios* (TP.8) y, para el integrador, [[U4 Var Aleatoria.pdf|U4]] (función de probabilidad, $F(x)$, función de densidad) y las demás partes de U5-6.
> - **Tabla Nº 1 = área de 0 a $z$:** $A(z)=P(0\le Z\le z)$ (se leyó la tabla de la cátedra como imagen). Todo se arma con **simetría** y con las **mitades de 0,50** ([[Manejo de la tabla normal (casos)]], [[Tabla normal estándar de la cátedra]]).
> - **Convenciones:** $z$ a **2 decimales** (redondeo habitual); áreas **de tabla** con 4 decimales; probabilidades a 4 decimales. En la **búsqueda inversa**, si el área no está exacta se toma el valor **más cercano** de la tabla y, si queda **justo en el medio** de dos columnas, se promedian los dos $z$ (p.19; *Para resolver ejercicios*, TP.8), por eso $0{,}45\to z=1{,}645$. Si $\lvert z\rvert>3{,}99$ la tabla da $A=0{,}5000$. Verificado con Python (el valor exacto con `scipy` difiere en el 3.º-4.º decimal, y se menciona si es relevante).
> - **Leyenda:** ✔️ resuelto · 🔧 se explica el método · ⚠️ a confirmar con la cátedra. En este TP: **13 ejercicios + integrador, todos ✔️**; con ⚠️ puntuales en los ejercicios 1 (enunciado), 2, 3 y 4 (dependen de los datos del TP2 y de qué desvío usar) y en el integrador (supuesto de normalidad).
> - **Datos de otros TP:** los ejercicios 2, 3 y 4 retoman el **caso I del TP2** (págs. 6-7 de la guía: problemas 1, 2 y 4). Los datos se copian acá.
> - **Alcance del integrador:** el título dice "Unidades 3, 4, 5, 6 y 7", pero las págs. 36-37 **no traen ningún ítem de muestras (U7)** ni uno de probabilidad pura (U3): se usan U3 (regla de la adición, sucesos condicionales en la hipergeométrica), U4, U5 y U6 (y U2 para el cuartil). Ver el aviso al final del integrador.

## Resumen de fórmulas de la cátedra

| Concepto | Fórmula | Fuente |
|---|---|---|
| Normal | $X\sim N(\mu,\sigma^{2})$; $E(x)=\mu$, $V(x)=\sigma^{2}$; $P(x_1\le X\le x_2)=\int_{x_1}^{x_2}f(x)\,dx$ | U5-6 p.15 |
| **Variable estandarizada** | $z=\dfrac{x-\mu}{\sigma}$ ($\mu=0$, $\sigma=1$) | p.16 |
| **Tabla Nº 1** | $A(z)=P(0\le Z\le z)$; $A(-z)=A(z)$; mitad = 0,50 | p.16, 22 |
| Casos de la tabla | ver recuadro | p.16-18; guía p.32 |
| **Búsqueda inversa** | hallar $z$ con el área y luego $x=\mu+z\,\sigma$ | p.19-20 |
| Valores críticos | $\pm1{,}65\to0{,}90$ · $\pm1{,}96\to0{,}95$ · $\pm2{,}58\to0{,}99$ | p.19 |
| Cantidad esperada | $E=N\cdot p$ | U5-6 p.4 (binomial) |

**Casos de manejo de tabla** (guía p.32 = presentación p.16-19), con $a,b>0$ leídos de la tabla:

| Se pide | Área |
|---|---|
| $P(0\le Z\le a)$ | $A(a)$ |
| $P(-a\le Z\le b)$ (signos opuestos) | $A(a)+A(b)$ |
| $P(a\le Z\le b)$ (mismo signo) | $A(b)-A(a)$ (con $\lvert z\rvert$) |
| $P(Z\ge a)$ ó $P(Z\le-a)$ | $0{,}50-A(a)$ |
| $P(Z\le a)$ ó $P(Z\ge-a)$ | $0{,}50+A(a)$ |

Notas de apoyo: [[Distribución normal]] · [[Variable estandarizada z]] · [[Manejo de la tabla normal (casos)]] · [[Tabla normal estándar de la cátedra]] · [[Cómo elegir la distribución]].

> [!warning] ⚠️ Tres celdas de la Tabla Nº 1 impresa difieren de la normal exacta
> $A(1{,}01)=0{,}3428$ (exacto 0,3438), $A(1{,}26)=0{,}3952$ (0,3962) y $A(3{,}39)=0{,}4995$ (0,4997). Ninguna se usa en este TP.

---

## Ejercicio 1 — Practicamos la búsqueda en tabla

**Datos:** $X$ normal con $\mu=20$ y $\sigma^{2}=64\Rightarrow\sigma=8$.

> [!warning] ⚠️ Error de redacción en la guía
> El enunciado dice "normal **estándar** con media 20 y $\sigma^2=64$": una normal estándar tiene $\mu=0$ y $\sigma=1$. Se interpreta como $X\sim N(20;\,64)$, que es lo que dan los datos (y por eso hay que estandarizar).

| Ítem | Límites en $z=\dfrac{x-20}{8}$ | Cuenta con la tabla | $P$ |
|---|---|---|:--:|
| a) $12\le x\le28$ | $z=-1{,}00$ y $+1{,}00$ | $2\,A(1{,}00)=2\cdot0{,}3413$ | **0,6826** |
| b) $8\le x\le12$ | $z=-1{,}50$ y $-1{,}00$ (mismo signo: restar) | $A(1{,}50)-A(1{,}00)=0{,}4332-0{,}3413$ | **0,0919** |
| c) $x\ge8{,}40$ | $z=-1{,}45$ | $0{,}50+A(1{,}45)=0{,}50+0{,}4265$ | **0,9265** |
| d) $x\ge30$ | $z=+1{,}25$ | $0{,}50-A(1{,}25)=0{,}50-0{,}3944$ | **0,1056** |

> [!success] Respuesta
> a) **0,6826** · b) **0,0919** · c) **0,9265** · d) **0,1056**.

---

## Ejercicio 2 — ¿Está saturado el servicio de aplicaciones? (retoma TP2, problema 1)

**Datos (TP2 p.6):** solicitudes procesadas en 12 períodos: 40, 32, 37, 30, 24, 40, 38, 35, 40, 28, 32, 37. Especificación **15 ± 5** ⟹ intervalo $[10;\,20]$. Se pide $P(\text{fuera de especificación})$.

> [!warning] ⚠️ Inconsistencia de unidades y de desvío
> - El TP2 habla de solicitudes/**segundo** y el TP6, de solicitudes/**minuto**. No cambia el cálculo (solo la unidad).
> - La consigna dice "con los resultados de las medidas obtenidas de la muestra dada" pero **no dice** si usar $S$ (divisor $n$, descriptiva de la cátedra, [[Medidas de dispersión]]) o $\hat\sigma$ (corregida, [[Varianza corregida]]). Se usa **$S$** (como el TP2) y se anota la alternativa. Además, se **supone** variable normal (la guía lo pide implícitamente).

**Medidas de la muestra** ($n=12$, $\sum x=413$, $\sum x^{2}=14\,515$):

$$\bar x=\frac{413}{12}=34{,}42\qquad S^{2}=\frac{14\,515}{12}-34{,}42^{2}=25{,}08\qquad S=5{,}01$$

**Resolución.** $P(\text{fuera})=P(X<10)+P(X>20)$ con $X\sim N(34{,}42;\,5{,}01^{2})$:

- $z_1=\dfrac{10-34{,}42}{5{,}01}=-4{,}87$ ⟹ fuera de la tabla (llega a 3,99): $A=0{,}5000$ ⟹ $P(X<10)=0{,}50-0{,}5000\approx0{,}0000$.
- $z_2=\dfrac{20-34{,}42}{5{,}01}=-2{,}88$ ⟹ $P(X>20)=P(Z\ge-2{,}88)=0{,}50+A(2{,}88)=0{,}50+0{,}4980=0{,}9980$.

$$P(\text{fuera})=0{,}0000+0{,}9980=0{,}9980$$

(Con $\hat\sigma=5{,}23$: $z_2=-2{,}76$ ⟹ $0{,}50+0{,}4971=0{,}9971$.)

> [!success] Respuesta
> $P(\text{fuera de especificación})\approx\mathbf{0{,}9980}$ (≈ **99,8 %**). El servidor trabaja **muy por encima** del límite superior (20): la media muestral (34,4) está casi 3 desvíos por encima. **Sí hay saturación**: es muy poco confiable respecto de la especificación. (Coherente con el TP2: **los 12 valores** medidos superan 20.)

---

## Ejercicio 3 — ¡No te pases del tiempo de respuesta! (retoma TP2, problema 2)

**Datos (TP2 p.6):** 10 tiempos en segundos: 2,9 · 3,1 · 2,5 · 2,3 · 3,6 · 2,4 · 3,7 · 2,2 · 3,0 · 2,3. Se pide el **porcentaje de tiempos mayores a 3 s** (media de la especificación $3\pm0{,}5$), con población normal.

**Medidas** ($n=10$, $\sum x=28{,}0$, $\sum x^{2}=81{,}1$): $\bar x=2{,}80$ s; $S^{2}=\dfrac{81{,}1}{10}-2{,}8^{2}=0{,}27$; $S=0{,}52$ s.

**Resolución.**

$$z=\frac{3-2{,}80}{0{,}52}=0{,}38\;\Rightarrow\;P(X>3)=0{,}50-A(0{,}38)=0{,}50-0{,}1480=0{,}3520$$

> [!warning] ⚠️ Mismo punto que el ejercicio 2
> Con el desvío corregido $\hat\sigma=0{,}5477$: $z=0{,}37$ ⟹ $0{,}50-0{,}1443=0{,}3557$. Se usa $S$ por coherencia con el TP2; confirmar con la cátedra. (Valor exacto con $S$: 0,3502.)

> [!success] Respuesta
> **≈ 35,2 %** de las transacciones demoran más de 3 s.
> **Conclusión:** aunque la media muestral (2,80 s) está por debajo del valor central de la especificación, **más de un tercio** de las transacciones supera los 3 s; con la variabilidad observada ($S=0{,}52$ s, similar a la tolerancia $\pm0{,}5$) el proceso **no es holgado** y conviene reducir la dispersión.

---

## Ejercicio 4 — ¡Conexiones inestables, datos erróneos! (retoma TP2, problema 4)

**Datos (TP2 p.7), % de paquetes perdidos:**
- Base **A**: 12 14 14 16 19 20 21 22 24 25 28
- Base **B**: 12 14 19 20 21 28 29 30 55 110 63

Especificación **20 ± 5 %** (límite superior 25 %). El enunciado pide trabajar con los valores de la **base B**.

**Medidas de B** ($n=11$, $\sum x=401$, $\sum x^{2}=23\,161$): $\bar x=36{,}45$; $S^{2}=\dfrac{23\,161}{11}-36{,}45^{2}=776{,}61$; $S=27{,}87$.

**a) $P(X>25)$:**

$$z=\frac{25-36{,}45}{27{,}87}=-0{,}41\;\Rightarrow\;P(X>25)=0{,}50+A(0{,}41)=0{,}50+0{,}1591=0{,}6591$$

**b) Valor que deja al 99 % de las medidas dentro de la especificación.** Se interpreta como "valor $x_0$ tal que $P(X\le x_0)=0{,}99$" (percentil 99, búsqueda inversa):
- Área de 0 a $z$: $0{,}99-0{,}50=0{,}49$ ⟹ en la tabla: $A(2{,}32)=0{,}4898$ y $A(2{,}33)=0{,}4901$; el más cercano a 0,4900 es $z=2{,}33$.
- $x_0=\mu+z\,\sigma=36{,}45+2{,}33\cdot27{,}87=101{,}4\ \%$.

> [!warning] ⚠️ La consigna 4b no está definida y los datos de B son inconsistentes
> - **No dice** de qué base calcular ni qué se corrige: encabeza "con los valores de la base B", pero habla de "corregir la base de datos A". Con la base **A** ($\bar x=19{,}55$, $S=4{,}87$): $P(X>25)$ da $z=1{,}12\Rightarrow0{,}1314$ y $x_0=19{,}55+2{,}33\cdot4{,}87=30{,}9\ \%$. Se deja **planteado para el docente** cuál es la lectura buscada (percentil 99 de B o de A, o fijar $\sigma$ para que el 99 % caiga en $20\pm5$).
> - Un **porcentaje de paquetes perdidos no puede pasar de 100 %**: el dato **110** de B es imposible (¿error de tipeo?) y un valor $x_0=101{,}4\ \%$ no tiene sentido físico: la normal **no es un buen modelo** para B (muy asimétrica, con atípicos 55, 63 y 110; ver el diagrama de cajas del TP2).

> [!success] Respuesta
> a) **0,6591** (≈ 65,9 % de las medidas de B superan el 25 %). b) ⚠️ $x_0\approx101{,}4\ \%$ con los parámetros de B (**30,9 %** con los de A): valor no interpretable; confirmar la consigna.

---

## Ejercicio 5 — Control de vibraciones críticas (rodamientos del eje principal)

**Datos:** $X$ (mm/s) ~ $N(\mu=11{,}6;\ \sigma=3{,}3)$. Alarma si $X>13{,}0$.

$$z=\frac{13{,}0-11{,}6}{3{,}3}=0{,}42\;\Rightarrow\;P(X>13)=0{,}50-A(0{,}42)=0{,}50-0{,}1628=0{,}3372$$

> [!success] Respuesta
> $P(X>13{,}0)=\mathbf{0{,}3372}$ (≈ 33,7 % de los meses se activa la alarma). Valor exacto: 0,3357.

## Ejercicio 6 — Control de vibraciones críticas (rack del centro de datos)

Es el **mismo problema** que el 5 con otro contexto (mismos datos: $\mu=11{,}6$, $\sigma=3{,}3$, umbral 13,0 mm/s; en la guía los dos llevan el mismo título).

> [!success] Respuesta
> $P(X>13{,}0)=\mathbf{0{,}3372}$ (ver ejercicio 5): en ≈ 33,7 % de los meses se activaría la alarma y habría que reubicar servidores o aislar el rack.

---

## Ejercicio 7 — Prueba de tiempo de mantenimiento del sistema

**Datos:** tiempo (h) ~ $N(\mu=4{,}2;\ \sigma=0{,}7)$.

| Ítem | $z=\dfrac{x-4{,}2}{0{,}7}$ | Cuenta | $P$ |
|---|---|---|:--:|
| a) entre 3,5 y 4,5 | $-1{,}00$ y $+0{,}43$ | $A(1{,}00)+A(0{,}43)=0{,}3413+0{,}1664$ | **0,5077** |
| b) al menos 5,0 | $+1{,}14$ | $0{,}50-A(1{,}14)=0{,}50-0{,}3729$ | **0,1271** |
| c) más de 4,8 | $+0{,}86$ | $0{,}50-A(0{,}86)=0{,}50-0{,}3051$ | **0,1949** |
| d) entre 3,0 y 4,0 | $-1{,}71$ y $-0{,}29$ (mismo signo: restar) | $A(1{,}71)-A(0{,}29)=0{,}4564-0{,}1141$ | **0,3423** |

> [!success] Respuesta
> a) **0,5077** · b) **0,1271** · c) **0,1949** · d) **0,3423**.

## Ejercicio 8 — Precisión en la dosificación (tinte)

**Datos:** cantidad por ciclo (kg) ~ $N(\mu=12{,}5;\ \sigma=1{,}5)$.

| Ítem | $z=\dfrac{x-12{,}5}{1{,}5}$ | Cuenta | $P$ |
|---|---|---|:--:|
| a) entre 10,0 y 13,0 | $-1{,}67$ y $+0{,}33$ | $A(1{,}67)+A(0{,}33)=0{,}4525+0{,}1293$ | **0,5818** |
| b) más de 14,5 | $+1{,}33$ | $0{,}50-A(1{,}33)=0{,}50-0{,}4082$ | **0,0918** |
| c) menos de 9,5 | $-2{,}00$ | $0{,}50-A(2{,}00)=0{,}50-0{,}4772$ | **0,0228** |

> [!success] Respuesta
> a) **0,5818** (≈ 58 % dentro del rango óptimo) · b) **0,0918** · c) **0,0228**.

## Ejercicio 9 — Ergonomía y seguridad en la curtiembre (alcance frontal)

**Datos:** alcance (pulgadas) ~ $N(\mu=27;\ \sigma=1{,}3)$. Se busca el alcance $h$ que **separa al 95 % inferior del 5 % superior**: $P(X\le h)=0{,}95$ (búsqueda inversa).

- Área de 0 a $z$: $0{,}95-0{,}50=0{,}45$ ⟹ está entre $z=1{,}64$ (0,4495) y $z=1{,}65$ (0,4505): promedio $z=1{,}645$ (p.19).
- Desestandarizar: $h=\mu+z\,\sigma=27+1{,}645\cdot1{,}3=29{,}14$ pulgadas.

> [!success] Respuesta
> $h\approx\mathbf{29{,}14}$ pulgadas (con $z=1{,}65$: 29,15). Los controles deben quedar a **≤ 29,1 pulgadas** para que el 95 % de las operarias llegue cómodamente.

> [!warning] ⚠️ Una consigna, dos lecturas
> El TP 2020 pedía "el 95 % **superior**" ($z=-1{,}645\Rightarrow24{,}86$ pulgadas). Esta guía dice "95 % **inferior**": se resuelve $P(X\le h)=0{,}95$. Ver [[Manejo de la tabla normal (casos)]].

## Ejercicio 10 — ¡El tiempo es oro! (carga de químicos al fulón)

**Datos:** tiempo (min) ~ $N(\mu=16{,}28;\ \sigma=0{,}12)$.

| Ítem | $z=\dfrac{x-16{,}28}{0{,}12}$ | Cuenta | $P$ |
|---|---|---|:--:|
| a) entre 16,00 y 16,50 | $-2{,}33$ y $+1{,}83$ | $A(2{,}33)+A(1{,}83)=0{,}4901+0{,}4664$ | **0,9565** |
| b) al menos 16,20 | $-0{,}67$ | $0{,}50+A(0{,}67)=0{,}50+0{,}2486$ | **0,7486** |
| c) como máximo 16,35 | $+0{,}58$ | $0{,}50+A(0{,}58)=0{,}50+0{,}2190$ | **0,7190** |

**d)** Valor $k$ tal que $P(X>k)=0{,}95$ (el 95 % queda **por encima**). El área entre $k$ y la media es $0{,}95-0{,}50=0{,}45$ ⟹ $\lvert z\rvert=1{,}645$ y, al quedar a la izquierda de la media, $z=-1{,}645$:

$$k=16{,}28-1{,}645\cdot0{,}12=16{,}08\ \text{min}$$

> [!success] Respuesta
> a) **0,9565** · b) **0,7486** · c) **0,7190** · d) **16,08 min** (alerta si el tiempo baja de ese valor).

---

# Problemas complementarios

## Ejercicio 11 — ¿Es resistente? (fibras del cuero)

**Datos:** resistencia (kg) ~ $N(\mu=40;\ \sigma=2{,}5)$.

- **a)** $P(X>45)$: $z=\dfrac{45-40}{2{,}5}=2{,}00\Rightarrow0{,}50-0{,}4772=0{,}0228$ ⟹ **2,28 %**.
- **b)** Valor superado por el 90 % de las fibras: $P(X>k)=0{,}90$. Área de 0 a $\lvert z\rvert$: $0{,}90-0{,}50=0{,}40\Rightarrow\lvert z\rvert=1{,}28$ ($A(1{,}28)=0{,}3997$, el más cercano); $k$ está a la izquierda de la media: $z=-1{,}28$.

$$k=40-1{,}28\cdot2{,}5=36{,}8\ \text{kg}$$

> [!success] Respuesta
> a) **2,28 %** · b) **36,8 kg**.

## Ejercicio 12 — Tiempo de atención en una estación de servicio

**Datos:** tiempo (min) ~ $N(\mu=4{,}5;\ \sigma=1{,}1)$.

| Ítem | $z=\dfrac{x-4{,}5}{1{,}1}$ | Cuenta | $P$ |
|---|---|---|:--:|
| a) más de 6 | $+1{,}36$ | $0{,}50-A(1{,}36)=0{,}50-0{,}4131$ | **0,0869** |
| b) menos de 5 | $+0{,}45$ | $0{,}50+A(0{,}45)=0{,}50+0{,}1736$ | **0,6736** |
| c) entre 3,5 y 5,6 | $-0{,}91$ y $+1{,}00$ | $A(0{,}91)+A(1{,}00)=0{,}3186+0{,}3413$ | **0,6599** |

**d)** $P(X>k)=0{,}05$: área de 0 a $z$ $=0{,}50-0{,}05=0{,}45\Rightarrow z=+1{,}645$ ⟹ $k=4{,}5+1{,}645\cdot1{,}1=6{,}31$ min.

> [!success] Respuesta
> a) **0,0869** · b) **0,6736** · c) **0,6599** · d) **6,31 min**.

## Ejercicio 13 — Examen parcial de Probabilidad y Estadística

**Datos:** tiempo (min) ~ $N(\mu=80;\ \sigma=10)$.

- **a)** Una hora o menos: $z=\dfrac{60-80}{10}=-2{,}00\Rightarrow0{,}50-0{,}4772=0{,}0228$.
- **b)** Entre 60 y 75: $z=-2{,}00$ y $-0{,}50$ (mismo signo) $\Rightarrow A(2{,}00)-A(0{,}50)=0{,}4772-0{,}1915=0{,}2857$.
- **c)** Tiempo de examen **90 min**; no terminan los que tardan más de 90: $z=\dfrac{90-80}{10}=1{,}00\Rightarrow P(X>90)=0{,}50-0{,}3413=0{,}1587$. Con 60 alumnos, la cantidad esperada es $E=N\cdot p=60\cdot0{,}1587=9{,}52\approx10$ alumnos.

> [!success] Respuesta
> a) **0,0228** · b) **0,2857** · c) **≈ 9,5 ⟹ unos 10 alumnos** no alcanzarían a terminar.

---

# Problema integrador (Unidades 3, 4, 5, 6 y 7)

*(Guía págs. 36-37. Martín, ingeniero en sistemas de información en una empresa de seguridad informática.)*

## Integrador A — Prueba de software de seguridad

**Datos:** 10 computadoras con el software antivirus; **8** no se infectaron. **Sin** el software, $P(\text{no infectarse})=0{,}5$. Sea $X$ = nº de computadoras **sin infección** (de 10).

**Ítem 1 — modelo:** 10 equipos independientes, resultado dicotómico (se infecta / no) y $p$ constante ⟹ **binomial**, $n=10$, y "si el software es **ineficiente**" ⟹ $p=0{,}5$, $q=0{,}5$ (todos los términos valen $\binom{10}{x}/1024$). Ver [[Distribución binomial]].

- **a)** $P(X\ge8)=P(8)+P(9)+P(10)=\dfrac{45+10+1}{1024}=\dfrac{56}{1024}=0{,}0547$
- **b)** $P(X\ge2)=1-\left[P(0)+P(1)\right]=1-\dfrac{1+10}{1024}=1-0{,}0107=0{,}9893$

**Ítem 2 — tabla de la variable aleatoria** (con los mismos $n=10$, $p=0{,}5$; $f(x)=\binom{10}{x}/1024$ y $F(x)=P(X\le x)$ acumulando, [[Distribución de probabilidad discreta]], [[Función de distribución acumulada]]):

| $X$ | $f(x)$ | $F(x)$ |
|:--:|:--:|:--:|
| 0 | **0,0010** | **0,0010** |
| 1 | **0,0098** | **0,0107** |
| 2 | 0,0439 | **0,0547** |
| 3 | 0,1172 | **0,1719** |
| 4 | 0,2051 | **0,3770** |
| 5 | 0,2461 | **0,6230** |
| 6 | 0,2051 | **0,8281** |
| 7 | 0,1172 | **0,9453** |
| 8 | **0,0439** | **0,9893** |
| 9 | **0,0098** | **0,9990** |
| 10 | **0,0010** | **1,0000** |

(en negrita lo que se completa; los valores dados 0,0439 · 0,1172 · 0,2051 · 0,2461 · 0,2051 · 0,1172 coinciden con $\binom{10}{x}/1024$. Como $p=0{,}5$, $f(x)$ es **simétrica**: $f(x)=f(10-x)$. Las $F(x)$ se calcularon con las probabilidades exactas; acumulando los $f(x)$ ya redondeados puede aparecer 0,0001 de diferencia.)

- **a) Qué es cada columna:**
  - **$X$:** la **variable aleatoria**: cantidad de computadoras (de las 10) que **no se infectan** (valores $0,1,\dots,10$).
  - **$f(x)$:** la **función de probabilidad** $P(X=x)$: probabilidad de que **exactamente** $x$ computadoras no se infecten (suma 1: condición de cierre, U4).
  - **$F(x)$:** la **función de distribución acumulada** $P(X\le x)$: probabilidad de que **como máximo** $x$ no se infecten.
- **Chequeo con el ítem 1:** $P(X\ge8)=1-F(7)=1-0{,}9453=0{,}0547$ ✔️; $P(X\ge2)=1-F(1)=1-0{,}0107=0{,}9893$ ✔️.
- **b) Modelo:** **distribución binomial** ($n=10$, $p=0{,}5$).
- **c) Condiciones** ([[Distribución binomial]], U5-6 p.3): (1) resultado **dicotómico** (éxito/fracaso); (2) ensayos **independientes** (equivale a muestreo con reposición); (3) $p$ **constante** en todos los ensayos; además $n$ fijo.

> [!success] Respuesta
> **1a)** $\mathbf{0{,}0547}$ · **1b)** $\mathbf{0{,}9893}$ · **2)** tabla completa arriba; $X$ = computadoras sin infección, $f(x)=P(X=x)$, $F(x)=P(X\le x)$; **modelo binomial** ($n=10$, $p=0{,}5$) con ensayos dicotómicos, independientes y $p$ constante.

## Integrador B — Llamada inesperada

**Datos:** 1000 llamadas de larga distancia; duración con $\mu=240$ s y $\sigma=40$ s.

> [!warning] ⚠️ Falta el modelo de la variable
> El enunciado **no dice** que la duración sea normal. Se **supone distribución normal** (es la única continua de la unidad y el ítem c pide la tabla/cuartiles); conviene confirmarlo con la cátedra.

- **a) $P(X<180)$:** $z=\dfrac{180-240}{40}=-1{,}50\Rightarrow P=0{,}50-A(1{,}50)=0{,}50-0{,}4332=0{,}0668$ ⟹ **6,68 %** (≈ 67 llamadas de las 1000, con $E=N\cdot p=1000\cdot0{,}0668$).
- **b) $P(180\le X\le300)$:** $z=-1{,}50$ y $\dfrac{300-240}{40}=+1{,}50\Rightarrow2\,A(1{,}50)=2\cdot0{,}4332=0{,}8664$.
- **c)** El primer cuartil $Q_1$ deja **el 25 % de las llamadas por debajo** ([[Cuartiles, deciles y percentiles]]): el área a su izquierda es **0,25**. Se lo puede ubicar: área de 0 a $z$ $=0{,}50-0{,}25=0{,}25$ ⟹ $A(0{,}67)=0{,}2486$ y $A(0{,}68)=0{,}2518$ ⟹ $\lvert z\rvert=0{,}675$ y, a la izquierda de la media, $z=-0{,}675$:

$$Q_1=240-0{,}675\cdot40=213\ \text{s}$$

Como $180<213$, el área de las llamadas menores de 180 s (**0,0668**) es **menor** que el área hasta $Q_1$ (**0,25**).

> [!success] Respuesta
> a) **6,68 %** · b) **0,8664** · c) **Menor**: 0,0668 contra 0,25 ($Q_1\approx213$ s).

## Integrador C — Emprendimiento propio (inspección de la ART)

**Datos:** 20 empleados; **6** no usan calzado de seguridad; los inspectores seleccionan **5** (sin repetir).
Los datos de las acciones (Martín 70 %, hermanos 15 % cada uno) **no intervienen**: son información de relleno.

**Modelo:** muestreo **sin reposición** de un lote finito, con $n/N=5/20=0{,}25>0{,}05$ ⟹ **hipergeométrica** con $N=20$, $X=6$ (sin calzado), $n=5$. $\binom{20}{5}=15\,504$. Ver [[Distribución hipergeométrica]].

- **a)** Tres no usan calzado ($x=3$):

$$P(x=3)=\frac{\binom{6}{3}\binom{14}{2}}{\binom{20}{5}}=\frac{20\cdot91}{15\,504}=0{,}1174$$

- **b)** Todos usan calzado = **ninguno** sin calzado ($x=0$):

$$P(x=0)=\frac{\binom{6}{0}\binom{14}{5}}{\binom{20}{5}}=\frac{2002}{15\,504}=0{,}1291$$

- **c)** (en la guía figura como segundo "a") Esperanza: $E(x)=n\dfrac{X}{N}=5\cdot\dfrac{6}{20}=1{,}5$ empleados sin calzado en la muestra. (Varianza: $V(x)=npq\dfrac{N-n}{N-1}=5\cdot0{,}3\cdot0{,}7\cdot\dfrac{15}{19}=0{,}83$.)
- **d)** (en la guía, segundo "b") **Diferencia con la distribución del problema A (binomial):**
  - Acá el muestreo es **sin reposición** y los sucesos son **condicionales** (dependientes): la probabilidad de "sin calzado" **cambia en cada extracción** ($\frac{6}{20}$, luego $\frac{5}{19}$ o $\frac{6}{19}$, …). En la binomial hay **independencia** (con reposición) y $p$ **constante**.
  - La **población es finita y chica** ($N=20$) y la muestra es grande respecto de ella ($n/N=0{,}25$): aparece el **factor de corrección** $\frac{N-n}{N-1}$ en la varianza (no se puede aproximar con la binomial, que exige $n/N<0{,}05$).
  - Se mantiene lo común: resultado **dicotómico** (con / sin calzado).

> [!success] Respuesta
> a) **0,1174** · b) **0,1291** · c) $E(x)=\mathbf{1{,}5}$ empleados · d) Hipergeométrica: **sin reposición** (sucesos condicionales, $p$ variable, población finita) frente a la binomial con ensayos independientes y $p$ constante.

## Integrador D — Control de pendrives

**Datos:** $f(x)=\dfrac12$ para $15\le x\le17$ y $f(x)=0$ en el resto (largo en mm).

**Requisitos de una función de densidad** (U4, [[Distribución de probabilidad continua]]): (1) $f(x)\ge0$ para todo $x$; (2) **condición de cierre**: el área total bajo la curva es 1, $\int_{-\infty}^{+\infty}f(x)\,dx=1$.

- **(1)** $f(x)=\frac12>0$ en $[15;17]$ y $0$ afuera ⟹ **no negativa** ✔️.
- **(2) Analítica:** como $f=0$ fuera de $[15;17]$,

$$\int_{15}^{17}\frac12\,dx=\frac{x}{2}\Big|_{15}^{17}=\frac{17}{2}-\frac{15}{2}=1\;✔️$$

- **(2) Gráfica:** es un **rectángulo** de base $17-15=2$ y altura $\tfrac12$: área $=2\cdot\tfrac12=1$ ✔️.

> [!success] Respuesta
> $f(x)$ es una **función de densidad**: es $\ge0$ y el área total vale 1. (Y, como en toda continua, $P(x=x_0)=0$; las probabilidades son áreas, p. ej. $P(15\le x\le16)=\tfrac12$.)

> [!info] Sobre el alcance "U3 y U7" del integrador
> En las págs. 36-37 **no hay ningún ítem de muestras** (distribución de la media muestral, TCL, factor de corrección de [[Unidad 7 - Teoría de las muestras/index|U7]]): todas las preguntas son sobre **una** observación o sobre **una** muestra de conteos. Tampoco hay un ítem de probabilidad pura (U3), salvo el trasfondo (suma de sucesos excluyentes en las acumuladas; sucesos condicionales en la hipergeométrica). No se inventaron ítems de U7: **consultar al docente** si faltan consignas (p. ej. una pregunta sobre $\bar x$ de las 1000 llamadas).

---

## ✅ Tabla de respuestas

| Ej. | Modelo | Resultado |
|:--:|---|---|
| 1 | $N(20;\,64)$ | 0,6826 · 0,0919 · 0,9265 · 0,1056 |
| 2 | $N(34{,}42;\,5{,}01^2)$ ⚠️ | $P(\text{fuera de }[10;20])\approx0{,}9980$ |
| 3 | $N(2{,}80;\,0{,}52^2)$ ⚠️ | $P(X>3)=0{,}3520$ (≈ 35,2 %) |
| 4 | $N(36{,}45;\,27{,}87^2)$ ⚠️ | a) 0,6591 · b) ⚠️ 101,4 % (no interpretable; A: 30,9 %) |
| 5 y 6 | $N(11{,}6;\,3{,}3^2)$ | 0,3372 |
| 7 | $N(4{,}2;\,0{,}7^2)$ | 0,5077 · 0,1271 · 0,1949 · 0,3423 |
| 8 | $N(12{,}5;\,1{,}5^2)$ | 0,5818 · 0,0918 · 0,0228 |
| 9 | $N(27;\,1{,}3^2)$, inversa | $h=29{,}14$ pulgadas |
| 10 | $N(16{,}28;\,0{,}12^2)$ | 0,9565 · 0,7486 · 0,7190 · $k=16{,}08$ min |
| 11 | $N(40;\,2{,}5^2)$ | 2,28 % · 36,8 kg |
| 12 | $N(4{,}5;\,1{,}1^2)$ | 0,0869 · 0,6736 · 0,6599 · 6,31 min |
| 13 | $N(80;\,10^2)$ | 0,0228 · 0,2857 · ≈ 10 alumnos |
| Int. A | Binomial $n=10$, $p=0{,}5$ | 0,0547 · 0,9893 · tabla $f(x)$, $F(x)$ |
| Int. B | $N(240;\,40^2)$ ⚠️ (supuesto) | 6,68 % · 0,8664 · menor ($Q_1\approx213$ s) |
| Int. C | Hipergeométrica $N=20$, $X=6$, $n=5$ | 0,1174 · 0,1291 · $E=1{,}5$ |
| Int. D | Densidad uniforme en $[15;17]$ | $f\ge0$ y área = 1 ✔️ |

## 🔗 Relacionado

[[Unidad 5 y 6 - Distribuciones de probabilidad/index|Unidades 5 y 6]] · [[PYE U5-6 - Distribuciones de probabilidad (Súper Resumen)]] · [[Preguntas PYE U5-6]] · [[Problema integrador de distribuciones]] · [[Formulario PYE]] · [[Guías de ejercicios PYE]] · [[Modelos de examen PYE]] · anterior: [[TP5 - Distribuciones discretas (Guía 2025)]]
