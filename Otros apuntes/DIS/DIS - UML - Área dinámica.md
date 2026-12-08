---
aliases: ["dis/uml/área dinámica"]
materia: DIS
tags: ["dis"]
---

- Las 3 vistas modelan diferentes aspectos del comportamiento dinámico de un sistema
	- La diferencia es que la máquina de estados, modela el ciclo de vida de un objeto
	- Las vistas de actividad e interacción, modelan el comportamiento dinámico en un contexto en el que participan varios objetos. Con la diferencia de que cada uno con un enfoque, propósito y nivel de abstracción diferentes:
		1. **Vista de actividad**
			- Mayor nivel abstracción
			- Se concentra en el flujo y secuencia de pasos del proceso
			- Actores (no clases) involucrados
			- Acciones intermedias
			- Flujo de información
		2. **Vista de Interacción**
			- Menor nivel de abstracción
			- Se enfoca en cómo colaboran instancias de clases (objetos) mediante el intercambio de mensajes
			- Mensajes y secuencia de los mismos entre los objetos participantes
			- Métodos involucrados

## Vista de máquina de estados

- Describe el comportamiento dinámico de los objetos , durante un periodo de tiempo, mediante el modelado de los ciclos de vida de cada clase.
- Cada objeto se trata como una entidad aislada que se comunica con el resto del mundo detectando eventos y respondiendo a ellos.
	- Cualquier cosa que pueda influir en un objeto se puede caracterizar como un ==evento==.
		- Un evento es un tipo de ocurrencia que tiene una localización en tiempo y espacio.
			- Una ocurrencia es una instancia de un evento
		- Los eventos pueden tener parámetros que caractericen cada ocurrencia de un evento individual
- Un ==estado== es un conjunto de valores de un objeto para una clase dada que tiene la misma respuesta cualitativa a los eventos que ocurren.
	- ![[DIS - UML - Área dinámica - 01.png]]
- Una ==máquina de estados== describe un número pequeños de estados que pueden ser albergados por un objeto.
	- Describen comportamiento dinámico de
		- Casos de uso, colaboraciones y métodos.
	- Es un modelo de todas las posibles historias de vida

### Diagrama de máquina de estados

- ![[DIS - UML - Área dinámica - 02.png]]
- *Señal*: el emisor no espera a que el receptor se ocupe de la señal. Continúa con su trabajo de forma independiente.
	- Los parámetros de la señal se declaran como atributos
	- ![[DIS - UML - Área dinámica - 03.png]]
- *Evento de llamada:* La clase receptora elige si una operación se implementará como método o como disparador de un evento de llamada en una máquina de estados (O se ejecuta un método o cambia el estado)
- *Evento de cambio:* Satisfacción de una expresión Booleana que depende ciertos valores señalados de los atributos. Es una manera declarativa de esperar hasta que se satisfaga una condición.
	- Condición de guarda: se evalúa una vez que ocurre el evento disparador.
		- Una vez que sea verdadera, se dispara la transición
		- Continuamente evalúa si se cumple una condición. Al momento de ser cumplida, dispara la transición
			- A diferencia de la condición de guarda que solo se evalúa cuando el evento disparador ocurre

			  > [!warning] Consideración
			  > Mezcla dos conceptos. La condición de guarda se evalúa una sola vez, al ocurrir el evento disparador, y solo habilita o no la transición. Lo que "se evalúa continuamente" y dispara por sí mismo es el evento de cambio. El primer ítem (guarda "una vez que sea verdadera, se dispara") contradice esa definición: reordenar para no confundirlos.

- **Transición**
	- Conecta a dos estados (o más). Las transiciones son procesadas por el estado que dejan.
	- Define la respuesta de un objeto en ese estado a una ocurrencia de una evento
	- tiene
		1. Evento que la dispara
		2. Condición de guarda
		3. Efecto
		4. Estado destino
	- ![[DIS - UML - Área dinámica - 04.png]]
		- *transición interna*: cambia el estado activo. Transición más común.

		  > [!warning] Consideración
		  > Contradice la sección "Transición interna" más abajo: una transición interna NO cambia el estado activo (tiene origen pero no destino). Lo que se describe acá, que cambia de estado, es la transición externa.

		- *Evento disparador*: especifica el evento cuya ocurrencia permite la transición
			- Puede tener parámetros
		- *Transición de finalización:*
			- carece de evento disparador.
			- Se dispara cuando finaliza la actividad en el estado que deja.
			- Puede tener condición de guarda
	- **Efecto:** se ejecuta cuando una transición de dispara.
		- Es una computación atómica
		- No se deberían utilizar como un mecanismo de transacciones largas
			- Deben ser breves, simples y fáciles de ejecutar
	- **Cambio de estado**: el estado activo cambia al estado destino
	- **Estados anidados**
		- Los estados se pueden anidar dentro de otros estaod compuestos.
		- Una transición que deja un estado más externo es aplicable a todos los estados anidados a él.
		- Son útiles para expresar excepciones y condiciones de error
	- **Transición interna**
		- Tiene estado origen, pero no estado destino
		- Manejar eventos sin cambiar de estado
		- Modelar situaciones de interrupción
		- No se ejecutan actividades ni de entrada ni de salida
	- **Actividades de entrada y salida**
		- Actividades que se realizan cuando se entra o sale del estado
		- Se suelen utilizar en estados compuestos
	- **Estados compuestos**

	  > [!todo] Consideración
	  > Sin desarrollar. Se solapa con "Estados anidados" (más arriba): unificarlos, e incluir regiones, subestados y estados históricos si corresponde.

## Vista de actividad

- Los flujos de actividad son como transiciones de finalización (ocurren cuando finaliza la ejecución) pero se pueden incluir acciones que esperen eventos específicos.
- ![[DIS - UML - Área dinámica - 05.png]]

### Diagrama de actividad

> [!todo] Consideración
> Sin contenido: falta la notación (nodos de acción, decisión, bifurcación/unión, calles) y un ejemplo.

## Vista de interacción

### Diagrama de secuencia

### Diagrama de comunicación

> [!todo] Consideración
> Los diagramas de secuencia y de comunicación están vacíos, y son de lo más importante para el final. Para secuencia hay apuntes sueltos de práctica en [[DIS - Modelos - Práctica]]. Además, "Diagrama de colaboración" en [[DIS - UML - Área estructural]] puede confundirse con el diagrama de comunicación (en UML 1 se llamaba "de colaboración"): conviene aclarar la diferencia.
