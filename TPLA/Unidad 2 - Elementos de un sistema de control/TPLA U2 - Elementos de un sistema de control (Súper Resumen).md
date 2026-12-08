---
tags: [tpla-u2, resumen]
aliases: [Súper Resumen U2 TPLA, Resumen U2 TPLA]
---
# TPLA · U2 — Elementos de un sistema de control (Súper Resumen)

> [!info] Datos de la unidad
> **Materia:** Tecnologías para la Automatización (TPLA) — 4° nivel, ISI, UTN FRRe.
> **Fuentes:** presentación [[T-Unidad 2 - Elementos de un sistema de control 2026.pptx|T-Unidad 2]] (T2) · [[P-Guía de Ejercicios Nº 1.pdf|Guía 1]] (§1.3 y §3) · libro: Ogata, *Ingeniería de control moderna* (5ª ed.), cap. 1 §1-3, cap. 2 §2-2 y cap. 3 §3-3 (**O**). Detalle en [[Bibliografía TPLA]].
> **Cómo leerlo:** `f.N` = filmina N. Donde una filmina contradice al libro, gana el libro y queda marcado con `⚠️`.

## 🗺️ Mapa de la unidad

```mermaid
mindmap
  root((U2: Elementos<br/>de un sistema de control))
    Hardware
      Sensores: potenciómetro · RTD · tacómetro
      Sensores de automatización: ultrasónico · fotoeléctrico · inductivo · capacitivo
      Actuadores: relé · contactor · SSR · PWM · 4-20 mA
    Modelos
      Función de transferencia
      Circuitos RC y RLC
      Lazo abierto vs cerrado
      Perturbaciones · sensibilidad
    Laplace
      Definición y propiedades
      Tabla y funciones básicas
      Heaviside · fracciones parciales
      Polos y ceros · plano s
    Discreto
      Muestreo · Nyquist
      Ecuación de diferencias
      Transformada Z
```

> [!tip] El hilo conductor
> Un lazo tiene **sensores** (miden) y **actuadores** (corrigen) → cada elemento se describe con una **ecuación diferencial** → **Laplace** la convierte en una **función de transferencia** → sus **polos** dicen **cómo responde** el sistema → el **lazo cerrado** reduce la sensibilidad a perturbaciones y cambios → si el controlador es **digital** se usa la **transformada Z**.

---

# 1. Elementos de medición y actuadores

Detalle: [[Sensores y elementos de medición]] · [[Actuadores]].

| Sensores | Idea |
|---|---|
| **Potenciómetro** | $V_s = K_p\theta$ (posición → tensión) |
| **Detector de temperatura** | $R(T)$: metales, **termistores NTC** (↓ con $T$) / **PTC** (↑ con $T$) |
| **Tacómetro** | $v=K_t\omega$ |
| **Ultrasónico** | distancia por **tiempo de eco**, sin contacto |
| **Fotoeléctrico** | difuso / **barrera** (contar objetos) |
| **Inductivo** | solo **metales** · **Capacitivo**: **cualquier material** |

| Actuadores | Idea |
|---|---|
| **Todo/nada** | relé, **contactor** (más potencia), **SSR** (sin partes móviles) |
| **Analógicos** | 0-5 V, 0-10 V, 0-20 mA, **4-20 mA** · **PWM** |
| **Digitales** | protocolos serie, red, buses |

# 2. Modelo matemático y función de transferencia

Detalle: [[Modelos matemáticos y función de transferencia]] · [[Modelado de circuitos eléctricos (RC y RLC)]].

$$G(s)=\frac{Y(s)}{U(s)}\ \ (\text{c.i. nulas}),\ \text{sistema LTI}$$

- **Contiene toda la dinámica**, vale para **cualquier entrada**, **no revela la naturaleza física** (isomorfismo).
- **RC:** $\dfrac{E_2}{E_1}=\dfrac{1}{RCs+1}$ · **RLC (salida $v_C$):** $\dfrac{1}{LCs^2+RCs+1}$.
- **Pasos:** ecuaciones físicas → Laplace → despejar $Y/U$ → factorizar.

# 3. Lazo abierto vs lazo cerrado

Detalle: [[Lazo abierto vs lazo cerrado]] · [[Perturbaciones y sensibilidad]].

$$\text{Abierto: } G_1G_2G_3 \qquad \text{Cerrado: } \frac{G}{1+GH}$$

| | Cerrado | Abierto |
|---|---|---|
| Perturbaciones | casi insensible | afectado |
| Costo de componentes | bajo | medio-alto (calibración) |
| Estabilidad | **problema** | fácil |
| Sensibilidad a cambios en $G$ | **÷ $(1+GH)$** | **1:1** |

Ventajas del lazo cerrado: menor sensibilidad a perturbaciones y a cambios de componentes · respuesta más exacta · más veloz. **Desventajas:** más caro y complejo · puede **inestabilizarse** · **pierde ganancia**.

# 4. Transformada de Laplace

Detalle: [[Transformada de Laplace]] · [[Antitransformada y fórmula de Heaviside]].

$$F(s)=\int_0^\infty f(t)e^{-st}dt$$

- **Ecuación diferencial → algebraica → antitransformar.**
- Propiedades: suma, constante, **retardo $e^{-sT}$**, **derivada $s^nF$**, **integral $F/s$**, **valor final** $\lim sF(s)$.
- **Heaviside** (raíces simples, $M<N$): $f(t)=\sum\dfrac{P(p_k)}{Q'(p_k)}e^{p_kt}$.

# 5. Polos y ceros

Detalle: [[Polos y ceros]].

- **Polos** (denominador) fijan la respuesta; **ceros** (numerador) no.
- $s=\sigma+j\omega$: **$\sigma$ = amortiguamiento**, **$\omega$ = frecuencia**.
- **Semiplano izquierdo → estable**; **derecho → inestable**; **eje $j\omega$ → marginal**.

# 6. Sistemas discretos

Detalle: [[Muestreo y conversión A-D]] · [[Ecuación de diferencias y sistemas discretos]] · [[Transformada Z]].

- **Digitalizar** = muestrear → cuantificar → codificar. **Nyquist:** $f_s\ge2f_{\max}$.
- **Ecuación de diferencias** (causal / estrictamente causal), **retardo unitario = $z^{-1}$**.
- $$F(z)=\sum_{k=0}^\infty f(kT)z^{-k},\quad z=e^{sT}$$
- Escalón $\dfrac{z}{z-1}$ · rampa $\dfrac{Tz}{(z-1)^2}$ · valor final $\lim_{z\to1}(1-z^{-1})F(z)$.
- **Antitransformar:** fracciones parciales · división directa · computacional.

---

## ✅ Cierre: qué tenés que saber hacer
1. Dado un circuito RC/RLC, **plantear Kirchhoff, pasar a Laplace y obtener $G(s)$**.
2. **Antitransformar** con Heaviside o fracciones parciales y leer la respuesta desde los **polos**.
3. Explicar **por qué el lazo cerrado** reduce el efecto de perturbaciones y de la variación de componentes (con **números**).
4. Elegir **sensor** y **actuador** para un caso dado (metal → inductivo; contar → barrera; potencia → contactor).
5. Dado un diagrama discreto, hallar **ecuación de diferencias**, **$H(z)$** y la **respuesta al impulso**.

→ Checklist de preguntas: [[Preguntas TPLA U2]] · Todas las fórmulas: [[Formulario TPLA]].
