---
aliases: ["asi/unidad 2 - admin de recursos Si-TI/molero"]
materia: ASI
tags: ["asi"]
---

## Capítulo 1

### Relación entre rendimientos

#### Aceleración y coste

- tiempo1 sobre tiempo2
- Lo mismo para el costo
- Para comparar dos computadores se podría hacer rendimiento (1/T)
- Incremento del coste
- Relación entre prestaciones y coste

### Ley de Amdahl

- La mejora, representada como incremento de rendimiento o velocidad, va a depender tanto de al calidad de las mejoras efectuadas como del tiempo en que éstas se utilicen.
- Independientemente de la mejora llevada a cabo en un sistema, el incremento de prestaciones global está limitado intrínsecamente por las operaciones que no están afectadas por esta mejora
- ![[ASI - Unidad 2 - Molero - 01.png]]

## Capítulo 4

- El ==análisis operacional== forma parte de las técnicas analíticas.
	- Se utilizan para la estimación del rendimiento de los sistemas informáticos..
	- Hacen uso de un modelo
	- La palabra *operacional* equivale a "directamente medible".

### Estaciones de servicio

- Es un objeto abstracto compuesto por un servidor y una cola de espera.,
	- **Servidor:** recurso físico del computador
	- **Cola:** cola de trabajos que esperan recibir servicio
- Los dos parámetros mas importantes son:
	1. **Tiempo de servicio**
		- Tiempo que transcurre desde que un trabajo empieza a utilizar el recurso hasta que lo deja libre.
	2. **Tiempo de espera**
		- Tiempo de servicio más el tiempo que el trabajo pasa aguardando en la cola de espera.

		  > [!warning] Consideración
		  > Parece mal definido: "tiempo de servicio + tiempo en cola" es el tiempo de respuesta (o de residencia) de la estación, no el tiempo de espera. El tiempo de espera es solo el tiempo en cola. Ver también [[ASI - Unidad 2 - Puigjaner]] (tiempo de respuesta).

### Redes de colas de espera

- Grafo dirigido cuyos nodos son las estaciones de servicio.
	- Los arcos entre estos nodos indican las transiciones posibles entre las estaciones

#### Redes abiertas

- Al menos una fuente de trabajos y uno o más sumideros
- Se emplean para modelar el comportamiento de sistemas transaccionales

#### Redes cerradas

- Los trabajos no entran ni salen
- Su número de trabajos permanece constante
- La salida está unidad a la entrada
- Se emplean para modelar
	- Sistemas interactivos
	- Sistemas *batch* o por lotes
- ==También se puede dar que una red sea abierta para un tipo de trabajos y cerrada para otros==.
	- Sería una **red mixta**

### Leyes operacionales

- Tasa de llegada (\lambda_{i}) = A_{i} / T
- Productividad (X_{i}) = C_{i} / T
- Utilización (U_{i}) = B_{i} / T
- Tiempo de servicio (S_{i}) = B_{i} / C_{i}

#### Ley de la utiilzación

- U_{i} = \lambda_{i} S_{i}

#### Ley de Little

- Se debe tener flujo equilibrado de trabajos
	- N_{i} = A_{i} = C_{i}
- N_{i} = \lambda_{i} . R_{i} = X_{i} / R_{i}
	- Siendo R el tiempo de respuesta

  > [!warning] Consideración
  > Fórmula incorrecta: la Ley de Little es N = λ·R = X·R (productividad por tiempo de respuesta), no X / R. Además "N_i = A_i = C_i" mezcla el número de trabajos en el sistema (N) con la condición de flujo equilibrado (A_i = C_i, llegadas = completados). Comparar con la formulación de [[ASI - Unidad 2 - Puigjaner]] (N = X × tiempo medio de residencia).

#### Ley del tiempo de respuesta interactivo

- no se tiene en cuenta el think time de la persona que utiliza el sistema

> [!question] Consideración
> Sección incompleta: falta la fórmula (R = N/X − Z). Ahí el think time Z sí interviene en el cálculo; lo que no incluye es el tiempo de reflexión dentro del tiempo de respuesta. Conviene reformular. Tampoco la Ley de Amdahl tiene expresión matemática.
