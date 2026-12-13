---
tags: [pye-u8, estimacion, tamano-de-muestra, proporcion]
aliases: [Tamaño de muestra proporción, n para estimar p]
---
# 📦 Tamaño de muestra para la proporción

*(U8 p.21-22.)* Igual que para la media: se despeja $n$ del error máximo $d=z_1\sqrt{\dfrac{\hat p\hat q}{n}}$.

## Fórmulas

| Situación | Fórmula |
|---|---|
| $\hat p$ **conocido** (muestra piloto / turno anterior) | $$n=\frac{z_1^2\,\hat p\,\hat q}{d^2}$$ |
| $p$ **desconocido** (sin información previa) | $$n=\frac{z_1^2\cdot0{,}25}{d^2}\quad(p=q=0{,}5\ \text{maximiza } p\,q=0{,}25)$$ |

- **Siempre se redondea hacia arriba.**
- $d$ = máxima diferencia admisible entre $\hat p$ y $p$ (en proporción, p. ej. 0,05 = 5 puntos porcentuales).
- El caso $p=0{,}5$ es el **conservador**: da el $n$ **máximo**.
- La presentación no da fórmula para población finita en proporciones.

## Ejemplo: ¿cuántos cueros inspeccionar? (p.22; $\hat p=0{,}17$, NC 95 %)

| Caso | Cálculo | $n$ |
|---|---|:--:|
| a) $d=0{,}05$ | $\dfrac{1{,}96^2\cdot0{,}17\cdot0{,}83}{0{,}05^2}=\dfrac{3{,}8416\cdot0{,}1411}{0{,}0025}$ | **217** |
| b) $d=0{,}03$ | $\dfrac{3{,}8416\cdot0{,}1411}{0{,}0009}$ | **603** |
| c) $p$ desconocido, $d=0{,}05$ | $\dfrac{3{,}8416\cdot0{,}25}{0{,}0025}$ | **385** |

- Con $\hat p$ conocido se ahorra un **43 %** de inspecciones respecto del caso conservador ($1-217/385$).
- Con $d=0{,}05$ y la información del turno anterior, el nuevo lote debe inspeccionarse con $n=217$ para decidir sobre el requisito de **$p\le15\ \%$**.
- Reducir $d$ de 0,05 a 0,03 casi triplica $n$ (de 217 a 603): ($d^2$ en el denominador).

## 🔗 Relacionado
[[Intervalo de confianza para la proporción]] · [[Tamaño de muestra para la media]] · [[Cuadro resumen de intervalos de confianza]]
