---
tags: [pye-u4, esperanza, decision, ejercicio-tipo]
aliases: [Criterio de la esperanza, Esperanza de ganancia, ¿Le conviene arriesgarse?]
---
# ⚖️ Decisiones con esperanza matemática

*(U4 p.14 y p.16-17; TP6 ej. 5 y 6; Para resolver ejercicios, TP.6.)* Se usa la [[Esperanza matemática]] para **decidir bajo incertidumbre**: se calcula el **valor esperado** (ganancia, puntaje, fallas) y se **compara con un criterio** (cero, un mínimo, una especificación).

## Método

1. Definir la variable $X$ (ganancia en pesos, puntaje, fallas por turno…) y sus **valores posibles**.
2. Asignar las **probabilidades** (que sumen 1: condición de cierre, [[Distribución de probabilidad discreta]]).
3. Calcular $E(x)=\sum x_i\,p_i$.
4. **Comparar** con el criterio y **concluir** en palabras del problema.

## Ejemplos

> [!example] ¿Le conviene presentarse al examen? (U4 p.16-17; también en *Para resolver ejercicios*)
> Examen de 15 bolillas: el técnico conoce **5** temas perfectamente (10 puntos), **4** bien (6), **3** parcialmente (4) y **3** no los conoce (1). Se aprueba con **$\ge6$**.
>
> | Calificación $x_i$ | $p_i$ | $x_ip_i$ |
> |:--:|:--:|:--:|
> | 10 | 5/15 | 50/15 |
> | 6 | 4/15 | 24/15 |
> | 4 | 3/15 | 12/15 |
> | 1 | 3/15 | 3/15 |
> | **Σ** | 15/15 = 1 | **89/15** |
>
> $E(x)=\tfrac{89}{15}\approx5{,}93<6$ ⟹ **estadísticamente no le conviene presentarse** con esa preparación.
> ⚠️ El criterio de la cátedra compara la **esperanza** con el mínimo. Ojo: no es lo mismo que la **probabilidad de aprobar**, que acá es $P(X\ge6)=\tfrac{5+4}{15}=0{,}60$; el promedio esperado cae bajo 6 por el peso de la nota 1.

> [!example] Inversor arriesgado (TP6 ej. 5)
> Gana 300 pesos con $p=0{,}4$ o pierde 100 pesos con $p=0{,}6$:
> $E(x)=300\cdot0{,}4+(-100)\cdot0{,}6=120-60=\mathbf{60}>0$ ⟹ **le conviene arriesgarse** (en promedio gana **60 pesos**).

> [!example] Vendedor de paraguas (TP6 ej. 6)
> Día lluvioso: gana 30 pesos ($p=0{,}30$); no lluvioso: pierde 6 pesos ($p=0{,}70$):
> $E(x)=30\cdot0{,}30+(-6)\cdot0{,}70=9-4{,}2=\mathbf{4{,}80}$ pesos por día.

> [!example] Especificaciones de ingeniería (U4 p.14)
> Comparar $E$ con el límite del contrato: $E(\text{defectos})=1{,}00$ vs. máximo 0,80 → **fuera de especificación**; $E(\text{errores ERP})=0{,}75$ vs. SLA de 1 → **cumple**.

> [!warning] La esperanza no mide el riesgo
> $E$ es un **promedio a largo plazo**; dos opciones con la misma esperanza pueden tener **riesgos** muy distintos. Por eso se la acompaña con la dispersión ([[Varianza de una variable aleatoria]]): el IQ de la presentación tiene $E=1$ y $DS=1$ (CV 100 %), un proceso **muy variable**.

## 🔗 Relacionado
[[Esperanza matemática]] · [[Varianza de una variable aleatoria]] · [[Propiedades de la esperanza y la varianza]] · [[Preguntas PYE U4]]
