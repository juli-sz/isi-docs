---
tags: [pye-u1, tamano-de-muestra, muestra-piloto]
aliases: [Tamaño de muestra, Muestra piloto, Tolerancia]
---
# 📏 Tamaño de muestra y muestra piloto

*(U1 p.5; apunte 2020 §1.2 (pp.5-6); pregunterio muestreo #5, #6, #8; recuperatorio 3er parcial teoría; U8 §9 para la fórmula.)*

## De qué depende **n**

Decidir cuántas unidades medir es una decisión técnica que depende de **tres factores**:

| Factor | Efecto sobre n | Relación | Ejemplo (curtiembre) |
|---|---|---|---|
| **Variabilidad** de la población | Más variabilidad → **más** muestra | **Directa** | Cueros de proveedores con espesores muy distintos → más mediciones |
| **Tamaño de la población** N | A mayor N crece n, **pero no en la misma proporción** | Directa (no proporcional) | Con N = 1200 y variabilidad baja, n = 50-80 puede alcanzar |
| **Margen de error (tolerancia)** | Menos error exigido → **más** muestra | **Inversa** | ±0,1 mm exige más muestra que ±0,5 mm |

> [!important] Regla general (p.5)
> **n aumenta** cuando (1) **disminuye el error aceptado** y (2) **aumenta la variabilidad** de la población. Con **error cero** habría que medir **toda** la población: eso es un **censo**.

- El dato de **tolerancia** suele darse como **porcentaje de la media**.
- Si todos los elementos fueran iguales, **uno solo** alcanzaría (apunte 2020).
- De los tres factores, la **variabilidad** suele ser **desconocida de antemano** → se la estima con una **muestra piloto**.

## Muestra piloto (apunte 2020, pp.5-6)

Muestra **inicial** de tamaño arbitrario pero razonable, $n_h$, elegida con criterio **probabilístico**, que da una **primera aproximación de la variabilidad**. Con ese valor se calcula **n** y se compara:

| Caso | Decisión |
|:--:|---|
| $n_h < n$ | Se **aumenta** $n_h$ hasta llegar a $n$ |
| $n_h = n$ | Se **mantiene** |
| $n_h > n$ | Se **mantiene** |

## La fórmula (se ve en U8)

El cálculo exacto se desarrolla en la unidad de estimación (U8 §9): con $z$ la confianza, $\sigma^2$ la variancia (se reemplaza por $S_x^2$ de una **muestra piloto** o estudio previo) y $d$ la **tolerancia**:

$$n=\frac{z^2\sigma^2}{d^2}\quad(\text{población infinita})\qquad n=\frac{z^2\sigma^2N}{d^2(N-1)+z^2\sigma^2}\quad(\text{población finita } N)$$

> [!example] Efecto de la tolerancia (U8 §9.2, p.15)
> Con $S_x^2=0{,}1775\ (\text{l/min})^2$ y $z=1{,}96$: $d=0{,}10\Rightarrow n=69$; $d=0{,}05\Rightarrow n=273$; $d=0{,}15\Rightarrow n=31$. **Reducir $d$ a la mitad cuadruplica $n$** (relación inversa).

## Pregunterio (respuestas)

| Pregunta | Respuesta |
|---|---|
| Influencia de la **variabilidad** en n | **Directa** (b) |
| Influencia del **error tolerado** en n | **Inversa** (c) |
| Una **muestra piloto** sirve para | **Obtener información desconocida que permita calcular n** (a) |
| Si **aumenta el CV** de la variable (media constante) | **n aumenta** (recuperatorio 3er parcial, respuesta c) |

## 🔗 Relacionado
[[Población y muestra]] · [[Muestreo probabilístico]] · [[Coeficiente de variación]] · [[Preguntas PYE U1]]
