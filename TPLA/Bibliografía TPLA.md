---
title: Bibliografía de TPLA
description: Fuentes de los apuntes de TPLA por unidad, con capítulos y páginas del libro.
tags: [tpla, bibliografia]
---

# 📚 Bibliografía de TPLA

## Convención de citas

- **T** = presentación de teoría (`f.N` = filmina N) · **P** = guía de ejercicios · **U** = tutorial o ejemplo de la cátedra · **L / O** = libro (**O** = Ogata).
- Las páginas de Ogata son las **impresas** del libro (en el PDF son `+12`).
- `⚠️` marca lo que una filmina o tutorial dice distinto del libro.

## Libros (L)

| Libro | Uso |
| :--- | :--- |
| **Ogata, K.** — *Ingeniería de control moderna*, 5ª ed. ([[L-ingenieria-de-control-moderna-ogata-5ed.pdf\|PDF]]) | **Base de verificación** de todas las unidades |
| **Kuo, B.** — *Sistemas de control automático* ([[L-sistemas-de-control-automatico-benjamin-c-kuo.pdf\|PDF]]) | Escaneo **sin texto**: no se pudo leer ni verificar |

## Ogata por unidad

| Unidad | Capítulos / secciones | Páginas |
| :---: | :--- | :--- |
| **1** | Cap. 1 (introducción, lazo abierto/cerrado, §1-3); §2-3 (diagramas de bloques) | 1-12 · 17-29 |
| **2** | §2-2 (función de transferencia); §3-3 (sistemas eléctricos); Laplace | 15-17 · 72-86 |
| **3** | §5-1 a 5-3 (respuesta transitoria); §5-6 (Routh); §5-7 (acciones integral y derivativa); §5-8 (errores); §2-3 (acciones de control) | 159-180 · 212-231 · 20-27 |
| **4 (LGR)** | §6-1 y §6-2 (gráficas del LGR); §6-3 (con MATLAB) | 269-303 |
| **4 (frecuencia)** | §7-1 (introducción); §7-2 (Bode); §7-3 (polares); §7-5 (Nyquist); §7-7 (estabilidad relativa) | 398-477 |

## Presentaciones (T)

| Archivo | Unidad |
| :--- | :---: |
| [[T-Unidad 1 - Introducción a los sistemas de control 2026.pptx\|T-Unidad 1 - Introducción a los sistemas de control 2026]] | 1 |
| [[T-Unidad 2 - Elementos de un sistema de control 2026.pptx\|T-Unidad 2 - Elementos de un sistema de control 2026]] | 2 |
| [[T-Unidad 3  - Análisis de la estabilidad y del error en estado estable en los sistemas de control.pptx\|T-Unidad 3 - Estabilidad y error en estado estable]] | 3 |
| [[T-Unidad 4  - Análisis y diseño de sistemas de control por el método del lugar de las raíces.pptx\|T-Unidad 4 - Lugar de las raíces (y respuesta en frecuencia)]] | 4 |

## Guías de ejercicios (P)

| Guía | Contenido | Unidad |
| :--- | :--- | :---: |
| [[P-Guía de Ejercicios Nº 1.pdf\|Guía 1]] | Definiciones, Laplace, función de transferencia, problemas de enfoque | 1-2 |
| [[P-Guía de Ejercicios Nº 2.pdf\|Guía 2]] | Diagramas de bloques, flujo de señales, Mason | 1 |
| [[P-Guía de Ejercicios Nº 3.pdf\|Guía 3]] | Lugar de las raíces (teoría, manual, software) | 4 |
| [[P-Guía de Ejercicios Nº 4.pdf\|Guía 4]] | Nyquist, Bode, márgenes (teoría, manual, software) | 4 |

Mapa ítem por ítem: [[Guías de ejercicios TPLA]].

## Tutoriales y ejemplos de la cátedra (U)

| Archivo | Tema | Nota |
| :--- | :--- | :--- |
| [[U2-Reglas del Álgebra de Diagrama de Bloques.pdf\|U2-Reglas del álgebra de bloques]] | 13 reglas | [[Álgebra de diagramas de bloques]] |
| [[U2-Tutorial de Simplificación de Diagramas de Bloques.pdf\|U2-Tutorial de simplificación]] | Pasos de reducción | [[Cómo simplificar un diagrama de bloques]] |
| [[U2-Tutorial - Fórmula de Mason.pdf\|U2-Tutorial de Mason]] | Fórmula de Mason | [[Fórmula de Mason]] |
| [[U3-Ejercicio de Ejemplo – Tema Lugar Geométrico de las Raíces.pdf\|U3-Ejercicio de ejemplo LGR]] | LGR paso a paso | [[LGR - ejemplo resuelto de la cátedra]] |
| [[U3-Tutorial del LGR con MatLab y SciLab.pdf\|U3-Tutorial LGR con MatLab y SciLab]] | Comandos | [[LGR con MATLAB y SciLab]] |
| [[U4-Ejercicio de Ejemplo – Tema Análisis de Respuesta en Frecuencia.pdf\|U4-Ejercicio de ejemplo respuesta en frecuencia]] | Márgenes con MF dado | [[Ejemplo resuelto de márgenes (cátedra)]] |
| [[U4-Tutorial de Diagramas de Bode y Polar con MatLab y SciLab.pdf\|U4-Tutorial de Bode y polar]] | Comandos | [[Bode y Nyquist con MATLAB y SciLab]] |

## Discrepancias detectadas entre la cátedra y el libro

| Dónde | Dice | Correcto (Ogata) | Nota |
| :--- | :--- | :--- | :--- |
| T4 f.33 | LGR en el eje real si a la **izquierda** hay nº impar | A la **derecha** (p. 284) | [[LGR - pasos de trazado]] |
| T4 f.128 | "Lazo abierto estable ⇒ lazo cerrado estable" | Falso en general; vale $Z=N+P$ | [[Criterio de estabilidad de Nyquist]] |
| T3 f.41 | "El lazo cerrado siempre es estable" | Puede inestabilizarse (Routh: $K>6$) | [[Estabilidad de sistemas lineales]] |
| T3 | $t_r$ de 10 a 90 % | 0-100 % en subamortiguados 2º orden | [[Respuesta transitoria y estable]] |
| U3-ejemplo LGR | $K_{crit}=-6{,}93$; ángulo $158^\circ$; polos repetidos en el enunciado | $-6{,}96$; $159{,}3^\circ$; errata | [[LGR - ejemplo resuelto de la cátedra]] |
| Guía 4 §2.2 ($n=4$) | MF positivo con $G=K(s+a)/s^4$ | No tiene solución con $K>0$ | [[Ejemplo resuelto de márgenes (cátedra)]] |
