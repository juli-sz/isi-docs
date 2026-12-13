---
tags: [pye-u5-6, normal, continuas, tabla-normal]
aliases: [Manejo de la tabla, Casos de manejo de tabla, Búsqueda directa e inversa, Cómo usar la tabla normal, Caso directo, Caso inverso]
---
# 🧭 Manejo de la tabla normal (casos)

*(U5-6 p.16-19 (casos), p.19-21 (aplicaciones) y p.22 (Tabla Nº 1); Apunte 2020 p.115-119; TP8 ej.1-8; Guía TP 2025 TP6.)* Después de estandarizar ([[Variable estandarizada z]]) hay **dos tipos de búsqueda** (p.16):

- **Directa:** se tienen **valores de la variable** y se busca en la tabla **la probabilidad**.
- **Inversa:** se tienen **valores de probabilidad** y se busca **a qué valores** de la variable corresponden.

## Qué tabla usa la cátedra

> [!important] La Tabla Nº 1 da el área entre 0 y z — **no** la acumulada desde −∞
> - La **Tabla Nº 1** ("Áreas bajo la curva Normal Estandarizada", p.22; fuente Fisher y Yates) da **$P(0\le Z\le z)$**, solo para $z\ge0$ (de 0,00 a 3,99), con $z$ al **centésimo**: la **fila** trae el entero y el primer decimal y la **columna** el segundo decimal. Detalle y tabla completa en [[Tabla normal estándar de la cátedra]].
> - Por eso se escribe **$A(z)=P(0\le Z\le z)$** y todo se arma con **simetría** y con las **mitades de 0,50**.
> - **Atención con otros libros o calculadoras:** muchas tablas dan $\Phi(z)=P(Z\le z)$ (acumulada desde $-\infty$). La relación es $\Phi(z)=0{,}5+A(z)$ para $z\ge0$. **No mezclar** las dos convenciones.

**Reglas de base** (todo sale de acá):

1. **Área total = 1**; cada mitad (a izquierda y derecha de 0) vale **0,50**.
2. **Simetría:** $A(-z)=A(z)$ — la tabla no trae negativos: **se usa el valor absoluto**.
3. Las probabilidades **no cambian** si el límite incluye o no el extremo (variable continua).

## Cómo decidir qué operación hacer

```mermaid
flowchart TD
    S["Pedido en términos de z"] --> T{"¿Cuántos límites?"}
    T -->|"Dos: a ≤ Z ≤ b"| D{"Signos de a y b"}
    D -->|"Opuestos (a<0<b)"| SUMA["SUMAR las áreas de<br/>cada lado del 0"]
    D -->|"Iguales (ambos + o ambos −)"| RESTA["RESTAR: área mayor − área menor<br/>(pasar a valor absoluto)"]
    T -->|"Uno: Z ≥ a o Z ≤ a"| U{"¿El área incluye el 0?"}
    U -->|"No: cola lejos del 0"| COLA["0,50 − A(valor absoluto)"]
    U -->|"Sí: cubre el centro"| CENTRO["0,50 + A(valor absoluto)"]
```

## Casos directos (búsqueda directa)

Todos con los números de la presentación (p.16-18; $A(\cdot)$ leído de la Tabla Nº 1).

| # | Se pide | Qué se hace | Cuenta | Resultado |
|:--:|---|---|---|:--:|
| 1 | $P(0\le Z\le1{,}38)$ | **Lectura directa** | $A(1{,}38)$ | $\mathbf{0{,}4162}$ |
| 2 | $P(-1{,}53\le Z\le0)$ | **Simetría**: pasar al lado positivo | $A(1{,}53)$ | $\mathbf{0{,}4370}$ |
| 3 | $P(-2{,}11\le Z\le+2{,}11)$ | Áreas **simétricas**: duplicar | $2\,A(2{,}11)$ | $2\cdot0{,}4826=\mathbf{0{,}9652}$ |
| 4 | $P(-1{,}96\le Z\le+1{,}58)$ | **Sumar** (límites de signo opuesto, no simétricos) | $A(1{,}96)+A(1{,}58)$ | $0{,}4750+0{,}4429=\mathbf{0{,}9179}$ |
| 5 | $P(1{,}29\le Z\le2{,}07)$ | **Restar** (ambos positivos) | $A(2{,}07)-A(1{,}29)$ | $0{,}4808-0{,}4015=\mathbf{0{,}0793}$ |
| 6 | $P(-2{,}21\le Z\le-0{,}95)$ | Pasar a positivos y **restar** | $A(2{,}21)-A(0{,}95)$ | $0{,}4864-0{,}3289=\mathbf{0{,}1575}$ |
| 7 | $P(Z\ge1{,}96)$ | **Cola derecha**: 0,50 menos el área 0-$z$ | $0{,}50-A(1{,}96)$ | $0{,}50-0{,}4750=\mathbf{0{,}025}$ |
| 8 | $P(Z\le-1{,}47)$ | **Cola izquierda** = misma que la derecha por simetría | $0{,}50-A(1{,}47)$ | $0{,}50-0{,}4292=\mathbf{0{,}0708}$ |
| 9 | $P(Z\ge-1{,}37)$ | Área desde $-1{,}37$ a $+\infty$ = **(−1,37 a 0) + 0,50** | $A(1{,}37)+0{,}50$ | $0{,}4147+0{,}50=\mathbf{0{,}9147}$ |

> [!warning] Los dos "espejos" que faltan
> Los casos 8 y 9 tienen su espejo, que la presentación usa en los problemas (p.21):
> - $P(Z\le+a)=0{,}50+A(a)$ → p.21: $P(Z\le2{,}67)=0{,}50+0{,}4962=0{,}9962$.
> - $P(Z\ge+a)=0{,}50-A(a)$ → caso 7; p.20: $P(Z\ge1{,}33)=0{,}50-0{,}4082=0{,}0918$.

**Forma compacta** ($a,b>0$ son los valores **tal como se leen en la tabla**):

| Se pide | Área |
|---|---|
| $P(0\le Z\le a)=P(-a\le Z\le0)$ | $A(a)$ |
| $P(-a\le Z\le a)$ | $2A(a)$ |
| $P(-a\le Z\le b)$ | $A(a)+A(b)$ |
| $P(a\le Z\le b)=P(-b\le Z\le-a)$ con $a<b$ | $A(b)-A(a)$ |
| $P(Z\ge a)=P(Z\le-a)$ | $0{,}50-A(a)$ |
| $P(Z\le a)=P(Z\ge-a)$ | $0{,}50+A(a)$ |

> [!example] Aplicación completa: probabilidad en una normal cualquiera (TP8 ej.1, $\mu=20$, $\sigma=8$)
> - **a)** $12\le X\le28\Rightarrow z=-1;\,+1$ ⟹ $2\cdot0{,}3413=\mathbf{0{,}6826}$.
> - **b)** $8\le X\le12\Rightarrow z=-1{,}5;\,-1$ ⟹ $A(1{,}5)-A(1)=0{,}4332-0{,}3413=\mathbf{0{,}0919}$ (ambos negativos: **restar**).
> - **c)** $X\ge8{,}4\Rightarrow z=-1{,}45$ ⟹ $P(Z\ge-1{,}45)=0{,}4265+0{,}5=\mathbf{0{,}9265}$ (caso 9).
> - **d)** $X\ge30{,}56\Rightarrow z=1{,}32$ ⟹ $0{,}5-0{,}4066=\mathbf{0{,}0934}$ (caso 7).

## Casos inversos (búsqueda inversa)

**Presentación (p.19).** Se busca **en el cuerpo de la tabla** el área y se leen $z$ por fila y columna.

| # | Se pide | Qué pasa | Resultado |
|:--:|---|---|:--:|
| 1 | $z_1$ tal que $P(0\le Z\le z_1)=0{,}4441$ | El valor **está exacto** en la tabla ⟹ lectura directa. Si **no estuviera**: **interpolar** entre los dos que lo encierran o, si no se necesita tanta precisión, **tomar el más cercano** | $z_1=\mathbf{1{,}59}$ |
| 2 | $z_1,z_2$ tales que $P(z_1\le Z\le z_2)=0{,}80$ | **No tiene solución única**: hay **infinitos pares** $(z_1;z_2)$ que encierran 0,80. Solo se resuelve **ampliando la información** (p. ej. pedir que sean simétricos) | sin solución única |
| 3 | $z_1$ tal que $P(-z_1\le Z\le+z_1)=0{,}90$ | **Sí tiene solución única** (intervalo **simétrico**): se reduce al caso 1 con $P(0\le Z\le z_1)=\frac{0{,}90}{2}=0{,}45$ | $z_1=\mathbf{1{,}645}$ |

> [!example] Pregunta de parcial (3er parcial teórico 2021, p.1)
> "En una normal, si $P(-z_1\le z\le+z_2)=0{,}9878$, los valores $z_1$ y $z_2$: a) siempre pueden obtenerse · b) depende de los grados de libertad · c) **pueden obtenerse agregando otros datos** · d) nunca pueden obtenerse". La revisión del intento **no marca la clave**; por el caso 2 (y por el Apunte 2020 p.119: "solo puede resolverse si se amplía la información disponible") la respuesta coherente es **c**. Si se agrega que son **simétricos** ($z_1=z_2$): área $0{,}9878/2=0{,}4939$ ⟹ $z\approx2{,}5$ (entre $2{,}50\ [0{,}4938]$ y $2{,}51\ [0{,}4940]$).

> [!tip] Si el área cae **entre** dos valores de la tabla
> $0{,}45$ no está exacto: $A(1{,}64)=0{,}4495$ y $A(1{,}65)=0{,}4505$. Se **promedian** los dos segundos decimales ⟹ $z=1{,}645$ ("Para resolver ejercicios", TP.8).

**Casos con una sola cola** (los que se usan en TP, p.20 y TP8). Se pasa siempre a **un área entre 0 y $z$**:

| Dato | Área 0-z | Signo de $z$ | Ejemplo con los números del material |
|---|:--:|:--:|---|
| $P(Z\le z_0)=p$ con $p<0{,}5$ | $0{,}5-p$ | **negativo** | **Correas** (p.20): $p=0{,}05\Rightarrow$ área 0,45 ⟹ $z_0=\mathbf{-1{,}645}$ ⟹ $x_0=1800-1{,}645\cdot150\approx1553$ h |
| $P(Z\le z_0)=p$ con $p>0{,}5$ | $p-0{,}5$ | **positivo** | TP8 ej.4 (versión "95 % inferior"): $p=0{,}95$ ⟹ área 0,45 ⟹ $z=+1{,}645$ |
| $P(Z\ge k)=p$ con $p>0{,}5$ | $p-0{,}5$ | **negativo** | TP8 ej.5d: $p=0{,}95$ ⟹ área 0,45 ⟹ $k=-1{,}65$ ⟹ $h=16{,}28-1{,}65\cdot0{,}12\approx16{,}08$. TP8 ej.6b: $p=0{,}90$ ⟹ área 0,40 ⟹ $k=-1{,}28$ ⟹ $h=40-1{,}28\cdot2{,}5=36{,}8$ |
| $P(Z\ge k)=p$ con $p<0{,}5$ | $0{,}5-p$ | **positivo** | $p=0{,}10$ ⟹ área 0,40 ⟹ $k=+1{,}28$ (Parcial 3ro 2020 p.8: $x=1{,}28\cdot12+210\approx225$ g) |
| $P(-z\le Z\le z)=\gamma$ | $\gamma/2$ | $\pm$ | $\gamma=0{,}90\to1{,}645$ · $\gamma=0{,}95\to1{,}96$ · $\gamma=0{,}99\to2{,}58$ |

Una vez hallado $z$, se **desestandariza**: $x=\mu+z\,\sigma$ ([[Variable estandarizada z]]).

> [!warning] ⚠️ Una misma consigna, dos lecturas (TP8 ej.4)
> **TP 2020:** "alcance frontal que separa al **95 % superior** del resto" → la resolución de la carpeta plantea $P(X\ge h)=0{,}95\Rightarrow z=-1{,}645\Rightarrow h=27-1{,}645\cdot1{,}3=\mathbf{24{,}86}$ pulg. (aunque su primer renglón escribe $P(X\le h)=0{,}95$, que sería $+1{,}645$: **inconsistente**).
> **Guía 2025 TP6 ej.9:** "separa al **95 % inferior** del 5 % superior" → $P(X\le h)=0{,}95\Rightarrow z=+1{,}645\Rightarrow h=27+1{,}645\cdot1{,}3\approx\mathbf{29{,}14}$ pulg.
> **Siempre** hay que **dibujar la campana** y decidir de qué lado queda el 95 %.

## Valores críticos importantes (p.19)

| Probabilidad central | $z$ (presentación) | Con la tabla |
|:--:|:--:|---|
| $P(-1{,}65\le Z\le+1{,}65)=0{,}90$ | $\mathbf{1{,}65}$ | área 0,45 ⟹ entre $1{,}64\ (0{,}4495)$ y $1{,}65\ (0{,}4505)$: $\approx1{,}645$ |
| $P(-1{,}96\le Z\le+1{,}96)=0{,}95$ | $\mathbf{1{,}96}$ | $A(1{,}96)=0{,}4750$ (exacto) |
| $P(-2{,}58\le Z\le+2{,}58)=0{,}99$ | $\mathbf{2{,}58}$ | área 0,495 ⟹ entre $2{,}57\ (0{,}4949)$ y $2{,}58\ (0{,}4951)$: $\approx2{,}575$ |

Estos tres valores son la base del **intervalo de confianza** de la Unidad 8 (nivel de confianza 90 %, 95 %, 99 %).

> [!info] Se aceptan ambas formas
> La presentación escribe $1{,}65$ y $2{,}58$ (redondeados); las guías usan $1{,}645$ y $2{,}575$ (interpolados). Para un examen conviene **indicar cuál se usa**.

## Errores típicos

- Buscar **valores negativos** en la tabla: no existen ⟹ usar $\lvert z\rvert$ y la simetría.
- **Restar** cuando los límites tienen **signo opuesto** (hay que **sumar**) o **sumar** cuando tienen el **mismo signo** (hay que **restar**).
- Olvidar la mitad **0,50** en las **colas** y en los "$\ge$ negativo" / "$\le$ positivo".
- Tomar el **área de tabla como si fuera acumulada**: la tabla de la cátedra es de **0 a $z$**.
- No **dibujar** la campana: en los casos inversos es la única forma de ubicar el signo de $z$.
- No pasar la **varianza a desvío** (raíz) antes de estandarizar.

## 🔗 Relacionado
[[Tabla normal estándar de la cátedra]] · [[Variable estandarizada z]] · [[Distribución normal]] · [[Problema integrador de distribuciones]]
