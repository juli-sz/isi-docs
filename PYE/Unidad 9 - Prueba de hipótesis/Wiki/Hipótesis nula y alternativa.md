---
tags: [pye-u9, hipotesis, concepto]
aliases: [H0 y H1, Hipótesis nula, Hipótesis alternativa, Pruebas unilaterales y bilaterales]
---
# ⚖️ Hipótesis nula y alternativa

*(U9 p.3-4, p.9; Apunte 2020 pp.146-148; TP10; 3er parcial teórico 2021 P5.)*

## Hipótesis nula $H_0$ (paso 1, p.3)

- Afirmación **concreta que se pone a prueba**. **Siempre es una igualdad**: el parámetro vale **exactamente** el valor supuesto.
- Se llama **"nula"** porque el propósito es **intentar anularla** (rechazarla).
- Se formula **siempre con el valor conocido o supuesto**, aunque parezca contraintuitivo: si se rechaza, la evidencia la demuestra la **muestra**, no una suposición previa.

$$H_0:\ \mu=\mu_0\qquad(\text{pH: }H_0:\ \mu=3{,}80)$$

## Hipótesis alternativa $H_1$ (paso 2, p.3)

Es **todo lo diferente (u opuesto) a $H_0$**. Se escribe con **el mismo número** que $H_0$; **solo cambia el signo**.

| $H_1$ | Tipo de prueba | Cuándo usarla |
|---|---|---|
| $\mu>\mu_0$ | **Unilateral derecha** | Se quiere detectar un **aumento** (mayor producción, mayor vida útil) |
| $\mu<\mu_0$ | **Unilateral izquierda** | Se quiere detectar una **disminución** (menor tiempo, menor defecto) |
| $\mu\neq\mu_0$ | **Bilateral** | El parámetro puede desviarse en **cualquier dirección** (especificaciones, pH, peso) |

> [!tip] Regla práctica
> - **Bilateral** si el producto/proceso se **rechaza por desviarse hacia ambos lados** de una especificación (pH, espesor, peso).
> - **Unilateral** si **solo importa un sentido**: "superó el límite" (derecha), "disminuyó / mejoró" (izquierda).
> - La dirección sale del **enunciado**, nunca de los datos muestrales.

### Con parámetro nuevo desconocido o conocido (Apunte 2020, p.147)

| Si se desea probar… | Parámetro nuevo **desconocido** ($H_0$ con el valor anterior) | Parámetro nuevo **conocido** ($H_0$ con el valor nuevo) |
|---|---|---|
| Un **aumento** en la producción | $\mu>\mu_0$ | $\mu<\mu_0$ |
| Una **disminución** en los tiempos | $\mu<\mu_0$ | $\mu>\mu_0$ |

> [!warning] Pregunta de parcial
> *"Probar una **mejora en la productividad**, pero **sin postular el valor de un nuevo parámetro**: ¿qué $H_1$ es apropiada?"* → **$\mu_x>\mu_0$** (3er parcial teórico 2021 P5; recuperatorio 3er parcial teoría, respuesta **b**). Las otras opciones ($\mu<\mu_0$, $\mu\neq\mu_0$) son trampas.

## Ejemplos del material

| Caso | $H_0$ | $H_1$ | Tipo |
|---|---|---|---|
| pH del baño (p.4) | $\mu=3{,}80$ | $\mu\neq3{,}80$ | **Bilateral** (cualquier desvío deteriora el cuero) |
| Ciclo del tambor (p.8) | $\mu=45$ min | $\mu>45$ | Unilateral **derecha** (ciclos más largos) |
| Respuesta del ERP (p.9) | $\mu=2{,}00$ s | $\mu>2{,}00$ | Unilateral **derecha** (límite $\le 2{,}00$ s) |
| Fallas por cuero (p.18) | $\mu=3{,}70$ | $\mu<3{,}70$ | Unilateral **izquierda** (verificar que las mejoras redujeron fallas) |
| Scrap, TP10-1 | $\mu=50$ g | $\mu<50$ | Unilateral **izquierda** |
| Vitamina, TP10-3 | $\mu=85$ g | $\mu\neq85$ | **Bilateral** |

> [!question] ¿Podría el pH ser unilateral? (pregunta 3 de p.10)
> Sí: **si solo preocupara un lado** (p. ej. que el baño se vuelva demasiado ácido, $H_1:\mu<3{,}80$). Se eligió bilateral porque la norma penaliza **ambos** sentidos y no se sabe hacia dónde se desvió.

> [!note] Nota de notación
> Para $H_0$ con "$\le$" o "$\ge$" (p. ej. "el tiempo debe ser $\le 2{,}00$ s"), la presentación igual escribe $H_0:\mu=2{,}00$ y pone la desigualdad en $H_1$ (p.9).

## 🔗 Relacionado
[[Pasos del test de hipótesis]] · [[Nivel de significación y región crítica]] · [[Prueba de hipótesis para la media]] · [[Prueba de hipótesis para la varianza]]
