---
tags: [pye-u1, variables, clasificacion]
aliases: [Variables, Variables y tipos, Variable cuantitativa, Variable cualitativa, Discreta y continua, Nominal y ordinal]
---
# 🧩 Tipos de variables

*(U1 p.13-14; apunte U1-2 de otros años p.8-9; TP1 (Otros años) ej. 1-2; Guía TP ISI 2025 TP1; TPI 2025 U1; Cuestionario 2021 P1.)*

La clasificación **determina qué herramientas estadísticas son aplicables**. Se clasifica según el **tipo de valores** que toma:

```mermaid
mindmap
  root((Variable))
    Cuantitativa
      Continua: se mide
      Discreta: se cuenta
    Cualitativa
      Nominal: sin orden
      Ordinal: con orden
```

| Tipo | Subtipo | Origen del valor | Características | Ejemplos (curtiembre) |
|---|---|---|---|---|
| **Cuantitativa** | **Continua** | **Medición** con instrumento | Cualquier valor de un **intervalo de reales**; **siempre tiene unidad** | espesor (mm), pH, temperatura (°C), caudal (l/min), tiempo (min) |
| **Cuantitativa** | **Discreta** | **Conteo** | **Solo enteros** (no hay 2,7 máquinas) | N° de fallas por pieza, cueros por turno, máquinas paradas |
| **Cualitativa** | **Nominal** | Categoría **sin orden** | Solo se sabe si dos elementos están en la **misma categoría o no** | proveedor, tipo de piel (bovina/caprina), color, tipo de defecto |
| **Cualitativa** | **Ordinal** | Categoría **con jerarquía natural** | Hay orden, pero la **distancia entre categorías no es cuantificable** | nivel educacional, nivel de llenado (vacío/semi/lleno), grado de tinción, clasificación comercial (1ª/2ª/3ª) |

> [!tip] Regla práctica
> **Continuas ↔ medir** · **discretas ↔ contar** · **cualitativas ↔ describir con categorías**. Un **código numérico** (DNI, n.º de licencia, n.º de carta de porte) es **nominal**: el número solo **identifica**.

## Ejemplos del material

- **TP1 (otros años), ej. 1:** temperaturas cada media hora → continua; manzanas en mal estado de una caja → **discreta**; distancia de la pelota → continua; defectuosa o no → **cualitativa nominal**; costos → continua; resistencia a la ruptura → continua; ítems contestados correctamente → discreta; n.º de licencia → nominal; materia prima de **primera/segunda/tercera** → **ordinal**; tipo de falla → nominal.
- **Cuestionario 2021:** nivel de estudio de los hijos de empleados → **cualitativa ordinal**; cantidad de imágenes de un archivo → **cuantitativa discreta** (escala de razón).
- **Guía TP ISI 2025, TP1 ej. 3** (variables del servidor; la guía no trae resolución, esta es la clasificación que surge de la teoría): tipo de servidor web → nominal; **cantidad** de operaciones, de fallas o de veces que suena la alarma → discreta; **tiempo de espera** → continua; clase de errores → nominal; % de transacciones terminadas → continua; temperatura ambiente → continua. *Nivel de saturación* depende de cómo se registre: categorías (bajo/medio/alto) → **ordinal**; porcentaje → continua.
- **TPI 2025, U1:** *presencia de trazabilidad completa (sí/no)* → nominal; *nivel de impacto de mejoras* → ordinal; *tiempo promedio de respuesta* → continua; *n.º de cuellos de botella por semana* → discreta.

> [!warning] ⚠️ Clasificaciones dudosas en la resolución del TP1 (otros años)
> - **"Humedad de un producto"** figura como *cualitativa nominal* en el ej. 1 pero como *cuantitativa continua* en la planilla del ej. 2: lo correcto es **continua** (se **mide**).
> - **Carta de porte, remito, factura** aparecen como *cuantitativas continuas*, pero son **números identificatorios** → **nominales** (criterio de la p.15: DNI, patente).
> - "Productos que salen defectuosos" como *ordinal*: sin jerarquía es **nominal**; si se **cuenta** cuántos son, **discreta**.

## 🔗 Relacionado
[[Escalas de medición]] · [[Dato, unidad de análisis y variable]] · [[Distribución de frecuencias]] · [[Preguntas PYE U1]]
