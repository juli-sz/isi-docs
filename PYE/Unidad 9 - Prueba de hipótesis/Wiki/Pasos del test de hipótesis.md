---
tags: [pye-u9, hipotesis, procedimiento]
aliases: [Procedimiento del test de hipótesis, Los 6 pasos, Checklist del test de hipótesis, Pasos operativos de la prueba]
---
# 📋 Pasos del test de hipótesis

*(U9 p.3-6, resumen p.20; Apunte 2020 pp.146-150; "Para resolver ejercicios" TP.10; TP10.)*

Toda prueba de hipótesis, **sin importar el parámetro ni el tamaño de la muestra**, sigue **la misma secuencia de 6 pasos** (p.3).

```mermaid
flowchart TD
    A["1. H0: igualdad con el valor supuesto"] --> B["2. H1: mayor, menor o distinto"]
    B --> C["3. Datos muestrales: n, media, Sx"]
    C --> D["4. Estadístico de prueba z1, t1 o chi2"]
    D --> E["5. Fijar alfa y buscar el valor crítico"]
    E --> F{"6. ¿Estadístico en la región de rechazo?"}
    F -- "Sí: valor absoluto mayor o igual al crítico" --> G["RECHAZAR H0"]
    F -- "No" --> H["NO RECHAZAR H0"]
```

## ✅ Checklist (para resolver cualquier ejercicio)

1. **$H_0$** → igualdad con el valor supuesto: $H_0:\ \mu=\mu_0$ (o $\sigma^2=\sigma_0^2$).
2. **$H_1$** → misma cifra, solo cambia el signo: $>$ (derecha), $<$ (izquierda) o $\neq$ (bilateral). La dirección la da el **enunciado**.
3. **Datos muestrales** → $n$, $\bar x$, $S_x$ (o $\sum x_i$ y $\sum x_i^2$ para obtenerlos) y **elegir la distribución**: $n\ge30$ → **Normal $z$**; $n<30$ → **$t$** (media) o **$\chi^2$** (varianza), con $\nu=n-1$.
4. **Estadístico de prueba** (cuántos errores estándar separan la muestra de $H_0$):
   - Media, $n\ge30$: $z_1=\dfrac{\bar x-\mu_0}{S_x/\sqrt n}$
   - Media, $n<30$: $t_1=\dfrac{\bar x-\mu_0}{S_x/\sqrt{n-1}}$
   - Varianza, $n<30$: $\chi_1^2=\dfrac{n\,S_x^2}{\sigma_0^2}$ · Desvío, $n\ge30$: $z_1=\dfrac{S_x-\sigma_0}{\sigma_0/\sqrt{2n}}$
5. **Criterio objetivo** → $\alpha$ **fijado de antemano por quien encarga la prueba** (0,01 · 0,05 · 0,10) y **valor crítico** de la tabla ($z_c$, $t_c$ o $\chi_c^2$), con $\alpha$ (unilateral) o $\alpha/2$ por cola (bilateral).
6. **Regla de decisión** → si $\lvert\text{estadístico}\rvert\ge\lvert\text{valor crítico}\rvert$ (en la zona de rechazo) → **rechazar $H_0$**; si no → **no rechazar**.

**Cierre (no es un paso aparte, pero se pide siempre):** **conclusión en palabras**, con $\alpha$ y en términos del problema ("con $\alpha=0{,}05$ existe evidencia de que…"). Nunca "aceptar $H_0$".

> [!tip] La "hoja de respuesta" tipo
> `H0) μ = …` · `H1) μ … ` · `n = … ; x̄ = … ; Sx = …` · `z/t/χ² = … = …` · `α = … → crítico = …` · `|estadístico| ≥ |crítico| → se rechaza / no se rechaza H0` · conclusión.
> Es el formato de las resoluciones de TP10 (Pasos 1 a 6 con título) y el que pide la cátedra.

## Ejemplo completo: pH del baño de curtido (p.3-5)

> [!example] Datos
> $\mu_0=3{,}80$ (norma); $n=25$, $\bar x=3{,}65$, $S_x=0{,}32$; $\alpha=0{,}05$.

1. $H_0:\ \mu=3{,}80$
2. $H_1:\ \mu\neq3{,}80$ → **bilateral** (cualquier desvío es problema).
3. $n=25<30$ → **$t$ de Student**, $\nu=24$.
4. $t_1=\dfrac{3{,}65-3{,}80}{0{,}32/\sqrt{24}}=-2{,}296$
5. $\alpha=0{,}05\Rightarrow\alpha/2=0{,}025$ por cola; $\nu=24$ → $t_c=\pm2{,}064$.
6. $\lvert-2{,}296\rvert=2{,}296\ \ge\ 2{,}064$ → **se RECHAZA $H_0$**.

**Conclusión:** con $\alpha=0{,}05$ hay evidencia estadística de que el pH medio real **difiere** de 3,80; el desvío observado ($\bar x=3{,}65$) es **significativo**. Equivalente: "con un error del 5 % se evidenció que el pH ya no es 3,8".

## Ejemplo con muestra grande: ciclo del tambor (p.8)

> [!example] Unilateral derecha
> $\mu_0=45$ min; $n=40$, $\bar x=47{,}8$, $S_x=6{,}2$; $\alpha=0{,}05$ → $H_1:\mu>45$.
> $z_1=\dfrac{47{,}8-45}{6{,}2/\sqrt{40}}=2{,}856$; $z_c=1{,}645$ → $2{,}856\ge1{,}645$ → **rechazar**. El ciclo real **superó** los 45 min.

> [!warning] Errores típicos al seguir los pasos
> - Usar $\sqrt n$ con $t$ (con $S_x$ de la cátedra va **$\sqrt{n-1}$**; ver [[Prueba de hipótesis para la media]]).
> - Buscar $t_c$ con $\nu=n$ en lugar de **$n-1$**.
> - Olvidar **dividir $\alpha$ por 2** en la bilateral.
> - Fijar $\alpha$ **después** de ver el resultado.
> - Escribir $H_1$ según el signo de $\bar x-\mu_0$ en lugar de según el enunciado.

## 🔗 Relacionado
[[Hipótesis nula y alternativa]] · [[Cuándo usar z, t o chi cuadrado en pruebas]] · [[Nivel de significación y región crítica]] · [[Prueba de hipótesis para la media]] · [[Prueba de hipótesis para la varianza]] · [[Método del valor p]] · [[Problemas aplicados de prueba de hipótesis]]
