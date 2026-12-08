---
tags: [tpla-u2, polos-y-ceros, plano-s]
aliases: [Plano s, Plano complejo, Patrón de polos y ceros]
---
# 🎯 Polos y ceros

*(T2 f.105-110, 114-125; luego T3 f.53-64 para estabilidad.)*

$$G(s)=\frac{N(s)}{D(s)}=K\frac{(s-z_1)(s-z_2)\cdots}{(s-p_1)(s-p_2)\cdots}$$

| | Qué son | Efecto |
|---|---|---|
| **Ceros $z_i$** | Raíces del **numerador** | **No** determinan los exponentes de la respuesta (solo los residuos) |
| **Polos $p_k$** | Raíces del **denominador** (hacen **indeterminada** a $G$) | **Determinan toda la dinámica**: la forma de la respuesta |

## El plano complejo $s=\sigma+j\omega$ (f.106, 116-124)

- **Eje real $\sigma$ = amortiguamiento:** determina si la salida **se estabiliza** y **a qué velocidad**.
- **Eje imaginario $j\omega$ = frecuencia compleja:** frecuencia con que **oscila** la salida (compleja porque está multiplicada por $j$).
- Cada polo aporta un término $e^{p t} = e^{\sigma t}\left(\cos\omega t + j\sin\omega t\right)$: **exponencial × senoidal**. La exponencial es la **envolvente**: **creciente** si $\sigma>0$, **decreciente** si $\sigma<0$ (f.121).

> [!tip] Con solo conocer los polos se conoce la respuesta
> Envolvente según la **distancia al eje imaginario** ($\sigma$); frecuencia de oscilación según la **distancia al eje real** ($\omega$) (f.124).

| Ubicación del polo | Término en el tiempo | Comportamiento |
|---|---|---|
| Real **negativo** $-a$ | $e^{-at}$ | decae sin oscilar (más rápido cuanto mayor $a$) |
| Real **positivo** $+a$ | $e^{at}$ | **crece** → inestable |
| En el **origen** | constante / rampa | integrador |
| Par $-\sigma \pm j\omega$ | $e^{-\sigma t}\sin(\omega t+\varphi)$ | **oscilación amortiguada** |
| Par $\pm j\omega$ (eje imaginario) | $\sin\omega t$ | **oscilación sostenida** (marginal) |
| Par $+\sigma\pm j\omega$ | $e^{\sigma t}\sin(\omega t+\varphi)$ | oscilación **creciente** → inestable |

## Semiplano estable e inestable (f.125)

- **Semiplano izquierdo** ($\sigma<0$): **estable**. **Semiplano derecho** ($\sigma>0$): **inestable**.
- Sobre el **eje $j\omega$**: **críticamente (marginalmente) estable**.
- Un sistema lineal es estable **si y solo si todos sus polos de lazo cerrado** están en el semiplano izquierdo → [[Estabilidad de sistemas lineales]].

## 🔗 Relacionado
[[Antitransformada y fórmula de Heaviside]] · [[Modelos matemáticos y función de transferencia]] · [[LGR - concepto y condiciones]] (los polos de lazo cerrado en función de $K$)
