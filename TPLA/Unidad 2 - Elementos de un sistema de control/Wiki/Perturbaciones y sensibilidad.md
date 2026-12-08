---
tags: [tpla-u2, perturbaciones, sensibilidad]
---
# 🌪️ Perturbaciones y sensibilidad

*(T2 f.54-64; Ogata §1-3.)* Es la **razón de fondo** para cerrar el lazo.

## Perturbaciones (f.54-62)

Señal **no deseada** que afecta la salida. **Externas** (alguien abre una ventana en un sistema de calefacción, el viento sobre la antena de un radar, un bache en el camino) o **internas** (ruido eléctrico en un amplificador).

### En lazo abierto (f.55-57)

Ejemplo: **horno a gas** en lazo abierto: se enciende el calefactor para obtener la temperatura requerida; si se deja la **puerta abierta** (perturbación) el sistema **no lo detecta** ⟹ **"la perturbación se arrastra"** y queda un **error** permanente.

### En lazo cerrado (f.58-62)

El mismo horno con **sensor**: la caída de temperatura aparece en la realimentación, el comparador genera **error** y el controlador **corrige**. Con la perturbación $D$ entrando a la salida del primer elemento:

$$C = \frac{G_1G_2}{1+G_1G_2H}R + \frac{G_2}{1+G_1G_2H}D$$

Si $\lvert G_1G_2H\rvert \gg 1$, el efecto de $D$ se reduce a $\approx D/(G_1H)$ → **se atenúa**. Ver [[Sistemas con entradas múltiples]].

## Sensibilidad a cambios en los componentes (f.63-64)

**Pregunta:** si un elemento cambia (envejece, deriva) un $\Delta$%, ¿cuánto cambia la FT global?

| | Función | Cambio relativo de la FT cuando $G$ cambia $\Delta G/G$ |
|---|---|---|
| **Lazo abierto** (3 elementos) | $T = G_1G_2G_3$ | **igual** que el del elemento: $\dfrac{\Delta T}{T}=\dfrac{\Delta G_1}{G_1}$ (**sensibilidad = 1**) |
| **Lazo cerrado** | $T = \dfrac{G}{1+GH}$ | **reducido en $1+GH$**: $\dfrac{\Delta T}{T}\approx \dfrac{1}{1+GH}\dfrac{\Delta G}{G}$ |

$$S_G^T = \frac{G}{T}\frac{dT}{dG} = \frac{1}{1+GH}\qquad S_H^T = -\frac{GH}{1+GH}\xrightarrow{|GH|\gg1} -1$$

> [!example] Ejemplo numérico
> $G = 10$, $H=1$ ($GH=10$). Lazo cerrado: $T=10/11=0{,}909$. Si $G$ **sube 10 %** a $11$: $T = 11/12 = 0{,}917$ → solo **+0,8 %**. En lazo abierto el cambio hubiera sido el **10 % completo**.

> [!warning] Contracara
> La **precisión del lazo cerrado queda atada a la del sensor $H$** ($S_H^T\to -1$): un sensor malo **no se compensa** con realimentación. Y a mayor $GH$ mayor riesgo de [[Estabilidad de sistemas lineales|inestabilidad]].

## 🔗 Relacionado
[[Lazo abierto vs lazo cerrado]] · [[Error por perturbaciones]]
