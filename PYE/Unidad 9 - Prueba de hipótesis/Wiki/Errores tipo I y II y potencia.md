---
tags: [pye-u9, hipotesis, errores]
aliases: [Error tipo I, Error tipo II, Alfa y beta, Potencia de una prueba]
---
# ⚠️ Errores tipo I y II y potencia

*(U9 p.1, p.7; Apunte 2020 pp.150-151; "Para resolver ejercicios" TP.10; 3er parcial teórico 2021 P7.)*

Al decidir con datos muestrales **siempre** existe la posibilidad de equivocarse. Hay **exactamente dos** errores posibles (p.7).

## Tabla de decisiones

| Decisión \ Realidad | **$H_0$ es VERDADERA** | **$H_0$ es FALSA** |
|---|---|---|
| **No rechazar $H_0$** | Decisión correcta ✓ | **Error de tipo II ($\beta$)** |
| **Rechazar $H_0$** | **Error de tipo I ($\alpha$)** | Decisión correcta ✓ |

## Error de tipo I ($\alpha$): el que se **controla**

- **Rechazar $H_0$ cuando es verdadera.** $P(\text{error I})=\alpha$.
- Por eso $\alpha$ se **fija de antemano**: es la **máxima probabilidad de error tolerada**.
- *Ejemplo curtiembre:* declarar el pH descentrado cuando está bien → **parar la producción innecesariamente**.

## Error de tipo II ($\beta$): el que **no se controla** directamente

- **No rechazar $H_0$ cuando es falsa** → se "deja pasar" un problema real. $P(\text{error II})=\beta$.
- **No se puede fijar al mismo tiempo que $\alpha$.**
- *Ejemplo curtiembre:* concluir que el pH está bien cuando está descentrado → **cueros defectuosos llegan al cliente**.

## Relación entre $\alpha$ y $\beta$

> [!important] Relación inversa (p.7)
> Si se **reduce $\alpha$** (más difícil rechazar $H_0$), **$\beta$ aumenta** (más fácil no detectar un problema real). **No se pueden minimizar a la vez.**
> **Solución práctica:** fijar $\alpha$ según el **costo del error de tipo I** y **aumentar $n$** para reducir $\beta$ indirectamente.

- En teoría de la decisión **el único error que se puede controlar anticipadamente es el tipo I** (Apunte 2020, p.151) → se fija $\alpha$ antes de cualquier prueba.
- ¿Cuál error es **más costoso**? Depende del caso: error I → parar sin necesidad; error II → entregar producto defectuoso. Esa valoración orienta la elección de $\alpha$ (pregunta 1 de p.7).

## Potencia de la prueba

> [!warning] ⚠️ Mencionada, no desarrollada
> La **portada de la U9** (p.1) incluye "Potencia de una prueba" en el programa, pero **el cuerpo de la presentación no la define ni la calcula**. Lo que sigue es la **definición estándar** (no figura en el material de la cátedra).

- **Potencia $=1-\beta$** = probabilidad de **rechazar $H_0$ cuando es falsa** (de detectar un problema real).
- Sube cuando **aumenta $n$**, cuando **aumenta $\alpha$** o cuando el **desvío real respecto de $\mu_0$ es grande**; baja cuando $\alpha$ se reduce.
- Una prueba **poco potente** "deja pasar" cambios reales: de ahí que "no rechazar" no equivalga a "aceptar" ([[Lógica de la prueba de hipótesis]]).

## Preguntas de examen y de la presentación

- **Definir** error de tipo I y de tipo II y decir **cuál se controla** → $\alpha$ (tipo I).
- *"Si la probabilidad de rechazar una hipótesis verdadera disminuye, ¿la zona de rechazo disminuye?"* → **siempre** (3er parcial teórico 2021 P7).
- *"Si $\alpha$ pasa de 0,05 a 0,01 en el pH, ¿cambia $t_c$ y la conclusión?"* → $t_c$ pasa de $2{,}064$ a $2{,}797$ (tabla $t$, $\nu=24$, $\alpha/2=0{,}005$); como $\lvert t_1\rvert=2{,}296<2{,}797$ **la conclusión cambia: ya no se rechaza**.
- *Rodillos (p.17):* con $\alpha=0{,}01$ la conclusión cambia respecto de $\alpha=0{,}05$ → **interpretar en términos del error de tipo I**: al exigir menor riesgo de rechazar un proveedor que dice la verdad, se necesita más evidencia ([[Problemas aplicados de prueba de hipótesis]]).

## 🔗 Relacionado
[[Nivel de significación y región crítica]] · [[Lógica de la prueba de hipótesis]] · [[Pasos del test de hipótesis]] · [[Método del valor p]]
