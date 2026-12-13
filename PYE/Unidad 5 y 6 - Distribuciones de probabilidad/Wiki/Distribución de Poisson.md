---
tags: [pye-u5-6, poisson, discretas]
aliases: [Poisson, Distribución de sucesos raros, Fórmula de Poisson]
---
# 🕒 Distribución de Poisson

*(U5-6 p.7-11 y Anexo p.28-31; Guía TP 2025 TP5; TP7 ej.7-12, 17, 20.)* Modela la **cantidad de veces que ocurre un evento raro** en un **intervalo continuo** de tiempo, espacio o área. Es la **distribución de los sucesos escasos**.

## Condiciones de aplicación (p.7)

1. **Resultados dicotómicos e independencia** (igual que la binomial).
2. **Probabilidad constante** a lo largo del proceso.
3. **$n$ muy grande** ($n\to\infty$).
4. **$p$ muy pequeña** ($p\to0$).
5. Los eventos ocurren en un **intervalo continuo** de tiempo o espacio, **no en instantes fijos**.

**Parámetro $\lambda$:** $\lambda=n\cdot p$ = **tasa media** de ocurrencia en el intervalo de referencia. Cuando $n\to\infty$ y $p\to0$, el producto $n\,p$ **se mantiene finito y constante**.

> [!tip] ¿Cuándo es "suficientemente grande/pequeña"? (p.7)
> **Criterio práctico** de la cátedra: se puede usar Poisson cuando **$n>100$ y $p<0{,}01$**, o cuando **$n\cdot p\le10$**, *en los casos en que el evento no ocurra en un espacio o tiempo continuo* (lectura nuestra: cuando se trata de ensayos discretos que en rigor son binomiales y se los aproxima). Ver [[Aproximaciones entre distribuciones]].

## Fórmula (p.9)

$$P(X=x)=\frac{e^{-\lambda}\,\lambda^{x}}{x!}\qquad x=0,1,2,\dots$$

$x$ es la variable aleatoria (conteo) y $\lambda$ el parámetro. **No hay tope** superior para $x$.

**¿De dónde viene? (p.7-9)** Se divide una superficie en 4, 16, 64… zonas iguales; en cada zona puede haber a lo sumo un defecto con probabilidad $p/4,\ p/16,\ p/64,\dots$ y se aplica la binomial. El **promedio** $n\cdot p$ **no cambia** al subdividir, pero el error (suponer un solo defecto por zona) se hace cada vez menor. **En el límite** ($n\to\infty$, $p\to0$, $np=\lambda$) la binomial **tiende a** la fórmula de Poisson (desarrollo del límite en el Anexo, p.28-29).

**Condición de cierre (p.9):**
$$\sum_{x=0}^{\infty}\frac{e^{-\lambda}\lambda^x}{x!}=e^{-\lambda}\left[\frac{\lambda^0}{0!}+\frac{\lambda^1}{1!}+\frac{\lambda^2}{2!}+\cdots\right]=e^{-\lambda}\,e^{\lambda}=1$$
(el corchete es el **desarrollo en serie de $e^{\lambda}$**).

## Parámetros (p.10)

$$E(x)=\lambda\qquad V(x)=\lambda$$

> [!important] Característica única
> **Esperanza = varianza = $\lambda$.** Sirve para **verificar** si datos reales siguen Poisson: si la **media muestral** y la **varianza muestral** son **aproximadamente iguales**, Poisson es un buen candidato.

## En Excel (p.9)

`POISSON.DIST(x; media; acumulado)` — `media` es $\lambda$; `acumulado` = `VERDADERO`/`FALSO`.

## Ejemplos del material

> [!example] Fallas eléctricas en el tambor de curtido (p.10) — $\lambda=2$ por turno de 8 h
> - $P(X=3)=\dfrac{e^{-2}\cdot2^3}{3!}=\dfrac{0{,}1353\cdot8}{6}\approx\mathbf{0{,}1804}$
> - $P(X=0)=e^{-2}\approx\mathbf{0{,}1353}$ (solo 13,5 % de turnos sin interrupciones)
> - **Media jornada:** $\lambda'=2\cdot\frac48=1$ ⟹ $P(X\ge1)=1-e^{-1}=1-0{,}3679=\mathbf{0{,}6321}$ → ver [[Proporcionalidad en Poisson]].

> [!example] Defectos puntuales en metros de cuero (p.10-11) — $\lambda=0{,}8$ por metro
> - $P(X=0)=e^{-0{,}8}\approx\mathbf{0{,}4493}$ · $P(X=1)=e^{-0{,}8}\cdot0{,}8\approx\mathbf{0{,}3595}$
> - **Más de 2 defectos en 3 m:** $\lambda'=0{,}8\cdot3=2{,}4$ ⟹ $P(X>2)=1-0{,}0907-0{,}2177-0{,}2613=\mathbf{0{,}4303}$

> [!example] Tickets en el ERP (p.11) — $\lambda=4$ por hora
> $P(X=6)=\dfrac{e^{-4}\cdot4^6}{6!}=\dfrac{0{,}01832\cdot4096}{720}\approx\mathbf{0{,}1042}$

> [!example] TP7 ej.7 (rayos gamma, $\lambda=5{,}8$ por segundo)
> El detector deja de operar con **más de 2**: $P(X>2)=1-[P(0)+P(1)+P(2)]=1-(0{,}0030+0{,}0176+0{,}0509)=\mathbf{0{,}928}$.

> [!example] Parcial 2do (2021), pregunta teórica
> En una Poisson la varianza es 5,6 y el experimento se realiza $n=40$ veces. Como $V=\lambda=np$ ⟹ $p=\dfrac{5{,}6}{40}=\mathbf{0{,}14}$.

## Preguntas para razonar de la presentación (p.11)

- **¿Por qué "sucesos raros"?** Porque $p\to0$: el evento es muy poco probable en cada subintervalo, aunque sobre el total se espere $\lambda$ ocurrencias.
- **$\bar x=3{,}2$ y $s^2=5{,}8$:** la media y la varianza **no** son parecidas ⟹ Poisson **no** es un buen modelo (el material no desarrolla qué ajuste aplicar).
- **Dos tambores independientes con $\lambda=2$ cada uno:** la tasa combinada es $2+2=4$ por turno, y el total sigue Poisson. *(Resultado estándar; la presentación solo formula la pregunta.)*

> [!warning] ⚠️ Notación en la derivación (p.8)
> En la deducción por subdivisión de zonas, la presentación llama $p$ al **promedio de defectos de la superficie total** ("el promedio es $p$"), mientras que después define $\lambda=n\cdot p$. Es el mismo número: el promedio total $=n\cdot(p/n)$.

## 🔗 Relacionado
[[Proporcionalidad en Poisson]] · [[Distribución binomial]] · [[Aproximaciones entre distribuciones]] · [[Cómo elegir la distribución]]
