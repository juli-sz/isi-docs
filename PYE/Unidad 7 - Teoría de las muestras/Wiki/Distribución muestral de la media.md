---
tags: [pye-u7, muestras, media-muestral]
aliases: [Distribución muestral de las medias, Error estándar de la media, Muestreo con reposición]
---
# 📊 Distribución muestral de la media

*(U7 p.2-4 y p.11; Apunte 2020 cap. 6.1.)* Caso **con reposición** (o **población infinita**): extraer un elemento no cambia las probabilidades del siguiente.

## Parámetros de $\bar x$

$$E(\bar x)=\mu_{\bar x}=\mu\qquad V(\bar x)=\sigma^2_{\bar x}=\frac{\sigma^2}{n}\qquad DS(\bar x)=\sigma_{\bar x}=\frac{\sigma}{\sqrt n}$$

- **Error estándar de la media** = $\sigma_{\bar x}=\sigma/\sqrt n$ (desvío estándar de $\bar x$).
- **La esperanza no depende de $n$**; solo baja la dispersión.
- **Para reducir el error a la mitad hay que cuadruplicar $n$** (la dispersión cae con $\sqrt n$).

## Ejemplo completo: 25 muestras de $n=2$ (p.3)

Con $\mu=3{,}00$ y $\sigma^2=0{,}50$ se arma el cuadro de las $5^2=25$ muestras con reposición. Contando sus medias (valores derivados del cuadro de p.3):

| $\bar x$ (mm) | 2,00 | 2,25 | 2,50 | 2,75 | 3,00 | 3,25 | 3,50 | 3,75 | 4,00 |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **Muestras** | 1 | 2 | 3 | 4 | 5 | 4 | 3 | 2 | 1 |

- $\mu_{\bar x}=\dfrac{\sum\bar x_i}{25}=3{,}00$ mm $=\mu$ ✓ (conclusión 4).
- $\sigma^2_{\bar x}=\dfrac{\sum(\bar x_i-3)^2}{25}=0{,}25$ mm² $=\dfrac{0{,}50}{2}$ ✓ (conclusión 5).
- $\sigma_{\bar x}=0{,}707/\sqrt2\approx0{,}50$ mm: las medias de $n=2$ oscilan **±0,50 mm** alrededor de 3,00.

> [!example] Efecto de $n$ (p.4)
> Con $\sigma=0{,}707$: $n=2\Rightarrow0{,}50$ mm · $n=4\Rightarrow\dfrac{0{,}707}{2}\approx0{,}354$ mm · duplicar $n$ **no** divide el error por 2 sino por $\sqrt2$.
> Preguntas de p.8: de $n=4$ a $n=16$ el error se reduce **a la mitad** (factor $1/2$); de $n=4$ a $n=100$, **a la quinta parte** ($1/5$).

## Esperanza y varianza de $\bar x$ frente a $x_i$

- $E(\bar x)=E(x_i)=\mu$ siempre.
- $V(\bar x)<V(x_i)$ **tanto con como sin reposición** (preguntero: recuperatorio teoría).

> [!example] Pregunta de examen
> Población con $\mu=28$, muestras de $n=4$ con reposición y $\sigma^2=49$ → $\sigma_{\bar x}=\sqrt{49/4}=\mathbf{3{,}5}$.
> Población de 900, $n=40$ con reposición y $V(\bar x)=16{,}2$ → $\sigma^2=16{,}2\cdot40=\mathbf{648}$.

## 🔗 Relacionado
[[Conceptos de la teoría de las muestras]] · [[Muestreo sin reposición y factor de corrección]] · [[Teorema central del límite]] · [[Cálculo de probabilidades con la media muestral]] · [[Error estándar, confianza y precisión]]
