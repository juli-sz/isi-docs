---
aliases: ["tpa/unidad 5 (evolución de la tecnología)"]
materia: TPA
tags: ["tpa"]
---

- Un stack de IoT consta de 4 elementos
	1. Dispositivos
	2. Gateway
	3. Plataformas IoT
	4. Aplicaciones
- **Transductor** --> dspositivo que convierte energía de una forma a otra. Dos tipos
	1. Sensores
		- detecta o mide un a cantidad física específica y la convierte en otra forma. Generalmente pulsos eléctricos
	2. Actuadores
		- Recibe una señal y pone algo en movimiento para actuar sobre o dentro de un entorno
		- Actuador térmico
		- Actuadcor eléctrico
		- Actuador hidrólicoz
		- Actuador neumático
- Los dispositivos IoT necesitan inteligencia --> microcontroladores

> [!question] Consideración
> Se puede enlazar con [[TPA - Laboratorio - Microcontroladores]] para el detalle de qué es un microcontrolador.

- Comunicación
	1. Unidireccional
	2. Local
	3. Bidireccional
- Selección de un dispositivo IoT
	- Movilidad Alimentación
	- Potencia de procesamietno
	- Transmisión de datos:
	- Conexión
	- Densidad
- ==**Gateway IoT**==
	- Dispositivo que se encuentra entre un dispositivo IoT y una plataforma IoT
	- Pueden ser HW o SW
	- Funciones:
		1. Conectividad
		2. Traducción de protocolos
		3. Agregación y preprocesamiento de datos
		4. Cifrado
		5. Gestión
		6. Control remoto

## Estándares y protocolos de red

- Protocolos de red
- Protocolos de datos
	- MQTT
	- CoAP
	- XMPP
- **Tipos de redes de IoT**
	1. Redes de corto alcance y bajo consumo (LAN)
		- Indicadas para hogares, oficinas y otros entornos de tamaño reducido. Normalmente, necesitan baterías pequeñas y su uso suele resultar económico.
		1. Bluetooth
			- Envía señales de voz y datos hasta una distancia de 10 metros y es ideal para la transferencia de datos de alta velocidad

			  > [!warning] Consideración
			  > Dato dudoso: Bluetooth no es de "alta velocidad" (ni BLE ni clásico, frente a Wi-Fi) y los ~10 m corresponden a clase 2. En IoT se destaca por bajo consumo (BLE), no por velocidad.

		2. NFC
			- Conjunto de protocolos para la comunicación entre dos dispositivos electrónicos que se encuentren a una

			  > [!todo] Consideración
			  > Texto cortado: falta la distancia (NFC opera a pocos centímetros, ~4 cm).

		3. WI-FI/802.11
		4. Z-Wave
		5. Zigbee
	2. Redes de área extensa de bajo consumo (LPWAN)
		- 4G LTE para IoT
		- 5G para IoT
		- Cat-0
		- Cat-1
		- LoRaWAN
		- LTE Cat-M1
		- Banda estrecha o NB-IoT/CAT-M2

		  > [!warning] Consideración
		  > NB-IoT corresponde a LTE Cat-NB1/NB2, no a Cat-M2; LTE Cat-M1 (LTE-M) y NB-IoT son tecnologías distintas. Además 4G/5G genéricos, Cat-0 y Cat-1 no son estrictamente LPWAN.

		- Sigfox

## Zigbee

## LoRaWAN

> [!todo] Consideración
> Faltan las descripciones de Zigbee y LoRaWAN (secciones vacías), "Protocolos de red" sin ítems y Wi-Fi, Z-Wave y Zigbee sin explicación.
