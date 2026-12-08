---
tags: [tpla-u2, laplace, heaviside]
aliases: [Heaviside, Fracciones parciales, Antitransformada de Laplace]
---
# ↩️ Antitransformada y fórmula de Heaviside

*(T2 f.111-115; Guía 1 §1.3 "fracciones parciales"; Guía 2 §1.3 "Enuncie el Método de Heaviside".)*

**Antitransformar** = volver de $F(s)$ a $f(t)$. Se puede con: **(1) tablas**, **(2) fórmula de Heaviside**, **(3) software** (MATLAB) (f.111).

## Método de las fracciones parciales

Descomponer $F(s)=\dfrac{P(s)}{Q(s)}$ en una **suma de fracciones simples** (una por polo), con coeficientes (**residuos**) a determinar, y antitransformar **cada término** por tabla.

## Fórmula de Heaviside (f.112-113)

Para $F(s) = \dfrac{P(s)}{Q(s)}$ con $P$ de grado $M$, $Q$ de grado $N$, **$M<N$** y **$Q(s)$ sin raíces múltiples**:

$$\boxed{f(t) = \sum_{k=1}^{N} \frac{P(p_k)}{Q'(p_k)}\,e^{p_k t}}$$

- $p_k$ = **$k$-ésima raíz de $Q(s)$** (polos de $F$); $Q'(s)=dQ/ds$.
- **Solo importan las raíces del denominador** (polos): las del numerador (ceros) **no definen** los exponentes, solo los residuos (f.114).
- El tiempo solo aparece en el exponente. Las **raíces complejas vienen en pares conjugados**: las partes imaginarias de la sumatoria **se cancelan** y $f(t)$ **es real** (f.115). Por la fórmula de Euler, cada par aporta $e^{\sigma t}(A\cos\omega t + B\sin\omega t)$ (f.117-120).

> [!warning] Condición
> Con **raíces múltiples** no vale; hay que usar fracciones parciales con términos $\frac{1}{(s-p)^m}$.

## Ejemplos

> [!example] Polos reales
> $F(s)=\dfrac{1}{s(s+1)}$: $Q=s^2+s$, $Q'=2s+1$; raíces $0,-1$.
> Residuos: $\dfrac{1}{Q'(0)}=1$ y $\dfrac{1}{Q'(-1)}=-1$ ⟹ $f(t)=1-e^{-t}$.

> [!example] Par complejo
> $F(s)=\dfrac{\omega}{(s+a)^2+\omega^2}$: raíces $-a\pm j\omega$ ⟹ $f(t)=e^{-at}\sin\omega t$.

## Qué dicen los polos de la respuesta

$\operatorname{Re}(p_k)$ = **amortiguamiento** (¿se apaga?, ¿a qué velocidad?); $\operatorname{Im}(p_k)$ = **frecuencia de oscilación**. Detalle en [[Polos y ceros]].

## 🔗 Relacionado
[[Transformada de Laplace]] · [[Modelado de circuitos eléctricos (RC y RLC)]] · [[Preguntas TPLA U2]]
