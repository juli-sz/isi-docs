---
tags: [pye-u1, examen]
aliases: [Checklist U1 PYE]
---
# ✅ Checklist U1 — Fundamentos de la Estadística

*Preguntas basadas en la presentación U1, el [[T-PREGUNTERO.pdf|pregunterio]] (sección de muestreo), el Cuestionario 2021 y el parcial teórico 2020. Las respuestas del pregunterio están en cada nota.*

## Estadística, población y muestra

- [ ] Definir **estadística** y distinguir **descriptiva** de **inferencia** → [[Estadística y método estadístico]]
- [ ] ¿Cuál es el **primer paso** de un trabajo estadístico? (describir el problema) → [[Estadística y método estadístico]]
- [ ] Definir **población** y **muestra**; **parámetro** vs **estadístico**; **censo** → [[Población y muestra]]
- [ ] ¿Cuándo una muestra es **representativa** y cuándo **confiable**? → [[Población y muestra]]
- [ ] Población **finita o infinita**; ¿cuándo el muestreo es la **única** opción (ensayos destructivos)? → [[Población y muestra]]

## Tamaño de muestra

- [ ] ¿De qué **tres factores** depende n y con qué relación (directa/inversa)? → [[Tamaño de muestra y muestra piloto]]
- [ ] Efecto de la **variabilidad** y de la **tolerancia** sobre n (pregunterio #5 y #6) → [[Tamaño de muestra y muestra piloto]]
- [ ] ¿Para qué sirve una **muestra piloto**? (pregunterio #8) → [[Tamaño de muestra y muestra piloto]]
- [ ] ¿Qué pasa con n si el **CV** de la variable aumenta (media constante)? → [[Tamaño de muestra y muestra piloto]]
- [ ] ¿Cuándo $n=N$? (error cero ⟹ censo) → [[Tamaño de muestra y muestra piloto]]

## Muestreo

- [ ] Diferenciar **probabilístico** de **no probabilístico** → [[Muestreo probabilístico]]
- [ ] Probabilidad de selección en el **MAS** (pregunterio #9) → [[Muestreo probabilístico]]
- [ ] ¿Qué condición **no** cumple un muestreo probabilístico? (pregunterio #10) → [[Muestreo probabilístico]]
- [ ] Métodos para **seleccionar al azar** (bolillero, Excel, RAN#, tabla) y fórmula $e_i=\operatorname{int}(N x_a+1)$ → [[Muestreo probabilístico]]
- [ ] **Sistemático:** calcular $p=N/n$, el **arranque** $a$ y los elementos elegidos (pregunterio #1 a #4) → [[Muestreo sistemático]]
- [ ] ¿Cuándo falla el sistemático? (**patrón periódico**) → [[Muestreo sistemático]]
- [ ] **Estratificado:** cuándo usarlo (pregunterio #7) y **repartir n proporcionalmente** → [[Muestreo estratificado y por conglomerados]]
- [ ] **Estratificado vs conglomerados**: homogéneo/heterogéneo adentro y entre grupos → [[Muestreo estratificado y por conglomerados]]
- [ ] ¿Por qué el muestreo **intencional** no sirve para inferir? → [[Muestreo no probabilístico]]

## Variables y escalas

- [ ] Definir **unidad de análisis** (en singular), **variable** y **dato** → [[Dato, unidad de análisis y variable]]
- [ ] ¿Por qué una variable debe tener **variabilidad**? → [[Dato, unidad de análisis y variable]]
- [ ] Clasificar: **cuantitativa continua/discreta**, **cualitativa nominal/ordinal** → [[Tipos de variables]]
- [ ] Diferenciar **medir** de **contar** y **nominal** de **ordinal** → [[Tipos de variables]]
- [ ] Definir las cuatro **escalas** y sus **operaciones** → [[Escalas de medición]]
- [ ] ¿Por qué 20 °C **no es el doble** de 10 °C? (intervalo vs razón) → [[Escalas de medición]]
- [ ] Regla de **bajar/subir de escala** y por qué registrar en **razón** → [[Escalas de medición]]
- [ ] Asociar **tipo de variable y escala** (p. ej. "cantidad de imágenes" = discreta de razón) → [[Escalas de medición]]

## Ejercicios de práctica sugeridos (cálculo)

- [ ] **Pregunterio #1:** $N=800$, $n=32$, número aleatorio $42857$: ¿cuánto vale el arranque $a$? → $p=25$; $a=\operatorname{int}(25\cdot0{,}42857+1)=$ **11** → [[Muestreo sistemático]]
- [ ] **Pregunterio #2:** $n=16$, $a=15$, número aleatorio $57842$: ¿cuántos elementos tiene la población? → $p=25$ ⟹ $N=$ **400** → [[Muestreo sistemático]]
- [ ] **Curtiembre (p.7-8):** sistemático con $N=600$, $n=60$ y arranque 4 → $p=10$; **4, 14, 24, …, 594**. Estratificado con 900 bovinos y 300 caprinos y $n=60$ → **45 y 15**; con $n=80$ → **60 y 20** → [[Muestreo sistemático]] · [[Muestreo estratificado y por conglomerados]]
- [ ] **TP1 (otros años) ej. 1 y 2:** clasificar las 17 expresiones (a-q) y las variables de la planilla C (recepción de materias primas). Verificá con las correcciones de [[Tipos de variables]] (humedad = continua; remito/carta de porte = nominal) → [[Tipos de variables]]
- [ ] **Guía TP ISI 2025, TP1:** clasificar las variables del diagrama de **ingreso de pieles**, de la ficha de **Inventario** y las 9 variables del **servidor** (a-i), indicando la **escala** de cada una → [[Tipos de variables]] · [[Escalas de medición]]
- [ ] **TPI 2025, U1:** armar el cuadro de clasificación de las variables del sistema **SCADA** (tiempo promedio de respuesta, n.° de cuellos de botella, trazabilidad sí/no, nivel de impacto) → [[Tipos de variables]]
