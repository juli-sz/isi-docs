---
tags: [pye-u3, condicional, independencia]
aliases: [Probabilidad condicional, P(A/B), Independencia estadística, Tabla de contingencia]
---
# 🔀 Probabilidad condicional e independencia

*(U3 p.10 y p.13 para la notación y la regla del producto; la fórmula explícita de $P(A/B)$ está en Apunte 2020 §4.3, ec. 4.10-4.11; TP5 ej. 2, 3e-f, 4c, 10.)* La presentación U3 **usa** $P(B_2/A_1)$ pero **no escribe** la definición como cociente: sale de despejar la regla del producto.

## Definición

$P(A/B)$ = probabilidad de $A$ **dado que** ya ocurrió $B$. Con $P(B)>0$:

$$P(A/B)=\frac{P(A\cap B)}{P(B)}\qquad P(A\cap B)=P(B)\,P(A/B)=P(A)\,P(B/A)$$

- **Interpretación:** al saber que $B$ ocurrió, el espacio muestral se **reduce a $B$**; de esos casos, interesan los que también están en $A$.
- En **tabla de contingencia**: $P(A/B)=\dfrac{\text{frecuencia de la celda }(A\cap B)}{\text{total de la fila o columna de }B}$.
- **Orden:** $P(A/B)\ne P(B/A)$ en general (confundirlas es el error central del [[Teorema de Bayes]]).

## Independencia

$A$ y $B$ son **independientes** si saber que ocurrió uno **no cambia** la probabilidad del otro:

$$P(B/A)=P(B)\quad\Longleftrightarrow\quad P(A\cap B)=P(A)\,P(B)$$

En caso contrario son **condicionales** (dependientes). Regla práctica: **con reposición → independientes; sin reposición → condicionales** ([[Tipos de eventos]], [[Regla de la multiplicación]]).

> [!example] Vuelo a tiempo (TP5 ej. 2)
> $P(D)=0{,}83$ (sale a tiempo), $P(A)=0{,}82$ (llega a tiempo), $P(D\cap A)=0{,}78$.
> - a) Llegue a tiempo **dado** que salió a tiempo: $P(A/D)=\tfrac{0{,}78}{0{,}83}\approx0{,}94$.
> - b) Salió a tiempo **dado** que llegó a tiempo: $P(D/A)=\tfrac{0{,}78}{0{,}82}\approx0{,}95$.
> - c) Llegue a tiempo dado que **no** salió a tiempo: $P(A/\bar D)=\tfrac{P(A)-P(A\cap D)}{1-P(D)}=\tfrac{0{,}82-0{,}78}{0{,}17}\approx0{,}235$ (el docx **no resuelve** este ítem; cálculo propio).
> Como $P(A/D)\approx0{,}94\ne P(A)=0{,}82$, **no** son independientes.

> [!example] Postulantes (TP5 ej. 4c)
> 120 postulantes: 45 con experiencia ($E$), 35 con capacitación ($C$), 18 con ambas.
> $P(C/E)=\tfrac{18/120}{45/120}=\tfrac{18}{45}=0{,}4$ (frente a $P(C)=\tfrac{35}{120}\approx0{,}29$: dependientes).

> [!example] Varillas de aluminio (TP5 ej. 3e-f)
> De 1000 varillas: $P(\text{diámetro bien}/\text{larga})=\tfrac{25}{40}=0{,}625$ (frente a $P(\text{diámetro bien})=\tfrac{928}{1000}=0{,}928$) y $P(\text{larga}/\text{muy delgada})=\tfrac{2}{50}=0{,}04$.
> ⚠️ En el docx el ítem f termina con «$2/1000\cdot50/1000=0{,}040$»: la cuenta correcta es el **cociente** $\tfrac{2/1000}{50/1000}=0{,}04$.

> [!example] Vertederos (TP5 ej. 10; cálculo propio con la tabla del ej. 9)
> Dado que el vertedero tiene **alta concentración de bario** (16 de 58): a) alta en mercurio $=\tfrac5{16}\approx0{,}313$; b) baja en arsénico **y** mercurio $=\tfrac8{16}=0{,}5$; c) alta en arsénico **o** mercurio $=\tfrac{4+5-1}{16}=0{,}5$.

> [!warning] ⚠️ Parcial 2do teórico 2021, P2
> Con $P(A_1\cap B_2)=\tfrac4{15}$ y $P(B_2/A_1)=\tfrac25$ se obtiene $P(A_1)=\tfrac{4/15}{2/5}=\tfrac23$, pero **$P(B_2)$ no queda determinado** solo con esos datos: la clave del examen no es legible en el material, así que no se usa como ejemplo resuelto.

## 🔗 Relacionado
[[Tipos de eventos]] · [[Regla de la multiplicación]] · [[Probabilidad total]] · [[Teorema de Bayes]] · [[Preguntas PYE U3]]
