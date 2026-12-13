---
tags: [pye-u3, bayes]
aliases: [Bayes, Teorema de las causas, Probabilidad a posteriori, Probabilidad a priori, Verosimilitud]
---
# 🔍 Teorema de Bayes

*(U3 p.17-18; Apunte 2020 §4.4; TP5 ej. 12, 13 y 14; parcial práctico 2do 2021, P1.)* También llamado **teorema de las causas**. Responde la pregunta **inversa** de la [[Probabilidad total]]: si **ya ocurrió** $A$, ¿cuál es la probabilidad de que lo haya producido la causa $E_i$?

## Fórmula (p.17)

$$P(E_i/A)=\frac{P(A/E_i)\cdot P(E_i)}{\sum_{j}P(A/E_j)\cdot P(E_j)}$$

El **denominador es exactamente $P(A)$** calculado con probabilidad total: por eso **los dos teoremas se aplican siempre juntos**. Se obtiene de igualar $P(A)\,P(E_i/A)=P(E_i)\,P(A/E_i)$ (ambas son $P(A\cap E_i)$) y reemplazar $P(A)$ ([[Probabilidad condicional e independencia]]).

| Término | Símbolo | Significado |
|---|---|---|
| **A priori** | $P(E_i)$ | probabilidad de la causa **antes** de observar el resultado |
| **Verosimilitud** | $P(A/E_i)$ | probabilidad de obtener $A$ **si la causa es $E_i$** |
| **A posteriori** | $P(E_i/A)$ | probabilidad de la causa **después** de observar $A$ |

> [!tip] Procedimiento en 4 pasos
> 1. Armar la tabla: causa · $P(E_i)$ · $P(A/E_i)$.
> 2. Calcular los productos $P(A/E_i)\,P(E_i)$.
> 3. **Sumarlos** → $P(A)$ (probabilidad total).
> 4. **Dividir** cada producto por $P(A)$. Verificación: **las posteriores suman 1**.

> [!example] Identificación del proveedor (p.17)
> Con los datos de [[Probabilidad total]] ($P(D)=0{,}095$) se extrae un cuero **defectuoso**:
> $P(P_2/D)=\tfrac{0{,}15\cdot0{,}30}{0{,}095}=\tfrac{0{,}045}{0{,}095}\approx\mathbf{0{,}474}$, aunque $P_2$ solo aporta el 30 % del suministro.
> $P(P_1/D)=\tfrac{0{,}040}{0{,}095}\approx0{,}421$; $P(P_3/D)=\tfrac{0{,}010}{0{,}095}\approx0{,}105$; suma $=1{,}000$ ✔️.
> **Decisión (p.18):** con igual costo de auditoría, se audita **primero** al de mayor posterior, $P_2$. Que el contrato de $P_1$ no pueda rescindirse **no cambia** a quién auditar primero (sigue siendo $P_2$), solo limita qué se puede hacer con el resultado respecto de $P_1$ (interpretación propia).

> [!example] Diagnóstico de falla por turno (p.17-18)
> Priors $40/35/25\,\%$ y fallas $2/3/6\,\%$ ($P(\text{falla})=0{,}0335$):
> $P(M/\text{falla})=\tfrac{0{,}008}{0{,}0335}\approx0{,}239$; $P(T/\text{falla})=\tfrac{0{,}0105}{0{,}0335}\approx0{,}313$; $P(N/\text{falla})=\tfrac{0{,}015}{0{,}0335}\approx\mathbf{0{,}448}$.
> La falla es más probable en el **turno noche** → concentrar ahí la inspección post-falla.

> [!example] Alertas del ERP (p.18)
> $CN$ 60 % ($0{,}03$), $CI$ 25 % ($0{,}08$), $VE$ 15 % ($0{,}10$): $P(\text{alerta})=0{,}018+0{,}020+0{,}015=0{,}053$.
> $P(VE/\text{alerta})=\tfrac{0{,}015}{0{,}053}\approx\mathbf{0{,}283}$: las ventas de exportación son el 15 % de las transacciones pero generan el 28,3 % de las alertas → **revisar ese flujo primero**.

## En los TP y parciales

- **TP5 ej. 12** (máquinas de ensamble, producto defectuoso): $P(B_3/A)=\tfrac{0{,}25\cdot0{,}02}{0{,}0245}=\tfrac{0{,}005}{0{,}0245}\approx0{,}204$.
- **TP5 ej. 13** (planos 1, 2, 3 con 30/20/50 % y defectos $0{,}01/0{,}03/0{,}02$): $P(D)=0{,}019$; $P(P_1/D)\approx0{,}158$, $P(P_2/D)\approx0{,}316$, $P(P_3/D)\approx\mathbf{0{,}526}$ → el **plano 3** es el más probable responsable. ⚠️ El docx cierra hablando del «plano 4»: es un error de tipeo (debe decir plano 3).
- **TP5 ej. 14** (explosión del tanque; causas: electricidad estática, falla eléctrica, llama abierta, sabotaje; priors $0{,}30/0{,}40/0{,}15/0{,}15$; condicionales $0{,}25/0{,}20/0{,}40/0{,}75$): $P(\text{explosión})=0{,}3275$ y posteriores $0{,}229$ (estática), $0{,}244$ (falla eléctrica), $0{,}183$ (llama), $\mathbf{0{,}343}$ (acción intencional) → la **causa más probable es el sabotaje**. ⚠️ El docx redondea la primera como $0{,}22$ (con más decimales: $0{,}229$) y el enunciado fue pensado con probabilidades **subjetivas** ([[Definiciones de probabilidad]]).
- **Parcial práctico 2do 2021, P3** (chips, defectuoso → ¿proveedor $A$?): con los datos del enunciado $P(A/\text{def})=\tfrac{0{,}072}{0{,}196}\approx0{,}367$. ⚠️ La clave del examen indica $0{,}2143$, que **no coincide** con esos datos ni figura entre las posteriores de los otros proveedores ($B$: $0{,}122$; $C$: $0{,}179$; $D$: $0{,}332$); probablemente es un parámetro de otra versión del quiz.

> [!warning] Errores típicos
> - **Confundir $P(A/E_i)$ con $P(E_i/A)$.** Una es la **verosimilitud** («si es del proveedor 2, ¿qué chance de defecto hay?»); la otra, la **posterior** («si es defectuoso, ¿qué chance de que sea del 2?»). Confundirlas lleva a decisiones erróneas.
> - **Olvidar dividir por $P(A)$:** los productos $P(A/E_i)P(E_i)$ **no** suman 1 hasta dividir.
> - **Causa con prior 0:** su posterior es 0 siempre (p.18, pregunta 2: un turno madrugada con 0 % del tiempo tendría $P(\text{madrugada}/\text{falla})=0$).

## 🔗 Relacionado
[[Probabilidad total]] · [[Probabilidad condicional e independencia]] · [[Problema integrador de probabilidad (curtiembre)]] · [[Preguntas PYE U3]]
