---
tags: [tpla-u2, sensores]
aliases: [Sensores, Elementos de medición]
---
# 📡 Sensores y elementos de medición

*(T2 f.2-21.)* Los **sensores** recogen información del mundo real y la traducen a **señales eléctricas** que el sistema de control entiende y procesa. Pueden estar en la **trayectoria directa** o en la de **realimentación** de un lazo cerrado (f.3-4).

## Elementos analógicos "clásicos" (f.8-13)

| Elemento | Principio | Relación |
|---|---|---|
| **Potenciómetro** | La posición del cursor deslizante fija la tensión de salida (**posición → tensión**). Hay **digitales** (CI que simula uno analógico) | $V_s = K_p\,\theta$, con $K_p$ = **sensibilidad** (V/rad o V/mm) |
| **Detector de temperatura** | Cambia la **resistencia eléctrica** de metales o semiconductores con la temperatura. Metales: níquel, platino, cobre. Semiconductores: **termistores** | **NTC**: resistencia **baja** al subir $T$ · **PTC**: resistencia **sube** con $T$ |
| **Tacómetro eléctrico** | Generador acoplado al eje que gira (**velocidad → tensión**) | $v = K_t\,\omega$ ($K_t$ constante de proporcionalidad) |
| **Extensómetro, codificadores incrementales, sincros** | Se **anuncian** en la lista de la unidad (f.6) pero **las filminas no los desarrollan** | *(Complemento general)* extensómetro: la deformación cambia su resistencia · encoder incremental: pulsos por vuelta → posición/velocidad · sincro: transductor electromecánico de ángulo |

## Sensores para automatización (f.14-21)

| Sensor | Cómo funciona | Detecta |
|---|---|---|
| **Ultrasónico** | Emite **pulsos ultrasónicos** (como un radar, pero con sonido); mide el **tiempo del eco**; como la velocidad de propagación es constante, se obtiene la **distancia** | Cualquier objeto que **refleje** ultrasonido (sólidos, líquidos, granulados, cualquier forma y color), **sin contacto** |
| **Fotoeléctrico** | Genera una señal eléctrica según la **luz recibida**. **Difuso**: usa la luz **reflejada** por el objeto (emisor y receptor en el mismo cuerpo). **Barrera**: emisor y receptor **separados**; detecta al **interrumpirse** la luz (típico para **contar** objetos) | Objetos opacos / reflectantes |
| **Inductivo** | Campo electromagnético de **alta frecuencia**; un objeto **metálico** lo **atenúa**; si el cambio supera un **umbral**, **conmuta** la salida | **Solo metales / buenos conductores** |
| **Capacitivo** | Dos **electrodos** (placas de un capacitor); un objeto cercano **modifica la capacidad** y el sensor conmuta | **Conductores y no conductores**: metal, madera, vidrio, plástico, cerámica, orgánicos, líquidos, polvos |

> [!tip] Cómo diferenciarlos en un examen
> **Inductivo → metal** · **capacitivo → cualquier material** (cambia la capacidad) · **ultrasónico → distancia por tiempo de eco** · **fotoeléctrico → luz**, tipo **barrera** para **contar**.

## 🔗 Relacionado
[[Actuadores]] · [[Modelo clásico del lazo de control]] · [[Muestreo y conversión A-D]]
