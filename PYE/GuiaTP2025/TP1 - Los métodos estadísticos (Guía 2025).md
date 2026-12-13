---
title: TP1 — Los métodos estadísticos en la investigación científica (Guía 2025)
description: Resolución del TP1 de la Guía de TP ISI 2025 de PYE. Clasificación de variables y escalas de medición del ingreso de pieles, de la ficha de inventario y de la Central de datos.
tags: [pye, guia-tp-2025, pye-u1]
aliases: [TP1 2025, Guía 2025 TP1, Resolución TP1 PYE 2025]
---

# 📝 TP1 — Los métodos estadísticos en la investigación científica (Guía 2025)

*(Guía TP ISI 2025, págs. 2-3 · teoría: [[U1 Fundamentos basicos. Variables. docx.pdf|U1]] y [[Unidad 1.pdf|apunte del campus 2025, Unidad 1]] · apuntes: [[Unidad 1 - Fundamentos de la Estadística/index|Unidad 1]])*

> [!info] Cómo está resuelto
> - **Fuentes de la cátedra:** presentación U1 (*Tipos de variables*, p.13-14; *Escalas de medición*, p.15-17) y apunte Garber del campus (§4.2 y §4.3, con los mismos criterios). **No se agregan criterios propios**: cada variable se clasifica aplicando la definición de la cátedra y se cita el ejemplo de la cátedra que la respalda.
> - **Esquema de la guía (pág. 2):** cuantitativa (continua / discreta) y cualitativa (ordinal / nominal). A eso se suma la **escala de medición** que pide la consigna: nominal → ordinal → intervalo → razón (U1 p.15).
> - **No hay cálculos:** la guía no trae resolución propia; lo único verificable numéricamente es la coherencia de la ficha de inventario (ej. 2).
> - Leyenda: ✔️ resuelto · 🔧 se explica el método (falta dato/figura) · ⚠️ a confirmar con la cátedra.

## Criterios de la cátedra (resumen)

| Pregunta | Respuesta | Fuente |
| --- | --- | --- |
| ¿Describe una **cualidad/atributo**? | **Cualitativa**: **nominal** si las categorías **no tienen orden**; **ordinal** si tienen **orden o jerarquía** (sin distancia cuantificable) | U1 p.13-14 |
| ¿Se expresa con un **número**? | **Cuantitativa**: **continua** si el valor surge de **medir** con un instrumento (tiene **unidad de medida**, cualquier valor de un intervalo); **discreta** si surge de **contar** (solo enteros) | U1 p.13 |
| ¿Qué **escala**? | **Nominal** ($=$, $\neq$) · **Ordinal** ($<$, $>$) · **Intervalo** (cero **arbitrario**: suma y resta, no cocientes) · **Razón** (cero **absoluto**: todas las operaciones, proporciones) | U1 p.15-16 |

```mermaid
flowchart TD
  A{"¿Describe una cualidad?"} -->|Sí| B["Cualitativa"]
  A -->|"No: es un número"| C["Cuantitativa"]
  B --> B1{"¿Hay orden entre categorías?"}
  B1 -->|No| N["Nominal (escala nominal)"]
  B1 -->|Sí| O["Ordinal (escala ordinal)"]
  C --> C1{"¿Se mide o se cuenta?"}
  C1 -->|"Se mide (con unidad)"| CC["Continua"]
  C1 -->|"Se cuenta (enteros)"| CD["Discreta (escala de razón)"]
  CC --> Z{"¿El cero significa 'nada'?"}
  Z -->|Sí| R["Escala de razón"]
  Z -->|"No (arbitrario)"| I["Escala de intervalo"]
```

Detalle en las notas: [[Tipos de variables]] · [[Escalas de medición]] · [[Dato, unidad de análisis y variable]].

> [!tip] Regla práctica de la cátedra
> Un **código numérico** (DNI, patente, n.º de máquina) es **nominal**: el número solo **identifica** (U1 p.15). Y toda variable **cuantitativa discreta** (contar) tiene cero absoluto: **0 = ninguno**, así que su escala es de **razón** (apunte del campus: *"cantidad de productos fallados en un lote: si hay 0 fallados significa que no hay ninguno"*).

---

## Ejercicio 1 — Diagrama de ingreso de pieles ✔️ (con ⚠️ en 1 y 14)

**Enunciado (pág. 2).** El diagrama del ingreso de pieles a la curtiembre tiene tres puntos de control con **14 variables**. Clasificar cada una y escribir su escala (se puede hacer un cuadro).

**Resolución.** Se aplica, variable por variable, el árbol de decisión de arriba.

| N.º | Punto de control | Variable | Clasificación | Escala | Justificación (cátedra) |
| :-: | --- | --- | --- | --- | --- |
| 1 | Ingreso de pieles | Fecha de recepción | ⚠️ ver nota 1 | Intervalo (cero arbitrario) | La cátedra no clasifica fechas; si se toma como valor numérico en el tiempo, el cero es convenido |
| 2 | Ingreso de pieles | Origen-Proveedor | **Cualitativa nominal** | Nominal | Idéntico a *"proveedor de materia prima"* (U1 p.14) |
| 3 | Ingreso de pieles | Tipo de piel (vacuno-ovino) | **Cualitativa nominal** | Nominal | Idéntico a *"tipo de materia prima (bovina / caprina)"* (U1 p.14); categorías sin jerarquía |
| 4 | Ingreso de pieles | Grado de recepción (buena-regular-mala) | **Cualitativa ordinal** | Ordinal | Categorías con **orden natural** (buena > regular > mala), sin distancia medible; como *"clasificación comercial (primera / segunda / tercera)"* (U1 p.14) |
| 5 | Barraca | Ubicación en inventario | **Cualitativa nominal** | Nominal | Lugar/sector: como *"sector de la planta"* o *"lugar de residencia"* (U1 p.14; apunte campus §4.2); solo identifica |
| 6 | Barraca | Pesaje inicial (kg) | **Cuantitativa continua** | Razón | Se **mide** con balanza, con unidad (kg); 0 kg = sin peso (como *"peso"*, apunte campus §4.2) |
| 7 | Barraca | Clasificación de las pieles | **Cualitativa ordinal** | Ordinal | Es la *"clasificación comercial del cuero (primera / segunda / tercera)"* (U1 p.14) |
| 8 | Barraca | Cantidad de defectos visibles | **Cuantitativa discreta** | Razón | Se **cuenta** (como *"cantidad de fallas por pieza"*, U1 p.13); 0 = ningún defecto |
| 9 | Remojo | Temperatura del baño (°C) | **Cuantitativa continua** | **Intervalo** | Se **mide** (°C); el 0 °C es arbitrario (fusión del agua): ejemplo clásico de escala de intervalo (U1 p.15-16) |
| 10 | Remojo | Pesaje de la carga (kg) | **Cuantitativa continua** | Razón | Se **mide** con balanza; cero absoluto |
| 11 | Remojo | Tiempo de proceso (h) | **Cuantitativa continua** | Razón | Se **mide** (h); como *"tiempo de proceso (min)"* (U1 p.13); 0 h = sin tiempo |
| 12 | Remojo | Cantidad de agua (L) | **Cuantitativa continua** | Razón | Aunque diga "cantidad", **se mide** (litros) y tiene unidad: continua (U1 p.13: la discreta es la que surge de *contar*) |
| 13 | Remojo | Cantidad de envases para reactivos | **Cuantitativa discreta** | Razón | Se **cuenta** (como *"cantidad de lotes recibidos"*, U1 p.13); 0 = ninguno |
| 14 | Remojo | Nivel de remojo final | **Cualitativa ordinal** ⚠️ ver nota 2 | Ordinal | Equivalente a *"nivel de llenado (vacío / semi-lleno / lleno)"*, que la cátedra clasifica como ordinal (U1 p.14; apunte campus §4.3) |

> [!warning] ⚠️ Nota 1 — "Fecha de recepción"
> El material de la cátedra **no dice cómo se clasifica una fecha**. La definición de **escala de intervalo** (cuantitativa con cero arbitrario, U1 p.15) es la que mejor describe una fecha tomada como instante en el tiempo; si en el sistema se usara solo como **etiqueta de identificación** del registro, sería nominal. *(Una resolución de otro año la tomó como cualitativa nominal; esa fuente no es autoridad.)* **Consulta para el docente:** ¿cómo se clasifica una fecha?
>
> **Nota 2 — "Nivel de remojo final".** La guía no dice cómo se registra. Si se informa por **categorías** (p. ej. bajo / medio / alto) es **ordinal** (criterio de la cátedra para *nivel de llenado*). Si se midiera con un **instrumento** (altura en cm o %), sería **cuantitativa continua de razón**. Se adopta la lectura que coincide con el ejemplo de la cátedra.

> [!success] Respuesta
> - **Cualitativas nominales (3):** 2 Proveedor, 3 Tipo de piel, 5 Ubicación en inventario.
> - **Cualitativas ordinales (3):** 4 Grado de recepción, 7 Clasificación de las pieles, 14 Nivel de remojo final.
> - **Cuantitativas discretas (2), escala de razón:** 8 Cantidad de defectos visibles, 13 Cantidad de envases.
> - **Cuantitativas continuas (5):** 6, 10 (kg), 11 (h), 12 (L) con escala de **razón**; 9 Temperatura (°C) con escala de **intervalo**.
> - **Fecha (1):** ⚠️ a confirmar (intervalo si es instante temporal).

---

## Ejercicio 2 — Ficha de «Entradas al inventario» ✔️ (con ⚠️ en Fecha y T.C.)

**Enunciado (pág. 3).** En la ficha del sector de Inventario (materiales para mantenimiento) hay que **enumerar** las variables, **clasificarlas** e indicar su **escala de medición**.

**Datos leídos de la ficha** (imagen de la pág. 3). *Encabezado:* Tipo = «ENTRADA X AJUSTE A INVENTARIO»; Fecha = 21-Jul-2022; Folio = A56; Divisa = Pesos; T.C. = 21.0000; #Pedimento, Fecha (derecha) y Aduana = vacíos. *Renglones* (10 filas, ABRE … WD-40): Clave, Descripción, Cantidad, Unidad (PZA / CAJA / LTS), Referencia (vacía), Costo e Importe. *Pie:* 299.00 y 47,739.80.

**Resolución.**

| Variable de la ficha | Valores en la ficha | Clasificación | Escala | Justificación |
| --- | --- | --- | --- | --- |
| **Tipo** (de movimiento) | ENTRADA X AJUSTE A INVENTARIO | Cualitativa nominal | Nominal | Categoría sin orden (como *"tipo de materia prima"*, U1 p.14) |
| **Fecha** | 21-Jul-2022 | ⚠️ ver Ej. 1, nota 1 | Intervalo | Igual que la *Fecha de recepción* del Ej. 1 |
| **Folio** | A56 | Cualitativa nominal | Nominal | **Código identificatorio** (como DNI o patente, U1 p.15) |
| **Divisa** | Pesos | Cualitativa nominal | Nominal | Categoría sin orden (moneda) |
| **T.C.** | 21.0000 | Cuantitativa continua | Razón | Valor **numérico medido** (⚠️ la guía no aclara la sigla: la lectura habitual es *tipo de cambio*, un cociente entre monedas, con cero = nada) |
| **#Pedimento** · **Aduana** · **Referencia** | vacíos | Cualitativa nominal | Nominal | Son **códigos/etiquetas** identificatorias; en la ficha no hay valores cargados |
| **Clave** | ABRE, BRILLEX, SCC, T156… | Cualitativa nominal | Nominal | **Código** de artículo (identifica, no cuantifica) |
| **Descripción** | ABRECUBETAS, ABRILLANTADOR… | Cualitativa nominal | Nominal | Nombre del artículo: categoría sin orden |
| **Unidad** | PZA, CAJA, LTS | Cualitativa nominal | Nominal | Unidad de medida **como categoría** (sin orden) |
| **Cantidad** | 10, 50, 66, 2, 18, 32, 54, 8, 43, 16 | Cuantitativa **discreta** si la unidad es PZA o CAJA (**se cuenta**); **continua** si es LTS (**se mide**) | Razón | Cero = ninguna cantidad (U1 p.16). Es la regla de la cátedra: contar → discreta, medir con unidad → continua (U1 p.13) |
| **Costo** (unitario) | 120.00, 100.00, 200.00 … | Cuantitativa continua | Razón | Es **dinero**, que el apunte del campus lista como variable continua; cero = sin costo |
| **Importe** | 1,200.00, 5,000.00 … | Cuantitativa continua | Razón | Dinero; cero = sin importe |

**Verificación de coherencia (Python):** la suma de la columna Cantidad es $10+50+66+2+18+32+54+8+43+16=299$ y la de Importe es $47\,739{,}80$, que coinciden con los dos totales del pie; además cada importe es **Cantidad × Costo** (p. ej. $10\times120=1\,200$; $32\times20{,}5445=657{,}42$). Es decir, los totales **no son variables nuevas**: son sumas de las columnas.

> [!warning] ⚠️ A confirmar con la cátedra
> - **Cantidad** depende de la unidad de cada renglón: la guía no dice si se espera "discreta" (la mayoría de los renglones son PZA/CAJA) o la distinción por renglón. Se explicó la regla y se aplicó renglón por renglón.
> - **T.C.** y **Fecha**: ver arriba.

> [!success] Respuesta
> - **Nominales (cualitativas):** Tipo, Folio, Divisa, #Pedimento, Aduana, Referencia, Clave, Descripción, Unidad.
> - **Cuantitativas con escala de razón:** Cantidad (discreta si se cuenta en PZA/CAJA; continua si se mide en LTS), Costo, Importe y T.C. (continuas).
> - **Fecha:** ⚠️ escala de intervalo (a confirmar). **No hay variables ordinales** en la ficha.

---

## Ejercicio 3 — Central de datos ✔️ (con ⚠️ en f, g, i)

**Enunciado (pág. 3).** Clasificar las variables a controlar en el servidor de la planta y colocar su escala (incisos a a i).

**Resolución.**

| Inciso | Variable | Clasificación | Escala | Justificación (cátedra) |
| :-: | --- | --- | --- | --- |
| a | Tipo de servidores web | **Cualitativa nominal** | Nominal | Categorías sin orden (como *tipo de materia prima*, U1 p.14) |
| b | Cantidad de operaciones realizadas (transacciones) | **Cuantitativa discreta** | Razón | Se **cuenta** (como *"número de cueros procesados por turno"*, U1 p.13); 0 = ninguna |
| c | Cantidad de fallas en el inicio de las aplicaciones | **Cuantitativa discreta** | Razón | Se **cuenta** (*"cantidad de fallas"*, U1 p.13) |
| d | Tiempo de espera de respuesta en las transacciones | **Cuantitativa continua** | Razón | Se **mide** con unidad (s); la cátedra lista *"tiempo de respuesta del servidor"* como continua (U4 p.4) y *tiempo de proceso* (U1 p.13) |
| e | Clase de errores desarrollados en una sesión | **Cualitativa nominal** | Nominal | Es el *"tipo de defecto (estría / burbuja / mancha / costra)"* de U1 p.14: **categoría sin orden** |
| f | Porcentaje de transacciones terminadas en la unidad de tiempo | **Cuantitativa continua** ⚠️ | Razón | Valor numérico **calculado/medido** (puede ser 87,5 %); 0 % = ninguna terminada |
| g | Temperatura ambiente necesaria para el servidor | **Cuantitativa continua** | **Intervalo** ⚠️ | Se **mide** en °C; el 0 °C es arbitrario (U1 p.15-16) |
| h | Cantidad de veces que suena la alarma de sensores | **Cuantitativa discreta** | Razón | Se **cuenta**; 0 = nunca sonó |
| i | Nivel de saturación del servidor | **Cualitativa ordinal** ⚠️ | Ordinal | Equivalente a *"nivel de llenado"* (vacío / semi-lleno / lleno), ordinal para la cátedra (U1 p.14) |

> [!warning] ⚠️ Lecturas que dependen de cómo se registre la variable
> - **f (porcentaje):** el material no trae un ejemplo de porcentaje. Se toma como **continua** porque no se limita a enteros y se calcula/mide con unidad (%); si solo se cuentan transacciones terminadas, esa cuenta sería discreta.
> - **g (temperatura):** se supone **°C** (el ejemplo de la cátedra); en kelvin tendría cero absoluto y sería escala de **razón**.
> - **i (saturación):** si se registra por **categorías** (baja/media/alta) es **ordinal**; si se mide como **porcentaje** sería continua de razón. Se adopta la lectura del ejemplo de la cátedra (*nivel de llenado*).

> [!success] Respuesta
> **a** nominal · **b, c, h** discretas (razón) · **d** continua (razón) · **e** nominal · **f** continua (razón) · **g** continua (intervalo) · **i** ordinal.

---

## ✅ Tabla de respuestas

| Ejercicio | Resultado |
| --- | --- |
| 1 (14 variables) | Nominales: 2, 3, 5 · Ordinales: 4, 7, 14 · Discretas (razón): 8, 13 · Continuas de razón: 6, 10, 11, 12 · Continua de intervalo: 9 · ⚠️ 1 (fecha) |
| 2 (ficha de inventario) | Nominales: Tipo, Folio, Divisa, #Pedimento, Aduana, Referencia, Clave, Descripción, Unidad · Razón: Cantidad, Costo, Importe, T.C. · ⚠️ Fecha (intervalo) · totales 299 y 47 739,80 = sumas de columnas |
| 3 (Central de datos) | a nominal · b, c, h discretas · d, f continuas (razón) · e nominal · g continua (intervalo) · i ordinal |

## 🔗 Relacionado

- Unidad: [[Unidad 1 - Fundamentos de la Estadística/index|Unidad 1]] · [[PYE U1 - Fundamentos de la Estadística (Súper Resumen)]] · [[Preguntas PYE U1]]
- Notas: [[Tipos de variables]] · [[Escalas de medición]] · [[Dato, unidad de análisis y variable]]
- Siguientes TP resueltos: [[TP3 - Teoría de probabilidad (Guía 2025)]] · [[TP4 - Variables aleatorias (Guía 2025)]]
- Material general: [[Formulario PYE]] · [[Guías de ejercicios PYE]] · [[Modelos de examen PYE]]
