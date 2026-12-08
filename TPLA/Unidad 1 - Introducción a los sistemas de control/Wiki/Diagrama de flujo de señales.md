---
tags: [tpla-u1, flujo-de-senales]
aliases: [Gráfico de flujo de señales, SFG]
---
# 🕸️ Diagrama de flujo de señales

*(T1 f.115-131; Guía 2 §1.1 pide definir nodo, transmitancia, rama, nodos de entrada/salida/mixto, camino, lazo, ganancia de lazo, lazos disjuntos, trayecto directo y su ganancia.)*

**Para qué sirve:** obtener la función de transferencia **sin reducir el gráfico**, **sin álgebra visual** y **en un solo paso** (con la [[Fórmula de Mason]]) (f.115-116). Dibuja el sistema **sin bloques funcionales**.

## Equivalencia con el diagrama de bloques (f.117)

| Diagrama de bloques | Diagrama de flujo de señales |
|---|---|
| **Señal** (línea) | **Nodo** |
| **Bloque** (función de transferencia) | **Rama** con **transmitancia** |
| Punto suma | Se absorbe en el nodo (el nodo **suma** lo que entra) |

## Nomenclatura

| Término | Definición |
|---|---|
| **Nodo** | Representa una **variable (señal)**. Suma algebraicamente las señales que entran y **transmite su valor a todas las ramas que salen** |
| **Rama** | Conecta **dos nodos**, con **sentido** (flecha) y una **transmitancia** (con signo) |
| **Transmitancia** | Función de transferencia de la rama (ganancia entre sus dos nodos) |
| **Nodo de entrada (fuente)** | Solo tiene ramas que **salen** |
| **Nodo de salida (sumidero)** | Solo tiene ramas que **entran** |
| **Nodo mixto** | Tiene ramas que entran **y** salen |
| **Trayectoria (camino)** | Cualquier recorrido entre dos nodos **siguiendo el sentido** de las ramas |
| **Trayectoria directa** | Camino de un nodo de **entrada** a uno de **salida** **sin pasar dos veces por el mismo nodo** |
| **Trayectoria cerrada** | Camino que **empieza y termina en el mismo nodo** |
| **Lazo** | Trayectoria cerrada **sin pasar dos veces por el mismo nodo** |
| **Ganancia de lazo ($L_i$)** | **Producto** de las transmitancias de las ramas del lazo |
| **Ganancia de trayecto directo ($P_k$)** | Producto de las transmitancias de la trayectoria directa |
| **Lazos disjuntos** | Lazos que **no se tocan en nada**: ni en un nodo ni en una rama |

## Reglas prácticas (T1 f.124 y tutorial de Mason)

- **Siempre se puede crear una salida** desde un nodo mixto: se prolonga el nodo con una **rama de transmitancia 1** hacia un nuevo nodo.
- **No se pueden crear entradas**: vienen fijadas por el problema.
- Un SFG se puede **construir a partir de un sistema de ecuaciones** (una ecuación por nodo no fuente), y se puede **volver a diagrama de bloques** (Guía 2 §6).

> [!note] Propiedades generales de los grafos de flujo (Guía 2 §1.3)
> (Teoría estándar, Kuo cap. 3 — el PDF del libro está escaneado y no se pudo contrastar texto por texto.) Se aplican a sistemas **lineales**; las ecuaciones se escriben en forma **causa-efecto**; cada **nodo = variable**; una señal viaja por una rama **solo en el sentido de la flecha** y se **multiplica por la transmitancia**; un nodo **suma** todo lo que entra y **transmite** el resultado a **todas** las ramas que salen; el grafo de un sistema **no es único**.

## 🔗 Relacionado
[[Fórmula de Mason]] · [[Álgebra de diagramas de bloques]]
