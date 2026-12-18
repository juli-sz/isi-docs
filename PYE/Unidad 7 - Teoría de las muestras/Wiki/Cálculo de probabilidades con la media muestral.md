---
tags: [pye-u7, muestras, probabilidad]
aliases: [Probabilidades con la media muestral, Estandarización de la media muestral]
---
# 🎯 Cálculo de probabilidades con la media muestral

*(U7 p.4, 9-10 y 12-13.)* Procedimiento para resolver cualquier "¿cuál es la probabilidad de que la media de la muestra…?".

## Receta

1. **Identificar** $\mu,\ \sigma$ (de la población) y $n$ (y $N$ si es sin reposición).
2. **Decidir la fórmula del error estándar**:
   - **con reposición**, **o** población infinita, **o** sin reposición pero con $n/N<0{,}05$ (basta que se cumpla **una**): $\sigma_{\bar x}=\sigma/\sqrt n$;
   - **sin reposición Y** $n/N\ge0{,}05$ (las dos a la vez): $\sigma_{\bar x}=\dfrac{\sigma}{\sqrt n}\sqrt{\dfrac{N-n}{N-1}}$.
   - Es decir: con reposición nunca se corrige; sin reposición se calcula $n/N$ y se corrige solo si da $\ge0{,}05$ ([[Muestreo sin reposición y factor de corrección]]).
3. **Justificar la Normal** (TCL): variable original normal, o $n\ge30$ → $\bar x\sim N(\mu;\sigma^2_{\bar x})$.
4. **Estandarizar**: $z=\dfrac{\bar x-\mu}{\sigma_{\bar x}}$.
5. **Buscar** en la tabla normal ([[PYE/Fuentes/Tablas estadisticas.pdf|Tabla N° 1]]) $P(0\le Z\le z)$ (tabla de áreas desde 0) y combinar con la simetría ($0{,}50$ a cada lado de la media).

## Ejemplos del material

> [!example] Espesor, $n=4$ (p.4)
> $\mu=3{,}0$, $\sigma=0{,}707$ ⟹ $\sigma_{\bar x}=0{,}354$. $P(2{,}5\le\bar x\le3{,}5)$: $z=\pm\dfrac{0{,}5}{0{,}354}=\pm1{,}41$ ⟹ $2\cdot0{,}4207=\mathbf{0{,}8414}$. El 84,1 % de las medias horarias cae en el rango si el proceso está bajo control; una media fuera es **señal de alerta**.

> [!example] Tanino, $n=36$ (p.9)
> $P(\bar x<11{,}5)=0{,}50-0{,}3849=\mathbf{0{,}1151}$ → ver [[Teorema central del límite]].

> [!example] Tiempo entre fallas, $n=40$ (p.9-10)
> $P(\bar x>100)=0{,}50-0{,}4429=\mathbf{0{,}0571}$.

## Interpretación para control de calidad

- Si el proceso está **bajo control**, la probabilidad de que $\bar x$ caiga **fuera** de un rango es pequeña; observar un valor extremo es **señal de alerta** (p.4 y p.8).
- Lo mismo para $S_x$ con $z=\dfrac{S_x-\sigma}{\sigma/\sqrt{2n}}$ → [[Distribución muestral de la varianza y del desvío]].

> [!tip] Cuidados típicos
> - Con **una** media muestral se divide por $\sigma/\sqrt n$, **no** por $\sigma$ (eso es para un elemento individual, U5-6).
> - Verificar $n/N$ antes de olvidar el FCF.
> - Redondear $z$ a 2 decimales para entrar a la tabla (como hace la cátedra).

## 🔗 Relacionado
[[Distribución muestral de la media]] · [[Muestreo sin reposición y factor de corrección]] · [[Teorema central del límite]] · [[Problema integrador U7 - curtiembre]]
