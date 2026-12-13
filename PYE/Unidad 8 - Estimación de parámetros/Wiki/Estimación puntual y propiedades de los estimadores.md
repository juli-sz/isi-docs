---
tags: [pye-u8, estimacion, estimador]
aliases: [Estimación puntual, Estimador insesgado, Insesgadez, Eficiencia de un estimador]
---
# 🎯 Estimación puntual y propiedades de los estimadores

*(U8 p.2-5 y Anexo 1 p.31-33; TP9 ej. 1, 7; parcial teórico 2021, preg. 2 y 9.)*

## Estadísticas vs. parámetros (p.3)

| | En la muestra | En la población |
|---|---|---|
| Nombre | **Estadísticas** | **Parámetros** |
| Símbolos | $\bar x,\ Me,\ Mo,\ S_x^2,\ S_x$ | $\mu,\ \sigma^2,\ \sigma$ |
| Característica | **Conocidos, variables** | **Desconocidos, fijos** |
| Función | Son **estimadores** | Deben ser **estimados** |

Notación de estimador ("sombrerito"): $\hat\mu=\bar x$ se lee "mu estimado".

## Dos tipos de estimación (p.3)

- **Puntual:** se asigna **un único valor** muestral al parámetro (ej. $\hat\mu=\bar x=3{,}70$ fallas). Simple, pero **no indica la precisión**.
- **Por intervalos de confianza:** se construye un rango $[LI;\ LS]$ que contiene al parámetro con una probabilidad fija, el **nivel de confianza NC**. Más informativa y útil para decidir → [[Cuadro resumen de intervalos de confianza]].

> [!tip] Pregunta de examen (final cátedra)
> "¿Cómo estimar el promedio del rendimiento de los lotes?": con **estimación puntual** ($\hat\mu=\bar x$) y con **estimación por intervalo de confianza** ($\bar x\pm$ error), según el tamaño de muestra.

## Insesgadez (p.4)

Un estimador es **insesgado (no viciado)** cuando $E(\text{estimador})=\text{parámetro}$.

| Estimador | ¿Insesgado? |
|---|---|
| $\bar x$ | **Sí**: $E(\bar x)=\mu$ (demostrado en U7, conclusión 4) |
| $S_x^2$ | **No**: $E(S_x^2)=\sigma^2\dfrac{n-1}{n}$, **subestima** $\sigma^2$ |
| $S_c^2=S_x^2\dfrac{n}{n-1}$ | **Sí**: $E(S_c^2)=\sigma^2$ → [[Varianza corregida]] |
| $Me,\ Mo$ | **Sesgados** de $\mu$ (salvo distribuciones simétricas) |
| $\hat p=x/n$ | **Sí**: $E(\hat p)=p$ → [[Intervalo de confianza para la proporción]] |

Demostración de $E(\bar x)$ (Anexo 1): $E(\bar x)=E\!\left(\frac{\sum x_i}{n}\right)=\frac1n\sum E(x_i)=\frac{n\mu}{n}=\mu$.

## Eficiencia (parcial 2021)

Si dos estimadores **A y B son insesgados**, **A es más eficiente que B si la variabilidad de A es menor** que la de B.

> [!example] Pregunta de examen
> "$S_x^2$ estima a $\sigma_x^2$. ¿Cómo es esa estimación frente a la de $S_c^2$?" → **Menor** (porque $S_c^2=S_x^2\,n/(n-1)>S_x^2$).

> [!example] TP9 ej. 1 — muestra de 5 tiempos (µs): 6,32 · 6,33 · 6,36 · 6,37 · 6,37
> a) $\hat\mu=\bar x=\dfrac{31{,}75}{5}=6{,}35$ (insesgada). b) Viciadas: $Me=6{,}36$; $Mo=6{,}37$. c) $S_x^2=0{,}00044$. d) $S_c^2=0{,}00044\cdot\dfrac54=0{,}00055$.

> [!example] Problemas A y B de la presentación (p.2 y p.4-5)
> **A** (fallas por cuero, $n=30$): $\hat\mu=\bar x=3{,}70$; $\hat\sigma^2=S_c^2=3{,}4586$; $\hat\sigma=S_c=1{,}8597$ fallas. **B** (caudal, $n=30$ "grande"): $\hat\mu=1{,}1263$ l/min; $\hat\sigma^2=S_x^2=0{,}1775$; $\hat\sigma=0{,}4213$ l/min (sin corrección).

## 🔗 Relacionado
[[Varianza corregida]] · [[Error estándar, confianza y precisión]] · [[Distribución muestral de la media]] · [[Cuadro resumen de intervalos de confianza]]
