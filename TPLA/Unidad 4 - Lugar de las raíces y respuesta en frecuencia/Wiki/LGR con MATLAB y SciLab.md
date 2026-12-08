---
tags: [tpla-u4, lgr, software, matlab, scilab]
aliases: [LGR MATLAB, LGR SciLab, Tutorial LGR]
---
# 💻 LGR con MATLAB y SciLab

*(U3-Tutorial del LGR con MatLab y SciLab; U3-Ejercicio de Ejemplo; Guía 3 §3.)* Sirve para **verificar** el trazado manual y para resolver los ejercicios de **§3 de la Guía 3** (indicar **qué software** se usó).

Ejemplo del tutorial: $\;1+\dfrac{K(s+4{,}5)}{s(s^2+6s+45)}=0$ → cero $-4{,}5$; polos $0,\ -3\pm6j$.

## Tabla de comandos

| Tarea | **MATLAB** | **SciLab** |
|---|---|---|
| Vectores de coeficientes | `num=[1 4.5]; den=[1 6 45 0];` (**potencias descendentes**, completos) | `poly([4.5 1],'s','c')` (**ascendentes**: del término independiente al mayor) |
| Polos y ceros | `roots(num)`, `roots(den)` | `roots(P)` |
| Desde polos y ceros a FT | `[N,D]=zp2tf(ceros',polos',1)` (ceros **traspuestos** con `'`) | `poly(ceros,'s')` y `poly(polos,'s')` |
| FT "amigable" | `sys=tf(N,D)` | `sys=syslin('c',N,D)` |
| Número complejo | `-2+3i` | `-2+3*%i` |
| Derivada de $K(s)$ (rupturas) | `[dn,dd]=polyder(Kn,Kd)`; `roots(dn)` | `derivat`/`roots` sobre el numerador |
| **Graficar** | `rlocus(num,den)` o `rlocus(sys)` | `evans(sys, Kmax)` |
| Ejes y título | `axis([xmin xmax ymin ymax])`, `title('...')` | menú del gráfico |
| **$K$ y $\omega$ críticos** | (a mano con Routh, o `margin` sobre el LGR) | `[k,w]=kpure(sys)` |
| Herramienta interactiva | `rltool` (agregar polos y ceros y ver el efecto; en versiones nuevas puede estar reemplazado por el diseñador de control) | — |

> [!tip] En el gráfico de MATLAB
> Al **hacer clic** sobre una rama aparece el **valor de $K$, polo, amortiguamiento y sobreimpulso** del punto.

## Funciones propias de la cátedra (MATLAB; en SciLab es igual con `function ... endfunction`)

```matlab
% Ángulo de las asíntotas
function ang = ang_asint(n,m,k)
  ang = (180*(2*k+1))/(n-m);
end

% Punto donde nacen las asíntotas (centroide)
function punto = punto_origen_asintotas(n,m,p,c)
  punto = (sum(p(1:n)) - sum(c(1:m)))/(n-m);   % la cátedra usa dos while
end
```

*(Verificación del ejemplo de la cátedra: `ang_asint(4,3,0)` ⇒ $180$; `punto_origen_asintotas(4,3,[4 -2 -2+3i -2-3i],[1+2i 1-2i -3])` ⇒ $-1$.)* En SciLab, las funciones se guardan en un archivo y se cargan **una vez** con `exec('ruta.sci',-1)`.

## Ejemplo completo (ejercicio de la cátedra)

```matlab
ceros = [1+2i 1-2i -3]';
polos = [4 -2 -2+3i -2-3i];
[NUM,DEN] = zp2tf(ceros,polos,1);   % NUM=[0 1 1 -1 15]; DEN=[1 2 -3 -58 -104]
sys = tf(NUM,DEN)

% Rupturas: K = -DEN/NUM  ->  dK/ds = 0
NUME = [-1 -2 3 58 104];  DENO = [1 1 -1 15];   % K = NUME/DENO
[D_NUME,D_DENO] = polyder(NUME,DENO);
roots(D_NUME)           % candidatos: -5.15, 1.13, -1.9±1.2i, 2.9±5.0i
rlocus(NUM,DEN); title('LGR')
```

```scilab
s = poly(0,'s');
sis = (s^3+s^2-s+15)/(s^4+2*s^3-3*s^2-58*s-104);
[k,w] = kpure(sis)   // w = 3.2079i ; k = -6.9598  -> no cruza el eje j-omega con K>0
```

> [!important] Cómo interpretar `kpure`
> Devuelve el $K$ y la $\omega$ **críticos** (donde el LGR corta el eje imaginario). Si $K<0$ o no existe, **el LGR no cruza** el eje imaginario para $K>0$. (En el ejemplo: $K=-6{,}96$.)

## Guía 3 §3 (resolución por software)

- **§3.1** (4 ejercicios): ecuación característica **dada** como cociente de polinomios $\Rightarrow$ `tf`/`rlocus`; además calcular a mano asíntotas, rupturas, $K$ y $\omega$ críticos con `roots` y `polyder`.
- **§3.2** (6 ejercicios): **polos y ceros** dados $\Rightarrow$ `zp2tf` para armar la FT $\Rightarrow$ `rlocus`.
- En ambos: **detallar los pasos** de [[LGR - pasos de trazado]] y **nombrar el software**.

## 🔗 Relacionado
[[LGR - pasos de trazado]] · [[LGR - ejemplo resuelto de la cátedra]] · [[Bode y Nyquist con MATLAB y SciLab]]
