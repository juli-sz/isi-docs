---
tags: [pye-u7, muestras, poblacion-finita]
aliases: [Factor de corrección para poblaciones finitas, FCF, Muestreo sin reposición]
---
# 🧮 Muestreo sin reposición y factor de corrección

*(U7 p.5-6 y p.11; Apunte 2020 cap. 6.1 y ap. B.)* Caso **sin reposición** (población **finita**, p. ej. control de recepción de un lote): el universo se reduce con cada extracción.

> [!note] ¿Qué significa "población infinita"?
> En la práctica toda población es finita. "Infinita" es un **modelo**: extraer un elemento **no cambia** la probabilidad del siguiente. La cátedra lo usa para (1) el muestreo **con reposición** (devolvés el elemento, la población nunca se agota: "equivalente a una población de tamaño infinito", U7 p.4) y (2) un **lote muy grande** frente a la muestra ($n/N<0{,}05$). En ambos casos vale $\sigma/\sqrt n$ sin corregir.

## Qué cambia respecto del caso con reposición

| Concepto | Con reposición | Sin reposición |
|---|---|---|
| Muestras posibles | $N^n$ | $\binom{N}{n}$ |
| $E(\bar x)$ | $\mu$ | $\mu$ (**no cambia**) |
| $V(\bar x)$ | $\dfrac{\sigma^2}{n}$ | $\dfrac{\sigma^2}{n}\cdot\dfrac{N-n}{N-1}$ |
| $DS(\bar x)$ | $\dfrac{\sigma}{\sqrt n}$ | $\dfrac{\sigma}{\sqrt n}\sqrt{\dfrac{N-n}{N-1}}$ |

El **factor de corrección para poblaciones finitas (FCF)** es $\dfrac{N-n}{N-1}$ (la raíz en el desvío). Es **siempre $\le1$**, por lo que la varianza sin reposición es **menor**: las muestras sin reposición de lotes finitos son **más precisas**.

## Ejemplo: 10 muestras de $n=2$ (p.5)

Población $2{,}0;\ 2{,}5;\ 3{,}0;\ 3{,}5;\ 4{,}0$ ⟹ $\binom52=10$ muestras:

| $\bar x$ (mm) | 2,25 | 2,50 | 2,75 | 3,00 | 3,25 | 3,50 | 3,75 |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **Muestras** | 1 | 1 | 2 | 2 | 2 | 1 | 1 |

- $\mu_{\bar x}=3{,}00$ mm $=\mu$ ✓.
- $\sigma^2_{\bar x}=\dfrac{0{,}50}{2}\cdot\dfrac{5-2}{5-1}=0{,}25\cdot\dfrac34=\mathbf{0{,}1875}$ mm² (cálculo directo con las 10 medias: $\dfrac{1{,}875}{10}=0{,}1875$ ✓).

> [!warning] ⚠️ Cifra inconsistente en la presentación
> En p.5 la varianza de las 10 medias figura como "063" y en p.6 el resultado se escribe "$0{,}1875\approx0{,}2063$ ✓". El valor correcto es **0,1875** (el "0,2063" no sale de ningún cálculo). El apunte 2020 confirma el método con otra población (2, 3, 6, 8, 11): $\sigma^2=10{,}8$, $\sigma^2_{\bar x}=\frac{10{,}8}{2}\cdot\frac34=4{,}05$ ✓.

## ¿Cuándo omitir el FCF? (p.6 y p.11)

- **$n/N<0{,}05$** ⟹ $FCF\approx1$ y **se puede omitir** (diferencia menor al 2,5 %: $\sqrt{0{,}95}\approx0{,}975$).
- **$n/N\ge0{,}05$** ⟹ el factor es significativo y **debe incluirse**.
- En auditoría industrial el lote es finito: **verificar siempre $n/N$** antes de elegir la fórmula.
- Si $n=N$: $FCF=\dfrac{N-N}{N-1}=0$ ⟹ $V(\bar x)=0$ (la muestra es la población, $\bar x=\mu$ sin variación).

> [!example] Auditoría de lote de materia prima (p.6)
> $N=60$ cueros, $n=12$ sin reposición, $\sigma=1{,}8\ \%$ de humedad. ($n/N=0{,}20\ge0{,}05$ ⟹ **hay que corregir**.)
> $\sqrt{\dfrac{60-12}{60-1}}=\sqrt{0{,}814}\approx0{,}902$
> $\sigma_{\bar x}=\dfrac{1{,}8}{\sqrt{12}}\cdot0{,}902=0{,}520\cdot0{,}902\approx\mathbf{0{,}469\ \%}$ (sin FCF: $0{,}520\ \%$; la corrección lo reduce un **9,8 %**).

> [!example] Problema integrador (consigna 1, p.12)
> Espesor, $N=80$, $n=16$, $\sigma=0{,}6$ mm: $\dfrac n N=0{,}20\ge0{,}05$ ⟹ $\sigma_{\bar x}=\dfrac{0{,}6}{4}\sqrt{\dfrac{64}{79}}\approx0{,}135$ mm (sin FCF, $0{,}150$). Ver [[Problema integrador U7 - curtiembre]].

## 🔗 Relacionado
[[Distribución muestral de la media]] · [[Teorema central del límite]] · [[Tamaño de muestra para la media]] (fórmula con $N$ finito)
