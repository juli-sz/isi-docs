---
aliases: ["gis"]
materia: GIS
tags: ["gis"]
---

## R-trees

- Almacenan los MBR de las figuras para hacer cálculos
	- Los MBR son los rectángulos mínimos que contienen a la figura

> [!todo] Consideración
> Nota casi vacía: falta la estructura (nodos internos con MBR que agrupan a los hijos, jerarquía balanceada tipo B-tree), la búsqueda por intersección de MBR y que es un paso de filtrado previo a la comprobación exacta de la geometría.
