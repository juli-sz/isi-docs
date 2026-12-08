---
materia: Otros
tags: ["otros"]
---

- Es la pestaña que dice *actions* cuando estamos en un repostorio en github
- Se utiliza ==YAML== para definir los ==*Workflows*==
- En el bloque `on` definimos cuando queremos realizar lo que se encuentra en el bloque `jobs`
- Dentro de cada *job* vamos a tener `steps`
	- cada paso se define con `- name: ` y `run: ` para indicar qué se hace en  ese paso

	  > [!question] Consideración
	  > Un step usa `run:` (comando de shell) **o** `uses:` (una action del marketplace, como `actions/checkout`). Conviene aclararlo porque más abajo se habla de steps predefinidos que no llevan `run`.

- Descargar se la extensión de github actions en vs code
- Para poder ver el contenido de nuestro repositorio desde el servidor de github actions, debemos agregasr un step de `checkout` al principio para que traiga el código.
	- A partir de ahí podemos ejecutrar las builds y las pruebas automatizadas
- Hay muchos steps predefinidos (como el `checkout`) en el marketplace de github actions, por lo que no siempre es necesario definir desde 0 el step
	- Los steps del marketplace tienen parámetros de configuración para que se adapten a nuestras necesidades
- los `run` son para ejecutar comandos. Por ejemplo: `npm run dev`
- En la vista de actions, hay como una sección que dice algo similar a badge en donde podemos copiar y pegar en nuestro readme como una placa de verificado para que se vea que nuestro repositorio pasó la última build
- dentro de cada `job` agregar un bloque `strategy` al principio en donde definimos una matriz de versiones para que ejecute el trabajo en las versiones de las dependencias que le digamos
	- Lo hace en paralelo y cada una es un trabajo diferente
- Si ponemos una build  para los pr, deberíamos cambiar en la configuración del repositorio que solo se pueda mergear si pasa todos los checks de la build
- Podemos manejar la concurrencia de workflows, por ejemplo para que si se juntan varios commits solo se ejecute el último, con un bloque `concurrency`

> [!warning] Consideración
> Incompleto: `concurrency` con solo `group` encola las ejecuciones. Para cancelar las anteriores y quedarse con la última hay que agregar `cancel-in-progress: true`.

