---
tags: [tpla-u3, examen]
aliases: [Checklist U3 TPLA]
---
# ✅ Checklist U3 — estabilidad y error en estado estable

*No hay guía de ejercicios propia de esta unidad: las preguntas siguen la presentación T3 y los ejercicios típicos del libro.*

## Respuesta y error

- [ ] Diferenciar **respuesta transitoria** y **en estado estable** → [[Respuesta transitoria y estable]]
- [ ] Definir **$M_p$, $t_r$, $t_s$** → [[Respuesta transitoria y estable]]
- [ ] Definir **error en estado estable** y de qué depende → [[Error en estado estable]]
- [ ] Calcular $e_{ss}=\lim sE(s)$ con **realimentación unitaria** y no unitaria → [[Error en estado estable]]
- [ ] **Tipo de sistema** y significado de $K_p,\ K_v,\ K_a$ → [[Tipo de sistema y constantes de error]]
- [ ] **Completar la tabla** de errores (tipos 0-3 × escalón/rampa/parábola) → [[Tipo de sistema y constantes de error]]
- [ ] Error con **perturbaciones**: superposición y **ubicación del integrador** → [[Error por perturbaciones]]

## Estabilidad

- [ ] Definición de estabilidad (**absoluta/relativa**, respuesta al impulso) → [[Estabilidad de sistemas lineales]]
- [ ] Estable / inestable / **críticamente estable** según **polos** → [[Estabilidad de sistemas lineales]]
- [ ] ¿Por qué **los ceros no cuentan**? → [[Estabilidad de sistemas lineales]]
- [ ] Aplicar **Routh** y contar raíces inestables → [[Criterio de estabilidad de Routh]]
- [ ] **Rango de $K$** para estabilidad y **$K$ crítico** con su $\omega$ → [[Criterio de estabilidad de Routh#Rango de estabilidad de un parámetro (f.74-82)|Rango de K]]
- [ ] **Cero en la 1ª columna** y **fila de ceros** (polinomio auxiliar) → [[Criterio de estabilidad de Routh#Casos especiales (Ogata pp. 215-216; las filminas no los tratan)|Casos especiales]]

## Controladores

- [ ] ¿Qué hace un **controlador automático**? Clasificación → [[Controladores automáticos]]
- [ ] Ley y FT de **P, I, PI, PD, PID** → [[Acciones de control P, I y PID]]
- [ ] **Ventajas y desventajas** de cada acción (offset, estabilidad, ruido) → [[Acciones de control P, I y PID]]
- [ ] ¿Cómo cambia el **tipo de sistema** al agregar acción integral? → [[Acciones de control P, I y PID#Relación con el error en estado estable|Relación con el error]]
- [ ] ¿Por qué el controlador **PI** es el más usado en la industria? → [[Acciones de control P, I y PID]]

## Ejercicios de práctica sugeridos (cálculo)

- [ ] $G=\dfrac{10(s+2)}{s(s+5)}$, realim. unitaria: **tipo, $K_v$, $e_{ss}$** a escalón, rampa y parábola → [[Tipo de sistema y constantes de error]]
- [ ] $s^4+2s^3+3s^2+4s+5=0$ ⟹ **2 raíces a la derecha** → [[Criterio de estabilidad de Routh]]
- [ ] $s^3+3s^2+2s+K=0$ ⟹ **$0<K<6$**, oscila a $\sqrt2$ rad/s en $K=6$ → [[Criterio de estabilidad de Routh]]
