---
tags: [pye-u4, varianza]
aliases: [Varianza, V(x), Desvío estándar de una variable aleatoria, DS(x), Fórmula de trabajo de la varianza]
---
# 📏 Varianza de una variable aleatoria

*(U4 p.15-17; Apunte 2020 §5.1, ec. 5.8-5.9; TP6 ej. 1-4.)* Mide la **dispersión** de los valores posibles **alrededor de la esperanza** $E(x)$.

## Definición (p.15)

Es el **equivalente teórico o poblacional** de la varianza muestral $S_x^2$ de la Unidad 2. Así como $E(x)=\mu_x$ es la media poblacional, **$V(x)=\sigma_x^2$** es la varianza poblacional. El **desvío estándar** es

$$DS(x)=\sigma_x=\sqrt{V(x)}$$

Los símbolos $V(x)$ y $DS(x)$ se usan **solo** para indicar que estas medidas se calculan sobre una **variable aleatoria**.

## Fórmulas

| Caso | Fórmula |
|---|---|
| **Discreto — definición** | $V(x)=\sum\,[x_i-E(x)]^2\,p_i$ |
| **Discreto — de trabajo** (equivalente, más cómoda) | $V(x)=\sum x_i^2\,p_i-[E(x)]^2$ |
| **Continuo — definición** | $V(x)=\int_{-\infty}^{\infty}[x-E(x)]^2\,f(x)\,dx$ |

En todos los casos, $DS(x)=\sqrt{V(x)}$. La fórmula de trabajo es «**$E(x^2)-[E(x)]^2$**»: se completa con la cuarta columna $x_i^2p_i$ de la tabla de la [[Esperanza matemática]].

> [!tip] Por qué $V(x)\ge0$ (pregunta 10, p.17; respuesta propia)
> En la fórmula de definición cada sumando es $[x_i-E(x)]^2\cdot p_i$: un **cuadrado** por una **probabilidad** ($\ge0$). Una suma de términos no negativos **no puede ser negativa**. Si da negativa, hay un error de cuenta (típico: no elevar $E(x)$ al cuadrado).

## Ejemplos de la presentación (p.15-16)

> [!example] IQ — defectos por cuero (resolución completa, p.15)
> Con $\sum x_i^2p_i=2{,}00$ y $E(x)=1{,}00$: $V(x)=2{,}00-1{,}00^2=\mathbf{1{,}00}$ y $DS(x)=1{,}00$ defecto.
> **Coeficiente de variación** $=\tfrac{DS}{E(x)}=\tfrac{1{,}00}{1{,}00}=100\,\%$: el proceso es **muy variable**.
> ⚠️ La presentación rotula la unidad de $V(x)$ como «fallas²»; en este caso la variable es **defectos por cuero**, o sea **defectos²**.

> [!example] EM — fallas eléctricas por turno (p.15)
> $\sum x_i^2p_i=2{,}80$, $E(x)=1{,}20$ ⟹ $V(x)=2{,}80-1{,}44=\mathbf{1{,}36}$ fallas²; $DS=\sqrt{1{,}36}\approx1{,}166$ fallas.
> Las fallas varían en $\pm1{,}17$ alrededor de 1,20: habrá turnos con 0 fallas y otros con hasta 3-4 dentro del rango normal.

> [!example] ISI — errores en el ERP (p.16)
> $\sum x_i^2p_i=1{,}35$, $E(x)=0{,}75$ ⟹ $V(x)=1{,}35-0{,}5625=\mathbf{0{,}7875}$ errores²; $DS\approx0{,}887$ errores. Algunos turnos pueden tener 2 o 3 errores: conviene **monitorear** los de alta variabilidad.

> [!example] «Ejemplo del apunte original» (p.16)
> $P(0)=0{,}500$, $P(1)=0{,}167$, $P(2)=0{,}333$: $E(x)=0{,}167+0{,}666=0{,}833$; $\sum x_i^2p_i=0{,}167+1{,}332=1{,}499$; $V(x)=1{,}499-0{,}833^2=\mathbf{0{,}805}$; $DS\approx0{,}897$.
> ⚠️ La presentación escribe «$DS(x)=0{,}805\approx0{,}897$»: falta la **raíz** ($DS=\sqrt{0{,}805}\approx0{,}897$). (Con las fracciones exactas $\tfrac12,\tfrac16,\tfrac13$: $E=\tfrac56$ y $V=\tfrac{29}{36}\approx0{,}806$.)

> [!example] Caso continuo: cromo en el efluente (cálculo propio con la $f(x)$ de [[Distribución de probabilidad continua]])
> $E(x)=\tfrac{22}7$; $E(x^2)=\int_0^3x^2\tfrac{2}{21}x\,dx+\int_3^5x^2\tfrac6{21}\,dx=\tfrac{2}{21}\cdot\tfrac{81}{4}+\tfrac{6}{21}\cdot\tfrac{98}{3}=\tfrac{473}{42}$.
> $V(x)=\tfrac{473}{42}-\left(\tfrac{22}7\right)^2=\tfrac{407}{294}\approx1{,}384$ y $DS\approx1{,}177$ mg/L.

> [!example] Preguntas para razonar (p.17; respuestas propias)
> - **Pregunta 9:** si $p(3)$ baja de 0,10 a 0,05 y la diferencia pasa a $x=0$ (nuevas $p=0{,}45;\,0{,}30;\,0{,}20;\,0{,}05$): $E=0{,}30+0{,}40+0{,}15=0{,}85$ (**baja** de 1,00) y $V=(0{,}30+0{,}80+0{,}45)-0{,}85^2=1{,}55-0{,}7225=0{,}8275$ (**baja** de 1,00).
> - **Pregunta 8:** $E$ y $DS$ dan información **distinta**: $E$ dice **dónde se centra** el proceso y $DS$ **cuánto se dispersa**; un ingeniero de calidad necesita **ambos** (dos procesos con el mismo $E$ pueden tener dispersiones muy distintas).

## En el TP6

- **Ej. 1:** $V=\tfrac{24}8-\left(\tfrac{12}8\right)^2=3-2{,}25=\mathbf{0{,}75}$.
- **Ej. 2** (dado): $V=\tfrac{91}6-3{,}5^2\approx\mathbf{2{,}92}$; $DS\approx1{,}71$.
- **Ej. 3:** $E(X^2)=47$ ⟹ $V=47-6{,}78^2=47-45{,}9684\approx\mathbf{1{,}03}$.
- **Ej. 4:** $E(X^2)=\tfrac{1450}3$ y $E=\tfrac{55}3$ ⟹ $V=\tfrac{1325}{9}\approx\mathbf{147{,}22}$. ⚠️ El docx informa $147{,}34$: sale de **redondear $E$ a $18{,}33$** antes de elevarlo al cuadrado; con $E=\tfrac{55}3$ exacto el valor es $147{,}22$.

## 🔗 Relacionado
[[Esperanza matemática]] · [[Propiedades de la esperanza y la varianza]] · [[Distribución de probabilidad discreta]] · [[Preguntas PYE U4]]
