---
tags: [pye-u4, variable-aleatoria]
aliases: [Variable aleatoria discreta, Variable aleatoria continua, VA, Rango de una variable aleatoria]
---
# 🎰 Variable aleatoria

*(U4 p.3-4 y p.8; Apunte 2020 §5.1; TP6.)* Es el puente entre el **experimento aleatorio** de la [[Experimento aleatorio y espacio muestral|Unidad 3]] y las **distribuciones** de las unidades siguientes.

## Definición (p.3)

Los resultados de un experimento no siempre son numéricos («fallado / no fallado»), pero para usar herramientas estadísticas hay que asociarles **números**.

> [!important] Definición formal
> Una **variable aleatoria $X$** es una **función que asigna un número real a cada elemento del espacio muestral** de un experimento aleatorio.
> Se usa **MAYÚSCULA** para la variable ($X$) y **minúscula** para los valores concretos que toma ($x$).

- **Variable** porque puede tomar **distintos valores**; **aleatoria** porque el valor que adopta **depende del azar** (de qué resultado experimental ocurra).
- $P(X=x)$ = probabilidad de que $X$ tome el valor $x$. Al conjunto de valores posibles se lo llama **rango** de $X$ (Apunte 2020).

> [!example] Control de calidad del cuero (p.3)
> Cada cuero es inspeccionado: sin defecto / con defecto. Se define $X=0$ si **no** tiene defecto y $X=1$ si **sí** lo tiene. $X$ es variable aleatoria: vale 0 o 1 y no se sabe cuál hasta **inspeccionar**.
> Otra variable sobre el mismo proceso: al inspeccionar **3 cueros consecutivos** hay 8 secuencias posibles ($NNN, NND, NDN, NDD, DNN, DND, DDN, DDD$); $X$ puede ser el **número total de defectuosos**, con valores $0,1,2,3$.
> ⚠️ La presentación escribe «$X=\{NNN,\dots,DDD\}$», pero ese conjunto es el **espacio muestral**; $X$ es la **regla** que a cada secuencia le asigna 0, 1, 2 o 3.

> [!tip] Pregunta para razonar (p.3)
> Si el inspector registra el **espesor exacto** (mm), la variable resultante **no es del mismo tipo** que la del 0/1: puede tomar **cualquier valor de un intervalo** → es **continua**.

## Tipos (p.4)

| | **Discreta** | **Continua** |
|---|---|---|
| **Valores** | **aislados** (puntos) | **cualquier valor** de un intervalo real |
| **Conjunto** | finito o **infinito numerable** | **no numerable** |
| **Ejemplos** | cantidad de defectos, fallas, pedidos | espesor, temperatura del baño, tiempo de respuesta |
| **Gráfico** | de **bastones** | de **áreas** (función continua) |
| **Se describe con** | función de probabilidad $p(x)$ → [[Distribución de probabilidad discreta]] | función de densidad $f(x)$ → [[Distribución de probabilidad continua]] |

**Ejemplos de la presentación en las tres carreras (p.4):**

| Carrera | Discreta | Continua |
|---|---|---|
| **IQ** | número de cueros con pH fuera de rango por tambor | concentración de cromo en el efluente (4,82 mg/L, 4,836 mg/L…) |
| **EM** | fallas eléctricas por turno | velocidad de máquina (por ejemplo entre 0 y 20 rpm) |
| **ISI** | errores de carga en el ERP por turno | tiempo de respuesta del servidor (1,2 s; 1,237 s…) |

> [!example] Dado (Apunte 2020, ej. 5.3)
> $X$ = número obtenido al tirar un dado legal: $p(x)=\tfrac16$ para $x=1,\dots,6$ (distribución **uniforme**). $P(1\le X\le2)=\tfrac13$; $P(X>4)=\tfrac13$; $P(X\le4)=1-P(X>4)=\tfrac23$.

## 🔗 Relacionado
[[Distribución de probabilidad discreta]] · [[Distribución de probabilidad continua]] · [[Función de distribución acumulada]] · [[Experimento aleatorio y espacio muestral]] · [[Preguntas PYE U4]]
