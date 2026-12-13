---
tags: [pye-u4, esperanza, varianza, propiedades]
aliases: [Propiedades de la esperanza, Propiedades de la varianza, Transformación lineal de una variable]
---
# 🧰 Propiedades de la esperanza y la varianza

*(U4 p.12 para la esperanza; U2 p.20 y Apunte 2020 §2.4 para las de la varianza; T-PREGUNTERO, ejercicios de medidas.)* Permiten **calcular sin rehacer la tabla** cuando la variable se **transforma**: cambio de origen ($a+X$), de escala ($aX$) o suma de variables.

## Esperanza (p.12)

La presentación las enuncia **de manera idéntica a las propiedades de la media aritmética**:

| | Propiedad | Se lee |
|---|---|---|
| a) | $E(a+x_i)=a+E(x_i)$ | la esperanza de una **constante más una variable** es la constante más la esperanza |
| b) | $E(a\cdot x_i)=a\cdot E(x_i)$ | la esperanza del **producto de una constante por una variable** es la constante por la esperanza |
| c) | $E(x_i+y_i)=E(x_i)+E(y_i)$ | la esperanza de la **suma de dos variables** es la suma de sus esperanzas |

## Varianza

> [!warning] ⚠️ La presentación U4 **no enuncia** propiedades de $V(x)$
> Solo dice que $V(x)$ es el equivalente poblacional de $S_x^2$ (U4 p.15). Las propiedades siguientes son las de la **varianza** de la **Unidad 2** (U2 p.20), que **se extienden** a la variable aleatoria; se las cita con esa fuente.

| Transformación | Resultado | Idea |
|---|---|---|
| Constante $c$ | $V(c)=0$ | una constante **no varía** |
| **Sumar o restar** una constante: $x_i\pm A$ | $V(x\pm A)=V(x)$ | **no cambia** la dispersión (solo desplaza) |
| **Multiplicar** por una constante: $c\,x_i$ | $V(c\,x)=c^2\,V(x)$ | la varianza se multiplica por **$c^2$** |
| Combinación: $(x_i-A)/c$ | $V=V(x)/c^2$ | |

Consecuencia para el desvío: $DS(c\,x)=\lvert c\rvert\,DS(x)$ y $DS(x\pm A)=DS(x)$.

> [!note] Suma de variables independientes
> $V(X+Y)=V(X)+V(Y)$ si $X$ e $Y$ son **independientes** (resultado estándar de la teoría; **no figura en la presentación U4**). Se usa en la Unidad 7 para la varianza de la media muestral.

> [!example] Aplicación a la distribución de defectos (cálculo propio con p.12-15)
> $X$ = defectos por cuero, $E(x)=1{,}00$, $V(x)=1{,}00$. Sea $Y=2X+1$:
> $E(Y)=2\cdot1{,}00+1=\mathbf{3{,}00}$ (propiedades a y b) y $V(Y)=2^2\cdot1{,}00=\mathbf{4{,}00}$ (el $+1$ **no** afecta), $DS(Y)=2$.

> [!example] Del pregunterio (T-PREGUNTERO, ejercicios 7 y 15 de medidas)
> - Media 28 y **todos los valores aumentan 10 %** (es multiplicar por 1,1): nueva media $=1{,}1\cdot28=\mathbf{30{,}8}$ (propiedad b).
> - Ayuda de $300$ con desvío 50 que **disminuye $30$** (restar una constante): el desvío **no cambia**, $S_2=S_1$.

> [!warning] Errores típicos
> - $V(c\,x)=c\,V(x)$ ❌ → es **$c^2V(x)$**.
> - Creer que sumar una constante **aumenta** la varianza ❌ → **no cambia**.
> - $E(x^2)=[E(x)]^2$ ❌ → la diferencia es $V(x)$.

## 🔗 Relacionado
[[Esperanza matemática]] · [[Varianza de una variable aleatoria]] · [[Decisiones con esperanza matemática]] · [[Preguntas PYE U4]]
