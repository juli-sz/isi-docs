---
tags: [tpla-u3, error, perturbaciones]
---
# 🌪️ Error en estado estable debido a perturbaciones

*(T3 f.35-40; el libro, §5-8, trata solo realimentación unitaria sin perturbaciones.)*

En los sistemas **reales** hay perturbaciones **endógenas** (fuentes internas) y **exógenas** (fuentes externas). El análisis es por **[[Sistemas con entradas múltiples|superposición]]** (f.35-36):

1. **Entrada $\ne0$, perturbación $=0$** → se calcula $e_{ss,R}$.
2. **Entrada $=0$, perturbación $\ne0$** → se calcula $e_{ss,D}$.
3. **Ambas presentes** → **$e_{ss}=e_{ss,R}+e_{ss,D}$** (suma algebraica).

## Fórmulas (perturbación entre $G_1$ y $G_2$, $H=1$)

$$E(s)=R-C=\frac{R(s)}{1+G_1G_2}-\frac{G_2(s)\,D(s)}{1+G_1G_2}$$

$$e_{ss,D}=-\lim_{s\to0}\frac{s\,G_2(s)\,D(s)}{1+G_1(s)G_2(s)}$$

Para una perturbación **escalón** $D=\dfrac{d}{s}$: $\;e_{ss,D}=-\dfrac{d\,G_2(0)}{1+G_1(0)G_2(0)}$.

> [!important] Dónde ponés el integrador importa
> - **Integrador en $G_1$** (antes del punto donde entra $D$, o sea en el **controlador**) → $G_1(0)\to\infty$ ⟹ $e_{ss,D}=0$: **rechaza** perturbaciones escalón.
> - **Integrador solo en $G_2$** (en la **planta**, después de $D$) ⟹ $e_{ss,D}=-\dfrac{d}{G_1(0)}\ne0$: **no** las rechaza.
> Por eso el **controlador integral** ([[Acciones de control P, I y PID]]) se coloca **en el controlador**, no se confía en integradores de la planta.

*(Resultado estándar de teoría de control deducido de las fórmulas de arriba; el desarrollo con figura está en las filminas 37-40.)*

## 🔗 Relacionado
[[Error en estado estable]] · [[Perturbaciones y sensibilidad]] · [[Tipo de sistema y constantes de error]]
