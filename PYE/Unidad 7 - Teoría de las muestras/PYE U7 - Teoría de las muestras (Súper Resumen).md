---
tags: [pye-u7, resumen]
aliases: [Súper Resumen U7 PYE, Resumen U7 PYE]
---
# PYE · U7 — Teoría de las muestras (Súper Resumen)

> [!info] Datos de la unidad
> **Materia:** Probabilidad y Estadística (PYE) — ISI, UTN FRRe. Docente: Dra. Ing. Mariel Cáceres.
> **Fuentes:** presentación [[U7 T Muestras.pdf|U7]] (`p.N` = página de la presentación) · apunte 2020 (cap. 6.1, secundario) · preguntero y parcial teórico de recuperatorio (`modelos`). Detalle en [[Bibliografía PYE]].
> **Cómo leerlo:** cada sección resume lo esencial y enlaza a su nota Wiki. Donde el material es inconsistente queda marcado con `⚠️`.

## 🗺️ Mapa de la unidad

```mermaid
mindmap
  root((U7: Teoría<br/>de las muestras))
    Idea
      Población vs muestra
      Estadístico = variable aleatoria
      Distribución muestral
    Media muestral
      Con reposición
        E = mu
        V = sigma2/n
      Sin reposición
        Factor de corrección
        n/N menor 0,05 se omite
    Desvío muestral
      E = sigma
      V = sigma2/2n
    TCL
      Normal si n grande
      n mayor o igual 30
```

> [!tip] El hilo conductor
> Un estadístico ($\bar x$, $S_x$) **cambia de muestra en muestra**: es una **variable aleatoria con su propia distribución**. Su **centro** es el parámetro y su **dispersión (error estándar)** baja con $\sqrt n$. Por el **TCL**, $\bar x$ es **Normal** para $n$ grande **sea cual sea la población** ⟹ se pueden **calcular probabilidades** sobre $\bar x$ y, en U8-U9, **estimar y decidir**.

---

# 1. Idea y conceptos

Detalle: [[Conceptos de la teoría de las muestras]].

- **Parámetro** (fijo, desconocido): $\mu,\sigma$ · **estadístico** (variable): $\bar x,S_x$.
- Muestras posibles: **con reposición $N^n$**; **sin reposición $\binom Nn$** (p.3 y p.5).
- Alcanza con **una sola muestra** bien elegida (p.3).
- Problema base: $N=5$ cueros $(2{,}0;\,2{,}5;\,3{,}0;\,3{,}5;\,4{,}0)$ ⟹ $\mu=3{,}0$, $\sigma^2=0{,}50$, $\sigma=0{,}707$ mm.

# 2. Media muestral — con reposición

Detalle: [[Distribución muestral de la media]].

$$E(\bar x)=\mu\qquad V(\bar x)=\frac{\sigma^2}{n}\qquad \sigma_{\bar x}=\frac{\sigma}{\sqrt n}\ (\text{error estándar})$$

- $\bar x$ es **estimador insesgado** de $\mu$.
- **Cuadruplicar $n$ ⟹ el error se reduce a la mitad.**
- $V(\bar x)<V(x_i)$ con y sin reposición.

# 3. Media muestral — sin reposición (población finita)

Detalle: [[Muestreo sin reposición y factor de corrección]].

$$E(\bar x)=\mu\qquad V(\bar x)=\frac{\sigma^2}{n}\cdot\frac{N-n}{N-1}\qquad \sigma_{\bar x}=\frac{\sigma}{\sqrt n}\sqrt{\frac{N-n}{N-1}}$$

| Regla | Acción |
|---|---|
| $n/N<0{,}05$ | $FCF\approx1$ ⟹ **se omite** |
| $n/N\ge0{,}05$ | **se incluye** |

- Ejemplo: $N=60,\ n=12,\ \sigma=1{,}8$ ⟹ $\sigma_{\bar x}=0{,}520\cdot0{,}902=\mathbf{0{,}469}$ (p.6).
- ⚠️ p.6 escribe "0,1875 ≈ 0,2063 ✓": el valor correcto es **0,1875**.

# 4. Desvío y varianza muestral

Detalle: [[Distribución muestral de la varianza y del desvío]].

$$E(S_x)=\sigma\qquad V(S_x)=\frac{\sigma^2}{2n}\qquad DS(S_x)=\frac{\sigma}{\sqrt{2n}}\qquad S_x\sim N\ (n\to\infty)$$

- Ejemplo (p.7): $\sigma=3{,}2$, $n=16$ ⟹ $DS(S_x)=0{,}565$ s; $\sigma=0{,}30$, $n=25$ ⟹ $0{,}0424$ s.
- 🧠 **Idea:** cada muestra da un $S_x$ distinto; $DS(S_x)$ mide cuánto se equivoca por azar una muestra típica (no es un cambio del proceso). Explicación paso a paso con ejemplo: [[Distribución muestral de la varianza y del desvío]].
- ⚠️ "$S_x$ insesgado" es una **aproximación para $n$ grande** ($S_x^2$ **sí es sesgado**, U8).

# 5. Teorema central del límite

Detalle: [[Teorema central del límite]] · [[Cálculo de probabilidades con la media muestral]].

$$\bar x\sim N\!\left(\mu;\ \frac{\sigma^2}{n}\right)\ \text{si } n\to\infty,\ \text{sea cual sea la distribución de }x_i$$

| Original | $n$ necesario |
|---|---|
| Normal | cualquier $n\ge1$ (exacto) |
| Simétrica unimodal | $n\ge15$ |
| Asimétrica / colas pesadas | $n\ge30$ |
| Regla general | **$n\ge30$** |

# 6. Probabilidades sobre $\bar x$ (procedimiento)

1. $\sigma_{\bar x}$ (con FCF si $n/N\ge0{,}05$).
2. $z=\dfrac{\bar x-\mu}{\sigma_{\bar x}}$.
3. Tabla normal ⟹ probabilidad.

Ejemplos: $P(2{,}5\le\bar x\le3{,}5)=0{,}8414$ con $n=4$ (p.4); tanino $P(\bar x<11{,}5)=0{,}1151$; fallas $P(\bar x>100)=0{,}0571$ (p.9-10).

# 7. Resumen de la cátedra (p.11)

| Variable | Población infinita (con rep.) | Población finita (sin rep.) |
|---|---|---|
| $\bar x$ | $E=\mu,\ V=\sigma^2/n,\ DS=\sigma/\sqrt n$ | $E=\mu,\ V=\frac{\sigma^2}{n}\frac{N-n}{N-1}$ |
| $S_x$ | $E=\sigma,\ V=\sigma^2/2n,\ DS=\sigma/\sqrt{2n}$ | — |

# 8. Integrador

Detalle: [[Problema integrador U7 - curtiembre]]. Resultado: $P(\text{turno normal})\approx0{,}745$ ($\ge70\ \%$ ⟹ no se revisa el proceso).

---

## ✅ Qué tenés que saber hacer

1. Explicar que **$\bar x$ y $S_x$ son variables aleatorias** y qué es una distribución muestral.
2. Calcular **$M$ de muestras** (con y sin reposición) y **$E,V,DS$ de $\bar x$**.
3. **Decidir si corresponde el FCF** ($n/N$) y aplicarlo.
4. Aplicar el **TCL** y **justificar** el uso de la Normal según $n$ y la forma de la población.
5. Calcular **probabilidades** de $\bar x$ y de $S_x$ y **calcular $n$** para un error estándar dado.

## ⚠️ Errores típicos de examen

- Usar $\sigma$ en lugar de $\sigma/\sqrt n$ al estandarizar una **media muestral**.
- Olvidar el **FCF** con $n/N\ge0{,}05$ (o aplicarlo en muestreo con reposición).
- Usar $\sqrt n$ en lugar de $\sqrt{2n}$ para el **desvío**.
- Creer que $E(\bar x)$ **cambia con $n$**: no cambia.
- Aplicar el TCL con $n$ pequeño y población asimétrica.

→ Checklist de preguntas: [[Preguntas PYE U7]] · Todas las fórmulas: [[Formulario PYE]] · Siguiente: [[Unidad 8 - Estimación de parámetros/index|Unidad 8]].
