---
tags: [tpla-u4, frecuencia, software, matlab, scilab]
aliases: [Bode MATLAB, Nyquist MATLAB, Tutorial Bode y Polar]
---
# 💻 Bode y Nyquist con MATLAB y SciLab

*(U4-Tutorial de Diagramas de Bode y Polar con MatLab y SciLab; Guía 4 §3.)* Para **verificar** márgenes y frecuencias de cruce y resolver §3 de la Guía 4: **MF, MG, $\omega_{cf}$, $\omega_{cg}$**, Bode y polar.

## Tabla de comandos

| Tarea | **MATLAB** | **SciLab** |
|---|---|---|
| Definir la FT | `G=tf([1 8.26],[1 0 0]);` (potencias **descendentes**) | `s=%s; G=syslin('c',(s+8.26)/s^2);` |
| **Bode** | `bode(G)` | `bode(G)` |
| **Márgenes en el gráfico** | `margin(G)` (marca MF, MG, $\omega_{cf}$, $\omega_{cg}$ en el Bode) | `show_margins(G)` |
| **Márgenes como números** | `[Mg,Mf,Wcf,Wcg]=margin(G)` | `[pm,fg]=p_margin(G)` y `[gm,ff]=g_margin(G)` |
| **Nyquist / polar** | `nyquist(G)` | `nyquist(G)` |

> [!warning] Unidades distintas entre programas
> - **MATLAB** `margin`: **`Mg` es absoluto** (veces), **no en dB**: $MG_{dB}=20\log_{10}(Mg)$. Frecuencias en **rad/s**.
> - **SciLab** `p_margin` entrega la **frecuencia de cruce de ganancia en Hz**: **multiplicar por $2\pi$** para comparar con MATLAB (la cátedra lo hace: $0{,}62\ \text{Hz}\cdot2\pi\approx3{,}86$ rad/s). `g_margin` entrega **MG en dB**.

## Ejemplo del tutorial (MATLAB)

```matlab
H = tf([1 0.1 7.5],[1 0.12 9 0 0]);
margin(H)                       % Bode con márgenes marcados
[Mg,Mf,Wcf,Wcg] = margin(H)
% Mg = 0.1365   Mf = 40.597°   Wcf = 2.822 rad/s   Wcg = 1.890 rad/s
```

Interpretación: $Mg=0{,}1365\Rightarrow$ **$-17{,}3$ dB** (menor que 1: margen **negativo**) con $Mf>0$: las dos lecturas **no coinciden** (ejemplo con **resonancia**: polos de lazo abierto en $\pm3j$). **Regla:** cuando MF y MG discrepan, **no concluir** solo por los márgenes: **mirar el diagrama de Nyquist** y aplicar el criterio con $P$.

> [!tip] Truco del tutorial
> En el Bode de `margin`, **clic derecho** permite **mover** el punto y ver cómo cambian MF y $\omega_{cg}$ (útil para **dado un MF, hallar $\omega_{cg}$**, como en la Guía 4 §2.2). Ejemplo: con $MF=25^\circ$ se lee la $\omega_{cg}$ correspondiente.

## Guía 4 §3 (resolución por software)

Para **cada ejercicio** (§3.1: ecuación característica $1+K\dfrac{N}{D}=0$, o sea $G=K\,N/D$ — la guía **no fija $K$**: usar $K=1$ y/o el $K$ que pida el enunciado, aclarándolo; §3.2: polos y ceros):

- **a)** hallar **MF, MG, $\omega_{cf}$ y $\omega_{cg}$** con `margin` (o `p_margin`/`g_margin`).
- **b)** graficar el **Bode**.
- **c)** graficar el **polar** (`nyquist`).

Para §3.2, armar primero la FT con `zp2tf` (ver [[LGR con MATLAB y SciLab]]). **Nombrar el software** usado.

## 🔗 Relacionado
[[Diagrama de Bode]] · [[Diagrama polar y de Nyquist]] · [[Márgenes de ganancia y de fase]] · [[LGR con MATLAB y SciLab]]
