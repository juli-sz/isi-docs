---
tags: [tpla-u1, bloques, procedimiento]
aliases: [Tutorial de simplificación de diagramas de bloques]
---
# 🪜 Cómo simplificar un diagrama de bloques

*(Tutorial de la cátedra: [[U2-Tutorial de Simplificación de Diagramas de Bloques.pdf|Tutorial de simplificación]] — Guía 2 §2.1, ejercicios 1-9.)*

**Meta:** reducir el diagrama a **un solo bloque** y leer $\dfrac{C(s)}{R(s)}$. Recurso único necesario: la tabla de [[Álgebra de diagramas de bloques|reglas del álgebra]].

## Tips de la cátedra

1. **La señal de entrada a cada bloque debe ser la misma** antes de combinar (si no, hay que mover sumadores/derivaciones).
2. **Empezar por lo intuitivo:** series (regla 4), paralelos (regla 5) y lazos simples (regla 13).
3. **Desdoblar todos los sumadores posibles:** un sumador de 3 entradas → **dos de 2** (regla 2).
4. Si el contenido de un bloque se vuelve muy complejo, **renombrarlo con una letra no usada** (A, B, D, E…) para no confundirse.
5. Después de cada ronda, **redibujar** el diagrama y repetir.

## Método (ronda por ronda)

```mermaid
flowchart TD
    A["Marcar y numerar las<br/>simplificaciones posibles"] --> B["Aplicar la regla correspondiente<br/>(2, 4, 5, 8, 13…)"]
    B --> C["Redibujar el diagrama"]
    C --> D{"¿Queda un solo bloque?"}
    D -- "No" --> A
    D -- "Sí" --> E["C(s)/R(s) = función de transferencia total"]
```

En el tutorial el ejemplo se resuelve en **10 pasos** con 21 simplificaciones numeradas. Reglas usadas, según el tutorial:

| Situación | Regla |
|---|---|
| Dos bloques en paralelo (o un bloque en paralelo con una rama directa, que equivale a $G+1$) | **5** |
| Sumador de tres entradas que hay que partir | **2** |
| Dos bloques en cascada | **4** |
| Lazo de realimentación | **13** |
| Punto de separación que hay que correr a través de un bloque | **8** |

> [!example] Renombrados típicos del tutorial
> $A = (H_3 - H_4)H_2$ · $B = \dfrac{G_2}{1+H_1G_2}(G_1+G_5)$ · $D = \dfrac{G_3G_4}{1+A\,G_3G_4}$ · $E = \dfrac{B}{1+R\,B}$ · $F = \dfrac{D}{1+H_5G_6D}$ · $J = E\,F\,G + (G_7+G_8)$ ⟹ $\dfrac{C}{R} = \dfrac{J}{1+H_8 J}$.
> El esquema original es gráfico; está en el PDF.

## Alternativa

Para diagramas con **muchos lazos cruzados** suele ser más corto pasar a [[Diagrama de flujo de señales]] y aplicar [[Fórmula de Mason]] (Guía 2 §2.2 lo pide como verificación).

## 🔗 Relacionado
[[Sistemas con entradas múltiples]] · [[Guías de ejercicios TPLA]]
