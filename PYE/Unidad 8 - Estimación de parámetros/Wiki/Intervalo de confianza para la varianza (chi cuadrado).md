---
tags: [pye-u8, estimacion, intervalo-confianza, varianza, chi-cuadrado]
aliases: [IC varianza muestra pequeña, IC varianza chi cuadrado, Chi cuadrado]
---
# 🔶 Intervalo de confianza para la varianza (chi cuadrado)

*(U8 p.13-14 y Anexo 1 p.37-38; TP9 ej. 7f, 8; parcial 2021 práctico, preg. 3.)*

## La distribución $\chi^2$

Para muestra pequeña, $\dfrac{n\,S_x^2}{\sigma^2}=\dfrac{\sum(x_i-\bar x)^2}{\sigma^2}$ sigue una **$\chi^2$ con $\nu=n-1$** grados de libertad. Diferencias con Normal y $t$:

- **Solo valores positivos** ($\chi^2\ge0$, lógico porque $S_x^2\ge0$).
- **No es simétrica** (cola larga a la derecha) ⟹ el IC resultante es **asimétrico** respecto de $S_x^2$.

## Lectura de la tabla (p.13)

Se necesitan dos valores que dejan **colas iguales** de $\dfrac{1-NC}2$ cada una:

- $\chi_1^2$ (**menor**, cola izquierda): columna $\dfrac{1-NC}{2}$, fila $\nu$.
- $\chi_2^2$ (**mayor**, cola derecha): columna $\dfrac{1+NC}{2}$, fila $\nu$.

Colas iguales dan el **IC de mínima amplitud** (Anexo 1).

## Fórmula

$$P\!\left(\frac{n\,S_x^2}{\chi_2^2}\le\sigma^2\le\frac{n\,S_x^2}{\chi_1^2}\right)=NC$$

- Se divide $n\,S_x^2$ **por el mayor** $\chi^2$ para el **LI** y **por el menor** para el **LS**.
- **IC para $\sigma$:** raíz cuadrada de ambos límites.
- Equivalente con $S_c^2$: $n\,S_x^2=(n-1)S_c^2$.

## Ejemplo: fallas por cuero (Caso A, p.13-14)

$n=30,\ S_x^2=3{,}3433,\ \nu=29$ ⟹ $n\,S_x^2=30\cdot3{,}3433=100{,}30$.

| NC | $\chi_1^2$ | $\chi_2^2$ | $LI=100{,}30/\chi_2^2$ | $LS=100{,}30/\chi_1^2$ |
|:--:|:--:|:--:|:--:|:--:|
| 90 % | $\chi^2(29;0{,}05)=17{,}71$ | $\chi^2(29;0{,}95)=42{,}56$ | 2,3568 | 5,6636 |
| 95 % | $\chi^2(29;0{,}025)=16{,}05$ | $\chi^2(29;0{,}975)=45{,}72$ | 2,1939 | 6,2494 |

- $IC_{90\%}\ \sigma^2=[2{,}3568;\ 5{,}6636]$ fallas² ⟹ $IC_{90\%}\ \sigma=[1{,}535;\ 2{,}380]$ fallas.
- **Asimetría:** $S_x^2=3{,}3433$ está a $0{,}99$ del $LI$ y a $2{,}32$ del $LS$; el $LS$ es **2,4 veces** el $LI$.
- Pregunta p.14: si la especificación fuera $\sigma^2\le3{,}0$, el $LI=2{,}19$ (95 %) **<** 3 ⟹ el intervalo incluye 3: **indeterminado** (no se puede rechazar ni asegurar el cumplimiento).

> [!example] TP9 ej. 7f — $n=23,\ S_x^2=4{,}78$, NC 95 %, $\nu=22$
> $\chi_2^2=36{,}8;\ \chi_1^2=11$ ⟹ $LI=\dfrac{23\cdot4{,}78}{36{,}8}=2{,}99;\ LS=\dfrac{23\cdot4{,}78}{11}=9{,}99$ ⟹ $P(2{,}99\le\sigma^2\le9{,}99)=0{,}95$.

> [!example] Examen 2021 (práctico, preg. 3)
> $n=25$ (pequeña), $CV=38\ \%$, $\bar x=750\,000/25=30\,000$ (interpretando $750\,000$ como la suma de ingresos) ⟹ $S_x=11\,400$. Con $\nu=24$ ($\chi^2_{0,975}=39{,}36$; $\chi^2_{0,025}=12{,}40$; la Tabla N° 3 de la cátedra da 39,4 y 12,4): $\sigma\in\left[S_x\sqrt{\tfrac n{\chi_2^2}};\ S_x\sqrt{\tfrac n{\chi_1^2}}\right]\approx[9\,085;\ 16\,186]$ ⟹ la clave marca $[9\,080{,}86;\ 16\,186{,}91]$ (diferencia por redondeo de tabla).

> [!warning] ⚠️ Errores típicos
> - Invertir los $\chi^2$ (el **mayor** va en el **LI**).
> - Mezclar $\nu=n-1$ con $n$.
> - Esperar un intervalo simétrico alrededor de $S_x^2$.
> - Usar $n S_x^2$ con $S_c^2$ sin cambiar el factor ($(n-1)S_c^2$).

## 🔗 Relacionado
[[Intervalo de confianza para el desvío (muestra grande)]] · [[Varianza corregida]] · [[Intervalo de confianza para la media (muestra pequeña, t de Student)]] · [[Cuadro resumen de intervalos de confianza]]
