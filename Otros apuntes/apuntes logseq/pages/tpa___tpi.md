# Elementos
	- Sensor infrarojo --> detecta si está o no
	- Motor paso a paso
		- ##### Led
- # Escenario
	- El led podría ser la entrada del infrarrojo
	-
	- ## Opción 1
		- ### Cadena de producción
			- El led va a tener un time sleep random (en un rango muy pequeño) peero para simular que no siempre tarda exactamente lo mismo, luego se prende, el sensor detecta que se prende
			- Mientras esté prendido pensé en 2 alternativas
				- El motor se mueve para simbolizar que avanza en el proceso, luego con el ruido se apaga y vuelve a iniciar el time sleep random 
				  logseq.order-list-type:: number
				- Con el chasquido se mueve el motor (para simular que la botella está cargada por ejemplo) y luego se paaga el led volviendo al time sleeps
				  logseq.order-list-type:: number
			- El ruido detectado por el micrófono puede simbolizar que finalizó el proceso, la tarea de esa estación de la cadena de producción
			- Otro detalle importante es que el motor se mueve por el chasquido solo si la pieza está en posición (led encendido)
	- ## Opción 2