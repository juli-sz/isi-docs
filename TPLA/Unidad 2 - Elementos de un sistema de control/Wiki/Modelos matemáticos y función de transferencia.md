---
tags: [tpla-u2, funcion-de-transferencia, modelado]
aliases: [Función de transferencia, FT, Modelo matemático]
---
# 🧩 Modelos matemáticos y función de transferencia

*(T2 f.34-41, 85-103; Guía 1 §1.1 y §1.3; Ogata §2-2, pp. 15-17.)*

## Modelo matemático

Ecuaciones que relacionan **entrada y salida**, escritas con las **leyes físicas** que gobiernan cada bloque (T2 f.34, 38-39). Sirven para **predecir la respuesta ante cualquier entrada**. En sistemas eléctricos los elementos **pasivos** básicos son **resistor, capacitor e inductor** (no requieren alimentación para operar; el circuito integrado o el amplificador son **activos**) (f.35).

## Función de transferencia (FT)

$$G(s) = \frac{Y(s)}{U(s)} = \frac{\mathcal{L}\{\text{salida}\}}{\mathcal{L}\{\text{entrada}\}}\Bigg|_{\text{condiciones iniciales nulas}}$$

- **Caracteriza la relación entrada-salida** de un sistema descripto por **ecuaciones diferenciales lineales e invariantes en el tiempo (LTI)** (f.85).
  - **Lineal:** cumple **superposición**. **Invariante:** sus **constantes no varían en el tiempo** (f.86-87).
- Es esencialmente una **razón de dos polinomios en $s$**; una ecuación diferencial de orden $N$ ⟹ polinomio de grado $N$ (f.89).
- **Contiene toda la dinámica** del sistema y es **válida para cualquier entrada**: dado $U(s)$ se obtiene $Y(s)=G(s)U(s)$ (f.98).
- Está formada por los **parámetros del sistema**; **no revela la naturaleza física** (un RLC y un resorte-masa-amortiguador pueden tener la misma FT) (f.95, 99).
- Se puede obtener **experimentalmente**: se aplican **entradas conocidas** y se estudia la respuesta (**caja negra**) (f.95).
- La respuesta al **impulso** es $g(t)=\mathcal{L}^{-1}\{G(s)\}$ (Ogata p. 15).

> [!warning] ⚠️ Filmina vs libro
> La f.39 dice que la FT se halla relacionando entrada y salida "en estado estable". La definición formal (Ogata §2-2, p. 15) es con **condiciones iniciales cero**, sin restringir al régimen estable: la FT describe también el **transitorio**.

## "Resolver" un sistema = hallar su FT (f.90)

El camino depende de cómo venga el problema: **sistema físico** o **modelo matemático parcialmente terminado**.

### Pasos para determinar la FT (Guía 1 §1.3)

1. **Plantear las ecuaciones** de cada elemento con las leyes físicas (Kirchhoff, Newton…) → **ecuación diferencial** del sistema.
2. Elegir **entrada** $u(t)$ y **salida** $y(t)$.
3. Aplicar **Laplace** con **condiciones iniciales nulas** ([[Transformada de Laplace]]): $d/dt \to s$, $\int dt \to 1/s$.
4. **Despejar** $Y(s)/U(s)$.
5. **Factorizar** numerador y denominador → [[Polos y ceros]].
6. Dibujar el **diagrama de bloques** asociado (una caja por ecuación).

Ejemplos resueltos: [[Modelado de circuitos eléctricos (RC y RLC)]].

## Combinaciones

- **Elementos en serie** (lazo abierto): la FT global es el **producto** (f.45).
- **Lazo cerrado negativo:** $\dfrac{G}{1+GH}$ → [[Lazo abierto vs lazo cerrado]].

## Analogía eléctrico-mecánica (isomorfismo)

| Mecánico (traslación) | Eléctrico (serie) |
|---|---|
| Fuerza $u(t)$ | Tensión $e(t)$ |
| Masa $m$ | Inductancia $L$ |
| Amortiguador $b$ | Resistencia $R$ |
| Resorte $k$ | $1/C$ |
| Posición $y$ | Carga $q$ (integral de la corriente) |

## 🔗 Relacionado
[[Polos y ceros]] · [[Antitransformada y fórmula de Heaviside]] · [[Álgebra de diagramas de bloques]] · [[Teoría general de sistemas y cibernética]]
