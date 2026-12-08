---
tags: [tpla-u1, resumen]
aliases: [Súper Resumen U1 TPLA, Resumen U1 TPLA]
---
# TPLA · U1 — Introducción a los sistemas de control (Súper Resumen)

> [!info] Datos de la unidad
> **Materia:** Tecnologías para la Automatización (TPLA) — 4° nivel, ISI, UTN FRRe. Los PDF de la cátedra la llaman también *Teoría de Control*.
> **Fuentes:** presentación [[T-Unidad 1 - Introducción a los sistemas de control 2026.pptx|T-Unidad 1]] (T1) · [[P-Guía de Ejercicios Nº 1.pdf|Guía 1]] y [[P-Guía de Ejercicios Nº 2.pdf|Guía 2]] · tutoriales [[U2-Reglas del Álgebra de Diagrama de Bloques.pdf|Reglas del álgebra]], [[U2-Tutorial de Simplificación de Diagramas de Bloques.pdf|Simplificación]] y [[U2-Tutorial - Fórmula de Mason.pdf|Mason]] · libro: Ogata, *Ingeniería de control moderna* (5ª ed.), cap. 1 y §2-3 (**O**). Detalle en [[Bibliografía TPLA]].
> **Cómo leerlo:** `f.N` = filmina N de la presentación. Donde una filmina contradice al libro, gana el libro y queda marcado con `⚠️`.
> **Nota de numeración:** la presentación "Unidad 1" incluye **diagramas de bloques y flujo de señales**, que los tutoriales de la cátedra rotulan **"U2"**. Ver [[TPLA/index|índice de TPLA]].

## 🗺️ Mapa de la unidad

```mermaid
mindmap
  root((U1: Introducción<br/>a los sistemas de control))
    Marco conceptual
      Teoría de control · sistemas dinámicos
      TGS Bertalanffy · isomorfismo
      Cibernética Wiener · realimentación
      Controlar = medir · comparar · actuar
    El lazo de control
      Elementos del modelo clásico
      Realimentación + y −
      Lazo abierto vs cerrado
      Definiciones: planta · proceso · perturbación
    Diseño
      Transitorio y estable
      Estabilidad absoluta y relativa
      Compromiso velocidad · precisión · estabilidad
      Teoría clásica SISO vs moderna MIMO
    Ingeniería de control e ISI
      Capas física · conectividad · control · aplicación
      Rol del ing. en sistemas
    Modelos gráficos
      Diagrama de bloques y álgebra
      Entradas múltiples · superposición
      Flujo de señales · Mason
```

> [!tip] El hilo conductor
> Un **sistema dinámico** se **modela** (gráfica y matemáticamente) → se **cierra el lazo** con realimentación negativa para que se **autorregule** → se lo representa con **bloques** (o **flujo de señales**) → se **reduce** a una función de transferencia $C(s)/R(s)$ con el **álgebra de bloques** o **Mason**.

---

# 1. Marco conceptual

Detalle: [[Teoría general de sistemas y cibernética]].

- **Teoría de control:** comportamiento de **sistemas dinámicos** (evolucionan con el tiempo). **TGS** (Bertalanffy, 1948): sistemas = elementos/subsistemas, abiertos, dinámicos, tienden al equilibrio; **isomorfismo** → modelos válidos para sistemas de distinta naturaleza (analogía eléctrico-mecánica). **Cibernética** (Wiener, 1948): control y comunicación; clave = **realimentación** → **autorregulación**.
- **Controlar** = **medir** la salida → **comparar** con la referencia → **actuar**.
- **Modelar** = límites del sistema, componentes, relaciones internas y con el entorno → **modelo gráfico** (bloques) + **modelo matemático** (función de transferencia).

# 2. Definiciones y tipos

Detalle: [[Definiciones fundamentales de control]] · [[Tipos de sistemas de control]].

| Término | Idea clave |
|---|---|
| **Planta** | objeto físico a controlar · **Proceso** = operación a controlar · **Sistema** = componentes con un objetivo |
| **Perturbación** | señal que **aparta** la salida de la referencia; **interna** o **externa** (entrada más) |
| **Control retroalimentado** | reduce la diferencia salida-referencia **actuando sobre esa diferencia** |
| **Servosistema** | salida **mecánica** · **Regulación** → referencia **constante** · **Control de procesos** → T, p, flujo, nivel, pH |
| **Adaptable** | corrige sus **propios parámetros** (no estacionario) · **Con aprendizaje** → controlador que aprende |

# 3. El lazo de control

Detalle: [[Modelo clásico del lazo de control]].

**Elementos:** entrada (referencia) → **comparador** → *señal de error* → **elemento de control** → **elemento de corrección** → **proceso** → **salida**, con **elemento de medición** que cierra el lazo.

| Realimentación | Comparador | $C/R$ | Efecto |
|---|---|---|---|
| **Negativa** | resta | $\dfrac{G}{1+GH}$ | **Estabiliza**, se opone a cambios (la mayoría de los sistemas) |
| **Positiva** | suma | $\dfrac{G}{1-GH}$ | **Amplifica**; riesgo de desestabilización |

## 3.1 Clasificación

Detalle: [[Clasificación de los sistemas de control]].

- **Lineal / no lineal** (superposición) · **continuo / discreto** (analógico / digital) · **lazo abierto / cerrado** (sin / con realimentación).

# 4. Parámetros de diseño

Detalle: [[Parámetros de diseño de un sistema de control]].

- **Transitorio** (fuera de la banda aceptable) → **estable** (dentro) · **estabilidad absoluta** (acotada) y **relativa** (márgenes) · **velocidad** y **precisión**.

> [!warning] Compromiso
> No se puede tener a la vez **estabilidad relativa buena + precisión estacionaria** ni **estabilidad relativa buena + gran velocidad**.

- **Clásica** (SISO, frecuencia, Laplace, ~1900-1960) vs **moderna** (MIMO, espacio de estados, desde 1960).
- "Resolver" un sistema = hallar su **función de transferencia** → pasar de ecuaciones diferenciales (tiempo) a **polinomios en $s$** ([[Transformada de Laplace]]).

# 5. Ingeniería de control y SI

Detalle: [[Ingeniería de control y sistemas de información]].

- **Capas:** **física** → **conectividad** → **control** → **aplicación** (software; **capa del ingeniero en sistemas**), por analogía con OSI.
- El ing. en sistemas **interpreta/construye modelos**, **simula** (MATLAB, Simulink, SciLab), **diseña la base de datos**, elige **lenguaje**, evalúa **red** y componentes (**PLC**, buses, SO).

# 6. Diagramas de bloques

Detalle: [[Álgebra de diagramas de bloques]] · [[Cómo simplificar un diagrama de bloques]] · [[Sistemas con entradas múltiples]].

| Configuración | Equivalente |
|---|---|
| Serie | $G_1G_2$ |
| Paralelo | $G_1 \pm G_2$ |
| Lazo cerrado (−) | $\dfrac{G}{1+GH}$ |
| Realimentación unitaria | $\dfrac{G}{1+G}$ |

- **Elementos:** bloque, **punto suma**, **punto de separación**, trayectoria **directa / de realimentación / de prealimentación**.
- **13 reglas** de la cátedra: sumadores (1-2), serie (3-4), paralelo (5), mover sumadores (6-7) y derivaciones (8-10), lazo (12-13).
- **Procedimiento:** misma entrada a cada bloque → empezar por serie/paralelo/lazos → desdoblar sumadores → **renombrar** → repetir.
- **Varias entradas** (referencia + perturbaciones): **superposición** (anular las demás, reducir, **sumar** salidas).
- **Rechazo de perturbación:** $C = \dfrac{G_1G_2}{1+G_1G_2H}R + \dfrac{G_2}{1+G_1G_2H}D$; con $\lvert G_1G_2H\rvert \gg 1$: $C/D \approx 1/(G_1H)$.

# 7. Diagrama de flujo de señales y Mason

Detalle: [[Diagrama de flujo de señales]] · [[Fórmula de Mason]].

- **Nodo** (variable) y **rama** (transmitancia, con sentido). Nodos de **entrada**, **salida**, **mixto**. **Lazo** = camino cerrado sin repetir nodo; **disjuntos** = no se tocan.
- **Fórmula de Mason:**

$$T = \frac{\sum_k P_k\Delta_k}{\Delta},\qquad \Delta = 1-\sum L_i + \sum L_iL_j - \sum L_iL_jL_k+\cdots$$

- $\Delta_k$ = $\Delta$ **sin los lazos que tocan** a $P_k$.
- **Salidas** se pueden crear desde nodos mixtos (rama 1); **entradas** no → entre nodos internos se hace el **cociente** de dos funciones respecto de $R$ (el $\Delta$ se cancela).

---

## ✅ Cierre: qué tenés que saber hacer
1. Nombrar los **7 elementos del lazo** y decir qué hace cada uno.
2. Distinguir realimentación **positiva** y **negativa** con ejemplos.
3. Dibujar un lazo con **perturbación** y plantear $C(s)$.
4. **Reducir** un diagrama de bloques con las reglas, **sin saltear pasos** ni mezclar entradas.
5. Armar el **SFG** de un sistema de ecuaciones y aplicar **Mason** (tabla de trayectorias, lazos, disjuntos, cofactores).

→ Checklist de preguntas: [[Preguntas TPLA U1]] · Todas las fórmulas: [[Formulario TPLA]].
