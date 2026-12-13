---
tags: [pye-u3, multiplicacion]
aliases: [Regla del producto, Probabilidad conjunta, Con orden fijo, Sin orden fijo]
---
# ✖️ Regla de la multiplicación

*(U3 p.13-14; Apunte 2020 §4.3, ec. 4.10-4.13; TP5 ej. 1e-h, 5, 6, 7, 8.)* Calcula la probabilidad de que ocurran **dos o más eventos de manera conjunta** (dos experimentos o dos extracciones). La fórmula **depende** de si los sucesos son **independientes** o **condicionales** ([[Tipos de eventos]]) y de si el **orden** importa.

## Los cuatro casos (p.13)

El **subíndice** indica el **orden de ocurrencia** ($A_1$ = $A$ en la 1ª realización, $B_2$ = $B$ en la 2ª).

| Caso | Fórmula |
|---|---|
| **Independientes, orden fijo** | $P(A_1\ \text{y}\ B_2)=P(A_1)\cdot P(B_2)$ |
| **Independientes, sin orden fijo** | $P(A\ \text{y}\ B)=P(A_1)\,P(B_2)+P(B_1)\,P(A_2)$ |
| **Condicionales, orden fijo** | $P(A_1\ \text{y}\ B_2)=P(A_1)\cdot P(B_2/A_1)$ |
| **Condicionales, sin orden fijo** | $P(A\ \text{y}\ B)=P(A_1)\,P(B_2/A_1)+P(B_1)\,P(A_2/B_1)$ |

- $P(B_2/A_1)$ = probabilidad de $B$ en la 2ª extracción **dado que** $A$ ocurrió en la 1ª.
- **Sin orden fijo** = no importa cuál sale primero → se **suman las dos formas** de presentación (dos órdenes).
- ⚠️ En p.13 la fórmula 5.2 está escrita con un paréntesis faltante («$P(A_1\cdot P(B_2)$»): léase $P(A_1)\cdot P(B_2)$.

```mermaid
flowchart LR
    S["Dos o más eventos<br/>conjuntos"] --> Q{"¿Independientes?"}
    Q -- "sí: con reposición" --> I["P de A por P de B"]
    Q -- "no: sin reposición" --> C["P de A por P de B dado A"]
    I --> O{"¿Importa el orden?"}
    C --> O
    O -- "sí" --> F["una sola secuencia"]
    O -- "no" --> N["sumar las dos secuencias"]
```

> [!example] Tambor sin reposición (p.13)
> 20 cueros: 14 aprobados ($A$) y 6 con defecto ($D$); 2 extracciones **sin reposición** (condicionales).
> **a) Orden fijo:** $P(A_1\ \text{y}\ D_2)=\tfrac{14}{20}\cdot\tfrac{6}{19}=\tfrac{84}{380}\approx0{,}221$.
> **b) Sin orden:** $P(A\ \text{y}\ D)=\tfrac{14}{20}\cdot\tfrac6{19}+\tfrac6{20}\cdot\tfrac{14}{19}=\tfrac{168}{380}\approx0{,}442$.

> [!example] Arranque de equipos (p.13-14)
> Bomba $B$ ($0{,}92$) y compresor $C$ ($0{,}88$), **independientes**: $P(B\ \text{y}\ C)=0{,}92\times0{,}88=0{,}8096\approx81\,\%$.
> **Decisión (p.14):** si se necesita $\ge95\,\%$ de disponibilidad, hay que **mejorar la confiabilidad** de los equipos o instalar **respaldo** (con un equipo redundante el sistema falla solo si fallan **ambos**; ver TP5 ej. 8).

> [!example] Pedidos en ERP: la técnica del complemento (p.14)
> Dos pedidos independientes, $P(\text{error})=0{,}08$ cada uno.
> a) Ambos con error: $0{,}08\times0{,}08=0{,}0064$ (0,64 %).
> b) Ninguno con error: $0{,}92\times0{,}92=0{,}8464$.
> c) **Al menos uno:** $1-P(\text{ninguno})=1-0{,}8464=0{,}1536\approx15{,}4\,\%$.
> Es más eficiente que sumar los casos «solo el 1º», «solo el 2º» y «ambos».

## Tres o más extracciones (pregunta 5, p.14; respuesta propia)

Se **encadenan** las condicionales: con 14 aprobados y 6 defectuosos en 20 cueros,

$$P(A_1\cap A_2\cap A_3)=P(A_1)\,P(A_2/A_1)\,P(A_3/A_1A_2)=\frac{14}{20}\cdot\frac{13}{19}\cdot\frac{12}{18}=\frac{2184}{6840}\approx0{,}319$$

La probabilidad **cambia de extracción en extracción** porque, **sin reposición**, el **espacio muestral se reduce**: es el concepto de **probabilidad condicional** ([[Probabilidad condicional e independencia]]).

## En los TP (TP5)

> [!warning] ⚠️ «Una de cada tipo» no tiene orden fijo (TP5 ej. 1f y 1h)
> Enunciado: *«una pieza sea de hasta 1 kg y la otra de más de 1 kg»* (**sin** decir cuál primero). El docx de resolución calcula **solo un orden**: $\tfrac{50}{140}\cdot\tfrac{90}{140}\approx0{,}229$ (con reposición) y $\tfrac{50}{140}\cdot\tfrac{90}{139}\approx0{,}231$ (sin reposición). Según el criterio de la presentación (p.13), **sin orden fijo hay que sumar los dos órdenes**:
> - **Con reposición:** $2\cdot\tfrac{50}{140}\cdot\tfrac{90}{140}\approx0{,}459$.
> - **Sin reposición:** $2\cdot\tfrac{50}{140}\cdot\tfrac{90}{139}\approx0{,}462$.

- **Ej. 1e (con reposición, dos de salame):** $\tfrac{37}{140}\cdot\tfrac{37}{140}\approx0{,}0698$. **Ej. 1g (sin reposición):** $\tfrac{37}{140}\cdot\tfrac{36}{139}\approx0{,}0684$.
- **Ej. 5** (piezas $A$ y $B$ **independientes**, $P(D_A)=0{,}04$, $P(D_B)=0{,}035$): a) ambas defectuosas $=0{,}0014$; b) ninguna $=0{,}96\cdot0{,}965=0{,}9264$; c) $A$ defectuosa y $B$ no $=0{,}04\cdot0{,}965=0{,}0386$; d) **al menos una** $=1-0{,}9264=\mathbf{0{,}0736}$. ⚠️ El docx escribe $0{,}0722$: es un **error de resta**.
- **Ej. 6** (250 plantas, 100 dañadas, **sin reposición**): a) $\tfrac{100}{250}=0{,}4$; b) ninguna dañada $=\tfrac{150}{250}\cdot\tfrac{149}{249}\approx0{,}359$; c) alguna dañada $=1-0{,}359\approx0{,}641$; d) **exactamente una** $=2\cdot\tfrac{150}{250}\cdot\tfrac{100}{249}\approx0{,}482$ (el docx tiene vacío este ítem).
- **Ej. 7** (sistema en **serie**, $P(\text{falla }A)=0{,}08$, $P(\text{falla }B)=0{,}05$): funciona si **funcionan ambos**: $0{,}92\cdot0{,}95=0{,}874$.
- **Ej. 8** (motor **principal + auxiliar**, independientes, fallan con $0{,}05$ y $0{,}10$): el componente falla solo si **fallan ambos**: $0{,}05\cdot0{,}10=\mathbf{0{,}005}$. ⚠️ El docx escribe $0{,}05$ (error de cálculo).

## 🔗 Relacionado
[[Tipos de eventos]] · [[Probabilidad condicional e independencia]] · [[Regla de la adición]] · [[Probabilidad total]] · [[Preguntas PYE U3]]
