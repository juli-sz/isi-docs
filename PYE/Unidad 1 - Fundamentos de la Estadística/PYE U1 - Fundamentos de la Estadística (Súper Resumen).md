---
tags: [pye-u1, resumen]
aliases: [Súper Resumen U1 PYE, Resumen U1 PYE]
---
# PYE · U1 — Fundamentos de la Estadística (Súper Resumen)

> [!info] Datos de la unidad
> **Materia:** Probabilidad y Estadística (PYE) — UTN FRRe, ISI. Docente: Dra. Ing. Mariel Cáceres.
> **Fuentes:** presentación [[U1 Fundamentos basicos. Variables. docx.pdf|U1]] (`p.N` = página de la presentación) · complementos: [[T-PREGUNTERO.pdf|pregunterio]] (sección de muestreo), apunte de otros años [[U1-2.pdf|U1-2]] y [[Otros años/Prob_Estad-T-2020 APUNTE.pdf|apunte 2020]] (§1.2 muestreo), [[TP1-Estadistica Descriptiva.docx|TP1]] (ej. 1-2: clasificar variables). Detalle en [[Bibliografía PYE]].
> **Cómo leerlo:** donde el material se contradice queda marcado con `⚠️`. Las páginas siguen la presentación actual (curtiembre: 1200 cueros, n = 50).

## 🗺️ Mapa de la unidad

```mermaid
mindmap
  root((U1: Fundamentos))
    Estadística
      Descriptiva
      Inferencia
    Población y muestra
      N y n
      Parámetro y estadístico
      Tamaño de muestra
    Muestreo
      Probabilístico
        MAS
        Sistemático
        Estratificado
        Conglomerados
      No probabilístico
    Variables
      Dato y unidad de análisis
      Cuantitativa continua y discreta
      Cualitativa nominal y ordinal
      Escalas: nominal ordinal intervalo razón
```

> [!tip] El hilo conductor
> Antes de calcular nada hay **cuatro decisiones**: **¿sobre qué población** concluyo? · **¿cuántas unidades (n)** mido? · **¿cómo las selecciono** (muestreo)? · **¿qué variable y en qué escala** la mido? Una **buena muestra** (representativa y sin sesgo) y una **buena clasificación de la variable** determinan **qué técnicas** podés aplicar después (U2 en adelante).

---

# 1. ¿Qué es la Estadística?

Detalle: [[Estadística y método estadístico]].

- **Recolección, ordenamiento, organización, representación y resumen** de datos → luego **análisis, conclusiones y decisiones** (p.3).
- **Descriptiva** (organiza y resume la **muestra**) vs **Inferencia** (concluye sobre la **población** a partir de la muestra).
- Importa porque ayuda a **comprender la variabilidad** de procesos y a decidir con datos.

# 2. Población y muestra

Detalle: [[Población y muestra]].

| | Población | Muestra |
|---|---|---|
| Tamaño | **N** | **n** |
| Medidas | **Parámetros** | **Estadísticos** (aproximan los parámetros) |
| Ejemplo | 1200 cueros de la semana | 50 cueros medidos |

- **Censo** = toda la población. **Representativa** (refleja la población) y **confiable** (sin sesgo).

# 3. Tamaño de muestra

Detalle: [[Tamaño de muestra y muestra piloto]].

- **n sube** si ↑ **variabilidad** (relación **directa**) o ↓ **error tolerado** (relación **inversa**); N influye pero **no proporcionalmente**.
- **Error cero ⟹ censo.** La variabilidad (desconocida) se estima con una **muestra piloto**.

# 4. Muestreo

Detalle: [[Muestreo probabilístico]] · [[Muestreo sistemático]] · [[Muestreo estratificado y por conglomerados]] · [[Muestreo no probabilístico]].

| Método | Idea | Cuándo | Riesgo |
|---|---|---|---|
| **MAS** | Igual probabilidad; bolillero, `=ALEATORIO.ENTRE(1;N)`, RAN# | Población **homogénea y accesible** | Impráctico si es grande/heterogénea |
| **Sistemático** | $p=N/n$; arranque $a$ entre 1 y $p$; $a, a+p, a+2p,\dots$ | **Línea de producción** (orden) | **Patrón periódico** |
| **Estratificado** | $h$ estratos **homogéneos adentro, distintos entre sí**; muestra **proporcional** | Subgrupos bien definidos | Requiere conocer la estructura |
| **Conglomerados** | Se sortean **grupos naturales** y se miden todos | Grupos **heterogéneos adentro, parecidos entre sí** | Menor precisión |
| **Intencional** (no prob.) | Criterio del investigador | **Exploratorio** | **Sesgo**; sin inferencia válida |

> [!example] Curtiembre
> **Sistemático:** $N=600$, $n=60$ ⟹ $p=10$; $a=4$ ⟹ 4, 14, 24… · **Estratificado:** 900 bovinos + 300 caprinos, $n=60$ ⟹ **45** y **15**.

# 5. Del dato a la variable

Detalle: [[Dato, unidad de análisis y variable]].

- **Unidad de análisis** (en **singular**) → **variable** (característica con variabilidad) → **dato** (valor medido: "14 rpm").

# 6. Tipos de variables

Detalle: [[Tipos de variables]].

| | Origen | Ejemplos |
|---|---|---|
| **Cuantitativa continua** | **Se mide** (con unidad) | espesor, pH, temperatura |
| **Cuantitativa discreta** | **Se cuenta** (enteros) | N° de fallas |
| **Cualitativa nominal** | Categoría **sin orden** | proveedor, tipo de defecto |
| **Cualitativa ordinal** | Categoría **con orden** | grado de tinción, 1ª/2ª/3ª |

# 7. Escalas de medición

Detalle: [[Escalas de medición]].

| Escala | Cero | Operaciones |
|---|---|---|
| **Nominal** | sin sentido | $=,\ \ne$ |
| **Ordinal** | sin sentido | $<,\ >$ |
| **Intervalo** | **arbitrario** | $+,\ -$ |
| **Razón** | **absoluto** | **todas** ($\times,\ \div$) |

- **Se puede bajar de escala, no subir.** Registrar en la **más alta** (razón).

---

## ✅ Qué tenés que saber hacer

1. **Definir** estadística, población, muestra, parámetro y estadístico, y **distinguir descriptiva de inferencia**.
2. **Razonar cómo influyen** variabilidad, N y tolerancia en **n**; explicar para qué sirve la **muestra piloto**.
3. **Elegir el método de muestreo** según la estructura de la población y **calcular** $p=N/n$ y el **arranque** del sistemático.
4. **Repartir una muestra estratificada** de forma proporcional.
5. **Clasificar una variable** (continua/discreta/nominal/ordinal) y **su escala** (nominal/ordinal/intervalo/razón).

## ⚠️ Errores típicos de examen

- Confundir **estratificado** (grupos **homogéneos adentro, distintos entre sí**) con **conglomerados** (**heterogéneos adentro, parecidos entre sí**).
- Decir que el arranque del sistemático va entre **1 y n** (es entre **1 y $p$**).
- Creer que **más variabilidad ⟹ menos muestra** (es **directa**) o que **más error tolerado ⟹ más muestra** (es **inversa**).
- Clasificar un **código numérico** (licencia, remito, DNI) como cuantitativo: es **nominal**.
- Tratar la **temperatura en °C** como escala de **razón** (es de **intervalo**: 20 °C no es el doble de 10 °C).
- Pensar que se puede **recuperar** el valor exacto desde una categoría (no se puede **subir** de escala).

→ Checklist: [[Preguntas PYE U1]] · Fórmulas: [[Formulario PYE]] · Siguiente: [[Unidad 2 - Estadística descriptiva/index|Unidad 2]].
