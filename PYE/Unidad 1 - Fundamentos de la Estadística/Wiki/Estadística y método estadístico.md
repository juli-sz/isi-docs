---
tags: [pye-u1, estadistica, fundamentos]
aliases: [Qué es la Estadística, Estadística descriptiva e inferencial, Método estadístico]
---
# 📊 Estadística y método estadístico

*(U1 p.3 y p.18; apunte U1-2 de otros años p.1; Cuestionario 2021 P1; parcial teórico 2020 P2.)*

## Qué es

- Del latín *statisticum collegium* (consejo de estado). **Achenwall (1749)** adopta *statistik* para el análisis de datos del Estado: **conocer características poblacionales** para decidir.
- En ingeniería: disciplina cuyo **lenguaje es la matemática** y cuyos métodos sirven a cualquier ciencia. Su valor: ayuda a **comprender la variabilidad** de procesos y sistemas y a **decidir con datos**.

> [!important] Definición (p.3)
> La **estadística** comprende la **recolección, ordenamiento, organización, representación y resumen** de datos, para luego **analizar, extraer conclusiones y tomar decisiones**.

## Dos ramas

| Rama | Qué hace | Ejemplo (curtiembre) |
|---|---|---|
| **Estadística descriptiva** | **Organiza, resume y presenta** los datos de la **muestra** | Espesor promedio y variabilidad de los cueros recibidos esta semana |
| **Inferencia estadística** (inferencial) | **Extrae conclusiones sobre la población** a partir de la muestra | Decidir si el lote de **1200 cueros** cumple el espesor midiendo solo **50** |

La **descriptiva** es la **U2** ([[Distribución de frecuencias]], [[Media, mediana y moda]], [[Medidas de dispersión]]); la **inferencia** llega con las unidades de estimación y pruebas de hipótesis.

```mermaid
flowchart LR
    P["Población<br/>(N, parámetros)"] -->|muestreo| M["Muestra<br/>(n, estadísticos)"]
    M -->|descriptiva| R["Tablas, gráficos,<br/>medidas"]
    R -->|inferencia| C["Conclusiones sobre<br/>la población"]
    C --> D["Decisión"]
```

## Las cuatro preguntas previas a cualquier técnica (p.18)

| Pregunta | Concepto | Nota |
|---|---|---|
| ¿Sobre qué conjunto saco conclusiones? | **Población** | [[Población y muestra]] |
| ¿Cuántas unidades mido? | **Tamaño de muestra n** | [[Tamaño de muestra y muestra piloto]] |
| ¿Cómo las selecciono? | **Método de muestreo** | [[Muestreo probabilístico]] |
| ¿Qué característica mido y cómo? | **Variable y escala** | [[Tipos de variables]] · [[Escalas de medición]] |

> [!tip] Primer paso de un trabajo estadístico
> En el parcial teórico 2020 la respuesta correcta es **describir en forma clara y concisa el problema** (antes de ordenar o calcular el rango).

> [!warning] ⚠️ Inconsistencia en la definición (p.3)
> La presentación enumera **ocho** verbos (recolección, ordenamiento, organización, representación, resumen, análisis, conclusiones, decisiones) pero dice que "las **primeras cuatro**" son descriptiva y "las **últimas tres**" inferencia. El apunte de otros años tenía **siete** verbos (4 + 3). Para examen: **recolectar, ordenar, organizar/presentar y resumir = descriptiva; analizar, concluir y decidir = inferencia**. (El apunte de otros años también trae un año erróneo, 1979, para Achenwall; la presentación actual dice 1749.)

## 🔗 Relacionado
[[Población y muestra]] · [[Dato, unidad de análisis y variable]] · [[Distribución de frecuencias]] · [[Preguntas PYE U1]]
