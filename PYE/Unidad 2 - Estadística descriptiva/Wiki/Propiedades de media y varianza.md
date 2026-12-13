---
tags: [pye-u2, propiedades, cambio-de-variable]
aliases: [Cambio de variable, Transformación de variables, Propiedades de la media, Propiedades de la varianza]
---
# 🔁 Propiedades de media y varianza (cambio de variable)

*(U2 p.14 y p.20; Anexo p.32-33; TP3 (otros años) ej. 1; Guía TP ISI 2025 TP2 prob. 1; pregunterio "Medidas de tendencia central" #6, #7, #12, #13, #14, #15 ("LEER BIEN PROPIEDADES DE MEDIA Y VARIANZA").)*

Si se transforma cada dato con una **función lineal**, la media y la varianza se transforman de forma **predecible**, sin recalcular desde los datos.

| Cambio | Media | Varianza | Desvío | CV |
|---|---|---|---|---|
| **Traslación** $d=x\pm A$ | $\bar d=\bar x\pm A$ | $S_d^2=S_x^2$ | $S_d=S_x$ | **cambia** (ver abajo) |
| **Escala** $d=c\cdot x$ | $\bar d=c\,\bar x$ | $S_d^2=c^2\,S_x^2$ | $S_d=\lvert c\rvert\,S_x$ | **no cambia** |
| **Mixto** $d=\dfrac{x-A}{c}$ | $\bar d=\dfrac{\bar x-A}{c}$ | $S_d^2=\dfrac{S_x^2}{c^2}$ | $S_d=\dfrac{S_x}{\lvert c\rvert}$ | — |

**Regla mnemotécnica:** la **varianza no ve las traslaciones** (sumar una constante no cambia la dispersión) y **se multiplica por $c^2$** con las escalas.

Para el cálculo "a mano" se usa $d=\dfrac{x-A}{c}$ con $A$ una marca de clase central: se trabaja con números chicos y se **vuelve a $x$**: $\bar x=A+c\,\bar d$ ; $S_x^2=c^2S_d^2$.

## Demostración breve (Anexo)

$$\overline{(x+A)}=\frac{\sum(x_i+A)}{n}=\bar x+A\qquad S_d^2=\frac{\sum[(x_i+A)-(\bar x+A)]^2}{n}=S_x^2$$

$$\overline{cx}=c\bar x\qquad S^2_{cx}=\frac{\sum(cx_i-c\bar x)^2}{n}=c^2S_x^2$$

## Efecto sobre el CV

- **Escala** ($d=cx$): $CV_d=\dfrac{cS_x}{c\bar x}=CV_x$ → **igual**.
- **Traslación** ($d=x+A$): el numerador no cambia, el denominador sí → **cambia** (con $A>0$ y $\bar x>0$, **disminuye**).

## Resolución del pregunterio

| # | Enunciado | Respuesta |
|:--:|---|---|
| 6 | $u=x-A$: ¿media de $u$ vs media de $x$? | $\bar u=\bar x-A$ ⟹ **menor** (c), si $A>0$ |
| 7 | Media 28, todos **+10 %** | $28\cdot1{,}10=$ **30,8** (c) |
| 12 | $d_i=x_i-A$: ¿qué cambia? | Cambia **solo la media** (c) |
| 13 | $d_i=x_i-\bar x$: ¿$S_d^2$? | $S_x^2$ (a) |
| 14 | Se suma una constante: ¿nuevo CV? | **menor** (constante positiva) |
| 15 | Ayuda de fotocopias \$300, $S_1=50$; **disminución de \$30** | $S_2=S_1$ (c) |

> [!example] TP3 ej. 1 (rechazos con reducción del 10 %)
> Datos originales: $\bar x=89{,}39$, $S=18{,}35$, $S^2=336{,}60$. Con $d=0{,}9\,x$: $\bar d=80{,}45$ ; $S_d=16{,}51$ ; $S_d^2=0{,}81\cdot336{,}60=272{,}64$ ; el CV **sigue en 20,5 %**.

> [!example] Guía TP ISI 2025, TP2 prob. 1 c) (solicitudes: 40, 32, 37, 30, 24, 40, 38, 35, 40, 28, 32, 37)
> $\bar x=34{,}42$ solicitudes/s, $S=5{,}01$. Si **todas las solicitudes se reducen un 50 %** ($d=0{,}5\,x$, $c=0{,}5$): media **17,21** (a la mitad), desvío **2,50** (a la mitad), **varianza a la cuarta parte** ($c^2=0{,}25$: de 25,08 a 6,27) y **CV igual (14,6 %)**. (Resolución propia con los datos de la guía; no trae respuestas.)

## 🔗 Relacionado
[[Medidas de dispersión]] · [[Coeficiente de variación]] · [[Variable estandarizada]] · [[Media, mediana y moda]] · [[Preguntas PYE U2]]
