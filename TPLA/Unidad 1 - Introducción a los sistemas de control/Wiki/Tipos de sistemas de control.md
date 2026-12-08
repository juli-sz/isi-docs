---
tags: [tpla-u1, definiciones]
---
# 🧭 Tipos de sistemas de control

Jerarquía de casos particulares (T1 f.54-60):

```mermaid
flowchart TD
    A["Sistema de control<br/>retroalimentado"] --> B["Servomecanismo<br/>salida mecánica"]
    A --> C["Regulación automática<br/>referencia constante"]
    C --> D["Control de procesos<br/>T, p, flujo, nivel, pH"]
    A --> E["Adaptable<br/>corrige sus propios parámetros"]
    A --> F["Con aprendizaje<br/>el controlador aprende"]
```

| Tipo | Rasgo distintivo | Ejemplo |
|---|---|---|
| **Servomecanismo** | Salida = posición, velocidad o aceleración | Dirección asistida del auto |
| **Regulación automática** | Referencia **constante** (o muy lenta); rechaza perturbaciones | Aire acondicionado, horno |
| **Control de procesos** | Salida = T, presión, flujo, nivel o pH | Temperatura de una caldera |
| **Adaptable** | Detecta cambios en parámetros de la planta → sistema **no estacionario** | Control que se reajusta al envejecer la planta |
| **Con aprendizaje** | Controlador que "aprende" como un humano | Controlador inteligente |

> [!note] Distinción con la clasificación por lazo
> Esta nota ordena por **para qué sirve** el control. Para la clasificación por **estructura** (lineal/no lineal, continuo/discreto, abierto/cerrado) ver [[Clasificación de los sistemas de control]].

## 🔗 Relacionado
[[Definiciones fundamentales de control]] · [[Modelo clásico del lazo de control]]
