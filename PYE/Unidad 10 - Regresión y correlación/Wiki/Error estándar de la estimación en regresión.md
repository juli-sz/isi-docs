---
tags: [pye-u10, regresion, error-estandar]
aliases: [Error estándar de la estimación, Error estándar de estimación, SE, Varianza residual, Desvío del estimador]
---
# 🎯 Error estándar de la estimación en regresión

*(U10 p.8-9, anexo p.29-30; Apunte 2020 p.60.)*

## Definición (p.8)

El **error estándar de estimación $S_E$** mide el **grado de dispersión de los valores de $y$ alrededor de la recta de regresión** (alejamiento por encima y por debajo). Da idea de la **calidad de la predicción**:

- Si todos los datos caen **sobre la recta** → $S_E=0$.
- **Cuanto mayor** el error → **menor calidad** de predicción.

## Fórmulas

La varianza poblacional $\sigma^2$ se estima con la suma de cuadrados del error (SCE) dividida por **$n-2$ grados de libertad** (se estiman **dos** parámetros, $\alpha$ y $\beta$):

$$S_E^2=\frac{\text{SCE}}{n-2}=\frac{S_{yy}-\dfrac{S_{xy}^2}{S_{xx}}}{n-2}\qquad\qquad S_E=\sqrt{S_E^2}$$

- Es la varianza **corregida, sin sesgo**; $\text{SCE}=\sum(Y_i-\hat Y_i)^2=\sum(Y_i-a-bX_i)^2$.
- La fórmula de cálculo $\text{SCE}=S_{yy}-\dfrac{S_{xy}^2}{S_{xx}}$ evita calcular cada residuo (demostración en el **Anexo**, p.29-30: se expande $\sum(y_i-\hat\beta x_i)^2$ y se reemplaza $\hat\beta=S_{xy}/S_{xx}$).
- Sirve de base al **error estándar del coeficiente** $S_E/\sqrt{S_{xx}}$ ([[Inferencia para la pendiente]]).

> [!example] Viscosidad vs concentración (p.9)
> $S_{yy}=74{,}8$; $S_{xy}^2/S_{xx}=\dfrac{13{,}5^2}{2{,}5}=72{,}9$; $n-2=3$.
> $S_E^2=\dfrac{74{,}8-72{,}9}{3}=0{,}63$; $S_E=\sqrt{0{,}63}=\mathbf{0{,}796}$ cP.
> La presentación lo califica como **"un valor bastante alto"** y pide **cuidado al usar la recta para predecir**. *(Excel lo informa como "Standard Error" $=0{,}7958$, p.19.)*

> [!warning] ⚠️ Dos versiones en el material
> - **U10 (inferencial):** $S_E^2=\text{SCE}/(n-2)$.
> - **Apunte 2020 (descriptivo):** "varianza del estimador de $Y$ en $X$" $S_{y,x}^2=\text{VNE}/n$ (divide por $n$), y $S_{y,x}$ es su raíz.
> Para tests e intervalos de la pendiente se usa **la de la U10 ($n-2$)**. Es el mismo contraste que entre $S_x^2$ ($n$) y $S_c^2$ ($n-1$): $n-2$ es la corrección cuando se estiman dos parámetros.

> [!tip] Cómo leerlo
> $S_y$ mide el alejamiento de los puntos respecto de **la media** $\bar y$; $S_E$ mide el alejamiento respecto de **la recta**. Si la recta sirve, **$S_E<S_y$**.

## 🔗 Relacionado
[[Sumas de cuadrados y variación explicada]] · [[Inferencia para la pendiente]] · [[Coeficiente de determinación]] · [[Regresión lineal simple]] · [[Varianza corregida]] (U8: por qué se divide por los grados de libertad)
