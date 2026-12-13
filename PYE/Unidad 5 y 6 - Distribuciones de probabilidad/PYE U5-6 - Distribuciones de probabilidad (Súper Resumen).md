---
tags: [pye-u5-6, resumen]
aliases: [Súper Resumen U5-6 PYE, Resumen U5-6 PYE, Súper Resumen U5 y 6 PYE]
---
# PYE · U5-6 — Distribuciones de probabilidad (Súper Resumen)

> [!info] Datos de la unidad
> **Materia:** Probabilidad y Estadística (PYE) — ISI, UTN FRRe. Docente: Dra. Ing. Mariel Cáceres. Las unidades 5 y 6 se dictan **juntas**.
> **Fuentes:** presentación [[U5 y 6 Distrib probab_.pdf|U5 y 6]] (**p.N** = número de página impreso; la portada es la p.0) · guías de TP: [[Fuentes/Guia TP ISI 2025.pdf|Guía TP 2025]] (TP5 discretas y TP6 continuas), [[GUIA TP P&E 2020.pdf|Guía TP 2020]] y resoluciones [[TP7-Distribuciones Discretas de la Probabilidad.docx|TP7]] y [[TP8-Distribuciones Continuas de la Probabilidad.docx|TP8]] · parciales en `modelos/`. Detalle en [[Bibliografía PYE]].
> **Cómo leerlo:** fórmulas y valores tal como figuran en la presentación; donde una fuente contradice a otra queda marcado con `⚠️`. Lo calculado aquí (no dado por el material) se indica como *cálculo propio*.

## 🗺️ Mapa de la unidad

```mermaid
mindmap
  root((U5-6: Distribuciones de probabilidad))
    Discretas
      Binomial
        n ensayos independientes
        E igual np y V igual npq
        Acumulada
      Poisson
        Evento raro en intervalo continuo
        E igual V igual lambda
        Proporcionalidad de lambda
      Hipergeometrica
        Sin reposicion lote finito
        Factor de correccion finita
    Continua
      Normal Gauss Laplace
        Area bajo la curva
        Variable z
        Tabla Nº 1 area 0 a z
        Casos directos e inversos
    Elegir
      Resumen comparativo
      Aproximaciones
      Problema integrador
```

> [!tip] El hilo conductor
> Una **distribución de probabilidad** es un **modelo** que asigna probabilidades a los valores de una variable aleatoria. Se elige **según cómo se genera el dato**: **¿conteo de éxitos con reposición?** ⟹ **binomial**; **¿conteo de eventos raros por unidad de tiempo/área?** ⟹ **Poisson**; **¿conteo sin reposición en un lote finito?** ⟹ **hipergeométrica**; **¿medida continua en campana?** ⟹ **normal** (estandarizar con $z$ y usar la tabla). **Elegir mal el modelo lleva a decisiones erróneas** (p.2).

---

# 1. Distribución binomial

Detalle: [[Distribución binomial]] · [[Distribución binomial acumulada]].

- **3 condiciones (p.3):** resultado **dicotómico** · **independencia** (≡ con reposición) · $p$ **constante**.
- $n$ = ensayos · $x=0,1,\dots,n$ = éxitos · $p$ = $P(\text{éxito})$ · $q=1-p$.

$$P(X=x)=\binom{n}{x}p^xq^{n-x}\qquad E(x)=np\qquad V(x)=npq\qquad \sum=(p+q)^n=1$$

- **Acumulada:** "como máximo/a lo sumo $k$" ⟹ $x\le k$ (sumar); "**al menos** $k$" ⟹ $1-P(x<k)$; "más de $k$" ⟹ $1-P(x\le k)$.
- Excel: `DISTR.BINOM.N(núm_éxito; ensayos; prob_éxito; acumulado)`.

> [!example] Cueros (p.5): $n=10$, $p=0{,}12$
> $P(X=2)=45\cdot0{,}0144\cdot0{,}3596\approx0{,}2330$ · $P(X=0)=0{,}2785$ · $P(X\ge1)=0{,}7215$ · $E=1{,}2$ · $DS\approx1{,}03$.

# 2. Distribución de Poisson

Detalle: [[Distribución de Poisson]] · [[Proporcionalidad en Poisson]].

- **Condiciones (p.7):** dicotómico e independiente · $p$ constante · $n\to\infty$ · $p\to0$ · **intervalo continuo** de tiempo/espacio.
- $\lambda=n\cdot p$ = tasa media. Criterio práctico: $n>100$ y $p<0{,}01$, o $np\le10$.

$$P(X=x)=\frac{e^{-\lambda}\lambda^x}{x!}\quad(x=0,1,2,\dots)\qquad E(x)=V(x)=\lambda$$

- **Cierre:** $e^{-\lambda}\sum\frac{\lambda^x}{x!}=e^{-\lambda}e^{\lambda}=1$.
- **Característica única:** **esperanza = varianza**. Si $\bar x\approx s^2$, Poisson es buen candidato.
- Excel: `POISSON.DIST(x; media; acumulado)`.

> [!example] Tambor (p.10): $\lambda=2$ por turno de 8 h
> $P(X=3)=\frac{e^{-2}2^3}{3!}\approx0{,}1804$ · $P(X=0)=0{,}1353$ · en media jornada $\lambda'=1$: $P(X\ge1)=1-e^{-1}=0{,}6321$.

# 3. Proporcionalidad en Poisson

Detalle: [[Proporcionalidad en Poisson]].

$$\lambda'=\lambda\cdot\frac{t}{T}$$

$\lambda$ es **proporcional** al tamaño del intervalo/área. Se **reescala $\lambda$** y **después** se aplica la fórmula. Ej.: $\lambda=3$ fallas/h ⟹ turno de 8 h: $\lambda'=24$; $\lambda=0{,}8$/m ⟹ 3 m: $\lambda'=2{,}4$.

# 4. Distribución hipergeométrica

Detalle: [[Distribución hipergeométrica]].

- Es la binomial **sin reposición**: lote **finito**, $n$ significativo respecto de $N$, probabilidad **cambia** en cada extracción (sucesos condicionales). Modelo de **auditoría** y **muestreo de aceptación**.
- $N$ lote · $X$ con la característica **en el lote** · $n$ muestra · $x$ con la característica **en la muestra**.

$$P(x)=\frac{\binom{X}{x}\binom{N-X}{n-x}}{\binom{N}{n}}\qquad E(x)=n\frac{X}{N}=np\qquad V(x)=npq\,\frac{N-n}{N-1}$$

- $\frac{N-n}{N-1}$ = **factor de corrección para poblaciones finitas**. Si $n/N<0{,}05$ ⟹ $\approx1$ ⟹ binomial.
- Condiciones: $N>0$ · $0\le X\le N$ · $1\le n\le N$ · $0\le x\le n$ y $x\le X$.

> [!example] Auditoría (p.13-14): $N=50$, $X=8$, $n=10$
> $P(x=2)=\frac{\binom82\binom{42}{8}}{\binom{50}{10}}=0{,}32172$ · $E=1{,}6$ · $V=10\cdot0{,}16\cdot0{,}84\cdot\frac{40}{49}\approx1{,}097$.

# 5. Distribución normal (Gauss-Laplace)

Detalle: [[Distribución normal]].

- Continua, **simétrica en campana**; modela **sumas de muchos factores pequeños e independientes** (espesor, tiempo de proceso, resistencia…).

$$f(x)=\frac{1}{\sqrt{2\pi}\,\sigma}e^{-\frac12\left(\frac{x-\mu}{\sigma}\right)^2}\qquad X\sim N(\mu,\sigma^2)\qquad P(x_1\le X\le x_2)=\int_{x_1}^{x_2}f(x)\,dx$$

- **Probabilidad = área**, no se calcula en un punto ($P(X=x_0)=0$). $E=\mu$, $V=\sigma^2$. **El segundo parámetro de $N(\mu,\sigma^2)$ es la varianza.**

# 6. Variable estandarizada z

Detalle: [[Variable estandarizada z]].

$$z=\frac{x-\mu}{\sigma}\sim N(0,1)\qquad x=\mu+z\,\sigma$$

Se usa una **tabla universal**: la Tabla Nº 1 da el **área entre 0 y $z$**, $A(z)=P(0\le Z\le z)$. **Cualquier probabilidad en cualquier normal** se arma combinando esas áreas.

# 7. Manejo de la tabla normal (casos)

Detalle: [[Manejo de la tabla normal (casos)]] · [[Tabla normal estándar de la cátedra]].

> [!important] Tabla de la cátedra = área **de 0 a z** (no acumulada desde $-\infty$)
> Solo trae $z\ge0$ (0,00 a 3,99); para $z<0$ se usa $\lvert z\rvert$ por **simetría**. Para $P(Z\le z)$ con $z>0$ hay que **sumar 0,50**.

| Se pide | Área |
|---|---|
| $P(0\le Z\le a)=P(-a\le Z\le0)$ | $A(a)$ |
| $P(-a\le Z\le a)$ | $2A(a)$ |
| $P(-a\le Z\le b)$ (signos opuestos) | $A(a)+A(b)$ |
| $P(a\le Z\le b)$ o $P(-b\le Z\le-a)$ (mismo signo) | $A(b)-A(a)$ |
| $P(Z\ge a)=P(Z\le-a)$ | $0{,}50-A(a)$ |
| $P(Z\le a)=P(Z\ge-a)$ | $0{,}50+A(a)$ |

- **Caso inverso:** dada el área, se busca $z$ en el **cuerpo de la tabla** (interpolar o tomar el más cercano). **Intervalo simétrico** ⟹ solución **única**: $P(-z_1\le Z\le z_1)=0{,}90\Rightarrow A=0{,}45\Rightarrow z_1=1{,}645$. **Intervalo cualquiera** $P(z_1\le Z\le z_2)=0{,}80$ ⟹ **no tiene solución única** (infinitos pares).
- **Valores críticos (p.19):** $0{,}90\to1{,}65$ · $0{,}95\to1{,}96$ · $0{,}99\to2{,}58$ (base de los **intervalos de confianza**, Unidad 8).

> [!example] Casos de la presentación (p.16-18)
> $P(0\le Z\le1{,}38)=0{,}4162$ · $P(-1{,}53\le Z\le0)=0{,}4370$ · $P(-2{,}11\le Z\le2{,}11)=0{,}9652$ · $P(-1{,}96\le Z\le1{,}58)=0{,}9179$ · $P(1{,}29\le Z\le2{,}07)=0{,}0793$ · $P(-2{,}21\le Z\le-0{,}95)=0{,}1575$ · $P(Z\ge1{,}96)=0{,}025$ · $P(Z\le-1{,}47)=0{,}0708$ · $P(Z\ge-1{,}37)=0{,}9147$.

> [!example] Aplicación (p.20): espesor $N(2{,}5;\,0{,}2)$ mm, especificación 2,1-2,9
> $z=\pm2{,}00$ ⟹ $P=2\cdot0{,}4772=0{,}9544$; demasiado delgado: $0{,}50-0{,}4772=0{,}0228$. **Inverso (correas, $\mu=1800$, $\sigma=150$):** 5 % de fallas ⟹ $z_0=-1{,}645$ ⟹ $x_0\approx1553$ h.

# 8. Cómo elegir la distribución y aproximaciones

Detalle: [[Cómo elegir la distribución]] · [[Aproximaciones entre distribuciones]].

| Distribución | $E(x)$ | $V(x)$ | Cuándo |
|---|:--:|:--:|---|
| **Binomial** | $np$ | $npq$ | éxitos en $n$ ensayos independientes, $p$ constante |
| **Poisson** | $\lambda$ | $\lambda$ | eventos raros en intervalo continuo |
| **Hipergeométrica** | $np$ | $npq\frac{N-n}{N-1}$ | sin reposición, lote finito |
| **Normal** | $\mu$ | $\sigma^2$ | variable continua en campana |

- **Hipergeométrica → binomial:** $n/N<0{,}05$ · **Binomial → Poisson:** $n>100$ y $p<0{,}01$, o $np\le10$ · **Binomial → normal:** solo planteada ($np\ge5$, $nq\ge5$).
- ⚠️ El cuadro de la p.23 deja $V=npq$ para la hipergeométrica: **omite el FCF** (vale el de la p.13).

# 9. Problema integrador

Detalle: [[Problema integrador de distribuciones]]. Curtiembre "Cueros del Norte": binomial (12 cueros con reposición, 4 bombas), hipergeométrica (15 cueros sin reposición), Poisson (microcortes), normal (guía de despacho) y **probabilidad compuesta** ⟹ ≈ 0,24 < 50 %.

---

## ✅ Qué tenés que saber

1. **Verificar las condiciones** de cada modelo y **elegir** el correcto (con/sin reposición, evento raro, continua).
2. **Calcular** $P(X=x)$ y probabilidades **acumuladas** ("al menos", "como máximo", "más de") con binomial, Poisson e hipergeométrica; **$E$ y $V$** de cada una.
3. **Reescalar $\lambda$** cuando cambia el intervalo (proporcionalidad).
4. **Estandarizar** con $z$ y resolver **cualquier** probabilidad normal con la **Tabla Nº 1 (área 0-$z$)**: los 9 casos directos.
5. Resolver el **caso inverso**: valor $x$ dada una probabilidad (percentil), incluidos los **valores críticos** 1,65 · 1,96 · 2,58.
6. Justificar **aproximaciones** (hipergeométrica → binomial, binomial → Poisson).

## ⚠️ Errores típicos de examen

- Mezclar **$X$ (población)** con **$x$ (muestra)** en la hipergeométrica; olvidar el **FCF** en la varianza.
- Usar binomial en muestreo **sin reposición** de un **lote chico**.
- **No reescalar $\lambda$** al cambiar el tiempo/área (o reescalar la probabilidad en vez de $\lambda$).
- "**Al menos 1**" calculado sumando todo: conviene $1-P(0)$.
- En la normal: tratar la **tabla como acumulada** (la de la cátedra es de **0 a $z$**); buscar $z$ **negativo**; **sumar vs. restar** mal según los signos; olvidar el **0,50** en las colas.
- Pasar la **varianza** como desvío (hay que sacar raíz) antes de estandarizar.
- En el caso **inverso**, no dibujar la campana y errar el **signo** de $z$ (p. ej. "95 % superior" vs. "95 % inferior").
- **Intervalo cualquiera** con probabilidad dada: no tiene solución única; solo el **simétrico** la tiene.

→ Checklist de preguntas: [[Preguntas PYE U5-6]] · Todas las fórmulas: [[Formulario PYE]] · Índice: [[Unidad 5 y 6 - Distribuciones de probabilidad/index|Índice U5-6]] · Siguiente: [[Unidad 7 - Teoría de las muestras/index|Unidad 7]].
