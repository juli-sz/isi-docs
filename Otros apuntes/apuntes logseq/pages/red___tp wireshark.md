# Video
	- Wireshark es para hacer un análisis de los paquetes que se transmiten en nuestra red
	- WS no es u nsistema de detección de intrusos
		- Solo es para monitorear el  tráfico de nuestra red. No nos dice si ees anómalo
	- Una NIC en modo "promiscuo" puede capturar tráfico cuyo destino no sea la dirección local del equipo
	- Una NIC en modo "monitor"si capturrá paquetes de todos los SSISs del canal de radioseleccionado
		- El modo monitor no está soportado por wireshark en windowsn
		- Para eso necesita la librería ==npcap==
	- Tenemos un panel de lista de paquetes, abajo detalles del paquete  seleccionado y abajo bytes del paquete seleccionado
	- Con el botón rojo se detiene la captura
	- Con el "display filter podemos especificar qué paquetes de todos los capturados mostrar
-