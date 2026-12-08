---
aliases: ["asi/unidad 2 - admin de recursos SI-TI/puigjaner"]
materia: ASI
tags: ["asi"]
---

## Capitulo 1

- Evaluación del rendimiento de un sistema informático --> medida de cómo un software determinado está utilizando el hardware con una determinada combinación de programas, que constituyen lo que se denomina carga del sistema.
- La mayor dificultad de la evaluación es que la carga real se un sistema informático cambia continuamente
- Las actividades que forman parte del estudio del comportamiento de un sistema se denominan de *evaluación de sus prestaciones*.
- Las prestaciones de un sistema son el criterio clave en el diseño, selección, compra y uso de un sistema informático.

### Necesidad de la evaluación de prestaciones

- Consecuencia natural del aumento de la potencia y de la complejidad de los sistemas informáticos.
- Necesaria cuando un diseñador de sistemas quiere comparar un cierto número de diseños alternativos y encontrar el mejor.
- Otro de los objetivos es encontrar los factores que impinden un funcionamiento adecuado. Como los ==cuellos de botella==

### Magnitudes que se deben medir

- Consumo de tiempo
- Utilización de recursos o dispositivos
- Trabajo redalizado por el sistema o componentes del mismo

#### Variables externas

- Productividad o *throughput*
- *Capacidad*
- *Tiempo de respuesta*

#### Variables internas

- Factor de utilización de un componente
- Solapamiento de componentes
- *Overhead*
- Factor de carga de multiprogramación
- Factor de ganancia de multiprogramación
- Frecuencia de fallo de página
- Frecuencia de *swapping*

### Magnitudes que caracterizan la carga

> [!todo] Consideración
> Sección vacía: solo el título. Ver cómo se caracteriza la carga en el Capítulo 3 de esta misma nota.

### Sistemas de referencia

#### Sistema por lotes o *batch*

- El ordenador se queda por la noche en marcha ejecutando una serie de programas que se dejan almacenados en memoria
- *turnaround time*
- Productividad

#### Sistema transaccional

- Un conjunto de terminales remotos conectados al sistema interaccionan con un conjunto determinado de programas
- Cada interacción constituye lo que se denomina una transacción.
- Tiempo de respuesta
	- Tiempo de reacción
	- Tiempo de ejecución
	- Tiempo de retorno

#### Sistema interactivo o por demanda

- Acceden a él desde terminales remotos teniendo acceso a la totalidad del SO.
- Despues de un tiempo de reflexión, el usuario da una orden al terminal que pasa a procesarse.
- Tiempo de resupesta
	- Tiempo de reacción
	- Tiempo de ejecución
	- Tiempo de retorno
- Productividad

### Técnicas mas comunes a la hora de evaluar un sistema

#### Monitorización

- Los monitores permiten seguir el comportamiento de los principales elementos de un SI cuando éste se halla sometido a una carga de trabajo determinada.
- También permiten determinar la aproximación de una carga de *benchmark* a la carga real, obtener datos para la construcción de modelos y su validación postaerior.

#### Modelado

- Se utiliza cuando se trata de evaluar el comportamiento de un sistema en el que hay algún elemento (sw o hw) que no está instalado.
- Se fundamentan en la teoría de colas
1. Técnicas de simulación
2. Técnicas analíticas
- La mayor dificultad es la obtención de datos lo suficientemente precisos

#### *Benchmarking*

- Comparar SI frente a una carga característica de una instalación concreta, efectuándose la comparación, básicamente, a partir del tiempo necesario para su ejecución
- Mayores dificultades:
	- Determinar la carga característica
	- Valorar el aprovechamiento que hacen los programas

## Capitulo 2

### Monitores

- Herramienta utilizada para observar la actividad de un SI mientras es utilizado.
- Observan el comportamiento, recogen datos estadísticos, analizan los datos y presentan los resultados
- Se habla de monitorización y no de medición pq no siempre se pueden repetir ni las condiciones ni el resultado, sino que solo se hace un seguimiento del comportamiento

### Características

- Sobrecarga o interferencia
- Precisión
- Resolución
	- Frecuencia a la que se pueden detectar y registrar los datos
- Ámbito o dominio de medida
	- Tipo de acontecimientos que puede detectar
- Anchura de entrada
- Capacidad de reducción de datos
- Compatibildad
- Coste
- Facilidad de instalación
- Facilidad de utilización
- Monitorización continua durante la operación
- Presentación orientada a la aplicación
- Integración
- Realimentación

#### Conceptos de medida

- Tratar cuantitativamente a los fenómenos

#### Clasificación de monitores

- **Según su implantación**
	- Software
		- Programas o ampliaciones del SO
	- Hardware
		- Dispositivos electrónicos que se conectan a determinados puntos del sistema
		- Detectan señales eléctricas
	- Híbridos
		- Combinación de los anteriores
		- Añaden sobre el SO una parte muy pequeña de código que envía información al monitor hw.
	- Si la cantidad de datos que se espera es muy elevada,  lo apropiado es utilizar un monitor hw que incorpore almacenamiento secundario
	- Los monitores hw tienen practicamente interferencia nula
	- ![[ASI - Unidad 2 - Puigjaner - 01.png]]
- **Según su mecanismo de activación**
	- De eventos
		- Se activan por la aparición de ciertos eventos
		- Si el evento se da con frecuencia, la sobrecarga es elevada
	- De muestreo
		- Se activan a intervalos fijos o aleatorios
- **Según su forma de mostrar los resultados**
	- En tiempo real
		- Procesan los datos a medida que los recibe
		- Presenta resultados parciales para mostrar la evolución del sistema
	- *Batch*
		- Una vez que termina el período de recolección, se procesa dicha información

## Capitulo 3 - caracterízación de la carga

- **Carga** --> demandas que realizan los usuarios de un sistema (programas, datos, órdenes, etc) durante un intervalo de tiempo.
- La carga está continuamente fluctuando
- La carga interacciona consu entorno
- Es necesario definir cuantitativamente la carga de un sistema
- Características que se busca en la carga
	- Reproductibildad
	- Compacidad
	- Compatibildiad
	- Representatividad
	- Flexibilidad (fácil y barata de modificar)
	- Independencia del sistema
- **Sesión de medida** --> intervalo de tiempo en que se realiza un experimento
	- No tiene por qué ser continua en e ltiemop

### Representatividad de un modelo de carga

- A nivel físico
	- Consumo de los recursos de hw y sw
- A nivel virtual
	- Recursos del sistema a nivel lógico
	- ej:
		- número de sentencias de cada tipo de lenguaje de alto nivel
		- Accesos a archivos
- A nivel funcional
	- Aplicaciones que la componen
- A nivel de comportamiento
- Capacidad de modelo

### Cargas de prueba

- ![[ASI - Unidad 2 - Puigjaner - 02.png]]

## Capitulo 4

- **Teoría de colas** --> permite determinar e ltiempo que un trabajo pasa esperando en las distintas colas del sistema.
	- Combinandolos, se podrá predecir el tiempo de respuesta
- servidor --> recurso del sistema (hw)
- cola --> cola (sw)
- Resolución o evaluación analítida
- El objetivo es llegar a establecer relaciones entre las variables que caracterizan al carga y las que miden el comportamiento
	- Es decir como afecta la carga al comportamiento
- El modelo operacional parte de hipótesis cuya veracidad puede establecerse sin duda por medida.
- Es importante tener presente que las magnitudes que caracterizan el comporamiento de un sistema y que permiten su control están relacionadas entre sí.
	- Permite poner de manigiesto de forma simple algunas relaciones fundamentales entre dichas magniutudes

### Estación de servicio

#### Variables operacionales

- Básicas
- Deducidas

### Redes de colas

- Para modelar un sistema o subsistema se suele utilizar un conjunto de estaciones de servicio relacionadas entre sí, denominadas *red de colas*

#### Abiertas

#### Cerradas

#### Mixtas

> [!todo] Consideración
> "Variables operacionales" (básicas y deducidas) y los tipos de red (abiertas, cerradas, mixtas) están sin contenido. Las definiciones y las leyes operacionales están en [[ASI - Unidad 2 - Molero]].

### Ley de Little

- El número medio de peticiones en el sistema es igual a la productividad del sistema por el tiempo medio de residencia de cada petición en el mismo

## Capitulo 6

- **Benchmark** --> son programas utilizados para medir el rendimiento de un sistema informático o de alguna de sus partes.
- SU finalidad puede ser variada
	- comparación de sistemas
	- Sintonización
	- Planificación de su capacidad

### Definición y necesidad de *benchmarks*

- Principales motivos que provocaron su aparición
	- Adquisición de equipos
	- Sintonización de sistemas
		- Cuando se quiere mejorar el rendimiento de un sistema que ya está en funcionamiento
		- En rasgos generales la sintonización consiste en la eliminación de cuellos de botella
	- Evaluación del rendimiento del sistema
	- Planificación de al capacidad de una sistema
		- Llevan el rendimiento hasata el límite

### Errores comunes en el *benchmarking*

- Representar en al carga de test solo los comportamientos medios
- Controlar de manera inadecuada el nivel de carga
- Ignorar los efectos de la caché
- Ignorar el overhead del monitor
- No validar las medidas
- No asegurar las mismas condicionees iniciales
- No medir las prestaciones del transitorio
- Recoger muchos datos pero realizar poco analisis

## Capitulo 7 - mejora de las prestaciones

- Concepto de sintonización

### Étapas del método de mejora

- ![[ASI - Unidad 2 - Puigjaner - 03.png]]

#### Definición de los objetivos

- Los objetivos determinarán el método que se utilizará para analizar las prestaciones del sistema, la cntidad de recursos que es preciso emplear y la forma de justificar la inversión

#### Caracterización de la carga

- Se suele intentar fragmentar el tiempo total transcurrido en los tiempos que pasa el sistema ocupado en las distintas actividades
- A partir de ese análisis se podrán determinar las principales características de la carga

#### Selección de la instrumentación

- Medir todo aquello que pueda tener influencia sobre los objetivos del estudio
- Recoger datso acerca de la actividad del sistema empleando las técnicas e instrumentación adecuadas.
- puede ser
	- Hw
	- Sw
	- Carga
- ![[ASI - Unidad 2 - Puigjaner - 04.png]]

#### Diseño y planificación de la sesiónt de medida

#### Validación

> [!todo] Consideración
> "Concepto de sintonización", "Diseño y planificación de la sesión de medida" y "Validación" no tienen contenido. Para sintonización ver la definición en Capítulo 6 (eliminación de cuellos de botella).
