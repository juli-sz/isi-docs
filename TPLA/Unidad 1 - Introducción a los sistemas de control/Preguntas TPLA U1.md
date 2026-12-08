---
tags: [tpla-u1, examen]
aliases: [Checklist U1 TPLA]
---
# ✅ Checklist U1 — preguntas de las Guías 1 y 2

*Cada ítem apunta a la nota que lo responde. Las partes de la Guía 1 sobre Laplace y función de transferencia están en [[Preguntas TPLA U2]].*

## Guía 1 · §1 Definiciones

- [ ] **1.1** Variable controlada, variable manipulada, control → [[Definiciones fundamentales de control]]
- [ ] **1.1** Planta, proceso, sistema, perturbaciones → [[Definiciones fundamentales de control]]
- [ ] **1.1** Control retroalimentado, sistema de control retroalimentado → [[Definiciones fundamentales de control]]
- [ ] **1.1** Servosistemas, regulación automática, control de procesos, con aprendizaje → [[Tipos de sistemas de control]]
- [ ] **1.1** Sistemas de lazo abierto y de lazo cerrado → [[Clasificación de los sistemas de control]] · [[Lazo abierto vs lazo cerrado]]
- [ ] **1.2** Dos tipos de sistemas de lazo abierto y dos de lazo cerrado, y explicarlos → [[Clasificación de los sistemas de control]]
- [ ] **1.3** Ventajas y desventajas de usar / no usar realimentación → [[Lazo abierto vs lazo cerrado]]

## Guía 1 · §2 Problemas de "pensar distinto" el control

> [!example] 2.1 El sargento y el cañonazo
> **a)** La realimentación dominante es **positiva**: la hora del cronómetro se ajusta con el cañonazo y el sargento ajusta su reloj con el cronómetro y dispara el cañón con ese reloj → **la referencia es la propia salida**, no hay un patrón externo, y los atrasos **se acumulan** (se amplifica el error en vez de corregirlo).
> **b)** El error crece **linealmente por ciclo**: $e_{n+1} = e_n + \delta$. El valor de $\delta$ depende de los supuestos; **no está resuelto en las fuentes**, planteo dos lecturas:
> - **Simple (24 h entre ajustes):** cronómetro $-1$ min/día + reloj $-3$ min/día ($1$ min cada $8$ h) ⟹ $\delta = 4$ min ⟹ $15\cdot 4 = 60$ min.
> - **Fina (cañonazo 07:00 → lectura 09:00 → cañonazo 07:00, o sea 2 h + 22 h):** $\delta = \tfrac{2}{24} + \tfrac{22}{8} \approx 2{,}83$ min ⟹ $\approx 42{,}5$ min.
>
> ⚠️ Confirmar con la cátedra cuál lectura espera. Lo importante es **reconocer el lazo positivo y que el error se acumula**.

> [!example] 2.2 Ecología de una ciudad (circuitos P-G-B-D, P-M-C, P-M-S-D, P-M-S-B-D)
> **Regla:** el circuito es **negativo** si tiene un **número impar de vínculos negativos**; **positivo** si es par. Signos propuestos (arrancando con $P$ creciendo):
>
> | Circuito | Vínculos | Signo del circuito |
> |---|---|---|
> | $P\to G\to B\to D\to P$ | $P\!\to\!G$ **+** · $G\!\to\!B$ **+** · $B\!\to\!D$ **+** · $D\!\to\!P$ **−** | **Negativo** (1 vínculo −): regula |
> | $P\to M\to C\to P$ | $P\!\to\!M$ **+** · $M\!\to\!C$ **+** · $C\!\to\!P$ **+** | **Positivo**: crecimiento reforzado |
> | $P\to M\to S\to D\to P$ | $P\!\to\!M$ **+** · $M\!\to\!S$ **+** · $S\!\to\!D$ **−** · $D\!\to\!P$ **−** | **Positivo** (2 vínculos −) |
> | $P\to M\to S\to B\to D\to P$ | $P\!\to\!M$ **+** · $M\!\to\!S$ **+** · $S\!\to\!B$ **−** · $B\!\to\!D$ **+** · $D\!\to\!P$ **−** | **Positivo** (2 vínculos −) |
>
> ⚠️ Son **signos de modelado** (el ejemplo de la guía, $S\to B$ negativo, es el único dado): validar con la cátedra.

## Guía 2 · §1 Definiciones y preguntas

- [ ] **1.1** Diagrama de bloques, función de transferencia de lazo abierto / directa / de lazo cerrado → [[Álgebra de diagramas de bloques]] · [[Lazo abierto vs lazo cerrado]]
- [ ] **1.1** Diagrama de flujo de señales, nodo, transmitancia, rama, nodos de entrada/salida/mixto, camino, lazo, ganancia de lazo, lazos disjuntos, trayecto directo y su ganancia → [[Diagrama de flujo de señales]]
- [ ] **1.2** Elementos de un diagrama de bloques → [[Álgebra de diagramas de bloques]]
- [ ] **1.2** Ventajas del diagrama de bloques · ¿es único? ¿por qué? → [[Álgebra de diagramas de bloques]] (*no único: depende de cómo se agrupen variables y ecuaciones; la función global es la misma*)
- [ ] **1.2** Función del elemento de realimentación · ¿cómo se genera la **señal de error actuante**? → [[Modelo clásico del lazo de control]] (*$E = R - H\,C$*)
- [ ] **1.2** Procedimiento para trazar el diagrama desde el modelo físico → *escribir la ecuación de cada componente, pasarla a Laplace, una caja por ecuación y unir por señales* ([[Modelos matemáticos y función de transferencia]])
- [ ] **1.2** Principio de superposición → [[Clasificación de los sistemas de control]] · [[Sistemas con entradas múltiples]]
- [ ] **1.2** Ventaja del flujo de señales sobre bloques · ¿para qué sirve **Mason**? ¿qué son y cómo se obtienen $P_k$, $\Delta$, $\Delta_k$? → [[Diagrama de flujo de señales]] · [[Fórmula de Mason]]
- [ ] **1.3** Lazo cerrado con **perturbación**, su transferencia y **condiciones para minimizar** su efecto → [[Sistemas con entradas múltiples]]
- [ ] **1.3** Método de **Heaviside** → [[Antitransformada y fórmula de Heaviside]]
- [ ] **1.3** **10 reglas** del álgebra de bloques con diagrama original y equivalente → [[Álgebra de diagramas de bloques]]
- [ ] **1.3** Propiedades de los gráficos de flujo de señal → [[Diagrama de flujo de señales]]

## Guía 2 · ejercicios (método)

- [ ] **2.1** Reducir 9 diagramas y hallar $C/R$ → [[Cómo simplificar un diagrama de bloques]]
- [ ] **2.2** Ecuaciones → SFG → Mason (4 diagramas) → [[Fórmula de Mason]]
- [ ] **3** Construir el diagrama de bloques de una $C/R$ dada → *armar la trayectoria directa del numerador y los lazos del denominador (identificar $1 - \sum L$)*
- [ ] **4** SFG → ecuaciones → bloques → Mason entre **varios pares de nodos** (a, b, c, d, e) → [[Fórmula de Mason]] (**no crear entradas**)
- [ ] **5** Verificar equivalencia de dos SFG con Mason → [[Fórmula de Mason]]
- [ ] **6** Sistema de ecuaciones → SFG → Mason → bloques → [[Fórmula de Mason]]

> [!tip] Guías de ejercicios completas
> Mapa de cada ejercicio con su nota: [[Guías de ejercicios TPLA]].
