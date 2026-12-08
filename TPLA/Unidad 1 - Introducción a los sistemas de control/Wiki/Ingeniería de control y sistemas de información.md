---
tags: [tpla-u1, isi]
aliases: [Rol del ingeniero en sistemas en control, Modelo de capas]
---
# 💻 Ingeniería de control y sistemas de información

*(Es la parte de la unidad que conecta TPLA con la carrera: T1 f.36-49.)*

## Objetivo de la ingeniería de control

**Análisis, diseño, desarrollo e implementación** de sistemas de control. Hoy casi todos los sistemas de control de procesos productivos están **íntimamente ligados a sistemas de información** (monitoreo, control, gestión de la producción). Los proyectos son **interdisciplinarios** (electrónica, mecánica, textil, industrial, sistemas…) (f.40-41).

## Modelo de capas (base: modelo OSI) (f.36-39)

| Capa de control | Qué hace |
|---|---|
| **Aplicación** | **Software** que controla a la capa de control — **es la capa del ingeniero en sistemas** |
| **Control** | Nivel donde se **comanda** todo el sistema (controladores, PLC) |
| **Conectividad** | Garantiza la **comunicación dentro del sistema** (medio físico + protocolo): p. ej. datos de sensores → controlador programable |
| **Física** | Transmisión de señales **analógicas y digitales** midiendo su integridad |

Se compara con el **modelo OSI** del sistema de comunicaciones (física, enlace, red, transporte, sesión, presentación, aplicación). Como el sistema puede crecer rápido y volverse poco controlable, la ingeniería de control debe **definir límites y recomendar el diseño**.

## Competencias del ingeniero en sistemas (f.42-48)

- **Interpretar** el comportamiento de un sistema de control por su **modelo gráfico, matemático o ambos**; a veces **construirlo** (diagrama de bloques, función de transferencia, incluso con **[[Transformada Z]]** si es discreto).
- Usar **software de simulación** (MATLAB, Simulink, SciLab…, basado en "cajas negras") para **visualizar y cuantificar** la interacción de variables.
- En el lazo de control hay puntos (A, B, C, D en la figura de la cátedra) donde pueden existir **aplicaciones informáticas**; la del **proceso (C)** puede alimentar un **sistema de información** que registra datos y los convierte en información para gestión, toma de decisiones y monitoreo.
- **Diseñar la arquitectura de la base de datos** asociada, **elegir el lenguaje** compatible con las interfaces, y **evaluar la arquitectura de red** y componentes (servidores, buses, **PLC**, SO) con eficacia y eficiencia.
- Conocer **arquitecturas de control telerobótico** (componentes, interfaces, enlaces y topología).

## 🔗 Relacionado
[[Sensores y elementos de medición]] · [[Actuadores]] · [[Muestreo y conversión A-D]] · [[Modelo clásico del lazo de control]]
