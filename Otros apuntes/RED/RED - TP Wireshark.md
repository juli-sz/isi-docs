---
aliases: ["red/tp wireshark"]
materia: RED
tags: ["red"]
---

## Video

- Wireshark es para hacer un análisis de los paquetes que se transmiten en nuestra red
- WS no es u nsistema de detección de intrusos
	- Solo es para monitorear el  tráfico de nuestra red. No nos dice si ees anómalo
- Una NIC en modo "promiscuo" puede capturar tráfico cuyo destino no sea la dirección local del equipo
- Una NIC en modo "monitor"si capturrá paquetes de todos los SSISs del canal de radioseleccionado
	- El modo monitor no está soportado por wireshark en windowsn
	- Para eso necesita la librería ==npcap==

	  > [!warning] Consideración
	  > Contradicción: primero dice que el modo monitor no está soportado en Windows y luego que requiere Npcap. Precisión: Wireshark en Windows puede usar modo monitor solo con Npcap y un adaptador/driver WLAN que lo soporte; en la práctica suele ser limitado.

- Tenemos un panel de lista de paquetes, abajo detalles del paquete  seleccionado y abajo bytes del paquete seleccionado
- Con el botón rojo se detiene la captura
- Con el "display filter podemos especificar qué paquetes de todos los capturados mostrar

> [!todo] Consideración
> Faltan las conclusiones del TP: qué se capturó, qué filtros se usaron y diferencia entre filtro de captura y display filter (solo se menciona este último).
