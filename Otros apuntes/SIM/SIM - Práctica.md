---
aliases: ["sim/Práctica"]
materia: SIM
tags: ["sim"]
---

> [!warning] Pendiente de revisión (detectado al migrar)
> - Imagen `Pasted image 20250412123146.png` (pegada desde Obsidian) no está en el export; hay que reinsertarla.
> - Imagen `Pasted image 20250412123156.png` (pegada desde Obsidian) no está en el export; hay que reinsertarla.

31-03-25

![[Pasted image 20250412123146.png]]

![[Pasted image 20250412123156.png]]

07-04-25

se busca generar una historia artificial que replique lo que se ve en la realidad.

Cuando ninguna distribución puede explicar el comportamiento de nuestra variable aleatoria, se debe utilizar una **==Simulación de Monte Carlo==**.

- Necesitamos una gran cantidad de datos históricos (o generarlos)
- Nos aproximamos  considerando las frecuencias relativas como reemplazo a las distribuciones.
- Considerar similitud de tratamiento con ==Método de la Transformada Inversa==.
- Una vez que se nota una tendencia marcada, se puede detener la simulación pq ya se determinó la probabilidad de cada posible valor.

> [!warning] Consideración
> Criterio débil: "tendencia marcada" es subjetivo. Se detiene cuando las frecuencias relativas convergen (variación por debajo de una tolerancia o intervalo de confianza acotado), no por apreciación visual. Además, Monte Carlo no se limita a cuando "ninguna distribución" sirve; se usa también cuando el sistema es demasiado complejo para resolverlo analíticamente.

- **Modelo de stock:** ==nuevo = viejo + entradas - salidas==
