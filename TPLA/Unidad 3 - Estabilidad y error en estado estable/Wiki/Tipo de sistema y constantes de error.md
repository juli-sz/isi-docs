---
tags: [tpla-u3, error, tipo-de-sistema]
aliases: [Tipo de sistema, Constantes de error, Kp Kv Ka]
---
# 🔢 Tipo de sistema y constantes de error

*(T3 f.22-34; Ogata §5-8, pp. 225-231, Tabla 5-1.)*

## Tipo de sistema (f.22-23)

Se escribe la **FT de lazo abierto** como

$$G(s)=\frac{K\,(T_as+1)(T_bs+1)\cdots}{s^{N}\,(T_1s+1)(T_2s+1)\cdots}$$

(con los factores restantes **no nulos** en $s=0$). El **tipo** es el exponente $N$ = **cantidad de integradores** (polos en el origen) de $G(s)$:

| Tipo | Ejemplo |
|:--:|---|
| **0** | **no hay** $s$ independiente en el denominador |
| **1** | un factor $s$ |
| **2** | $s$ **al cuadrado** |

## Constantes de error estático

| Constante | Definición | Entrada asociada |
|---|---|---|
| **$K_p$** (posición) | $\displaystyle\lim_{s\to0}G(s)$ | **escalón** $R=\dfrac{A}{s}$ |
| **$K_v$** (velocidad) | $\displaystyle\lim_{s\to0}s\,G(s)$ | **rampa** $R=\dfrac{A}{s^2}$ |
| **$K_a$** (aceleración) | $\displaystyle\lim_{s\to0}s^2G(s)$ | **parábola** $R=\dfrac{A}{s^3}$ |

## Tabla de errores en estado estable (f.34)

Con realimentación unitaria y entrada de amplitud $A$:

| Tipo | Escalón | Rampa | Parábola |
|:--:|:--:|:--:|:--:|
| **0** | $\dfrac{A}{1+K_p}$ | $\infty$ | $\infty$ |
| **1** | $0$ | $\dfrac{A}{K_v}$ | $\infty$ |
| **2** | $0$ | $0$ | $\dfrac{A}{K_a}$ |
| **3** | $0$ | $0$ | $0$ |

> [!tip] Cómo leer la tabla
> **Cada integrador** que se agrega al lazo abierto **sube un tipo**: el error se hace **cero** para una entrada más y **finito** para la siguiente. Sobre la **diagonal** el error es **finito**; **debajo** es **cero**; **encima**, **infinito**.
> Subir el tipo mejora la **precisión** pero **empeora la estabilidad** (cada integrador agrega $-90^\circ$ de fase): el **compromiso** de siempre ([[Parámetros de diseño de un sistema de control]]).

> [!example] Ejercicio tipo
> $G(s)=\dfrac{10(s+2)}{s(s+5)}$ con realimentación unitaria → **tipo 1**; $K_v=\lim sG=\dfrac{10\cdot2}{5}=4$. Para rampa unitaria: $e_{ss}=\dfrac14$; para escalón: $0$; para parábola: $\infty$.

## 🔗 Relacionado
[[Error en estado estable]] · [[Error por perturbaciones]] · [[Acciones de control P, I y PID]]
