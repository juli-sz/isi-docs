---
tags: [tpla-u2, lazo, comparacion]
aliases: [Lazo abierto, Lazo cerrado, Ventajas de la realimentación]
---
# ⚖️ Lazo abierto vs lazo cerrado

*(T2 f.42-53, 65-66; Ogata §1-3, pp. 7-9.)*

## Lazo abierto (f.42-45)

- La **salida no tiene efecto** sobre la acción de control: **no se mide ni se realimenta**, no se compara con ninguna referencia.
- A cada entrada de referencia le corresponde una **condición de operación fija**; la **precisión depende de la calibración**.
- **FT global:** producto de las FT individuales en serie: $G = G_1G_2G_3$.
- *Ejemplo de la cátedra:* **motor de CC** (actuador) cuya velocidad es proporcional al voltaje, un **amplificador** de potencia, una **batería** que fija la tensión ∝ velocidad deseada y la mesa giratoria.

## Lazo cerrado (f.46-52)

Existe un **lazo de realimentación** que vincula la salida con la entrada. Cada subsistema tiene su FT: $G(s)$ en la directa, $H(s)$ en la realimentación.

$$E = R - H\,C,\quad C = G\,E \;\Rightarrow\; \boxed{\frac{C}{R} = \frac{G}{1+GH}}\ \text{(realimentación negativa)}$$

Con varios elementos en la directa: $\dfrac{G_1G_2\cdots G_n}{1+G_1G_2\cdots G_n H}$. El producto $GH$ es la **FT de lazo abierto**.

## Tabla comparativa de la cátedra (f.53)

| Ítem | **Lazo cerrado** | **Lazo abierto** |
|---|---|---|
| **Perturbación externa** | **Prácticamente insensible** | **Relativamente afectado** |
| **Componentes internos** | **Bajo costo**: la falta de precisión se compensa con la realimentación continua | **Costo medio-alto**: depende de la calibración y de que se **mantenga en el tiempo** |
| **Estabilidad** | **Problema importante** (tiende a **sobrecorregir**) | **Fácil de lograr**; no es relevante |
| **Cantidad de componentes** | **Importante** | **Escasa** |
| **Potencia / amplificación** | **Moderada a baja** | **Solo limitada por el diseño** |

## Ventajas y desventajas (Guía 1 §1.3)

| | Con realimentación (lazo cerrado) | Sin realimentación (lazo abierto) |
|---|---|---|
| **Ventajas** | **Menor sensibilidad** a perturbaciones externas y a **cambios no deseados** en los componentes · respuesta **más exacta** respecto de lo requerido · **mayor velocidad** de respuesta (f.65) | **Simple, barato, pocos componentes** · **estabilidad fácil** · sin riesgo de oscilación por realimentación |
| **Desventajas** | **Más costoso y complejo** · **riesgo de inestabilidad** · **pérdida de ganancia** (f.66) | **Sensible a perturbaciones** · **precisión atada a la calibración** · no corrige errores |

> [!tip] Cuándo conviene abierto
> Cuando las entradas se **conocen de antemano**, **no hay perturbaciones** apreciables y la planta es **estable y previsible** (temporizadores, semáforos por tiempo). En otro caso, **lazo cerrado**.

## 🔗 Relacionado
[[Perturbaciones y sensibilidad]] · [[Clasificación de los sistemas de control]] · [[Modelo clásico del lazo de control]] · [[Estabilidad de sistemas lineales]]
