---
tags: [pye-u3, integrador, ejercicio-tipo]
aliases: [Problema integrador U3, Caso integrador curtiembre, Auditoría de producción]
---
# 🧪 Problema integrador de probabilidad (curtiembre)

*(U3 p.20 «Caso integrador: Curtiembre Cueros del Norte, auditoría de producción»; resolución propia con las reglas de la unidad.)* Reúne **probabilidad total, Bayes, adición y multiplicación** en un solo caso: es el mejor **ensayo de examen** de la unidad.

## Enunciado (resumen)

- Dos proveedores: **Norte (PN)** 60 % del suministro y **Sur (PS)** 40 %.
- Defectuosos ($D$): 10 % de los de PN y 20 % de los de PS.
- Un cuero al azar pasa **tres controles**: espesor ($E$, $P(\text{no conforme})=0{,}05$) y color ($C$, $P=0{,}08$), ambos **independientes del proveedor**; y defecto superficial ($D$), que **depende** del proveedor.

## Resolución

**1) Probabilidad de defecto superficial → [[Probabilidad total]]**

$$P(D)=P(D/PN)P(PN)+P(D/PS)P(PS)=0{,}10\cdot0{,}60+0{,}20\cdot0{,}40=0{,}06+0{,}08=\mathbf{0{,}14}$$

**2) Si tiene defecto, ¿es de PS? → [[Teorema de Bayes]]**

$$P(PS/D)=\frac{0{,}20\cdot0{,}40}{0{,}14}=\frac{0{,}08}{0{,}14}=\frac47\approx\mathbf{0{,}571}$$

(y $P(PN/D)=\tfrac{0{,}06}{0{,}14}=\tfrac37\approx0{,}429$; suman 1 ✔️). Aunque PS aporta el 40 %, genera el 57 % de los defectos.

**3) Falla espesor O color → [[Regla de la adición]]**

$$P(E\ \text{o}\ C)=P(E)+P(C)-P(E\ \text{y}\ C)=0{,}05+0{,}08-0{,}05\cdot0{,}08=\mathbf{0{,}126}$$

**¿Son excluyentes? No:** un cuero puede fallar **ambos** controles (son **compatibles**). ⚠️ El enunciado no dice explícitamente que $E$ y $C$ sean independientes **entre sí**; la consigna de decisión sí lo supone («si son independientes»). Con ese supuesto $P(E\ \text{y}\ C)=0{,}004$; si se los (mal) tratara como excluyentes, se obtendría $0{,}13$.

**4) Dos cueros sin reposición de un lote de 10 con 2 defectuosos → [[Regla de la multiplicación]] condicional**

$$P(D_1\ \text{y}\ D_2)=P(D_1)\,P(D_2/D_1)=\frac{2}{10}\cdot\frac19=\frac1{45}\approx\mathbf{0{,}022}$$

**5) Dos cueros con reposición, uno de PN y otro de PS en cualquier orden → multiplicación independiente, sin orden fijo**

$$P=P(PN_1)P(PS_2)+P(PS_1)P(PN_2)=2\cdot0{,}60\cdot0{,}40=\mathbf{0{,}48}$$

## Toma de decisión (p.20)

- **(a) Auditar** al proveedor con mayor probabilidad a posteriori de ser fuente de defectos: **PS** ($0{,}571>0{,}429$).
- **(b) Controles adicionales en serie** (deben pasar ambos, independientes): $P(\text{pasar})=0{,}95\cdot0{,}92=\mathbf{0{,}874}$, o sea se **rechaza** el $12{,}6\,\%$ (coincide con el ítem 3). La opción (a) **ataca la causa**; la (b) **filtra** los defectos y cuesta el 12,6 % de rechazo (recomendación de apoyo, depende de costos).

> [!tip] Qué regla va en cada consigna
> «Probabilidad de defecto en general» → **total** · «dado que tiene defecto, ¿de quién?» → **Bayes** · «O» → **adición** · «Y» sin reposición → **producto condicional** · «Y» con reposición → **producto independiente**.

## 🔗 Relacionado
[[Probabilidad total]] · [[Teorema de Bayes]] · [[Regla de la adición]] · [[Regla de la multiplicación]] · [[Preguntas PYE U3]]
