---
tags: [pye-u4, resumen]
aliases: [Súper Resumen U4 PYE, Resumen U4 PYE]
---
# PYE · U4 — Variable aleatoria (Súper Resumen)

> [!info] Datos de la unidad
> **Materia:** Probabilidad y Estadística (PYE) — ISI, UTN FRRe. Docente: Dra. Ing. Mariel Cáceres.
> **Fuentes:** presentación [[U4 Var Aleatoria.pdf|U4]] (**fuente principal**; casos de curtiembre para IQ, EM e ISI); complementos: [[TP6-Distribucion de Probabilidad.docx|TP6 (resolución)]] y su enunciado en la [[GUIA TP P&E 2020.pdf|Guía de TP 2020]], [[Otros años/Prob_Estad-T-2020 APUNTE.pdf|Apunte 2020]] (§5.1), [[2do Examen parcial teórico 2021_ Revisión del intento.pdf|2do parcial teórico 2021]]. Detalle en [[Bibliografía PYE]].
> **Cómo leerlo:** `p.N` = página del **PDF** de la presentación. Donde el material de cátedra se contradice o tiene un error, queda marcado con `⚠️`.

## 🗺️ Mapa de la unidad

```mermaid
mindmap
  root((U4: Variable<br/>aleatoria))
    Definición
      Función que asigna un número real
      Mayúscula X y minúscula x
    Tipos
      Discreta
        Función de probabilidad
        Bastones
        Suma de p igual a 1
      Continua
        Función de densidad
        Probabilidad es área
        Integral igual a 1
    Acumulada
      F de x igual P de X menor o igual a x
      Escalera o curva suave
    Parámetros
      Esperanza
      Varianza y desvío
```

> [!tip] El hilo conductor
> Una **variable aleatoria** convierte los resultados del azar en **números**. Según tome valores **aislados** o **un intervalo**, se la describe con una **función de probabilidad** (bastones; $\sum p_i=1$) o una **función de densidad** (áreas; $\int f=1$). La **acumulada** $F(x)=P(X\le x)$ une ambos casos, y dos **parámetros** la resumen: la **esperanza** (**dónde** se centra) y la **varianza** (**cuánto** se dispersa).

---

# 1. Definición y tipos de variable aleatoria

Detalle: [[Variable aleatoria]].

- **Variable aleatoria $X$:** **función** que asigna un **número real** a cada elemento del espacio muestral. **$X$** (mayúscula) = la variable; **$x$** (minúscula) = un valor (p.3).
- **Discreta:** valores **aislados**, finitos o infinitos numerables; gráfico de **bastones**. **Continua:** cualquier valor de un **intervalo**; gráfico de **áreas** (p.4).

# 2. Distribución discreta

Detalle: [[Distribución de probabilidad discreta]].

- **Función de probabilidad** $p(x)$ (tabla o fórmula); $p(x)=0$ fuera de los valores de la variable.
- **Condición de cierre:** $\sum p_i=1$ (p.5).
- Fórmula general de ejemplo, **geométrica** (p.6): $p(x)=(1-p)^{x-1}\,p$, $x=1,2,3,\dots$

# 3. Distribución continua

Detalle: [[Distribución de probabilidad continua]].

- **Función de densidad** $f(x)\ge0$; $P(a\le X\le b)=\int_a^bf(x)\,dx$ = **área** (p.7).
- **Condición de cierre:** $\int_{-\infty}^{+\infty}f(x)\,dx=1$.
- **$P(X=x_0)=0$** siempre ⟹ $P(a\le X\le b)=P(a<X<b)=P(a<X\le b)$ (p.8).
- Ej. IQ (p.7-8): $f=2kx$ en $[0,3]$, $6k$ en $(3,5]$ ⟹ $21k=1$ ⟹ $k=\tfrac1{21}$; $P(X\le1)=\tfrac1{21}\approx0{,}0476$.

| | **Discreta** | **Continua** |
|---|---|---|
| Función | $p(x)$ (probabilidad) | $f(x)$ (densidad) |
| Probabilidad en un punto | $P(X=x_i)=p_i>0$ | $P(X=x_0)=0$ |
| Probabilidad en un intervalo | $\sum p_i$ de los $x_i$ del intervalo | $\int_a^bf(x)\,dx$ |
| Cierre | $\sum p_i=1$ | $\int f(x)\,dx=1$ |

# 4. Función de distribución acumulada

Detalle: [[Función de distribución acumulada]].

$$F(x)=P(X\le x)\qquad F(x_u)=\sum_{i=1}^{u}p_i\ \ (\text{discreta})\qquad F(x_u)=\int_{-\infty}^{x_u}f(t)\,dt\ \ (\text{continua})$$

- **No decreciente**, entre 0 y 1; $F(-\infty)=0$, $F(+\infty)=1$.
- **Discreta:** **escalera** con saltos $p_i$. **Continua:** curva suave, $F'(x)=f(x)$.
- $P(a<X\le b)=F(b)-F(a)$ y $P(X>x)=1-F(x)$ (p.11).
- Ej. EM (p.9): $F=0{,}35;\ 0{,}65;\ 0{,}85;\ 0{,}95;\ 1{,}00$ ⟹ en el 85 % de los turnos hay **a lo sumo 2 fallas**.

# 5. Esperanza matemática

Detalle: [[Esperanza matemática]] · [[Propiedades de la esperanza y la varianza]].

$$E(x)=\sum x_i\,p_i\quad\text{(discreta)}\qquad E(x)=\int_{-\infty}^{\infty}x\,f(x)\,dx\quad\text{(continua)}$$

- **Media poblacional** $\mu_x$: valor promedio **a largo plazo**; $\bar x$ es su versión **muestral/empírica**.
- **Propiedades (p.12):** $E(a+x)=a+E(x)$ · $E(a\,x)=a\,E(x)$ · $E(x+y)=E(x)+E(y)$.
- Resultados de la presentación: IQ $1{,}00$ · EM $1{,}20$ · ISI $0{,}75$.

# 6. Varianza y desvío estándar

Detalle: [[Varianza de una variable aleatoria]].

$$V(x)=\sum[x_i-E(x)]^2p_i=\sum x_i^2p_i-[E(x)]^2\qquad V(x)=\int[x-E(x)]^2f(x)\,dx\qquad DS(x)=\sigma_x=\sqrt{V(x)}$$

- **Fórmula de trabajo** (discreta): $V(x)=E(x^2)-[E(x)]^2$ ⟹ completar la columna $x_i^2p_i$.
- Resultados: IQ $V=1{,}00$ · EM $V=1{,}36$ ($DS\approx1{,}166$) · ISI $V=0{,}7875$ ($DS\approx0{,}887$).
- ⚠️ La presentación U4 **no enuncia propiedades de $V(x)$**: valen las de la Unidad 2 ($V(x\pm A)=V(x)$; $V(c\,x)=c^2V(x)$).

# 7. Decidir con la esperanza

Detalle: [[Decisiones con esperanza matemática]].

- **Examen** (p.16): $E=\tfrac{89}{15}\approx5{,}93<6$ ⟹ no conviene presentarse. **Inversor** (TP6-5): $E=60>0$ (pesos) ⟹ conviene. **Paraguas** (TP6-6): $E=4{,}80$ pesos.

```mermaid
flowchart LR
    A["Experimento aleatorio<br/>U3"] --> B["Variable aleatoria X"]
    B --> C{"¿Valores aislados<br/>o intervalo?"}
    C -- "aislados" --> D["p de x<br/>suma igual a 1"]
    C -- "intervalo" --> E["f de x<br/>integral igual a 1"]
    D --> F["F de x escalera"]
    E --> G["F de x curva suave"]
    F --> H["Esperanza y varianza"]
    G --> H
    H --> I["Modelos: binomial,<br/>Poisson, normal<br/>U5 y 6"]
```

---

# ✅ Qué tenés que saber

1. **Definir** variable aleatoria y justificar «variable» y «aleatoria»; escribir $X$ vs. $x$.
2. **Clasificar** una variable como discreta o continua y elegir su **gráfico** (bastones / áreas).
3. **Verificar la condición de cierre** ($\sum p_i=1$; $\int f=1$) y **hallar una constante** (como $k$) con ella.
4. **Calcular probabilidades** con $p(x)$, con $f(x)$ (integral) y con $F(x)$ ($F(b)-F(a)$).
5. **Construir $F(x)$** (tabla acumulada o integral por tramos) y leerla.
6. **Calcular $E(x)$, $V(x)$ y $DS(x)$** con la tabla de 4 columnas y **usar $E$ para decidir**.
7. **Enunciar las propiedades** de la esperanza y de la varianza ante cambios de origen y escala.

## ⚠️ Errores típicos de examen

- **Asignar probabilidad a un punto** en una variable continua ($P(X=x_0)=0$).
- **No chequear el cierre** antes de calcular (la $p$ faltante se halla con $\sum p_i=1$, TP6-4).
- **Olvidar elevar al cuadrado $E(x)$** en $V=\sum x_i^2p_i-E(x)^2$, o redondear $E$ antes de elevar (TP6-4: $147{,}22$, no $147{,}34$).
- **$V(c\,x)=c\,V(x)$** ❌ → es $c^2V(x)$; **sumar una constante no cambia $V$**.
- **Confundir $F(x)=P(X\le x)$ con $P(X<x)$** (el Apunte 2020 rotula mal la fig. 5.2).
- **Usar $F$ como si fuera $p$:** $P(X=x_i)$ = **salto** de $F$ en $x_i$, no $F(x_i)$.

→ Checklist de preguntas: [[Preguntas PYE U4]] · Todas las fórmulas: [[Formulario PYE]] · Siguiente: [[Unidad 5 y 6 - Distribuciones de probabilidad/index|Unidad 5 y 6]].
