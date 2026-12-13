---
tags: [pye-u8, resumen]
aliases: [Súper Resumen U8 PYE, Resumen U8 PYE]
---
# PYE · U8 — Estimación de parámetros (Súper Resumen)

> [!info] Datos de la unidad
> **Materia:** Probabilidad y Estadística (PYE) — ISI, UTN FRRe. Docente: Dra. Ing. Mariel Cáceres.
> **Fuentes:** presentación [[U8 Estimación.pdf|U8]] (`p.N` = página; Anexo 1 = p.31-40) · guía TP 9 y resumen/fórmulas de otros años · parciales y preguntero (`modelos`). Detalle en [[Bibliografía PYE]].
> **Cómo leerlo:** cada sección resume lo esencial y enlaza a su nota Wiki. Donde el material es inconsistente queda marcado con `⚠️`.

## 🗺️ Mapa de la unidad

```mermaid
mindmap
  root((U8: Estimación))
    Puntual
      Insesgadez
      Sc2 = Sx2 por n sobre n-1
    Por intervalos
      Media
        n grande: z
        n pequeña: t, nu = n-1
      Varianza
        n grande: z para sigma
        n pequeña: chi cuadrado
      Proporción: z con p-sombrero
    Error y confianza
      Error estándar
      NC vs precisión
    Tamaño de muestra
      Media infinita y finita
      Proporción
```

> [!tip] El hilo conductor
> Un **estimador puntual** da un solo número sin precisión. El **intervalo de confianza** agrega la **incertidumbre**: `estimador ± (valor crítico × error estándar)`. El **valor crítico** sale de la **distribución muestral** del estimador ($z$, $t$ ó $\chi^2$) y del **NC**; el **error estándar** baja con $\sqrt n$. Invirtiendo la fórmula se obtiene el **tamaño de muestra** para una **precisión** deseada.

---

# 1. Estimación puntual y propiedades

Detalle: [[Estimación puntual y propiedades de los estimadores]] · [[Varianza corregida]].

- **Estadísticas** (muestra: $\bar x,S_x^2,S_x$; conocidas, variables) vs **parámetros** (población: $\mu,\sigma^2,\sigma$; fijos, desconocidos).
- **Insesgado:** $E(\text{estim.})=\text{parám.}$ ⟹ $\bar x$ ✓, $\hat p$ ✓, $S_c^2$ ✓; **$S_x^2$ ✗** ($E=\sigma^2\tfrac{n-1}{n}$); $Me,Mo$ ✗.
- **Varianza corregida:** $S_c^2=\dfrac n{n-1}S_x^2$ (pequeña: usar; grande: $S_x^2\approx\sigma^2$).
- **Eficiente:** entre insesgados, el de **menor variabilidad**.

# 2. Error estándar, confianza y precisión

Detalle: [[Error estándar, confianza y precisión]].

- **Error estándar** = desvío estándar del estimador: $\bar x$: $\dfrac\sigma{\sqrt n}$ · $S_x$: $\dfrac\sigma{\sqrt{2n}}$ · $\hat p$: $\sqrt{\dfrac{pq}n}$.
- **NC** lo fija el cliente (0,90 · 0,95 · 0,99): $z_1=1{,}645;\ 1{,}96;\ 2{,}58$.
- **Mayor NC ⟹ IC más ancho ⟹ menos precisión.** NC = 1 imposible.

# 3. IC para la media

Detalle: [[Intervalo de confianza para la media (muestra grande)]] · [[Intervalo de confianza para la media (muestra pequeña, t de Student)]].

| Muestra | Fórmula | Distribución |
|---|---|---|
| **Grande** | $\bar x\pm z_1\dfrac{S_x}{\sqrt n}$ | **Normal** |
| **Pequeña** | $\bar x\pm t_1\dfrac{S_x}{\sqrt{n-1}}$ $\left(=\bar x\pm t_1\dfrac{S_c}{\sqrt n}\right)$ | **t**, $\nu=n-1$ |

- Caudal ($n=30$, $\bar x=1{,}1263$, $S_x=0{,}4213$): $IC_{95\%}=[0{,}9756;\ 1{,}2771]$ (p.6).
- Fallas ($n=30$, $\bar x=3{,}70$, $S_x=1{,}8285$, $t_{29;95\%}=2{,}045$): $IC_{95\%}=[3{,}0058;\ 4{,}3942]$ (p.12).

# 4. IC para la varianza y el desvío

Detalle: [[Intervalo de confianza para el desvío (muestra grande)]] · [[Intervalo de confianza para la varianza (chi cuadrado)]].

| Muestra | Fórmula | Distribución |
|---|---|---|
| **Grande** | $\sigma:\ S_x\pm z_1\dfrac{S_x}{\sqrt{2n}}$; $\sigma^2$: **al cuadrado** | **Normal** |
| **Pequeña** | $\left[\dfrac{nS_x^2}{\chi_2^2};\ \dfrac{nS_x^2}{\chi_1^2}\right]$ | **$\chi^2$**, $\nu=n-1$ |

- $\chi^2$: solo positiva y **asimétrica** ⟹ IC **asimétrico**; colas en $\frac{1-NC}2$ y $\frac{1+NC}2$.
- Fallas, 90 %: $\chi^2_{29}$: $17{,}71$ y $42{,}56$ ⟹ $\sigma^2\in[2{,}3568;\ 5{,}6636]$ (p.13).

# 5. IC para la proporción

Detalle: [[Intervalo de confianza para la proporción]].

$$\hat p=\frac xn\qquad IC:\ \hat p\pm z_1\sqrt{\frac{\hat p\hat q}{n}}\qquad(n\hat p\ge5,\ n\hat q\ge5)$$

Defectos ($34/200=0{,}17$): $IC_{95\%}=[11{,}79\ \%;\ 22{,}21\ \%]$; el 15 % cae adentro ⟹ **indeterminado** (p.20).

# 6. Tamaño de muestra

Detalle: [[Tamaño de muestra para la media]] · [[Tamaño de muestra para la proporción]].

| Caso | Fórmula |
|---|---|
| Media, **infinita** | $n=\dfrac{z_1^2\sigma^2}{d^2}$ |
| Media, **finita $N$** | $n=\dfrac{z_1^2\sigma^2N}{d^2(N-1)+z_1^2\sigma^2}$ |
| Proporción, $\hat p$ conocido | $n=\dfrac{z_1^2\hat p\hat q}{d^2}$ |
| Proporción, $p$ desconocido | $n=\dfrac{z_1^2\cdot0{,}25}{d^2}$ |

- **Variabilidad ↑ ⟹ $n$ ↑**; **confianza ↑ ⟹ $n$ ↑**; **tolerancia $d$ ↑ ⟹ $n$ ↓**. **$d$ a la mitad ⟹ $n$ × 4.** **Redondear hacia arriba.**
- Caudal: $d=0{,}10\Rightarrow n=69$; $d=0{,}05\Rightarrow273$; $N=200$: $52$ y $116$ (p.15-16). Proporción: $217$ / $603$ / $385$ (p.22).

# 7. Qué estadístico usar y decisión

Detalle: [[Cuadro resumen de intervalos de confianza]] · [[Problemas aplicados de estimación (resueltos)]].

- **¿μ?** grande → $z$; pequeña → $t$. **¿σ²?** grande → $z$ (sobre $\sigma$); pequeña → $\chi^2$. **¿p?** → $z$.
- **Decisión:** NO CONFORME solo si **todo** el IC queda fuera de la especificación; si **cruza** el límite ⟹ **indeterminado** ⟹ **ampliar $n$** (p.26).

---

## ✅ Qué tenés que saber hacer

1. Distinguir **estimación puntual y por intervalos**, y reconocer **estimadores insesgados**.
2. Calcular **$S_c^2$** y decidir **cuándo corregir**.
3. Armar **IC** para $\mu$ ($z$/$t$), $\sigma^2$ ($z$ sobre $\sigma$ / $\chi^2$) y $p$, con **error estándar** y valores de tabla.
4. **Interpretar** un IC frente a una **especificación** (cumple / no cumple / indeterminado).
5. Calcular **$n$** para media (infinita y finita) y proporción, y analizar el efecto de **NC, $d$ y $\sigma$**.

## ⚠️ Errores típicos de examen

- Dividir por $\sqrt n$ con $S_x$ en el IC con $t$ (correcto: $\sqrt{n-1}$; o $S_c/\sqrt n$).
- **Invertir** los valores de $\chi^2$ o usar $\nu=n$.
- Usar $\sqrt n$ en lugar de $\sqrt{2n}$ para el desvío.
- Olvidar la **corrección** de la varianza en muestra pequeña.
- **Redondear hacia abajo** el tamaño de muestra.
- Decir que la **probabilidad** de que $\mu$ esté en un IC ya calculado es el NC (el parámetro es fijo; lo aleatorio es el intervalo).
- Confundir **confianza** con **precisión**: más NC ⟹ menos precisión.

→ Checklist de preguntas: [[Preguntas PYE U8]] · Todas las fórmulas: [[Formulario PYE]] · Siguiente: [[Unidad 9 - Prueba de hipótesis/index|Unidad 9]].
