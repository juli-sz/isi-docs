---
tags: [pye-u3, espacio-muestral]
aliases: [Experimento aleatorio, Espacio muestral, Punto muestral, Evento elemental]
---
# 🎲 Experimento aleatorio y espacio muestral

*(U3 p.4-5; contraste con Apunte 2020, cap. 4.)* Son el **punto de partida** de toda la unidad: antes de asignar probabilidades hay que saber **qué puede pasar**.

## Experimento aleatorio (p.4)

**Experimento aleatorio** = acción o proceso cuyo resultado **no puede predecirse con certeza** antes de realizarlo, aunque se conozcan perfectamente las condiciones en que se lleva a cabo.

**Características:**

- Se puede **repetir** bajo las mismas condiciones.
- Antes de hacerlo **no se sabe** cuál será el resultado.
- **Sí se conoce** el conjunto de **todos** los resultados posibles.

| Experimento (curtiembre, p.4) | Resultados posibles |
|---|---|
| Controlar el pH de un baño de curtido | ácido, neutro, básico |
| Inspeccionar un cuero terminado | aprobado, rechazado |
| Encender una bomba al inicio del turno | arranca, no arranca |
| Medir la temperatura del tambor | valor entre 20 °C y 45 °C |
| Registrar si un pedido ingresa al ERP | correcto, con error |
| Contar tickets de soporte en un turno | 0, 1, 2, 3, … |

## Espacio muestral (p.4-5)

El **espacio muestral $S$** es el **conjunto de todos los resultados posibles**. Cada elemento se llama **punto muestral** o **evento elemental**:

$$S=\{\text{resultado}_1,\ \text{resultado}_2,\ \dots,\ \text{resultado}_n\}$$

| Tipo de $S$ | Qué es | Ejemplo de la unidad |
|---|---|---|
| **Finito** | número limitado de resultados | $S=\{\text{Aprobado},\text{Rechazado}\}$ |
| **Infinito numerable** | resultados contables, sin tope | fallas eléctricas por turno: $S=\{0,1,2,3,\dots\}$ |
| **Infinito no numerable** | resultados continuos | concentración de cromo en el efluente: $S=[0;\infty)$ |

> [!tip] Conexión con la Unidad 4
> **Finito o infinito numerable** → variable **discreta**; **infinito no numerable** → variable **continua**. Eso decide cómo se calculan las probabilidades: [[Variable aleatoria]].

> [!example] Preguntas para razonar de la presentación (respuestas propias de apoyo)
> - **¿Cuántos eventos se pueden definir sobre $S=\{A,R\}$?** Todos los subconjuntos de $S$: $2^2=4$ → $\varnothing$, $\{A\}$, $\{R\}$ y $S$.
> - **¿Un experimento puede tener más de un espacio muestral?** Sí: depende de **qué se registre**. Al inspeccionar 3 cueros consecutivos, $S$ puede ser la lista de las 8 secuencias $\{NNN, NND, \dots, DDD\}$ o, si solo importa cuántos defectuosos hay, $\{0,1,2,3\}$ (U4 p.3).

## 🔗 Relacionado
[[Eventos y operaciones entre eventos]] · [[Definiciones de probabilidad]] · [[Variable aleatoria]] · [[Preguntas PYE U3]]
