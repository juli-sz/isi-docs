---
tags: [pye-u10, regresion, ejercicios]
aliases: [Problemas integradores U10, Problema pH, Problema Motores, Problema Trazabilidad, Ejercicios resueltos de regresión]
---
# 🧪 Problemas integradores de regresión

*(U10 p.20-25; TP4; modelos de parcial.)*

## Plan de resolución de 5 pasos (p.20-25)

1. **Tabla de cálculo** de sumas de cuadrados + **diagrama de dispersión**.
2. **Sumas:** $\bar x,\ \bar y,\ S_{xx},\ S_{yy},\ S_{xy}$.
3. **Recta:** $b=S_{xy}/S_{xx}$; $a=\bar y-b\bar x$.
4. **Correlación:** $r=\dfrac{S_{xy}}{\sqrt{S_{xx}S_{yy}}}$ y $r^2=\dfrac{S_{xy}^2}{S_{xx}S_{yy}}$ + interpretación.
5. **Test sobre $\beta$:** $H_0:\beta=0$ vs $H_1:\beta\neq0$; $\nu=n-2$; $S_E^2=\dfrac{S_{yy}-S_{xy}^2/S_{xx}}{n-2}$; $t=\dfrac{b}{S_E}\sqrt{S_{xx}}$ → decisión.

Los tres usan $n=10$, $\nu=8$, $\alpha=0{,}05$, $t_c=2{,}306$ (bilateral).

## Problema 1 — pH y resistencia a la tracción (p.20-21)

Curtido al cromo: ¿el **pH** del baño de sulfato de cromo influye en la **resistencia a la tracción** (N/cm²)? 10 corridas.

| $x$ (pH) | 3,5 | 4,0 | 4,5 | 5,0 | 5,5 | 6,0 | 6,5 | 7,0 | 7,5 | 8,0 |
|---|---|---|---|---|---|---|---|---|---|---|
| $y$ (N/cm²) | 27,7 | 32,6 | 39,1 | 44,8 | 51,0 | 57,1 | 62,4 | 67,3 | 70,7 | 74,1 |

- $\bar x=5{,}75$; $\bar y=52{,}68$; $S_{xx}=20{,}625$; $S_{yy}=2387{,}836$; $S_{xy}=221{,}05$.
- $b=\dfrac{221{,}05}{20{,}625}=10{,}7176$; $a=52{,}68-10{,}7176\cdot5{,}75=-8{,}9461$ → $\boxed{\hat y=-8{,}9461+10{,}7176\,x}$.
- $r=\dfrac{221{,}05}{\sqrt{20{,}625\cdot2387{,}836}}=0{,}9961$; $r^2=0{,}9922$ → correlación positiva **muy buena**; **el 99,22 %** de la variación de la resistencia lo explica el pH.
- $S_E^2=\dfrac{2387{,}836-2369{,}1201}{8}=2{,}3395$; $S_E=1{,}5295$; $t=\dfrac{10{,}7176}{1{,}5295}\sqrt{20{,}625}=31{,}82>2{,}306$ → **se rechaza $H_0$**: el pH tiene **efecto lineal significativo** sobre la resistencia; la recta puede usarse para predecir.

## Problema 2 — Motores: volumen procesado y consumo (p.22-23)

¿El **volumen de cuero procesado** por turno (kg) permite predecir el **consumo eléctrico** (kWh)?

| $x$ (kg) | 500 | 700 | 900 | 1100 | 1300 | 1500 | 1700 | 1900 | 2100 | 2300 |
|---|---|---|---|---|---|---|---|---|---|---|
| $y$ (kWh) | 178 | 206 | 245 | 281 | 315 | 354 | 390 | 426 | 460 | 511 |

- $\bar x=1400$; $\bar y=336{,}6$; $S_{xx}=3\,300\,000$; $S_{yy}=110\,948{,}4$; $S_{xy}=604\,600$.
- $b=0{,}18321$; $a=336{,}6-0{,}18321\cdot1400=80{,}103$ → $\boxed{\hat y=80{,}103+0{,}18321\,x}$.
- $r=0{,}999196$; $r^2=0{,}998392$ → correlación positiva **prácticamente perfecta**; **99,84 %** explicado.
- $S_E^2=22{,}2939$; $S_E=4{,}72165$; $t=70{,}49>2{,}306$ → **se rechaza $H_0$**: el volumen tiene efecto lineal significativo; el modelo sirve para **presupuestar energía por turno**.

## Problema 3 — Trazabilidad: registros RFID y tiempo de respuesta (p.24-25)

A más **registros RFID** consultados simultáneamente, ¿crece el **tiempo de respuesta** del servidor? 10 consultas de prueba.

| $x$ (registros) | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 | 1000 |
|---|---|---|---|---|---|---|---|---|---|---|
| $y$ (tiempo) | 128 | 136 | 147 | 154 | 163 | 170 | 178 | 185 | 196 | 203 |

- $\bar x=550$; $\bar y=166$; $S_{xx}=825\,000$; $S_{yy}=5648$; $S_{xy}=68\,200$.
- $b=\dfrac{68\,200}{825\,000}=0{,}08267$; $a=166-0{,}08267\cdot550=120{,}5333$ → $\boxed{\hat y=120{,}5333+0{,}08267\,x}$.
- $r=0{,}999103$; $r^2=0{,}998206$ → **prácticamente perfecta**; 99,82 % explicado.
- $S_E^2=1{,}2667$; $S_E=1{,}12546$; $t=66{,}72>2{,}306$ → **se rechaza $H_0$**: el modelo sirve para **gestión de capacidad del servidor**.

> [!warning] ⚠️ Detalles del material
> - **Problema 3:** en la tabla de cálculo de la presentación los productos cruzados $(x_i-\bar x)(y_i-\bar y)$ salen **desordenados** (texto superpuesto); los totales ($S_{xx}=825\,000$, $S_{yy}=5648$, $S_{xy}=68\,200$) son correctos.
> - Las **unidades** de $y$ en el problema 3 **no se indican** en el enunciado ("tiempo de respuesta del servidor").
> - **Verificación:** se recalcularon las tres rectas, $r^2$, $S_E$ y $t$ con los datos de las tablas y **coinciden** con la presentación.
> - Con $r^2$ tan altos el test de $\beta$ resulta casi trivial; en el examen igual **hay que plantearlo y concluir**.

## Ejercicios de TP4 (resueltos con los datos de la guía)

| Ejercicio | Recta $\hat y=a+bx$ | $r$ | $r^2$ | Predicción |
|---|---|:--:|:--:|---|
| **TP4-1** semanas → autos ($n=6$, incluye $x=12,\ y=21$) | $12{,}447+0{,}8977\,x$ | $0{,}874$ | $0{,}764$ | $x=8$: $19{,}6$ |
| **Par_1A_07 ítem 3** ($n=5$) | $11{,}179+1{,}2545\,x$ | $0{,}934$ | $0{,}8725$ | $x=8$: $21{,}2$ |
| **TP4-2** trabajos → CPU | $2\,x$ | $0{,}9325$ | $0{,}8696$ | $x=3{,}5$: $7$ |
| **TP4-3** velocidad aire → evaporación | $0{,}0692+0{,}0038\,x$ | $0{,}9515$ | $0{,}9053$ | $x=190$: $\approx0{,}797$ |
| **TP4-4** temperatura → elasticidad | $76{,}79+0{,}4028\,x$ | $0{,}9412$ | $0{,}8859$ | $x=115$: $123{,}1$ |
| **TP4-5** humedad → agua del material | $-0{,}9495+0{,}2690\,x$ | $0{,}9144$ | $0{,}8362$ | $x=40$: $9{,}81$ |
| **TP4-6** fuerza → alargamiento | $0{,}7200+0{,}1184\,x$ | $0{,}9989$ | $0{,}9978$ | $x=55$: $7{,}23$ |
| **TP4-7** viscosidad → desgaste | $234{,}07-3{,}5086\,x$ | $-0{,}9378$ | $0{,}8794$ | $x=30$: $128{,}8$ |
| **TP4-8** horas de estudio → nota | $39{,}60+1{,}537\,x$ | $0{,}891$ | $0{,}793$ | $x=30$: $85{,}7$ |
| **TP4-9** tiempo → pérdida de peso | $1{,}1138+0{,}0022\,x$ | $0{,}210$ | $0{,}044$ | $x=20$: $1{,}158$ |

*(Cálculo propio; coinciden con las resoluciones de TP4 salvo redondeos. El TP4-10 —pureza de oxígeno— no tiene la tabla de datos transcripta.)*

## 🔗 Relacionado
[[Método de mínimos cuadrados]] · [[Coeficiente de determinación]] · [[Inferencia para la pendiente]] · [[Error estándar de la estimación en regresión]] · [[Regresión y correlación en Excel]]
