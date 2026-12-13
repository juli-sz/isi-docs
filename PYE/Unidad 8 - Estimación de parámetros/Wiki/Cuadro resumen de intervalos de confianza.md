---
tags: [pye-u8, estimacion, intervalo-confianza, resumen]
aliases: [Cuadro resumen de estimación, Cuándo usar z t o chi cuadrado, Resumen de intervalos de confianza]
---
# 🗂️ Cuadro resumen de intervalos de confianza

*(U8 p.27 "Resumen"; cuadro resumen, "fórmulas gigantes" y apunte 2020 de otros años.)* Es la nota para **decidir qué estadístico usar** en cada problema.

## 1. ¿Qué me piden estimar?

```mermaid
flowchart TD
    A[Parámetro a estimar] --> B{Qué es}
    B -->|Media mu| C{Tamaño de muestra}
    B -->|Varianza o desvío| D{Tamaño de muestra}
    B -->|Proporción p| P[Normal z con p-sombrero]
    C -->|grande| C1[z con Sx]
    C -->|pequeña| C2[t de Student, nu = n-1]
    D -->|grande| D1[z para sigma, luego se eleva al cuadrado]
    D -->|pequeña| D2[chi cuadrado, nu = n-1]
```

## 2. Cuadro de fórmulas

| Parámetro | Muestra | Estadístico | **IC** | Error (semiancho) | **Tamaño de muestra** |
|---|---|:--:|---|---|---|
| **$\mu$** | **grande** ($n\ge30$) | **z** (Normal) | $\bar x\pm z_1\dfrac{S_x}{\sqrt n}$ | $z_1\dfrac{S_x}{\sqrt n}$ | $n=\dfrac{z_1^2\sigma^2}{d^2}$ (inf.) · $\dfrac{z_1^2\sigma^2N}{d^2(N-1)+z_1^2\sigma^2}$ (fin.) |
| **$\mu$** | **pequeña** ($n<30$) | **t** de Student, $\nu=n-1$ | $\bar x\pm t_1\dfrac{S_x}{\sqrt{n-1}}$ $=\bar x\pm t_1\dfrac{S_c}{\sqrt n}$ | $t_1\dfrac{S_x}{\sqrt{n-1}}$ | ídem (la cátedra usa la fórmula con $z$) |
| **$\sigma$** | **grande** | **z** (Normal) | $S_x\pm z_1\dfrac{S_x}{\sqrt{2n}}$ | $z_1\dfrac{S_x}{\sqrt{2n}}$ | — |
| **$\sigma^2$** | **grande** | **z** | elevar al cuadrado los límites del IC de $\sigma$ | — | — |
| **$\sigma^2$** | **pequeña** | **$\chi^2$**, $\nu=n-1$ | $\left[\dfrac{n S_x^2}{\chi_2^2};\ \dfrac{n S_x^2}{\chi_1^2}\right]$ | **no simétrico** | — |
| **$\sigma$** | pequeña | $\chi^2$ | raíz cuadrada de los límites del IC de $\sigma^2$ | — | — |
| **$p$** | $n\hat p\ge5$ y $n\hat q\ge5$ | **z** | $\hat p\pm z_1\sqrt{\dfrac{\hat p\hat q}{n}}$ | $z_1\sqrt{\dfrac{\hat p\hat q}{n}}$ | $n=\dfrac{z_1^2\hat p\hat q}{d^2}$ ó $\dfrac{z_1^2\,0{,}25}{d^2}$ |

Si $\sigma$ es **conocida**, el IC de $\mu$ es $\bar x\pm z_1\dfrac{\sigma}{\sqrt n}$ (cuadro de otros años, tanto para muestra grande como pequeña).

## 3. Valores críticos a mano

| | 90 % | 95 % | 99 % |
|---|:--:|:--:|:--:|
| **$z_1$** | 1,645 | 1,96 | 2,58 |
| **$t_1$, $\nu=29$** | 1,699 | 2,045 | 2,756 |
| **Colas $\chi^2$ ($\nu=29$)** | $\chi^2_{0,05}=17{,}71$; $\chi^2_{0,95}=42{,}56$ | $\chi^2_{0,025}=16{,}05$; $\chi^2_{0,975}=45{,}72$ | — |

Las colas de $\chi^2$ se buscan en $\dfrac{1-NC}2$ y $\dfrac{1+NC}2$.

## 3 bis. Tablas de la cátedra ([[PYE/Fuentes/Tablas estadisticas.pdf]])

- **Tabla N° 1:** áreas bajo la normal estándar (de 0 a $z$).
- **Tabla N° 2 (t de Student):** columnas por **NC** (0,99 · 0,98 · 0,95 · 0,90 …), filas por $\nu$ (1 a 30, luego 40, 60, 120, $\infty$), valores a 2 decimales (ej. $\nu=22$, NC 0,99: 2,82; $\nu=16$: 2,92; $\nu=24$, NC 0,95: 2,06; $\nu=19$: 2,09).
- **Tabla N° 3 ($\chi^2$):** columnas por percentil (0,995 … 0,005); para un NC se usan los percentiles $\frac{1+NC}{2}$ y $\frac{1-NC}{2}$ (ej. $\nu=24$: 36,4 y 13,8 para NC 90 %; $\nu=19$: 30,1 y 10,1; $\nu=22$, NC 95 %: 36,8 y 11,0).
- El **cuadro de fórmulas** oficial está en [[Tablas-Unidad 7 y 8.pdf]] (mismo contenido que el de esta nota; ⚠️ rotula los dos tamaños de muestra como "Con reposición": el segundo (con $N$) es **sin reposición / población finita**).

## 4. Reglas prácticas

- **Corrección:** $n<30$ (pequeña) ⟹ usar $S_c^2$ o dividir por $\sqrt{n-1}$ con $S_x$; $n$ grande ⟹ $S_x^2\approx\sigma^2$.
- **Mayor NC ⟹ intervalo más ancho (menos precisión).** Mayor $n$ ⟹ intervalo más angosto.
- **$t$ vs $z$:** $t_1>z_1$ para el mismo NC; con $\nu\ge30$, $t_1\approx z_1$.
- **$\chi^2$:** IC asimétrico; el **mayor** $\chi^2$ va en el **LI**.
- **$n$:** variabilidad (directo), confianza (directo), tolerancia (inverso); redondear **hacia arriba**.
- **Decisión:** el proceso es **NO CONFORME** solo si **todo** el IC queda fuera de la especificación; si el IC la cruza ⟹ **INDETERMINADO** ⟹ ampliar $n$.

> [!warning] ⚠️ Umbral de "muestra grande"
> La presentación (p.27) escribe "$n\ge30$ grande / $n<30$ pequeña" para $\mu$, pero "$n\le30$ pequeña" para $\sigma^2$; el Anexo y el apunte 2020 dicen "$n>30$ grande / $n\le30$ pequeña". Los ejemplos con $n=30$ se tratan de las dos formas (caso A: pequeña; caso B: grande). Ver [[Varianza corregida]].

## 🔗 Relacionado
[[Intervalo de confianza para la media (muestra grande)]] · [[Intervalo de confianza para la media (muestra pequeña, t de Student)]] · [[Intervalo de confianza para el desvío (muestra grande)]] · [[Intervalo de confianza para la varianza (chi cuadrado)]] · [[Intervalo de confianza para la proporción]] · [[Tamaño de muestra para la media]] · [[Tamaño de muestra para la proporción]]
