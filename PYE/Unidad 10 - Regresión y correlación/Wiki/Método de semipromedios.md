---
tags: [pye-u10, regresion, semipromedios]
aliases: [Semipromedios, Método de los semipromedios, Recta por semipromedios]
---
# ✂️ Método de semipromedios

*(U10 p.10-11.)*

## Para qué sirve

Es un método **fácil y rápido** que da la ecuación de **una** de las rectas que relacionan las variables, **pero no la que hace mínimos los errores** (esa es la de [[Método de mínimos cuadrados]]). Sirve como estimación inicial o de control.

## Procedimiento (p.10)

1. **Ordenar** los $n$ pares $(X_i;Y_i)$ en forma **creciente según $X$** (no se ordenan ambas variables por separado: son pares ordenados).
2. **Dividir** en **dos subgrupos de tamaño $j=n/2$** (sin dificultad si $n$ es **par**).
3. Si **$n$ es impar**, dos criterios:
   - **desechar el valor central** y trabajar con los $n-1$ restantes; o
   - **incorporar el valor central a ambos subgrupos** (al de su izquierda y al de su derecha).
4. Calcular los **promedios de $x$ e $y$ de cada grupo** → dos puntos $(\bar x_1,\bar y_1)$ y $(\bar x_2,\bar y_2)$.
5. Hallar la **recta que pasa por esos dos puntos**:

$$\frac{y-\bar y_1}{\bar y_2-\bar y_1}=\frac{x-\bar x_1}{\bar x_2-\bar x_1}\qquad\Longrightarrow\qquad b=\frac{\bar y_2-\bar y_1}{\bar x_2-\bar x_1},\quad a=\bar y_1-b\,\bar x_1$$

## Ejemplo: viscosidad vs concentración (p.11)

> [!example] $n=5$ (impar): se comparte el par del medio
> La presentación indica el criterio y muestra los puntos y la recta **como imagen no transcripta**; se rehace aquí con los datos de p.4.
> - Grupo 1: $x=0{,}5;\ 1;\ 1{,}5$ → $\bar x_1=1$; $y=5;\ 8;\ 12$ → $\bar y_1=8{,}33$.
> - Grupo 2: $x=1{,}5;\ 2;\ 2{,}5$ → $\bar x_2=2$; $y=12;\ 13;\ 16$ → $\bar y_2=13{,}67$.
> - $b=\dfrac{13{,}67-8{,}33}{2-1}=5{,}33$; $a=8{,}33-5{,}33\cdot1=3{,}00$ → $\hat y=3{,}0+5{,}33\,x$.
> - Si en cambio se **desecha el central**: puntos $(0{,}75;\ 6{,}5)$ y $(2{,}25;\ 14{,}5)$ → $b=5{,}33$, $a=2{,}5$.
> **Interpretación (p.11):** los parámetros **no son idénticos** a los de mínimos cuadrados ($a=2{,}7$; $b=5{,}4$), pero **están cerca**. *(Cálculo propio con los datos del material.)*

> [!warning] A tener en cuenta (p.11)
> - La recta **no es única**: depende del criterio de reparto cuando $n$ es impar. Mínimos cuadrados **sí es única**.
> - Vale **solo en el intervalo estudiado**: nada se puede decir del comportamiento de la variable más allá de esos límites.

## 🔗 Relacionado
[[Método de mínimos cuadrados]] · [[Regresión lineal simple]] · [[Rectas de regresión de Y sobre X y de X sobre Y]]
