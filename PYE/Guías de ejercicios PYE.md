---
title: Guías de ejercicios de PYE
description: Mapa de cada trabajo práctico de la Guía 2025 (vigente) y de la Guía 2020 con la nota Wiki que sirve para resolverlo y con su nota resuelta.
tags: [pye, guias, examen]
aliases: [Guías de TP PYE, Mapa de TP PYE]
---

# 📝 Guías de ejercicios de PYE

Leyenda: ✔️ **resuelto** (en la nota resuelta del TP o con un ejemplo equivalente en la Wiki) · 🔧 **se explica el método** (el dato o el cálculo completo no está resuelto) · 🖼️ **depende de una figura o planilla** de la guía · ⚠️ **a confirmar con la cátedra** (enunciado inconsistente, clave dudosa o resolución de otro año con errores).

> [!info] Qué guías hay y cuál usar
> - **Guía 2025** ([[CampusPYE-2025/Guia TP ISI 2025.pdf|Guía TP ISI 2025]]): es la **vigente**. 9 TP, problemas ambientados en la **Central de datos de la curtiembre «Pieles del Litoral»**. Está resuelta **completa** en [[GuiaTP2025/index|GuiaTP2025]] (una nota por TP).
> - **Guía 2020** ([[GUIA TP P&E 2020.pdf|Guía TP P&E 2020]]): 10 TP más cortos y clásicos, con las resoluciones de la carpeta `Otros años/` en `.docx`. Sirve como **práctica extra**: casi todos los ejercicios complementarios de la Guía 2025 son los mismos de 2020 (ver las equivalencias de cada parte).
> - [[Para resolver ejercicios.docx|Para resolver ejercicios]]: guía **paso a paso** por tipo de TP (numeración 2020: TP.1 a TP.10).
> - **Programa 2025** ([[CampusPYE-2025/programa alumnos.pdf|programa]]): los **trabajos prácticos de la guía no son obligatorios** (no hay entrega ni recuperatorio). Sí son **obligatorios** el **TPI** (trabajo integrador con entregas en fecha) y los **trabajos de laboratorio con software (R/Excel)**: sin ellos no se aprueba la materia. Más en [[#🎓 TPI 2025 — Trabajo integrador guiado|TPI 2025]] y en [[Ruta de estudio PYE]].

## 🔀 Equivalencias de numeración entre guías

| Tema | Unidad | Guía 2025 | Guía 2020 |
| :--- | :---: | :---: | :---: |
| Métodos estadísticos · variables y escalas | U1 | **TP1** | TP1 (ej. 1-2) |
| Estadística descriptiva (frecuencias, posición, dispersión, asimetría, cajas) | U2 | **TP2** | TP1 (frecuencias) + TP2 (posición) + TP3 (dispersión) |
| Teoría de probabilidad | U3 | **TP3** | **TP5** |
| Variables aleatorias (esperanza, varianza) | U4 | **TP4** | **TP6** |
| Distribuciones discretas | U5 | **TP5** | **TP7** |
| Distribuciones continuas (normal) | U6 | **TP6** | **TP8** |
| Teoría de las muestras | U7 | sin TP propio (solo integrador U3-7 y TPI) | sin TP propio |
| Estimación | U8 | **TP7** | **TP9** |
| Decisión estadística (prueba de hipótesis) | U9 | **TP8** | **TP10** |
| Correlación y regresión | U10 | **TP9** | **TP4** (Ajustamiento y correlación) |

> [!warning] ⚠️ El orden cambia
> En 2025 la **regresión va al final** (TP9), igual que en la teoría actual (U10). En 2020 era el **TP4**, antes de probabilidad. Por eso «Estimación» es el **TP7** en 2025 y el **TP9** en 2020, y «Decisión» es el **TP8** en 2025 y el **TP10** en 2020.

---

# A. Guía 2025 (la vigente)

Archivo: [[CampusPYE-2025/Guia TP ISI 2025.pdf|Guía TP ISI 2025]] (56 págs.; tablas de la cátedra al final, pp. 54-56). Los ⚠️ de cada ejercicio están explicados en su nota resuelta.

## TP1 — Los métodos estadísticos (págs. 2-3) · U1

Resolución completa: [[TP1 - Los métodos estadísticos (Guía 2025)|TP1 resuelto]] · Unidad: [[Unidad 1 - Fundamentos de la Estadística/index|Unidad 1]]

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| 1 (p.2) | Diagrama de ingreso de pieles a la curtiembre: clasificar las variables de los puntos de control y dar la escala de cada una (**14 variables** en la resolución) | [[Tipos de variables]] · [[Escalas de medición]] | ✔️ ⚠️ 🖼️ |
| 2 (p.3) | Ficha de **Inventario** (materiales de mantenimiento): enumerar y clasificar variables | [[Tipos de variables]] · [[Escalas de medición]] | ✔️ ⚠️ 🖼️ |
| 3 (p.3) | **Central de datos**: clasificar las variables del servidor (a-i: tipo de servidores web, cantidad de transacciones, fallas en el inicio, tiempo de espera, clase de errores, % de transacciones terminadas, temperatura ambiente, veces que suena la alarma, nivel de saturación) y dar la escala | [[Tipos de variables]] · [[Dato, unidad de análisis y variable]] | ✔️ ⚠️ |
| — | Muestreo y tamaño de muestra: **no hay ejercicio** en la guía (se evalúa con el pregunterio y los cuestionarios) | [[Muestreo probabilístico]] · [[Muestreo sistemático]] · [[Muestreo estratificado y por conglomerados]] · [[Tamaño de muestra y muestra piloto]] | 🔧 |

## TP2 — Estadística descriptiva (págs. 4-16) + integrador U1-2 (p. 21) · U2

Resolución completa: [[TP2 - Estadística descriptiva (Guía 2025)|TP2 resuelto]] · Unidad: [[Unidad 2 - Estadística descriptiva/index|Unidad 2]]

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| Teoría (pp.4-5) | Medidas de posición y dispersión, asimetría de Pearson, caja y bigotes; fórmulas para datos agrupados | [[Media, mediana y moda]] · [[Cuartiles, deciles y percentiles]] · [[Medidas de dispersión]] · [[Asimetría]] · [[Diagrama de cajas y bigotes]] | ✔️ |
| Caso introductorio (pp.5-6) | Organizar cada variable en tablas de frecuencias, graficar, interpretar y justificar para qué sirve | [[Distribución de frecuencias]] · [[Gráficos de datos]] | ✔️ |
| Caso I · 1 | ¿Saturado el servicio de aplicaciones? (n = 12; especificación 15 ± 5; reducir a la mitad; asimetría) | [[Propiedades de media y varianza]] · [[Asimetría]] · [[Coeficiente de variación]] | ✔️ |
| Caso I · 2 | ¡No te pases de tiempo de respuesta! (especificación, centrado, variabilidad absoluta y relativa, caja) | [[Medidas de dispersión]] · [[Coeficiente de variación]] · [[Diagrama de cajas y bigotes]] | ✔️ ⚠️ |
| Caso I · 3 | El algoritmo bajo sospecha (complejidad 0,6 · 1,2 · 0,9 · 1,0 · 0,6 · 0,8; especificación 1,1 ± 0,2) | [[Medidas de dispersión]] · [[Coeficiente de variación]] | ✔️ ⚠️ |
| Caso I · 4 | Conexiones inestables, datos erróneos (paquetes perdidos A y B: caja, variabilidad, asimetría, atípicos) | [[Diagrama de cajas y bigotes]] · [[Asimetría]] | ✔️ ⚠️ |
| Caso I · 5 | Configuración de caché (control, caja, variabilidad y asimetría) | [[Diagrama de cajas y bigotes]] · [[Asimetría]] | ✔️ ⚠️ |
| Caso II · 6 | Despliegues y desempeño: tabla de frecuencias antes/después, medidas, histogramas, asimetría | [[Distribución de frecuencias]] · [[Media, mediana y moda]] · [[Asimetría]] · [[Gráficos de datos]] | ✔️ ⚠️ |
| Caso II · 7-8 | Optimización excesiva y tiempo de inactividad: tablas a partir de **histogramas** (marcas de clase) y medidas aproximadas | [[Distribución de frecuencias]] · [[Frecuencias acumuladas]] · [[Gráficos de datos]] | ✔️ ⚠️ 🖼️ |
| Compl. 9-11 | Válvulas defectuosas (23 cajas), valorando el trabajo, horas extras: datos **sin agrupar** (orden, rango, cuartiles, caja, CV, asimetría) | [[Media, mediana y moda]] · [[Cuartiles, deciles y percentiles]] · [[Diagrama de cajas y bigotes]] · [[Medidas de dispersión]] | ✔️ |
| Compl. 12-16 | Ignición, máquinas, humedad, superficie, agua segura: **datos agrupados** (marca de clase, tabla, histograma y polígono, Q1/Q3, caja, Pearson, porcentajes) | [[Distribución de frecuencias]] · [[Frecuencias acumuladas]] · [[Cuartiles, deciles y percentiles]] · [[Asimetría]] | ✔️ |
| Compl. 13 i), 21 | Medidas resumen y caja **con Excel** | [[Estadística descriptiva con Excel]] | ✔️ |
| Compl. 17-19 | Evaluación del rendimiento de dos servidores (A: $\bar x=4958$, $S=130$; B: $\bar x=5191$, $S=154$); precisión en el consumo de RAM de dos aplicaciones; temperatura de dos UPS: **dispersión absoluta y relativa** | [[Coeficiente de variación]] · [[Medidas de dispersión]] | ✔️ |
| Compl. 20 | «¡Ahora ustedes!»: examen de Estadística (84 puntos; media 76, desvío 10) contra el de Física (90; media 82, desvío 16): ¿en cuál sobresalió más? | [[Variable estandarizada]] | ✔️ |
| Compl. 21-22 | Rendimiento de 50 servidores (≥ 11,6 operaciones por watt, **con Excel** y caja); errores del sistema SCADA durante 28 días | [[Estadística descriptiva con Excel]] · [[Diagrama de cajas y bigotes]] · [[Asimetría]] · [[Medidas de dispersión]] | ✔️ |
| Compl. 23-24 | Menor variabilidad (método A contra B) y buena elección entre dos máquinas: **comparar cajas** y fundamentar con un informe | [[Diagrama de cajas y bigotes]] · [[Coeficiente de variación]] · [[Asimetría]] | ✔️ |
| Integrador U1-2 (p.21) | Carlos, «¿Buen rendimiento?»: ojiva → tabla de lotes, especificación 72 ± 1,5, cuartil 2 < 70,5 y probabilidad de un lote | [[Frecuencias acumuladas]] · [[Distribución de frecuencias]] · [[Cuartiles, deciles y percentiles]] · [[Medidas de dispersión]] · [[Definiciones de probabilidad]] | ✔️ 🖼️ |

> [!tip] Equivalentes de 2020
> Compl. 9 (válvulas) = TP2 2020 ej. 5; 12 (ignición) = TP1 ej. 8 y TP2 ej. 7; 13 (máquinas) = TP1 ej. 4; 14 (humedad) = TP1 ej. 9; 15 (superficie) = TP1 ej. 10; 16 (agua) = TP1 ej. 11; 17 = TP3 ej. 5; 18 = TP3 ej. 6; 20 = TP3 ej. 8; 21 (50 servidores) = TP3 ej. 9; 22 (errores SCADA) = TP1 ej. 3. Ver la [[#B. Guía 2020|Guía 2020]].

## TP3 — Teoría de probabilidad (págs. 17-20) · U3

Resolución completa: [[TP3 - Teoría de probabilidad (Guía 2025)|TP3 resuelto]] · Unidad: [[Unidad 3 - Teoría de la probabilidad/index|Unidad 3]]

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| 1 | Incidentes críticos (tabla por tipo de componente y prioridad): simples y unión; **dos incidentes con reposición** (a-d) y **sin reposición** (e-f) | [[Definiciones de probabilidad]] · [[Regla de la adición]] · [[Regla de la multiplicación]] | 🔧 ⚠️ |
| 2 | ¡Se pronostica un buen proceso! (datos de la muestra antes/después del TP2: probabilidad empírica, condicional, dos segundos) | [[Definiciones de probabilidad]] · [[Probabilidad condicional e independencia]] · [[Regla de la multiplicación]] | ✔️ ⚠️ |
| 3 | Eficiencia del sistema de gestión de lotes (probabilidad condicional con tabla) | [[Probabilidad condicional e independencia]] | ✔️ |
| 4 | Calidad de registros de lotes (tabla de contingencia de 1000 registros: marginal, unión, condicional) | [[Regla de la adición]] · [[Probabilidad condicional e independencia]] | ✔️ ⚠️ |
| 5 | Reutilización de módulos (unión, «solo uno», condicional) | [[Eventos y operaciones entre eventos]] · [[Regla de la adición]] | ✔️ |
| 6 | Auditoría de bits y pieles (registros tipo A y B: ambos, ninguno, uno sí y otro no, al menos uno) | [[Regla de la multiplicación]] · [[Tipos de eventos]] | ✔️ |
| 7 | ¿De dónde salió la falla? (tres máquinas) | [[Probabilidad total]] · [[Teorema de Bayes]] | ✔️ |
| 8 | ¡Tenemos una piel defectuosa! ¿Quién fue la culpable? | [[Teorema de Bayes]] | ✔️ |
| Compl. 9-10 | Dos componentes en serie; dos motores (falla solo si fallan ambos) | [[Regla de la multiplicación]] · [[Tipos de eventos]] | ✔️ |
| Compl. 11-12 | Tres planos analíticos; explosión del tanque de GNL | [[Probabilidad total]] · [[Teorema de Bayes]] | ✔️ |
| Integrador U1-2 (p.21) | Probabilidad de un lote del problema de Carlos (ver TP2) | [[Definiciones de probabilidad]] · [[Tipos de eventos]] | ✔️ |
| — | Caso integrador de la teoría (curtiembre «Cueros del Norte») | [[Problema integrador de probabilidad (curtiembre)]] | ✔️ |

> [!tip] Equivalentes de 2020
> Ítem 3 = TP5 2020 ej. 2; ítem 4 = ej. 3; ítem 5 = ej. 4; ítem 6 = ej. 5; ítem 7 = ej. 11; ítem 8 = ej. 12; compl. 9, 10, 11 y 12 = ej. 7, 8, 13 y 14.

## TP4 — Variables aleatorias (págs. 22-25) · U4

Resolución completa: [[TP4 - Variables aleatorias (Guía 2025)|TP4 resuelto]] · Unidad: [[Unidad 4 - Variable aleatoria/index|Unidad 4]]

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| 1 | Control de fallas en el pelambre: verificar la distribución, $E(X)$, $P(X\le2)$, $P(X>3)$ | [[Distribución de probabilidad discreta]] · [[Esperanza matemática]] · [[Función de distribución acumulada]] | ✔️ |
| 2 | Efluentes: función masa, gráficos de barras y lineal, probabilidades de riesgo | [[Distribución de probabilidad discreta]] · [[Función de distribución acumulada]] | ✔️ ⚠️ |
| 3 | Residuos sólidos: uso de $F(x)$ ($P(X<3)$, $P(X\ge1)$, entre 1 y 4, $P(X>3)$) | [[Función de distribución acumulada]] | ✔️ |
| 4 | Densidad uniforme de la temperatura de los procesadores (58 a 68 °C; el título de la guía dice «Humedad después del remojo»): graficar $f(y)$, $E(Y)$ por integral o geometría, probabilidad en un intervalo | [[Distribución de probabilidad continua]] · [[Esperanza matemática]] | ✔️ ⚠️ 🖼️ |
| 5 | Tiempo de entrega: validar la densidad, probabilidades, media, varianza y desvío | [[Distribución de probabilidad continua]] · [[Esperanza matemática]] · [[Varianza de una variable aleatoria]] | ✔️ |
| 6 | Tiempo de estabilización de la base de datos (título: «Tiempo de difusión del químico neutralizante»): probabilidades y $E(Y)$; la densidad **no cierra** (ver la nota resuelta) | [[Distribución de probabilidad continua]] · [[Esperanza matemática]] | ⚠️ |
| Compl. 7-10 | Valores 0 a 3 con 1/8, 3/8, 3/8, 1/8; seis valores equiprobables; caídas del sistema; distribución con un dato faltante | [[Esperanza matemática]] · [[Varianza de una variable aleatoria]] · [[Propiedades de la esperanza y la varianza]] | ✔️ ⚠️ |
| — | Decisiones con esperanza (inversor, paraguas): **no hay ejercicio equivalente** en la guía 2025 (sí en TP6 2020 ej. 5-6) | [[Decisiones con esperanza matemática]] | 🔧 |

> [!tip] Equivalentes de 2020
> Compl. 7, 8, 9 y 10 = TP6 2020 ej. 1, 2, 3 y 4.

## TP5 — Distribuciones discretas (págs. 26-31) · U5

Resolución completa: [[TP5 - Distribuciones discretas (Guía 2025)|TP5 resuelto]] · Unidad: [[Unidad 5 y 6 - Distribuciones de probabilidad/index|Unidades 5 y 6]]

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| Caso I · 1 | Detección automatizada de fallas en 20 turnos ($p=0{,}08$): ninguna y «más de 3» | [[Distribución binomial]] · [[Distribución binomial acumulada]] | ✔️ |
| Caso I · 2 | Alertas por fallas eléctricas (promedio por 100 h) | [[Distribución de Poisson]] · [[Proporcionalidad en Poisson]] | ✔️ |
| Caso II · 3 | Inspección de pieles crudas (lote de 50, 8 con defecto, muestra de 10) | [[Distribución hipergeométrica]] | ✔️ |
| Caso II · 4 | Defectos y monitoreo: binomial (15 pieles) y **Poisson como evento raro** (porosidad por turno) | [[Distribución binomial]] · [[Aproximaciones entre distribuciones]] · [[Proporcionalidad en Poisson]] | ✔️ |
| Caso III · 5 | Sistema de deshumidificación: «8 o más sin deterioro», «al menos 2», comparar con el sistema que funciona | [[Distribución binomial acumulada]] · [[Cómo elegir la distribución]] | ✔️ ⚠️ |
| Compl. 6-11 | Personas que viajan, ocho bits, condensadores, calefacción solar, naranjas (y cuántas muestras esperar) | [[Distribución binomial]] · [[Distribución binomial acumulada]] | ✔️ |
| Compl. 12-17, 21 | Rayos gamma, fusibles, cargamentos, hojalata, alergia, lente, partículas | [[Distribución de Poisson]] · [[Proporcionalidad en Poisson]] · [[Aproximaciones entre distribuciones]] | ✔️ |
| Compl. 18-20, 23, 25 | Estudiantes insatisfechos, grabadoras, equipo de 14 con 5 ingenieros, Depto. de Sistemas, alfajores | [[Distribución hipergeométrica]] | ✔️ |
| Compl. 22 | Graduación de estudiantes ($p=0{,}4$, 5 elegidos) | [[Distribución binomial]] · [[Distribución binomial acumulada]] | ✔️ |
| Compl. 24 | Seguros médicos (enfermedad rara, 3000 personas) | [[Aproximaciones entre distribuciones]] · [[Distribución de Poisson]] | ✔️ |
| — | Cómo decidir el modelo de cada ítem | [[Cómo elegir la distribución]] | ✔️ |

> [!tip] Equivalentes de 2020
> Los complementarios 6 a 25 son los ejercicios 1 a 13 y 15 a 21 del TP7 2020 (el ej. 14, doce equipos productores de energía, no está en 2025).

## TP6 — Distribuciones continuas (págs. 32-37) con integrador U3-7 · U6

Resolución completa: [[TP6 - Distribuciones continuas (Guía 2025)|TP6 resuelto]] · Unidad: [[Unidad 5 y 6 - Distribuciones de probabilidad/index|Unidades 5 y 6]]

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| 1 | Practicamos la **búsqueda en tabla**: caso directo ($12\le x\le28$, $8\le x\le12$, …) e inverso | [[Manejo de la tabla normal (casos)]] · [[Tabla normal estándar de la cátedra]] · [[Variable estandarizada z]] | ✔️ ⚠️ |
| 2-4 | Retoman los problemas 1, 2 y 4 de la guía 2 (solicitudes, tiempo de respuesta, paquetes perdidos): probabilidad fuera de especificación y valor límite | [[Distribución normal]] · [[Manejo de la tabla normal (casos)]] | ✔️ ⚠️ |
| 5-6 | Control de vibraciones críticas | [[Distribución normal]] · [[Variable estandarizada z]] | ✔️ |
| 7-8 | Tiempo de mantenimiento ($\mu=4{,}2$ h, $\sigma=0{,}7$ h); precisión en la dosificación | [[Manejo de la tabla normal (casos)]] | ✔️ |
| 9 | Ergonomía (alcance frontal): «separa al 95 % inferior» | [[Manejo de la tabla normal (casos)#Casos inversos (búsqueda inversa)\|Casos inversos]] | ✔️ ⚠️ |
| 10 | ¡El tiempo es oro! (carga de químicos: intervalos y tiempo mínimo para una alerta) | [[Manejo de la tabla normal (casos)]] · [[Variable estandarizada z]] | ✔️ |
| Compl. 11-13 | Resistencia a la rotura de las fibras; tiempo de atención en una estación de servicio; tiempo de un examen parcial (60 alumnos) | [[Manejo de la tabla normal (casos)]] · [[Distribución normal]] | ✔️ |
| Integrador U3-7 (pp.36-37) | Martín: antivirus (binomial, tabla de $f(x)$ y $F(x)$, condiciones), llamadas (normal y cuartil 1), ART (hipergeométrica), pendrives (densidad uniforme) | [[Problema integrador de distribuciones]] · [[Distribución binomial]] · [[Distribución hipergeométrica]] · [[Distribución normal]] | ✔️ ⚠️ |

> [!warning] ⚠️ Una misma consigna, dos lecturas
> El ítem 9 de 2025 dice **«95 % inferior»** y su equivalente de 2020 (TP8 ej. 4) dice **«95 % superior»**: dan valores distintos. Detalle en [[Manejo de la tabla normal (casos)]]. Además el TP8 ej. 1 llama «normal estándar» a una normal con $\mu=20$ y $\sigma^2=64$ ([[Variable estandarizada z]]).

> [!tip] Equivalentes de 2020
> Ítem 1 = TP8 2020 ej. 1; compl. 11, 12 y 13 = TP8 ej. 6, 7 y 8.

## TP7 — Estimación estadística (págs. 38-41) · U8

Resolución completa: [[TP7 - Estimación estadística (Guía 2025)|TP7 resuelto]] · Unidad: [[Unidad 8 - Estimación de parámetros/index|Unidad 8]] · Equivale al **TP9 de 2020**

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| Fórmulas (p.38) | Cuadro de estimación (puntual, media con σ conocida/desconocida, varianza, desvío, tamaño de muestra) | [[Cuadro resumen de intervalos de confianza]] · [[Error estándar, confianza y precisión]] | ✔️ |
| 1 | Juego axial en ejes: estimación puntual **no viciada y viciada** de la media; varianza y su corrección | [[Estimación puntual y propiedades de los estimadores]] · [[Varianza corregida]] | ✔️ |
| 2-3 | Retoman los problemas 1 y 2 de la guía 2: IC de la media (95 % y 99 %), error, IC de la varianza | [[Intervalo de confianza para la media (muestra grande)]] · [[Intervalo de confianza para la varianza (chi cuadrado)]] · [[Error estándar, confianza y precisión]] | ✔️ |
| 4-6 | Retoman los problemas 6, 7 y 8 del TP2 (**antes y después** del cambio; dos muestras; tiempo de inactividad): puntual sesgada e insesgada de la media, IC al 99 % y error, varianza puntual e IC al 99 %, **tamaño de muestra** (tolerancia 8 %, confianza 90 %) y conclusión | [[Estimación puntual y propiedades de los estimadores]] · [[Intervalo de confianza para la media (muestra grande)]] · [[Intervalo de confianza para la varianza (chi cuadrado)]] · [[Tamaño de muestra para la media]] | 🔧 ⚠️ |
| Compl. 7, 9 | Concentración de zinc; semillas de girasol (IC del desvío) | [[Intervalo de confianza para la media (muestra grande)]] · [[Intervalo de confianza para el desvío (muestra grande)]] | ✔️ ⚠️ |
| Compl. 8 | Desgaste de cuchillas de descarnado ($n=17$; $\bar x=3{,}42$ g; $S=0{,}68$ g; IC al 99 %) | [[Intervalo de confianza para la media (muestra pequeña, t de Student)]] | ✔️ |
| Compl. 10 | Datos de los complementarios de la guía 2: puntual, IC de la media (99 %) y de la varianza (95 %), tamaño de muestra | [[Varianza corregida]] · [[Intervalo de confianza para la varianza (chi cuadrado)]] · [[Tamaño de muestra para la media]] | 🔧 ⚠️ |
| Compl. 11 | Monedas de 25 centavos ($n=24$; $S=0{,}049$ g): IC al 95 % del **desvío** y comparación con el equipo antiguo ($\sigma=0{,}062$ g) | [[Intervalo de confianza para la varianza (chi cuadrado)]] | ✔️ |
| — | Proporciones: **no hay ejercicio** en la guía; sí están en el programa | [[Intervalo de confianza para la proporción]] · [[Tamaño de muestra para la proporción]] | 🔧 |
| — | Problemas aplicados resueltos de la unidad | [[Problemas aplicados de estimación (resueltos)]] | ✔️ |

> [!tip] Equivalentes de 2020
> Ítem 1 = TP9 2020 ej. 1 (cinco tiempos); compl. 7, 8, 9, 10 y 11 = ej. 4, 5, 6, 7 y 8.

## TP8 — Teoría de la decisión estadística (págs. 42-45) · U9

Resolución completa: [[TP8 - Teoría de la decisión estadística (Guía 2025)|TP8 resuelto]] · Unidad: [[Unidad 9 - Prueba de hipótesis/index|Unidad 9]] · Equivale al **TP10 de 2020**

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| Teoría (p.42) | Los **6 pasos** del test (hipótesis, datos, estadístico, $\alpha$, regla de decisión, conclusión) | [[Pasos del test de hipótesis]] · [[Cuándo usar z, t o chi cuadrado en pruebas]] | ✔️ |
| 1-2 | Retoman los problemas 1 y 2 de la guía 2: 1) test de la media ($\mu=20$ solicitudes/s) al 95 % y al 90 %, **relación con el IC** e informe; 2) test de la media (por debajo de 2,5 s) y de la **varianza** al 1 % y sus IC | [[Prueba de hipótesis para la media]] · [[Nivel de significación y región crítica]] · [[Hipótesis nula y alternativa]] | ✔️ ⚠️ |
| 3-5 | Retoman los problemas 6, 7 y 8: test de la media y **del desvío** (nueva configuración del servidor, tiempo de inactividad) | [[Prueba de hipótesis para la media]] · [[Prueba de hipótesis para la varianza]] | ✔️ ⚠️ 🔧 |
| 6 | Residuo peligroso (cromo total): test de la media, IC al 95 %, test de la variabilidad, IC al 90 % de la varianza | [[Prueba de hipótesis para la media]] · [[Prueba de hipótesis para la varianza]] · [[Intervalo de confianza para la varianza (chi cuadrado)]] | ✔️ ⚠️ |
| Compl. 7-9 | ¿Disminuyó el scrap?; nuevo reactivo; vitamina en envases (bilateral) | [[Prueba de hipótesis para la media]] · [[Hipótesis nula y alternativa]] | ✔️ |
| Compl. 10 | Resistencia a la rotura del listón (muestra chica, $t$) | [[Prueba de hipótesis para la media]] · [[Cuándo usar z, t o chi cuadrado en pruebas]] | ✔️ ⚠️ |
| Compl. 11-12 | Monedas (variabilidad menor, cola izquierda); bruñido de obleas (cola derecha) | [[Prueba de hipótesis para la varianza]] | ✔️ ⚠️ |
| — | **Errores tipo I y II**, potencia y método del valor $p$ (en la guía solo aparecen como preguntas dentro de los casos) | [[Errores tipo I y II y potencia]] · [[Método del valor p]] · [[Lógica de la prueba de hipótesis]] | 🔧 |
| — | Problemas aplicados e integrador de la unidad | [[Problemas aplicados de prueba de hipótesis]] | ✔️ |

> [!tip] Equivalentes de 2020
> Compl. 7 a 12 = TP10 2020 ej. 1 a 6.

## TP9 — Correlación y regresión (págs. 46-51) con integradores (págs. 52-53) · U10

Resolución completa: [[TP9 - Correlación y regresión (Guía 2025)|TP9 resuelto]] · Unidad: [[Unidad 10 - Regresión y correlación/index|Unidad 10]] · Equivale al **TP4 de 2020**

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| Formulario (p.46) | Correlación, regresión y **test de hipótesis para la pendiente** ($t$ con $n-2$ grados de libertad); cuadro de calidad del ajuste (p.51) | [[Inferencia para la pendiente]] · [[Coeficiente de determinación]] | ✔️ ⚠️ |
| 1 | Caso I: carga del servidor y tiempo de respuesta (dispersión, Pearson, recta, $r^2$, test de la pendiente, valor límite) | [[Regresión lineal simple]] · [[Método de mínimos cuadrados]] · [[Coeficiente de correlación de Pearson]] · [[Inferencia para la pendiente]] | ✔️ |
| 2 | Caso I: meses sin actualizar e incidentes de seguridad | [[Método de mínimos cuadrados]] · [[Coeficiente de determinación]] · [[Inferencia para la pendiente]] | ✔️ |
| 3 | Desempeño en calidad (6 operarios: semanas y lotes inspeccionados; ítem f: test $\beta<0$) | [[Método de mínimos cuadrados]] · [[Inferencia para la pendiente]] | ✔️ |
| Compl. 1-2, 5 | Trabajos de cómputo y CPU; velocidad del aire y evaporación; horas de estudio y puntaje | [[Problemas integradores de regresión]] · [[Coeficiente de determinación]] | ✔️ |
| Compl. 3-4, 6, 8 | Embarques por camión, semanas de experiencia, soldadura, extracción: recta, $r$, $r^2$ y test de la pendiente | [[Método de mínimos cuadrados]] · [[Sumas de cuadrados y variación explicada]] · [[Inferencia para la pendiente]] | ✔️ |
| Integrador U7-8-9 (p.52) | 1) Rendimiento de una reacción con concentración y temperatura (7 lotes): mayor correlación, calidad del ajuste, recta, **signo de la covarianza**, test de la pendiente y estimación a 300 °C; 2) consumo de detergente (36 días): IC al 90 %, tamaño de muestra (tolerancia 10 %) y test de aumento (histórico 41 kg) | [[Coeficiente de correlación de Pearson]] · [[Intervalo de confianza para la media (muestra pequeña, t de Student)]] · [[Prueba de hipótesis para la media]] | ✔️ ⚠️ |
| Integrador final (p.53) | Carlos, «¿Buen rendimiento?»: tabla desde la ojiva, especificación $72\pm1{,}5$, probabilidad (concepto y ley de cierre), **cómo estimar** el promedio poblacional y test de que baja el promedio histórico ($\mu=68\,\%$, $\alpha=5\,\%$) | [[Frecuencias acumuladas]] · [[Definiciones de probabilidad]] · [[Cuadro resumen de intervalos de confianza]] · [[Prueba de hipótesis para la media]] | ✔️ ⚠️ |
| — | Otros temas de la unidad sin ejercicio propio en la guía | [[Método de semipromedios]] · [[Rectas de regresión de Y sobre X y de X sobre Y]] · [[Error estándar de la estimación en regresión]] · [[Correlación no implica causalidad]] · [[Regresión y correlación en Excel]] | 🔧 |

> [!tip] Equivalentes de 2020
> Ítem 3 = TP4 2020 ej. 1; compl. 1, 2 y 5 = ej. 2, 3 y 8.

---

# B. Guía 2020

Archivo: [[GUIA TP P&E 2020.pdf|Guía TP P&E 2020]] (39 págs.: TP1 pp.2-6 · TP2 pp.7-8 · TP3 pp.9-11 · TP4 pp.12-16 · TP5 pp.17-20 · TP6 p.21 · TP7 pp.22-25 · TP8 pp.26-27 · TP9 pp.28-29 · TP10 pp.30-31 · Anexo 1 pp.32-34 · planillas pp.35-36 · tablas pp.37-39). La guía **marca por carrera** (ISI, IQ, IEM) qué ejercicios corresponden a cada una. Resoluciones: los `.docx` de `Otros años/`, que son **resoluciones de otros años** y tienen algunos errores (marcados ⚠️).

> [!info] Planillas y tablas
> pp.32-34: **Anexo 1**, planillas de la industria para el ej. 2 del TP1 (p.32 «Para IQ»: hoja de ruta del curtido; p.33 «Para IE»; p.34 «Para ISI»). Las pp.33-34 son **imágenes sin texto extraíble** (🖼️ no se transcribieron). pp.35-36: **planillas de cálculo** para estadística descriptiva y para regresión lineal. pp.37-39: **Tablas Nº 1, 2 y 3** (normal, $t$ de Student y chi cuadrado), las mismas de la cátedra: [[Tabla normal estándar de la cátedra]].

## TP1 — Distribución de frecuencias (págs. 2-6) · U1 y U2

Resolución: [[TP1-Estadistica Descriptiva.docx|TP1-Estadistica Descriptiva]]

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| 1 | Clasificar 17 expresiones (a-q) en cuantitativas discretas, continuas o cualitativas | [[Tipos de variables]] | ✔️ ⚠️ |
| 2 | Variables de las planillas del Anexo 1 (A: hoja de ruta del curtido para IQ; B: hoja de vida de un equipo para IEM; **C: ficha de ingreso de materias primas para ISI**): escribirlas y clasificarlas | [[Tipos de variables]] · [[Escalas de medición]] | ✔️ ⚠️ 🖼️ |
| 3-4 | Rechazos de bolsas de papel (28 días: clasificar, ordenar, rango); fallas por turno de una máquina (variable discreta, tabla con 5 intervalos, gráfico) | [[Distribución de frecuencias]] · [[Gráficos de datos]] | 🔧 |
| 5 | Tiempo de reacción de 50 operarios (**continua**) | [[Distribución de frecuencias]] | ✔️ |
| 6-11 | Viscosidad (5 intervalos), emisión diaria de óxido de azufre (80 mediciones, 7 intervalos), tiempos de ignición ($n=65$), contador Geiger (100 intervalos de 40 s), consumo de energía de 100 viviendas, cloro en 36 bidones: tablas, histograma, polígono y ojiva | [[Distribución de frecuencias]] · [[Frecuencias acumuladas]] · [[Gráficos de datos]] | 🔧 |

## TP2 — Medidas de posición (págs. 7-8) · U2

Resolución: [[TP2-Medidas de Posicion.docx|TP2-Medidas de Posicion]]

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| 1-2 | Sólidos suspendidos (11 días); asistencia a clases (12 clases): media, mediana y moda | [[Media, mediana y moda]] | 🔧 |
| 3-5 | Rechazos del TP1; distribuciones de los ej. 5 y 6 del TP1; válvulas defectuosas (23 cajas) | [[Media, mediana y moda]] · [[Cuartiles, deciles y percentiles]] | 🔧 |
| 6-8 | Medidas a partir de las distribuciones de los ej. 7, 8 y 9-11 del TP1 (**ej. 7: ignición, $n=65$**) | [[Media, mediana y moda]] · [[Cuartiles, deciles y percentiles]] | ✔️ |

## TP3 — Medidas de dispersión (págs. 9-11) · U2

Resolución: [[TP3-Medidas de Dispersión.docx|TP3-Medidas de Dispersión]]

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| 1 | Rechazos ($n=28$): desvío y desviación media; **qué pasa con un −10 %** | [[Medidas de dispersión]] · [[Propiedades de media y varianza]] | ✔️ |
| 2 | Tiempos de preparación en un torno (varianza y desvío) | [[Medidas de dispersión]] | ✔️ |
| 3-4 | Varianza, CV y **asimetría** (Pearson y cuartiles) con los datos de los ej. 6 al 11 del TP2 (ej. 3) y con los de las válvulas defectuosas (ej. 4) | [[Medidas de dispersión]] · [[Coeficiente de variación]] · [[Asimetría]] | ✔️ |
| 5 | Dos máquinas envasadoras A y B: ¿cuál es más precisa? | [[Coeficiente de variación]] | ✔️ |
| 6 | Citronela y orégano (**precisión relativa**) | [[Coeficiente de variación]] | ✔️ ⚠️ |
| 7-8 | Compuestos oxigenados (temperatura relativa); examen de Estadística y de Física: **¿en cuál sobresalió más?** | [[Variable estandarizada]] | ✔️ |
| 9 | Rendimiento de 50 automóviles (≥ 11,6 km/L): tabla de amplitud 0,80, histograma, medidas, CV, asimetría y medida más conveniente | [[Distribución de frecuencias]] · [[Media, mediana y moda]] · [[Asimetría]] | 🔧 |

> [!warning] ⚠️ En la resolución del ej. 6
> La resolución dice que el orégano es «más preciso porque tiene mayor CV»; es **al revés** (menor CV, mayor precisión): la citronela (5,3 %) es la más precisa y el orégano (15,2 %) la menos. Ver [[Coeficiente de variación]].

## TP4 — Ajustamiento y correlación lineal (págs. 12-16) · U10

Resolución: [[TP4-Ajustamiento y Correlación Lineal.docx|TP4-Ajustamiento y Correlación Lineal]]

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| 1 | Semanas empleadas y autos inspeccionados ($n=6$): dispersión, recta, estimación, $r$ y % explicado | [[Método de mínimos cuadrados]] · [[Coeficiente de determinación]] | ✔️ ⚠️ |
| 2 | Trabajos de cómputo y tiempo de CPU: $\hat y=2x$, $\hat y(3{,}5)=7$, $r^2=0{,}8696$ | [[Problemas integradores de regresión]] · [[Coeficiente de determinación]] | ✔️ |
| 3-6 | Velocidad del aire y evaporación; elasticidad; humedad y agua del material; fuerza y alargamiento | [[Problemas integradores de regresión]] | ✔️ |
| 7 | Viscosidad del aceite y desgaste ($r=-0{,}9378$: pendiente **negativa**, ajuste muy bueno) | [[Coeficiente de determinación]] · [[Problemas integradores de regresión]] | ✔️ |
| 8-9 | Horas de estudio y nota; tiempo de almacenamiento del helado ($r^2\approx0{,}04$: ajuste muy malo) | [[Problemas integradores de regresión]] · [[Coeficiente de determinación]] | ✔️ |
| 10 | Pureza del oxígeno y % de hidrocarburos: con 2 % **no se puede predecir** (fuera del rango de $x$); **la tabla de datos no está transcripta** | [[Regresión lineal simple]] | 🔧 🖼️ |
| p.16 | Cuadro de criterio de calidad del ajuste | [[Coeficiente de determinación]] | ⚠️ |

> [!warning] ⚠️ Cuadro de calidad del ajuste
> En la guía y en el apunte 2020 las etiquetas del cuadro salen **corridas una fila** respecto de los porcentajes. Se usó la alineación de las resoluciones de TP4 (por ejemplo $r^2=0{,}76$ → bueno). Detalle en [[Coeficiente de determinación]]. Además, en el ej. 1 la resolución da «86 %» y «1,46 autos» por redondear $r$ antes de elevarlo ([[Método de mínimos cuadrados]]).

## TP5 — Teoría de la probabilidad (págs. 17-20) · U3

Resolución: [[TP5-Teoria de la Probabilidad.docx|TP5-Teoria de la Probabilidad]]

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| 1 | Embutidos (140 piezas): simples, unión, **con reposición y sin reposición** | [[Regla de la adición]] · [[Regla de la multiplicación]] | ✔️ ⚠️ |
| 2 | Vuelo a tiempo: probabilidades condicionales | [[Probabilidad condicional e independencia]] | ✔️ |
| 3 | Varillas de aluminio (tabla de longitud y diámetro, 1000 piezas) | [[Regla de la adición]] · [[Probabilidad condicional e independencia]] | ✔️ |
| 4 | 120 postulantes (experiencia, capacitación, ambas) | [[Regla de la adición]] · [[Probabilidad condicional e independencia]] | ✔️ |
| 5-6 | Piezas A y B defectuosas; plantas de girasol | [[Regla de la multiplicación]] | ✔️ ⚠️ |
| 7-8 | Sistema con dos componentes; vehículo con dos motores | [[Regla de la multiplicación]] · [[Tipos de eventos]] | ✔️ ⚠️ |
| 9-10 | Vertederos (58, arsénico, bario y mercurio); condicional dado «alta en bario» | [[Probabilidad condicional e independencia]] | ✔️ ⚠️ |
| 11-12 | Tres máquinas de ensamble: probabilidad total y causa | [[Probabilidad total]] · [[Teorema de Bayes]] | ✔️ |
| 13-14 | Tres planos analíticos; explosión del tanque (causa más probable: sabotaje) | [[Teorema de Bayes]] | ✔️ ⚠️ |

> [!warning] ⚠️ Errores en la resolución
> Ej. 1 f y h («una de cada tipo»: no se suman los dos órdenes); ej. 5 d ($0{,}0736$, no $0{,}0722$); ej. 8 ($0{,}005$, no $0{,}05$); ej. 9 c (12/58, no 3/58); ej. 13 habla del «plano 4» (es el 3); ej. 14 redondea mal una posterior. Ver [[Regla de la multiplicación]] y [[Teorema de Bayes]].

## TP6 — Distribuciones de probabilidad (p. 21) · U4

Resolución: [[TP6-Distribucion de Probabilidad.docx|TP6-Distribucion de Probabilidad]] (este TP es el de **variables aleatorias**, no el de distribuciones con nombre)

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| 1-2 | Valores 0 a 3 con 1/8, 3/8, 3/8, 1/8 ($E=1{,}5$; $V=0{,}75$); dado ($E=3{,}5$) | [[Esperanza matemática]] · [[Varianza de una variable aleatoria]] | ✔️ |
| 3-4 | Caídas del sistema ($E=6{,}78$); distribución con dato faltante ($p(16)=\tfrac16$, $V\approx147{,}22$) | [[Esperanza matemática]] · [[Varianza de una variable aleatoria]] · [[Propiedades de la esperanza y la varianza]] | ✔️ |
| 5-6 | Inversor arriesgado; vendedor de paraguas | [[Decisiones con esperanza matemática]] | ✔️ |

## TP7 — Distribuciones discretas (págs. 22-25) · U5

Resolución: [[TP7-Distribuciones Discretas de la Probabilidad.docx|TP7-Distribuciones Discretas de la Probabilidad]]

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| 1-6 | Personas que viajan, ocho bits, condensadores, calefacción solar, naranjas (y cuántas muestras esperar) | [[Distribución binomial]] · [[Distribución binomial acumulada]] | ✔️ |
| 7, 9, 10, 12 | Rayos gamma; cargamentos por hora; imperfecciones por minuto; manchas por cm² del lente | [[Distribución de Poisson]] · [[Proporcionalidad en Poisson]] | ✔️ |
| 8, 11, 20 | Fusibles (400), alergia (1200), enfermedad rara (3000): **binomial aproximada por Poisson** | [[Aproximaciones entre distribuciones]] | ✔️ |
| 13-16, 19, 21 | Estudiantes insatisfechos, equipos de energía, grabadoras, equipo de 14, Depto. de Sistemas, alfajores | [[Distribución hipergeométrica]] | ✔️ |
| 17 | Partículas radiactivas (3 por minuto) | [[Distribución de Poisson]] | ✔️ |
| 18 | Estudiante que se gradúa ($p=0{,}4$) | [[Distribución binomial]] | ✔️ |

## TP8 — Distribuciones continuas (págs. 26-27) · U6

Resolución: [[TP8-Distribuciones Continuas de la Probabilidad.docx|TP8-Distribuciones Continuas de la Probabilidad]]

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| 1 | $\mu=20$, $\sigma^2=64$: $P(12\le X\le28)=0{,}6826$ y otros | [[Manejo de la tabla normal (casos)]] · [[Variable estandarizada z]] | ✔️ ⚠️ |
| 2-3 | Interrupciones eléctricas; radiación cósmica | [[Manejo de la tabla normal (casos)]] · [[Distribución normal]] | ✔️ |
| 4 | Alcance frontal del conductor («95 % superior»: dos lecturas posibles) | [[Manejo de la tabla normal (casos)]] | ⚠️ |
| 5-6 | Tiempo de revelado; resistencia a la rotura ($\mu=40$, $\sigma=2{,}5$) | [[Manejo de la tabla normal (casos)]] | ✔️ |
| 7-8 | Atención en estación de servicio; examen parcial ($\mu=80$, $\sigma=10$; 60 alumnos) | [[Manejo de la tabla normal (casos)]] · [[Distribución normal]] | ✔️ |

## TP9 — Estimación de parámetros (págs. 28-29) · U8

Resolución: [[TP9-Teoria de Estimacion de Parametros.docx|TP9-Teoria de Estimacion de Parametros]]

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| 1 | Cinco tiempos en µs: puntual viciada y no viciada, varianza y su corrección | [[Estimación puntual y propiedades de los estimadores]] · [[Varianza corregida]] | ✔️ |
| 2-3 | Estimaciones con los datos de ejercicios anteriores: 2) puntual, IC al 90 % y tamaño de muestra con tolerancia del 8 %; 3) con los datos de la ignición (TP1 ej. 8, TP2 ej. 7, TP3 ej. 3): IC al 99 % y tolerancia del 10 % | [[Intervalo de confianza para la media (muestra grande)]] · [[Tamaño de muestra para la media]] | 🔧 |
| 4 | Concentración de zinc ($n=36$, 95 % y 99 %) | [[Intervalo de confianza para la media (muestra grande)]] | ✔️ |
| 5 | Aspas de molino ($n=17$, 99 %, $t$) | [[Intervalo de confianza para la media (muestra pequeña, t de Student)]] | ✔️ |
| 6 | Semillas de girasol ($n=41$): IC del **desvío** | [[Intervalo de confianza para el desvío (muestra grande)]] | ✔️ ⚠️ |
| 7 | Válvulas defectuosas ($n=23$): puntual, corrección, IC de la varianza, tamaño de muestra | [[Varianza corregida]] · [[Intervalo de confianza para la varianza (chi cuadrado)]] · [[Tamaño de muestra para la media]] | ✔️ |
| 8 | Monedas de 25 centavos | [[Intervalo de confianza para la varianza (chi cuadrado)]] | ✔️ |

> [!warning] ⚠️ Ej. 6
> La resolución del `.docx` **mezcla datos**: la nota [[Intervalo de confianza para el desvío (muestra grande)]] lo recalcula con los datos del enunciado (marcado como cálculo propio).

## TP10 — Decisión estadística (págs. 30-34) · U9

Resolución: [[TP10-Teoria de la Decision Estadistica.docx|TP10-Teoria de la Decision Estadistica]]

| Ítem | Contenido | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| 1 | Scrap de la máquina nueva ($H_0:\mu=50$; $z_1=-3$: **rechaza**) | [[Prueba de hipótesis para la media]] | ✔️ |
| 2 | Nuevo reactivo ($\alpha=1\,\%$; $z_1=-1{,}5$: no rechaza) | [[Prueba de hipótesis para la media]] · [[Problemas aplicados de prueba de hipótesis]] | ✔️ ⚠️ |
| 3 | Vitamina en 64 envases (**bilateral**; $z_1=-1{,}6$ vs $\pm1{,}96$: no rechaza) | [[Prueba de hipótesis para la media]] · [[Hipótesis nula y alternativa]] | ✔️ |
| 4 | Listón, $n=5$ (muestra chica, $t$): no rechaza | [[Prueba de hipótesis para la media]] · [[Cuándo usar z, t o chi cuadrado en pruebas]] | ✔️ |
| 5 | Monedas: ¿menor variabilidad? (cola izquierda) | [[Prueba de hipótesis para la varianza]] | ✔️ ⚠️ |
| 6 | Bruñido de obleas (cola derecha; $\chi^2_1=24{,}576>23{,}7$: rechaza) | [[Prueba de hipótesis para la varianza]] | ✔️ |

> [!warning] ⚠️ Ej. 2 y 5
> La resolución de TP10 **no incluye** estos dos ítems: las notas de la Wiki los resuelven con cálculo propio (rotulado en cada una).

---

# 🎓 TPI 2025 — Trabajo integrador guiado

Archivo: [[TPI2025.pdf|TPI 2025]] — **«Trabajo guiado para la resolución de cuestiones aplicadas al estudio estadístico de variables: Central de datos en una curtiembre»**. Está organizado **por unidades** (U1 a U10) con datos del sistema SCADA de «Pieles del Litoral». Es de **presentación obligatoria** (sin recuperatorio, según el programa) y se resuelve con **Excel** (el enunciado recomienda Microsoft 365; el programa menciona también R). Se arma sobre el mismo hilo: los datos de la U2 se reutilizan en U8 y U9. Pide siempre **interpretar** y, en varias unidades, **elaborar un informe**.

| Unidad | Consignas | Dónde | Estado |
| :--- | :--- | :--- | :---: |
| U1 | Tabla de clasificación de las variables del SCADA (tiempo de respuesta, cuellos de botella por semana, trazabilidad sí/no, nivel de impacto; sumar 5 más) y de las del flujo productivo | [[Tipos de variables]] · [[Escalas de medición]] | ✔️ 🖼️ |
| U2 | 1) ¿Están satisfechos? (encuesta ordinal: tabla, gráfico, medida adecuada); 2) ¿Estamos seguros? (tiempos de resolución de vulnerabilidades con especificación: organizar, medidas, cumplimiento, informe); 3) Uso de CPU en turnos A y B (máximo admitido 3,6 %): herramienta para comparar, informe | [[Distribución de frecuencias]] · [[Gráficos de datos]] · [[Diagrama de cajas y bigotes]] · [[Estadística descriptiva con Excel]] | 🔧 🖼️ |
| U3 | 1) Trazabilidad del cuero (tabla de 1000 cueros: condicionales); 2) fallas por máquina (probabilidad de falla, **probabilidad de que provenga de la máquina C**, informe) | [[Probabilidad condicional e independencia]] · [[Probabilidad total]] · [[Teorema de Bayes]] | 🔧 |
| U4 | 1) Cantidad de defectos 0 a 5 equiprobables: crear la variable y graficar; 2) latencia como variable continua (constante $k$ de la densidad, probabilidad entre 2 y 5 s, conformidad, decisión) | [[Variable aleatoria]] · [[Distribución de probabilidad discreta]] · [[Distribución de probabilidad continua]] | 🔧 ⚠️ 🖼️ |
| U5 | 1) Pedido de 20 cueros que acepta solo 2 con defectos (55 defectuosos de 550) y lote de 10 con 15 % de tinción incorrecta (¿que lleguen 8 sin tinción incorrecta?); 2) 20 defectos en 100 m²: modelo, parámetros y a lo sumo 2 defectos en 20 m²; 3) 120 m² con rasgaduras (15), manchas (25) y agujeros (10): tasa $\lambda$, Poisson para 1 y 3 m², y muestra de 10 m² con manchas o rasgaduras (hipergeométrica) | [[Distribución binomial]] · [[Distribución de Poisson]] · [[Proporcionalidad en Poisson]] · [[Distribución hipergeométrica]] · [[Cómo elegir la distribución]] | 🔧 |
| U6 | Consumo del fulón ($\mu=7000$ L, $\sigma=1450$ L): probabilidad de superar 8500 L, qué significa y dos acciones | [[Distribución normal]] · [[Manejo de la tabla normal (casos)]] | 🔧 |
| U7 | Teorema del límite central aplicado al tráfico de datos por hora (tamaño de muestra, distribución de las medias, IC y pruebas, decisiones, detección de desvíos) | [[Teorema central del límite]] · [[Distribución muestral de la media]] · [[Conceptos de la teoría de las muestras]] | 🔧 |
| U8 | IC (95 %) de la media y del desvío del tiempo de resolución (datos de U2); IC (99 %) de la media y del desvío del CPU turno A | [[Intervalo de confianza para la media (muestra grande)]] · [[Intervalo de confianza para el desvío (muestra grande)]] · [[Intervalo de confianza para la varianza (chi cuadrado)]] | 🔧 |
| U9 | 1) ¿Aumentó el tiempo? (media 1,5 min, desvío 0,5 min, $\alpha=5\,\%$, parámetros tomados de U8); 2) ¿aumentó la variabilidad del uso de CPU? (30 datos, especificación estimada en U8): informe | [[Prueba de hipótesis para la media]] · [[Prueba de hipótesis para la varianza]] · [[Pasos del test de hipótesis]] | 🔧 |
| U10 | 1) Dispositivos activos y latencia (dispersión, test de relación lineal, intensidad, predicción para 30 dispositivos); 2) intensidad de señal (dBm) vs. reflectancia a 4 frecuencias: gráficos, $r$, recta, estimar con reflectancia 0,40, elegir la frecuencia | [[Regresión lineal simple]] · [[Coeficiente de correlación de Pearson]] · [[Método de mínimos cuadrados]] · [[Rectas de regresión de Y sobre X y de X sobre Y]] · [[Regresión y correlación en Excel]] | 🔧 ⚠️ |

> [!warning] ⚠️ Inconsistencias del enunciado del TPI
> - **U4, ítems c y d:** hablan de «contenido de grasa» y «desengrase» aunque la variable es la **latencia**; además la función de densidad es una imagen que no se pudo leer.
> - **U10, ítem 1:** el enunciado habla de dispositivos y latencia en ms, pero los datos de la tabla están rotulados «concentración / viscosidad» (X de 0,5 a 2,5; Y de 5 a 16), y se pide **predecir con 30 dispositivos**, valor **muy fuera del rango de X**: extrapolar no corresponde ([[Regresión lineal simple]]).

---

## 🔗 Relacionado

- [[Modelos de examen PYE]] — qué cae en los parciales y a qué nota corresponde cada pregunta.
- [[Formulario PYE]] · [[Ruta de estudio PYE]] · [[Bibliografía PYE]]
- [[PYE/index|Índice de PYE]] · [[GuiaTP2025/index|Guía de TP 2025 resuelta]]
