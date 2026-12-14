---
tags: [pye-u3, examen]
aliases: [Checklist U3 PYE]
---
# ✅ Checklist U3 — Teoría de la probabilidad

*Las preguntas siguen las «preguntas para razonar» de [[U3 Probabilidades.pdf|U3]], el [[TP5-Teoria de la Probabilidad.docx|TP5]] y los parciales de años anteriores ([[2do Examen parcial teórico 2021_ Revisión del intento.pdf|2do teórico 2021]], [[Modelofinal-Catedra.docx|modelo de final]]). Mapa completo de exámenes: [[Modelos de examen PYE]]; de TP: [[Guías de ejercicios PYE]].*

## Base: experimento, espacio muestral y eventos

- [ ] Definir **experimento aleatorio** y sus 3 características → [[Experimento aleatorio y espacio muestral]]
- [ ] Definir **espacio muestral** y distinguir **finito / infinito numerable / infinito no numerable** → [[Experimento aleatorio y espacio muestral]]
- [ ] ¿Cuántos eventos se pueden definir sobre $S=\{A,R\}$? ¿Un experimento puede tener varios espacios muestrales? → [[Experimento aleatorio y espacio muestral]]
- [ ] Definir **evento** y distinguir **imposible, seguro y elemental** → [[Eventos y operaciones entre eventos]]
- [ ] Leer correctamente **«A y B»** (intersección) y **«A o B»** (unión) → [[Eventos y operaciones entre eventos]]

## Definiciones de probabilidad

- [ ] Enunciar la definición **clásica** y su condición (**equiprobabilidad**) → [[Definiciones de probabilidad]]
- [ ] ¿Cuándo conviene la definición **frecuencial** y cómo se calcula? → [[Definiciones de probabilidad]]
- [ ] Enunciar los **tres axiomas** de Kolmogorov → [[Definiciones de probabilidad]]
- [ ] Propiedades: $0\le P(A)\le1$, $P(A)+P(\bar A)=1$ → [[Definiciones de probabilidad]]
- [ ] Modelo de final: ¿qué concepto de probabilidad usar y por qué dos sucesos **no cumplen la ley de cierre**? → [[Definiciones de probabilidad]] · [[Tipos de eventos]]

## Tipos de eventos

- [ ] Diferenciar **opuestos, excluyentes, compatibles** → [[Tipos de eventos]]
- [ ] ¿Por qué los sucesos opuestos **siempre son excluyentes** (y no al revés)? (parcial 2do teórico 2021, P3) → [[Tipos de eventos]]
- [ ] Diferenciar **independientes** de **condicionales** y la regla de **con/sin reposición** → [[Tipos de eventos]]
- [ ] ¿Por qué **independiente no es lo mismo que excluyente**? → [[Tipos de eventos]]

## Reglas de cálculo

- [ ] **Regla de la adición** con eventos compatibles y excluyentes → [[Regla de la adición]]
- [ ] Dos eventos que **no pueden presentarse simultáneamente**: expresión de $P(B)$ (parcial 2do teórico 2021, P1) → [[Regla de la adición]]
- [ ] ¿Puede $P(A\ \text{o}\ B)$ ser mayor que 1? ¿Qué implica $P(A\ \text{o}\ B)=P(A)+P(B)$? → [[Regla de la adición]]
- [ ] **Regla de la multiplicación:** los **4 casos** (indep./cond., con/sin orden fijo) → [[Regla de la multiplicación]]
- [ ] Calcular «**al menos uno**» con el complemento → [[Regla de la multiplicación]]
- [ ] Extender el producto a **3 extracciones** sin reposición → [[Regla de la multiplicación]]
- [ ] Definir $P(A/B)$ y **verificar independencia** ($P(A\cap B)=P(A)P(B)$) → [[Probabilidad condicional e independencia]]
- [ ] Calcular una **condicional con tabla de contingencia** → [[Probabilidad condicional e independencia]]

## Probabilidad total y Bayes

- [ ] ¿Qué condición deben cumplir las $E_i$ para aplicar **probabilidad total**? → [[Probabilidad total]]
- [ ] Calcular $P(A)=\sum P(A/E_i)P(E_i)$ → [[Probabilidad total]]
- [ ] ¿Por qué es un **promedio ponderado**? → [[Probabilidad total]]
- [ ] Enunciar **Bayes** y nombrar **a priori, verosimilitud, a posteriori** → [[Teorema de Bayes]]
- [ ] Diferenciar $P(A/E_i)$ de $P(E_i/A)$ → [[Teorema de Bayes]]
- [ ] Verificar que las **posteriores suman 1** y **decidir** (auditar al de mayor posterior) → [[Teorema de Bayes]]
- [ ] Resolver el **problema integrador** (total + Bayes + adición + multiplicación) → [[Problema integrador de probabilidad (curtiembre)]]

## Ejercicios de práctica sugeridos (cálculo)

- [ ] **Proveedores** (U3 p.15 y p.17): $P(D)=0{,}095$; $P(P_2/D)\approx0{,}474$ → [[Probabilidad total]] · [[Teorema de Bayes]]
- [ ] **TP5 ej. 1** (embutidos, 140 piezas): a) $\tfrac{90}{140}\approx0{,}64$; b) $\tfrac{40}{140}\approx0{,}29$; c) $\approx0{,}71$; d) $\approx0{,}56$; e) $0{,}0698$; g) $0{,}0684$. Para **f y h** (una de cada tipo, sin orden): $0{,}459$ y $0{,}462$ → [[Regla de la multiplicación]]
- [ ] **TP5 ej. 2** (vuelo): $P(A/D)\approx0{,}94$; $P(D/A)\approx0{,}95$; $P(A/\bar D)\approx0{,}235$ → [[Probabilidad condicional e independencia]]
- [ ] **TP5 ej. 5** (piezas A y B): a) $0{,}0014$; b) $0{,}9264$; c) $0{,}0386$; d) $0{,}0736$ → [[Regla de la multiplicación]]
- [ ] **TP5 ej. 11 y 12** (máquinas de ensamble): $P(A)=0{,}0245$; $P(B_3/A)\approx0{,}204$ → [[Probabilidad total]] · [[Teorema de Bayes]]
- [ ] **TP5 ej. 14** (explosión del tanque): causa más probable = **acción intencional** ($\approx0{,}343$) → [[Teorema de Bayes]]
- [ ] **Parcial 2do teórico 2021, P6** (urna de 12 bolillas): **4 rojas** → [[Regla de la adición]]
