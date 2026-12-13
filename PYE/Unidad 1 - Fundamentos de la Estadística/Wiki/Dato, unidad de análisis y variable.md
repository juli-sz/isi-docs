---
tags: [pye-u1, dato, variable]
aliases: [Dato, Unidad de análisis, Variable estadística, Del dato a la variable]
---
# 🧾 Dato, unidad de análisis y variable

*(U1 p.11-12; apunte U1-2 de otros años p.8.)*

Una vez elegida la muestra se **registra información de cada elemento**. Tres conceptos encadenados:

| Concepto | Definición | Ejemplo |
|---|---|---|
| **Unidad de análisis** | **Mínima representación** de un elemento de la muestra sobre la que se mide. **Siempre en singular** | un cuero · una máquina rebajadora · un operario · un fulón |
| **Variable** | **Característica o atributo de interés** que se puede **observar y/o medir** en cada unidad. Debe tener **variabilidad mínima** (conocida o no) | espesor del cuero (mm) · velocidad de la máquina (rpm) |
| **Dato** | **Representación simbólica** (numérica o alfabética) de un atributo, obtenida **al medir una variable sobre una unidad de análisis** | "**14 rpm**" · "**1,8 mm**" |

```mermaid
flowchart LR
    A["Población<br/>(todas las máquinas)"] --> B["Muestra<br/>(8 máquinas)"]
    B --> C["Unidad de análisis<br/>(una máquina)"]
    C --> D["Variable<br/>(velocidad, rpm)"]
    D --> E["Dato<br/>(14 rpm)"]
```

## Cuadro de ejemplos (p.11)

| Concepto | Ejemplo 1 | Ejemplo 2 |
|---|---|---|
| Población | Todas las máquinas del sector **Rebajado** | Todos los cueros bovinos de la semana |
| Muestra | 8 máquinas seleccionadas | 50 cueros seleccionados |
| Unidad de análisis | Una máquina del sector Rebajado | Un cuero |
| Variable medida | Velocidad de la máquina (rpm) | Espesor del cuero (mm) |
| Dato | 14 rpm | 1,8 mm |

> [!important] Sin variabilidad no hay estadística (p.12)
> Si **todos los cueros tuvieran exactamente el mismo espesor** no haría falta ninguna herramienta estadística. Es la **variabilidad** lo que hace útil el análisis: **entenderla y controlarla** es un objetivo central en ingeniería.

> [!tip] Cómo identificar la unidad
> Preguntate "¿**un qué** estoy midiendo?". Si el enunciado dice "se anota para cada pieza si está defectuosa", la unidad es **una pieza** y la variable es **estado (defectuosa o no)**.

## 🔗 Relacionado
[[Tipos de variables]] · [[Escalas de medición]] · [[Población y muestra]] · [[Preguntas PYE U1]]
