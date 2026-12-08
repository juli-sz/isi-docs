---
tags: [tpla-u1, bloques, algebra]
aliases: [Diagrama de bloques, Reglas del álgebra de bloques]
---
# 🧱 Álgebra de diagramas de bloques

*(T1 f.79-114; tabla de la cátedra: [[U2-Reglas del Álgebra de Diagrama de Bloques.pdf|Reglas del Álgebra de Diagrama de Bloques]]; Ogata §2-3, pp. 17-29.)*

## Elementos de un diagrama de bloques (f.84-88)

| Elemento | Qué es |
|---|---|
| **Bloque** | Símbolo de la operación que el componente hace sobre su entrada; adentro va su **función de transferencia** $G(s)$ |
| **Punto suma / comparador** | Suma **algebraicamente** las señales. Signos $+/+$ → realimentación **positiva**; $+/-$ → **negativa** |
| **Punto de separación (derivación)** | Intersección de líneas: la señal se **reproduce igual** en ambas ramas |
| **Trayectoria directa** | Camino de la señal de la **entrada a la salida** |
| **Trayectoria de realimentación** | Lleva la salida controlada de vuelta al punto suma |
| **Trayectoria de prealimentación** | Elementos **en paralelo con la directa**, a la izquierda del punto suma |
| **Señal de entrada / referencia** | Señal externa que fija el comportamiento deseado de la planta |

**Ventajas** (Guía 2 §1.2): representa gráficamente la **función de cada componente** y el **flujo de señales**; permite **relacionar entrada y salida** y obtener la función global aplicando reglas. **No es único**: el mismo sistema admite distintos diagramas (depende de cómo se agrupen las variables y ecuaciones), aunque todos dan la misma función de transferencia.

## Combinaciones básicas

| Configuración | Función equivalente |
|---|---|
| **Serie** $G_1 \to G_2$ | $G_1 G_2$ (producto) |
| **Paralelo** (suma) | $G_1 + G_2$ (con $-$ si se resta) |
| **Lazo cerrado, realimentación negativa** | $\dfrac{G}{1+GH}$ |
| **Lazo cerrado, realimentación positiva** | $\dfrac{G}{1-GH}$ |
| **Realimentación unitaria** ($H=1$) | $\dfrac{G}{1+G}$ |
| **Varios en la directa** ($G_1 G_2 \dots G_n$) | $\dfrac{G_1G_2\cdots G_n}{1+G_1G_2\cdots G_n\,H}$ |

*Deducción del lazo:* $E = R - HC$, $C = GE$ ⟹ $C = G(R - HC)$ ⟹ $C(1+GH) = GR$ (T2 f.46-52).

## Las 13 reglas de la tabla de la cátedra

Notación: $A, B, C$ señales; $G, G_1, G_2$ bloques. Cada regla reemplaza el diagrama original por otro **equivalente**: **las señales de entrada y salida no cambian**.

| N.º | Operación | Original → Equivalente |
|:--:|---|---|
| 1 | **Reordenar sumadores** | $(A - B) + C = (A + C) - B$ |
| 2 | **Desdoblar / combinar sumadores** | Sumador de 3 entradas ($A - B + C$) = **dos sumadores de 2 entradas** en cascada |
| 3 | **Conmutar bloques en serie** | $G_1 G_2 = G_2 G_1$ |
| 4 | **Bloques en serie** | $G_1 \to G_2$ ⟹ un bloque $G_1G_2$ |
| 5 | **Bloques en paralelo** | $G_1$ y $G_2$ sumados ⟹ un bloque $G_1+G_2$ (si falta un bloque vale **1**) |
| 6 | **Mover un sumador de *después* a *antes* de un bloque** | $AG - B = (A - B/G)\,G$ → la otra rama lleva **$1/G$** |
| 7 | **Mover un sumador de *antes* a *después* de un bloque** | $(A - B)G = AG - BG$ → la otra rama lleva **$G$** |
| 8 | **Mover un punto de separación de *después* a *antes* de un bloque** | la rama derivada lleva **$G$** |
| 9 | **Mover un punto de separación de *antes* a *después* de un bloque** | la rama derivada lleva **$1/G$** |
| 10 | **Mover un punto de separación a través de un sumador** | $A - B$ derivado ⟹ se deriva $A$ y $B$ y se **rehace el sumador** |
| 11 | **Paralelo con derivación** | $AG_1 + AG_2$ equivale a factorizar con **$1/G_2$** en la rama |
| 12 | **Sacar un bloque de la realimentación** (pasar a realimentación unitaria) | $\dfrac{G_1}{1+G_1G_2}$ ⟹ $\dfrac{1}{G_2}$ **antes del comparador** y $G_1G_2$ en la directa con realimentación unitaria |
| 13 | **Eliminar un lazo de realimentación** | $\dfrac{G_1}{1 \pm G_1G_2}$ (negativa: $1+G_1G_2$) |

> [!warning] ⚠️ Verificación de la numeración
> La numeración sigue el orden de la tabla de la cátedra. Quedó **confirmada contra el tutorial** para las reglas **2, 4, 5, 8 y 13** (se usan por número en [[Cómo simplificar un diagrama de bloques]]). Las reglas **10 y 11** están resumidas a partir de la tabla (que es solo gráfica): confirmalas mirando el PDF antes de citarlas por número.

### Operaciones que pide la teoría (T1 f.98)
Eliminar un lazo de realimentación · eliminar un bloque **de** un lazo de realimentación · eliminar un bloque **de** un lazo de prealimentación · eliminar un lazo de prealimentación · cambiar la ubicación de comparadores (antes/después de un bloque) · mover un punto de separación.

> [!tip] Realimentación unitaria
> Es aquella en que el elemento de la trayectoria de realimentación vale **1** (f.100). Cualquier lazo se reduce a unitario con la regla 12 → es lo que se necesita para calcular el [[Error en estado estable]].

## 🔗 Relacionado
[[Cómo simplificar un diagrama de bloques]] · [[Sistemas con entradas múltiples]] · [[Diagrama de flujo de señales]] · [[Fórmula de Mason]]
