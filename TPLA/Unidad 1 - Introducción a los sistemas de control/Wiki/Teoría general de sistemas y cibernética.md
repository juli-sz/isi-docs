---
tags: [tpla-u1, teoria]
---
# 🧬 Teoría general de sistemas y cibernética

**Teoría de control:** campo interdisciplinario entre ingeniería y matemática que trata el **comportamiento de los sistemas dinámicos** (los que **evolucionan con el tiempo**) (T1 f.2).

## Teoría General de Sistemas (TGS)

- La desarrolló **Ludwig von Bertalanffy en 1948**, a partir de sistemas **biológicos**; por eso se centró en los **sistemas abiertos** (intercambian materia o energía con el entorno) (T1 f.7).
- Un sistema está formado por **elementos**, cada uno un **subsistema** de menor jerarquía. En un sistema de control, los subsistemas son los dispositivos de **control, corrección, procesamiento y medición** (T1 f.8).
- Los sistemas son **dinámicos**: reciben estímulos del entorno y tienden a **permanecer en equilibrio**. Por eso están expuestos a **perturbaciones internas y externas** (T1 f.8-9).
- Aplicarla a control = identificar **relaciones entre componentes**, **factores del entorno** que perturban y **bajo qué condiciones el sistema opera en régimen estable**.
- **Isomorfismo:** un modelo que explica la estructura de un sistema sirve para estudiar **otro de distinta naturaleza pero comportamiento similar**. Ejemplo: **analogía eléctrico-mecánica**; si se conoce la [[Modelos matemáticos y función de transferencia|función de transferencia]] de uno, se predice el otro (T1 f.10-11).
- **Modelar** un sistema = definir sus **límites y alcance**, **componentes**, **relaciones entre subsistemas** y **relaciones con el entorno** (T1 f.12). Se expresa con un **modelo gráfico** ([[Álgebra de diagramas de bloques|diagrama de bloques]]) y un **modelo matemático** (función de transferencia).

### Qué hay que definir para modelar un sistema de control (T1 f.14)

1. Sistema y objetivo · 2. Componentes: **control, corrección, proceso, medición** · 3. Valor esperado de respuesta · 4. **Error** · 5. Condiciones de **estabilidad** · 6. **Perturbaciones** posibles · 7. **Función de transferencia**.

## Cibernética

- **Norbert Wiener** (*Cybernetics*, 1948): "la ciencia de la **comunicación y el control** en animales y máquinas" (T1 f.16).
- Idea central: la **realimentación** (retroalimentación) permite la **autorregulación**: la salida se **compara** con la entrada y el resultado se usa para controlar la nueva salida y mantenerla en el nivel deseado (T1 f.17). Aparece en sistemas biológicos y **servomecanismos**.

## Qué es *controlar* un sistema (T1 f.18)

Ejecutar sobre él la **acción de control**, que tiene tres pasos:
1. **Medir** lo que se quiere controlar (generalmente la **salida**).
2. **Comparar** con una referencia (salida deseada).
3. **Actuar** sobre el sistema según el resultado.

## 🔗 Relacionado
- [[Modelo clásico del lazo de control]] · [[Definiciones fundamentales de control]] · [[Tipos de sistemas de control]]
- [[TPLA U1 - Introducción a los sistemas de control (Súper Resumen)|Súper Resumen U1]]
