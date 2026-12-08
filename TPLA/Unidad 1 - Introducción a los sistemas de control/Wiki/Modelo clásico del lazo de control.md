---
tags: [tpla-u1, lazo, realimentacion]
aliases: [Lazo de control, Elementos del lazo cerrado]
---
# 🔁 Modelo clásico del lazo de control

```mermaid
flowchart LR
    R(["Entrada de referencia"]) --> S(("Σ<br/>Comparador"))
    S -->|"Señal de error"| K["Elemento de control<br/>(controlador)"]
    K --> A["Elemento de corrección<br/>(actuador)"]
    A --> P["Proceso"]
    P --> C(["Salida"])
    C --> M["Elemento de medición<br/>(sensor)"]
    M -->|"Señal de realimentación"| S
```

## Elementos (T1 f.26-28)

| Elemento | Función |
|---|---|
| **Señal de entrada** | Valor de **referencia** de la variable a controlar |
| **Comparador** | Compara la referencia con el valor **medido** de la salida |
| **Elemento de control** | Recibe la señal de error y **decide la acción** |
| **Elemento de corrección** | **Realiza el cambio** en el proceso (motor, válvula, relé…) |
| **Proceso** | Sistema donde se controla la variable |
| **Elemento de medición** | Mide la salida y entrega la **señal de realimentación** al comparador |
| **Señal de error** | **referencia ± realimentación** |

Sensores y actuadores concretos: [[Sensores y elementos de medición]] · [[Actuadores]].

## Realimentación positiva vs negativa (T1 f.29-30)

| | **Positiva** | **Negativa** |
|---|---|---|
| Comparador | **suma** (+/+) | **resta** (+/−) |
| Efecto | **Amplifica** la respuesta original; puede llevar a la **desestabilización** (aunque se llame "positiva", el resultado puede ser bueno o malo) | **Compensa** el resultado; el sistema **se opone a los cambios** → comportamiento **estable** |
| Uso | Osciladores, ciertos procesos biológicos | **La mayoría** de los sistemas automáticos |
| $C/R$ | $\dfrac{G}{1-GH}$ | $\dfrac{G}{1+GH}$ |

> [!tip] Signo de un circuito causa-efecto
> En modelos de múltiples circuitos (Guía 1, §2.2) el signo de cada **vínculo** es + (más causa → más efecto) o − (más causa → menos efecto). El circuito es **realimentación negativa** si tiene un **número impar de vínculos negativos**, y **positiva** si el número es par (producto de signos).

## 🔗 Relacionado
[[Definiciones fundamentales de control]] · [[Álgebra de diagramas de bloques]] · [[Lazo abierto vs lazo cerrado]] · [[Preguntas TPLA U1]]
