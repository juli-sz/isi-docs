---
tags: [tpla-u2, actuadores]
aliases: [Elementos de corrección, Relé y contactor]
---
# ⚙️ Actuadores

*(T2 f.22-32.)* Los **actuadores** ejecutan las órdenes del sistema de control y **repercuten en el mundo real**: motores, relés, pistones, válvulas, indicadores luminosos. Muchas veces el actuador es un dispositivo que **pone en marcha** otro equipo (f.5, 22).

## Cómo se los comanda

| Tipo de mando | Señal | Ejemplos |
|---|---|---|
| **Todo/nada (digital, 2 estados)** | marcha/paro, abrir/cerrar | La mayoría de los actuadores |
| **Analógico (niveles intermedios)** | **0-5 V · 0-10 V · 0-20 mA · 4-20 mA** | Apertura de una trampa, **velocidad de un motor**, **dimmer** (0 V = apagado, 10 V = encendido total) |
| **PWM** (modulación de ancho de pulso) | Ancho del pulso ∝ nivel | **Iluminación LED** (nivel de luz, mezcla de colores) |
| **Digital / protocolos** | Órdenes por **puertos serie, red de datos o buses especiales** | Equipos inteligentes |

## Mando abierto/cerrado (f.26-31)

| Dispositivo | Descripción |
|---|---|
| **Relé** | **Electroimán** que, al recibir corriente, produce un movimiento mecánico y **cierra circuitos**. Se gobierna con **tensiones y corrientes pequeñas** y permite mandar **otras tensiones (CC/CA) y corrientes mayores**. Nomenclatura: **SP** (single pole, 1 circuito) · **DP** (double pole, 2 circuitos) · **ST** (single throw, 1 posición) · **DT** (double throw, 2 posiciones) |
| **Contactor** | Mismo principio que el relé, pero soporta **corrientes y potencias mayores** por construcción |
| **Relé de estado sólido (SSR)** | **Sensor** que responde a la señal de control + **interruptor electrónico** que conmuta la carga + **acoplamiento** sin partes mecánicas |

> [!example] Cadena típica en automatización industrial / domótica
> El **pequeño relé** del sistema de control activa el **contactor** adecuado a la **potencia** del equipo: resistencias calefactoras, bombas de agua caliente/fría, iluminación de planta o farolas, compresores y ventiladores (clima), gestión de energía, **control de accesos**, alarmas, agua caliente sanitaria.

## 🔗 Relacionado
[[Sensores y elementos de medición]] · [[Modelo clásico del lazo de control]] · [[Acciones de control P, I y PID]]
