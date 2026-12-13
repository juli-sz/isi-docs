---
tags: [pye-u2, excel, herramientas]
aliases: [Excel descriptiva, Resumen de datos con Excel, Análisis de datos Excel, Estadística descriptiva Excel]
---
# 💻 Estadística descriptiva con Excel

*(U2 p.26-29; U2 p.4-5, p.10 y p.25 (gráficos en Excel); Guía TP ISI 2025 TP2 prob. 13 i) y 21; TPI 2025.)*

La Guía TP ISI 2025 pide **notebook con Excel (preferentemente Microsoft 365: la versión móvil no tiene todas las funciones)**. Lo importante es **interpretar** los valores, no solo obtenerlos.

## Activar la herramienta (p.26)

1. **Archivo/Inicio → Opciones → Complementos**.
2. Abajo, **Administrar: Complementos de Excel → Ir**.
3. Marcar **Herramientas para análisis** (las opciones XLSTAT pueden no aparecer; no son necesarias) → **Aceptar**.

## Resumen automático (p.27-28)

1. Cargar los datos en una columna (con título).
2. **Datos → Análisis de datos → Estadística descriptiva → Aceptar**.
3. **Rango de entrada:** los datos (sin el título). Verificar **Agrupado por columnas**.
4. **Rango de salida:** una celda en blanco.
5. Marcar **Resumen de estadísticas** → **Aceptar**.

Devuelve, entre otras: **Media, Error típico, Mediana, Moda, Desviación estándar, Varianza de la muestra, Curtosis, Coeficiente de asimetría, Rango, Mínimo, Máximo, Suma, Cuenta**.

> [!warning] ⚠️ Excel no coincide exactamente con el cálculo a mano
> - **Varianza y desvío:** Excel usa divisor **$n-1$** (muestral); la cátedra usa **$n$**. Caudal ($n=30$): $S^2=0{,}1775$ y $S=0{,}421$ con $n$; $0{,}1836$ y $0{,}429$ con $n-1$.
> - **Agrupado vs. datos reales:** Excel trabaja con **los 30 datos originales**: $\bar x=1{,}126$ y $Me=1{,}065$ (la tabla agrupada daba $1{,}170$ y $1{,}170$). Es la comparación que propone la p.28: **exacto (Excel) vs. aproximado (intervalos)**.
> - **Moda:** el caudal tiene **dos modas** (0,68 y 0,99); Excel informa **solo la primera**.
> - **Coeficiente de asimetría de Excel** es otro estadístico (basado en terceros momentos; −0,04 aquí), **no** el de Pearson de la cátedra ($As=0{,}44$ con los datos originales). (Valores calculados por mí a partir de los datos de la p.8.)

## Funciones útiles (celda a celda)

| Qué | Función Excel |
|---|---|
| Media / mediana / moda | `PROMEDIO` · `MEDIANA` · `MODA.UNO` |
| Varianza y desvío con divisor $n$ | `VAR.P` · `DESVEST.P` |
| Varianza y desvío con divisor $n-1$ | `VAR.S` · `DESVEST.M` |
| Cuartiles | `CUARTIL.INC` (⚠️ ver [[Cuartiles, deciles y percentiles]]) · `CUARTIL.EXC` |
| Aleatorios para muestreo | `ALEATORIO.ENTRE(1;N)` ([[Muestreo probabilístico]]) |
| Frecuencias | `CONTAR.SI` · `CONTAR.SI.CONJUNTO` · `FRECUENCIA` |

(Nombres de funciones: conocimiento general de Excel en español; no figuran en las fuentes salvo `ALEATORIO.ENTRE`.)

## Gráficos en Excel

| Gráfico | Pasos |
|---|---|
| **Barras** (cualitativas, p.4) | Sombrear categorías y $f_i$ → **Insertar → Gráficos → Columnas agrupadas** |
| **Circular** (p.5) | Seleccionar los datos → **Insertar → Gráficos → Circular** |
| **Histograma / polígono** (p.10) | Con la tabla de frecuencias, **columnas** con ancho de separación 0; polígono: línea sobre las marcas $X_i$ |
| **Caja y bigotes** (p.25) | Cargar los datos de la muestra → **Insertar → Gráficos → Cuadro y bigotes** |

> [!tip] Para el trabajo práctico
> Un buen informe de la guía 2025 suma: **tabla de frecuencias, gráfico adecuado, medidas de posición y dispersión, CV, asimetría, boxplot** y una **conclusión en términos del problema** (p. ej. ¿cumple la especificación 15 ± 5?).

## 🔗 Relacionado
[[Distribución de frecuencias]] · [[Gráficos de datos]] · [[Medidas de dispersión]] · [[Diagrama de cajas y bigotes]] · [[Preguntas PYE U2]]
