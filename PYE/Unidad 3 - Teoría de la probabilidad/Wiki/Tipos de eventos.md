---
tags: [pye-u3, eventos, independencia]
aliases: [Eventos complementarios, Eventos opuestos, Mutuamente excluyentes, Eventos compatibles, Eventos independientes, Eventos condicionales]
---
# 🏷️ Tipos de eventos

*(U3 p.9-10; Apunte 2020 §4.3; Para resolver ejercicios, TP5; parcial 2do teórico 2021 P3.)* Clasificar bien los eventos es **el primer paso** para elegir la regla correcta.

## Cuadro resumen

| Tipo | Condición | Consecuencia | Ejemplo (p.9-10) |
|---|---|---|---|
| **Opuestos / complementarios** ($A$, $\bar A$) | $\bar A$ = todo lo que **no** es $A$ | $P(\bar A)=1-P(A)$ | excede / no excede el límite de cromo |
| **Mutuamente excluyentes** | **no pueden** ocurrir juntos | $P(A\cap B)=0$ | aprobado / rechazado; varón / mujer |
| **Compatibles** | **pueden** ocurrir juntos | $P(A\cap B)\ne0$ (en general) | defecto de color **y** de picaduras |
| **Independientes** | la ocurrencia de uno **no modifica** la probabilidad del otro | $P(A\cap B)=P(A)\,P(B)$ | bomba A el lunes y bomba B el martes |
| **Condicionales** (dependientes) | uno **modifica** la probabilidad del otro | $P(A\cap B)=P(A)\,P(B/A)$ | extraer sin reponer |

**Complemento (p.9):**

$$P(\bar A)=1-P(A)$$

> [!example] Control de efluentes (p.9)
> $P(\text{excede})=0{,}22$ ⟹ $P(\text{dentro del límite})=1-0{,}22=0{,}78$.

## Opuestos vs. excluyentes (nota importante, p.9)

- **Todo par de eventos opuestos es excluyente**, pero **no todo par de excluyentes es opuesto**.
- Los **opuestos** forman un **sistema completo** (cubren todo $S$); los excluyentes que no son opuestos **dejan resultados sin cubrir**.
- Parcial 2do teórico 2021, P3: los sucesos opuestos **«siempre son excluyentes»**.

## Ocurrencia conjunta (p.10)

La **ocurrencia conjunta** de $A$ y $B$ es la intersección $A\cap B$ («$A$ y $B$»). Si son excluyentes, $P(A\ \text{y}\ B)=0$.

> [!example] Eventos compatibles (p.10)
> $A$ = «espesor uniforme», $B$ = «color homogéneo». Un cuero puede cumplir **ambas**, **solo una** o **ninguna**; el evento «$A$ y $B$» es el que interesa para **liberar el lote**.

## Independientes vs. condicionales (p.10)

Se nota **$A/B$** = «$A$ dado que ocurrió $B$».

> [!tip] Regla práctica (p.10)
> - Extracción **con reposición** → **independientes**.
> - Extracción **sin reposición** → **condicionales** (el universo cambia).
> - Experimentos en condiciones **estables y separadas** → **independientes**.

> [!example] Los dos casos de la presentación (p.10)
> - **Independientes:** la bomba A arranca el lunes y la B el martes: el resultado de una no afecta a la otra.
> - **Condicionales:** un lote de 10 cueros con 1 defectuoso; si ya se extrajo ese cuero, la probabilidad de defecto en la segunda extracción es **0**.

> [!warning] No confundir independientes con excluyentes
> Si $A$ y $B$ son **excluyentes**, **solo uno** puede ocurrir: su intersección es vacía y $P(A\cap B)=0$ (*Para resolver ejercicios*). Si además $P(A)>0$ y $P(B)>0$, entonces $P(A)P(B)>0=P(A\cap B)$: **excluyentes con probabilidad positiva son dependientes** (deducción propia). **Independiente** habla de si uno **cambia la probabilidad** del otro; **excluyente**, de si **pueden coincidir**.

> [!warning] ⚠️ Ejemplo de fallas eléctricas de la presentación (p.11-12)
> Dice que el transformador $T$ y el variador $V$ están en «circuitos **independientes**» y a la vez los trata como **excluyentes** para sumar $0{,}04+0{,}03=0{,}07$. Son conceptos distintos: si fueran independientes, $P(T\cap V)=0{,}04\cdot0{,}03=0{,}0012$ y la unión daría $0{,}0688$. El resultado de la presentación vale **bajo el supuesto** de que no fallan simultáneamente en el lapso analizado. Detalle en [[Regla de la adición]].

> [!example] Preguntas para razonar (p.10; respuestas propias)
> - *«Si ya salió un cuero defectuoso hoy, es menos probable que salga otro»*: **correcto solo si** se extrae **sin reposición** de un lote finito con **cantidad fija** de defectuosos (condicionales). **Incorrecto** si los cueros son independientes (cada uno tiene la misma probabilidad de defecto, salga lo que salga antes).
> - **Tambores en paralelo:** muestras de distintos tambores que operan por separado → **independientes**.

## 🔗 Relacionado
[[Eventos y operaciones entre eventos]] · [[Regla de la adición]] · [[Regla de la multiplicación]] · [[Probabilidad condicional e independencia]] · [[Preguntas PYE U3]]
