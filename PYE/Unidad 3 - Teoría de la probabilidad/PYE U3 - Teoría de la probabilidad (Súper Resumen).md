---
tags: [pye-u3, resumen]
aliases: [Súper Resumen U3 PYE, Resumen U3 PYE]
---
# PYE · U3 — Teoría de la probabilidad (Súper Resumen)

> [!info] Datos de la unidad
> **Materia:** Probabilidad y Estadística (PYE) — ISI, UTN FRRe. Docente: Dra. Ing. Mariel Cáceres.
> **Fuentes:** presentación [[U3 Probabilidades.pdf|U3]] (**fuente principal**; problemas ambientados en la curtiembre «Cueros del Norte»); complementos: [[TP5-Teoria de la Probabilidad.docx|TP5 (resolución)]] y su enunciado en la [[GUIA TP P&E 2020.pdf|Guía de TP 2020]], [[Otros años/Prob_Estad-T-2020 APUNTE.pdf|Apunte 2020]] (§4.2-4.5), [[2do Examen parcial teórico 2021_ Revisión del intento.pdf|2do parcial teórico 2021]]. Detalle en [[Bibliografía PYE]].
> **Cómo leerlo:** `p.N` = página del **PDF** de la presentación (en U3 el número impreso al pie es N−1). Donde el material de cátedra se contradice o tiene un error, queda marcado con `⚠️`.

## 🗺️ Mapa de la unidad

```mermaid
mindmap
  root((U3: Teoría de la<br/>probabilidad))
    Base
      Experimento aleatorio
      Espacio muestral
      Eventos
    Definiciones
      Clásica h sobre n
      Frecuencial
      Axiomática
    Tipos de eventos
      Opuestos
      Excluyentes y compatibles
      Independientes y condicionales
    Reglas
      Adición
      Multiplicación
      Probabilidad total
      Bayes
```

> [!tip] El hilo conductor
> La probabilidad **cuantifica la incertidumbre**. Se parte de un **experimento aleatorio** y su **espacio muestral**, se define la probabilidad (**clásica**, **frecuencial** o **axiomática**) y se **clasifican** los eventos (excluyentes/compatibles, independientes/condicionales). Esa clasificación decide la regla: **«O» → adición**, **«Y» → multiplicación**, **«por varias causas» → total**, **«dado el resultado, ¿cuál fue la causa?» → Bayes**.

---

# 1. Experimento aleatorio, espacio muestral y eventos

Detalle: [[Experimento aleatorio y espacio muestral]] · [[Eventos y operaciones entre eventos]].

- **Experimento aleatorio:** resultado **impredecible** de antemano; **repetible**; se conocen **todos** los resultados posibles (p.4).
- **Espacio muestral $S$:** conjunto de resultados posibles; **finito**, **infinito numerable** o **infinito no numerable** (p.4-5).
- **Evento:** subconjunto de $S$. **Imposible** ($P=0$), **seguro** ($P=1$), **elemental** (un solo resultado) (p.5).

# 2. Definiciones de probabilidad

Detalle: [[Definiciones de probabilidad]].

| Definición | Fórmula | Condición |
|---|---|---|
| **Clásica** (Pascal, 1654, p.6) | $P(A)=\dfrac hn$ | resultados **equiprobables** |
| **Frecuencial** (p.7) | $P(A)=\lim\limits_{n_i\to\infty}\dfrac{f_i}{n_i}$ | muchas repeticiones / registros |
| **Axiomática** (Kolmogorov, p.7) | $P(A)\ge0$ · $P(S)=1$ · $P(A\cup B)=P(A)+P(B)$ si son excluyentes | — |

$0\le P(A)\le1$ · $P(A)+P(\bar A)=1$.

# 3. Tipos de eventos

Detalle: [[Tipos de eventos]].

| Tipo | Idea | Consecuencia |
|---|---|---|
| **Opuestos** | $A$ y $\bar A$ | $P(\bar A)=1-P(A)$; **siempre excluyentes** |
| **Mutuamente excluyentes** | **no** pueden ocurrir juntos | $P(A\cap B)=0$ |
| **Compatibles** | **pueden** ocurrir juntos | $P(A\cap B)\ne0$ |
| **Independientes** | uno **no cambia** la probabilidad del otro | **con reposición** |
| **Condicionales** | uno **sí cambia** la del otro | **sin reposición**, notación $A/B$ |

> [!warning] Opuestos ⟹ excluyentes, **pero no al revés** (p.9). Y **independiente ≠ excluyente**.

# 4. Regla de la adición («A **o** B»)

Detalle: [[Regla de la adición]].

$$P(A\ \text{o}\ B)=P(A)+P(B)-P(A\ \text{y}\ B)\qquad\text{(excluyentes: sin el último término)}$$

Ej. (p.11): $0{,}18+0{,}12-0{,}05=0{,}25$.

# 5. Regla de la multiplicación («A **y** B») y probabilidad condicional

Detalle: [[Regla de la multiplicación]] · [[Probabilidad condicional e independencia]].

| | **Orden fijo** | **Sin orden fijo** |
|---|---|---|
| **Independientes** | $P(A_1)\,P(B_2)$ | $P(A_1)P(B_2)+P(B_1)P(A_2)$ |
| **Condicionales** | $P(A_1)\,P(B_2/A_1)$ | $P(A_1)P(B_2/A_1)+P(B_1)P(A_2/B_1)$ |

- **Condicional** (Apunte 2020, ec. 4.11): $P(A/B)=\dfrac{P(A\cap B)}{P(B)}$. **Independencia:** $P(A\cap B)=P(A)P(B)$.
- **«Al menos uno»** = $1-P(\text{ninguno})$ (p.14).

Ej. (p.13): 14 aprobados y 6 defectuosos, sin reposición: $\tfrac{14}{20}\cdot\tfrac6{19}\approx0{,}221$ (orden fijo); $\approx0{,}442$ (sin orden).

# 6. Probabilidad total

Detalle: [[Probabilidad total]].

$$P(A)=\sum_i P(A/E_i)\,P(E_i)\qquad(E_i\ \text{excluyentes y sistema completo})$$

Ej. (p.15): proveedores 50/30/20 % con defectos 8/15/5 % ⟹ $P(D)=0{,}095$.

# 7. Teorema de Bayes (teorema de las causas)

Detalle: [[Teorema de Bayes]].

$$P(E_i/A)=\frac{P(A/E_i)\,P(E_i)}{\sum_jP(A/E_j)\,P(E_j)}=\frac{P(A/E_i)\,P(E_i)}{P(A)}$$

- **A priori** $P(E_i)$ · **verosimilitud** $P(A/E_i)$ · **a posteriori** $P(E_i/A)$. Las posteriores **suman 1**.
- Ej. (p.17): $P(P_2/D)=\tfrac{0{,}045}{0{,}095}\approx0{,}474$.

# 8. ¿Qué regla uso? (resumen integrador, p.19)

| Concepto | Fórmula clave | Cuándo usarlo |
|---|---|---|
| Complemento | $P(\bar A)=1-P(A)$ | prob. de que algo **no** ocurra |
| Adición | $P(A)+P(B)-P(A\ \text{y}\ B)$ | $A$ **o** $B$ en una realización |
| Multiplicación (indep.) | $P(A)\,P(B)$ | $A$ **y** $B$, realizaciones **independientes** |
| Multiplicación (cond.) | $P(A)\,P(B/A)$ | $A$ **y** $B$ cuando **dependen** entre sí |
| Prob. total | $\sum P(A/E_i)P(E_i)$ | $P(A)$ cuando depende de **varias causas** |
| Bayes | $P(A/E_i)P(E_i)/P(A)$ | **causa más probable** dado que ocurrió $A$ |

```mermaid
flowchart TD
    Q["Leer el enunciado"] --> A{"¿Piden la causa<br/>dado el resultado?"}
    A -- "sí" --> B["Bayes<br/>con prob. total en el denominador"]
    A -- "no" --> C{"¿El evento depende de<br/>varias causas o grupos?"}
    C -- "sí" --> D["Probabilidad total"]
    C -- "no" --> E{"¿Palabra clave?"}
    E -- "o" --> F["Adición"]
    E -- "y" --> G["Multiplicación<br/>con o sin reposición"]
    E -- "no ocurre / al menos uno" --> H["Complemento"]
```

Problema que junta todo: [[Problema integrador de probabilidad (curtiembre)]].

---

# ✅ Qué tenés que saber

1. **Definir** experimento aleatorio, espacio muestral y evento, y dar ejemplos de cada tipo de $S$.
2. **Elegir** entre definición **clásica** (equiprobabilidad), **frecuencial** (registros) y **axiomática**, y enunciar los **3 axiomas**.
3. **Clasificar** eventos: opuestos, excluyentes, compatibles, independientes, condicionales.
4. **Aplicar** adición y multiplicación (con y sin orden fijo, con y sin reposición) y usar el **complemento** para «al menos uno».
5. **Calcular** una probabilidad **total** y una probabilidad **a posteriori** (Bayes) con la tabla de 4 pasos.
6. **Interpretar** el resultado y **decidir** (rechazar un lote, auditar un proveedor, reforzar un control).

## ⚠️ Errores típicos de examen

- **Sumar sin restar** la intersección cuando los eventos son **compatibles**.
- **Decir «independientes» y usar «excluyentes»** (ejemplo de fallas eléctricas de p.11-12).
- **No sumar los dos órdenes** cuando el enunciado dice «una de cada tipo» sin orden (TP5 ej. 1f y 1h del docx).
- **Olvidar la reposición:** cambiar el denominador ($\tfrac{14}{20}\cdot\tfrac{6}{19}$ y no $\tfrac{6}{20}$).
- **Confundir $P(A/E_i)$ con $P(E_i/A)$** y **olvidar dividir por $P(A)$** en Bayes.
- **Errores de cuenta en los docx de resolución:** TP5 ej. 5d ($0{,}0736$, no $0{,}0722$), ej. 8 ($0{,}005$, no $0{,}05$), ej. 9c (son **12/58**, no 3/58).

→ Checklist de preguntas: [[Preguntas PYE U3]] · Todas las fórmulas: [[Formulario PYE]] · Siguiente: [[Unidad 4 - Variable aleatoria/index|Unidad 4]].
