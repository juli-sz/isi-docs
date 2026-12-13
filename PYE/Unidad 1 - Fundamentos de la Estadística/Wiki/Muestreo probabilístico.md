---
tags: [pye-u1, muestreo, mas]
aliases: [Muestreo aleatorio, Muestreo aleatorio simple, MAS, Muestreo simple al azar, Números aleatorios]
---
# 🎲 Muestreo probabilístico (aleatorio) y muestreo aleatorio simple

*(U1 p.6-7 y p.9-10; apunte U1-2 de otros años pp.3-5; apunte 2020 §1.2 (pp.5-8); pregunterio muestreo #9 y #10; Cuestionario 2021 P3.)*

**Muestreo** = procedimiento para **seleccionar las unidades** que se miden una vez fijado n. Su elección define la **representatividad** y **confiabilidad** de los resultados ([[Población y muestra]]).

| Tipo | Característica principal |
|---|---|
| **Probabilístico (aleatorio)** | Cada elemento tiene **probabilidad conocida y positiva** de ser seleccionado |
| **No probabilístico (intencional)** | Selección por **criterio del investigador**; probabilidad **desconocida** → [[Muestreo no probabilístico]] |

En el probabilístico (p.6) todos los elementos están en condiciones de integrar la muestra, lo que **garantiza ausencia de sesgo** y **permite calcular el error de estimación**. Los cuatro métodos son:

```mermaid
flowchart TD
    A[Muestreo probabilístico] --> B["Aleatorio simple<br/>(esta nota)"]
    A --> C["Sistemático<br/>→ Muestreo sistemático"]
    A --> D["Estratificado<br/>→ Muestreo estratificado y por conglomerados"]
    A --> E["Por conglomerados<br/>→ Muestreo estratificado y por conglomerados"]
```

> [!question] Pregunterio
> - Probabilidad asignada a cada elemento en el **MAS**: **igual para cada elemento** (b).
> - La condición que **no** se cumple en un muestreo probabilístico: **que los elementos se elijan arbitrariamente** (a).

## Muestreo aleatorio simple (MAS) — p.6-7

Cada unidad tiene **la misma probabilidad** de ser elegida. Se numeran los N elementos y se eligen n **al azar**.

- Según la presentación, las observaciones son **con reemplazamiento** (el elemento sorteado vuelve a la población: la población es la misma en cada extracción).
- Se usa con poblaciones **homogéneas** respecto de la característica estudiada.

> [!warning] ⚠️ "Con reemplazamiento" vs. práctica
> La presentación define el MAS **con reemplazamiento**, pero el apunte de otros años (U1-2, p.4) indica que **si un número se repite se lo descarta y se sortea otro** (en la práctica, sin repetir). Para la teoría de muestras, la distinción **con / sin reposición** vuelve a importar en las unidades siguientes.

### Métodos de selección (p.7)

| Método | Cómo |
|---|---|
| **Bolillero / sorteo** | Se numeran del 1 al N y se extraen n bolillas |
| **Excel** | `=ALEATORIO.ENTRE(1;N)` genera los números de las unidades a elegir |
| **Calculadora científica** | `SHIFT RAN#` da un número entre 0 y 1; se **multiplica por N** y se **redondea hacia arriba** |
| **Tabla de números aleatorios** | Se elige un punto de entrada al azar y se recorre una fila o columna |

**Con grupos de 5 dígitos (apunte 2020, ec. 1.1):** se antepone "0," y se usa $x_{a_i}$ en

$$e_i=\operatorname{int}\left(N\cdot x_{a_i}+1\right)$$

> [!example] Ejemplo (apunte 2020)
> $N=120$ y grupo $23874\Rightarrow x_a=0{,}23874$: $e=\operatorname{int}(120\cdot0{,}23874+1)=\operatorname{int}(29{,}648)=29$. Con $56730\Rightarrow 69$; $05628\Rightarrow 7$; $34902\Rightarrow 42$.

### Ventajas y desventajas

| Ventajas | Desventajas |
|---|---|
| **Fácil** de aplicar | Poco recomendable con población **muy grande y heterogénea** |
| **Sin sesgo**: todos tienen igual oportunidad | Difícil si los elementos están **apilados sin orden accesible** |
| **Base teórica sólida** para la inferencia | Requiere población **homogénea** en la característica |

> [!example] Curtiembre (p.6)
> Se numeran los **1200 cueros** del 1 al 1200 y se eligen **50** al azar con software o tabla de números aleatorios.

## Resumen comparativo de métodos (p.9-10)

| Método | ¿Cuándo usarlo? | Riesgo principal |
|---|---|---|
| **Aleatorio simple** | Población **homogénea y accesible** | Impráctico con poblaciones grandes o heterogéneas |
| **Sistemático** | Elementos **ordenados en línea** de producción | Sesgo si hay **patrón periódico** |
| **Estratificado** | Subgrupos **bien definidos y distintos entre sí** | Requiere **conocer la estructura** de la población |
| **Por conglomerados** | Población **agrupada naturalmente**, difícil de acceder individualmente | Menor precisión si los conglomerados **varían mucho** entre sí |
| **Intencional** | Estudios **exploratorios preliminares** | **No representativo**; no permite inferencia válida |

Detalle: [[Muestreo sistemático]] · [[Muestreo estratificado y por conglomerados]] · [[Muestreo no probabilístico]].

## 🔗 Relacionado
[[Población y muestra]] · [[Tamaño de muestra y muestra piloto]] · [[Preguntas PYE U1]]
