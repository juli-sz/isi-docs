---
aliases: ["ics/libro cd"]
materia: ICS
tags: ["ics"]
---

- Pipeline de despliegue: cada cambio desencadena la creación de uan nueva instancia del pipeline. Este pipeline construye los binarios y ejecutable, y luego ejecuta una serie de pruebas para verificar que esa versión específica del sw es candidata para ser liberada (release).
	- Se dice que cada cambio es, en efecto, una posible versión a liberar.
- **Principios de entrega de softa**
- Pipeline es la secuencia de pasos automáticos que ocurren desde que se detecta un cambio
- Build es uno de esos paosos automáticos
- A lo que se le llama 'check-in' es a hacer un push para llevar los cambios de nuestro repositorio local al remoto para que comience el pipeline.
	- Y es lo que desencadena el pipeline
- La diferencia principal por así decirlo entre entrega y despliegue continuo es que la entrega incluye un paso intermedio en el que se deja la candidata a release lista para ser desplegada, mientras que en el despliegue continuo este paso es automatico
- Se mencionan 3 antipatrones

  1. Desplegar manualmente

  2. Desplegar en un entorno de producción despues de que el desarrollo haya terminado

     > [!question] Consideración
     > Precisión: el antipatrón del libro es desplegar a un entorno **tipo producción** (staging/pruebas) recién cuando el desarrollo terminó, no a producción en sí. Verificar la redacción.

  3. Configurar manualmente los entornos de producción
	- Pipeline de despliegue surge como patrón para superar los problemas provocados por los 3 anteriores
- El proceso de la pipeline debe ser

  1. Automartizado: si es proceso de la build, el despliegue, los tests y el release es manual, no es repetible.

  2. Frecuente: necesitamos que sea frecuente así reducimos el delta de cambio entre releases y la probabilidad de falla. Además es mucho mas facil el retrocecder a una release anterior
- 3 criterios para que el feedback sea útil:

  1.  Cualquier cambio debe disparar el proceso de feedback

  2. El feedback debe ser enviado lo antes posible

  3. El equipo de entrega debe recibir el feedback y actuar en base a él
- Principios de la entrega contínua

  1. Crear un proceso para 'lanzar' software que sea repetible y confiable

  2. Automatizar casi todo

     > [!warning] Consideración
     > Los ítems que siguen (tests exploratorios, demostraciones, aprobaciones formales) son justamente lo que **no** se automatiza: son las excepciones al "casi todo". Como está escrito parece que se automatizan.

	- Tests exploratorios
	- Demostraciones de funcionamiento
	- Aprobaciones formales
		- Cumplir con normativas
		- Asegurar la calidad y la seguridad

		  3. Mantener todo en el control de versión

		  4. Si duele, hacerlo frecuentemente, y traer el dolor al frente
	- Extreme programming es esencialmente el resultado de aplicar esta heurística al proceso de desarrollo de software.

	  5. Construir con calidad
	- "Una alarma de incendios es inútil si todo el mundo la ignora"
	- Los equipos de entrega deben ser disciplinados en cuanto arreglar errores tan pronto son encontrados.

	  6. Hecho significa lanzado
	- Una funcionalidad solo está hecha cuando está entregando valor a los usuarios.
	- Lo que se quiere decir es que recién cuando una *feature* se encuentra incluída en una *release* se puede decir que ésta está hecha.

	  7. Todo el mundo es responsable del proceso de entrega
	- Uno de los principios principasles del movimiento DevOps.

	  8. Mejora contínua
	- Durante el desarrollo, el proceso de entrega evoluciona con el software.
- La integración contínua es una práctica, no una herramienta
	- Se requiere de una disciplina y colaboración del equipo para lograr una mejora en la calidad del sw.
- Ejemplos de Servidores CI
	- ThoughtWorks

	  > [!warning] Consideración
	  > ThoughtWorks es una empresa, no un servidor de CI. Probablemente se refería a CruiseControl o GoCD (productos de ThoughtWorks).

	- TeamCity
	- Jenkins
	- Github Actions
- Prerequisitos para CI
	- Hacer Check-in regularmente
	- Crear  un conjunto de tests automatizados
	- Mantener el proceso de buid y tests cortos
	- Manejar tu propio entorno de trabajo
- Usando sw de CI
	- La funcionalidad mas básica de un software de CI es hacer un *polling* (consultas periódicas) al sistema de control de versiones para ver si se realizó algún commit, si eso pasó,  buscar la última versión del  sw, correr el script de build, los tests y luego notificarte los resultados.
		- Una alternativa al polling es utilizar *webhooks*.
	- Un server CI tiene dos componentes

	  1. Un proceso que puede ejecutar un flujo de trabajo simple en intervalos regulares

	  2. Una vista de los resultados de los procesos que han sido ejecutados, te notifica el éxito o el fracaso de tu build y los tests corridos, y provee acceso a los reportes de los tests, instaladores, etc.
		- Es una muy buena forma de enviar a todos los involucrados los resultados de la build. Pero algo a tener en cuenta es que si estos reportes son enviados a nuestro cliente (como es la mayoría de los desarrollos ágiles) puede llegar a ser interpretado por él como una señal de falta de calidad en la aplicación y dificil de explicarlo.
- Prácticas esenciales de CI

  1. Nunca hacer check-in con una builld rota
	- Se refiere luego de hacer una build privada en nuestro repositorio local

	  2. Siempre correr todos los tests a los commits de manera local antes de subir los cambios al repositorio remoto.

	  3. Esperar a los tests de los commits antes de continuar

	  4. Nunca irse a casa con una build rota

	  5. Siempre estar prepardo para para volver a una revisión anterior.

	  6. Ponerse un límite de tiempo para solucionar los errores en la build antes de revertir los cambios del último commit

	  7. No comentar (el código, para que no se ejecute en la build) los tests fallidos, solo para que los cambios sean aceptados

	  8. Tomar responsabilidad de todos los problemas causados por tus cambios

	  9. Desarrollo *test-driven*.
- Prácticas sugeridads

  1. Prácticas de XP

  2.

> [!todo] Consideración
> "Prácticas sugeridas" quedó incompleto: el ítem 2 está vacío. Para la parte de integración continua ver también [[ICS - Entorno de integración continua]].
