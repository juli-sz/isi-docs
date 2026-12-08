---
tags: [tpla-u1, definiciones]
aliases: [Glosario de control, Planta proceso sistema]
---
# 📖 Definiciones fundamentales de control

*(Guía 1, §1.1. Fuente base: T1 f.50-60 y Ogata cap. 1, pp. 1-12.)*

| Término | Definición |
|---|---|
| **Planta** | Equipo o conjunto de piezas que funcionan juntas para realizar una operación determinada. En general, **cualquier objeto físico que deba controlarse** (T1 f.50) |
| **Proceso** | Desarrollo o cambio **natural, gradual y progresivo**, encadenado de forma continua. En general, **cualquier operación que deba controlarse** (T1 f.51) |
| **Sistema** | **Combinación de componentes que actúan conjuntamente** y cumplen un objetivo. El objetivo puede ser físico (velocidad final de un mecanismo) o abstracto (inflación); la naturaleza puede ser química, física, biológica, etc. (T1 f.52) |
| **Variable controlada** | La magnitud o condición que se **mide y controla** (la **salida** del sistema) |
| **Variable manipulada** | La magnitud o condición que el **controlador modifica** para afectar a la variable controlada (la señal que entra a la planta) |
| **Control** | Medir la variable controlada y **aplicar la variable manipulada** para corregir o limitar la desviación respecto al valor deseado (Ogata cap. 1) |
| **Perturbación** | Señal que tiende a **afectar adversamente** la salida. **Interna** si se genera dentro del sistema (ej. aumento de temperatura); **externa** si viene de afuera (ej. ruido electromagnético) y se considera una **entrada más** (T1 f.53) |
| **Control retroalimentado** | Operación que, en ausencia de perturbaciones, tiende a **reducir la diferencia entre la salida y una entrada de referencia**, operando **solo sobre esa diferencia** (T1 f.54) |
| **Sistema de control retroalimentado** | Sistema que mantiene una **relación preestablecida** entre salida y referencia **comparándolas** y usando la **diferencia como medio de control** (T1 f.55) |
| **Servosistema (servomecanismo)** | Sistema de control retroalimentado cuya **salida es un elemento mecánico** (posición, velocidad, aceleración). Ej.: dirección asistida (T1 f.56) |
| **Sistema de regulación automática** | Sistema retroalimentado donde la **referencia es constante o varía muy lentamente**; la tarea es **mantener la salida** pese a las perturbaciones. Ej.: aire acondicionado, horno (T1 f.57) |
| **Sistema de control de procesos** | Regulación automática cuya salida es **temperatura, presión, flujo, nivel de líquido o pH**. Ej.: temperatura de una caldera (T1 f.58) |
| **Sistema adaptable** | Detecta **cambios en sus propios parámetros internos** y los corrige para mantener un comportamiento óptimo; es **no estacionario**, muy confiable pero **complejo** (T1 f.59) |
| **Sistema de control con aprendizaje** | El controlador **aprende** como lo haría un humano que cerrara el lazo; el humano es difícil de modelar por su capacidad de aprender (T1 f.60) |
| **Lazo abierto / cerrado** | Ver [[Lazo abierto vs lazo cerrado]] |
| **Transformada de Laplace** | Ver [[Transformada de Laplace]] |
| **Función de transferencia** | Ver [[Modelos matemáticos y función de transferencia]] |

> [!tip] Cómo no confundirse
> **Servosistema** → salida **mecánica** · **Regulación** → referencia **constante** · **Control de procesos** → salida **física/química** de planta (T, p, flujo, nivel, pH). Los tres son casos particulares de **sistema de control retroalimentado**.

## 🔗 Relacionado
[[Tipos de sistemas de control]] · [[Clasificación de los sistemas de control]] · [[Modelo clásico del lazo de control]]
