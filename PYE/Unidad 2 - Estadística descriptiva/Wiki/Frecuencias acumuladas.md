---
tags: [pye-u2, frecuencias, acumuladas]
aliases: [Frecuencia acumulada, Fi, Hi, Acumuladas crecientes y decrecientes]
---
# 📈 Frecuencias acumuladas

*(U2 p.4, p.6-10; apunte 2020 §2.1; pregunterio "Distribución de frecuencias" #3, #7, #8, #10; Cuestionario 2021 P7; Modelofinal cátedra.)*

## Definición

| Símbolo | Significado | Cálculo |
|---|---|---|
| $F_i$ | Frecuencia **acumulada**: cuántos datos hay **hasta** ese valor o intervalo | $F_i=F_{i-1}+f_i$ ($F_1=f_1$) |
| $H_i$ | Relativa acumulada | $H_i=F_i/n$ |
| $H_i\%$ | Relativa acumulada porcentual | $H_i\%=100\cdot F_i/n$ |

- El **último** $F_i$ es $n$ y el último $H_i\%$ es **100 %**.
- Responde "¿**qué porcentaje** de los datos es menor que...?".

## Dos sentidos (apunte 2020 y pregunterio)

| Tipo | Cuenta los datos | Se asocia a | Es |
|---|---|---|---|
| $F_i$ **creciente** (la habitual) | **menores o iguales** que un **límite superior** | $LS_i$ | **creciente** |
| $F_i(+)$ **decreciente** | **mayores o iguales** que un **límite inferior** | $LI_i$ | **decreciente** |

> [!question] Pregunterio
> - **#3:** una $F_i$ **creciente** indica cuántos valores son **menores o iguales que un límite superior** (c).
> - **#7:** una $F_i$ **decreciente** indica cuántos valores son **mayores o iguales que un límite inferior** (b).
> - **#10:** la mediana/cuartil con $F(-)\ge 3n/4$ identifica el intervalo del tercer cuartil (c).

## Ejemplo (caudal de pintura, n = 30; U2 p.9)

| $[L_i-L_s)$ | $f_i$ | $F_i$ | $H_i\%$ |
|---|:--:|:--:|:--:|
| 0,36 – 0,66 | 3 | 3 | 10 |
| 0,66 – 0,96 | 5 | 8 | 27 |
| 0,96 – 1,26 | 10 | 18 | **60** |
| 1,26 – 1,56 | 8 | 26 | 87 |
| 1,56 – 1,86 | 3 | 29 | 97 |
| 1,86 – 2,16 | 1 | 30 | 100 |

Lectura: el **60 %** de las mediciones es **menor que 1,26 l/min**; el **13 %** (100 − 87) es **mayor o igual que 1,56**.

> [!warning] ⚠️ Errores de lectura en la presentación
> - **p.9** dice que el 60 % "es mayor o igual que 0,96 y menor que 1,26": ese **60 % es $H_i\%$ (acumulado)**; el intervalo 0,96–1,26 contiene el **33 %** ($h_i\%$). Lo correcto: **60 % menor que 1,26**.
> - **p.10 (ojiva)** dice graficar $(L_i, F_i)$, pero $F_i$ cuenta los datos **menores que el límite superior**: el punto correcto es **$(L_s, F_i)$** (la propia lectura "60 % < 1,26" usa el $L_s$). Además p.9 define $F_i$ como "menores que", y el pregunterio como "menores **o iguales**": para variable continua es indistinto.

> [!tip] De la ojiva a la tabla
> En el problema integrador (Guía TP ISI 2025 y Modelofinal) se da la **ojiva** y se pide la **tabla**: leés $F_i$ en cada $L_s$ y obtenés $f_i=F_i-F_{i-1}$. Con las ojivas A y B se **comparan** las distribuciones leyendo qué porcentaje queda por debajo de una especificación.

## 🔗 Relacionado
[[Distribución de frecuencias]] · [[Gráficos de datos]] · [[Cuartiles, deciles y percentiles]] · [[Preguntas PYE U2]]
