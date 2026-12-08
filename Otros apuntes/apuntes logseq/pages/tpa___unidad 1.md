## Introducción
	- **Teoría de control** --> *"Campo interdisciplinario entre ingeniería y matemática que trata el comportamiento de sistemas dinámicos"*.
	- **Teoría general de Sistemas**
		- Desarrollada por Ludwig Von Bertalanffy en 1948
		- ==Ideas mas relevantes==
			- Los sistemas están formados por diferentes elementos, cada uno de los cuales conforma a su vez un subsistema de menor jerarquía
			  logseq.order-list-type:: number
			- Un subsistema de control automático posee subsistemas conformados por dispositivos, que efectúan acciones de control, corrección de procesamiento y medición de la variable que se desea regular para obtener el comportamiento deseado.
			  logseq.order-list-type:: number
			- Los sistemas son dinámicos, esto significa que reciben permanentemente estímulos de su entorno. Se traduce como la tendencia que tiene un sistema a permanecer en equilibrio.
			  logseq.order-list-type:: number
	- Al ser los **sistemas de control** dinámicos, están expuestos a perturbaciones, tanto de orden intrno como externo, que puede afectar el grado de equilibrio en su funcionamiento.
		- Al aplicar la **Teoría General de Sistemas** a los sistemas de control es importante identificar las relaciones que existen entre sus diferentes componentes, determinar qué factores del entorno o perturbaciones (luz, ondas elctromagnéticas, etc.) pueden incidir en su comportamiento y, de esta manera, poder determinar bajo qué condiciones el sistema opera en régimen estable.
	- El concepto de **isomorfismo** sostiene que si se elabora un modelo que permita explicar y comprender la estructura de un sistema en particular, el mismo podría aplicarse para estudiar un sistema de diferente naturaleza pero que se comporte en forma similar.
		- En consecuencia si se cono se la **función de transferencia** de un sistema se puede predecir cómo se comportará el otro sistema que se desea estudiar, por analogía
		- Si se conoce su comportamiento se pueden planificar acciones y tomar decisiones al respecto
	- Los sistemas se estudian mediante *modelos* para  los cuales hay que definir:
		- Los límites y el alcance del sistema en estudio
		  logseq.order-list-type:: number
		- Los componentes o subsistemas
		  logseq.order-list-type:: number
		- Las relaciones entre los diferentes subsistemas
		  logseq.order-list-type:: number
		- Las relaciones entre cada susbsistema y los elementos del entorno.
		  logseq.order-list-type:: number
	- ==Para elaborar un *modelo* de un sistema de control se deben definir los siguientes elementos==
		- Definición del sistema y objetivo
		  logseq.order-list-type:: number
		- Componentes del sistema: control, corrección, proceso y medición
		  logseq.order-list-type:: number
		- Determinación del valor esperado de respuesta
		  logseq.order-list-type:: number
		- Determinación del error
		  logseq.order-list-type:: number
		- Condiciones de estabiildad
		  logseq.order-list-type:: number
		- Perturbaciones posibles que pueden afectar al sisetema
		  logseq.order-list-type:: number
		- Hallar la función transferencia del sistema
		  logseq.order-list-type:: number
		- Con estos elementos podremos construir el modelo matemático, representando la función de transferencia, y el modelo gráfico mediante un diagrama de bloques, que permite describir el comportamiento del sistema
- ## Teoría cibernética
	- *"Ciencia de la comunicación y el contro lde animaels y máquinas"*
	- El concepto fundamental de la **Teoría cibernética** se basa en el principio de *realimentación de los sistemas*, que permite su autorregulación.
		- Permite que se tomen decisiones y controlen sus acciones
		- La señal de salida  se compara con la de entrada
			- El resultado de dicha comparación se aplica para controlaar la nueva salida y mantener la respuesta en el nivel deseado.
- ## Teoría moderna de control
	- ### Modelo clásico de un Sistema de Control
		- ![image.png](../assets/image_1755789357228_0.png)
		- **Señal de entrada:** valor de referencia de la variable a controlar
		- **Comparador:** este elemento compara el valor de la señal de referencia con el valor medido de lo que se obtiene a la salida.
		- **Elemento de control:** cuando recibe la señal de error a su entrada decide que acción tomar.
		- **Elemento de corrección:** realiza el cambio en el proceso.
		- **Proceso:** sistema en el cual se va a controlar la variable
		- **Elemento de medición:** proporciona la señal de realimentación al comparador. Dicha señal proviene de medir la salida del sistema.
		- **Señal de error**: señal de entrada de referencia +- señal de realimentación.kl
		- **Reailmentación positiva**
			- El sistema evouciona a medida que se retroalimenta
			- Amplifica la respuesta original
		- **Realimentación negativa**
			- El sistema evoluciona, compensando el resultado de la respuesta original.
			- Presenta un comportamiento estable
			- Se opone a los cambios que puedan modificar los valores esperados
	- ### Clasificación de los sistemas de control
		- Según el tipo de función matemática que describe su comportamiento
			- Sistemas no lineales
			- Sistemas lineales
		- Según el tipo de respuesta
			- Sistemas contínuos
			- Sistemas Discretos
	-
	- Si por ejemplo se quieren controlar 3 variables de un motor, se coloca un punto en el espacio en donde cada eje representa una variable. El punto indica valor actual de las 3 variabes que siempre se debe encontrar dentro de un cubo que especifica el rango aceptable de las 3 variables
	-
-
- ---
- # Temas importantes/desarrollos
	- ## Ideas teoría general de sistemas
	- ## Modelo clásico de un sistema de control
	- ## Clasificación de los sistemas de control
	- ## Modelo de capas de un sistema de control
	- ## Definiciones
		- ### Planta
		- ### Proceso
		- ### Sistemas
		- ### Perturbación
		- ### Control retroalimentado
		- ### Sistema de control retroalimentado
		- ### Servomecanismo
		- ### Sistema de regulación automática
		- ### Sistema de control de procesos
		- ### Sistema de control adaptable
		- ### Sistema de control de aprendizaje
	- ## Dominio de la frecuencia
	- ## Modelos de sistemas de control mediante bloques funcionales
		- ### Sistemas con entradas múltiples
	- ## Diagrama de flujo de señales
	-