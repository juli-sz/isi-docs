---
tags: [pye-u8, estimacion, intervalo-confianza, proporcion]
aliases: [IC proporción, Proporción muestral, Estimador de la proporción]
---
# 🎲 Intervalo de confianza para la proporción

*(U8 p.18-22; cuadro resumen y fórmulas de otros años.)*

## Proporción poblacional $p$ y su estimador (p.18)

Variable **dicotómica** (defectuoso/ok, falla/arranca). $p$ = fracción de la **población** con la característica: parámetro **fijo, desconocido**, $0\le p\le1$; $q=1-p$.

$$\hat p=\frac xn\quad(x=\text{elementos con la característica}),\qquad\hat q=1-\hat p$$

| Propiedad | Valor |
|---|---|
| Insesgado | $E(\hat p)=p$ |
| Varianza | $V(\hat p)=\dfrac{p\,q}{n}$ (baja al crecer $n$) |
| **Error estándar** | $\sqrt{\dfrac{p\,q}{n}}$ |

## Fórmula del IC (p.19)

Como $p$ es desconocido, el error estándar se estima con $\hat p$:

$$IC:\ \hat p\pm z_1\sqrt{\frac{\hat p\,\hat q}{n}}\qquad P\!\left(\hat p-z_1\sqrt{\tfrac{\hat p\hat q}{n}}\le p\le\hat p+z_1\sqrt{\tfrac{\hat p\hat q}{n}}\right)=NC$$

**Condición de normalidad:** $n\hat p\ge5$ y $n\hat q\ge5$. Se usa **Normal $z$** (no $t$): $\hat p$ es aproximadamente Normal por el TCL. Mismo esquema simétrico que el IC de la media.

## Ejemplo: tasa de defectos (p.19-20)

Muestra $n=200$ cueros; $x=34$ con defecto. Contrato: $p\le0{,}15$.

- $\hat p=\dfrac{34}{200}=0{,}17$ (17 %); $\hat q=0{,}83$. Condiciones: $n\hat p=34\ge5$ ✓, $n\hat q=166\ge5$ ✓.
- Error estándar: $\sqrt{\dfrac{0{,}17\cdot0{,}83}{200}}=\sqrt{0{,}000706}=0{,}0266$.

| NC | $z_1$ | IC |
|:--:|:--:|:--:|
| 90 % | 1,645 | $[0{,}1263;\ 0{,}2137]$ = [12,63 %; 21,37 %] |
| 95 % | 1,96 | $[0{,}1179;\ 0{,}2221]$ = [11,79 %; 22,21 %] |
| 99 % | 2,58 | $[0{,}1015;\ 0{,}2385]$ = [10,15 %; 23,85 %] |

> [!tip] Decisión de ingeniería
> El **15 % queda dentro** del IC (a 90 % y a 95 %): resultado **indeterminado**; no se puede afirmar $p\le15\ \%$ ni $p>15\ \%$. Solución: **ampliar la muestra** → [[Tamaño de muestra para la proporción]] ($n=217$ para $d=0{,}05$).

## Preguntas para razonar (p.21)

- Con 17 defectuosos en vez de 34 ($\hat p=0{,}085$): el error baja ($\hat p\hat q$ menor) ⟹ IC **más estrecho**.
- ¿Por qué no $t$? Porque la variable subyacente es **binomial** ⟹ se aproxima por la **Normal**; la $t$ es para la media con $\sigma$ desconocida.
- El LI **podría ser negativo** con $\hat p$ chico y $n$ chico: en ese caso se trunca en 0 o se revisa la condición $n\hat p\ge5$.
- $\hat p\hat q$ es **máximo en $\hat p=0{,}5$** (maximiza el error estándar); implica diseño conservador del muestreo.

> [!warning] ⚠️ Referencias cruzadas
> p.21 dice "Ver sección 5 para el cálculo de cuántos cueros adicionales inspeccionar": en realidad es el apartado **10.4** (p.21), pues el índice de la presentación salta de 4 a 6.

## 🔗 Relacionado
[[Tamaño de muestra para la proporción]] · [[Intervalo de confianza para la media (muestra grande)]] · [[Cuadro resumen de intervalos de confianza]] · [[Estimación puntual y propiedades de los estimadores]]
