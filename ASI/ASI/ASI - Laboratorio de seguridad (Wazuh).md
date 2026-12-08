---
aliases: ["asi/laboratorio seguridad"]
materia: ASI
tags: ["asi"]
---

## Wazuh

- Está diseñado mas que nada para monitorear y alertar, más que para ejecutar acciones automatizadas de respuesta

  > [!warning] Consideración
  > Contradice lo que se describe después: Wazuh incluye Active Response y ejecuta acciones automáticas (bloquear IP, matar procesos, ejecutar scripts), aunque por defecto solo informa. Reformular: monitorea y alerta por defecto; la respuesta automática es configurable.

- Wazuh destaca como un SIEM avanzado y potente aunque si se requiere un XDR se debe recurrir a uno externo.
	- Tiene buenas integraciones con:
		- CrowdStrike Falcon
		- Microsoft Defender XDR
		- SentinelOne XDR
		- OSQery
	- No cuenta con IA

  > [!warning] Consideración
  > Contradicción: aquí se dice que para un XDR hay que recurrir a uno externo, pero más abajo se lo presenta como plataforma que "provee XDR unificada y protección SIEM" y que correlaciona múltiples fuentes. Definir una postura (por ej.: cubre funciones de tipo XDR, pero no reemplaza a un EDR/XDR comercial). "No cuenta con IA" es una afirmación absoluta sin fuente: verificar y fechar.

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

			  > [!warning] Consideración
			  > Simplificación imprecisa: un EDR sí recolecta telemetría de muchos endpoints en una consola central y puede compararlos. Lo que distingue al XDR es el alcance de las fuentes (además del endpoint integra red, correo, nube e identidad). Reformular el contraste por alcance, no por "aislamiento".

			- Por otro lado XDR no solo analizxa los endpoints, sino que correlaciona información de múltiples fuentes
				- Puede correlacionar eventos dispersos y entender que están conectados
					- Ver si un archivo malicioso fue copiado desde un equipo a otro
					- Detectar si un mismo proceso o IP está atacando varios endpoints
					- Saber si un mismo usuario inicia sesión en varias máquinas en segundos --> posible robo de credenciales
				- Da una visión completa del ataque, desde el primer movimiento en la red hasta el impacto final en el endpoint
				- Permite respuestas mas inteligentes. Responder de forma coordinada
					- Aislar todos los endpoints afectados
					- Enviar alertas al administrador
					- Detener au
					- tomáticamente los procesos maliciosos en todos los equipos al mismo tiempo
					- Bloquear una IP en el firewall corporativo si afectó múltiples sistemas
				- Reconstruir una cadena de ataque
					1. El atacante entra por un endpoint
					2. Se mueve lateralmente a otro
					3. Eleva privilegios
					4. Extrae información o instala *ransomware*
		- no solo protege endpoints, sino que integra datos de múltiples fuentes: red, correo electrónico, nube servidores, etc.
		- El objetivo es detectar, investigar y responder a amenazas de forma mas efectiva y coordinada
		- Wazuh ofrece una ==plataforma centralizada== donde recopila y correlaciona información de diferentes istemas (SOs, firewalls, IDS/IPS, aplicaciones, etc) para brindar visibilidad completa y permitir respuestas automatizadas o guiadas frente a amenazas.
			- Esta plataforma centralizada se encarga de:
				1. **Recibir información de todos los endpoints**
					- Cada computadora, servidor o dispositivo con el ==agente wazuh== instalado le envía:
						- Actividad de procesos cambios en archivos
						- Logs del sistema
						- Alertas de malware, accesos, comandos ejecutados, etc.
						- ==Cada agente Wazuh funciona como un monitor de eventos locales de donde está instalado==
				2. **Recibir información de otras fuentes**
					- Firewalls, switches, balanceadores de carga
					- Servidores de correo
					- Servidores en la nube (AWC, Azure, etc)
					- SIEMs externos o sistemas de autenticación
				3. **Correlacionar los eventos**
					- Aplica un motor de reglas (basado en tiempo, coincidencias, patrones)
					- Determina si varios eventos pequeños forman parte de una incidente más grande
				4. **Generar alertas y tomar acción**
					- PUede enviar alertas por email, slack, o integrarse cvon otras herramientas
					- Guarda todo el historial en una base de datos central para auditoría y análisis forense.
			- ==**Componentes de la plataforma centralizada**==
				1. Servidor Wazuh
					- Recibe atos de los agentes
					- Detecta
					- Coordina respuestas
					- Maneja la configuración de los agentes
					- Sería una especie de orquestador central
				2. Wazuh Indexer (basado en OpenSearch)
					- Se encarga de indexar y almacenar los datos (como un motor de búsqueda)
					- Se utiliza para
						1. Consultas manuales por el usuario
							- “Mostrar todos los procesos sospechosos en los últimos 30 minutos”.
							- “Buscar conexiones salientes al puerto 4444”.
						2. Soporte interno para el dashboard
							- Filtrar por severidad, agente, tipo de evento, etc
				3. Wazuh Dashboard
				4. Base de Datos Local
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
					- detecta que alguien intenta acceder a archivos del sistema sin permisos --> ejecuta una acción para bloquear al usuario temporalmente.
		- **Preguntas**
			- [x] también toma acción o solo informa?
			- [x] A que se refiere con servicio?
			- [x] En qué se fijaba el EDR, ol cual era su fuente de datos cuando se refiere a que protegía endpoints. Solo la red?
			- [x] Lo que hace esa plataforma centralizada que se menciona es recopilar toda la información de todos las fuentes de todos los endpoints en un solo lugar?
				- La plataforma es lo mismo que el servidor? forma parte del servidor?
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

			  > [!todo] Consideración
			  > Estas preguntas no tienen respuesta registrada (a diferencia de las tildadas). Varias se responden con lo ya escrito: el SIEM centraliza y correlaciona logs/eventos; el XDR amplía el EDR con detección y respuesta coordinada sobre endpoint, red, correo y nube; "SIEM externos" es enviar alertas a otro SIEM ya existente en la organización. Completar las respuestas.

- Wazuh permite:
	- Instalar agentes en cada *endpoint*
	- Recibir logs de red, firewalls, email gateways, servicios en la nube
	- Correlacionar esos eventos en su motor central (el servidor Wazuh)
	- Aplicar reglas para detectar comportamientos anómalos en conjunto
	- Ejecutar acciones automáticas cuando se detecta un patrón
- Está compuesto por un agente universal y 3 componentes centrales
	1. El server Wazuh
	2. El indexador Wazuh
	3. El dashboard Wazuh

  > [!question] Consideración
  > Inconsistencia: aquí son 3 componentes centrales (server, indexer, dashboard), pero la lista "Componentes de la plataforma centralizada" de más arriba suma una "Base de Datos Local" como cuarto (parece un módulo interno del servidor, no un componente independiente) y deja "Wazuh Dashboard" sin describir. Unificar y completar.

- Es gratis y open source
- Se necesita amazon linux, CentOS, Red Hat Enterprise o ubuntu para instalar el servidor central

### Infraestrcutura

- El servidor central solo se puede instalar en amazon linux, CentOS, Red Hat Enterprise o ubuntu pero los agentes centrales de cada endpoint en cualqueir sistema operativo
- El dashboard se hostea en el servidor central y luego puede ser accedido a través de la web por cualquier computadora
- Los endpoints no tienen acceso  a la información recopilada
- Los endpoints no se "enteran" si ocurre alguna amenza. Simplemente el servidor dispara una alerta

  > [!question] Consideración
  > Matizar: el agente corre localmente (genera y lee logs, monitorea archivos y ejecuta las respuestas de Active Response en el propio endpoint, p. ej. bloqueo de IP o de usuario), así que el endpoint sí "actúa". Lo que no ve es el panel ni las alertas centralizadas. Aclarar de qué acceso se habla.

- **Preguntas**
	- [x] El servidor central solo se puede instalar en amazon linux, CentOS, Red Hat Enterprise o ubuntu pero los agentes centrales de cada endpoint en cualqueir sistema operativo?
	- [x] El servidor incluye el dashboard o hay que instalarlo a parte?
	- [x] El dashboard solo se encuentra en la computadora central?
	- [x] Las computadoras conh los endpoints tienen acceso a la información recopilada? o por lo menos a la suya?
	- [x] Se enteran cuando sucede algo sospechoso o hay alguna amenaza? o la notificación solo le llega al servidor?
	- Cual es la diferencia entre wazuh y un antivirus convencional
		- Un firewall es lo mismo que un antivirus?
	- En qué computadora se suele instalar la plataforma central?
		- tiene que ser una potente?
		- En la del dueño de la empresa? en al del encargado de la seguridad?
		- Tiene que ser una mucho mas inaccesible (mas asegurada) que el resto?

		  > [!todo] Consideración
		  > Preguntas abiertas sin responder. Respuesta corta: firewall (filtra tráfico) y antivirus (detecta malware en el host) son cosas distintas, y Wazuh no reemplaza a ninguno: los complementa con monitoreo y correlación. El servidor va en un host dedicado y endurecido (no en la PC de una persona), con recursos acordes al volumen de eventos y acceso restringido.
