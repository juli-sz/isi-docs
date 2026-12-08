---
tags: [tpla-u1, diseno]
---
# 🎛️ Parámetros de diseño de un sistema de control

*(T1 f.61-71.)*

## 1. Tiempos del sistema (f.62-63)

Al aplicar la entrada la salida pasa por dos regímenes: **transitorio** (la salida está **fuera de la banda de valores aceptables**) y **estable** (dentro de la banda). $T_s$ = instante en que entra a la banda y ya no sale. Detalle: [[Respuesta transitoria y estable]].

## 2. Estabilidad absoluta (f.64-66)

- Todo sistema de control **debe ser estable**: la salida permanece **acotada**; puede oscilar, pero los picos **convergen** o quedan en una banda.
- **Inestable:** la salida **diverge** → no sirve para controlar. Ver [[Estabilidad de sistemas lineales]].

## 3. Estabilidad relativa (f.67)

Da la **"cantidad" de estabilidad**; se cuantifica con dos números, los **márgenes de estabilidad** ([[Márgenes de ganancia y de fase|margen de ganancia y de fase]]). En la práctica: oscilaciones **aceptables (amortiguadas)**.

## 4. Velocidad de respuesta y precisión (f.68)

El sistema debe reaccionar **lo más rápido posible** y reducir el error a **cero o a un valor pequeño aceptable** ([[Error en estado estable]]).

## 5. El problema de diseño (f.69)

> [!warning] Solución de compromiso
> En sistemas físicos **es imposible** tener a la vez (a) **buena estabilidad relativa y precisión en estado estacionario**, y (b) **buena estabilidad relativa y mucha velocidad de respuesta**. Hay que **negociar**.

## 6. Teoría clásica vs moderna del diseño (f.19-24, 70-71)

| | **Clásica** (≈ 1900-1960) | **Moderna** (1960 en adelante) |
|---|---|---|
| Sistemas | **SISO**: una entrada, una salida | **MIMO**: múltiples entradas y salidas (surgen con los controladores programables) |
| Herramientas | **Dominio de la frecuencia**: transformada de Laplace, función de transferencia, diagramas de bloques y de flujo de señales, **lugar de las raíces**, **respuesta en frecuencia**, estabilidad relativa | **Espacio de estados**: estado, variables de estado, vector de estado, matriz de transferencia |
| Idea | Relación entrada-salida | Las variables de estado evolucionan dentro de un **volumen de control** permitido |

*Ejemplo moderno (f.21-24):* motor con tres variables — velocidad $\omega$, torque $T$, temperatura $t$; el punto $(\omega, T, t)$ se mueve en el espacio de estados y el control lo **obliga a permanecer dentro de una región permitida**.

## 7. Dominio del tiempo vs de la frecuencia (f.72-78)

- **"Resolver" un sistema** = hallar la relación matemática entre su entrada y su salida (en el dominio de la frecuencia, o sea, su [[Modelos matemáticos y función de transferencia|función de transferencia]]).
- En el **dominio del tiempo** todo sistema físico se describe con **ecuaciones diferenciales** (ej. circuito RC); para relacionar dos señales habría que **resolver** la ecuación.
- La [[Transformada de Laplace]] las convierte en **polinomios en $s$** (derivar/integrar → multiplicar/dividir por $s$), mucho más fáciles de operar.

## 🔗 Relacionado
[[Modelo clásico del lazo de control]] · [[TPLA U1 - Introducción a los sistemas de control (Súper Resumen)|Súper Resumen U1]]
