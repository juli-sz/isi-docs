---
aliases: ["dis/modelos práctica"]
materia: DIS
tags: ["dis"]
---

- Consejos para rendir práctica
	- No utilzar extend ni include para los casos de uso
	- Si tengo dudas acerca de si tengo que considerar algo que dice en el escenario como acción que realiza el sistema. fijarme si utiliza palabras como notificar, alertar, etc.
	- Ver si en la descripción del escenario hay frases que explícitamente especifican un actor y una acción que realiza (caso de uso).
	- Evitar utilizar las palabras gestión y administración para los títulos de los casos de uso.
	- Siempre poner un actor "padre" del que se desprendan todos, que tenga los casos de uso de registrarse y autenticarse

### Resolución diagramas de secuencia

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
	- ![[DIS - Modelos - Práctica - 01.png]]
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

	  > [!todo] Consideración
	  > Estas dudas quedaron sin respuesta (acceso al cliente desde la sesión, cobro, consulta y modificación de objetos asociados, alta en asociaciones). Lo mismo ocurre con los "Chequear..." de la sección anterior. Convendría resolverlas y llevar la respuesta a [[DIS - UML - Área dinámica]] (diagrama de secuencia, hoy vacío).

### Resolución tarjetas CRC

- Se pone como propósito qué es lo que representa la clase en el dominio del sistema
- En comunicación, con qué otras clases se relaciona
- En responsabilidad qué almacena y a quién conoce

### Resolución Casos de Uso

#### Resolución descripción de CU

- Siempre al final del camino estándar poner FIN CU como último punto
- Para los caminos alternativos:
	- Se pone el número del paso en donde se bifurca, y una letra (a)), si hay otro camino alternativo que se bifurca en el mismo paso, se sigue con la letra b
	- Luego para los pasos dentro de camino alternativo, se pone la letra, seguido del número de paos
		- Ejemplo
			- 3. a) cliente ingresa mal un dato
				- a) 1. el sistema solicita que se ingrese el dato
				- a) 2. El usuaario ingresa el dato
	- Siempre al final de un camino alternativo se poner "vuelve a n", como número de paso en el que vuelve al camino estándar para seguir con ese flujo. Puede volver al último punto que es el de fin del CU si es que el cu termina en el camino alternativo.

### Resolución diagrama de navegación

### Resolución informe

### Resolución warnier

### Resolución pantallas

> [!todo] Consideración
> Las secciones de resolución de diagrama de navegación, informe, Warnier y pantallas están solo con el título.

### Resolución máquina de estados

- El estado inicial es un punto negro
- El final es un punto negro con un aro que lo rodea
- Los estados se representan como un cuadrado redondeado con su nombre en el medio
	- Se los deduce igual que en un autómata de sintaxis
- Las transiciones simplemente pueden ir con lo que debe pasar para que se cambie de un estado al otro. Se representan con flechas
	- también pueden ir acompañadas, entre cochetes, por las condición o las característica que debe tener el sucedo para que se de dispare la transiciónxcv
	- Y se puede poner una acción luego de una / que define lo que se hará además de cambiar de estado

## 2023-04,-04

### Escenario:

- ==Concesionario de motos==
- Procesos que se realizan dentro del sector:
	- Identificación de productos para la venta
		1. tener una lista completa de todos los respuestos de moto que se venderán --> ==stock==
		2. ==Información detallada== sobre cada repuesto
			1. Número de pieza
			2. Descripción
			3. Precio de venta
			4. Cantidad disponible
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

### Casos de uso

- **Actores**
	- Usuario
		- Jefe del taller (dice del sector)
		- Empleado del taller (dice del sector)
		- Empleado de atención al público
	- Cliente?
		- Duda: el cliente puede ser actor? o no porque el sistema siempre va a ser utilizado por un empleado

		  > [!question] Consideración
		  > Sin resolver. Un actor es quien interactúa directamente con el sistema: si el cliente solo se ve atendido por el empleado, no es actor (el actor es el empleado). Contrastar con el escenario de Glam eventos, donde el cliente sí accede al sistema.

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
				1. El sistema muestra donde debe ir ubicado el producto (estantería, fila y columna)
				2. El empleado verifica la existencia de ese espacio
				3. El empleado indica la cantidad de etiquetas a imprimir
				4. Sistema imprime las etiquetas
			- Caminos alternativos
				- 3. aNo existe el espacio asignado
				- No hay suficiente papel para imprimir etiquetas

				  > [!todo] Consideración
				  > Los caminos alternativos están incompletos: sin pasos ni "vuelve a n", y el segundo no indica en qué paso se bifurca (sería el 4). Además el camino estándar no termina con "FIN CU", contra la pauta de esta misma nota, y no cubre lo que dice el escenario para cuando no hay lugar (el empleado indica dónde ubicarlo).

		- Almacenar repuestos
	- Registrar venta
	- Modificar stock

	  > [!question] Consideración
	  > El escenario dice que el inventario se actualiza después de cada venta o provisión, o sea que es un efecto de "Registrar venta" y "Proveer al taller", no un caso de uso iniciado por un actor. Revisar si corresponde como CU. Además "Almacenar repuestos" aparece repetido justo arriba.

	- Programar pedidos
	- Proveer al taller

## 2021-03-08

- **Notas del escenario**
	- Se pueden (solo si están registrados)
		- Consultas en líneas
			- En horarios de 9 a 12 y de 16 a 20
			- proceso:
				1. Se elecciona tipo de consulta
				2. Inficar forma de pago de la consulta
				3. Se habilita el chatbox para iniciar la consulta
		- Reservar turnos para los diferentes servicios
			- Depilación
			- Limpieza de cutis
			- Belleza de manos y pies
			- Se puede realizar en cualquier momento
			- Proceso:
				1. Se selecciona el servicio
				2. Se completa las observaciones al servicio
				3. Se ingresan características solicitadas según el tipo de servicio
				4. Se muestran los turnos disponibles
				5. Se selecciona día y horario
				- Pago del 50% del servicio requerido (sin esto el turno no queda definitivamente reservado)
			- El cliente podrá ver los servicios que se realizó
			- El administrador podrá
				- ver los turno
				- realizar las asignaciones a los especialistas correspondientes

				  > [!todo] Consideración
				  > Solo hay notas del escenario: faltan actores, casos de uso y descripciones. La primera línea ("Se pueden (solo si están registrados)") quedó sin sujeto, probablemente los clientes.

## Glam eventos

### Escenario

- Organización de eventos
- 2 tipos de eventos:
	1. Corporativos
	2. Privados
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

### Modelo casos de uso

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

			  > [!warning] Consideración
			  > Inconsistencia de actores: "Interesado" no figura en la lista de actores y este CU se asigna a Interesado, pero su descripción más abajo dice "Actor: cliente".

		- ==Cliente==
			- Ver estado de pago
			- Hacer seguimiento del evento
		- ==Organizador==
			- Crear evento
			- Enviar invitaciones
			- Enviar contrato
			- Ver eventos

### Descripción caso de uso "solicitar cita"

- **Actor**: cliente
- **Pre-condición**: usuario autenticado

  > [!warning] Consideración
  > Según el escenario, las credenciales de acceso se entregan recién en la cita, así que quien solicita la cita aún no es cliente ni está autenticado. La precondición contradice el escenario (y el modelo, que lo trata como "Interesado").

- **Pos-condición**: cita programada con éxito

#### Camino estándar

1. El cliente selecciona la opción para solicitar una cita
2. El sistema solicita los datos de la persona de contacto para el evento
3. El cliente ingresa los datos solicitados
4. El sistema verifica la entrada
5. El sistema solicita los datos sobre el evento a organizar
6. El cliente ingresa los datos solicitados
7. El sistema verifica
8. El sistema solicita que se seleccione un lugar en base a la cantidad de invitados y la fecha
9. El cliente selecciona
10. El sistema verifica selección
11. El sistema solicita los datos sobre el metodo de pago (pago de cita)
12. El cliente ingresa los datos solicitados
13. El sistema verifica
14. El sistema notifica el éxito de la carga de datos
15. El sistema confirma fecha y hora de la cita
16. Fin CU

#### Caminos alternativos

1. **11. a) Método de pago ingresado no válido**
	- a) 1. El sistema notifica que no se validó correctamente el método de pago ingresado
	- a) 2. Vuelve a 8

	  > [!warning] Consideración
	  > El paso 8 es la selección del lugar. Si falla el método de pago (paso 11), lo lógico es volver al paso 11 para ingresarlo de nuevo.

- **8. a) No hay ningun lugar disponible con la capacidad necesaria para esa fecha**
	- a) 1. El sistema notifica que no hay ningun lugar disponible con la capacidad necesaria para esa fecha
	- a) vuelve a 5

### Realización caso de uso "solicitar cita"

#### Clases

- OrganizadoraEventos
- Evento
- Lugar
- Cliente
- Método de pago
- Cita ^6846c518
- Servicio

> [!todo] Consideración
> La realización solo lista clases: falta el diagrama de secuencia (con UI y controlador, según las pautas de arriba) y el de clases correspondiente. "Método de pago" no figura en el escenario.

### Diagrama de clases

#### Clases

- Repuesto
- Estantería
- Proveedor?
- Venta
- Pedido
- Cliente

> [!todo] Consideración
> Solo hay nombres de clases, sin atributos ni relaciones. Además corresponden al escenario del concesionario de motos, no al de Glam eventos de arriba; conviene moverlas o indicar a qué escenario pertenecen. "Proveedor?" queda sin decidir (el escenario no lo menciona).
