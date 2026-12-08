---
tags: [tpla-u3, estabilidad]
aliases: [Estabilidad, Estabilidad absoluta, Estabilidad marginal]
---
# ⚖️ Estabilidad de sistemas lineales

*(T3 f.41-65; Ogata §5-6, p. 212.)* El requerimiento **principal** de un sistema de control: que **sea estable**. Los inestables **carecen de valor** para estudio, modelización e implantación (f.41); si lo son, hay que ver cómo **estabilizarlos** (f.65).

## Clasificación (f.42-51)

- **Absoluta:** el sistema **es o no es** estable. **Relativa:** el **grado** de estabilidad ([[Márgenes de ganancia y de fase|márgenes]]).
- **Definición operativa:** **estable** si a una entrada de referencia de **magnitud finita** responde con una salida **finita**, **para todas** las entradas escalón posibles (no basta con una) (f.42-43).

| Respuesta a un **impulso** | Sistema |
|---|---|
| La salida **tiende a cero** cuando $t\to\infty$ | **Estable** |
| La salida **crece** sin límite | **Inestable** |
| **No decae ni crece**: queda **oscilando** con amplitud constante o en un valor finito $\ne 0$ | **Críticamente (marginalmente) estable** |

## Método de polos (f.52-64)

Para un sistema lineal, la estabilidad se define por los **polos de la FT de lazo cerrado**; los **ceros no cuentan** (f.53).

| Polos de lazo cerrado | Sistema |
|---|---|
| **Todos** en el **semiplano izquierdo** ($\operatorname{Re}<0$) | **Estable** |
| **Uno o más** en el **semiplano derecho** | **Inestable** |
| **Ninguno a la derecha** y **uno o más sobre el eje $j\omega$** | **Críticamente estable** (puede haber otros a la izquierda) |

*Por qué:* un polo $\sigma+j\omega$ aporta $e^{\sigma t}(\ldots)$; con $\sigma>0$ crece sin límite; con $\sigma<0$ la oscilación se apaga (f.56-57). Un polo real positivo → exponencial creciente.

> [!warning] ⚠️ Filmina vs realidad
> La f.41 dice que "bajo condiciones óptimas ... un sistema de lazo cerrado **siempre** es estable". Eso **no es cierto en general**: la realimentación negativa puede **desestabilizar** (la propia unidad lo trata). Ejemplo: $G=\dfrac{K}{s(s+1)(s+2)}$ con realimentación unitaria es **inestable para $K>6$** ([[Criterio de estabilidad de Routh]]).

## Herramientas para decidir estabilidad (sin factorizar)

| Herramienta | Nota |
|---|---|
| **Criterio de Routh** (analítico, **ecuación característica**) | [[Criterio de estabilidad de Routh]] |
| **Lugar de las raíces** (cómo se mueven los polos con $K$) | [[LGR - concepto y condiciones]] |
| **Nyquist / Bode** (respuesta en frecuencia en **lazo abierto**) | [[Criterio de estabilidad de Nyquist]] · [[Márgenes de ganancia y de fase]] |

## 🔗 Relacionado
[[Polos y ceros]] · [[Respuesta transitoria y estable]] · [[Parámetros de diseño de un sistema de control]]
