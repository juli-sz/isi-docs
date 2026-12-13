---
tags: [pye-u7, muestras, integrador]
aliases: [Integrador U7, Cueros del Norte]
---
# 🧩 Problema integrador U7 — curtiembre "Cueros del Norte"

*(U7 p.12-13; repetido en U8 p.28-29 como "Cueros del Litoral".)* Resolución propia con las fórmulas de la unidad (tabla normal con $z$ a 2 decimales).

**Datos.**

| Variable | Parámetros | Muestra |
|---|---|---|
| Espesor (mm) | $N=80,\ \mu=3{,}2,\ \sigma=0{,}6$ | $n=16$ **sin reposición** |
| Tiempo de ciclo (min), asimétrica | $\mu=45,\ \sigma=8$ | $n=36$ |
| Tiempo de respuesta ERP (s) | $\mu=1{,}4,\ \sigma=0{,}35$ | $n=25$ |

## Espesor

1. **Error estándar.** $\dfrac nN=\dfrac{16}{80}=0{,}20\ge0{,}05$ ⟹ el FCF **es significativo**.
   $\sigma_{\bar x}=\dfrac{0{,}6}{\sqrt{16}}\sqrt{\dfrac{80-16}{80-1}}=0{,}15\cdot0{,}900=\mathbf{0{,}135}$ mm (sin FCF: $0{,}150$, **10 % más**).
2. **$P(\bar x>3{,}4)$:** $z=\dfrac{3{,}4-3{,}2}{0{,}135}=1{,}48$ ⟹ $0{,}50-0{,}4306=\mathbf{0{,}0694}$ (≈ 6,9 %): sólo 1 de cada 14-15 turnos tendría un espesor medio tan alto si el proceso está centrado.

## Tiempo de ciclo

3. **¿Normal correcta?** Sí: aunque la variable original es asimétrica, $n=36\ge30$ ⟹ por el **TCL** $\bar x\sim N(45;\ 8^2/36)$, $\sigma_{\bar x}=\dfrac86=1{,}333$ min.
   $P(\bar x<43)$: $z=\dfrac{43-45}{1{,}333}=-1{,}50$ ⟹ $0{,}50-0{,}4332=\mathbf{0{,}0668}$.
4. **$\sigma_{\bar x}\le1$:** $\dfrac{8}{\sqrt n}\le1\Rightarrow n\ge\mathbf{64}$ ciclos.

## Tiempo de respuesta del ERP

5. $E(S_x)=\sigma=\mathbf{0{,}35}$ s; $DS(S_x)=\dfrac{0{,}35}{\sqrt{50}}=\mathbf{0{,}0495}$ s. Con $S_x=0{,}55$: $z=\dfrac{0{,}55-0{,}35}{0{,}0495}=\mathbf{4{,}04}$ ⟹ valor **extremadamente improbable** (≈ 0,003 % de cola): **señal clara de alerta**.

## Integración

6. Turno "estadísticamente normal" (independencia ⟹ se **multiplican** las probabilidades):

| Condición | $z$ | Probabilidad |
|---|---|---|
| $3{,}0\le\bar x_{esp}\le3{,}4$ | $\pm1{,}48$ | $2\cdot0{,}4306=0{,}8612$ |
| $43\le\bar x_{ciclo}\le47$ | $\pm1{,}50$ | $2\cdot0{,}4332=0{,}8664$ |
| $\bar x_{ERP}\le1{,}6$ ($\sigma_{\bar x}=0{,}35/5=0{,}07$) | $+2{,}86$ | $0{,}50+0{,}4979=0{,}9979$ |

$P(\text{turno normal})\approx0{,}8612\cdot0{,}8664\cdot0{,}9979\approx\mathbf{0{,}745}$.

> [!tip] Decisión de ingeniería
> $74{,}5\ \%\ge70\ \%$ ⟹ **no se cumple** la condición de revisar los procesos. La variable que aporta **más incertidumbre** es el **espesor** (0,861, la menor; el ciclo es casi igual, 0,866). Para subirla conviene **aumentar $n$** (más muestras por parte de calidad, $\sigma_{\bar x}$ cae) y **reducir $\sigma$** mejorando el proceso/la dispersión del espesor; recalibrar no ayuda si $\mu=3{,}2$ ya está centrada en el intervalo [3,0; 3,4].

> [!warning] ⚠️ Material
> En la presentación esta consigna se llama "consigna a)" (p.12 y p.28) por haberse copiado de otra versión; y U8 la repite completa en p.28-29 aunque el tema es U7. Las respuestas anteriores son **cálculo propio**, no figuran en el material.

## 🔗 Relacionado
[[Muestreo sin reposición y factor de corrección]] · [[Teorema central del límite]] · [[Cálculo de probabilidades con la media muestral]] · [[Distribución muestral de la varianza y del desvío]]
