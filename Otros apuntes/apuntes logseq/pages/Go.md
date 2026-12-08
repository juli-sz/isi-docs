- #idea juego cli en el que te puedas crear tu personaje seleccionando opciones
	- Se podrá elegir elegir entre varias clases de personaje: guerrero, mago, monje.
		- Y especialidades transversales a las 3. Por ejemplo ataque, defensa, utilidad o algo por el estilo.
			- La clase especializada podría ser hija de la clase a secas
	- La idea es hacerlo 100% orientado a objetos aunque no sea lo más cómodo, para trabajar con struct y ver somo son las herencias, polimorfismo, ocultamiento de datos, interfaces, etc.
	- Cada personaje tendrá estadísticas comunes a todos y luego tendrá algunas particulares a su clase como maná por ejemplo en el caso del mago.
	- La idea es que haya una jerarquía en donde entre clase y especialidad, se sepa quién le gana a quién.
		- Para poder "simular" combates entre dos personajes.
		- Cada personaje tendrá su historial de combates con sus derrotas y victorias
	- También habrá un modo "historia" en donde el enemigo va a ser un conjunto aleatorio de otros monstruos con estadísticas diferentes a un personaje.
	- El juego se va a llamar  meclieval
-
-
- #idea cli para definir ubicaciones de descargas con ciertos orígenes
	- Por ejemplo definir que según qué ruta del campus virtual, guarde el archivo descargado en una carpeta u otra.
	- Luego se podría mejorar con IA para determinarlo según el nombre del domino o mejor aún el contenido del sitio.
		- También se podría deducir la ubicación de la carpeta según el nombre del archivo
	- El caso por defecto de no llegar a ninguna conclusión claramente sería la carpeta de descargas.
-
- Se puede crear un puntero con un  `new()int` por ejemplo. Y para acceder al conenido del puntero tenemos que poner un * antes del nombre de la variable que almacena el puntero.
-
-
- ## Roadmap
	- NOW eliminar dudas que quedaron del curso de [[Go]]
	  :LOGBOOK:
	  CLOCK: [2025-05-04 Sun 12:09:43]
	  CLOCK: [2025-05-04 Sun 12:09:58]
	  CLOCK: [2025-05-04 Sun 12:10:19]
	  CLOCK: [2025-05-04 Sun 12:10:28]--[2025-05-04 Sun 12:11:36] =>  00:01:08
	  CLOCK: [2025-05-04 Sun 12:11:37]--[2025-05-04 Sun 12:11:38] =>  00:00:01
	  CLOCK: [2025-05-04 Sun 12:11:39]
	  :END:
		- closures
		- implementación de interfaces
		- punteros
		- Sintaxis básica de concurrencia y goroutines
	- LATER ver mas a fondo concurrencia y hacer un pequeño proyecto para terminar de entenderla
	- LATER Ver patrones de concurrencia por arriba pero entendiendo todos
		- https://medium.com/deep-golang/5-go-concurrency-patterns-i-wish-id-picked-up-sooner-b1b7dae6d71e
	- LATER ver curso de backend con [[Go]]
		-
	- LATER Hacer servidor TCP
	- LATER Hacer servidor HTTP y una API sin ningún framework
	- LATER Hacer microservicio sencillo con GIN
	- LATER llevar a producción el microservicio utilizando docker
	- LATER
-
-
-
-
-