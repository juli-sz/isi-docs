---
tags: [tpla-u2, muestreo, discreto]
aliases: [Conversión analógico-digital, Teorema de Nyquist-Shannon, Muestreo]
---
# 🎚️ Muestreo y conversión A-D

*(T2 f.67, 160-180.)* Las señales del mundo natural son casi todas **analógicas**; para procesarlas con un microprocesador hay que **digitalizarlas**. La conversión debe cumplir **dos exigencias contrapuestas**: **representar lo más fielmente posible** la señal original y **usar una palabra lo bastante corta** para no complicar el procesamiento (f.67).

## Lazo con controlador digital (f.161-164)

```mermaid
flowchart LR
    R(["Entrada analógica"]) --> CAD["CAD<br/>conversor A/D"]
    CAD -->|"señal discreta"| CD["Controlador digital<br/>(microprocesador)"]
    CD --> CDA["CDA<br/>conversor D/A"]
    CDA --> K["Corrección"] --> P["Proceso"] --> Y(["Salida analógica"])
    Y --> M["Medición"] -.->|"realimentación"| CAD
```

- A la entrada: **CAD** pasa de continuo a **discreto** (secuencia de impulsos) → se modela con la [[Transformada Z]].
- A la salida: **CDA** recupera la señal continua → **antitransformada Z**.
- **Sincronismo** del reloj entre los bloques.

## Los tres pasos de la digitalización (f.171-176)

| Paso | Qué hace |
|---|---|
| **Muestreo** | Toma valores de la señal cada **período $T$** (frecuencia de muestreo $f_s=1/T$) |
| **Cuantificación** | Redondea cada muestra a uno de **$2^n$ niveles** (ej.: 8 niveles) |
| **Codificación** | Representa cada nivel con **$n$ bits** (ej.: 3 bits para 8 niveles) |

Señal muestreada: $x^*(t)=\sum_{k=0}^{\infty}x(kT)\,\delta(t-kT)$. En **PAM** (modulación por amplitud de pulso) la amplitud de cada pulso sigue a la señal; la analógica es la **envolvente** del tren de pulsos (f.170).

## Teorema de Nyquist (f.169)

> [!important] Para reproducir una señal cuya frecuencia más alta es $f_{\max}$ a partir de sus muestras, hay que muestrear con
> $$f_s \;\ge\; 2\,f_{\max}$$
> $2f_{\max}$ es la **frecuencia de Nyquist**. Por debajo hay **aliasing** (distorsión por solapamiento).

La **duración del período** de muestreo se asocia a la **calidad de servicio (QoS)** requerida: cuanto más cerca estén los valores muestreados, mejor la interpolación (f.180).

## Sistemas de control discretos (f.167-168)

Aquellos en que una o más variables **cambian solo en instantes discretos** $kT$ ($k=0,1,2,\dots$; $T$ = período de muestreo): instantes de una **medición física** o de **lectura de memoria** del controlador. El control discreto es una **secuencia de operaciones administradas por eventos o por tiempo**.

## 🔗 Relacionado
[[Ecuación de diferencias y sistemas discretos]] · [[Transformada Z]] · [[Sensores y elementos de medición]]
