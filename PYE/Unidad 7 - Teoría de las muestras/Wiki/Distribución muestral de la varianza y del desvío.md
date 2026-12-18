---
tags: [pye-u7, muestras, desvio-muestral]
aliases: [Distribución muestral del desvío estándar, Distribución muestral de la varianza, Error estándar del desvío]
---
# 📐 Distribución muestral de la varianza y del desvío

*(U7 p.7-8 y p.11; Apunte 2020 cap. 6.1, ec. 6.6.)* Igual que $\bar x$, el **desvío muestral $S_x$ es una variable aleatoria**: cada muestra da un valor distinto. Los parámetros siguientes valen para **poblaciones infinitas o muestreo con reposición**.

## 🧠 La idea, paso a paso

1. **Hay un $\sigma$ verdadero** (parámetro: fijo, la población lo tiene, aunque no lo conozcas). Es el valor que querés conocer.
2. **Tomás una muestra de $n$ datos y calculás $S_x$** (con divisor $n$, convención de la cátedra → [[Varianza corregida]]). Es un **estadístico**: un número que sale de *esa* muestra. Se calcula en **tres pasos**:
   1. **Media de esa muestra:** $\bar x=\dfrac{\sum x_i}{n}$ (sumás los $n$ datos y dividís por $n$).
   2. **Varianza muestral:** $S_x^2=\dfrac{\sum (x_i-\bar x)^2}{n}$ (a cada dato le restás la media, elevás al cuadrado, sumás todo y dividís por $n$).
   3. **Desvío muestral:** $S_x=\sqrt{S_x^2}$ (la raíz vuelve a las unidades originales, por ejemplo segundos).

   > [!example] Una sola muestra, a mano *(datos inventados para ilustrar)*
   > $n=5$ tiempos de arranque (s): $2{,}5;\ 3{,}1;\ 4{,}4;\ 2{,}9;\ 3{,}6$.
   > 1. $\bar x=\dfrac{16{,}5}{5}=3{,}3$
   > 2. Desvíos $(x_i-\bar x)$: $-0{,}8;\ -0{,}2;\ +1{,}1;\ -0{,}4;\ +0{,}3$ → al cuadrado: $0{,}64;\ 0{,}04;\ 1{,}21;\ 0{,}16;\ 0{,}09$ → suma $=2{,}14$ → $S_x^2=\dfrac{2{,}14}{5}=0{,}428$
   > 3. $S_x=\sqrt{0{,}428}=\mathbf{0{,}654}$ s
   >
   > Ese **0,654 es el $S_x$ de esta muestra**. Otra muestra de 5 arranques daría otro valor. *(Con divisor $n-1$ sería la varianza corregida $S_c^2=2{,}14/4=0{,}535$ y $S_c=0{,}731$; se usa en U8.)*
3. **Tomás otra muestra → otro $S_x$.** Ninguna da exactamente $\sigma$; todas "rondan" $\sigma$. Por eso $S_x$ es una **variable aleatoria**: su valor depende de qué muestra te tocó.
4. **Si repitieras el muestreo muchísimas veces** e hicieras el histograma de todos los $S_x$, tendrías la **distribución muestral del desvío**: una campana (si $n$ es grande) **centrada cerca de $\sigma$** y con un **ancho** que mide cuánto se equivoca una muestra típica por puro azar. Ese ancho es $DS(S_x)=\sigma/\sqrt{2n}$.

> [!example] Ver la idea con números *(simulación propia, no está en el material)*
> Población con $\sigma=3{,}2$ s y muestras de $n=16$ arranques. Diez muestras distintas dieron: $S_x=2{,}65;\ 3{,}12;\ 1{,}86;\ 1{,}98;\ 4{,}27;\ 3{,}16;\ 2{,}46;\ 3{,}62;\ 2{,}62;\ 3{,}80$.
> Cada valor es el **desvío de una muestra de 16 datos** (no un dato individual). Ninguno es 3,2, **pero oscilan alrededor de 3,2** (promedio de estos diez: 2,95; dispersión entre ellos: 0,79). Con solo diez muestras el resultado se aleja un poco de la teoría: para infinitas muestras la fórmula da $E(S_x)=3{,}2$ y $DS(S_x)=0{,}565$. En una simulación con 200 000 muestras salió $0{,}561$.

> [!note] Notación: $\sigma$ vs $\sigma_x$
> Son **el mismo número**: el desvío estándar **poblacional** de la variable $X$. El subíndice solo dice de qué variable es; con una sola variable se escribe $\sigma$ a secas. No confundir con $\sigma_{\bar x}=\sigma/\sqrt n$ (error estándar de la **media**) ni con $DS(S_x)=\sigma/\sqrt{2n}$ (error estándar del **desvío**): en ambas, el $\sigma$ de adentro es el de la población.

> [!question] ¿De dónde sale el $\sigma$ de $DS(S_x)=\sigma/\sqrt{2n}$?
> - **En U7 es un dato del enunciado** (en la práctica, de un historial o especificación del proceso: "se sabe que $\sigma=3{,}2$ s"). La unidad responde: *dado $\sigma$, ¿qué $S_x$ es normal que salga y cuál es raro?*
> - **En U8 no se conoce**: se lo **reemplaza por el $S_x$ de la muestra**, $DS(S_x)\approx S_x/\sqrt{2n}$, y se arma el intervalo $S_x\pm z\,\dfrac{S_x}{\sqrt{2n}}$ para el $\sigma$ verdadero → [[Intervalo de confianza para el desvío (muestra grande)]]. Es el mismo reemplazo que se hace con la media ($S_x/\sqrt n$ cuando no se conoce $\sigma$).

### Cómo se lee cada fórmula

| Símbolo | Qué significa en criollo |
|---|---|
| $E(S_x)=\sigma$ | **El centro**: si promediaras los $S_x$ de infinitas muestras, caerías en $\sigma$. No se equivoca "para un lado". |
| $DS(S_x)=\dfrac{\sigma}{\sqrt{2n}}$ | **El error estándar del desvío**: cuánto se aleja *típicamente* un $S_x$ de $\sigma$ por azar de muestreo. |
| $S_x\sim N$ si $n\to\infty$ | Con $n$ grande podés calcular probabilidades con la **tabla normal** (igual que con $\bar x$). |

- **No es un error ni un cambio del proceso** que $S_x$ no dé justo $\sigma$: con $n=16$ y $\sigma=3{,}2$, lo normal es ver $S_x$ entre ≈ 2,1 y 4,3 ($\sigma\pm2\,DS$) **sin que haya cambiado nada**. Recién un valor muy afuera de eso (como $z=2{,}83$ en el ERP) es señal de que algo cambió.
- **Más datos, menos azar:** $DS(S_x)$ baja con $\sqrt{2n}$. Para **reducir a la mitad** el error hay que **cuadruplicar** $n$ (no duplicarlo: de 25 a 50 solo baja un 29 %).
- **$\sqrt{2n}$ y no $\sqrt n$:** la cátedra **no demuestra** la fórmula, la da hecha. *(Complemento propio: sale de que, en una población normal, $V(S^2)\approx 2\sigma^4/n$, y al pasar de $S^2$ a $S$ se divide por $4\sigma^2$ ⟹ $V(S)\approx\sigma^2/2n$.)*

### ¿Para qué sirve? (por qué está en esta unidad)

1. **Calcular probabilidades sobre $S_x$** y detectar cambios de variabilidad (ejemplos de abajo).
2. **Es la base del IC del desvío** en U8: ahí no conocés $\sigma$ y *usás el $S_x$ de tu muestra como mejor estimación*, con la misma idea de "cuánto puede equivocarse por azar" → [[Intervalo de confianza para el desvío (muestra grande)]].
3. **Explica por qué estimar $\sigma$ con pocos datos es riesgoso**: $S_x$ varía mucho entre muestras chicas (en U8 se usa $\chi^2$ para esos casos).

### Mini-ejercicio resuelto

> [!example] ¿Qué probabilidad hay de que $S_x$ caiga entre 0,25 y 0,35 s?
> ERP: $\sigma=0{,}30$ s, $n=25$ ⟹ $DS(S_x)=0{,}30/\sqrt{50}=0{,}0424$.
> $z_1=\dfrac{0{,}25-0{,}30}{0{,}0424}=-1{,}18$ · $z_2=\dfrac{0{,}35-0{,}30}{0{,}0424}=+1{,}18$
> $P=2\cdot P(0\le Z\le1{,}18)=2\cdot0{,}3810=\mathbf{0{,}762}$ (Tabla Nº 1, áreas de 0 a $z$).
> Lectura: ~76 % de las muestras de 25 mediciones dan un $S_x$ dentro de ±0,05 s del verdadero desvío.

### Errores típicos

- Confundir **$\sigma$** (parámetro, fijo) con **$S_x$** (estadístico, cambia con la muestra).
- Usar $\sigma/\sqrt n$ (error de la **media**) en lugar de $\sigma/\sqrt{2n}$ (error del **desvío**).
- Aplicar estas fórmulas con $n$ chica: son para $n$ grande (ver el aviso de abajo).

## Fórmulas

$$E(S_x)=\sigma_x\qquad V(S_x)=\frac{\sigma_x^2}{2n}\qquad DS(S_x)=\frac{\sigma_x}{\sqrt{2n}}\qquad S_x\sim N\!\left(\sigma_x;\ \frac{\sigma_x^2}{2n}\right)\ \text{si } n\to\infty$$

- $DS(S_x)=\sigma/\sqrt{2n}$ es el **error estándar del desvío**: usa $\sqrt{2n}$, mientras que el de la media usa $\sqrt n$.
- Mayor $n$ ⟹ estimación de $\sigma$ más precisa (la dispersión de $S_x$ cae con $\sqrt{2n}$).
- Se usa para armar el **IC del desvío con muestra grande** → [[Intervalo de confianza para el desvío (muestra grande)]].

> [!warning] ⚠️ Matiz sobre "insesgado"
> La presentación dice que $S_x$ es insesgado para $\sigma$ ($E(S_x)=\sigma$). Pero en U8 (p.4) se aclara que $S_x^2$ es **sesgado** para $\sigma^2$ ($E(S_x^2)=\sigma^2\tfrac{n-1}{n}$). Estas fórmulas son **aproximaciones para $n$ grande**; en muestras pequeñas la variable adecuada es $\chi^2$ (→ [[Intervalo de confianza para la varianza (chi cuadrado)]]).
>
> *(Comprobación propia por simulación, población normal.)* Con $\sigma=3{,}2$: para $n=16$ el promedio de los $S_x$ da $\approx3{,}05$ (un poco **menos** que 3,2); para $n=100$, $\approx3{,}18$. O sea, $E(S_x)=\sigma$ se cumple **mejor cuanto mayor es $n$**. Y la varianza: $E(S_x^2)\approx\frac{n-1}{n}\sigma^2$ (con $n=16$: $0{,}936\,\sigma^2$), mientras que la **corregida** $S_c^2$ da $\approx\sigma^2$ → por eso U8 usa [[Varianza corregida]].

## Ejemplos (p.7-8)

> [!example] Tiempo de arranque de bombas
> $\sigma=3{,}2$ s, $n=16$: $E(S_x)=3{,}2$ s; $DS(S_x)=\dfrac{3{,}2}{\sqrt{32}}=\dfrac{3{,}2}{5{,}657}\approx0{,}565$ s.
> Un $S_x=4{,}5$ s está a $\dfrac{4{,}5-3{,}2}{0{,}565}=2{,}30$ desvíos por encima de lo esperado ⟹ posible mayor variabilidad (desgaste, inestabilidad eléctrica).

> [!example] Tiempos de respuesta del ERP
> $\sigma=0{,}30$ s, $n=25$: $DS(S_x)=\dfrac{0{,}30}{\sqrt{50}}=\dfrac{0{,}30}{7{,}071}\approx0{,}0424$ s.
> Para $S_x=0{,}42$ s: $z=\dfrac{0{,}42-0{,}30}{0{,}0424}\approx2{,}83$ ⟹ $P(S_x\ge0{,}42)=0{,}50-0{,}4977=\mathbf{0{,}0023}$ (0,23 %) ⟹ **señal de aumento de la variabilidad**.

Preguntas de p.8: si $n$ pasa de 25 a 50, $DS(S_x)=0{,}30/\sqrt{100}=0{,}030$ s (baja por el factor $1/\sqrt2\approx0{,}71$): el costo de duplicar el monitoreo rinde menos de lo que se espera.

## Resumen comparativo (p.11)

| Variable | Media | Varianza | Desvío estándar |
|---|---|---|---|
| $\bar x$ | $E(\bar x)=\mu$ | $V(\bar x)=\sigma^2/n$ | $DS(\bar x)=\sigma/\sqrt n$ |
| $S_x$ | $E(S_x)=\sigma$ | $V(S_x)=\sigma^2/2n$ | $DS(S_x)=\sigma/\sqrt{2n}$ |

## 🔗 Relacionado
[[Distribución muestral de la media]] · [[Teorema central del límite]] · [[Varianza corregida]] · [[Intervalo de confianza para el desvío (muestra grande)]]
