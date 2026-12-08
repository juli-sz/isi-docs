---
tags: [tpla-u4, lgr, ejemplo]
aliases: [Ejemplo LGR cátedra, Ejercicio de ejemplo LGR]
---
# 📝 LGR — ejemplos resueltos

*(U3-Ejercicio de Ejemplo – LGR; T4 f.26-56; Guía 3.)* Se muestra **cómo propone la cátedra** resolver y presentar el ejercicio: ecuación característica → asíntotas → centroide → rupturas → $K$ y $\omega$ críticos → ángulos → gráfico (con software).

## A. Ejemplo de la cátedra (con ceros y polos complejos)

**Dato:** ceros $1\pm2j,\ -3$; polos $4,\ -2,\ -2\pm3j$. 

> [!note] Erratas del enunciado
> El PDF escribe los polos como "$-2+3j;\,-2+3j$" (repetido): es una **errata**, debe ser $-2+3j$ y $-2-3j$ (el desarrollo usa el conjugado).

**Ecuación característica** ($n=4$, $m=3$):

$$1+\frac{K(s^2-2s+5)(s+3)}{(s-4)(s^2+4s+13)(s+2)}=1+\frac{K(s^3+s^2-s+15)}{s^4+2s^3-3s^2-58s-104}=0$$

| Paso | Cálculo | Resultado |
|---|---|---|
| **Eje real** (singularidades reales: $4,-2,-3$) | derecha impar | LGR en $[-2,\,4]$ y en $(-\infty,\,-3]$ |
| **Asíntotas** | $n-m=1$; $\alpha=\dfrac{180(2\cdot0+1)}{1}$ | **una**, a **180°** |
| **Centroide** | $\dfrac{(4-2-2-2)-(1+1-3)}{1}=\dfrac{-2+1}{1}$ | **$-1$** |
| **Rupturas** | $K=-\dfrac{s^4+2s^3-3s^2-58s-104}{s^3+s^2-s+15}$; $\dfrac{dK}{ds}=0$ ⇒ numerador $-s^6-2s^5-2s^4-172s^3-463s^2-118s+974=0$ | raíces: $-5{,}15$ ✔, $1{,}12$ ✔ (ambas en el LGR); $-1{,}9\pm1{,}21j$ ✘; $2{,}92\pm4{,}95j$ ✘ |
| **Cruce de $j\omega$** | $s=j\omega$ (con $\omega \neq 0$), ver abajo | $\omega=\pm3{,}21$ con $K=-6{,}96<0$ ⇒ **no cruza** el eje imaginario con $K>0$ |
| **Salida** del polo $-2+3j$ | $180^\circ-(90^\circ+90^\circ+153^\circ)+(71^\circ+161^\circ+121^\circ)$ | **$200^\circ$** (cálculo exacto: $200{,}7^\circ$) |
| **Llegada** al cero $1+2j$ | $180^\circ-(27^\circ+90^\circ)+(342^\circ+34^\circ+59^\circ+146^\circ)-360^\circ$ | **$284^\circ$** |
| **Llegada** al cero $1-2j$ | simétrico | **$76^\circ$** |

**Detalle del cruce con $j\omega$:** $s=j\omega$ en $s^4+2s^3-3s^2-58s-104+K(s^3+s^2-s+15)=0$. 

- Parte imaginaria: $\omega\,[(-\omega^2-1)K-2\omega^2-58]=0\Rightarrow K=-\dfrac{2\omega^2+58}{\omega^2+1}$.
- Reemplazando en la real: $-\omega^6-6\omega^4+76\omega^2+974=0\Rightarrow\omega^2=10{,}3\Rightarrow\omega=\pm3{,}21$, y entonces $K=-6{,}96$.

> [!important] Conclusión (Guía 3 §2.2 h)
> El único par $(\omega,K)$ con $\omega \neq 0$ tiene **$K<0$**: para $K>0$ las ramas **no atraviesan** el eje imaginario en puntos $\pm j\omega$.
> Eso **no** significa "estable": el sistema tiene un **polo de lazo abierto en $+4$** (semiplano derecho). Esa rama se mueve hacia la izquierda solo hasta la ruptura en $1{,}12$ y de ahí va hacia el cero $1+2j$ (parte real $+1$): **queda siempre en el semiplano derecho** ⇒ el lazo cerrado es **inestable para todo $K>0$**.
> *(Verificación propia: la rama que sale de $-2$ sí pasa por $s=0$, con $\omega=0$, para $K=104/15\approx6{,}93$; ese cruce real no lo detecta el planteo con $\omega \neq 0$.)*

> [!warning] ⚠️ Discrepancias menores de la cátedra
> - **$K_{crit}$:** el desarrollo manual da $-6{,}93$ (por redondear $\omega=3{,}22$); con $\omega=3{,}2079$ (SciLab `kpure`) es **$-6{,}96$**. Vale **$-6{,}96$**.
> - **Ángulo de salida del polo inferior** ($-2-3j$): el PDF da $158^\circ$; por **simetría** debe ser $-200{,}7^\circ\equiv159{,}3^\circ$ (diferencia por redondeo de los arcotangentes).
> - **Punto de ruptura $1{,}12$:** pertenece al segmento $[-2,\,4]$ (que sí es LGR), por eso se acepta.

**Comandos MATLAB/SciLab** del ejercicio: [[LGR con MATLAB y SciLab]] (`zp2tf`, `polyder`, `roots`, `rlocus`, `kpure`).

## B. Ejemplo de las filminas (T4 f.26-56): $G H=\dfrac{K}{s(s+1)(s+2)}$

| Paso | Resultado |
|---|---|
| Polos/ceros | polos $0,-1,-2$; **sin ceros**; **3 ramas**; 3 ceros en $\infty$ |
| Eje real | LGR en $[-1,\,0]$ y $(-\infty,\,-2]$ (f.34-38) |
| Asíntotas | $\alpha=60^\circ,\,180^\circ,\,300^\circ$; centroide $\dfrac{0-1-2}{3}=-1$ |
| Ruptura | $K=-(s^3+3s^2+2s)$; $\dfrac{dK}{ds}=-(3s^2+6s+2)=0\Rightarrow s=-0{,}4226$ ✔ (en $[-1,0]$); $s=-1{,}5774$ ✘ (no está en el LGR) |
| Cruce $j\omega$ | Routh con $s^3+3s^2+2s+K$ ⇒ **$K_{crit}=6$**, $\omega=\pm j\sqrt2$ ($\pm1{,}414$); una rama sobre el eje real toca el $j\omega$ en $s=0$ para $K=0$ (f.54) |

Es **el mismo** $K=6$ que se obtiene por [[Criterio de estabilidad de Routh]] y por [[Márgenes de ganancia y de fase|margen de ganancia]] ($GM=\dfrac{6}{K}$).

## C. Verificaciones de la Guía 3 (§2.2, resolución manual)

Resueltas aquí con el mismo método, como **modelo**:

**Ej. 1:** ceros: ninguno; polos $0,-3,-6$.
- $s^3+9s^2+18s+K=0$; LGR en $[-3,\,0]$ y $(-\infty,\,-6]$.
- Asíntotas $60^\circ,180^\circ,300^\circ$; centroide $\dfrac{-9}{3}=-3$.
- Ruptura: $3s^2+18s+18=0\Rightarrow s^2+6s+6=0\Rightarrow s=-3\pm\sqrt3=-1{,}27\ ✔,\ -4{,}73\ ✘$.
- Routh: $\dfrac{162-K}{9}=0$ ⇒ **$K_{crit}=162$**, ecuación auxiliar $9s^2+162=0$ ⇒ $\omega_{crit}=\sqrt{18}=4{,}24$.

**Ej. 1 de §2.1:** $1+\dfrac{K}{s^3+5s^2+4s}=0$ (polos $0,-1,-4$).
- LGR en $[-1,\,0]$ y $(-\infty,\,-4]$; asíntotas $60^\circ,180^\circ,300^\circ$; centroide $-\dfrac53$.
- Ruptura: $3s^2+10s+4=0\Rightarrow s=-0{,}465\ ✔,\ -2{,}87\ ✘$.
- Routh: $\dfrac{20-K}{5}=0$ ⇒ **$K_{crit}=20$**, $5s^2+20=0$ ⇒ $\omega_{crit}=2$.

> [!note] Alcance
> El resto de los ejercicios (2-9 de §2.1, 2-9 de §2.2, las figuras de §2.3 y todos los de §3) **se resuelven igual**; las figuras de §2.3 **no se pueden leer** en este apunte, y los de §3 requieren **software** ([[LGR con MATLAB y SciLab]]).

## 🔗 Relacionado
[[LGR - pasos de trazado]] · [[LGR - concepto y condiciones]] · [[Criterio de estabilidad de Routh]] · [[Preguntas TPLA U4]]
