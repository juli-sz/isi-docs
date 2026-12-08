---
tags: [tpla-u4, resumen]
aliases: [Súper Resumen U4 TPLA, Resumen U4 TPLA]
---
# TPLA · U4 — Lugar de las raíces y respuesta en frecuencia (Súper Resumen)

> [!info] Datos de la unidad
> **Materia:** Tecnologías para la Automatización (TPLA) — 4° nivel, ISI, UTN FRRe.
> **Fuentes:** presentación [[T-Unidad 4  - Análisis y diseño de sistemas de control por el método del lugar de las raíces.pptx|T-Unidad 4]] (T4) · [[P-Guía de Ejercicios Nº 3.pdf|Guía 3]] y [[P-Guía de Ejercicios Nº 4.pdf|Guía 4]] · ejemplos y tutoriales de la cátedra (U3/U4) · libro: Ogata, *Ingeniería de control moderna* (5ª ed.), cap. 6 (LGR) y cap. 7 (frecuencia) (**O**). Detalle en [[Bibliografía TPLA]].
> **Cómo leerlo:** `f.N` = filmina N. Donde una filmina contradice al libro, gana el libro y queda marcado con `⚠️`.

## 🗺️ Mapa de la unidad

```mermaid
mindmap
  root((U4: LGR y<br/>frecuencia))
    LGR
      1+GH=0
      Magnitud y ángulo
      Pasos de trazado
      K y ω críticos
    Respuesta en frecuencia
      G de jω
      Polos y ceros
      Bode: dB y log ω
      Polar y Nyquist
    Estabilidad en frecuencia
      Z = N + P
      Margen de ganancia
      Margen de fase
    Software
      rlocus · evans · kpure
      bode · margin · nyquist
```

> [!tip] El hilo conductor
> Dos formas de ver **la misma ecuación característica** $1+GH=0$: el **LGR** sigue los **polos de lazo cerrado** al variar $K$ (plano $s$); la **respuesta en frecuencia** evalúa $GH$ sobre el eje $j\omega$ y mide la **distancia al punto $-1$** (márgenes). Ambas dan el mismo $K_{crítico}$ (p. ej. $K=6$ para $\frac{K}{s(s+1)(s+2)}$, también con **Routh**).

---

# 1. Lugar de las raíces — concepto

Detalle: [[LGR - concepto y condiciones]].

$$1+G(s)H(s)=0\ \Rightarrow\ \lvert GH\rvert=1,\quad\angle GH=\pm180^\circ(2k+1)$$

- Trayectoria de los **polos de lazo cerrado** al variar $K:0\to\infty$.
- **Nace** en los polos de lazo abierto, **termina** en los ceros (o en el infinito). **Simétrico** respecto del eje real.
- **Pertenece al LGR** un punto que cumple el **ángulo**; la **magnitud** da su $K$.

# 2. LGR — pasos de trazado

Detalle: [[LGR - pasos de trazado]] · [[LGR - ejemplo resuelto de la cátedra]].

| # | Paso | Fórmula / regla |
|:--:|---|---|
| 1 | Polos, ceros, **ramas $=n$** | $n-m$ ceros en el $\infty$ |
| 2 | **Eje real** | LGR donde a la **derecha** hay nº **impar** de polos+ceros ⚠️ (f.33 dice izquierda) |
| 3 | **Asíntotas** | $\alpha=\dfrac{180^\circ(2k+1)}{n-m}$ · centroide $\dfrac{\sum p-\sum z}{n-m}$ |
| 4 | **Ruptura** | $\dfrac{dK}{ds}=0$; validar que esté en el LGR y $K>0$ |
| 5 | **Cruce $j\omega$** | $s=j\omega$ o **Routh** ⇒ $K_{crit},\ \omega_{crit}$ |
| 6 | **Ángulos** (complejos) | salida: $180^\circ-\sum\theta_p+\sum\theta_z$ |
| 7 | **Dibujar** | y marcar todo |

- Si $K_{crit}$ **no existe** o es **negativo**: no cruza el eje $j\omega$.
- Para $K>K_{crit}$ → **inestable**.

# 3. Respuesta en frecuencia

Detalle: [[Respuesta en frecuencia y función de transferencia senoidal]] · [[Respuesta en frecuencia desde polos y ceros]].

$$y_{ss}=X\,\lvert G(j\omega)\rvert\sin(\omega t+\angle G(j\omega))\qquad(s\to j\omega)$$

- **Misma frecuencia**; cambian **amplitud** y **fase**.
- **Por polos y ceros:** $\lvert G\rvert=K\dfrac{\prod\ell_z}{\prod\ell_p}$, $\angle G=\sum\theta_z-\sum\theta_p$.

# 4. Diagrama de Bode

Detalle: [[Diagrama de Bode]].

- **Magnitud (dB) y fase** vs. $\log\omega$. $\ dB=20\log\lvert G\rvert$. **Productos → sumas.**
- **Elementos:** $K$ (plana) · $1/s$: $-20$ dB/dec, $-90^\circ$ · $s$: $+20$ dB/dec, $+90^\circ$ · **polo real**: quiebre en $1/T$, $-20$ dB/dec, $-45^\circ$ en el quiebre, error $3$ dB · **cero real**: espejo.
- **Octava** ($\times2$), **década** ($\times10$): $20$ dB/dec $=6$ dB/oct.

# 5. Diagrama polar y Nyquist

Detalle: [[Diagrama polar y de Nyquist]].

- $G(j\omega)$ en el **plano complejo**, $\omega:0\to\infty$.
- **4 puntos:** inicio, fin, cruce con eje real, cruce con eje imaginario.
- Plano **$GH$** (crítico $-1$) ≡ plano **$1+GH$** (crítico $0$).

# 6. Criterio de Nyquist

Detalle: [[Criterio de estabilidad de Nyquist]].

$$Z=N+P\qquad\text{estable}\iff Z=0\iff N=-P$$

- $P$: polos de lazo **abierto** a la derecha; $N$: vueltas **horarias** alrededor de $-1$.
- **$P=0$:** estable ⇔ **no encierra** $-1$.
- ⚠️ La f.128 ("lazo abierto estable ⇒ lazo cerrado estable") **es falsa en general**.
- Con **$H\ne1$**: se aplica a $GH$.

# 7. Márgenes de estabilidad

Detalle: [[Márgenes de ganancia y de fase]] · [[Ejemplo resuelto de márgenes (cátedra)]].

$$MG=\frac{1}{\lvert GH(j\omega_{cf})\rvert},\quad MG_{dB}=-20\log\lvert GH(j\omega_{cf})\rvert\qquad MF=180^\circ+\angle GH(j\omega_{cg})$$

- **$\omega_{cg}$:** $\lvert GH\rvert=1$ · **$\omega_{cf}$:** $\angle GH=-180^\circ$.
- **Estable:** MG y MF **positivos**. Diseño: **MF $30^\circ$–$60^\circ$, MG $>6$ dB**.
- **Ejemplo cátedra** $\frac{K(s+2{,}7)}{s^2}$, MF $28^\circ$: $\omega_{cg}=2{,}7\tan28^\circ=1{,}44$, $K=0{,}67$, $\omega_{cf}=0$, $MG=\infty$.

# 8. Software

Detalle: [[LGR con MATLAB y SciLab]] · [[Bode y Nyquist con MATLAB y SciLab]].

| | MATLAB | SciLab |
|---|---|---|
| FT | `tf`, `zp2tf` | `syslin`, `poly` |
| LGR | `rlocus` | `evans`, `kpure` |
| Frecuencia | `bode`, `nyquist`, `margin` | `bode`, `nyquist`, `p_margin`, `g_margin`, `show_margins` |

⚠️ `margin` (MATLAB) da MG **absoluto**; `p_margin` (SciLab) da **Hz**.

---

## ✅ Cierre: qué tenés que saber hacer

1. **Trazar el LGR** completo (eje real, asíntotas, centroide, rupturas, $K_{crit}$, ángulos) de una FT dada y **concluir** sobre la estabilidad.
2. **Hallar $K$** de un punto del LGR con la condición de magnitud.
3. **Dibujar un Bode** por asíntotas desde polos y ceros reales, y **leer** MG, MF y frecuencias de cruce.
4. **Aplicar Nyquist** ($Z=N+P$) y distinguir **polos de lazo abierto** de **cerrado**.
5. Dado un **MF**, hallar **$\omega_{cg}$, $K$, $\omega_{cf}$ y MG** (método de la cátedra).
6. **Verificar** todo con **MATLAB/SciLab** y saber qué unidades devuelve cada comando.

→ Checklist de preguntas: [[Preguntas TPLA U4]] · Todas las fórmulas: [[Formulario TPLA]].
