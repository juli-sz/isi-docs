---
tags: [pye-u5-6, examen]
aliases: [Checklist U5-6 PYE, Checklist U5 y 6 PYE]
---
# ✅ Checklist U5-6 — distribuciones de probabilidad

*Las preguntas siguen la presentación [[U5 y 6 Distrib probab_.pdf|U5 y 6]] (incluidas sus "Preguntas para razonar"), los TP ([[Fuentes/Guia TP ISI 2025.pdf|Guía 2025]] TP5-TP6; [[GUIA TP P&E 2020.pdf|Guía 2020]] TP7-TP8) y los parciales de `modelos/`.*

## Elegir el modelo

- [ ] ¿Qué **condiciones** debe cumplir cada modelo y cómo se **elige** entre binomial, Poisson, hipergeométrica y normal? → [[Cómo elegir la distribución]]
- [ ] Diferencia clave **con reposición vs. sin reposición** → [[Distribución hipergeométrica]]
- [ ] **Resumen comparativo**: fórmula, $E(x)$ y $V(x)$ de cada una → [[Cómo elegir la distribución]]
- [ ] ¿Cuándo se puede **aproximar** una distribución con otra? (reglas $n/N<0{,}05$; $n>100$ y $p<0{,}01$ o $np\le10$) → [[Aproximaciones entre distribuciones]]

## Binomial

- [ ] Enumerar las **3 condiciones** de la binomial y qué pasa si falla una (p. ej., bombas con el mismo tablero) → [[Distribución binomial]]
- [ ] ¿De dónde viene la fórmula? (secuencia particular × $\binom{n}{x}$) y la **condición de cierre** $(p+q)^n=1$ → [[Distribución binomial]]
- [ ] $E(x)=np$ y $V(x)=npq$; ¿qué pasa con $V$ cuando $p=0{,}5$ y cuando se duplica $n$? → [[Distribución binomial]]
- [ ] Dados $E=3/4$ y $V=9/16$ de una binomial, hallar $p$ (Parcial 2do 2021) → [[Distribución binomial]]
- [ ] Traducir **"como máximo", "al menos", "más de", "a lo sumo"** a símbolos y calcular → [[Distribución binomial acumulada]]
- [ ] ¿Cuántas muestras esperar con cierta característica? ($N_{muestras}\times P$) → [[Distribución binomial acumulada]]

## Poisson

- [ ] Condiciones de Poisson y significado de $\lambda=n\cdot p$ → [[Distribución de Poisson]]
- [ ] ¿Por qué se llama "distribución de **sucesos raros**"? → [[Distribución de Poisson]]
- [ ] Característica única: **$E=V=\lambda$**; ¿qué se concluye con $\bar x=3{,}2$ y $s^2=5{,}8$? → [[Distribución de Poisson]]
- [ ] Con $V=5{,}6$ y $n=40$, ¿cuánto vale $p$? (Parcial 2do 2021) → [[Distribución de Poisson]]
- [ ] **Condición de cierre** de Poisson (serie de $e^\lambda$) → [[Distribución de Poisson]]
- [ ] **Reescalar $\lambda$** al cambiar el intervalo (turno de 8 h → media jornada; 1 m → 3 m) → [[Proporcionalidad en Poisson]]
- [ ] Tasa combinada de **dos procesos independientes** y qué distribución sigue el total → [[Distribución de Poisson]]

## Hipergeométrica

- [ ] Parámetros $N, X, n, x$ y **restricciones** de la fórmula → [[Distribución hipergeométrica]]
- [ ] $E(x)$, $V(x)$ y el **factor de corrección para poblaciones finitas** → [[Distribución hipergeométrica]]
- [ ] Si $n/N=0{,}03$, ¿cuánto vale el FCF y se justifica la binomial? → [[Distribución hipergeométrica]]
- [ ] ¿Qué le pasa al FCF y a la varianza si se duplica $n$ (de 20 a 40 con $N=50$)? → [[Distribución hipergeométrica]]
- [ ] ¿Por qué la hipergeométrica es más adecuada en auditorías de **lotes pequeños**? (independencia) → [[Distribución hipergeométrica]]

## Normal y tabla

- [ ] Características de la normal, parámetros, notación $N(\mu,\sigma^2)$ y **por qué $P(X=x_0)=0$** → [[Distribución normal]]
- [ ] ¿Qué es la variable **estandarizada $z$** y por qué se usa una tabla universal? → [[Variable estandarizada z]]
- [ ] ¿Qué área da la **Tabla Nº 1** de la cátedra (0-$z$ o acumulada)? → [[Tabla normal estándar de la cátedra]]
- [ ] Resolver los **9 casos directos** (0-$z$, simétricos, entre positivos, entre negativos, colas) → [[Manejo de la tabla normal (casos)#Casos directos (búsqueda directa)|Casos directos]]
- [ ] Resolver los **casos inversos**: área 0-$z_1$, intervalo simétrico, intervalo cualquiera (no tiene solución única) → [[Manejo de la tabla normal (casos)#Casos inversos (búsqueda inversa)|Casos inversos]]
- [ ] Valores críticos **1,65 · 1,96 · 2,58** y su relación con el intervalo de confianza (Unidad 8) → [[Manejo de la tabla normal (casos)#Valores críticos importantes (p.19)|Valores críticos]]
- [ ] En una normal, si $P(-z_1\le z\le+z_2)=0{,}9878$, ¿se pueden obtener $z_1$ y $z_2$? (3er parcial teórico 2021) → [[Manejo de la tabla normal (casos)#Casos inversos (búsqueda inversa)|Casos inversos]]
- [ ] Hallar **qué valor** $x$ deja a la derecha/izquierda un porcentaje dado (percentil) → [[Manejo de la tabla normal (casos)]]
- [ ] ¿Qué $\sigma$ máximo tolera el proceso para que el 99 % cumpla la especificación? → [[Distribución normal]]
- [ ] Interpretar y decidir (SLA del ERP, espesor del cuero, reemplazo de correas) → [[Distribución normal]]

## Integrador

- [ ] Resolver un problema que **combina** binomial, hipergeométrica, Poisson y normal, justificando el modelo de cada ítem → [[Problema integrador de distribuciones]]
- [ ] Calcular la **probabilidad compuesta** (producto de eventos independientes) y **decidir** → [[Problema integrador de distribuciones]]

## Ejercicios de práctica sugeridos (cálculo)

- [ ] **Binomial (clase, p.5):** $n=10$, $p=0{,}12$: $P(X=2)$, $P(X=0)$, $P(X\ge1)$, $E$ y $DS$ ⟹ $0{,}2330$ · $0{,}2785$ · $0{,}7215$ · $1{,}2$ · $1{,}03$ → [[Distribución binomial]]
- [ ] **Guía 2025 TP5 ej.1:** $n=20$ turnos, $p=0{,}08$: ninguna activación ⟹ $0{,}92^{20}\approx0{,}1887$; más de 3 eventos ⟹ $1-P(x\le3)\approx0{,}0706$ *(cálculo propio)* → [[Distribución binomial acumulada]]
- [ ] **TP7 ej.1:** $p=0{,}4$, $n=5$: dos viajan $0{,}3456$; más de dos $0{,}3174$; no más de dos $0{,}6826$; $E=2$, $V=1{,}2$ → [[Distribución binomial acumulada]]
- [ ] **Guía 2025 TP5 ej.2:** $\lambda=2{,}5$ fallas/100 h: $P(0)=e^{-2{,}5}\approx0{,}0821$; $P(x\ge4)\approx0{,}2424$ *(cálculo propio)* → [[Distribución de Poisson]]
- [ ] **TP7 ej.10:** 0,2 imperfecciones/min: 1 en 3 min ⟹ $0{,}3293$; al menos 2 en 5 min ⟹ $0{,}2642$; a lo sumo 1 en 15 min ⟹ $0{,}1992$ → [[Proporcionalidad en Poisson]]
- [ ] **Guía 2025 TP5 ej.3 (= caso de la p.13):** $N=50$, $X=8$, $n=10$: $P(x=2)\approx0{,}3217$; $P(x>3)\approx0{,}0407$ *(la 2ª, cálculo propio)* → [[Distribución hipergeométrica]]
- [ ] **TP7 ej.13:** $N=20$, $X=15$, $n=4$, $x=3$ ⟹ $\frac{455\cdot5}{4845}\approx0{,}4696$ → [[Distribución hipergeométrica]]
- [ ] **TP8 ej.1** ($\mu=20$, $\sigma^2=64$): $P(12\le X\le28)=0{,}6826$; $P(8\le X\le12)=0{,}0919$; $P(X\ge8{,}4)=0{,}9265$; $P(X\ge30{,}56)=0{,}0934$ → [[Manejo de la tabla normal (casos)]]
- [ ] **TP8 ej.6** ($\mu=40$, $\sigma=2{,}5$): $P(X>45)=0{,}0228$; valor superado por el 90 % ⟹ $36{,}8$ → [[Manejo de la tabla normal (casos)]]
- [ ] **TP8 ej.8** ($\mu=80$, $\sigma=10$): $P(X\le60)=0{,}0228$; $P(60<X<75)=0{,}2857$; de 60 alumnos, $60\cdot P(X>90)=60\cdot0{,}1587\approx9{,}5$ no terminan → [[Manejo de la tabla normal (casos)]]
- [ ] **3er parcial práctico 2021, p.4:** 200 empleados, $\mu=120$, $\sigma=40$, normal: esperados con **$110$ o más** ⟹ $z=-0{,}25$; $0{,}5987\cdot200\approx120$ → [[Manejo de la tabla normal (casos)]]
- [ ] **Modelo de final (cátedra):** tiempo de producción $N(9;1{,}2)$ h; proporción de lotes en el turno ($X\le8$): $z=-0{,}83\Rightarrow0{,}5-0{,}2967=0{,}2033$ *(cálculo propio)* → [[Distribución normal]]

> [!note] Dónde están los enunciados
> Los enunciados completos están en la [[Fuentes/Guia TP ISI 2025.pdf|Guía TP 2025]] (TP5 y TP6) y en la [[GUIA TP P&E 2020.pdf|Guía TP 2020]] (TP7 y TP8); las resoluciones de otros años en [[TP7-Distribuciones Discretas de la Probabilidad.docx|TP7]] y [[TP8-Distribuciones Continuas de la Probabilidad.docx|TP8]]. Resultados "cálculo propio": **no** figuran en el material; verificarlos con la tabla de la cátedra.

→ Volver: [[PYE U5-6 - Distribuciones de probabilidad (Súper Resumen)|Súper Resumen U5-6]] · [[Unidad 5 y 6 - Distribuciones de probabilidad/index|Índice U5-6]] · [[Formulario PYE]].
