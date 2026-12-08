---
aliases: ["Go"]
materia: Otros
tags: ["otros"]
---

- #idea juego cli en el que te puedas crear tu personaje seleccionando opciones
	- Se podrá elegir elegir entre varias clases de personaje: guerrero, mago, monje.
		- Y especialidades transversales a las 3. Por ejemplo ataque, defensa, utilidad o algo por el estilo.
			- La clase especializada podría ser hija de la clase a secas
	- La idea es hacerlo 100% orientado a objetos aunque no sea lo más cómodo, para trabajar con struct y ver somo son las herencias, polimorfismo, ocultamiento de datos, interfaces, etc.

	  > [!warning] Consideración
	  > Go no tiene clases ni herencia: usa composición (embedding de structs) e interfaces implícitas. Entonces "la clase especializada hija de la clase" (línea sobre especialidades) se modela con embedding, no con herencia, y el ocultamiento de datos se logra con identificadores en minúscula por paquete.

	- Cada personaje tendrá estadísticas comunes a todos y luego tendrá algunas particulares a su clase como maná por ejemplo en el caso del mago.
	- La idea es que haya una jerarquía en donde entre clase y especialidad, se sepa quién le gana a quién.
		- Para poder "simular" combates entre dos personajes.
		- Cada personaje tendrá su historial de combates con sus derrotas y victorias
	- También habrá un modo "historia" en donde el enemigo va a ser un conjunto aleatorio de otros monstruos con estadísticas diferentes a un personaje.
	- El juego se va a llamar  meclieval
- #idea cli para definir ubicaciones de descargas con ciertos orígenes
	- Por ejemplo definir que según qué ruta del campus virtual, guarde el archivo descargado en una carpeta u otra.
	- Luego se podría mejorar con IA para determinarlo según el nombre del domino o mejor aún el contenido del sitio.
		- También se podría deducir la ubicación de la carpeta según el nombre del archivo
	- El caso por defecto de no llegar a ninguna conclusión claramente sería la carpeta de descargas.
- Se puede crear un puntero con un  `new()int` por ejemplo. Y para acceder al conenido del puntero tenemos que poner un * antes del nombre de la variable que almacena el puntero.

> [!warning] Consideración
> La sintaxis correcta es `new(int)` (el tipo va como argumento), que devuelve un `*int`. Además Go también permite obtener punteros con `&variable`.

## Roadmap

- [ ] eliminar dudas que quedaron del curso de [[Idea - Juego CLI de personajes en Go]]
	- closures
	- implementación de interfaces
	- punteros
	- Sintaxis básica de concurrencia y goroutines
- [ ] ver mas a fondo concurrencia y hacer un pequeño proyecto para terminar de entenderla
- [ ] Ver patrones de concurrencia por arriba pero entendiendo todos
	- https://medium.com/deep-golang/5-go-concurrency-patterns-i-wish-id-picked-up-sooner-b1b7dae6d71e
- [ ] ver curso de backend con [[Idea - Juego CLI de personajes en Go]]

> [!question] Consideración
> Este enlace y el de "eliminar dudas que quedaron del curso de ..." apuntan a esta misma nota (autoenlace). Probablemente se quiso referir a un curso o nota de Go distinta.

- [ ] Hacer servidor TCP
- [ ] Hacer servidor HTTP y una API sin ningún framework
- [ ] Hacer microservicio sencillo con GIN
- [ ] llevar a producción el microservicio utilizando docker
- LATER

> [!todo] Consideración
> El ítem "LATER" final está vacío (sin tarea asociada).
