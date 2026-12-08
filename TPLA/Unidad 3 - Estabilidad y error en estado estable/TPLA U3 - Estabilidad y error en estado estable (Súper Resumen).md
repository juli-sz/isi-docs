---
tags: [tpla-u3, resumen]
aliases: [Súper Resumen U3 TPLA, Resumen U3 TPLA]
---
# TPLA · U3 — Estabilidad y error en estado estable (Súper Resumen)

> [!info] Datos de la unidad
> **Materia:** Tecnologías para la Automatización (TPLA) — 4° nivel, ISI, UTN FRRe.
> **Fuentes:** presentación [[T-Unidad 3  - Análisis de la estabilidad y del error en estado estable en los sistemas de control.pptx|T-Unidad 3]] (T3) · libro: Ogata, *Ingeniería de control moderna* (5ª ed.), cap. 2 §2-3 (acciones de control) y cap. 5 §5-1 a §5-3 y §5-6 a §5-8 (**O**). Detalle en [[Bibliografía TPLA]].
> **Cómo leerlo:** `f.N` = filmina N. Donde una filmina contradice al libro, gana el libro y queda marcado con `⚠️`.

## 🗺️ Mapa de la unidad

```mermaid
mindmap
  root((U3: Estabilidad<br/>y error estable))
    Respuesta
      Transitoria: Mp · tr · ts
      Estable: precisión
    Error estable
      ess = lim sE(s)
      Tipo 0 1 2 3
      Kp · Kv · Ka
      Perturbaciones
    Estabilidad
      Polos en semiplano izquierdo
      Routh: primera columna
      Casos especiales
    Controladores
      P · I · PI · PD · PID
```

> [!tip] El hilo conductor
> Un sistema de lazo cerrado debe ser **estable** (polos a la izquierda) y **preciso** (error estable pequeño). La estabilidad se decide con la **ecuación característica** (**Routh**); la precisión con el **tipo de sistema** (integradores). Los **controladores** (P, I, D) se agregan para **mejorar ambas cosas**, pero **cada mejora cuesta algo en otra**.

---

# 1. Respuesta transitoria y estable

Detalle: [[Respuesta transitoria y estable]].

- **Transitoria** → rapidez; **estable (permanente)** → precisión.
- **$M_p$** = pico sobre el valor final · **$t_r$** = subida (10-90 %) · **$t_s$** = establecimiento (banda 2 % o 5 %).
- ⚠️ Ogata: $t_r$ 0-100 % para subamortiguados de 2º orden.

# 2. Error en estado estable

Detalle: [[Error en estado estable]] · [[Tipo de sistema y constantes de error]] · [[Error por perturbaciones]].

$$e_{ss}=\lim_{s\to0}\frac{sR(s)}{1+G(s)}\quad(\text{realim. unitaria; si }H\ne1\text{: }G_{eq}=\tfrac{G}{1+G(H-1)})$$

- **Tipo** = número de **integradores** de $G(s)$ lazo abierto.
- $K_p=\lim G$ · $K_v=\lim sG$ · $K_a=\lim s^2G$.

| Tipo | Escalón | Rampa | Parábola |
|:--:|:--:|:--:|:--:|
| 0 | $\frac{A}{1+K_p}$ | ∞ | ∞ |
| 1 | 0 | $\frac{A}{K_v}$ | ∞ |
| 2 | 0 | 0 | $\frac{A}{K_a}$ |
| 3 | 0 | 0 | 0 |

- **Perturbaciones:** superposición $e_{ss}=e_{ss,R}+e_{ss,D}$; el integrador debe estar **antes** del punto de entrada de $D$ (en el controlador) para rechazarla.

# 3. Estabilidad

Detalle: [[Estabilidad de sistemas lineales]].

| Polos de lazo cerrado | Sistema |
|---|---|
| Todos con $\operatorname{Re}<0$ | **Estable** |
| Alguno con $\operatorname{Re}>0$ | **Inestable** |
| Sin $\operatorname{Re}>0$, alguno en $j\omega$ | **Críticamente estable** |

- **Los ceros no cuentan.** ⚠️ La f.41 ("el lazo cerrado siempre es estable") **no vale en general**.

# 4. Criterio de Routh

Detalle: [[Criterio de estabilidad de Routh]].

1. $a_0s^n+\dots+a_n=0$, **todos los coeficientes > 0** (necesario).
2. Armar el **arreglo**: $b_1=\dfrac{a_1a_2-a_0a_3}{a_1}$, $c_1=\dfrac{b_1a_3-a_1b_2}{b_1}$…
3. **Cambios de signo en la 1ª columna = raíces en el semiplano derecho.**
4. **Rango de $K$**: pedir 1ª columna > 0. Ej.: $s^3+3s^2+2s+K$ ⟹ $0<K<6$; $K=6$ ⟹ $\omega=\sqrt2$.
5. **Casos especiales:** cero aislado → $\varepsilon$; fila de ceros → **polinomio auxiliar** y su derivada.

# 5. Controladores

Detalle: [[Controladores automáticos]] · [[Acciones de control P, I y PID]].

$$G_c(s)=K_p\left(1+\frac{1}{T_is}+T_ds\right)$$

| Acción | A favor | En contra |
|---|---|---|
| **P** | simple, rápido | **offset** en tipo 0 |
| **I** | **error cero** al escalón | **menos estabilidad** (−90°) |
| **D** | **amortigua**, anticipa | **amplifica ruido** |
| **PI** | el **más usado** | más lento |
| **PID** | todo lo anterior | **3 parámetros** a sintonizar |

---

## ✅ Cierre: qué tenés que saber hacer

1. **Calcular $e_{ss}$** para escalón, rampa y parábola; **identificar el tipo** del sistema y reducir a realimentación unitaria si $H\ne1$.
2. Aplicar **Routh** a una ecuación característica, **hallar el rango de $K$** estable y la **frecuencia de oscilación** en el límite.
3. Resolver **casos especiales** (cero en la primera columna, fila nula).
4. Explicar el efecto de **P, I, D** sobre error, estabilidad y ruido, y **cuándo elegir PI o PID**.
5. Calcular el efecto de una **perturbación** y decidir **dónde ubicar el integrador**.

→ Checklist de preguntas: [[Preguntas TPLA U3]] · Todas las fórmulas: [[Formulario TPLA]] · Siguiente: [[Unidad 4 - Lugar de las raíces y respuesta en frecuencia/index|Unidad 4]].
