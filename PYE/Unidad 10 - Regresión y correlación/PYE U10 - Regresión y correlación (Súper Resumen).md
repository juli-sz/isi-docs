---
tags: [pye-u10, resumen]
aliases: [Súper Resumen U10 PYE, Resumen U10 PYE]
---
# PYE · U10 — Regresión y correlación (Súper Resumen)

> [!info] Datos de la unidad
> **Materia:** Probabilidad y Estadística (PYE) — ISI, UTN FRRe. Docente: Dra. Ing. Mariel Cáceres.
> **Fuentes:** presentación [[U10 Regresion y Correlacion.pdf|U10 Regresión y Correlación]] (`p.N` = página) · guía de TP 4 ([[TP4-Ajustamiento y Correlación Lineal.docx]]) · apunte de cátedra 2020 (`Otros años/Prob_Estad-T-2020 APUNTE.pdf`, cap. 3) · pregunta-repaso (`T-PREGUNTERO`) y parciales 2020-2021. Detalle en [[Bibliografía PYE]].
> **Cómo leerlo:** donde el material se contradice queda marcado con `⚠️`. Notación: la presentación usa $a,\ b$; la cátedra $a_1,\ b_1$. **VT = SCT**, **VE = SCR**, **VNE = SCE**.

## 🗺️ Mapa de la unidad

```mermaid
mindmap
  root((U10: Regresión<br/>y correlación))
    Regresión lineal simple
      x independiente y dependiente
      Diagrama de dispersión
      Supuestos
    Ajuste
      Mínimos cuadrados
      Semipromedios
      Ecuaciones normales
    Variación
      SCT igual SCR más SCE
      Error estándar SE
    Correlación
      r de Pearson
      r cuadrado
      Calidad del ajuste
      No implica causa
    Inferencia
      Test t para beta
      IC de la pendiente
      Excel
```

> [!tip] El hilo conductor
> Dos variables $(x,y)$: **(1)** el **diagrama de dispersión** sugiere una recta; **(2)** **mínimos cuadrados** da **la** recta $\hat y=a+bx$ que minimiza $\sum e_i^2$; **(3)** la variación total se **parte** en **explicada + no explicada**: de ahí salen $S_E$, **$r$ y $r^2$**; **(4)** un **test $t$** dice si la pendiente es **distinta de cero** (si hay relación real). **Correlación ≠ causalidad** y la recta **solo vale dentro del rango de $x$**.

---

# 1. Regresión lineal simple (p.3-7, p.10)

Detalle: [[Regresión lineal simple]].

- $x$: **independiente / explicativa** (se fija, sin error) · $y$: **dependiente / respuesta** (aleatoria). Siempre **empezar por el diagrama de dispersión**.
- Modelo: $Y=\alpha+\beta x+\xi$ → estimado $\hat Y=a+bx$ ($\hat Y$ = **media dinámica**).
- **Supuestos:** errores **normales**, **homocedasticidad**, **independencia**, **linealidad** de las medias.
- Predecir **solo dentro del rango de $x$**.

# 2. Sumas de cuadrados (p.5-6)

Detalle: [[Sumas de cuadrados y variación explicada]].

| | Fórmula | Cátedra |
|---|---|---|
| $S_{xx}$ | $\sum x_i^2-\frac{(\sum x_i)^2}{n}$ | |
| $S_{xy}$ | $\sum x_iy_i-\frac{\sum x_i\sum y_i}{n}$ | $n\cdot$Cov |
| **SCT** $=S_{yy}$ | $\sum(y_i-\bar y)^2$ | **VT** |
| **SCR** | $\sum(\hat y_i-\bar y)^2=S_{xy}^2/S_{xx}$ | **VE** |
| **SCE** | $\sum(y_i-\hat y_i)^2=S_{yy}-S_{xy}^2/S_{xx}$ | **VNE** |

$$\boxed{\text{SCT}=\text{SCE}+\text{SCR}}$$

# 3. Mínimos cuadrados y ecuaciones normales (p.6-8, anexo p.28)

Detalle: [[Método de mínimos cuadrados]].

$$\min\sum e_i^2=\min\sum(Y_i-a-bX_i)^2\ \Rightarrow\ \begin{cases}\sum Y_i=na+b\sum X_i\\ \sum X_iY_i=a\sum X_i+b\sum X_i^2\end{cases}$$

$$b=\frac{S_{xy}}{S_{xx}}=\frac{n\sum xy-\sum x\sum y}{n\sum x^2-(\sum x)^2}\qquad a=\bar y-b\,\bar x$$

- **$a$** = valor medio de $Y$ para $X=0$ · **$b$** = variación media de $Y$ **por unidad** de $X$.
- La recta **pasa por $(\bar x,\bar y)$**; $\sum(Y_i-\hat Y_i)=0$.
- **Curtiembre:** $x$ = 0,5; 1; 1,5; 2; 2,5 y $y$ = 5; 8; 12; 13; 16 → $S_{xx}=2{,}5$, $S_{xy}=13{,}5$, $S_{yy}=74{,}8$ → $\hat y=2{,}7+5{,}4\,x$; con $x=2{,}25$, $\hat y=14{,}85$.

# 4. Error estándar de la estimación (p.8-9)

Detalle: [[Error estándar de la estimación en regresión]].

$$S_E^2=\frac{\text{SCE}}{n-2}=\frac{S_{yy}-S_{xy}^2/S_{xx}}{n-2}\qquad S_E=\sqrt{S_E^2}$$

- Dispersión de los $y$ **alrededor de la recta**; $n-2$ g.l. (dos parámetros estimados). Ejemplo: $S_E^2=0{,}63$, $S_E=0{,}796$.

# 5. Método de semipromedios (p.10-11)

Detalle: [[Método de semipromedios]].

- Ordenar por $x$ → **dos mitades** ($n$ impar: **descartar** el central o **compartirlo**) → promedio de cada mitad = 2 puntos → **recta por dos puntos**.
- Rápido pero **no minimiza los errores** y **no es única**; da valores **cercanos** a los de mínimos cuadrados.

# 6. Correlación lineal: $r$ (p.12-13)

Detalle: [[Coeficiente de correlación de Pearson]].

$$r=\frac{\text{Cov}(x,y)}{S_xS_y}=\frac{S_{xy}}{\sqrt{S_{xx}S_{yy}}}\qquad-1\le r\le1$$

- **Magnitud** = fortaleza; **signo** = dirección (igual al de $b$). $r=0$: sin correlación **lineal** (puede haber una no lineal).
- $b=r\,S_y/S_x$. Curtiembre: $r=0{,}987$.

# 7. Coeficiente de determinación (p.13-14)

Detalle: [[Coeficiente de determinación]].

$$r^2=\frac{\text{SCR}}{\text{SCT}}=\frac{VE}{VT}=\frac{S_{xy}^2}{S_{xx}S_{yy}}$$

| $\lvert r\rvert$ | $r^2$ (% explicado) | Calidad |
|:--:|:--:|:--:|
| 0,90–1,00 | 81–100 % | **Muy bueno** |
| 0,80–0,90 | 64–81 % | **Bueno** |
| 0,70–0,80 | 49–64 % | **Regular** |
| 0,60–0,70 | 36–49 % | **Malo** |
| $<0{,}60$ | $<36$ % | **Muy malo** |

- Curtiembre: $r^2=0{,}975$ → el modelo explica el **97,5 %**.
- ⚠️ El cuadro (guía/apunte) sale desalineado en el texto extraído; el de la presentación es una **imagen**. Es orientativo.

# 8. Las dos rectas (T-PREGUNTERO, Apunte 2020)

Detalle: [[Rectas de regresión de Y sobre X y de X sobre Y]].

- $\hat Y=a_1+b_1X$ y $\hat X=a_2+b_2Y$: **se cortan en $(\bar X,\bar Y)$**; $b_1\,b_2=r^2$; mismo signo; $r=\pm\sqrt{b_1b_2}$.
- Ej. 12: $VE=4320$, $VNE=1680$, $b_2=-0{,}80$ → $r^2=0{,}72$ → **$b_1=-0{,}90$**.

# 9. Correlación vs causalidad (p.14)

Detalle: [[Correlación no implica causalidad]].

- $r$ alto → las variables **se mueven juntas**, **no** que una cause la otra; puede haber una **variable oculta**; la causa se prueba con **diseños experimentales**.

# 10. Inferencia para la pendiente (p.15-16)

Detalle: [[Inferencia para la pendiente]].

$$H_0:\beta=0\ \ \text{vs}\ \ H_1:\beta\neq0\qquad t=\frac{b}{S_E}\sqrt{S_{xx}},\ \ \nu=n-2$$

- **Rechazar** si $\lvert t\rvert\ge t_c(\alpha/2,\ n-2)$ → hay relación lineal. **IC:** $\beta=b\pm t_c\,S_E/\sqrt{S_{xx}}$.
- Curtiembre: $t=10{,}73$ → rechaza. ⚠️ La presentación cita $t_c=2{,}78$ (p.15) y $t=2{,}16$ (p.16): para $\nu=3$ es **$3{,}182$** → IC correcto $[3{,}80;\ 7{,}00]$ (coincide con Excel).

# 11. Excel (p.17-19)

Detalle: [[Regresión y correlación en Excel]].

- **Línea de tendencia** (ecuación y $R^2$; $r=\sqrt{R^2}$ con el signo de $b$) · `PENDIENTE`, `INTERSECCION.EJE`, `COEF.DE.CORREL`, `PRONOSTICO` · **Análisis de datos → Regresión**: p-valor de "X Variable 1" = test de $\beta$.

# 12. Problemas integradores (p.20-25)

Detalle: [[Problemas integradores de regresión]].

| Problema | Recta | $r^2$ | $t$ ($t_c=2{,}306$) |
|---|---|:--:|:--:|
| **pH → resistencia** | $\hat y=-8{,}9461+10{,}7176\,x$ | $0{,}9922$ | $31{,}82$ |
| **Motores** (kg → kWh) | $\hat y=80{,}103+0{,}18321\,x$ | $0{,}9984$ | $70{,}49$ |
| **Trazabilidad** (RFID → tiempo) | $\hat y=120{,}5333+0{,}08267\,x$ | $0{,}9982$ | $66{,}72$ |

---

## ✅ Qué tenés que saber hacer

1. **Armar la tabla** ($x,\ y,\ x^2,\ xy,\ y^2$), calcular $S_{xx},\ S_{xy},\ S_{yy}$ y la **recta** $\hat y=a+bx$; **interpretar $a$ y $b$** y **predecir** en el rango.
2. Partir la variación: **VT = VE + VNE**; calcular $r$ y **$r^2$** y **calificar el ajuste**.
3. Calcular $S_E$ y hacer el **test $t$ de la pendiente** (y su IC), con **$\nu=n-2$**.
4. Responder las **preguntas conceptuales**: VE/VNE según $r$, dos rectas, pendiente nula, covarianza, ecuaciones normales.
5. Distinguir **correlación de causalidad** y saber qué dice **$r=0$**.

## ⚠️ Errores típicos de examen

- **Redondear $r$ antes de elevarlo** al cuadrado (cambia el porcentaje explicado).
- Usar $\nu=n-1$ en lugar de **$n-2$** en el test de la pendiente.
- **Predecir fuera del rango** de $x$.
- Confundir **$VE$ con $VNE$** (con pendiente nula: $VE=0$ y $VNE=VT$; con $VE=VT$ los puntos están sobre la recta).
- Olvidar el **signo de $r$** (el de la pendiente) al sacar la raíz de $R^2$.
- Invertir variables: la recta $X/Y$ **no** es el despeje de $Y/X$.
- Decir "$r$ alto ⟹ causa".

→ Checklist de preguntas: [[Preguntas PYE U10]] · Todas las fórmulas: [[Formulario PYE]] · Volver al índice: [[PYE/index|PYE]].
