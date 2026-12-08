---
tags: [tpla-u1, flujo-de-senales, mason]
aliases: [Mason, Fórmula de ganancia]
---
# 🧮 Fórmula de Mason

*(T1 f.132-148; tutorial de la cátedra: [[U2-Tutorial - Fórmula de Mason.pdf|Tutorial de la Fórmula de Mason]]; Guía 2 §2.2, 4, 5 y 6.)*

Método de **Samuel J. Mason** para hallar la **función de transferencia entre dos nodos** de un [[Diagrama de flujo de señales]] **sin reducirlo**.

$$T = \frac{y_{\text{sal}}}{y_{\text{ent}}} = \frac{1}{\Delta}\sum_{k} P_k\,\Delta_k$$

| Símbolo | Qué es | Cómo se obtiene |
|---|---|---|
| $P_k$ | Ganancia de la **trayectoria directa $k$** | Producto de transmitancias entre el nodo de entrada y el de salida, sin repetir nodos |
| $\Delta$ | **Determinante del sistema** (**único** para todo el grafo) | $1 - \sum L_i + \sum L_iL_j - \sum L_iL_jL_k + \cdots$ |
| $\sum L_i$ | Suma de **todos los lazos individuales** | Cada lazo = producto de sus transmitancias |
| $\sum L_iL_j$ | Suma de productos de **lazos disjuntos de a dos** | Solo pares que **no se tocan** (ni nodo ni rama) |
| $\sum L_iL_jL_k$ | Ídem **de a tres** (y así) | Signo alterna: $-$, $+$, $-$… |
| $\Delta_k$ | **Cofactor** de la trayectoria $k$ | $\Delta$ **sin los términos que tocan** a $P_k$; vale **1** si todos los lazos la tocan |

> [!tip] Orden de trabajo que recomienda la cátedra
> Armar una **tabla** con 4 columnas: **trayectorias directas · cofactores · lazos individuales · lazos disjuntos de a dos**. Se calcula primero el **determinante** y **al final los cofactores**, porque salen de él. Hay **un cofactor por trayectoria directa**.

## Ejemplo 1 del tutorial: $C(s)/R(s)$

SFG con nodos $R, y_1\dots y_5, C$. Tabla:

| Trayectorias directas | Lazos individuales |
|---|---|
| $P_1 = G_1G_2G_3G_4G_5$ | $L_1=-G_2H_2$ · $L_2=-G_7H_2$ · $L_3=G_3H_3$ · $L_4=-G_4H_4$ · $L_5=-G_5H_5$ |
| $P_2 = G_1G_7G_3G_4G_5$ | $L_6=-G_1G_2H_1$ · $L_7=-G_1G_7H_1$ · $L_8=G_2G_3G_4G_5H_6$ · $L_9=G_7G_3G_4G_5H_6$ |
| $P_3 = G_6$ | $L_{10}=-G_6H_6G_2H_1$ · $L_{11}=-G_6H_6G_7H_1$ · $L_{12}=-G_6H_5H_4H_3H_1$ |

- **Lazos disjuntos de a dos** (11 pares): $L_1L_4,\ L_2L_4,\ L_1L_5,\ L_2L_5,\ L_3L_5,\ L_6L_4,\ L_7L_4,\ L_6L_5,\ L_7L_5,\ L_{10}L_4,\ L_{11}L_4$.
- **Cofactores:** $\Delta_1=\Delta_2=1$ (todos los lazos tocan a $P_1$ y $P_2$) y, como $P_3=G_6$ solo **no toca** a $L_1,L_2,L_3,L_4$:
  $$\Delta_3 = 1-(L_1+L_2+L_3+L_4)+(L_1L_4+L_2L_4)$$
- **Resultado:** $\dfrac{C}{R} = \dfrac{P_1 + P_2 + G_6\,\Delta_3}{\Delta}$ (con $\Delta$ desarrollado completo en el PDF).

## Funciones de transferencia entre nodos intermedios (ejercicios 2-5 del tutorial)

| Pedido | Cómo se resuelve |
|---|---|
| $y_3/R$ (**nodo mixto**) | **Crear una salida** en $y_3$ con una rama de transmitancia **1**. **Aumentan las trayectorias directas** ($P_1=G_1G_2$, $P_2=G_1G_7$, $P_3=G_6H_5H_4H_3$, $P_4=G_6H_6G_2$, $P_5=G_6H_6G_7$) y hay que **recalcular sus cofactores**; **$\Delta$ no cambia** |
| $C/y_3$ | **No se puede crear una entrada.** Se hace el **cociente** $\dfrac{C/R}{y_3/R}$; como **$\Delta$ es común, se cancela** y quedan **solo los numeradores** |
| $y_4/R$ | Igual que $y_3/R$: se crea la salida y se recalculan trayectorias y cofactores |
| $y_4/y_3$ | Cociente $\dfrac{y_4/R}{y_3/R}$ (otra vez $\Delta$ se cancela) |

## Pasos resumidos

1. Identificar **nodo de entrada** y **nodo de salida** (crear salida si es nodo mixto).
2. Listar **trayectorias directas** $P_k$.
3. Listar **lazos individuales** $L_i$.
4. Listar **lazos disjuntos** de a 2, de a 3…
5. Calcular **$\Delta$**.
6. Calcular **$\Delta_k$** (quitar los lazos que tocan a $P_k$).
7. Aplicar $T = \dfrac{\sum P_k\Delta_k}{\Delta}$.

> [!warning] Errores típicos
> Contar un lazo que pasa dos veces por un nodo · tratar como disjuntos lazos que **comparten un nodo** · olvidar el **signo** de las transmitancias negativas (realimentación) · calcular **cofactores con $\Delta$ recortado de más** (solo se sacan los lazos que **tocan** a $P_k$).

## 🔗 Relacionado
[[Diagrama de flujo de señales]] · [[Álgebra de diagramas de bloques]] · [[Guías de ejercicios TPLA]]
