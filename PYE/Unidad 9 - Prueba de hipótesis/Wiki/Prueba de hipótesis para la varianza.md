---
tags: [pye-u9, hipotesis, varianza]
aliases: [Prueba para la varianza, Prueba para el desvío, Test chi cuadrado para la varianza, Prueba de hipótesis para el desvío estándar]
---
# 📐 Prueba de hipótesis para la varianza

*(U9 p.11-12, p.20; TP10-5 y 6; Apunte 2020 pp.152-154.)*

Sigue **exactamente los mismos 6 pasos**; cambian el **estadístico** y la **distribución de referencia** ([[Pasos del test de hipótesis]]).

## Estadísticos de prueba

| Muestra | Parámetro | Estadístico | Distribución |
|---|---|---|---|
| **Grande** ($n\ge30$) | desvío $\sigma$ | $\displaystyle z_1=\frac{S_x-\sigma_0}{\sigma_0/\sqrt{2n}}$ | **Normal $Z$** |
| **Pequeña** ($n<30$) | varianza $\sigma^2$ | $\displaystyle \chi_1^2=\frac{n\,S_x^2}{\sigma_0^2}$ | **Chi-cuadrado**, $\nu=n-1$ |

- $\sigma_0$ = desvío supuesto en $H_0$; $S_x$ = desvío muestral. Si $H_0$ da el **desvío** y se usa $\chi^2$, **elevar al cuadrado**: $\sigma_0^2$.
- El denominador $\sigma_0/\sqrt{2n}$ es el **error estándar del desvío muestral** (U7).
- La **$\chi^2$ es asimétrica y solo toma valores positivos**; el crítico sale de la tabla con $\nu=n-1$ (p.12).
- Como en la media, $S_x^2$ lleva **divisor $n$**: $n\,S_x^2=(n-1)\,S_c^2$, o sea $\chi_1^2=\dfrac{(n-1)S_c^2}{\sigma_0^2}$ ([[Prueba de hipótesis para la media]]).

> [!question] ¿Por qué Normal para la varianza con $n$ grande? (pregunta 1 de p.12)
> Porque, al crecer $\nu$, la **$\chi^2$ se aproxima a la Normal** (propiedad asintótica): el desvío muestral $S_x$ tiene distribución aproximadamente normal con error estándar $\sigma/\sqrt{2n}$.

## Regiones de rechazo (valores de la tabla $\chi^2$)

| $H_1$ | Rechazar si… | Valor crítico |
|---|---|---|
| $\sigma^2>\sigma_0^2$ (derecha) | $\chi_1^2\ge\chi_c^2$ | $\chi^2(\nu;\,1-\alpha)$ → **área $\alpha$ a la derecha** |
| $\sigma^2<\sigma_0^2$ (izquierda) | $\chi_1^2\le\chi_c^2$ | $\chi^2(\nu;\,\alpha)$ → **área $\alpha$ a la izquierda** |
| $\sigma^2\neq\sigma_0^2$ (bilateral) | $\chi_1^2\le\chi^2(\nu;\,\alpha/2)$ **o** $\chi_1^2\ge\chi^2(\nu;\,1-\alpha/2)$ | **dos** críticos, uno por cola |

> [!note] Qué desarrolla la presentación
> La U9 resuelve **solo el caso derecho** (p.12) y pregunta "¿puede hacerse bilateral?" (pregunta 3): **sí**, con **dos valores críticos** distintos (no simétricos, porque la $\chi^2$ es asimétrica), buscados como en la U8 para el IC de $\sigma^2$ (columnas $\alpha/2$ y $1-\alpha/2$). El caso izquierdo aparece en TP10-5.

## Ejemplos resueltos

> [!example] Desvío con muestra grande: ciclo del tambor (p.11)
> $H_0:\sigma=5{,}0$ min; $H_1:\sigma>5{,}0$; $n=40$, $S_x=6{,}2$; $\alpha=0{,}05$.
> $z_1=\dfrac{6{,}2-5{,}0}{5{,}0/\sqrt{80}}=2{,}147$; $z_c=1{,}645$ → **rechazar**: la variabilidad **aumentó** (el proceso no solo tarda más: es más inconsistente).
> ⚠️ En la presentación $H_1$ aparece como "$\sigma_0>5{,}0$": es $\sigma>5{,}0$.

> [!example] Varianza con muestra pequeña: pH del baño (p.12)
> $H_0:\sigma^2=0{,}20$; $H_1:\sigma^2>0{,}20$; $n=25$, $S_x=0{,}32$ ($S_x^2=0{,}1024$); $\alpha=0{,}05$; $\nu=24$.
> $\chi_1^2=\dfrac{25\cdot0{,}1024}{0{,}20}=12{,}80$; $\chi_c^2=36{,}42$ → $12{,}80<36{,}42$ → **no rechazar**: la dispersión es aceptable **aunque la media esté descentrada** (la media y la varianza se prueban por separado).
> *Pregunta 2 de p.12:* con $S_x=0{,}50$, $\chi_1^2=\dfrac{25\cdot0{,}25}{0{,}20}=31{,}25<36{,}42$ → **tampoco** cambia la conclusión.

> [!example] TP10-6: bruñido de obleas (derecha)
> $H_0:\sigma=0{,}50$ mil; $H_1:\sigma>0{,}50$; $n=15$, $S=0{,}64$; $\alpha=0{,}05$; $\nu=14$.
> $\chi_1^2=\dfrac{15\cdot0{,}64^2}{0{,}5^2}=24{,}576$; $\chi_c^2=23{,}7$ → $24{,}576>23{,}7$ → **se rechaza**: el proceso **no** es aceptable (la dispersión supera 0,50 mil).

> [!example] TP10-5: monedas con el equipo nuevo (izquierda)
> $H_0:\sigma=0{,}062$ g; $H_1:\sigma<0{,}062$; $n=24$, $S=0{,}049$; $\alpha=0{,}05$; $\nu=23$.
> $\chi_1^2=\dfrac{24\cdot0{,}049^2}{0{,}062^2}\approx14{,}99$; crítico izquierdo $\chi^2(23;\,0{,}05)=13{,}09$ → $14{,}99>13{,}09$ → **no se rechaza**: la muestra **no alcanza** para afirmar que el equipo nuevo reduce la variación. *(Cálculo propio con la tabla $\chi^2$; la resolución de TP10 no incluye este ítem.)*

> [!tip] Media y varianza se complementan
> Un proceso puede tener la **media correcta pero alta variabilidad**, o al revés: ambas dimensiones importan para la calidad (p.19).

## 🔗 Relacionado
[[Prueba de hipótesis para la media]] · [[Cuándo usar z, t o chi cuadrado en pruebas]] · [[Pasos del test de hipótesis]] · [[Nivel de significación y región crítica]] · [[Problemas aplicados de prueba de hipótesis]]

De la U7/U8 (no se duplican acá): [[Distribución muestral de la varianza y del desvío]] · [[Intervalo de confianza para la varianza (chi cuadrado)]] · [[Intervalo de confianza para el desvío (muestra grande)]] · [[Varianza corregida]]
