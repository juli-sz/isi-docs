---
title: Guías de ejercicios de TPLA
description: Mapa de cada ítem de las Guías 1 a 4 con la nota que lo responde y su estado.
tags: [tpla, guias, examen]
---

# 📝 Guías de ejercicios de TPLA

Leyenda: ✔️ **resuelto o respondido en los apuntes** · 🔧 **se explica el método** (el ejercicio no está resuelto numéricamente) · 🖼️ **depende de una figura** de la guía que no se pudo leer · ⚠️ **a confirmar con la cátedra**.

## Guía 1 — Definiciones, Laplace y función de transferencia

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| §1.1 | Definiciones de control (variable controlada, planta, perturbación, servosistemas…) | [[Definiciones fundamentales de control]] · [[Tipos de sistemas de control]] | ✔️ |
| §1.1 | Transformada de Laplace · función de transferencia · lazo abierto/cerrado | [[Transformada de Laplace]] · [[Modelos matemáticos y función de transferencia]] · [[Clasificación de los sistemas de control]] | ✔️ |
| §1.2 | Dos tipos de lazo abierto y dos de cerrado | [[Clasificación de los sistemas de control]] | ✔️ |
| §1.3 | Ventajas y desventajas de la retroalimentación | [[Lazo abierto vs lazo cerrado]] | ✔️ |
| §1.3 | Laplace en control · inversa · fracciones parciales · ecuaciones diferenciales | [[Transformada de Laplace]] · [[Antitransformada y fórmula de Heaviside]] | ✔️ |
| §1.3 | Pasos para determinar la función de transferencia | [[Modelos matemáticos y función de transferencia]] | ✔️ |
| §2.1 | El sargento y el cañonazo | [[Preguntas TPLA U1]] | ✔️ ⚠️ (dos lecturas) |
| §2.2 | Ecología de una ciudad (signos de los circuitos) | [[Preguntas TPLA U1]] | ✔️ ⚠️ |
| §3 ej. 1, 4, 5, 6 | Circuitos eléctricos: FT y diagrama de bloques | [[Modelado de circuitos eléctricos (RC y RLC)]] | 🔧 |
| §3 ej. 2, 3 | Sistemas mecánicos (p. ej. $\frac{Y}{U}=\frac{1}{ms^2+bs+k}$) | [[Modelado de circuitos eléctricos (RC y RLC)]] | ✔️ (ej. 2) · 🔧 |

## Guía 2 — Diagramas de bloques y flujo de señales

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| §1.1-1.2 | Definiciones y preguntas de bloques y flujo de señales | [[Álgebra de diagramas de bloques]] · [[Diagrama de flujo de señales]] | ✔️ |
| §1.2 | Superposición · perturbaciones | [[Sistemas con entradas múltiples]] | ✔️ |
| §1.3 | 10 reglas del álgebra · propiedades del flujo de señales · Heaviside | [[Álgebra de diagramas de bloques]] · [[Diagrama de flujo de señales]] · [[Antitransformada y fórmula de Heaviside]] | ✔️ |
| §2.1 | Reducir 9 diagramas de bloques | [[Cómo simplificar un diagrama de bloques]] | 🔧 🖼️ |
| §2.2 | Ecuaciones → flujo de señales → Mason (4 diagramas) | [[Fórmula de Mason]] | 🔧 🖼️ |
| §3 · §4 · §5 · §6 | Construir diagramas, varios pares de nodos, equivalencias | [[Fórmula de Mason]] | 🔧 🖼️ |

## Guía 3 — Lugar de las raíces

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| §1.1 | Pasos para trazar el LGR con fórmulas | [[LGR - pasos de trazado]] | ✔️ |
| §1.2 a-i | Polos de lazo cerrado, ganancia, simetría, condiciones, singularidades, regla práctica, asíntotas | [[LGR - concepto y condiciones]] · [[LGR - pasos de trazado]] | ✔️ |
| §2.1 ej. 1 | $1+\frac{K}{s^3+5s^2+4s}=0$ | [[LGR - ejemplo resuelto de la cátedra#C. Verificaciones de la Guía 3 (§2.2, resolución manual)\|Ejemplos resueltos]] | ✔️ |
| §2.1 ej. 2-9 | Trazar el LGR de las ecuaciones dadas | [[LGR - pasos de trazado]] | 🔧 |
| §2.2 ej. 1 | Ceros: ninguno; polos $0,-3,-6$ (a-i) | [[LGR - ejemplo resuelto de la cátedra]] | ✔️ |
| §2.2 ej. 2-9 | Polos y ceros dados | [[LGR - pasos de trazado]] · [[LGR - ejemplo resuelto de la cátedra]] | 🔧 |
| §2.3 | 7 gráficos de LGR dados | [[LGR - pasos de trazado]] | 🔧 🖼️ |
| §3.1 · §3.2 | Resolución por software (10 ejercicios) | [[LGR con MATLAB y SciLab]] | 🔧 |

## Guía 4 — Respuesta en frecuencia

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| §1.1 | Criterio de Nyquist (sin y con polos sobre $j\omega$) | [[Criterio de estabilidad de Nyquist]] | ✔️ |
| §1.2 | Decibel · MG y MF · frecuencias de cruce | [[Diagrama de Bode]] · [[Márgenes de ganancia y de fase]] | ✔️ |
| §1.3 a-d | FT senoidal · representaciones · Bode · octava, década, ancho de banda | [[Respuesta en frecuencia y función de transferencia senoidal]] · [[Diagrama de Bode]] | ✔️ |
| §1.3 e-k | Ventaja de Nyquist · aplicación conforme · plano $GH$ · márgenes · polos a la derecha · $H\ne1$ | [[Criterio de estabilidad de Nyquist]] · [[Diagrama polar y de Nyquist]] | ✔️ |
| §1.4 | Dibujos a mano alzada (polar y Bode: estable, límite, inestable) | [[Preguntas TPLA U4]] · [[Márgenes de ganancia y de fase]] | 🔧 |
| §2.1 ej. 1, 3 | Bode dados (con la FT en el título) | [[Ejemplo resuelto de márgenes (cátedra)#C. Guía 4 §2.1: Bode con ecuación conocida (resolución analítica)\|Resueltos]] | ✔️ |
| §2.1 ej. 2, 4, 5 | Bode dados | [[Márgenes de ganancia y de fase]] | 🔧 🖼️ |
| §2.2 ej. 1, 2, 7, 10 | $\frac{K(s+a)}{s^2}$ con MF dado | [[Ejemplo resuelto de márgenes (cátedra)]] | ✔️ |
| §2.2 ej. 5, 6, 11, 12 | $\frac{K(s+a)}{s^6}$ con MF dado | [[Ejemplo resuelto de márgenes (cátedra)]] | 🔧 |
| §2.2 ej. 3, 4, 8, 9 | $\frac{K(s+a)}{s^4}$ con MF dado | [[Ejemplo resuelto de márgenes (cátedra)]] | ⚠️ |
| §2.3 | 3 diagramas polares | [[Márgenes de ganancia y de fase]] | 🔧 🖼️ |
| §3.1 · §3.2 | Resolución por software (12 ejercicios) | [[Bode y Nyquist con MATLAB y SciLab]] | 🔧 |

> [!note] Sobre las figuras
> Los gráficos de las guías no se pudieron leer al armar los apuntes: donde se marca 🖼️, el **método** está explicado en la nota enlazada, pero hay que **leer la figura** para resolver el ejercicio.
