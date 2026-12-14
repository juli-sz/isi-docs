---
title: Guía de TP 2025 resuelta (PYE)
description: Resolución de la Guía de Trabajos Prácticos ISI 2025 de Probabilidad y Estadística, una nota por TP, basada solo en la teoría, las tablas y el método de la cátedra.
tags: [pye, guia-tp-2025, moc]
aliases: [Guía TP 2025, GuiaTP2025]
---

# ✅ Guía de TP 2025 resuelta

Resolución de [[CampusPYE-2025/Guia TP ISI 2025.pdf|la Guía de TP ISI 2025]] (Prof. Cáceres y Prof. García; casos de la curtiembre "Pieles del Litoral"). **Una nota por TP**, con los problemas complementarios y los integradores.

> [!info] Cómo está resuelta
> - **Solo con material de la cátedra:** presentaciones `U1`–`U10`, apuntes del campus 2025, tablas estadísticas (Tabla Nº 1 normal = **áreas de 0 a z**), recuadros de fórmulas de la guía y *Para resolver ejercicios*. **No se deduce nada por cuenta propia**: si el material no dice cómo se hace algo, la nota lo marca con ⚠️ y plantea la duda para el docente.
> - Los valores se presentan **como los obtendría un alumno con las tablas**; todos los cálculos se verificaron con Python.
> - Leyenda: ✔️ resuelto · 🔧 se explica el método (falta un dato o una figura) · ⚠️ a confirmar con la cátedra.
> - Los gráficos que piden Excel o R se **describen**, no se dibujan.

## Notas por TP

| TP | Tema | Unidad | Nota |
| :---: | :--- | :---: | :--- |
| 1 | Los métodos estadísticos (variables y escalas) | U1 | [[TP1 - Los métodos estadísticos (Guía 2025)\|TP1 resuelto]] |
| 2 | Estadística descriptiva (+ integrador U1-U2) | U2 | [[TP2 - Estadística descriptiva (Guía 2025)\|TP2 resuelto]] |
| 3 | Teoría de probabilidad | U3 | [[TP3 - Teoría de probabilidad (Guía 2025)\|TP3 resuelto]] |
| 4 | Variables aleatorias | U4 | [[TP4 - Variables aleatorias (Guía 2025)\|TP4 resuelto]] |
| 5 | Distribuciones discretas | U5 | [[TP5 - Distribuciones discretas (Guía 2025)\|TP5 resuelto]] |
| 6 | Distribuciones continuas (+ integrador) | U6 | [[TP6 - Distribuciones continuas (Guía 2025)\|TP6 resuelto]] |
| 7 | Estimación estadística | U7-U8 | [[TP7 - Estimación estadística (Guía 2025)\|TP7 resuelto]] |
| 8 | Teoría de la decisión estadística | U9 | [[TP8 - Teoría de la decisión estadística (Guía 2025)\|TP8 resuelto]] |
| 9 | Correlación y regresión (+ integradores finales) | U10 | [[TP9 - Correlación y regresión (Guía 2025)\|TP9 resuelto]] |

## ⚠️ Puntos a consultar con la cátedra

Resumen de lo que el material **no define** y de los **errores de la guía** que surgieron al resolver (el detalle está en cada nota):

- **Convención de $S$:** la cátedra usa $S_x$ con divisor $n$ en los ejemplos; si el enunciado dice "desviación estándar de la muestra" y se usa la corregida, cambia la decisión en **TP8 ej. 10 y 12**.
- **Límite entre muestra grande y pequeña (n = 30):** las fuentes no coinciden (TP7 ej. 6, TP8 ej. 5).
- **Cuartiles con datos sin agrupar:** U2 muestra tres métodos sin elegir uno (TP2).
- **"Cumple $\bar x \pm S$ = a ± b":** U2 no lo define (TP2 ej. 2 a 5 e integrador).
- **Datos o enunciados inconsistentes de la guía:** TP2 ej. 6 (frecuencias suman 47 y 43, no 50), ej. 4 (pérdidas de 110 % y 63 %); TP3 ej. 1 (faltan cantidades de sensores); TP4 ej. 6 (la densidad impresa integra 3/4); TP6 ej. 5 y 6 (son el mismo problema); TP8 ej. 6c (falta el desvío de la especificación); TP9 (títulos de los casos que no corresponden al texto y complementario 7 inexistente).
- **Tabla Nº 2 (t):** ν = 10 con confianza 0,99 dice 3,27 y debería ser 3,17.
- **Tabla Nº 1 (normal):** tres celdas difieren de la normal exacta (z = 1,01; 1,26 y 3,39).

## 🔗 Relacionado

- [[PYE/index|PYE]] · [[Guías de ejercicios PYE]] (mapa TP → notas de teoría) · [[Formulario PYE]] · [[Modelos de examen PYE]] · [[Ruta de estudio PYE]]
- Programa 2025: los TP de la guía **no son obligatorios**; sí lo son el TPI y los laboratorios ([[CampusPYE-2025/TPI2025.pdf|TPI 2025]]).
