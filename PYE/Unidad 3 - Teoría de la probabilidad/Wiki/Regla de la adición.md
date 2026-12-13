---
tags: [pye-u3, adicion]
aliases: [Regla de la suma, Probabilidad de la unión, P(A o B)]
---
# ➕ Regla de la adición

*(U3 p.11-12; Apunte 2020 §4.3; TP5 ej. 1c-d, 3c-d, 4a-b; parcial 2do teórico 2021 P1 y P6.)* Calcula la probabilidad de que ocurra **$A$ o $B$ (o ambos)** en **una sola** realización del experimento.

## Fórmulas

$$P(A\ \text{o}\ B)=P(A)+P(B)-P(A\ \text{y}\ B)$$

La resta **evita contar dos veces** los resultados que están en ambos eventos. Si $A$ y $B$ son **mutuamente excluyentes**, $P(A\ \text{y}\ B)=0$ y queda:

$$P(A\ \text{o}\ B)=P(A)+P(B)\qquad(\text{solo si } A \text{ y } B \text{ son excluyentes})$$

**Tres eventos** (Apunte 2020, ec. 4.8):

$$P(A\cup B\cup C)=P(A)+P(B)+P(C)-P(A\cap B)-P(A\cap C)-P(B\cap C)+P(A\cap B\cap C)$$

> [!example] Control de calidad (p.11)
> Lote de 100 cueros: $P(S)=0{,}18$ (defecto superficial), $P(E)=0{,}12$ (espesor irregular), $P(S\ \text{y}\ E)=0{,}05$.
> $P(S\ \text{o}\ E)=0{,}18+0{,}12-0{,}05=\mathbf{0{,}25}$ → el 25 % de los cueros tiene alguna no conformidad.
> **Decisión (p.12):** el jefe de calidad rechaza el lote si la probabilidad de algún defecto supera el 20 %; como $0{,}25>0{,}20$ → **se rechaza/retiene el lote**. Para una decisión más robusta haría falta, por ejemplo, el **tamaño de muestra** y la **gravedad** de cada defecto.

> [!example] Errores en ERP (p.11-12)
> $P(A)=0{,}06$ (código), $P(B)=0{,}04$ (cantidad), $P(A\ \text{y}\ B)=0{,}01$ ⟹ $P(A\ \text{o}\ B)=0{,}06+0{,}04-0{,}01=\mathbf{0{,}09}$.

> [!example] Fallas eléctricas (p.11): caso de excluyentes
> $P(T)=0{,}04$, $P(V)=0{,}03$; la presentación las trata como excluyentes: $P(T\ \text{o}\ V)=0{,}04+0{,}03=0{,}07$.
> ⚠️ El texto dice a la vez «independientes» y «excluyentes» (ver [[Tipos de eventos]]): como **independientes** serían $0{,}07-0{,}0012=0{,}0688$.

> [!example] Urna (parcial 2do teórico 2021, P6)
> 12 bolillas verdes o rojas, mates o brillosas: $P(\text{Verde o mate})=\tfrac34$, $P(\text{Verde y mate})=\tfrac5{12}$, $P(\text{mate})=\tfrac12$.
> $\tfrac34=P(V)+\tfrac12-\tfrac5{12}$ ⟹ $P(V)=\tfrac{9-6+5}{12}=\tfrac8{12}$ ⟹ **8 verdes y 4 rojas** (la respuesta correcta es **4**).

## En los TP (TP5)

- **Ej. 1c:** mortadela o salame (excluyentes) $=\tfrac{63}{140}+\tfrac{37}{140}\approx0{,}71$.
- **Ej. 1d:** mortadela o pieza de hasta 1 kg $=\tfrac{50}{140}+\tfrac{63}{140}-\tfrac{35}{140}=\tfrac{78}{140}\approx0{,}56$ (compatibles). En el docx los dos primeros términos figuran intercambiados; el resultado es correcto.
- **Ej. 4a:** experiencia o capacitación $=\tfrac{45}{120}+\tfrac{35}{120}-\tfrac{18}{120}=\tfrac{62}{120}\approx0{,}517$.

> [!tip] Relación con el complemento
> «Al menos uno» suele calcularse mejor como $1-P(\text{ninguno})$ ([[Regla de la multiplicación]]).

> [!example] Preguntas para razonar (p.12; respuestas propias)
> - $P(A\ \text{o}\ B)=P(A)+P(B)$ ⟹ $P(A\ \text{y}\ B)=0$: $A$ y $B$ son **excluyentes**.
> - $P(A\ \text{o}\ B)$ **no** puede superar 1: es una probabilidad. Si $P(A)+P(B)>1$, los eventos **tienen que** ser compatibles ($P(A\ \text{y}\ B)\ge P(A)+P(B)-1$).
> - $P(S\ \text{o}\ E)=P(S)$ equivale a $P(E)=P(S\ \text{y}\ E)$, o sea $E\subseteq S$: **posible** solo si todo cuero con espesor irregular **también** tiene defecto superficial.

## 🔗 Relacionado
[[Tipos de eventos]] · [[Eventos y operaciones entre eventos]] · [[Regla de la multiplicación]] · [[Definiciones de probabilidad]] · [[Preguntas PYE U3]]
