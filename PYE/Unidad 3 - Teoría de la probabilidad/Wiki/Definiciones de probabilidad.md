---
tags: [pye-u3, definiciones, axiomas]
aliases: [Definición clásica, Definición frecuencial, Definición axiomática, Axiomas de Kolmogorov, Regla de Laplace]
---
# 📖 Definiciones de probabilidad

*(U3 p.6-8; Apunte 2020 §4.3 y §4.5; Para resolver ejercicios, TP5.)* Hay **tres** formas de definir la probabilidad en la presentación: la **clásica**, la **frecuencial** y la **axiomática**. Cada una se usa según **qué información** se tiene.

| Definición | Fórmula | Se usa cuando… | Exige |
|---|---|---|---|
| **Clásica** (Pascal, 1654) | $P(A)=\dfrac{h}{n}$ | se pueden **contar** casos favorables y posibles | **equiprobabilidad** |
| **Frecuencial** o estadística | $P(A)=\lim\limits_{n_i\to\infty}\dfrac{f_i}{n_i}$ | no se conoce la composición del universo; hay **registros** | **muchas** repeticiones |
| **Axiomática** (Kolmogorov, década de 1930) | 3 axiomas | se **demuestran** las reglas | — |

## Clásica (p.6)

$h$ = resultados **favorables** a $A$; $n$ = resultados **posibles** (todos igualmente posibles). Propiedades:

- $0\le P(A)\le1$.
- $P(A)=0$ ⟹ evento **imposible**; $P(A)=1$ ⟹ evento **seguro**.
- $P(A)+P(\bar A)=1$.

> [!example] Control de calidad (p.6)
> De 6 cueros, 2 tienen defecto: $P(D)=\tfrac26=\tfrac13\approx0{,}333$; $P(\bar D)=\tfrac46\approx0{,}667$; suma $=1$ ✔️.

## Frecuencial (p.7)

$f_i$ = veces que ocurrió $A$ en $n_i$ repeticiones: cuanto **mayor** $n_i$, **mejor** la estimación.

> [!example] Dos casos de la presentación (p.7)
> - **Bomba:** arrancó bien en 174 de 200 días → $P=\tfrac{174}{200}=0{,}87$.
> - **ERP:** 36 pedidos con error en 450 → $P=\tfrac{36}{450}=0{,}08$.

## Axiomática (p.7)

1. $P(A)\ge0$ para todo evento $A$.
2. $P(S)=1$.
3. Si $A$ y $B$ son **mutuamente excluyentes**: $P(A\cup B)=P(A)+P(B)$.

De estos tres axiomas se **deducen todas las reglas** de la unidad ([[Regla de la adición]], complemento, etc.).

> [!note] Una cuarta «definición» en el material de práctica
> *Para resolver ejercicios* agrega la **probabilidad personal (subjetiva)**: la valoración de un individuo según su experiencia. **No figura** en la presentación U3; sirve para entender, por ejemplo, las **probabilidades a priori** «subjetivas» del TP5 ej. 14 ([[Teorema de Bayes]]).

> [!tip] Cómo elegir (preguntas para razonar, p.8; respuestas propias)
> - **120 cueros con 15 defectuosos:** la clásica se puede aplicar ($P=15/120=0{,}125$) **solo si** cada cuero tiene la **misma** chance de ser elegido (equiprobabilidad, extracción al azar).
> - **Falla de una bomba:** no hay «casos posibles» enumerables → conviene la **frecuencial** (registro histórico).
> - **Compatibilidad con los axiomas:** las probabilidades clásica y frecuencial son **no negativas**, la del espacio completo da **1** y se **suman** para eventos excluyentes: cumplen los tres axiomas.

## 🔗 Relacionado
[[Experimento aleatorio y espacio muestral]] · [[Tipos de eventos]] · [[Regla de la adición]] · [[Preguntas PYE U3]]
