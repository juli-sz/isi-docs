- Consejos para rendir práctica
	- No utilzar extend ni include para los casos de uso
	- Si tengo dudas acerca de si tengo que considerar algo que dice en el escenario como acción que realiza el sistema. fijarme si utiliza palabras como notificar, alertar, etc.
	- Ver si en la descripción del escenario hay frases que explícitamente especifican un actor y una acción que realiza (caso de uso).
	- Evitar utilizar las palabras gestión y administración para los títulos de los casos de uso.
	- Siempre poner un actor "padre" del que se desprendan todos, que tenga los casos de uso de registrarse y autenticarse
-
- ## Resolución diagramas de secuencia
	- Para buscar en la lista de algo de utiliza el bloque *LOOP* y la entidad es por ejemplo LTU[U]:usuarios.
		- En donde el número de iteraciones sería un [for each U  in LTY] y en cada iteración se solicita cierto dato para encontrar algo.
		- Me parece que cuando nosaotros hacíamos eso, traiamos la instancia de la lista y luego  mandabamos el mensaje del get a la entidad en sí para chequear si se cumple la condición que estabamos buscando. En los modelos que vi simplemente obtienen de una el atributo que buscan y lo comparan (hacen un paso menos)
	- Para un if era *OPT* y para un if-else un *alt*
	- Se puede poner un *BREAK* para salir de un loop
		- Una alternativa es poner un opt que si se cumple la condición se haga algo.
	- Chequear como eran la notación de las flechas y cuando se usaba cada una
	- Chequear como era el tema de poner las entidadades de UI y controlador. Y también lo que siempre se hace al principio y al final de una secuencia.
	- Chequear como se crea una nueva entidad, y como se agrega a la lista de todas las entidades de esa clase.
	- Se pone la personita a la derecha del todo y va a representar las interacciones que tiene con la interfaz
		- El caso de uso csomienza con el actor creando el controlador (CTRL) y luego el último crea la UI.
		- ![image.png](../assets/image_1748864730965_0.png)
		- quizá el CTRLSession no es tan necesario
	- Lo primero que se hace (luego de inicializar el controlador y la UI) es que el controlador manda un mensaje al sistema para comenzar el caso de uso, o la primer acción que requiere el caso de uso
	- El que ejecuta o tiene los "métodos principales del CU" es el objeto del sistema, que son llamados desde la controladora. Luego, el sistema llama por debajo a todos los métodos de las diferentes clases que necesite para completar la tarea
	- La CTRL lo único que hace es llevar y traer datos desde y hacia el sistema.
	- La UI lo único que hace es mostrar mensaje al usuario y capturar lo que el mismo ingresa
	- Al terminar el CU, la CTRL destruye la UI y  luego el "exterior" (el mismo que la creó) destruye la CTRL.
	- Los "mensajes" que van desde al UI hacia el actor, es lo que se muestra por pantalla
	- Los "mensajes" que van desde la CTRL hacia la UI son los métodos para mostrar esos mensajes y capturar esas respuestas deseadas.
	- Dudas
		- Como accedo al clietne que está participando del CU, con la CTRLSesion?
		- Como cobro?
		- Como puedo chequear el objeto con el que está asociado un objeto
		- Como puedo modificar un objeto que ya existe y que ya tengo referenciado
		- Cuando quiero agregegar un objeto asociado con otro solo pongo add(objeto) o addClase(objeto)?
- ## Resolución tarjetas CRC
	- Se pone como propósito qué es lo que representa la clase en el dominio del sistema
	- En comunicación, con qué otras clases se relaciona
	- En responsabilidad qué almacena y a quién conoce
- ## Resolución Casos de Uso
	- ### Resolución descripción de CU
		- Siempre al final del camino estándar poner FIN CU como último punto
		- Para los caminos alternativos:
			- Se pone el número del paso en donde se bifurca, y una letra (a)), si hay otro camino alternativo que se bifurca en el mismo paso, se sigue con la letra b
			- Luego para los pasos dentro de camino alternativo, se pone la letra, seguido del número de paos
				- Ejemplo
					- 3. a) cliente ingresa mal un dato
						- a) 1. el sistema solicita que se ingrese el dato
						- a) 2. El usuaario ingresa el dato
			- Siempre al final de un camino alternativo se poner "vuelve a n", como número de paso en el que vuelve al camino estándar para seguir con ese flujo. Puede volver al último punto que es el de fin del CU si es que el cu termina en el camino alternativo.
- ## Resolución diagrama de navegación
-
- ## Resolución informe
-
- ## Resolución warnier
-
- ## Resolución pantallas
- ## Resolución máquina de estados
  :LOGBOOK:
  CLOCK: [2025-06-02 Mon 19:04:15]--[2025-06-02 Mon 19:04:17] =>  00:00:02
  :END:
	- El estado inicial es un punto negro
	- El final es un punto negro con un aro que lo rodea
	- Los estados se representan como un cuadrado redondeado con su nombre en el medio
		- Se los deduce igual que en un autómata de sintaxis
	- Las transiciones simplemente pueden ir con lo que debe pasar para que se cambie de un estado al otro. Se representan con flechas
		- también pueden ir acompañadas, entre cochetes, por las condición o las característica que debe tener el sucedo para que se de dispare la transiciónxcv
		- Y se puede poner una acción luego de una / que define lo que se hará además de cambiar de estado
- # 2023-04,-04
  collapsed:: true
	- ## Escenario:
		- ==Concesionario de motos==
		- Procesos que se realizan dentro del sector:
			- Identificación de productos para la venta
			  collapsed:: true
				- tener una lista completa de todos los respuestos de moto que se venderán --> ==stock==
				  logseq.order-list-type:: number
				- ==Información detallada== sobre cada repuesto
				  logseq.order-list-type:: number
				  collapsed:: true
					- Número de pieza
					  logseq.order-list-type:: number
					- Descripción
					  logseq.order-list-type:: number
					- Precio de venta
					  logseq.order-list-type:: number
					- Cantidad disponible
					  logseq.order-list-type:: number
			- Control de stock
			- Almacenamiento5
		- Se encuentran faltantes inesperados, o con la dificultad de hallar algunos repuestos.
		- Los repuestos que se venden más rápidamente deben tener un stock mayor para evitar la falta de inventario, y aquellos que se venden cn menor frecuencia pueden tener un stock menor.
		- El jefe del sector debe proramar pedidos en función de la demanda de los productos.
		- Cuando llegan los pedidos, el empleado del sector debe verificar que se hayan recibido los productos correctos y que estén en buen estado. Los repuestos se deben etiquetar y registrar en el sistema de inventario.
		- La idea es que el sistema le diga exactamente dónde debe ir ubicado (estantería, fila y columna). En base a esta información el empleado deberá verificar la existencia real de espacio, de ser así indicará cuantas etiquetas deberá imprimir para ese producto.
			- Cada paquete por almacenar deberá tener pegada una etiqueta con el código de producto, la ubicación y la cantidad que contiene
			- Si no llega a existir más lugar el empleado deberá indicar el lugar dónde puede ubicarse.
		- El empleado de atención al público registra las ventas o la provisión de repuestos al sector de talleres. En el primer caso es por cuenta de un cliente externo y en el segundo es por pedido del jefe de taller. En cualquiera de los dos casos se debe actualizar el inventario después de cada venta.
	- ## Casos de uso
		- **Actores**
			- Usuario
				- Jefe del taller (dice del sector)
				- Empleado del taller (dice del sector)
				- Empleado de atención al público
			- Cliente?
				- Duda: el cliente puede ser actor? o no porque el sistema siempre va a ser utilizado por un empleado
		- Casos de uso (borrador)
			- Vualizar lista de repuestos
			- Visualizar detalle de repuesto
			- Verificar pedido
			- Generar etquetas
			- Pedir repuestos
			- Vender
			- Control de stock
		- **Casos de uso**
			- Registrarse
			- Autenticarse (siempre)
			- Visualizar repuestos
			- Almacenar repuestos
				- ==Descripción==
					- Actor
						- Empleado del taller
					- Pre-condición
						- El empleado del taller debe estar autenticado
						- Se verificó que lo que se pidió y lo que se recibiió coincide
					- Post-condición
						- Todos los repuestos recibidos en el pedido están correctamente almacenados
					- Camino estándar
						- El sistema muestra donde debe ir ubicado el producto (estantería, fila y columna)
						  logseq.order-list-type:: number
						- El empleado verifica la existencia de ese espacio
						  logseq.order-list-type:: number
						- El empleado indica la cantidad de etiquetas a imprimir
						  logseq.order-list-type:: number
						- Sistema imprime las etiquetas
						  logseq.order-list-type:: number
					- Caminos alternativos
						- 3. aNo existe el espacio asignado
						-
						- No hay suficiente papel para imprimir etiquetas
				- Almacenar repuestos
			- Registrar venta
			- Modificar stock
			- Programar pedidos
			- Proveer al taller
- # 2021-03-08
	- **Notas del escenario**
		- Se pueden (solo si están registrados)
			- Consultas en líneas
				- En horarios de 9 a 12 y de 16 a 20
				- proceso:
					- Se elecciona tipo de consulta
					  logseq.order-list-type:: number
					- Inficar forma de pago de la consulta
					  logseq.order-list-type:: number
					- Se habilita el chatbox para iniciar la consulta
					  logseq.order-list-type:: number
			- Reservar turnos para los diferentes servicios
				- Depilación
				- Limpieza de cutis
				- Belleza de manos y pies
				- Se puede realizar en cualquier momento
				- Proceso:
					- Se selecciona el servicio
					  logseq.order-list-type:: number
					- Se completa las observaciones al servicio
					  logseq.order-list-type:: number
					- Se ingresan características solicitadas según el tipo de servicio
					  logseq.order-list-type:: number
					- Se muestran los turnos disponibles
					  logseq.order-list-type:: number
					- Se selecciona día y horario
					  logseq.order-list-type:: number
					- Pago del 50% del servicio requerido (sin esto el turno no queda definitivamente reservado)
				- El cliente podrá ver los servicios que se realizó
				- El administrador podrá
					- ver los turno
					- realizar las asignaciones a los especialistas correspondientes
- # Glam eventos
	- ## Escenario
		- Organización de eventos
		- 2 tipos de eventos:
			- Corporativos
			  logseq.order-list-type:: number
			- Privados
			  logseq.order-list-type:: number
		- Primero se solicita una cita con los organizadores
			- Se debe llenar un formulario con
				- datos de la persona de contacto
				- tipo de evento
				- cantidad de personas
				- fecha
				- tipo de servicio (full de lunch, ornamentación, DJ, sesión de fotos, etc)
		- La empresa ya tiene sus lugares destinados a los eventos
		- Se muestran las opciones de acuerdo a la cantidad de personas ingresada y la fecha del evento. Si o si se debe seleccionar al menos una alternativa
		- En la cita, El organizador completa los detalles de los servicios y le da las credenciales de acceso alsitio para realizar el seguimiento de
			- Estado de pago
			- Servicio
		- Luego de la cita se confecciona el contrato y se lo envía por maii para la posterior aceptación o modificación
		- Las invitaciones pueden ser enviadas por correo electronico
	- ## Modelo casos de uso
		- **Actores**
			- Usuario
			- Organizador
			- Cliente
		- **Casos de uso**
			- ==Usuario==
				- autenticarse
				- Cambiar contraseña
				- ==Interesado==
					- Solicitar cita
				- ==Cliente==
					- Ver estado de pago
					- Hacer seguimiento del evento
				- ==Organizador==
					- Crear evento
					- Enviar invitaciones
					- Enviar contrato
					- Ver eventos
	- ## Descripción caso de uso "solicitar cita"
		- **Actor**: cliente
		- **Pre-condición**: usuario autenticado
		- **Pos-condición**: cita programada con éxito
		- ### Camino estándar
			- El cliente selecciona la opción para solicitar una cita 
			  logseq.order-list-type:: number
			- El sistema solicita los datos de la persona de contacto para el evento
			  logseq.order-list-type:: number
			- El cliente ingresa los datos solicitados
			  logseq.order-list-type:: number
			- El sistema verifica la entrada
			  logseq.order-list-type:: number
			- El sistema solicita los datos sobre el evento a organizar 
			  logseq.order-list-type:: number
			- El cliente ingresa los datos solicitados 
			  logseq.order-list-type:: number
			- El sistema verifica
			  logseq.order-list-type:: number
			- El sistema solicita que se seleccione un lugar en base a la cantidad de invitados y la fecha
			  logseq.order-list-type:: number
			- El cliente selecciona
			  logseq.order-list-type:: number
			- El sistema verifica selección
			  logseq.order-list-type:: number
			- El sistema solicita los datos sobre el metodo de pago (pago de cita)
			  logseq.order-list-type:: number
			- El cliente ingresa los datos solicitados 
			  logseq.order-list-type:: number
			- El sistema verifica
			  logseq.order-list-type:: number
			- El sistema notifica el éxito de la carga de datos
			  logseq.order-list-type:: number
			- El sistema confirma fecha y hora de la cita
			  logseq.order-list-type:: number
			- Fin CU
			  logseq.order-list-type:: number
		- ### Caminos alternativos
			- **11. a) Método de pago ingresado no válido**
			  logseq.order-list-type:: number
				- a) 1. El sistema notifica que no se validó correctamente el método de pago ingresado
				- a) 2. Vuelve a 8
			- **8. a) No hay ningun lugar disponible con la capacidad necesaria para esa fecha**
				- a) 1. El sistema notifica que no hay ningun lugar disponible con la capacidad necesaria para esa fecha
				- a) vuelve a 5
	- ## Realización caso de uso "solicitar cita"
		- ### Clases
			- OrganizadoraEventos
			- Evento
			- Lugar
			- Cliente
			- Método de pago
			- Cita
			  id:: 6846c518-26da-41f0-b8f0-f669ffda1863
			- Servicio
	- ## Diagrama de clases
		- ### Clases
			- Repuesto
			- Estantería
			- Proveedor?
			- Venta
			- Pedido
			- Cliente
			-
-