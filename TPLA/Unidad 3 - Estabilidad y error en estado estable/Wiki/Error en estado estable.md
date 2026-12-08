---
tags: [tpla-u3, error]
aliases: [Error estacionario, Error en régimen permanente]
---
# 🎯 Error en estado estable

*(T3 f.2-34; Ogata §5-8, pp. 225-231.)*

**Definición (f.5):** *fenómeno indeseable producido por perturbaciones endógenas y/o exógenas, que se manifiesta por la alteración del valor esperado de la salida del sistema.* Es una **medida de la precisión** y depende de **dos factores** (f.12): la **función de transferencia** del sistema y la **señal de entrada**.

## Cálculo

**Lazo abierto** ($c=G\,r$): $E(s)=R(s)-C(s)=R(s)\,[1-G(s)]$.

**Lazo cerrado con realimentación unitaria** (f.15-16):

$$E(s)=\frac{R(s)}{1+G(s)}$$

Si $H\ne1$, el lazo se **reduce a realimentación unitaria** con la regla 12 del [[Álgebra de diagramas de bloques|álgebra de bloques]]: $G_{eq}=\dfrac{G}{1+G(H-1)}$ (f.15-16; $G(s)$ = FT de la trayectoria directa **ya reducida**).

Después de desaparecer el transitorio ($t\to\infty$) se usa el **teorema del valor final** (f.17-19):

$$\boxed{e_{ss}=\lim_{t\to\infty}e(t)=\lim_{s\to0}s\,E(s)=\lim_{s\to0}\frac{s\,R(s)}{1+G(s)}}$$

Conclusión (f.20-21): $e_{ss}$ depende de $\lim_{s\to0}G(s)$ — la **FT de lazo abierto** — y de la **entrada** $R(s)$. Por eso se **clasifica** a $G(s)$ por su **tipo** → [[Tipo de sistema y constantes de error]].

## Ejemplos de la cátedra (f.24-33)

| Sistema | Entrada | Resultado |
|---|---|---|
| **Tipo 0** | escalón | $e_{ss}=\dfrac{1}{1+K}$ (**error finito**) |
| **Tipo 1** | escalón | $e_{ss}=0$ |
| **Tipo 1** | rampa | $e_{ss}=\dfrac{1}{K}$ (**error finito**) |

> [!example] Verificación (tipo 1, rampa)
> $G=\dfrac{K}{s}$, $R=\dfrac{1}{s^2}$: $e_{ss}=\lim_{s\to0}\dfrac{s\cdot\frac{1}{s^2}}{1+\frac Ks}=\lim\dfrac{1}{s+K}=\dfrac1K$ ✓.

## Con perturbaciones

El análisis anterior es de **sistemas ideales**; en los reales hay perturbaciones → [[Error por perturbaciones]].

## 🔗 Relacionado
[[Respuesta transitoria y estable]] · [[Estabilidad de sistemas lineales]] · [[Acciones de control P, I y PID]]
