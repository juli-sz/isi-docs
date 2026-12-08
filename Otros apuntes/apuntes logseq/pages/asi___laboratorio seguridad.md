# Wazuh
	- Está diseñado mas que nada para monitorear y alertar, más que para ejecutar acciones automatizadas de respuesta
	- Wazuh destaca como un SIEM avanzado y potente aunque si se requiere un XDR se debe recurrir a uno externo.
		- Tiene buenas integraciones con:
			- CrowdStrike Falcon
			- Microsoft Defender XDR
			- SentinelOne XDR
			- OSQery
		- No cuenta con IA
	- Funciona mas como un SIEM y HIDS
		- HIDS (*Host Based Intrusion Detection System*)
			- Los HIDS generan los eventos. El SIEM los recolecta, correlacionay alerta
		- El SIEM puede alimentar al XDR con eventos adicionales para enriquecer el contexto
	- Incluye un módulo llamado **Active Response**, que permite ejecutar acciones automáticamente cuando se cumple una condición
	- Es una plataforma de seguridasd que provee XDR unificada y protección SIEM para endpoints y cargas de trabajo en la nube
		- ==Endpoint==: en ciberseguridad, un *endpoint* es cualquier dispositivo físico que se conecta a una red y puede ser una fuente de datos o una superficie de ataque.
			- Computadoras o servidores en donde corre nuestro sistema
		- SIEM y XDR son tecnologías o más bien tipos de sistema  dentro de la arquitectura de la ciberseguridad
		- ==XDR==:
			- Es una evolución de EDR (Endpoint Detection and Response).
				- EDR solo protege los endpoints aislados. Es decir no relaciona lo que pasa en uno con lo que pasa en otro endpoint
				- solo se fija en lo que ocurre dentro de la máquina monitoreada. No tiene una vista global del sistema o red.
				- Por otro lado XDR no solo analizxa los endpoints, sino que correlaciona información de múltiples fuentes
					- Puede correlacionar eventos dispersos y entender que están conectados
						- Ver si un archivo malicioso fue copiado desde un equipo a otro
						- Detectar si un mismo proceso o IP está atacando varios endpoints
						- Saber si un mismo usuario inicia sesión en varias máquinas 
						  en segundos --> posible robo de credenciales
					- Da una visión completa del ataque, desde el primer movimiento en la red hasta el impacto final en el endpoint
					- Permite respuestas mas inteligentes. Responder de forma coordinada
						- Aislar todos los endpoints afectados
						- Enviar alertas al administrador
						- Detener au
						- tomáticamente los procesos maliciosos en todos los equipos al mismo tiempo
						- Bloquear una IP en el firewall corporativo si afectó múltiples sistemas
					- Reconstruir una cadena de ataque
						- El atacante entra por un endpoint
						  logseq.order-list-type:: number
						- Se mueve lateralmente a otro
						  logseq.order-list-type:: number
						- Eleva privilegios
						  logseq.order-list-type:: number
						- Extrae información o instala *ransomware*
						  logseq.order-list-type:: number
			- no solo protege endpoints, sino que integra datos de múltiples fuentes: red, correo electrónico, nube servidores, etc.
			- El objetivo es detectar, investigar y responder a amenazas de forma mas efectiva y coordinada
			- Wazuh ofrece una ==plataforma centralizada== donde recopila y correlaciona información de diferentes istemas (SOs, firewalls, IDS/IPS, aplicaciones, etc) para brindar visibilidad completa y permitir respuestas automatizadas o guiadas frente a amenazas.
			  collapsed:: true
				- Esta plataforma centralizada se encarga de:
					- **Recibir información de todos los endpoints**
					  logseq.order-list-type:: number
						- Cada computadora, servidor o dispositivo con el ==agente wazuh== instalado le envía:
							- Actividad de procesos cambios en archivos
							- Logs del sistema
							- Alertas de malware, accesos, comandos ejecutados, etc.
							- ==Cada agente Wazuh funciona como un monitor de eventos locales de donde está instalado==
					- **Recibir información de otras fuentes**
					  logseq.order-list-type:: number
						- Firewalls, switches, balanceadores de carga
						- Servidores de correo
						- Servidores en la nube (AWC, Azure, etc)
						- SIEMs externos o sistemas de autenticación
					- **Correlacionar los eventos**
					  logseq.order-list-type:: number
						- Aplica un motor de reglas (basado en tiempo, coincidencias, patrones)
						- Determina si varios eventos pequeños forman parte de una incidente más grande
					- **Generar alertas y tomar acción**
					  logseq.order-list-type:: number
						- PUede enviar alertas por email, slack, o integrarse cvon otras herramientas
						- Guarda todo el historial en una base de datos central para auditoría y análisis forense.
				- ==**Componentes de la plataforma centralizada**==
					- Servidor Wazuh
					  logseq.order-list-type:: number
						- Recibe atos de los agentes
						- Detecta
						- Coordina respuestas
						- Maneja la configuración de los agentes
						- Sería una especie de orquestador central
					- Wazuh Indexer (basado en OpenSearch)
					  logseq.order-list-type:: number
						- Se encarga de indexar y almacenar los datos (como un motor de búsqueda)
						- Se utiliza para
							- Consultas manuales por el usuario
							  logseq.order-list-type:: number
								- “Mostrar todos los procesos sospechosos en los últimos 30 minutos”.
								- “Buscar conexiones salientes al puerto 4444”.
							- Soporte interno para el dashboard
							  logseq.order-list-type:: number
								- Filtrar por severidad, agente, tipo de evento, etc
					- Wazuh Dashboard
					  logseq.order-list-type:: number
					- Base de Datos Local
					  logseq.order-list-type:: number
						- Guarda datos de configuración, integridad, inventario de software, etc.
			- Puede tanto solo informar, como además tomar acción. El comportamiento por defecto es solo informar.
				- Si informa
					- Detecta comportamiento sospechoso
					- Correlaciona eventos
					- Genera alertas con distinto nivel de severidad
					- Les muestra en el dashboard o las envía a otros sistemas (email, SIEM externos, etc)
				- Si toma acción (respuesta automática)
					- Bloquear IP (por ejemplo si se detecta múltiples intentos de login fallidos)
					- Matar un proceso sospechoso
					- Detener un servicio
						- Se refiere a servicios del sistema operativo. Son programas que se ejecutan en segundo plano y suelen iniciarse automáticamente cuando arranca el so.
						- No son microservicios como APIs o contenedores. (Aunque también se podría crear una acción para interactuar con estos)
						- Tampoco es lo mismo que un proceso del sistema operativo
					- Ejecutar scripts personalizados en el *endpoint* afectado
					- Ejemplo:
						- detecta que alguien intenta acceder a archivos del sistema 
						  sin permisos --> ejecuta una acción para bloquear al usuario temporalmente.
			- **Preguntas**
				- DONE también toma acción o solo informa?
				- DONE A que se refiere con servicio?
				  :LOGBOOK:
				  CLOCK: [2025-06-03 Tue 14:39:54]--[2025-06-03 Tue 14:39:55] =>  00:00:01
				  :END:
				- DONE En qué se fijaba el EDR, ol cual era su fuente de datos cuando se refiere a que protegía endpoints. Solo la red?
				  :LOGBOOK:
				  CLOCK: [2025-06-03 Tue 14:42:51]--[2025-06-03 Tue 14:42:53] =>  00:00:02
				  CLOCK: [2025-06-03 Tue 14:43:20]--[2025-06-03 Tue 14:43:23] =>  00:00:03
				  CLOCK: [2025-06-03 Tue 15:26:14]--[2025-06-03 Tue 15:26:15] =>  00:00:01
				  :END:
				- DONE Lo que hace esa plataforma centralizada que se menciona es recopilar toda la información de todos las fuentes de todos los endpoints en un solo lugar?
				  :LOGBOOK:
				  CLOCK: [2025-06-03 Tue 15:26:21]--[2025-06-03 Tue 15:48:46] =>  00:22:25
				  CLOCK: [2025-06-03 Tue 15:48:48]--[2025-06-03 Tue 15:48:52] =>  00:00:04
				  :END:
					- La plataforma es lo mismo que el servidor? forma parte del servidor?
				-
		- ==Protección SIEM==:
			- Significa *Security Information and Event Management*
			- Recolecta y almacena logs
			- Correlaciona eventos para detectar amenazas
			- Provee dashboards e informes de seguridad
			- Wazuh actúa como SIEM porque:
				- Recolecta eventos de seguridad (por ejemplo: inicio de sesión sospechoso, cambio de archivos, ejecución de procesos, etc)
			- **Preguntas**
				- Cual es la diferencia entonces entre XDR y SIEM
					- Como trabajan en conjunto
				- Como es el flujo de trabajo complejo de Wazuh
				- La única fuente de la protección SIEM son los logs?
					- Monitorea constantemente la terminal?
				- Toma acción o solo notifica
				- la XDR no monitorea los logs? O es como un doble chequeo
					- Es por eso que se necesita complementarla con una protección SIEM?
				- En la notificación, a que se re refiere con SIEM externos
	- Wazuh permite:
		- Instalar agentes en cada *endpoint*
		- Recibir logs de red, firewalls, email gateways, servicios en la nube
		- Correlacionar esos eventos en su motor central (el servidor Wazuh)
		- Aplicar reglas para detectar comportamientos anómalos en conjunto
		- Ejecutar acciones automáticas cuando se detecta un patrón
	- Está compuesto por un agente universal y 3 componentes centrales
		- El server Wazuh
		  logseq.order-list-type:: number
		- El indexador Wazuh
		  logseq.order-list-type:: number
		- El dashboard Wazuh
		  logseq.order-list-type:: number
	- Es gratis y open source
	- Se necesita amazon linux, CentOS, Red Hat Enterprise o ubuntu para instalar el servidor central
	- ## Infraestrcutura
		- El servidor central solo se puede instalar en amazon linux, CentOS, Red Hat Enterprise o ubuntu pero los agentes centrales de cada endpoint en cualqueir sistema operativo
		- El dashboard se hostea en el servidor central y luego puede ser accedido a través de la web por cualquier computadora
		- Los endpoints no tienen acceso  a la información recopilada
		- Los endpoints no se "enteran" si ocurre alguna amenza. Simplemente el servidor dispara una alerta
		-
		- **Preguntas**
			- DONE El servidor central solo se puede instalar en amazon linux, CentOS, Red Hat Enterprise o ubuntu pero los agentes centrales de cada endpoint en cualqueir sistema operativo?
			  :LOGBOOK:
			  CLOCK: [2025-06-03 Tue 16:41:06]--[2025-06-03 Tue 16:41:08] =>  00:00:02
			  :END:
			- DONE El servidor incluye el dashboard o hay que instalarlo a parte?
			- DONE El dashboard solo se encuentra en la computadora central?
			- DONE Las computadoras conh los endpoints tienen acceso a la información recopilada? o por lo menos a la suya?
			  :LOGBOOK:
			  CLOCK: [2025-06-03 Tue 16:47:25]--[2025-06-03 Tue 16:47:26] =>  00:00:01
			  :END:
			- DONE Se enteran cuando sucede algo sospechoso o hay alguna amenaza? o la notificación solo le llega al servidor?
			- Cual es la diferencia entre wazuh y un antivirus convencional
				- Un firewall es lo mismo que un antivirus?
			- En qué computadora se suele instalar la plataforma central?
				- tiene que ser una potente?
				- En la del dueño de la empresa? en al del encargado de la seguridad?
				- Tiene que ser una mucho mas inaccesible (mas asegurada) que el resto?
			-
	-