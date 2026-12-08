---
tags: [tpla-u4, lgr, pasos]
aliases: [Pasos para trazar el LGR, Reglas de Evans, Trazado del LGR]
---
# 🧭 LGR — pasos de trazado

*(T4 f.24-56; Guía 3 §1.1 y §1.2; Ogata §6-2, pp. 270-290.)* Es un método **mnemotécnico** (6 a 9 pasos según el sistema): el diagrama se **deduce**, no es perfecto sino **"suficientemente bueno"**; **solo los puntos de interés se calculan** analíticamente (f.24). No todos los pasos aplican a todos los problemas (f.25).

Partimos de $1+K\dfrac{N(s)}{D(s)}=0$, con $m$ ceros y $n$ polos de lazo abierto.

## Paso 1 — Polos, ceros y ramas (f.26-30)

Ubicar **polos ($\times$)** y **ceros ($\circ$)** de lazo abierto. **Ramas** = $n$ (si $n\ge m$). Si $n>m$, hay **$n-m$ ceros en el infinito**.

## Paso 2 — Eje real (f.31-38)

Un punto del eje real pertenece al LGR si **a su derecha** hay un **número impar** de polos y ceros reales de lazo abierto (se cuentan **juntos**).

> [!warning] ⚠️ Filmina vs libro
> La f.33 dice "a su **izquierda**". Es un error: el **libro** (Ogata p. 284) dice **derecha**, y el **propio ejemplo** de la filmina ($0,-1,-2$) lo confirma: el LGR está en $[-1,0]$ y en $(-\infty,-2]$, donde a la **derecha** hay un número **impar** de singularidades (f.35-38 usan el ángulo de prueba, que es lo correcto). **Contar a la derecha.**

## Paso 3 — Asíntotas (f.39-44)

Para $s\to\infty$ las ramas tienden a **$n-m$ rectas asíntotas**.

$$\boxed{\alpha_k=\frac{180^\circ(2k+1)}{n-m}},\quad k=0,1,\dots,n-m-1\qquad\qquad \boxed{\sigma_A=\frac{\sum p_j-\sum z_i}{n-m}}$$

- Los ángulos se miden **antihorariamente**; después de $n-m$ valores **se repiten** → hay **$n-m$ asíntotas distintas** (Guía 3 §1.2 i).
- $\sigma_A$ = **punto del eje real** donde **cruzan** todas (centroide). Se suman las **partes reales** (los conjugados cancelan lo imaginario).
- Si $n=m$ **no hay asíntotas**: se justifica analíticamente ($n-m=0$).

## Paso 4 — Puntos de ruptura / de ingreso (f.45-50)

Puntos donde **nacen o llegan ramas del eje real** (la rama sale al plano complejo o vuelve al eje). Condiciones (f.45-47):

- **Entre dos polos reales adyacentes** con LGR ⇒ **al menos un** punto de ruptura.
- **Entre dos ceros** (incluso uno en $\infty$) con LGR ⇒ **al menos un** punto de ingreso.
- **Entre un polo y un cero**: puede haber o no.

**Cálculo:** despejar $K=-\dfrac{D(s)}{N(s)}$ y resolver

$$\frac{dK}{ds}=0$$

Se obtienen candidatos; **solo valen** los que **(a)** pertenecen al LGR (paso 2) y **(b)** dan **$K>0$** (f.50: "no está sobre el lugar de las raíces ⇒ no es punto de ruptura real"). Las ramas salen **perpendiculares** al eje real (f.55: "tangencialmente a 90°").

## Paso 5 — Cruce con el eje imaginario (f.51-54)

Dos caminos:

1. **Reemplazar $s=j\omega$** en la ecuación característica, igualar a cero **parte real** e **imaginaria** y resolver $\omega$ y $K$ → **$\omega_{crítico}$** y **$K_{crítico}$**.
2. **Routh** ([[Criterio de estabilidad de Routh]]): el $K$ que anula la fila $s^1$ da $K_{crit}$; la **ecuación auxiliar** de la fila $s^2$ da $\pm j\omega_{crit}$.

> [!important] Qué dicen $\omega_{crit}$ y $K_{crit}$ (Guía 3 §2.2 f-h)
> Para $K>K_{crit}$ las ramas pasan al **semiplano derecho** ⇒ **inestable**; en $K=K_{crit}$ hay **polos sobre el eje $j\omega$** (marginal) con **oscilación de frecuencia $\omega_{crit}$**.
> Si **no existe** un $K_{crit}>0$ real (p. ej. da **negativo** o $\omega$ imaginaria), **el LGR no atraviesa** el eje imaginario: el sistema es **estable para todo $K>0$**.

## Paso 6 — Ángulos de salida y de llegada (complejos)

Desde un **polo complejo** (salida) o hacia un **cero complejo** (llegada):

$$\theta_{salida}=180^\circ-\sum(\text{ángulos de los demás polos a este polo})+\sum(\text{ángulos de los ceros a este polo})$$

$$\theta_{llegada}=180^\circ-\sum(\text{ángulos de los demás ceros a este cero})+\sum(\text{ángulos de los polos a este cero})$$

Ángulos medidos desde la **dirección positiva del eje real**, anti-horarios. El conjugado tiene el **ángulo opuesto**. Ejemplo numérico: [[LGR - ejemplo resuelto de la cátedra]].

## Paso 7 — Dibujar (f.55-56)

Inferir el diagrama: las ramas **salen de los polos**, pasan por los **puntos de ruptura** y los **cruces de $j\omega$**, y **se dirigen hacia los ceros o las asíntotas**. Marcar **todos** los valores calculados.

## Hallar $K$ en un punto del LGR

Con la condición de magnitud: $K=\dfrac{\prod\lvert s_0-p_j\rvert}{\prod\lvert s_0-z_i\rvert}$ (longitudes de los vectores desde cada polo y cero al punto $s_0$). Es la base del **diseño** (elegir polos dominantes con cierto $\zeta$ y hallar el $K$).

## Resumen de una línea

> **Polos/ceros → eje real (derecha impar) → asíntotas ($180(2k+1)/(n-m)$, centroide) → ruptura ($dK/ds=0$, validar) → cruce $j\omega$ (Routh) → ángulos → trazar.**

## 🔗 Relacionado
[[LGR - concepto y condiciones]] · [[LGR - ejemplo resuelto de la cátedra]] · [[LGR con MATLAB y SciLab]] · [[Preguntas TPLA U4]]
