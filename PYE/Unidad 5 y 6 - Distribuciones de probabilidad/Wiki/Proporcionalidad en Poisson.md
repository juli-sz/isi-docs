---
tags: [pye-u5-6, poisson, discretas, lambda]
aliases: [Proporcionalidad de lambda, Lambda proporcional, Reescalar lambda]
---
# 📏 Proporcionalidad en Poisson

*(U5-6 p.7 y p.10; Apunte 2020 p.106-107; TP7 ej.9, 10, 12; Guía TP 2025 TP5 caso II.4.)* $\lambda$ es **proporcional a la magnitud que se mide** (duración, superficie, cantidad de piezas). Basta conocer la tasa de un **período de referencia** y **reescalarla linealmente**.

## Regla

$$\lambda'=\lambda\cdot\frac{t}{T}$$

- $\lambda$: tasa para el período (o área) de referencia $T$.
- $t$: el nuevo período (o área) pedido.
- $\lambda'$: parámetro **nuevo**, con el que se aplica la fórmula de [[Distribución de Poisson]].

> [!important] Se reescala $\lambda$, **no** la probabilidad
> Primero se calcula $\lambda'$ y **después** se aplica $P(X=x)=e^{-\lambda'}\lambda'^x/x!$. Duplicar el intervalo **no** duplica la probabilidad.

## Ejemplos

| Dato | Pedido | $\lambda'$ |
|---|---|:--:|
| $\lambda=3$ fallas/hora (p.10) | turno de 8 h | $3\cdot8=\mathbf{24}$ |
| $\lambda=2$ fallas/turno de 8 h (p.10) | media jornada (4 h) | $2\cdot\frac48=\mathbf{1}$ |
| $\lambda=0{,}8$ defectos/metro (p.11) | 3 metros | $0{,}8\cdot3=\mathbf{2{,}4}$ |
| 3 cargamentos/hora (TP7 ej.9) | 2 horas | $\mathbf{6}$ |
| 0,2 imperfecciones/minuto (TP7 ej.10) | 3 · 5 · 15 min | $\mathbf{0{,}6}$ · $\mathbf{1}$ · $\mathbf{3}$ |
| 2 defectos/cm² (TP7 ej.12) | lente de 4 cm² | $\mathbf{8}$ |
| 0,8 eventos por cada 5 pieles (Guía 2025 TP5 II.4b) | 60 pieles por turno | $0{,}8\cdot\frac{60}{5}=\mathbf{9{,}6}$ |

> [!example] Ejemplo de la presentación (p.10): P(al menos 1 falla en media jornada)
> $\lambda=2$ por 8 h ⟹ $\lambda'=1$ falla/4 h ⟹ $P(X\ge1)=1-e^{-1}\approx0{,}6321$.

> [!example] Apunte 2020 (ej.5.11): pedidos de reparación, 5 por hora
> Para **1 hora** ($\lambda=5$): $P(X=3)=\dfrac{e^{-5}5^3}{3!}=0{,}1404$. Para **media hora** ($\lambda'=2{,}5$): $P(X=3)=\dfrac{e^{-2{,}5}2{,}5^3}{3!}=0{,}2138$. Mismo "3 pedidos" pero **distinto resultado** porque cambió $\lambda$.

> [!example] TP7 ej.10 (hojalata, 0,2 imperfecciones/min)
> - **a)** 1 imperfección en 3 min ($\lambda'=0{,}6$): $0{,}6\,e^{-0{,}6}\approx\mathbf{0{,}3293}$
> - **b)** al menos 2 en 5 min ($\lambda'=1$): $1-[P(0)+P(1)]=1-(0{,}3679+0{,}3679)=\mathbf{0{,}2642}$
> - **c)** a lo sumo 1 en 15 min ($\lambda'=3$): $P(0)+P(1)=0{,}0498+0{,}1494=\mathbf{0{,}1992}$

> [!example] TP7 ej.12 (lente, 2 defectos/cm²)
> Defectuoso si hay **3 o más** manchas; el lente de 4 cm² tiene $\lambda'=8$. "No defectuoso" = $P(X\le2)=e^{-8}(1+8+32)=41\,e^{-8}\approx\mathbf{0{,}0138}$. *(Cálculo propio: la resolución de TP7 de la carpeta no lo desarrolla.)*

## 🔗 Relacionado
[[Distribución de Poisson]] · [[Distribución binomial acumulada]] · [[Cómo elegir la distribución]]
