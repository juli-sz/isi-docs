---
tags: [pye-u9, hipotesis, ejercicios]
aliases: [Problemas aplicados U9, Problema integrador U9, Ejercicios resueltos de prueba de hipótesis]
---
# 🧪 Problemas aplicados de prueba de hipótesis

*(U9 p.17-19; TP10; modelos de parcial.)*

> [!warning] ⚠️ Qué hay de resuelto
> La presentación **plantea** los problemas de p.17-18 **sin resolverlos**. Las resoluciones de abajo son **cálculo propio** siguiendo los 6 pasos y las fórmulas de la U9; los valores críticos salen de las tablas $Z$, $t$ y $\chi^2$ (los mismos de la guía de TP). Convención de la cátedra: $S_x$ con divisor $n$ ([[Prueba de hipótesis para la media]]).

## Problemas aplicados (p.17)

### Cromo en el efluente ($\mu_0=5{,}0$ mg/L; $n=28$, $\bar x=5{,}42$, $S_x=0{,}98$)

- **a) Media, $\alpha=0{,}05$.** El incumplimiento que interesa es **superar** la norma: $H_0:\mu=5{,}0$; $H_1:\mu>5{,}0$ (derecha). $n=28<30\to t$, $\nu=27$.
  $t_1=\dfrac{5{,}42-5{,}0}{0{,}98/\sqrt{27}}=2{,}227$; $t_c=1{,}703$ → $2{,}227\ge1{,}703$ → **se rechaza**: la concentración media **supera** el límite.
- **b) Varianza, $\sigma_0^2=1{,}00$, $\alpha=0{,}10$.** $H_1:\sigma^2>1{,}00$; $\nu=27$.
  $\chi_1^2=\dfrac{28\cdot0{,}98^2}{1{,}00}=26{,}89$; $\chi_c^2=36{,}74$ → $26{,}89<36{,}74$ → **no se rechaza**: la variabilidad no excede el límite histórico.

### Rodillos de transmisión ($\mu_0=1500$ h; $n=36$, $\bar x=1438$, $S_x=185$)

- **a) $\alpha=0{,}05$, sospecha de vida menor.** $H_1:\mu<1500$ (izquierda); $n\ge30\to z$.
  $z_1=\dfrac{1438-1500}{185/\sqrt{36}}=-2{,}011$; $z_c=-1{,}645$ → **se rechaza**: la vida media real es **menor** que la garantizada.
- **c) $\alpha=0{,}01$:** $z_c=-2{,}33$ → $2{,}011<2{,}33$ → **ya no se rechaza**. *Interpretación (error tipo I):* con $\alpha=0{,}01$ se tolera solo 1 % de riesgo de acusar falsamente al proveedor, así que **se exige más evidencia**; con 5 % la evidencia alcanza, con 1 % no.
- **d) Desvío, $\sigma_0=150$ h, bilateral, $\alpha=0{,}05$.** $H_1:\sigma\neq150$; $n\ge30\to z$.
  $z_1=\dfrac{185-150}{150/\sqrt{72}}=1{,}980$; $z_c=\pm1{,}96$ → $1{,}980\ge1{,}96$ → **se rechaza**, pero **por muy poco**: los datos contradicen levemente el $\sigma=150$ h del proveedor.

### Módulo de facturación del ERP ($\mu_0=1{,}50$ s; $n=22$, $\bar x=1{,}78$, $S_x=0{,}52$)

- **a) $\alpha=0{,}05$, más lento.** $H_1:\mu>1{,}50$; $t$, $\nu=21$.
  $t_1=\dfrac{1{,}78-1{,}50}{0{,}52/\sqrt{21}}=2{,}468$; $t_c=1{,}721$ → **se rechaza**: es **más lento** que lo certificado.
- **e) Varianza, $\sigma_0=0{,}40$ s ($\sigma_0^2=0{,}16$), $\alpha=0{,}05$.** $H_1:\sigma^2>0{,}16$; $\nu=21$.
  $\chi_1^2=\dfrac{22\cdot0{,}52^2}{0{,}16}=37{,}18$; $\chi_c^2=32{,}67$ → **se rechaza**: **mayor variabilidad** que la certificada.

> [!note] Rotulado
> En el enunciado los incisos saltan de letra ($a,\ b$ · $a,\ c,\ d$ · $a,\ e$); es un defecto de edición, no hay incisos faltantes.

## Problema integrador (p.18-19)

Datos de las tres líneas (valores del enunciado; resolución propia):

| Línea | $\mu_0$ | Muestra | $\alpha$ | $H_1$ | Estadístico | Crítico | Decisión |
|---|---|---|:--:|---|---|---|---|
| **Espesor** (mm) | $2{,}50$ | $n=50$, $\bar x=2{,}53$, $S_x=0{,}18$ | 0,05 | $\neq$ (bilateral) | $z_1=1{,}179$ | $\pm1{,}96$ | **No rechaza** (valor-p $=0{,}2386$) |
| **Fallas por cuero** | $3{,}70$ | $n=18$, $\bar x=3{,}10$, $S_x=1{,}42$ | 0,05 | $<$ (izquierda) | $t_1=\dfrac{3{,}10-3{,}70}{1{,}42/\sqrt{17}}=-1{,}742$ | $-1{,}740$ ($\nu=17$) | **Rechaza** (por muy poco) |
| **Carga ERP** (s) | $4{,}00$ máx. | $n=35$, $\bar x=3{,}65$, $S_x=0{,}88$ | 0,01 | $>$ (derecha) | $z_1=\dfrac{3{,}65-4{,}00}{0{,}88/\sqrt{35}}=-2{,}353$ | $2{,}33$ | **No rechaza** |

- **Espesor:** cumple el valor nominal del cliente (el cálculo de $z_1$ y del valor-p está en [[Método del valor p]]).
- **Fallas:** las mejoras redujeron las fallas de forma significativa → **documentarlo para el informe de gestión** (p.19). El margen es mínimo ($1{,}742$ vs $1{,}740$): conviene reportar el **valor-p**.
- **ERP:** como $H_1:\mu>4{,}00$ busca detectar un **incumplimiento del máximo**, un $z_1$ negativo **cae del lado equivocado** → no hay evidencia de que supere el SLA ("el ERP cumple la especificación", p.19).

> [!warning] ⚠️ Las consignas no coinciden con el enunciado
> El enunciado pide **pruebas de hipótesis** sobre las tres variables, pero las **8 consignas** de p.18 son de **estimación (U8)**: IC al 95 % y 99 % para $\mu$, IC para $\sigma^2$ y $\sigma$, tamaño de muestra, cuadro CONFORME / NO CONFORME / INDETERMINADO. Además mencionan variables **sin datos** (temperatura del curtido, sector "Planificación" con $t(\nu=17)=2{,}110$). Parece un integrador de **U8 + U9** reciclado. La síntesis de p.19 sí corresponde a las pruebas de hipótesis (líneas EM, IQ, ISI).

> [!tip] Cómo se resuelve un integrador
> Para **cada línea**: indicar **distribución** (Normal / $t$ / $\chi^2$), **verificar condiciones** ($n$, qué parámetro), aplicar los **6 pasos** y concluir **respecto de la especificación**. Probar **media y varianza** por separado (p.19).

## Ejercicios de guía y parciales

| Ejercicio | Resultado |
|---|---|
| **TP10-1** scrap | $z_1=-3$ vs $-1{,}645$ → rechaza |
| **TP10-2** reactivo ($H_0:\mu=48$ h, $n=36$, $\bar x=47$, $S=4$, $\alpha=0{,}01$) | $z_1=\dfrac{47-48}{4/6}=-1{,}5$ vs $-2{,}33$ → **no rechaza** *(cálculo propio; la resolución de TP10 no trae el ítem)* |
| **TP10-3** vitamina | $z_1=-1{,}6$ vs $\pm1{,}96$ → no rechaza |
| **TP10-4** listón | $t_1=-3{,}68$ vs $-3{,}75$ → no rechaza |
| **TP10-5** monedas ($\sigma$ menor) | $\chi_1^2\approx14{,}99$ vs $13{,}09$ → no rechaza |
| **TP10-6** bruñido | $\chi_1^2=24{,}576$ vs $23{,}7$ → rechaza |
| **3er parcial teórico 2021 P6** ($\mu_0=400$, $H_1:\mu>400$, $n=36$, $\sum x_i=16920$, $\sum x_i^2=9392400$, $\alpha=0{,}05$) | $\bar x=470$, $S_x^2=\frac{9392400}{36}-470^2=40000\Rightarrow S_x=200$; $z_1=\dfrac{70}{200/6}=2{,}10\ge1{,}645$ → **se rechaza $H_0$** *(cálculo propio)* |

## 🔗 Relacionado
[[Pasos del test de hipótesis]] · [[Prueba de hipótesis para la media]] · [[Prueba de hipótesis para la varianza]] · [[Método del valor p]] · [[Errores tipo I y II y potencia]]
