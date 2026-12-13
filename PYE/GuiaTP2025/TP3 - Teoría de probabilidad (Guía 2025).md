---
title: TP3 — Teoría de probabilidad (Guía 2025)
description: Resolución del TP3 de la Guía de TP ISI 2025 de PYE. Definición frecuencial, regla de la adición, regla de la multiplicación (con y sin orden, con y sin reposición), probabilidad condicional, probabilidad total, Bayes y tablas de contingencia.
tags: [pye, guia-tp-2025, pye-u3]
aliases: [TP3 2025, Guía 2025 TP3, Resolución TP3 PYE 2025]
---

# 📝 TP3 — Teoría de probabilidad (Guía 2025)

*(Guía TP ISI 2025, págs. 17-20 · teoría: [[U3 Probabilidades.pdf|U3]] y [[Unidad 3.pdf|apunte del campus 2025, Unidad 3 (Garber)]] · apuntes: [[Unidad 3 - Teoría de la probabilidad/index|Unidad 3]])*

> [!info] Cómo está resuelto
> - **Fuentes de la cátedra:** el recuadro de fórmulas de la propia guía (pág. 17), la presentación U3 (adición p.11; multiplicación p.13; probabilidad total p.15; Bayes p.17) y el apunte Garber del campus (§2.1.d a §2.1.j). **No se usa ningún método que no figure ahí.**
> - **Redondeo:** probabilidades con **4 decimales** (la U3 usa 3, p. ej. $0{,}221$ y $0{,}474$). Los cálculos se verificaron con Python; los valores se presentan como fracción y decimal.
> - **Excluido:** el *Problema integrador (Unidad 1 y 2)* de la pág. 21 (lo resuelve el TP2).
> - Leyenda: ✔️ resuelto · 🔧 se explica el método (falta dato/figura) · ⚠️ a confirmar con la cátedra.

## Resumen de fórmulas de la cátedra

| Regla | Fórmula | Fuente |
| --- | --- | --- |
| Definición clásica / frecuencial | $P(A)=\dfrac{h}{n}$, con $0\le h\le n$, $n>0$, $0\le P(A)\le1$ | guía pág. 17; U3 p.6-7 |
| Complemento | $P(\bar A)=1-P(A)$ | U3 p.9 |
| **Adición** (compatibles) | $P(A\ \text{o}\ B)=P(A)+P(B)-P(A\ \text{y}\ B)$ | guía pág. 17; U3 p.11 |
| Adición (excluyentes) | $P(A\ \text{o}\ B)=P(A)+P(B)$ | guía pág. 17; U3 p.11 |
| **Multiplicación independientes** (orden fijo) | $P(A_1\ \text{y}\ B_2)=P(A_1)\,P(B_2)$ | U3 p.13 |
| Multiplicación independientes (**sin orden**) | $P(A\ \text{y}\ B)=P(A_1)P(B_2)+P(B_1)P(A_2)$ | U3 p.13; Garber §2.1.g |
| **Multiplicación condicionales** (orden fijo) | $P(A_1\ \text{y}\ B_2)=P(A_1)\,P(B_2/A_1)$ | U3 p.13 |
| Multiplicación condicionales (**sin orden**) | $P(A\ \text{y}\ B)=P(A_1)P(B_2/A_1)+P(B_1)P(A_2/B_1)$ | U3 p.13 |
| **Probabilidad condicional** | $P(A/B)=\dfrac{P(A\ \text{y}\ B)}{P(B)}$ | guía pág. 17 |
| **Probabilidad total** | $P(A)=\sum_i P(A/E_i)\,P(E_i)$ | U3 p.15; Garber §2.1.i |
| **Bayes** | $P(E_i/A)=\dfrac{P(A/E_i)\,P(E_i)}{\sum_j P(A/E_j)\,P(E_j)}$ | U3 p.17; Garber §2.1.j |
| Regla práctica | **con reposición → independientes**; **sin reposición → condicionales** | U3 p.10 |

Detalle en las notas: [[Definiciones de probabilidad]] · [[Eventos y operaciones entre eventos]] · [[Tipos de eventos]] · [[Regla de la adición]] · [[Regla de la multiplicación]] · [[Probabilidad condicional e independencia]] · [[Probabilidad total]] · [[Teorema de Bayes]].

---

## Ejercicio 1 — Gestión de incidentes críticos 🔧 ⚠️ (el enunciado omite dos datos)

**Datos del enunciado (pág. 17).** Inventario de incidentes críticos de la última semana:

| Componente afectado | Parche Urgente (PU) | Restauración de Servicio Crítica (RSC) |
| --- | :-: | :-: |
| Servidores de Aplicaciones (SA) | 35 | 28 |
| Módulos de Adquisición de Datos (MAD) | — | 40 |
| Sensores Virtuales/Lógicos (SV) | **no figura** | **no figura** |

> [!warning] ⚠️ Faltan datos en la guía
> Las dos últimas líneas del enunciado («Fallas en Sensores Virtuales/Lógicos que requieren PU / RSC») **no traen la cantidad** (en el PDF se lee tal cual: sin número). **No se inventan valores**: se resuelve con las incógnitas $s$ = cantidad de SV con PU y $r$ = cantidad de SV con RSC. Con los números que informe el docente basta reemplazar. **Consulta para el docente:** ¿cuántos sensores con PU y con RSC?

**Resolución.** Total de incidentes: $N=35+28+40+s+r=103+s+r$. Se usa la definición clásica $P=h/n$ (guía pág. 17) y las reglas de adición y multiplicación.

- Totales por categoría: **SA** $=63$ · **MAD** $=40$ · **SV** $=s+r$ · **PU** $=35+s$ · **RSC** $=28+40+r=68+r$.

*Con reposición* (el incidente vuelve al inventario ⇒ **sucesos independientes**, U3 p.10):

a) **Requiera RSC:** $P(\text{RSC})=\dfrac{68+r}{103+s+r}$.

b) **Sea falla en MAD:** $P(\text{MAD})=\dfrac{40}{103+s+r}$.

c) **SA o SV:** son **excluyentes** (un incidente afecta un solo componente) ⇒ adición simple:
$P(\text{SA o SV})=\dfrac{63}{N}+\dfrac{s+r}{N}=\dfrac{63+s+r}{103+s+r}$ (equivale a $1-P(\text{MAD})$).

d) **Dos con reposición, ambos SV:** independientes ⇒
$P(\text{SV}_1\ \text{y}\ \text{SV}_2)=\dfrac{s+r}{N}\cdot\dfrac{s+r}{N}=\left(\dfrac{s+r}{103+s+r}\right)^2$.

*Renglón sin letra* («Un incidente requiera PU o RSC» — ver nota): PU y RSC son **excluyentes** y **todas** las categorías del inventario son una u otra, así que $P(\text{PU o RSC})=\dfrac{35+s}{N}+\dfrac{68+r}{N}=\dfrac{103+s+r}{N}=1$ (**evento seguro**).

*Sin reposición* (**sucesos condicionales**, el universo cambia: $N\to N-1$):

e) **Ambos SV:** $P(\text{SV}_1\ \text{y}\ \text{SV}_2)=P(\text{SV}_1)\,P(\text{SV}_2/\text{SV}_1)=\dfrac{s+r}{N}\cdot\dfrac{s+r-1}{N-1}$.

f) **Uno PU y el otro RSC (sin orden):** regla de multiplicación condicional **sin orden fijo**:
$$P=P(\text{PU}_1)\,P(\text{RSC}_2/\text{PU}_1)+P(\text{RSC}_1)\,P(\text{PU}_2/\text{RSC}_1)=\frac{35+s}{N}\cdot\frac{68+r}{N-1}+\frac{68+r}{N}\cdot\frac{35+s}{N-1}=\frac{2\,(35+s)(68+r)}{N\,(N-1)}$$

*(Las fórmulas e y f se comprobaron por enumeración exhaustiva con valores de prueba para $s$ y $r$; esos valores no se usan en la respuesta.)*

> [!warning] ⚠️ Lecturas a confirmar
> - **Incisos a, b, c:** la guía dice «se seleccionan **dos** incidentes con reposición… calcula la probabilidad de que: a) *Requiera* RSC…» (singular). Se interpretó como la probabilidad **de un incidente**; si se pidiera «**ambos** requieran RSC», sería el cuadrado de a (independencia).
> - **Renglón sin letra** (fin de la pág. 17, «Un incidente requiera Parche Urgente (PU) o Restauración de Servicio Crítica (RSC»): quedó **cortado** y sin inciso. Se resolvió como inciso suelto con paréntesis sin cerrar.

> [!success] Respuesta (en función de $s$ y $r$; $N=103+s+r$)
> a) $\dfrac{68+r}{N}$ · b) $\dfrac{40}{N}$ · c) $\dfrac{63+s+r}{N}$ · d) $\left(\dfrac{s+r}{N}\right)^2$ · (PU o RSC) $=1$ · e) $\dfrac{(s+r)(s+r-1)}{N(N-1)}$ · f) $\dfrac{2(35+s)(68+r)}{N(N-1)}$.

---

## Ejercicio 2 — ¡Se pronostica un buen proceso! ✔️ ⚠️ (tabla del TP2 ej. 6)

**Datos** (caso II, problema 6 de la guía 2, pág. 8): *throughput* (transacciones/seg), 6 clases de amplitud 5:

| Clase | $x_i$ (marca) | $f_i$ **sin cambios** (antes) | $f_i$ **con cambios** (después) |
| --- | :-: | :-: | :-: |
| 30-35 | 32,5 | 3 | 1 |
| 35-40 | 37,5 | 5 | 3 |
| 40-45 | 42,5 | 8 | 6 |
| 45-50 | 47,5 | **14** (modal) | 10 |
| 50-55 | 52,5 | 12 | **14** (modal) |
| 55-60 | 57,5 | 5 | 9 |
| **Total** | | **47** | **43** |

> [!warning] ⚠️ El texto dice 50 mediciones, la tabla suma 47 y 43
> La guía afirma «50 mediciones antes» y «otras 50 después», pero las frecuencias de la tabla suman **47** y **43**. Se trabaja con los **totales de la tabla** ($n_A=47$, $n_D=43$). **Consulta para el docente:** ¿hay frecuencias mal copiadas?

**Convención de clases** (continuas, $VL=LI$; *Para resolver ejercicios*, TP1): cada clase incluye el límite inferior y no el superior ($[40;45)$…). Por eso «menos de 45» = las tres primeras clases y «más de 45» = las tres últimas.

a) **P(menos de 45 transacciones/seg) con cambios.** Casos favorables: $1+3+6=10$ de $43$:
$$P=\frac{10}{43}=0{,}2326$$

b) **Sin cambios, 2 segundos sin reposición, ambos con más de 45.** Favorables al comienzo: $14+12+5=31$ de $47$; **condicional** (sin reposición):
$$P(A_1\ \text{y}\ A_2)=P(A_1)\,P(A_2/A_1)=\frac{31}{47}\cdot\frac{30}{46}=\frac{465}{1081}=0{,}4302$$

c) **Un segundo al azar «de cualquier muestra» dentro de **su** clase modal.** Se toma un segundo entre los $47+43=90$ registrados; $E_1$ = «es de la muestra sin cambios» ($47/90$) y $E_2$ = «es de la muestra con cambios» ($43/90$). Clase modal: $[45;50)$ en $E_1$ ($f=14$) y $[50;55)$ en $E_2$ ($f=14$). **Probabilidad total** (U3 p.15):
$$P(M)=P(M/E_1)P(E_1)+P(M/E_2)P(E_2)=\frac{14}{47}\cdot\frac{47}{90}+\frac{14}{43}\cdot\frac{43}{90}=\frac{28}{90}=0{,}3111$$

**Con cambios** (para d y e): media y varianza con las fórmulas de la guía/U2 (marcas de clase $x_i$, varianza dividida por $n$, U2 p.19):
$$\bar{x}=\frac{\sum x_i f_i}{n}=\frac{2127{,}5}{43}=49{,}48\qquad S^2=\frac{\sum (x_i-\bar{x})^2 f_i}{n}=40{,}86\qquad S=\sqrt{40{,}86}=6{,}39$$
Los extremos son $\bar{x}-S=43{,}08$ y $\bar{x}+S=55{,}87$. Frecuencias acumuladas $F_i$ (–): $1,\ 4,\ 10,\ 20,\ 34,\ 43$. Dentro de cada clase se reparte la frecuencia **uniformemente** (la misma hipótesis de la fórmula de la mediana para datos agrupados).

d) **Entre la media y $\bar x+S$** ($49{,}48$ a $55{,}87$):
- clase $[45;50)$: parte desde $49{,}48$ hasta $50$ ⇒ $\frac{50-49{,}48}{5}\cdot10=1{,}05$ casos;
- clase $[50;55)$ completa: $14$ casos;
- clase $[55;60)$: parte hasta $55{,}87$ ⇒ $\frac{55{,}87-55}{5}\cdot9=1{,}56$ casos.

$$P(\bar{x}\le X\le \bar{x}+S)=\frac{1{,}05+14+1{,}56}{43}=\frac{16{,}61}{43}=0{,}3863$$

e) **Entre $\bar x-S$ y la media** ($43{,}08$ a $49{,}48$):
- clase $[40;45)$: desde $43{,}08$ hasta $45$ ⇒ $\frac{45-43{,}08}{5}\cdot6=2{,}30$ casos;
- clase $[45;50)$: desde $45$ hasta $49{,}48$ ⇒ $\frac{49{,}48-45}{5}\cdot10=8{,}95$ casos.

$$P(\bar{x}-S\le X\le \bar{x})=\frac{2{,}30+8{,}95}{43}=\frac{11{,}25}{43}=0{,}2617$$

> [!warning] ⚠️ Cómo obtener probabilidades de intervalos que cortan una clase
> El material de la cátedra **no indica** cómo calcular la probabilidad de un intervalo cuyos extremos no coinciden con límites de clase. Se aplicó la **interpolación lineal dentro de la clase** (la misma que usa la fórmula de la mediana agrupada de la cátedra). Si el docente prefiere otro criterio (p. ej. sumar solo las clases cuya marca cae dentro del intervalo), el resultado cambia. Además, la media y el desvío salen de las **marcas de clase** (valores aproximados).

f) **Condicional:** con cambios, dado que $X<45$, ¿pertenece a la 1.ª clase? La clase 30-35 está incluida en «$<45$», así que $P(\text{1.ª clase y}<45)=P(\text{1.ª clase})=\frac{1}{43}$ y
$$P(\text{1.ª clase}/X<45)=\frac{P(\text{1.ª clase y }X<45)}{P(X<45)}=\frac{1/43}{10/43}=\frac{1}{10}=0{,}1000$$
(en tabla de contingencia: $1$ de los $10$ casos con $X<45$).

g) **Un segundo de cada muestra; solo uno con 40 o más.** «40 o más» = clases desde $[40;45)$: sin cambios $8+14+12+5=39$ de $47$; con cambios $6+10+14+9=39$ de $43$. Son **independientes** (muestras distintas) y se pide «solo uno» ⇒ multiplicación **sin orden fijo**: (A sí y D no) o (A no y D sí):
$$P=\frac{39}{47}\cdot\frac{4}{43}+\frac{8}{47}\cdot\frac{39}{43}=\frac{156+312}{2021}=\frac{468}{2021}=0{,}2316$$

> [!warning] ⚠️ Lectura del inciso c
> «De cualquier muestra… dentro de la clase modal **de su** muestra» se leyó como: se elige al azar un segundo del conjunto de las **dos muestras juntas** (90 registros) y se pide que caiga en la clase modal de la muestra a la que pertenece. Es lo que resuelve la probabilidad total.

> [!success] Respuesta
> a) $\dfrac{10}{43}=0{,}2326$ · b) $\dfrac{465}{1081}=0{,}4302$ · c) $\dfrac{28}{90}=0{,}3111$ · d) $0{,}3863$ · e) $0{,}2617$ · f) $0{,}1000$ · g) $\dfrac{468}{2021}=0{,}2316$.

---

## Ejercicio 3 — Eficiencia del sistema de gestión de lotes ✔️

**Datos (pág. 18).** $P(I)=0{,}83$ (lote programado a tiempo; el texto lo llama evento $P$ en una línea y $I$ en otra), $P(C)=0{,}82$ (registro con integridad de datos; el texto lo llama $D$ y $C$), $P(I\cap C)=0{,}78$.

a) **Integridad dado programado a tiempo**, con la fórmula de la guía:
$$P(C/I)=\frac{P(I\ \text{y}\ C)}{P(I)}=\frac{0{,}78}{0{,}83}=0{,}9398$$

b) **Programado a tiempo dado que cumplió integridad:**
$$P(I/C)=\frac{P(I\ \text{y}\ C)}{P(C)}=\frac{0{,}78}{0{,}82}=0{,}9512$$

c) **Integridad dado que NO fue programado a tiempo.** $\bar I$ = «no programado a tiempo»: $P(\bar I)=1-0{,}83=0{,}17$. Como $I$ e $\bar I$ forman un sistema completo, por **probabilidad total** (Garber §2.1.i): $P(C)=P(C/I)P(I)+P(C/\bar I)P(\bar I)$, o sea $P(C\ \text{y}\ \bar I)=P(C)-P(C\ \text{y}\ I)=0{,}82-0{,}78=0{,}04$. Luego:
$$P(C/\bar I)=\frac{P(C\ \text{y}\ \bar I)}{P(\bar I)}=\frac{0{,}04}{0{,}17}=0{,}2353$$

*Observación:* $P(C/I)=0{,}94\ne P(C)=0{,}82$ ⇒ los eventos **no son independientes** (estar programado a tiempo aumenta la chance de integridad).

> [!success] Respuesta
> a) $0{,}9398\approx0{,}94$ · b) $0{,}9512\approx0{,}95$ · c) $\dfrac{0{,}04}{0{,}17}=0{,}2353$.

---

## Ejercicio 4 — Calidad de registros de lotes (tabla de contingencia) ✔️ ⚠️ (inciso d)

**Datos (págs. 18-19).** 1000 registros auditados; filas = **completitud**, columnas = **consistencia** (la tabla del PDF conserva los rótulos «Longitud» y «Diámetro» de otro enunciado; se leyó Longitud ≙ completitud y Diámetro ≙ consistencia):

| Completitud \ Consistencia | Errónea | Correcta | Inconsistente | **Total** |
| --- | :-: | :-: | :-: | :-: |
| **Incompleta** | 10 | 3 | 5 | **18** |
| **Correcta** | 38 | 900 | 4 | **942** |
| **Excesiva** | 2 | 25 | 13 | **40** |
| **Total** | **50** | **928** | **22** | **1000** |

Se usa la definición clásica ($h/n$, con $n=1000$) y, para los condicionales, $P(A/B)=P(A\ \text{y}\ B)/P(B)$, que en una tabla es **celda ÷ total de la fila o columna de la condición** (U3 p.10).

a) $P(\text{Incompleta})=\dfrac{18}{1000}=0{,}0180$.

b) $P(\text{Inconsistente})=\dfrac{22}{1000}=0{,}0220$.

c) **Incompleta o Inconsistente** (compatibles; intersección $=5$):
$$P=\frac{18}{1000}+\frac{22}{1000}-\frac{5}{1000}=\frac{35}{1000}=0{,}0350$$

d) **Incompleta o su completitud Correcta.** Ambos eventos son valores de la **misma** variable (completitud), por lo tanto **excluyentes**:
$$P=\frac{18}{1000}+\frac{942}{1000}=\frac{960}{1000}=0{,}9600$$

e) **Consistencia Correcta dado que la completitud es Excesiva:** $P=\dfrac{25}{40}=0{,}6250$ (celda ÷ total de la fila «Excesiva»).

f) **Completitud Excesiva dado que la consistencia es Errónea:** $P=\dfrac{2}{50}=0{,}0400$ (celda ÷ total de la columna «Errónea»).

> [!warning] ⚠️ Inciso d
> Tal como está redactado («Incompleto **o su Completitud** esté Correcta») ambos eventos son de la misma variable. Si la intención fuera «Incompleto **o su Consistencia** correcta», la cuenta (compatibles) sería $\frac{18+928-3}{1000}=\frac{943}{1000}=0{,}9430$. Se respondió la lectura literal. **Consulta para el docente.**

> [!success] Respuesta
> a) $0{,}018$ · b) $0{,}022$ · c) $0{,}035$ · d) $0{,}960$ (⚠️) · e) $0{,}625$ · f) $0{,}04$.

---

## Ejercicio 5 — Reutilización de módulos de software ✔️

**Datos (pág. 19).** $N=120$ módulos; $A$ = arquitectura robusta ($45$); $B$ = refactorización/documentación exitosa ($35$); $A\cap B$ = $18$.

a) **$A$ o $B$** (compatibles, adición):
$$P(A\ \text{o}\ B)=\frac{45}{120}+\frac{35}{120}-\frac{18}{120}=\frac{62}{120}=0{,}5167$$

b) **Solo una de las dos** (no ambas): sin ambas, $A$ sola $=45-18=27$ y $B$ sola $=35-18=17$ (excluyentes entre sí):
$$P=\frac{27}{120}+\frac{17}{120}=\frac{44}{120}=0{,}3667$$
(equivale a $P(A)+P(B)-2\,P(A\ \text{y}\ B)=\frac{45+35-36}{120}$).

c) **$B$ dado $A$:**
$$P(B/A)=\frac{P(A\ \text{y}\ B)}{P(A)}=\frac{18/120}{45/120}=\frac{18}{45}=0{,}4000$$

> [!success] Respuesta
> a) $0{,}5167$ · b) $0{,}3667$ · c) $0{,}4$.

---

## Ejercicio 6 — Errores en registros de lotes (tipos A y B) ✔️

**Datos (págs. 19-20).** $P(E_A)=0{,}04$ (el registro de tipo A tiene errores), $P(E_B)=0{,}035$; se eligen un A y un B **en forma independiente** ⇒ multiplicación de independientes (U3 p.13).

a) **Ambos con errores:** $P(E_A\ \text{y}\ E_B)=0{,}04\times0{,}035=0{,}0014$.

b) **Ninguno con errores:** $P(\bar E_A\ \text{y}\ \bar E_B)=(1-0{,}04)(1-0{,}035)=0{,}96\times0{,}965=0{,}9264$.

c) **A con errores y B no:** $P(E_A\ \text{y}\ \bar E_B)=0{,}04\times0{,}965=0{,}0386$.

d) **Al menos uno con errores:** por complemento (U3 p.14: más eficiente que sumar):
$$P=1-P(\text{ninguno})=1-0{,}9264=0{,}0736$$
*Control por la regla de la adición (compatibles):* $0{,}04+0{,}035-0{,}0014=0{,}0736$ ✔️.

> [!success] Respuesta
> a) $0{,}0014$ · b) $0{,}9264$ · c) $0{,}0386$ · d) $0{,}0736$.

---

## Ejercicio 7 — ¿De dónde salió la falla? (probabilidad total) ✔️

**Datos (pág. 20).** Máquinas $M_1,M_2,M_3$ (sistema completo de causas): $P(M_1)=0{,}30$, $P(M_2)=0{,}45$, $P(M_3)=0{,}25$. Defectuosas ($D$): $P(D/M_1)=0{,}02$, $P(D/M_2)=0{,}03$, $P(D/M_3)=0{,}02$.

**Probabilidad total** (U3 p.15):
$$P(D)=\sum_i P(D/M_i)P(M_i)=0{,}02\cdot0{,}30+0{,}03\cdot0{,}45+0{,}02\cdot0{,}25=0{,}0060+0{,}0135+0{,}0050=0{,}0245$$

> [!success] Respuesta
> $P(\text{defectuosa})=0{,}0245$ (2,45 %).

---

## Ejercicio 8 — ¡Tenemos una piel defectuosa! (Bayes) ✔️

Con los datos del ej. 7, **Bayes** (U3 p.17; el denominador es $P(D)=0{,}0245$):
$$P(M_3/D)=\frac{P(D/M_3)\,P(M_3)}{P(D)}=\frac{0{,}02\times0{,}25}{0{,}0245}=\frac{0{,}0050}{0{,}0245}=0{,}2041$$

*(Verificación de la cátedra: las tres posteriores suman 1: $\frac{0{,}0060}{0{,}0245}+\frac{0{,}0135}{0{,}0245}+\frac{0{,}0050}{0{,}0245}=0{,}2449+0{,}5510+0{,}2041=1$ ✔️.)*

> [!success] Respuesta
> $P(M_3/D)=0{,}2041$ (≈ 20,4 %). Aunque $M_3$ procesa el 25 % de las pieles, genera el 20,4 % de las defectuosas.

---

## Ejercicio 9 — Sistema con dos componentes (complementario) ✔️

**Datos (pág. 20).** $P(\text{A falla})=0{,}08$, $P(\text{B falla})=0{,}05$; independientes; el sistema funciona si **ambos** funcionan.

Complemento: $P(\text{A funciona})=0{,}92$, $P(\text{B funciona})=0{,}95$. Multiplicación de independientes:
$$P(\text{sistema funciona})=0{,}92\times0{,}95=0{,}8740$$

> [!success] Respuesta
> $0{,}874$.

---

## Ejercicio 10 — Vehículo con dos motores (complementario) ✔️

**Datos.** El componente motor falla **solo si fallan ambos**: $P(\text{principal falla})=0{,}05$, $P(\text{auxiliar falla})=0{,}10$, independientes:
$$P(\text{falla el componente})=P(F_P\ \text{y}\ F_A)=0{,}05\times0{,}10=0{,}0050$$

> [!success] Respuesta
> $0{,}005$ (0,5 %).

---

## Ejercicio 11 — Tres planos analíticos (Bayes, complementario) ✔️

**Datos.** $P(P_1)=0{,}30$, $P(P_2)=0{,}20$, $P(P_3)=0{,}50$; $P(D/P_1)=0{,}01$, $P(D/P_2)=0{,}03$, $P(D/P_3)=0{,}02$.

**Probabilidad total (denominador de Bayes):**
$$P(D)=0{,}01\cdot0{,}30+0{,}03\cdot0{,}20+0{,}02\cdot0{,}50=0{,}003+0{,}006+0{,}010=0{,}0190$$

**Bayes:**
$$P(P_1/D)=\frac{0{,}003}{0{,}019}=0{,}1579\qquad P(P_2/D)=\frac{0{,}006}{0{,}019}=0{,}3158\qquad P(P_3/D)=\frac{0{,}010}{0{,}019}=0{,}5263$$
(suman $1{,}0000$ ✔️).

> [!success] Respuesta
> El plano más probable es el **3** ($P(P_3/D)=0{,}5263$), a pesar de ser el que tiene una tasa de defectos intermedia, porque se usa en el 50 % de los productos.

---

## Ejercicio 12 — Explosión en un tanque de GNL (Bayes, complementario) ✔️

**Datos.** Causas (a priori) y probabilidad de explosión dada cada causa:

| Causa $E_i$ | $P(E_i)$ | $P(\text{explosión}/E_i)$ | Producto |
| --- | :-: | :-: | :-: |
| Electricidad estática | 0,30 | 0,25 | 0,0750 |
| Mal funcionamiento del equipo eléctrico | 0,40 | 0,20 | 0,0800 |
| Llama abierta con vapor | 0,15 | 0,40 | 0,0600 |
| Acción intencional (sabotaje) | 0,15 | 0,75 | 0,1125 |
| **Total** | **1,00** | | **0,3275** |

**Probabilidad total:** $P(\text{explosión})=0{,}3275$. **Bayes** ($P(E_i/\text{explosión})=\text{producto}/0{,}3275$):
$$\frac{0{,}0750}{0{,}3275}=0{,}2290\quad;\quad\frac{0{,}0800}{0{,}3275}=0{,}2443\quad;\quad\frac{0{,}0600}{0{,}3275}=0{,}1832\quad;\quad\frac{0{,}1125}{0{,}3275}=0{,}3435$$
(suman $1{,}0000$ ✔️).

> [!success] Respuesta
> La causa más probable es la **acción intencional (sabotaje industrial)**, con $0{,}3435$ (34,35 %), aunque a priori era de las menos probables ($0{,}15$): la verosimilitud $0{,}75$ pesa más.

---

## ✅ Tabla de respuestas

| Ejercicio | Resultado | Estado |
| --- | --- | :-: |
| 1 a-f | En función de $s,r$ (no figuran en la guía): $\frac{68+r}{N}$, $\frac{40}{N}$, $\frac{63+s+r}{N}$, $\left(\frac{s+r}{N}\right)^2$, $\frac{(s+r)(s+r-1)}{N(N-1)}$, $\frac{2(35+s)(68+r)}{N(N-1)}$ con $N=103+s+r$ | 🔧 ⚠️ |
| 2 a-g | $0{,}2326$ · $0{,}4302$ · $0{,}3111$ · $0{,}3863$ · $0{,}2617$ · $0{,}1000$ · $0{,}2316$ | ✔️ ⚠️ |
| 3 a-c | $0{,}9398$ · $0{,}9512$ · $0{,}2353$ | ✔️ |
| 4 a-f | $0{,}018$ · $0{,}022$ · $0{,}035$ · $0{,}960$ · $0{,}625$ · $0{,}04$ | ✔️ ⚠️ (d) |
| 5 a-c | $0{,}5167$ · $0{,}3667$ · $0{,}4$ | ✔️ |
| 6 a-d | $0{,}0014$ · $0{,}9264$ · $0{,}0386$ · $0{,}0736$ | ✔️ |
| 7 | $0{,}0245$ | ✔️ |
| 8 | $0{,}2041$ | ✔️ |
| 9 | $0{,}874$ | ✔️ |
| 10 | $0{,}005$ | ✔️ |
| 11 | $P_1=0{,}1579$; $P_2=0{,}3158$; $P_3=0{,}5263$ ⇒ **plano 3** | ✔️ |
| 12 | $0{,}2290$ · $0{,}2443$ · $0{,}1832$ · $0{,}3435$ ⇒ **acción intencional** | ✔️ |

## 🔗 Relacionado

- Unidad: [[Unidad 3 - Teoría de la probabilidad/index|Unidad 3]] · [[PYE U3 - Teoría de la probabilidad (Súper Resumen)]] · [[Preguntas PYE U3]]
- Para la tabla del ej. 2 (media, varianza y frecuencias acumuladas): [[Distribución de frecuencias]] · [[Frecuencias acumuladas]] · [[Media, mediana y moda]]
- TP anterior y siguiente: [[TP1 - Los métodos estadísticos (Guía 2025)]] · [[TP4 - Variables aleatorias (Guía 2025)]]
- Material general: [[Formulario PYE]] · [[Guías de ejercicios PYE]] · [[Modelos de examen PYE]]
