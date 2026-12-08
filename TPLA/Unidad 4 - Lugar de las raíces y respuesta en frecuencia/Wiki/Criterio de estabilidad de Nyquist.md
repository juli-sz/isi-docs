---
tags: [tpla-u4, frecuencia, nyquist, estabilidad]
aliases: [Criterio de Nyquist, Nyquist estabilidad]
---
# 🛡️ Criterio de estabilidad de Nyquist

*(T4 f.126-135; Guía 4 §1.1 y §1.3 e-k; Ogata §7-5, pp. 445-454 (criterio en p. 451).)*

## Idea intuitiva (f.126-130)

Ante una entrada senoidal, la **inestabilidad** aparece si, cuando el **desfase** del lazo abierto es **$180^\circ$** (la realimentación pasa a **sumarse** en vez de restarse), la **magnitud** es **mayor que 1**: la señal **crece** continuamente. Con magnitud menor que 1 se alcanza una condición estable.

En el plano $GH$: $180^\circ$ de fase significa **apuntar al eje real negativo**; si la magnitud ahí **no excede 1**, la traza **no encierra** el punto $-1+j0$ ⇒ estable.

> [!warning] ⚠️ Filmina vs libro
> La f.128 afirma: "**si el sistema en lazo abierto es estable, el sistema en lazo cerrado también será estable**". **Es falso en general**: un lazo abierto estable puede dar un lazo cerrado **inestable** si $K$ es grande (p. ej. $\dfrac{K}{s(s+1)(s+2)}$ con $K>6$). El criterio correcto es el de abajo; la frase solo vale como intuición **a bajas ganancias**.

## Criterio general

Sea $P$ = nº de **polos de lazo abierto $G(s)H(s)$ en el semiplano derecho**, $N$ = nº de **vueltas en sentido horario** que da la traza de $G(j\omega)H(j\omega)$ (para $\omega:-\infty\to+\infty$) **alrededor de $-1+j0$**, y $Z$ = nº de **polos de lazo cerrado en el semiplano derecho** (ceros de $1+GH$):

$$\boxed{Z=N+P}$$

**El lazo cerrado es estable ⇔ $Z=0$ ⇔ $N=-P$**: la traza debe dar **$P$ vueltas en sentido antihorario** alrededor de $-1$.

| Caso | Enunciado (Guía 4 §1.1) |
|---|---|
| **a) $GH$ sin polos en el eje $j\omega$** | Contorno de Nyquist = **todo el eje $j\omega$** + semicircunferencia de radio infinito (cerrada por la derecha, sentido **horario**). Si $GH$ tiene $P$ polos a la derecha, para estabilidad la traza debe encerrar **$P$ veces** a $-1+j0$ **en sentido antihorario**. |
| **b) $GH$ con polos en el eje $j\omega$** | El contorno **esquiva** esos polos con **semicircunferencias infinitesimales hacia la derecha**; el mismo conteo con $Z=N+P$ (los polos sobre el eje **no se cuentan** como inestables en $P$). |
| **Si $P=0$** | **Estable ⇔ la traza no encierra a $-1+j0$** ($N=0$). |

## Preguntas de la Guía 4 (§1.3)

**e) Ventaja sobre otros métodos.** Decide la estabilidad **del lazo cerrado a partir de la respuesta en frecuencia del lazo abierto**, que se puede **medir experimentalmente** (sin conocer el modelo ni factorizar polinomios), **maneja retardos puros**, y **da la estabilidad relativa** (márgenes) y **cómo mejorarla**.

**f) Aplicación conforme.** Una función compleja analítica **$F(s)$** "aplica" (mapea) una curva del plano $s$ en una curva del plano $F$ **conservando los ángulos** entre curvas: es la herramienta (junto con el **principio del argumento**) que justifica contar **encierros** del origen por $F(s)=1+GH$ para contar sus ceros y polos en el semiplano derecho.

**h) Márgenes de un sistema estable.** Debe tener **MF y MG positivos**. Para diseño: **MF de $30^\circ$ a $60^\circ$** y **MG $>6$ dB** (Ogata p. 467) → [[Márgenes de ganancia y de fase]].

**i) ¿Puede un sistema ser estable y tener polos en el semiplano derecho?** Sí, **depende de qué polos**: con polos de **lazo cerrado** a la derecha **nunca** es estable; pero con polos de **lazo abierto** a la derecha ($P>0$) el lazo **cerrado puede ser estable** (la realimentación los mueve a la izquierda), **si $N=-P$**.

**j) En el plano $GH$**, con $P$ polos de lazo abierto a la derecha, la traza debe **encerrar $-1$ exactamente $P$ veces en sentido antihorario**. **No hay contradicción**: la afirmación "polos en el semiplano derecho ⇒ inestable" se refiere a los de **lazo cerrado** (los de la FT total); los de lazo abierto **pueden** estar a la derecha si el lazo los estabiliza. (Ejemplo: planta $\dfrac{1}{s-1}$ con $K>1$ y realimentación unitaria: lazo cerrado $\dfrac{K}{s+K-1}$ estable.)

**k) ¿Si $H(s)\ne1$?** Sí se puede: el criterio se aplica a **$G(s)H(s)$** (la función de **lazo abierto completa**). Para otros criterios (error, Routh sobre $G/(1+GH)$ equivalente, márgenes con $H=1$) se **reduce** a realimentación unitaria: $G_{eq}=\dfrac{G}{1+G(H-1)}$ ([[Error en estado estable]]).

## Ejemplo de las filminas (f.131-145): hallar $K$ límite

La cátedra plantea: **magnitud** y **fase** de $G(j\omega)H(j\omega)$; la **condición limitante** es fase $=-180^\circ$ ⇒ se halla **$\omega_{cf}$**; con ese $\omega$ se pone **magnitud $=1$** y se despeja **$K$** ⇒ **estable para $K<K_{lim}$** (f.133-135, 140-145). Es **el mismo procedimiento** que la [[Ejemplo resuelto de márgenes (cátedra)|resolución con márgenes]].

> [!example] Comprobación con $G=\dfrac{K}{s(s+1)(s+2)}$
> $\angle G=-90^\circ-\arctan\omega-\arctan\dfrac\omega2=-180^\circ\Rightarrow\omega_{cf}=\sqrt2$. $\lvert G(j\sqrt2)\rvert=\dfrac{K}{\sqrt2\cdot\sqrt3\cdot\sqrt6}=\dfrac K6=1\Rightarrow K_{lim}=6$ (igual que **Routh** y el **LGR**). **Margen de ganancia:** $\dfrac6K$; en dB: $20\log\dfrac6K$ (con $K=3$: $6$ dB).

## 🔗 Relacionado
[[Diagrama polar y de Nyquist]] · [[Márgenes de ganancia y de fase]] · [[Estabilidad de sistemas lineales]] · [[Criterio de estabilidad de Routh]] · [[Preguntas TPLA U4]]
