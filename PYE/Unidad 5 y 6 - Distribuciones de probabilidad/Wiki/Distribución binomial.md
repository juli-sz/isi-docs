---
tags: [pye-u5-6, binomial, discretas]
aliases: [Binomial, Fórmula de Bernoulli, Distribución de Bernoulli]
---
# 🎲 Distribución binomial

*(U5-6 p.3-6 y Anexo p.26-28; Guía TP 2025 TP5; TP7 ej.1-6 y 18.)* Modela la **cantidad de éxitos $x$** en **$n$ ensayos independientes** con **probabilidad de éxito $p$ constante**. También se llama **Fórmula de Bernoulli**.

## Condiciones de aplicación (p.3)

Se tienen que cumplir **las tres**:

1. **Resultado dicotómico:** cada ensayo tiene **exactamente dos** resultados (éxito/fracaso, aprobado/rechazado, falla/no falla).
2. **Independencia:** el resultado de un ensayo **no afecta** al siguiente (equivale a **muestreo con reposición**).
3. **Probabilidad constante:** $p$ es la **misma** en todos los ensayos.

| Símbolo | Significado |
|:--:|---|
| $n$ | cantidad de **ensayos** (realizaciones del experimento) |
| $x$ | cantidad de **éxitos** buscados (variable aleatoria, $x=0,1,\dots,n$) |
| $p$ | $P(\text{éxito})$ en cada ensayo |
| $q$ | $1-p$ = $P(\text{fracaso})$ |

## Fórmula (p.3-4)

$$P(X=x)=\binom{n}{x}\,p^{x}\,q^{\,n-x}\qquad\text{con}\qquad \binom{n}{x}=C(n,x)=\frac{n!}{x!\,(n-x)!}$$

**¿De dónde viene?**

- Una **secuencia particular** con $x$ éxitos y $n-x$ fracasos tiene probabilidad $p^x q^{n-x}$ (regla de la multiplicación de **sucesos independientes**).
- Los éxitos pueden estar en **distintas posiciones**: hay $\binom{n}{x}$ secuencias distintas (combinatoria).
- Probabilidad total = (probabilidad de una secuencia) × (cantidad de secuencias).

**Condición de cierre (p.4, Anexo p.26):** $\displaystyle\sum_{x=0}^{n}\binom{n}{x}p^xq^{n-x}=(p+q)^n=1^n=1$. De ahí el nombre: cada término es un término del **binomio de Newton**.

## Parámetros (p.4)

$$E(x)=n\,p\qquad V(x)=n\,p\,q\qquad DS(x)=\sqrt{n\,p\,q}$$

Las demostraciones están en el Anexo 1 (p.26-28).

## En Excel (p.5)

`DISTR.BINOM.N(núm_éxito; ensayos; prob_éxito; acumulado)` — `acumulado = FALSO` da $P(X=x)$; `VERDADERO` da la **acumulada** ([[Distribución binomial acumulada]]).

## Ejemplos del material

> [!example] Control de defectos en cuero terminado (p.5)
> $n=10$, $p=0{,}12$, $q=0{,}88$ (se verifican las 3 condiciones: A/D, con reposición o lote muy grande, $p$ constante).
> - **a)** $P(X=2)=C(10,2)\cdot0{,}12^2\cdot0{,}88^8=45\cdot0{,}0144\cdot0{,}3596\approx\mathbf{0{,}2330}$
> - **b)** $P(X=0)=0{,}88^{10}\approx\mathbf{0{,}2785}$
> - **c)** $P(X\ge1)=1-0{,}2785=\mathbf{0{,}7215}$
> - $E(x)=10\cdot0{,}12=1{,}2$ defectuosos esperados; $DS(x)=\sqrt{10\cdot0{,}12\cdot0{,}88}\approx1{,}03$.

> [!example] Arranque de bombas (p.6)
> $n=5$, $p=0{,}08$ (**no arranca**), $q=0{,}92$. $P(X=1)=5\cdot0{,}08\cdot0{,}92^4\approx\mathbf{0{,}2866}$; $P(X\ge2)=1-0{,}6591-0{,}2866\approx\mathbf{0{,}0543}$ (solo 5,4 % de que fallen 2 o más).

> [!example] Errores de validación en el ERP (p.6)
> $n=6$, $p=0{,}08$: $E(x)=0{,}48$ errores por lote, $DS\approx0{,}665$; $P(X=0)=0{,}92^6\approx\mathbf{0{,}6064}$ (60,6 % de los lotes perfectos).

> [!example] TP7 ej.1 (personas que viajan)
> $p=0{,}4$, $n=5$: $P(X=2)=10\cdot0{,}16\cdot0{,}216=0{,}3456$; $E(x)=5\cdot0{,}4=2$; $V(x)=5\cdot0{,}4\cdot0{,}6=1{,}2$.

> [!example] Parcial 2do (2021), pregunta teórica
> En una binomial $E=3/4$ y $V=9/16$. Como $V/E=q$ ⟹ $q=\frac{9/16}{3/4}=\frac34$ ⟹ **$p=\tfrac14$** (con $n=3$).

## Preguntas para razonar de la presentación (p.6)

- **$p=0{,}5$:** $V=npq$ es **máxima** (el producto $p\,q$ es máximo cuando $p=q$): la incertidumbre es la mayor posible. *(Respuesta deducida; el material solo formula la pregunta.)*
- **Duplicar $n$** (10 → 20) con $p$ fijo: $E$ se **duplica** (1,2 → 2,4) y $DS$ se multiplica por $\sqrt2$ (1,03 → 1,45).
- **Bombas con el mismo tablero eléctrico:** se compromete la **independencia** (una falla común las afecta a todas) ⟹ no vale la binomial.

> [!warning] Cuidado con qué es "éxito"
> "Éxito" es **lo que se cuenta**, no lo "bueno". En el caso de las bombas $p=0{,}08$ es la probabilidad de **no arrancar**, porque se pregunta por cuántas **fallan**.

## 🔗 Relacionado
[[Distribución binomial acumulada]] · [[Distribución de Poisson]] · [[Distribución hipergeométrica]] · [[Aproximaciones entre distribuciones]] · [[Cómo elegir la distribución]]
