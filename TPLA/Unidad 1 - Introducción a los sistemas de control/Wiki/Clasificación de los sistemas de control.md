---
tags: [tpla-u1, clasificacion]
---
# 🗂️ Clasificación de los sistemas de control

*(T1 f.31-35; Guía 1 §1.2 pide **dos ejemplos por clase** de lazo abierto y cerrado.)*

## Según la función matemática que describe su comportamiento (f.31)

| | Ecuaciones | Superposición | Observación |
|---|---|---|---|
| **Lineal** | lineales | **Sí** | Predecible: la salida se obtiene **multiplicando** la entrada por la [[Modelos matemáticos y función de transferencia\|función de transferencia]] |
| **No lineal** | no lineales | **No** | Se suele **linealizar** alrededor de un punto de operación (Ogata §2-7) |

## Según el tipo de respuesta (f.32)

| | Señal | Ejemplo |
|---|---|---|
| **Continuo** | analógica, función continua | Llenado de un tanque controlado con **flotador** |
| **Discreto** | digital: **número finito de valores** | **Motor paso a paso**: cada pulso avanza un ángulo fijo |

Los discretos se analizan con la [[Transformada Z]].

## Según tenga o no lazo de realimentación (f.33)

| | Definición | Ejemplos |
|---|---|---|
| **Lazo abierto** | **No** hay información por realimentación: no puede ajustar la respuesta según la salida | Tostadora temporizada · semáforo por tiempo · lavarropas · motor de CC con batería y amplificador (T2 f.43) |
| **Lazo cerrado** | Un lazo **mide la salida y la realimenta** a la entrada para ajustar la respuesta | Riego con sensor de humedad (T1 f.34) · horno de fundición a gas (f.35) · termostato / aire acondicionado · piloto automático |

Comparación detallada (costo, estabilidad, perturbaciones, sensibilidad): [[Lazo abierto vs lazo cerrado]].

## 🔗 Relacionado
[[Tipos de sistemas de control]] · [[Modelo clásico del lazo de control]] · [[Perturbaciones y sensibilidad]]
