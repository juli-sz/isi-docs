---
title: TP8 - Teoría de la decisión estadística (Guía 2025)
description: Resolución de la Guía de TP ISI 2025, TP8 (págs. 42-45) de Probabilidad y Estadística: pruebas de hipótesis para media y varianza, con los pasos operativos de la cátedra.
tags: [pye, guia-tp-2025, pye-u9]
aliases: [TP8 2025, TP8 Prueba de hipótesis 2025]
---
# 📝 TP8 — Teoría de la decisión estadística (Guía 2025)

*(Guía TP ISI 2025, págs. 42-45 · teoría: [[U9 Test Hip.pdf|U9]] · apunte campus: [[Unidad 9.pdf|Unidad 9 (Garber)]] · apuntes: [[Unidad 9 - Prueba de hipótesis/index|Unidad 9]])*

> [!info] Cómo está resuelto
> - **Pasos operativos de la cátedra** (guía p.42, U9 p.3-6): 1) $H_0$; 2) $H_1$ (tipo de prueba); 3) datos muestrales; 4) estadístico de prueba; 5) nivel de significación $\alpha$ y valor crítico; 6) regla de decisión y conclusión. Se dice "rechazar / no rechazar $H_0$", nunca "aceptar".
> - **Regla de decisión:** rechazar si el estadístico cae en la zona de rechazo ($\lvert z_1\rvert\ge\lvert z_c\rvert$ en la dirección de $H_1$, guía p.42).
> - **Estadísticos** (U9 p.4, 11-12, 20): $z_1=\dfrac{\bar x-\mu_0}{S_x/\sqrt n}$ ($n>30$) · $t_1=\dfrac{\bar x-\mu_0}{S_x/\sqrt{n-1}}$ ($n\le30$) · $z_1=\dfrac{S_x-\sigma_0}{\sigma_0/\sqrt{2n}}$ ($\sigma$, $n>30$) · $\chi^2_1=\dfrac{nS_x^2}{\sigma_0^2}$ ($\sigma^2$, $n\le30$, $\nu=n-1$).
> - **Tablas:** Nº 1 normal (área de 0 a $z$), Nº 2 $t$ (columna NC; una prueba unilateral con $\alpha$ usa la columna NC $=1-2\alpha$), Nº 3 $\chi^2$ (percentiles $\chi^2_p$ con $p$ acumulada). Valores críticos $z$ usados: $\alpha=0{,}05$ unilateral **1,645** (U9 p.8); $\alpha=0{,}01$ unilateral **2,33**; $\alpha=0{,}05$ bilateral **1,96**.
> - **"Desviación estándar/varianza de la muestra" = $S_x$ / $S_x^2$** (divisor $n$), como en los ejemplos de U9. ⚠️ En los ej. 10 y 12 esto es **decisivo** (ver notas).
> - **Tamaño de muestra:** grande $n>30$, pequeña $n\le30$ (guía p.42; U9 p.20). Solo importa para $n=30$ (ej. 5).
> - Los datos de TP2 se toman de [[TP7 - Estimación estadística (Guía 2025)|TP7]] (mismas medias y desvíos).
> - Leyenda: ✔️ resuelto · 🔧 método · ⚠️ a confirmar con la cátedra.

## Fórmulas y reglas (guía p.42 · U9)

| $H_1$ | Prueba | Zona de rechazo (normal / $t$) | Zona de rechazo ($\chi^2$) |
|---|---|---|---|
| $\theta>\theta_0$ | unilateral derecha | $z_1\ge z_c$ | $\chi^2_1\ge\chi^2_{1-\alpha}$ |
| $\theta<\theta_0$ | unilateral izquierda | $z_1\le -z_c$ | $\chi^2_1\le\chi^2_{\alpha}$ ⚠️ |
| $\theta\ne\theta_0$ | bilateral ($\alpha/2$ por cola) | $\lvert z_1\rvert\ge z_c$ | dos colas ⚠️ |

> [!warning] ⚠️ $\chi^2$ unilateral izquierda y bilateral
> U9 y Garber **solo desarrollan** el caso unilateral derecho para $\chi^2$ (U9 p.12: "$\chi^2_c$" a la derecha). Para $H_1:\sigma<\sigma_0$ o $\ne$ uso la **aplicación directa** de la misma regla (rechazar si $\chi^2_1$ cae en la cola correspondiente, con $\alpha$ ó $\alpha/2$ por cola). Confirmar con el docente.

**Errores (U9 p.7; Garber p.6):** **Tipo I** ($\alpha$) = rechazar $H_0$ siendo verdadera (el único que se controla, se fija de antemano); **Tipo II** ($\beta$) = no rechazar $H_0$ siendo falsa; al bajar $\alpha$ sube $\beta$. **Valor p** (U9 p.13): rechazar si $p\le\alpha$.

Detalle: [[Pasos del test de hipótesis]] · [[Hipótesis nula y alternativa]] · [[Prueba de hipótesis para la media]] · [[Prueba de hipótesis para la varianza]] · [[Nivel de significación y región crítica]] · [[Errores tipo I y II y potencia]] · [[Cuándo usar z, t o chi cuadrado en pruebas]] · [[Método del valor p]] · [[Problemas aplicados de prueba de hipótesis]].

---

## Ejercicio 1 — Problema 1 (TP2): ¿Está saturado el servicio de aplicaciones? ✔️

**Datos (TP2 prob. 1):** 12 períodos: $\bar x=34{,}4167$, $S_x=5{,}0076$ ($S_x^2=25{,}0764$). Se sospecha que la velocidad **aumentó**; $\mu_0=20$ sol/s (guía TP8 p.43; especificación 20 ± 5).

> [!warning] ⚠️ Dato inconsistente
> TP2 p.6 escribe la especificación "15 ± 5", TP8 escribe "$\mu=20$ … 20±5". Se usa **20** (enunciado de este TP).

**a) Propuesta objetiva:** una **prueba de hipótesis para la media** (U9 p.2): se parte de un valor supuesto $\mu_0=20$ y se decide con los datos si el aumento es significativo o solo variabilidad dentro de lo esperable.

**b) Prueba, $\alpha=0{,}05$ (NC 95 %)**

1. $H_0:\ \mu=20$ sol/s
2. $H_1:\ \mu>20$ → unilateral **derecha** (se quiere detectar un aumento, U9 p.3)
3. $n=12\le30$ → $t$ de Student, $\nu=11$; $\bar x=34{,}4167$; $S_x=5{,}0076$
4. $t_1=\dfrac{\bar x-\mu_0}{S_x/\sqrt{n-1}}=\dfrac{34{,}4167-20}{5{,}0076/\sqrt{11}}=\dfrac{14{,}4167}{1{,}5099}=9{,}55$
5. $\alpha=0{,}05$ unilateral derecha, $\nu=11$ → $t_c=1{,}80$ (tabla Nº 2, columna NC 0,90)
6. $t_1=9{,}55\ge t_c=1{,}80$ → **se rechaza $H_0$**

**Decisión:** hay evidencia significativa de que $\mu>20$ sol/s: el servicio trabaja por encima de lo especificado (con $p<0{,}001$). Conviene **aumentar capacidad / revisar el balanceo de carga**, no solo "variabilidad esperable".

**c) Con $\alpha=0{,}10$ (NC 90 %):** $t_c=1{,}36$ (tabla Nº 2, columna NC 0,80, $\nu=11$). Al **aumentar $\alpha$ el área de rechazo crece** (rechazo desde $t\ge1{,}36$ en lugar de $1{,}80$). La decisión **sigue siendo la misma** ($9{,}55>1{,}36$). Riesgo: al subir $\alpha$ crece la probabilidad de **error tipo I** (10 % en vez de 5 %: declarar saturado un sistema que no lo está) y baja $\beta$.

**d) Relación con el IC (TP7 ej. 2b):** $IC_{95\%}(\mu)=[31{,}09;\,37{,}74]$ **no contiene** $\mu_0=20$: es coherente con el rechazo de $H_0$ (U8 p.8 usa el IC para decidir si la especificación es compatible con los datos). Con una prueba bilateral al 5 % las dos herramientas dan siempre la misma decisión; la prueba unilateral con $\alpha=0{,}05$ equivale a un IC bilateral de 90 %.

**e) Informe breve:** *Se analizaron 12 períodos de monitoreo: la carga media fue 34,4 sol/s con desvío 5,0. Una prueba $t$ unilateral ($H_0:\mu=20$; $\alpha=5\,\%$) dio $t=9{,}55>1{,}80$: la carga real supera significativamente la especificada. Se recomienda ampliar capacidad o rebalancear la carga antes de que aparezcan fallas de latencia.*

> [!success] Respuesta
> $t_1=9{,}55>t_c=1{,}80$ → rechazar $H_0$ (también con $\alpha=0{,}10$, $t_c=1{,}36$): el servicio está saturado.

---

## Ejercicio 2 — Problema 2 (TP2): ¡No te pases del tiempo de respuesta! ✔️⚠️

**Datos (TP2 prob. 2):** $n=10$, $\bar x=2{,}80$ s, $S_x^2=0{,}27$ ($S_x=0{,}5196$). Especificación $3\pm0{,}5$ s (rango 2,5 a 3,5 s).

**a) Media, $\alpha=0{,}01$**

1. $H_0:\ \mu=2{,}5$ s (límite inferior de la especificación)
2. $H_1:\ \mu<2{,}5$ → unilateral **izquierda** (se sospecha que bajó)
3. $n=10\le30$ → $t$, $\nu=9$; $\bar x=2{,}80$; $S_x=0{,}5196$
4. $t_1=\dfrac{2{,}80-2{,}5}{0{,}5196/\sqrt{9}}=\dfrac{0{,}30}{0{,}1732}=1{,}73$
5. $\alpha=0{,}01$ izquierda, $\nu=9$ → $t_c=-2{,}82$ (tabla Nº 2, columna NC 0,98)
6. $t_1=1{,}73>-2{,}82$ (no cae en la cola izquierda) → **no se rechaza $H_0$**

No hay evidencia de que el tiempo medio sea inferior a 2,5 s; de hecho $\bar x=2{,}80$ está **sobre** ese límite.

**b) Relación con el IC (TP7 ej. 3b):** $IC_{99\%}(\mu)=[2{,}237;\,3{,}363]$ **contiene 2,5** ⇒ el valor 2,5 es compatible con los datos: coincide con el "no rechazo". (El IC 99 % es bilateral y la prueba unilateral; para $\alpha=0{,}01$ unilateral correspondería un IC de 98 %, pero la conclusión es la misma.)

**c) Varianza, $\alpha=0{,}01$**

> [!warning] ⚠️ $\sigma_0$ no figura en el enunciado
> La guía no da la varianza especificada. Uso $\sigma_0=0{,}5$ s: TP2 p.6 expresa la especificación como "$\bar X\pm S$ ($3\pm0{,}5$ s)", es decir $\mu_0=3$ y $\sigma_0=0{,}5$. Confirmar con el docente.

1. $H_0:\ \sigma^2=0{,}25$ s²
2. $H_1:\ \sigma^2<0{,}25$ → unilateral izquierda
3. $n=10$, $S_x^2=0{,}27$; $\nu=9$
4. $\chi^2_1=\dfrac{nS_x^2}{\sigma_0^2}=\dfrac{10\cdot0{,}27}{0{,}25}=10{,}8$
5. $\alpha=0{,}01$ izquierda, $\nu=9$ → $\chi^2_c=\chi^2_{0{,}01}=2{,}09$ (tabla Nº 3)
6. $10{,}8>2{,}09$ → **no se rechaza $H_0$**

No hay evidencia de que la varianza sea menor que la especificada.

**d) Relación con el IC (TP7 ej. 3d):** $IC_{99\%}(\sigma^2)=[0{,}114;\,1{,}561]$ **contiene 0,25** ⇒ compatible con $H_0$: mismo resultado.

**e) Variabilidad:** una varianza alta en el tiempo de respuesta significa un servicio **poco uniforme e impredecible** (U9 p.11: el proceso es "más inconsistente"); es **indeseable**: aunque la media cumpla, algunas transacciones salen del rango 2,5-3,5 s. Lo deseable es baja variabilidad (el ejemplo de la guía busca una $\sigma^2$ *menor* a la especificada).

> [!success] Respuesta
> a) $t_1=1{,}73>t_c=-2{,}82$ → no rechazar · b) el IC contiene 2,5 · c) $\chi^2_1=10{,}8>2{,}09$ → no rechazar · d) el IC de $\sigma^2$ contiene 0,25.

---

## Ejercicio 3 — Problema 6 (TP2): despliegues y desempeño ✔️⚠️

**Datos (TP2 prob. 6):** $\mu_0=$ media "sin cambios" $=46{,}9681$ (antes). Muestra con la nueva configuración: $n=43$, $\bar x=49{,}4767$, $S_x=6{,}3922$. $\alpha=0{,}05$.

> [!warning] ⚠️ $n$
> TP2 dice 50 mediciones pero las frecuencias suman 43 (después) y 47 (antes); ver [[TP7 - Estimación estadística (Guía 2025)|TP7 ej. 4]]. Con $n=50$ da $z_1=2{,}78$: misma decisión.

1. $H_0:\ \mu=46{,}9681$
2. $H_1:\ \mu\ne46{,}9681$ → **bilateral** ("realmente diferentes")
3. $n=43>30$ → $z$; $\bar x=49{,}4767$; $S_x=6{,}3922$
4. $z_1=\dfrac{49{,}4767-46{,}9681}{6{,}3922/\sqrt{43}}=\dfrac{2{,}5086}{0{,}9748}=2{,}57$
5. $\alpha=0{,}05$ bilateral → $z_c=\pm1{,}96$ (tabla Nº 1: área 0,475)
6. $\lvert2{,}57\rvert\ge1{,}96$ → **se rechaza $H_0$**

**Valor p** (U9 p.13): $p=2(0{,}5-0{,}4949)=0{,}0102<0{,}05$ → mismo resultado.

> [!success] Respuesta
> $z_1=2{,}57>1{,}96$ → rechazar $H_0$: el throughput medio con la nueva configuración **es significativamente distinto** (mayor) que el anterior ($\alpha=5\,\%$).

---

## Ejercicio 4 — Problema 7 (TP2): ¿Optimización excesiva, demasiados errores? ✔️🔧

**Datos:** muestra **B** (histograma TP2 p.9, ver lectura en [[TP7 - Estimación estadística (Guía 2025)|TP7 ej. 5]]): $n=60$, $\bar x=151$, $S_x=27{,}6405$ ($S_x^2=764$). Histórico: $\mu_0=135$, $\sigma_0=30$.

**a) Media, $\alpha=0{,}01$**

1. $H_0:\ \mu=135$
2. $H_1:\ \mu>135$ → unilateral derecha
3. $n=60>30$ → $z$
4. $z_1=\dfrac{151-135}{27{,}6405/\sqrt{60}}=\dfrac{16}{3{,}5684}=4{,}48$
5. $\alpha=0{,}01$ derecha → $z_c=2{,}33$ (tabla Nº 1: área 0,49)
6. $4{,}48\ge2{,}33$ → **se rechaza $H_0$** ($p<0{,}0001$)

**b) Desvío, $\alpha=0{,}05$** (U9 p.11)

1. $H_0:\ \sigma=30$
2. $H_1:\ \sigma<30$ → unilateral izquierda
3. $n=60$, $S_x=27{,}6405$
4. $z_1=\dfrac{S_x-\sigma_0}{\sigma_0/\sqrt{2n}}=\dfrac{27{,}6405-30}{30/\sqrt{120}}=\dfrac{-2{,}3595}{2{,}7386}=-0{,}86$
5. $\alpha=0{,}05$ izquierda → $z_c=-1{,}645$
6. $-0{,}86>-1{,}645$ → **no se rechaza $H_0$** ($p=0{,}5-0{,}3051=0{,}1949$)

**c) Decisión:** la nueva configuración **aumenta significativamente** las transacciones sin errores por hora (de 135 a 151 en media) y **no empeora** la dispersión (no se puede afirmar que $\sigma$ haya bajado, pero tampoco hay evidencia de lo contrario). Como además el criterio de calidad es $\ge110$ transacc./h, y en B solo 2 de 60 valores caen por debajo de 110 (en A son 18 de 60, TP2 p.9), **conviene cambiar a la configuración B**.

> [!success] Respuesta
> a) $z_1=4{,}48>2{,}33$ → rechazar (mejora la media) · b) $z_1=-0{,}86>-1{,}645$ → no rechazar (no hay evidencia de menor variabilidad) · c) conviene cambiar a B.

---

## Ejercicio 5 — Problema 8 (TP2): tiempo de inactividad de aplicaciones 🔧⚠️

**Datos (TP2 prob. 8):** $n=30$, $\bar x=19{,}4167$ h, $S_x=1{,}9152$ h. Histórico $\mu_0=19{,}5$ h; se cree que el tiempo **aumentó**; $\alpha=0{,}05$.

> [!warning] ⚠️ $n=30$
> Si es grande o pequeña no lo define uniformemente el material (ver [[TP7 - Estimación estadística (Guía 2025)|TP7 ej. 6]]). Se resuelve como **pequeña** (guía TP8 p.42: $n\le30$ → $t$) y se muestra el resultado con $z$.

**a)**

1. $H_0:\ \mu=19{,}5$ h
2. $H_1:\ \mu>19{,}5$ → unilateral derecha
3. $n=30$, $\nu=29$
4. $t_1=\dfrac{19{,}4167-19{,}5}{1{,}9152/\sqrt{29}}=\dfrac{-0{,}0833}{0{,}3556}=-0{,}23$ (con $z$: $-0{,}24$)
5. $\alpha=0{,}05$ derecha, $\nu=29$ → $t_c=1{,}70$ (tabla Nº 2, NC 0,90) (con $z$: $z_c=1{,}645$)
6. $-0{,}23<1{,}70$ → **no se rechaza $H_0$** (igual con $z$)

**b) Decisión objetiva:** **no hay evidencia estadística** de que el tiempo medio de inactividad haya aumentado respecto del histórico (la media muestral incluso es algo menor). Con esta prueba **no se justifica** actuar por aumento de la media. Aun así, conviene mantener el control (el tiempo medio sigue dentro de 16-21,5 h, pero hay dispersión: ver TP7 ej. 6).

> [!success] Respuesta
> $t_1=-0{,}23<t_c=1{,}70$ → no rechazar $H_0$: no se demuestra que el tiempo de inactividad haya aumentado.

---

## Ejercicio 6 — Residuo peligroso (cromo total) ✔️⚠️

**Datos:** $n=25$, $\bar x=2{,}8$ mg/L, $S_x=0{,}5$ mg/L; límite normativo $3{,}0$ mg/L.

**a) Media, NC 95 % ($\alpha=0{,}05$)**

1. $H_0:\ \mu=3{,}0$ mg/L
2. $H_1:\ \mu\ne3{,}0$ → **bilateral** ("significativamente diferente")
3. $n=25\le30$ → $t$, $\nu=24$
4. $t_1=\dfrac{2{,}8-3{,}0}{0{,}5/\sqrt{24}}=\dfrac{-0{,}2}{0{,}1021}=-1{,}96$
5. $\alpha/2=0{,}025$ por cola, $\nu=24$ → $t_c=\pm2{,}06$ (tabla Nº 2, NC 0,95)
6. $\lvert-1{,}96\rvert<2{,}06$ → **no se rechaza $H_0$**

No hay evidencia de que la concentración media difiera de 3,0 mg/L.

**b) IC 95 % de $\mu$:** $2{,}8\pm2{,}06\cdot\dfrac{0{,}5}{\sqrt{24}}=2{,}8\pm0{,}210=[2{,}59\ ;\ 3{,}01]$ mg/L. **Contiene 3,0** ⇒ coherente con a). Interpretación: con 95 % de confianza la concentración media real está entre 2,59 y 3,01 mg/L; como el LS supera levemente el límite, **no puede asegurarse** que la media esté por debajo de 3,0 (resultado "indeterminado", U8 p.26).

**c) Variabilidad** 🔧

> [!warning] ⚠️ Falta el dato
> El enunciado habla de "el desvío estándar de la especificación" pero **no da su valor**; no se puede completar el cálculo. Se plantea el método (prueba **bilateral**, $\alpha=0{,}05$, $\nu=24$, $nS_x^2=25\cdot0{,}25=6{,}25$):
>
> $H_0:\sigma=\sigma_0$ · $H_1:\sigma\ne\sigma_0$ · $\chi^2_1=\dfrac{6{,}25}{\sigma_0^2}$ · $\chi^2_{0{,}025}=12{,}4$ y $\chi^2_{0{,}975}=39{,}4$ (tabla Nº 3). Se rechaza si $\chi^2_1\le12{,}4$ ó $\chi^2_1\ge39{,}4$, o sea si $\sigma_0\ge0{,}71$ o $\sigma_0\le0{,}40$ mg/L (aplicación directa de la fórmula, rotulada como tal); para $0{,}40<\sigma_0<0{,}71$ no se rechaza.

**Implicancias:** una variabilidad alta del cromo significa vertidos poco predecibles: aunque la media cumpla, algunas descargas pueden superar el límite normativo (conviene controlar $\sigma$ además de $\mu$; U9 p.19 "media y varianza importan").

**d) IC 90 % de $\sigma^2$:** $\nu=24$: $\chi^2_{0{,}95}=36{,}4$ y $\chi^2_{0{,}05}=13{,}8$ (tabla Nº 3).
$$\sigma^2\in\left[\frac{6{,}25}{36{,}4};\ \frac{6{,}25}{13{,}8}\right]=[0{,}172\ ;\ 0{,}453]\ (\text{mg/L})^2\qquad\sigma\in[0{,}41;\,0{,}67]\ \text{mg/L}$$

> [!success] Respuesta
> a) $t_1=-1{,}96$, $t_c=\pm2{,}06$ → no rechazar · b) $[2{,}59;\,3{,}01]$ mg/L · c) falta $\sigma_0$ (método planteado) · d) $\sigma^2\in[0{,}172;\,0{,}453]$.

---

## Ejercicio 7 — ¿Disminuyó el scrap? ✔️

**Datos:** $\mu_0=50$ g/cuero; $n=36$, $\bar x=49$, $S_x=2$; $\alpha=0{,}05$.

1. $H_0:\ \mu=50$
2. $H_1:\ \mu<50$ → unilateral izquierda (se asegura una **disminución**)
3. $n=36>30$ → $z$
4. $z_1=\dfrac{49-50}{2/\sqrt{36}}=\dfrac{-1}{0{,}3333}=-3{,}00$
5. $\alpha=0{,}05$ izquierda → $z_c=-1{,}645$
6. $-3{,}00\le-1{,}645$ → **se rechaza $H_0$** ($p=0{,}5-0{,}4987=0{,}0013$)

> [!success] Respuesta
> Rechazar $H_0$: el scrap medio **disminuye significativamente**; el ingeniero habrá decidido **comprar la máquina**.

---

## Ejercicio 8 — Nuevo reactivo (tiempo del estudio) ✔️

**Datos:** $\mu_0=48$ h; $n=36$, $\bar x=47$ h, $S_x^2=4^2=16$ ($S_x=4$); $\alpha=0{,}01$.

1. $H_0:\ \mu=48$ h
2. $H_1:\ \mu<48$ → unilateral izquierda (se espera **disminuir** el tiempo)
3. $n=36>30$ → $z$
4. $z_1=\dfrac{47-48}{4/\sqrt{36}}=\dfrac{-1}{0{,}6667}=-1{,}50$
5. $\alpha=0{,}01$ izquierda → $z_c=-2{,}33$ (tabla Nº 1, área 0,49)
6. $-1{,}50>-2{,}33$ → **no se rechaza $H_0$** ($p=0{,}5-0{,}4332=0{,}0668>0{,}01$)

> [!success] Respuesta
> No se rechaza $H_0$: con $\alpha=1\,\%$ **no hay evidencia** de que el nuevo reactivo reduzca el tiempo del estudio (la diferencia de 1 h no es significativa). *(Con $\alpha=0{,}10$, $z_c=-1{,}28$ sí se rechazaría: la conclusión depende de $\alpha$, U9 p.9.)*

---

## Ejercicio 9 — Vitamina en envases ✔️

**Datos:** $n=64$, $\sum x=5120$ g, $\sum x^2=449\,600$; el fabricante asegura 85 g; $\alpha=0{,}05$.

- $\bar x=\dfrac{5120}{64}=80$ g · $S_x^2=\dfrac{449\,600}{64}-80^2=7025-6400=625$ → $S_x=25$ g.

1. $H_0:\ \mu=85$ g
2. $H_1:\ \mu\ne85$ → **bilateral** (verifica un valor declarado; Garber p.3: especificaciones con desvíos en ambos sentidos)
3. $n=64>30$ → $z$
4. $z_1=\dfrac{80-85}{25/\sqrt{64}}=\dfrac{-5}{3{,}125}=-1{,}60$
5. $\alpha/2=0{,}025$ → $z_c=\pm1{,}96$
6. $\lvert-1{,}60\rvert<1{,}96$ → **no se rechaza $H_0$** ($p=2(0{,}5-0{,}4452)=0{,}1096$)

> [!success] Respuesta
> No se rechaza $H_0$: **no hay evidencia** (a $\alpha=5\,\%$) de que el contenido medio difiera de 85 g; el dato del fabricante no queda refutado.

---

## Ejercicio 10 — Resistencia a la rotura del listón ✔️⚠️

**Datos:** $\mu_0=180$; $n=5$, $\bar x=169{,}5$, $S_x=5{,}7$; población normal; $\alpha=0{,}01$.

1. $H_0:\ \mu=180$
2. $H_1:\ \mu<180$ → unilateral izquierda
3. $n=5\le30$ → $t$, $\nu=4$
4. $t_1=\dfrac{169{,}5-180}{5{,}7/\sqrt{4}}=\dfrac{-10{,}5}{2{,}85}=-3{,}68$
5. $\alpha=0{,}01$ izquierda, $\nu=4$ → $t_c=-3{,}75$ (tabla Nº 2, NC 0,98; exacto $-3{,}747$)
6. $-3{,}68>-3{,}75$ → **no se rechaza $H_0$** (por poco; $p=0{,}0106>0{,}01$)

> [!success] Respuesta
> No se rechaza $H_0$ con $\alpha=0{,}01$: la resistencia media no es significativamente menor que 180.

> [!warning] ⚠️ Depende de qué es "5,7"
> Con la convención de la cátedra ($S_x$, divisor $n$) la decisión es la de arriba. Si 5,7 fuera la desviación **corregida** $S_c$, sería $t_1=-10{,}5/(5{,}7/\sqrt5)=-4{,}12<-3{,}75$ y se **rechazaría**. Además la guía mezcla unidades ("libras" y "N/m²"). Confirmar con el docente.

---

## Ejercicio 11 — Monedas de 25 centavos (variabilidad) ✔️⚠️

**Datos:** $\sigma_0=0{,}062$ g ($\sigma_0^2=0{,}003844$); $n=24$, $S_x=0{,}049$ g; $\alpha=0{,}05$.

1. $H_0:\ \sigma=0{,}062$ g
2. $H_1:\ \sigma<0{,}062$ → unilateral izquierda (menor variación)
3. $n=24\le30$ → $\chi^2$, $\nu=23$; $nS_x^2=24\cdot0{,}002401=0{,}057624$
4. $\chi^2_1=\dfrac{nS_x^2}{\sigma_0^2}=\dfrac{0{,}057624}{0{,}003844}=14{,}99$
5. $\alpha=0{,}05$ izquierda, $\nu=23$ → $\chi^2_c=\chi^2_{0{,}05}=13{,}1$ (tabla Nº 3)
6. $14{,}99>13{,}1$ → **no se rechaza $H_0$** (regla de $\chi^2$ izquierda: ver ⚠️ del resumen)

**Conclusión:** con $\alpha=0{,}05$ **no hay evidencia** de que el nuevo equipo reduzca la variación de los pesos; **al parecer no es eficaz** (coincide con el IC de TP7 ej. 11, que contiene 0,062).

**Consecuencia adversa de pesos muy variables** *(comentario general, el material de la cátedra no lo desarrolla)*: monedas que salen fuera de la tolerancia de peso pueden ser rechazadas por máquinas expendedoras/contadoras y aumentar el descarte.

> [!success] Respuesta
> $\chi^2_1=14{,}99>\chi^2_c=13{,}1$ → no rechazar $H_0$: el nuevo equipo no demuestra reducir la variación.

---

## Ejercicio 12 — Proceso de bruñido de obleas ✔️⚠️

**Datos:** aceptable solo si $\sigma\le0{,}50$ mil; $n=15$, $S_x=0{,}64$; $\alpha=0{,}05$.

1. $H_0:\ \sigma=0{,}50$
2. $H_1:\ \sigma>0{,}50$ → unilateral derecha
3. $n=15\le30$ → $\chi^2$, $\nu=14$; $S_x^2=0{,}4096$
4. $\chi^2_1=\dfrac{15\cdot0{,}4096}{0{,}25}=24{,}58$
5. $\alpha=0{,}05$ derecha, $\nu=14$ → $\chi^2_c=\chi^2_{0{,}95}=23{,}7$ (tabla Nº 3)
6. $24{,}58\ge23{,}7$ → **se rechaza $H_0$** ($p=0{,}039$)

> [!success] Respuesta
> Se rechaza $H_0$: $\sigma$ es significativamente mayor que 0,50 mil ⇒ el proceso de bruñido **no es aceptable**.

> [!warning] ⚠️ Decisión al límite
> Con $S_x=0{,}64$ (convención de la cátedra) se rechaza. Si 0,64 fuera $S_c$, $\chi^2_1=14\cdot0{,}4096/0{,}25=22{,}94<23{,}7$ y **no** se rechazaría. Confirmar qué desviación entrega el enunciado.

---

## ✅ Tabla de respuestas

| Ej. | Estadístico y valor crítico | Decisión |
|:-:|---|---|
| 1 | $t_1=9{,}55$ vs $t_c=1{,}80$ ($\alpha=0{,}10$: $1{,}36$) | rechazar $H_0$ (saturado) |
| 2 a | $t_1=1{,}73$ vs $-2{,}82$ | no rechazar |
| 2 c ⚠️ | $\chi^2_1=10{,}8$ vs $2{,}09$ ($\sigma_0=0{,}5$) | no rechazar |
| 3 | $z_1=2{,}57$ vs $\pm1{,}96$ | rechazar |
| 4 a | $z_1=4{,}48$ vs $2{,}33$ | rechazar |
| 4 b | $z_1=-0{,}86$ vs $-1{,}645$ | no rechazar |
| 5 ⚠️ | $t_1=-0{,}23$ vs $1{,}70$ | no rechazar |
| 6 a | $t_1=-1{,}96$ vs $\pm2{,}06$ · IC $[2{,}59;3{,}01]$ | no rechazar |
| 6 c | falta $\sigma_0$ | 🔧 método |
| 6 d | $\sigma^2\in[0{,}172;0{,}453]$ (90 %) | — |
| 7 | $z_1=-3{,}00$ vs $-1{,}645$ | rechazar |
| 8 | $z_1=-1{,}50$ vs $-2{,}33$ | no rechazar |
| 9 | $z_1=-1{,}60$ vs $\pm1{,}96$ | no rechazar |
| 10 ⚠️ | $t_1=-3{,}68$ vs $-3{,}75$ | no rechazar |
| 11 ⚠️ | $\chi^2_1=14{,}99$ vs $13{,}1$ | no rechazar |
| 12 ⚠️ | $\chi^2_1=24{,}58$ vs $23{,}7$ | rechazar |

## 🔗 Relacionado

- Unidad: [[Unidad 9 - Prueba de hipótesis/index|Unidad 9]] · Súper Resumen: [[PYE U9 - Prueba de hipótesis (Súper Resumen)]] · checklist: [[Preguntas PYE U9]]
- TP anterior (estimación; mismos datos de TP2): [[TP7 - Estimación estadística (Guía 2025)|TP7]]
- [[Formulario PYE]] · [[Guías de ejercicios PYE]] · [[Modelos de examen PYE]]
