---
tags: [tpla-u3, controladores, pid]
aliases: [PID, Control proporcional, Control integral, Control derivativo, PI, PD]
---
# 🧰 Acciones de control P, I, PI, PD y PID

*(T3 f.85-100; Ogata §2-3, pp. 21-27 (acciones básicas), §5-7, pp. 218-225 (efecto de la acción integral y derivativa); sintonía de PID: cap. 8.)*

$e(t)$ = señal de error, $u(t)$ = señal de control.

| Acción | Ley en el tiempo | FT del controlador | Parámetros |
|---|---|---|---|
| **P** | $u=K_p\,e$ | $K_p$ | ganancia $K_p$ |
| **I** | $u=\dfrac{K_p}{T_i}\displaystyle\int_0^t e\,dt$ | $\dfrac{K_p}{T_is}$ | tiempo integral $T_i$ |
| **PI** | $u=K_p\!\left(e+\dfrac1{T_i}\!\int e\,dt\right)$ | $K_p\!\left(1+\dfrac1{T_is}\right)$ | $K_p,\ T_i$ |
| **PD** | $u=K_p\!\left(e+T_d\dfrac{de}{dt}\right)$ | $K_p(1+T_ds)$ | $K_p,\ T_d$ |
| **PID** | suma de las tres | $K_p\!\left(1+\dfrac1{T_is}+T_ds\right)$ | $K_p,\ T_i,\ T_d$ |

*(Equivalente: $K_p+\dfrac{K_i}{s}+K_ds$, con $K_i=K_p/T_i$, $K_d=K_pT_d$.)*

## Qué aporta cada acción

| Acción | Efecto | Contra |
|---|---|---|
| **P** | **Reduce** el error y acelera la respuesta; es lo más simple | Deja un **error permanente (offset)** si la planta es tipo 0; subir $K_p$ **reduce la estabilidad** |
| **I** | **Elimina el error** en estado estable ante escalón (**sube un tipo** el sistema: un integrador) | **Agrega retardo de fase** (−90°) ⟹ puede **desestabilizar** u oscilar; respuesta más lenta |
| **D** | **Anticipa** (actúa sobre la **pendiente** del error): aporta **amortiguamiento**, reduce el sobreimpulso, estabiliza | **Amplifica el ruido** de alta frecuencia; **no actúa** sobre un error constante; no puede usarse solo |
| **PI** | Error nulo al escalón con respuesta razonable. **El más usado en la industria** (f.95) | Más lento que el P puro |
| **PID** | Combina lo bueno: precisión (I) + estabilidad/rapidez (D) | Tres parámetros a **sintonizar** |

> [!important] Ideas clave
> - **P**: velocidad ↔ **offset**.
> - **I**: elimina el offset ↔ **pone en riesgo la estabilidad**.
> - **D**: mejora la estabilidad y el transitorio ↔ **ruido**.
> - El PID **agrega a la FT de lazo abierto** un **polo en el origen** (I) y **dos ceros** (por el numerador $T_iT_ds^2+T_is+1$), lo que se aprovecha en [[LGR - concepto y condiciones|el lugar de las raíces]] para **atraer** las ramas hacia la izquierda.

## Relación con el error en estado estable

Con **acción integral** el lazo abierto gana un integrador ⟹ pasa del tipo $N$ al $N+1$ ([[Tipo de sistema y constantes de error]]): un **tipo 0** con PI se vuelve **tipo 1** y el error al escalón queda en **cero**. Con perturbaciones, el integrador debe estar **en el controlador** ([[Error por perturbaciones]]).

> [!example] Mini ejercicio
> Planta $G_p=\dfrac{2}{s+1}$ (tipo 0) con realimentación unitaria. Con **P** ($K_p=4$): $K_p^{lazo}=\lim G=8$ ⟹ $e_{ss}=\dfrac{1}{1+8}=0{,}11$ (11 %). Con **PI** $\;4\!\left(1+\dfrac1{s}\right)$: tipo 1 ⟹ $e_{ss}=0$.

## 🔗 Relacionado
[[Controladores automáticos]] · [[Estabilidad de sistemas lineales]] · [[Criterio de estabilidad de Routh]] · [[Preguntas TPLA U3]]
