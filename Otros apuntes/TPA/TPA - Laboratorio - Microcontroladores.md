---
aliases: ["tpa/Laboratorios/Microcontroladores"]
materia: TPA
tags: ["tpa"]
---

- Dispositivo que integra en un mismo paquete
	- CPU
	- RAM
	- Interfaces de entrada/salida
- Usualmente en formato DIP (Dual In-Line Package) o SMD (Surface-Mount Device)
- Se utilizan porque son mucho mas baratos que los microprocesadores
- Sus aplicaciones necesitan muy poco poder de procesamiento
- Los microcontroladores están diseñados para una aplicación específica, en un dispositivo específico
- **Arduino**
	- Plataforma abierta de electrónica basada en microcontroladores
		- Open Source Hardware
		- Open Source Software
	- Además de la placa necesitaríamos:
		- Reguladores de voltaje
		- Interfa serial sobre USB
		- Pines E/S
		- Botones
		- Leds de indicación
		- Cristal de referencias
	- Facilidad de programaci'no
- El voltaje operativo es el voltaje de la corriente que la placa interpreta como un 1 lógico.
- Raspberry es otra empresa
	- Utiliza un dialecto que es un subset de python. Tiene una versión por cada modelo de microcontrolador

	  > [!question] Consideración
	  > Ambiguo: "Raspberry" abarca la Raspberry Pi (placa con microprocesador y Linux, donde se usa Python completo) y la Raspberry Pi Pico (microcontrolador). El dialecto subset de Python es **MicroPython** y corresponde a las placas tipo Pico. Conviene aclarar de cuál se habla y que Arduino se programa en C/C++.

- **Protoboard**
	- se utiliza para conectar el microcontrolador con los sensores y los otros componentes
	- Placa con orificios utilizada para hacer prototipos de circuitos eléctricos
	- Posee rieles alimentación, usualmente conectados a una fuente, diseñadoos para alimentar una gran cantidad de componentes al mismo tiempo
- **Conversor digital analógico** (DAC)
	- Convierte valores discretos (digitales) en valores contínuos (analógicos)
	- Por ejemplo una placa de audio
	- Son muy caros y por eso para los microcontroladores inventaron los PWM (Pulse Width Modulation)
		- Logra valores entre el voltaje operativo y 0v según la porción de tiempo que permanezca encendido en un ciclo a una frecuencia muy elevada

		  > [!question] Consideración
		  > PWM no genera un voltaje analógico real: emula el valor promedio mediante el ciclo de trabajo (duty cycle), y normalmente necesita un filtro pasa bajos (RC) o una carga lenta (LED, motor) para "suavizarlo". Conviene aclararlo para no confundirlo con un DAC.

