---
tags: [pye-u8, examen]
aliases: [Checklist U8 PYE]
---
# ✅ Checklist U8 — Estimación de parámetros

*Basado en la presentación U8 (preguntas para razonar), la guía de TP (TP 7 de la guía 2025 = TP 9 de otros años), el preguntero y los parciales de 2020-2021 (`modelos`).*

## Estimación puntual

- [ ] Diferenciar **estadísticas** y **parámetros** → [[Estimación puntual y propiedades de los estimadores]]
- [ ] **Estimación puntual vs. por intervalos** (cómo estimar el promedio de los lotes) → [[Estimación puntual y propiedades de los estimadores]]
- [ ] ¿Qué es un estimador **insesgado**? ¿Cuáles lo son ($\bar x$, $S_c^2$, $\hat p$) y cuáles no ($S_x^2$, $Me$, $Mo$)? → [[Estimación puntual y propiedades de los estimadores]]
- [ ] **Eficiencia**: ¿cuándo A es más eficiente que B? → [[Estimación puntual y propiedades de los estimadores#Eficiencia (parcial 2021)|Eficiencia]]
- [ ] **Varianza corregida**: fórmula, por qué y cuándo → [[Varianza corregida]]
- [ ] $E(S_c^2)$ ¿a qué es igual? ($\sigma^2$) → [[Varianza corregida]]

## Error, confianza y precisión

- [ ] Definir **error estándar** de $\bar x$, $S_x$ y $\hat p$ → [[Error estándar, confianza y precisión]]
- [ ] ¿Qué es el **nivel de confianza** y quién lo fija? → [[Error estándar, confianza y precisión]]
- [ ] Relación entre **confianza y precisión** (inversa) → [[Error estándar, confianza y precisión]]
- [ ] ¿Por qué NC = 1 es imposible? → [[Error estándar, confianza y precisión]]
- [ ] **Interpretación correcta** de un IC al 95 % → [[Error estándar, confianza y precisión]]

## Intervalos de confianza

- [ ] IC para $\mu$ con **muestra grande** ($z$) → [[Intervalo de confianza para la media (muestra grande)]]
- [ ] IC para $\mu$ con **muestra pequeña** ($t$, $\nu=n-1$); ¿por qué no la Normal? → [[Intervalo de confianza para la media (muestra pequeña, t de Student)]]
- [ ] ¿Por qué el IC con $t$ es **más ancho** que con $z$? → [[Intervalo de confianza para la media (muestra pequeña, t de Student)]]
- [ ] IC para $\sigma$ y $\sigma^2$ con **muestra grande** (¿por qué $\sqrt{2n}$?) → [[Intervalo de confianza para el desvío (muestra grande)]]
- [ ] IC para $\sigma^2$ con **muestra pequeña** ($\chi^2$); lectura de tabla y **asimetría** → [[Intervalo de confianza para la varianza (chi cuadrado)]]
- [ ] IC para la **proporción** y **condición de normalidad** → [[Intervalo de confianza para la proporción]]
- [ ] **Elegir** $z$, $t$ ó $\chi^2$ según el caso → [[Cuadro resumen de intervalos de confianza]]
- [ ] Comparar el IC con una **especificación** (conforme / no conforme / indeterminado) → [[Problemas aplicados de estimación (resueltos)]]

## Tamaño de muestra

- [ ] Fórmula de $n$ para **población infinita y finita** → [[Tamaño de muestra para la media]]
- [ ] ¿Cómo influyen **variabilidad, confianza y tolerancia** en $n$? → [[Tamaño de muestra para la media]]
- [ ] ¿Para qué sirve una **muestra piloto**? → [[Tamaño de muestra para la media]]
- [ ] Tamaño de muestra para la **proporción** ($\hat p$ conocido y $p=0{,}5$) → [[Tamaño de muestra para la proporción]]
- [ ] Qué pasa con $n$ si $d\to0$ y cuándo $n_{fin}\approx n_{inf}$ → [[Tamaño de muestra para la media]]

## Ejercicios de práctica sugeridos (cálculo)

- [ ] **TP9 ej. 1:** $x=6{,}32;\ 6{,}33;\ 6{,}36;\ 6{,}37;\ 6{,}37$ ⟹ $\bar x=6{,}35$; $S_x^2=0{,}00044$; $S_c^2=0{,}00055$ → [[Estimación puntual y propiedades de los estimadores]]
- [ ] **TP9 ej. 4:** $n=36,\ \bar x=2{,}6,\ S_x=0{,}3$ ⟹ $IC_{95\%}=[2{,}502;\ 2{,}698]$; $IC_{99\%}=[2{,}471;\ 2{,}729]$ → [[Intervalo de confianza para la media (muestra grande)]]
- [ ] **TP9 ej. 5:** $n=17,\ \bar x=3{,}42,\ S_x=0{,}68$, 99 % ($t_{16}=2{,}92$) ⟹ $[2{,}92;\ 3{,}92]$ → [[Intervalo de confianza para la media (muestra pequeña, t de Student)]]
- [ ] **U8 p.13:** $n=30,\ S_x^2=3{,}3433$, 90 % ⟹ $\sigma^2\in[2{,}3568;\ 5{,}6636]$ → [[Intervalo de confianza para la varianza (chi cuadrado)]]
- [ ] **U8 p.22:** $\hat p=0{,}17$, 95 %, $d=0{,}05$ ⟹ $n=217$ (sin información previa: 385) → [[Tamaño de muestra para la proporción]]
- [ ] **U8 p.16:** $S_x^2=0{,}1775$, $d=0{,}10$, 95 % ⟹ $n=69$ (con $N=200$: 52) → [[Tamaño de muestra para la media]]
- [ ] **Parcial 2020 preg. 7:** $n=25,\ S_x=0{,}08,\ t=1{,}71$, 90 % ⟹ $[4{,}022;\ 4{,}078]$ → [[Intervalo de confianza para la media (muestra pequeña, t de Student)]]
- [ ] **Recuperatorio teoría:** $n=10,\ S_x^2=255$ ⟹ $\hat\sigma^2=283{,}33$ → [[Varianza corregida]]
- [ ] **Problemas aplicados** (cromo, correas, ERP, integrador) → [[Problemas aplicados de estimación (resueltos)]]
