---
tags: [pye-u2, graficos, histograma]
aliases: [Gráficos, Histograma, Polígono de frecuencias, Ojiva, Gráfico de barras, Gráfico circular]
---
# 📊 Gráficos de datos

*(U2 p.4-5, p.7 y p.10; Cuestionario 2021 P6; parcial teórico 2020; Guía TP ISI 2025 TP2 y TPI 2025.)*

**Regla:** el gráfico depende del **tipo de variable** y de la **cantidad de datos**.

| Variable | Gráfico | Detalle |
|---|---|---|
| **Cualitativa** | **Barras** (separadas) · **circular/torta** (% del total) | Barras separadas porque las categorías **no son continuas**; el circular muestra la **participación** de cada categoría |
| **Cuantitativa discreta** (sin agrupar) | **Diagrama de barras/bastones** de $f_i$ vs $x_i$ | Cada valor es un punto aislado |
| **Cuantitativa continua** (agrupada) | **Histograma** y **polígono de frecuencias** | Barras **pegadas** (hay continuidad) |
| **Acumuladas** | **Ojiva** | Curva creciente de $F_i$ o $H_i\%$ |
| **Resumen de posición** | [[Diagrama de cajas y bigotes]] | Cuartiles, mediana y valores atípicos |

## Histograma y polígono (p.10)

- **Histograma:** barras de **base $c$** (el intervalo) y **altura $f_i$** (o $h_i$). Muestra la **forma** de la distribución: simetría, asimetría, moda. Sirve para variables **discretas y continuas** (Cuestionario 2021).
- **Polígono de frecuencias:** se unen con segmentos los **puntos medios** de la parte superior de las barras, **cerrando en 0** en los intervalos vacíos extremos.
- Con **más datos** y **más intervalos**, el polígono se **suaviza** hacia la **curva de la distribución** (puente a U4-U5).
- **Sin agrupar en clases:** la variable discreta con pocos valores se grafica con barras.

## Ojiva (p.10)

Gráfico de la **frecuencia acumulada** ([[Frecuencias acumuladas]]): se ubica cada $F_i$ sobre el **límite superior** del intervalo (⚠️ la presentación dice límite inferior; ver nota anterior) y se unen los puntos. Permite **leer percentiles**: se entra por el % y se baja al eje horizontal.

> [!example] Lectura de la ojiva
> En el caudal: **60 %** < 1,26 l/min. Para saber el valor que deja el **50 %** por debajo (mediana) se entra por 50 % y se interpola entre (0,96; 27 %) y (1,26; 60 %): $0{,}96+0{,}3\cdot\dfrac{50-27}{33}=1{,}17$, que coincide con la fórmula de la mediana.

## Qué gráfico usar (parcial 2020 / TPI 2025)

- **Pocos datos** (n < 20) discretos → **tabla sin agrupar + barras**.
- **Muchos datos continuos** (tiempos, caudales, % de CPU) → **histograma**; para **comparar dos grupos** (turno A y B del TPI 2025) → **histogramas en la misma escala** o **boxplots** lado a lado.
- **Respuestas ordinales** (grado de satisfacción: muy satisfecho…no satisfecho) → **barras** con categorías **en su orden natural** y **mediana/moda** como medida (no la media).
- Un **histograma con barras separadas** o con **eje que no empieza en 0** puede **exagerar** diferencias: usar la misma escala al comparar.

> [!note] ⚠️ Tallo y hojas
> El programa y la guía 2025 mencionan el **diagrama de tallo y hojas**, pero la presentación U2 **no lo desarrolla**. Idea: separar cada dato en **tallo** (cifras principales) y **hoja** (última cifra) y ordenar. Equivale a un histograma conservando los datos.

## 🔗 Relacionado
[[Distribución de frecuencias]] · [[Frecuencias acumuladas]] · [[Diagrama de cajas y bigotes]] · [[Asimetría]] · [[Preguntas PYE U2]]
