---
tags: [tpla-u1, bloques, perturbaciones]
aliases: [Superposición en diagramas de bloques]
---
# ➕ Sistemas con entradas múltiples

*(T1 f.108-112; principio de superposición: solo vale en sistemas **lineales**.)*

Casi todo sistema real tiene, además de la **referencia** $R(s)$, una o más **perturbaciones** $D(s)$ que afectan a la salida. Se usa **superposición**.

## Procedimiento de 5 pasos (f.109)

1. Considerar **una entrada por vez**, haciendo **nulas todas las demás** (en cualquier orden).
2. **Transformar** el diagrama resultante a uno con **una trayectoria directa y una de realimentación**.
3. **Calcular la salida** debida a esa entrada.
4. **Repetir** 1-3 para cada entrada.
5. **Salida final** = **suma algebraica** de las salidas individuales.

## Caso típico: perturbación entre dos bloques

Lazo con $G_1$ (controlador), perturbación $D$ que entra **después de $G_1$**, planta $G_2$ y realimentación $H$:

$$C(s) = \underbrace{\frac{G_1G_2}{1+G_1G_2H}}_{D=0}\,R(s) \;+\; \underbrace{\frac{G_2}{1+G_1G_2H}}_{R=0}\,D(s)$$

> [!tip] Condiciones para minimizar el efecto de la perturbación (Guía 2 §1.3)
> Si $\lvert G_1 G_2 H \rvert \gg 1$ entonces $\dfrac{C}{D} \approx \dfrac{1}{G_1 H}$ y $\dfrac{C}{R} \approx \dfrac{1}{H}$. Entonces:
> - hace falta **ganancia alta en $G_1$** (la parte del lazo **antes** de donde entra la perturbación) y $\lvert G_1G_2H\rvert \gg 1$;
> - el sistema **sigue a la referencia** con $C \approx R/H$, aunque la perturbación entre.
>
> Es la ventaja del **lazo cerrado** sobre el abierto (en abierto la perturbación pasa tal cual): [[Perturbaciones y sensibilidad]].

## Con una realimentación no unitaria

Cuando se anula una entrada, ese **punto suma se elimina** y hay que **reubicar** la realimentación en la rama correcta antes de reducir (ejemplo de la cátedra f.110-112).

## 🔗 Relacionado
[[Álgebra de diagramas de bloques]] · [[Error por perturbaciones]] · [[Lazo abierto vs lazo cerrado]]
