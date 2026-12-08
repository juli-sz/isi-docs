---
tags: [tpla-u3, controladores]
aliases: [Controlador, Compensador, Controlador automático]
---
# 🎛️ Controladores automáticos

*(T3 f.83-90; Ogata §2-3, controladores automáticos y acciones básicas de control, pp. 20-27.)*

Un **controlador automático** **compara** el valor real de la salida de la planta con el **valor de referencia (deseado)**, **determina la desviación** (error) y produce una **señal de control** que **reduce la desviación a cero o a un valor pequeño**. La forma en que produce esa señal es la **acción de control**.

## Posición en el lazo ([[Modelo clásico del lazo de control]])

```mermaid
flowchart LR
  R[Referencia] --> S((Σ))
  S -- "e" --> C[Controlador]
  C -- "u" --> A[Actuador]
  A --> P[Planta]
  P --> Y[Salida]
  Y --> M[Sensor]
  M -- "−" --> S
```

El controlador se coloca **en la trayectoria directa** (en serie con la planta) en la configuración clásica. Existen otras (en el lazo de realimentación, con prealimentación), pero el curso trabaja la **serie**.

## Clasificación por acción (f.84)

| Controlador | Acción | Nota |
|---|---|---|
| **Dos posiciones** (on/off) | **Todo o nada** | El más simple y barato; oscila alrededor de la referencia |
| **Proporcional (P)** | $u=K_p\,e$ | → [[Acciones de control P, I y PID]] |
| **Integral (I)** | $u=K_i\!\int e\,dt$ | idem |
| **Proporcional-integral (PI)** | P + I | idem |
| **Proporcional-derivativo (PD)** | P + D | idem |
| **PID** | P + I + D | idem |

## Fuente de energía

Pueden ser **neumáticos**, **hidráulicos** o **electrónicos**, según la naturaleza de la planta y el costo, seguridad y velocidad requeridos ([[Actuadores]]).

## Para qué se diseña (el compromiso)

El controlador **modifica el comportamiento** del lazo (cero error, rapidez, amortiguamiento) agregando **polos y ceros** a la FT de lazo abierto. Eso se estudia con [[LGR - concepto y condiciones|el lugar de las raíces]] y la [[Diagrama de Bode|respuesta en frecuencia]] (Unidad 4). Los **requerimientos** que se negocian están en [[Parámetros de diseño de un sistema de control]].

## 🔗 Relacionado
[[Acciones de control P, I y PID]] · [[Error en estado estable]] · [[Estabilidad de sistemas lineales]]
