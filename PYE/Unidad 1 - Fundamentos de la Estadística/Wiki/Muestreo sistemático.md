---
tags: [pye-u1, muestreo, sistematico]
aliases: [Muestreo aleatorio sistemático, Arranque y progresión, Progresión p]
---
# ➡️ Muestreo sistemático

*(U1 p.7-8; apunte U1-2 de otros años p.6; apunte 2020 §1.2 (p.8); pregunterio muestreo #1 a #4.)*

Se usa cuando las unidades están **en un orden definido** (p. ej. cueros que salen de una **línea de producción**): se elige **al azar el primero** y luego **uno cada $p$**.

## Procedimiento

| Paso | Fórmula |
|---|---|
| **Progresión** (intervalo) | $p=\dfrac{N}{n}$ (en la presentación se llama $k$) |
| **Arranque** $a$ | Entero **al azar entre 1 y $p$**: $1\le a\le p$ |
| **Muestra** | $a,\ a+p,\ a+2p,\ \dots,\ a+(n-1)p$ |

- Con un número aleatorio $x_a$ (entre 0 y 1): $a=\operatorname{int}(p\cdot x_a+1)$ (apunte 2020).
- Si $N/n$ **no es entero**, el apunte de otros años toma $p$ = **entero más próximo** a $N/n$.

> [!example] Curtiembre (p.7)
> 600 cueros de una máquina que produjo a velocidad errónea, $n=60$: $p=600/60=10$. Se elige al azar el primero entre 1 y 10 (sale el **4**) y se toman el **4, 14, 24, 34…** hasta completar los 60 (el último es $4+59\cdot10=594$).

> [!example] Apunte de otros años
> Clase de $N=60$ alumnos, encuesta a $n=12$: $p=5$; si el arranque es $a=2$: **2, 7, 12, …, 57**.

## Ventajas y desventajas (p.8)

| Ventajas | Desventajas |
|---|---|
| **Rápido y práctico** en líneas de producción | Puede **sesgarse si hay un patrón periódico** (fallas que se repiten cada cierta cantidad de unidades) |
| **Más potente que el MAS** cuando las unidades próximas son **similares** | Requiere **conocer o estimar N** de antemano |

Ejemplo del apunte 2020: una máquina que **introduce una falla cada 50 productos**; si $p$ coincide con ese ciclo, los datos **no representan** la población.

## Pregunterio resuelto

| # | Enunciado | Resolución |
|:--:|---|---|
| 1 | $N=800$, $n=32$, número aleatorio **42857**: ¿$a$? | $p=800/32=25$; $x_a=0{,}42857\Rightarrow a=\operatorname{int}(25\cdot0{,}42857+1)=\operatorname{int}(11{,}71)=$ **11** (cumple $1\le a\le25$) |
| 2 | $n=16$, $a=15$, número aleatorio **57842**: ¿$N$? | $a=\operatorname{int}(p\cdot0{,}57842+1)=15$ exige $24{,}2\le p<25{,}9$ ⟹ $p=25$ ⟹ $N=p\cdot n=$ **400** |
| 3 | ¿Cómo se calcula la progresión $p$? | **c) $N/n$** |
| 4 | ¿Cómo se determina $a$? | **c) aleatoriamente entre 1 y $p$** |

> [!warning] ⚠️ Las respuestas 1 y 2 son de elaboración propia
> El pregunterio **no trae resoluciones**. Los números se obtienen aplicando $a=\operatorname{int}(p\,x_a+1)$ del **apunte 2020** (el número aleatorio de 5 dígitos se lee como $0,\!d_1d_2d_3d_4d_5$). La presentación actual no trae esta fórmula: solo dice "elegir al azar entre 1 y $k$".

## 🔗 Relacionado
[[Muestreo probabilístico]] · [[Muestreo estratificado y por conglomerados]] · [[Preguntas PYE U1]]
