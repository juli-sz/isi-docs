---
tags: [tpla-u4, examen]
aliases: [Checklist U4 TPLA]
---
# ✅ Checklist U4 — preguntas de las Guías 3 (LGR) y 4 (frecuencia)

## Guía 3 · §1.1 y §1.2 — Lugar de las raíces

- [ ] **Pasos para trazar el LGR**, con sus fórmulas → [[LGR - pasos de trazado]]
- [ ] a) ¿Qué son los **polos de lazo cerrado**? → [[LGR - concepto y condiciones]]
- [ ] b) ¿Qué es la **ganancia** de la FT de lazo abierto? → [[LGR - concepto y condiciones]]
- [ ] c) ¿Qué es el **LGR** de un sistema? → [[LGR - concepto y condiciones]]
- [ ] d) ¿**Simétrico** respecto de qué eje y por qué? (eje real: coeficientes reales ⇒ raíces conjugadas) → [[LGR - concepto y condiciones#Propiedades que se deducen|Propiedades]]
- [ ] e) **Condiciones** para que un punto pertenezca al LGR (magnitud y ángulo) → [[LGR - concepto y condiciones]]
- [ ] f) **Parámetro principal** y qué representa ($K$) → [[LGR - concepto y condiciones]]
- [ ] g) ¿Qué son las **singularidades**? (polos y ceros de lazo abierto) → [[LGR - concepto y condiciones]]
- [ ] h) **Regla práctica** del eje real (derecha impar) → [[LGR - pasos de trazado#Paso 2 — Eje real (f.31-38)|Paso 2]]
- [ ] i) ¿Cuántas **asíntotas distintas** hay? ($n-m$) → [[LGR - pasos de trazado#Paso 3 — Asíntotas (f.39-44)|Paso 3]]

## Guía 3 · §2 — Resolución manual

- [ ] **§2.1** (9 ejercicios): trazar el LGR detallando pasos → [[LGR - ejemplo resuelto de la cátedra#C. Verificaciones de la Guía 3 (§2.2, resolución manual)|ejemplos resueltos]] (✔️ resuelto el 1 de §2.1)
- [ ] **§2.2** (9 ejercicios): a) ecuación característica · b) asíntotas · c) centroide · d) ángulos de salida/llegada · e) rupturas · f) $\omega_{crit}$ · g) $K_{crit}$ · h) conclusión · i) gráfico → [[LGR - pasos de trazado]] (✔️ resuelto el 1)
- [ ] **§2.3** (7 gráficos dados) → mismo método; **las figuras no se leyeron** en este apunte
- [ ] **Conclusión sobre los polos de lazo cerrado** a partir de $K_{crit},\omega_{crit}$ → [[LGR - pasos de trazado#Paso 5 — Cruce con el eje imaginario (f.51-54)|Paso 5]]

## Guía 3 · §3 — Resolución por software

- [ ] **§3.1** (4 ejercicios, ecuación dada) y **§3.2** (6, polos y ceros dados) con MATLAB o SciLab → [[LGR con MATLAB y SciLab]]

## Guía 4 · §1 — Definiciones y preguntas

- [ ] 1.1 a) **Criterio de Nyquist** sin polos sobre el eje $j\omega$ → [[Criterio de estabilidad de Nyquist]]
- [ ] 1.1 b) **Criterio de Nyquist** con polos sobre el eje $j\omega$ → [[Criterio de estabilidad de Nyquist]] · [[Diagrama polar y de Nyquist#Polos de $GH$ sobre el eje imaginario|Contorno modificado]]
- [ ] 1.2 a) **El decibel** y por qué se usa → [[Diagrama de Bode#Por qué decibeles y escala logarítmica (Guía 4 §1.2 a)|Decibeles]]
- [ ] 1.2 b) **Margen de ganancia y de fase** (indicar en los diagramas) → [[Márgenes de ganancia y de fase]]
- [ ] 1.2 c) **Frecuencia de cruce de ganancia y de fase** → [[Márgenes de ganancia y de fase]]
- [ ] 1.3 a) **Función de transferencia senoidal** → [[Respuesta en frecuencia y función de transferencia senoidal]]
- [ ] 1.3 b) **Representaciones gráficas** (Bode, polar, Nichols) → [[Respuesta en frecuencia y función de transferencia senoidal#Representaciones gráficas (Guía 4 §1.3 b)|Representaciones]]
- [ ] 1.3 c) **Diagrama de Bode** y otros diagramas → [[Diagrama de Bode]] · [[Diagrama polar y de Nyquist]]
- [ ] 1.3 d) **Octava, década, ancho de banda, frecuencia de corte** → [[Respuesta en frecuencia y función de transferencia senoidal#Conceptos útiles (Guía 4 §1.3 d)|Conceptos útiles]]
- [ ] 1.3 e) **Ventaja del criterio de Nyquist** → [[Criterio de estabilidad de Nyquist#Preguntas de la Guía 4 (§1.3)|Preguntas 1.3]]
- [ ] 1.3 f) **Aplicación conforme** → idem
- [ ] 1.3 g) **Plano $GH$ vs. $1+GH$** → [[Diagrama polar y de Nyquist#Plano $GH$ vs. plano $1+GH$ (Guía 4 §1.3 g)|Plano GH]]
- [ ] 1.3 h) **MF y MG** de un sistema estable → [[Márgenes de ganancia y de fase]]
- [ ] 1.3 i) ¿Estable con polos en el semiplano derecho? → [[Criterio de estabilidad de Nyquist#Preguntas de la Guía 4 (§1.3)|Preguntas 1.3]]
- [ ] 1.3 j) Polos a la derecha ⇒ qué debe pasar en el plano $GH$; ¿contradicción? → idem
- [ ] 1.3 k) ¿Criterios con $H\ne1$? → idem
- [ ] 1.4 a) **Polar** estable / límite / inestable (a mano alzada) → [[Diagrama polar y de Nyquist]]: la traza **deja a $-1$ a la izquierda** (no lo encierra) / **pasa por $-1$** / **lo encierra**
- [ ] 1.4 b) **Bode** estable / límite / inestable → [[Márgenes de ganancia y de fase]]: MG y MF $>0$ / $=0$ / alguno $<0$

## Guía 4 · §2 y §3 — Práctica

- [ ] **§2.1** (5 Bode dados: MG, MF, $\omega_{cg}$, $\omega_{cf}$, signos, estabilidad) → [[Ejemplo resuelto de márgenes (cátedra)#C. Guía 4 §2.1: Bode con ecuación conocida (resolución analítica)|Resueltos 1 y 3]]
- [ ] **§2.2** (12 ejercicios con MF dado) → [[Ejemplo resuelto de márgenes (cátedra)]] (⚠️ $n=4$ a confirmar con la cátedra)
- [ ] **§2.3** (3 diagramas polares) → leer MG y MF como indica la nota anterior; **figuras no leídas**
- [ ] **§3.1 y §3.2** por software (MF, MG, $\omega_{cf}$, $\omega_{cg}$, Bode y polar) → [[Bode y Nyquist con MATLAB y SciLab]]

## Teoría de la presentación T4

- [ ] **Método del LGR**: ¿por qué hace falta? → [[LGR - concepto y condiciones]]
- [ ] **Respuesta en frecuencia** desde el patrón de polos y ceros → [[Respuesta en frecuencia desde polos y ceros]]
- [ ] **Elementos básicos del Bode** → [[Diagrama de Bode]]
- [ ] **Cuatro puntos clave** del diagrama polar → [[Diagrama polar y de Nyquist]]
