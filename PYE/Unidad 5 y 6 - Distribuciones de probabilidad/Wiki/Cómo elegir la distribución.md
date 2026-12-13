---
tags: [pye-u5-6, resumen-comparativo, binomial, poisson, hipergeometrica, normal]
aliases: [Resumen comparativo de distribuciones, Elegir la distribución, Qué distribución uso]
---
# 🧩 Cómo elegir la distribución

*(U5-6 p.2, p.23; Guía TP 2025 TP5 y TP6; "Para resolver ejercicios" TP.7-8.)* Cada modelo tiene **condiciones precisas**; **elegir mal el modelo lleva a decisiones erróneas** (p.2). Primero se identifica la **variable** y el **tipo de muestreo**, después se aplica la fórmula.

## Resumen comparativo (p.23)

| Distribución | Fórmula principal | $E(x)$ | $V(x)$ | Cuándo usarla |
|---|---|:--:|:--:|---|
| **Binomial** ([[Distribución binomial]]) | $P(X=x)=\binom{n}{x}p^xq^{n-x}$ | $np$ | $npq$ | **Éxitos** en $n$ ensayos **independientes** con $p$ **constante** |
| **Poisson** ([[Distribución de Poisson]]) | $P(X=x)=\dfrac{e^{-\lambda}\lambda^x}{x!}$ | $\lambda$ | $\lambda$ | **Eventos raros** en un **intervalo continuo** (tiempo, área) |
| **Hipergeométrica** ([[Distribución hipergeométrica]]) | $P(X=x)=\dfrac{\binom{X}{x}\binom{N-X}{n-x}}{\binom{N}{n}}$ | $np$ | $npq\,\dfrac{N-n}{N-1}$ | **Muestreo sin reposición** de un **lote finito** |
| **Normal** ([[Distribución normal]]) | área bajo $f(x)$ con $z=\dfrac{x-\mu}{\sigma}$ | $\mu$ | $\sigma^2$ | **Variable continua**, simétrica, en campana |

> [!warning] ⚠️ En la fila de la hipergeométrica de la p.23 la varianza figura como $npq$
> El cuadro comparativo de la p.23 deja **$V=npq$** para la hipergeométrica, pero la p.13 (y el Anexo p.35) dan **$V=npq\,\frac{N-n}{N-1}$**. Vale la de la p.13: el cuadro omite el **factor de corrección para poblaciones finitas**. (Solo coinciden cuando el FCF $\approx1$.)

## Árbol de decisión de la presentación (p.23)

```mermaid
flowchart TD
    A["Variable aleatoria"] --> B{"¿Continua?"}
    B -->|"Sí"| N["NORMAL<br/>(estandarizar con z y usar tabla)"]
    B -->|"No: discreta"| C{"¿Muestreo sin reposición<br/>de un lote finito?"}
    C -->|"Sí"| H["HIPERGEOMÉTRICA"]
    C -->|"No: independencia garantizada"| D{"¿n grande y p pequeña?<br/>(evento raro en intervalo continuo)"}
    D -->|"Sí"| P["POISSON"]
    D -->|"No, p cualquiera"| BI["BINOMIAL"]
```

Las preguntas textuales de la p.23:

1. ¿La variable es **continua**? → **Normal**.
2. ¿**Discreta** y muestreo **sin reposición** de lote finito? → **Hipergeométrica**.
3. ¿**Discreta**, independencia garantizada, **$n$ grande y $p$ pequeña**? → **Poisson**.
4. ¿**Discreta**, independencia garantizada, **$p$ no necesariamente pequeña**? → **Binomial**.

## Pistas en el enunciado (síntesis a partir de los casos del material)

| Si el enunciado dice… | Modelo | Ejemplo |
|---|---|---|
| "**$n$ ensayos / piezas / pruebas**, cada una con probabilidad $p$", cuenta **éxitos** | Binomial | 12 % defectuosos, $n=10$ cueros (p.5) |
| "**en promedio** $\lambda$ **por** hora / turno / metro", pide **cantidad de ocurrencias** | Poisson | 2 fallas por turno (p.10) |
| "**lote de $N$** con **$X$** con la característica, se **extraen $n$ sin reposición**" | Hipergeométrica | 50 cueros, 8 del proveedor, $n=10$ (p.13) |
| "**$\mu$ y $\sigma$**" de una medida continua (tiempo, espesor, peso), pide **probabilidad de un rango** o **un valor** para cierto % | Normal | espesor $N(2{,}5;0{,}2)$ (p.20) |
| "con reposición" / "lote muy grande" | Binomial | caso de defectos (p.5) |
| "sin reposición" **y** $n/N<0{,}05$ | Binomial **como aproximación** ([[Aproximaciones entre distribuciones]]) | p.13 |

> [!tip] Antes de calcular, verificar las condiciones
> Tal como hace la presentación en cada "CASO": **resultado dicotómico · independencia · $p$ constante** (binomial); **$n\to\infty$, $p\to0$, intervalo continuo** (Poisson); **sin reposición, lote finito** (hipergeométrica). Si **no se cumple una condición**, cambia el modelo (p.6: bombas con el mismo tablero ⟹ se rompe la independencia).

## Diferencias que se preguntan

| | Binomial | Poisson | Hipergeométrica |
|---|---|---|---|
| Reposición / independencia | **Con** reposición, independientes | Independientes | **Sin** reposición, condicionales |
| Parámetros | $n,\ p$ | $\lambda$ | $N,\ X,\ n$ |
| Valores de $x$ | $0,\dots,n$ | $0,1,2,\dots$ (sin tope) | $0,\dots,\min(n,X)$ |
| Relación $E$-$V$ | $V=npq<E$ | **$V=E=\lambda$** | $V=npq\cdot FCF$ |

## 🔗 Relacionado
[[Aproximaciones entre distribuciones]] · [[Distribución binomial]] · [[Distribución de Poisson]] · [[Distribución hipergeométrica]] · [[Distribución normal]] · [[Problema integrador de distribuciones]]
