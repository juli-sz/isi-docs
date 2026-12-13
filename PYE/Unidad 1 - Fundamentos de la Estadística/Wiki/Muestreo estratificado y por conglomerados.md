---
tags: [pye-u1, muestreo, estratificado, conglomerados]
aliases: [Muestreo estratificado, Muestreo por conglomerados, Estratos, Conglomerados]
---
# 🧱 Muestreo estratificado y por conglomerados

*(U1 p.8-9; apunte U1-2 de otros años pp.5-7; apunte 2020 §1.2 (pp.7-8); pregunterio muestreo #7; parcial teórico 2020 P1 d.)*

Ambos aprovechan que la población está **organizada en grupos**, pero con lógica **opuesta**.

## Muestreo aleatorio estratificado

Se usa cuando la población presenta **subgrupos (estratos)** **homogéneos internamente** pero **diferentes entre sí**.

1. Se divide la población en **$h$ estratos**.
2. En **cada estrato** se hace un muestreo aleatorio.
3. Se toma una cantidad **proporcional al tamaño del estrato**: $n_i=n\,\dfrac{N_i}{N}$ y $n=\sum_{i=1}^{h}n_i$.

> [!example] Curtiembre (p.8)
> 900 cueros bovinos + 300 caprinos ($N=1200$); muestra de **60**: se toman **45 bovinos (75 %)** y **15 caprinos (25 %)**. Se **mantiene la proporción** de cada tipo en la población.

- Según el apunte 2020 también puede repartirse **según la variabilidad** de cada estrato, o asignar **probabilidades distintas** (más peso a estratos más importantes).
- Evita que un MAS deje **sin representar** un grupo (p. ej. una muestra sin ninguna mujer).

| Ventajas | Desventajas |
|---|---|
| **Mayor precisión y representatividad** que el MAS | **No sirve** si los estratos son **heterogéneos internamente** |
| Ideal si hay diferencias entre **especies, proveedores o tamaños** | Requiere **conocer la composición** previa de la población |

## Muestreo aleatorio por conglomerados

Se usa cuando la población está en **grupos naturales** (lotes por proveedor, sectores de planta, turnos). Se **seleccionan al azar algunos conglomerados** y se miden **todos** (o parte de) los elementos de los elegidos.

> [!example] Curtiembre (p.9)
> Los cueros llegan en **10 lotes por proveedor**. Se eligen al azar **3 lotes** y se miden **todos** los cueros de esos 3 lotes.

| Ventajas | Desventajas |
|---|---|
| **Reduce costos** de manipulación y traslado | Mucha variabilidad **entre** conglomerados afecta la precisión |
| Útil si los elementos están agrupados y **no se accede a todos** | **Menos preciso que el estratificado** si los conglomerados son muy distintos entre sí |

## ¿Cuál usar? (p.9)

| | **Estratificado** | **Por conglomerados** |
|---|---|---|
| Dentro de cada grupo | **Homogéneo** | **Heterogéneo** |
| Entre grupos | **Diferentes** | **Similares** |
| Ejemplo | Bovinos parecidos entre sí; caprinos parecidos entre sí; ambos grupos distintos | Cualquier lote de proveedor tiene cueros de distintos espesores, pero **todos los lotes se parecen** |

> [!question] Pregunterio y parcial 2020
> - ¿Cuándo conviene el **estratificado**? Cuando entre los elementos hay **mucha variabilidad** (a): se divide en estratos de baja variabilidad interna.
> - Parcial teórico 2020 (P1 d): el muestreo **estratificado** permite trabajar con poblaciones de **gran variabilidad**.

## 🔗 Relacionado
[[Muestreo probabilístico]] · [[Muestreo sistemático]] · [[Preguntas PYE U1]]
