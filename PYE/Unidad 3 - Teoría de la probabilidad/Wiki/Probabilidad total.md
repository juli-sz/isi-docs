---
tags: [pye-u3, probabilidad-total]
aliases: [Regla de la probabilidad total, Ley de probabilidad total, Sistema completo de causas]
---
# 🌳 Probabilidad total

*(U3 p.15-16; Apunte 2020 §4.4; TP5 ej. 11 y 14; parcial práctico 2do 2021, P1.)* Cuando un evento $A$ puede ocurrir **por distintas causas** $E_i$, su probabilidad es un **promedio ponderado** de las probabilidades condicionales.

## Condición y fórmula (p.15)

Las causas $E_1,E_2,\dots,E_n$ deben ser **mutuamente excluyentes** y formar un **sistema completo** (cubren todo $S$; Apunte 2020 agrega $P(E_i)>0$). Entonces:

$$P(A)=\sum_{i=1}^{n}P(A/E_i)\cdot P(E_i)$$

Se pondera la probabilidad de $A$ **dado cada estado** por la probabilidad de **que ese estado ocurra**. Es la regla de la adición aplicada a los eventos excluyentes $(E_i\cap A)$, cada uno calculado con la regla del producto.

```mermaid
flowchart LR
    S(("Almacén")) -->|"P1: 0,50"| P1["Proveedor 1"]
    S -->|"P2: 0,30"| P2["Proveedor 2"]
    S -->|"P3: 0,20"| P3["Proveedor 3"]
    P1 -->|"D: 0,08"| D1["0,50 x 0,08 = 0,040"]
    P2 -->|"D: 0,15"| D2["0,30 x 0,15 = 0,045"]
    P3 -->|"D: 0,05"| D3["0,20 x 0,05 = 0,010"]
```

> [!tip] Cómo se resuelve
> 1. Identificar las **causas** $E_i$ y comprobar que sus probabilidades **suman 1**.
> 2. Leer las condicionales $P(A/E_i)$ del enunciado.
> 3. Multiplicar $P(A/E_i)\cdot P(E_i)$ en cada rama y **sumar**.

> [!example] Calidad del cuero por proveedor (p.15)
> $P_1$: 50 % del suministro, $P(D/P_1)=0{,}08$; $P_2$: 30 %, $0{,}15$; $P_3$: 20 %, $0{,}05$.
> $P(D)=0{,}08\cdot0{,}50+0{,}15\cdot0{,}30+0{,}05\cdot0{,}20=0{,}040+0{,}045+0{,}010=\mathbf{0{,}095}$ → el 9,5 % de los cueros del almacén tiene defecto.
> **Decisión (p.16):** si se cancela $P_2$ y su 30 % se reparte por igual (15 % a cada uno): $P_1=65\,\%$ y $P_3=35\,\%$ ⟹ $P(D)=0{,}08\cdot0{,}65+0{,}05\cdot0{,}35=0{,}0695$ (6,95 %): **baja** de 9,5 % a 6,95 % (cálculo propio; falta evaluar costo y capacidad de los otros proveedores).

> [!example] Fallas según turno (p.15)
> Mañana (40 %, falla $0{,}02$), tarde (35 %, $0{,}03$), noche (25 %, $0{,}06$):
> $P(\text{falla})=0{,}008+0{,}0105+0{,}015=\mathbf{0{,}0335}$ → 3,35 % de falla diaria.

> [!example] Máquinas de ensamble (TP5 ej. 11)
> $B_1$, $B_2$, $B_3$ montan 30 %, 45 % y 25 %; defectos 2 %, 3 % y 2 %:
> $P(A)=0{,}3\cdot0{,}02+0{,}45\cdot0{,}03+0{,}25\cdot0{,}02=0{,}006+0{,}0135+0{,}005=\mathbf{0{,}0245}$.

> [!example] Chips de cuatro proveedores (parcial práctico 2do 2021, P1; cálculo con los datos del enunciado)
> $A$: 30 % ($24\,\%$ def.); $B$: 3000 chips = 20 % ($12\,\%$); $C$: 3750 chips = 25 % ($14\,\%$); $D$: el resto = 25 % ($26\,\%$).
> $P(\text{defectuoso})=0{,}072+0{,}024+0{,}035+0{,}065=0{,}196$.
> Pedido de la P1: $P(\text{no defectuoso o }C)=0{,}804+0{,}25-0{,}25\cdot0{,}86=\mathbf{0{,}839}$ ✔️ (la clave del examen). P2: $P(B\ \text{o}\ D)=0{,}20+0{,}25=0{,}45$ ✔️.

> [!example] Preguntas para razonar (p.16; respuestas propias)
> - **Condición:** causas **excluyentes** y **exhaustivas** (sistema completo), con $P(E_i)>0$.
> - **Si $P_2$ baja su defecto de 15 % a 5 %:** $P(D)=0{,}040+0{,}30\cdot0{,}05+0{,}010=0{,}065$.
> - **¿Por qué es un promedio ponderado?** Porque los pesos $P(E_i)$ suman 1 y $P(A)$ queda entre la menor y la mayor de las $P(A/E_i)$.

## 🔗 Relacionado
[[Probabilidad condicional e independencia]] · [[Regla de la multiplicación]] · [[Teorema de Bayes]] · [[Problema integrador de probabilidad (curtiembre)]] · [[Preguntas PYE U3]]
