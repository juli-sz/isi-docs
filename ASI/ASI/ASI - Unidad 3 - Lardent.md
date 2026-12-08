---
aliases: ["asi/unidad 3 - seguridad-auditoría/Lardent"]
materia: ASI
tags: ["asi"]
---

## Auditoría de sistemas de Información

### Controles

- El sistema de control interno comprende el plan de organización y todos los métodos coordinados y medidas adoptadas dentro de una empresa con el fin de salvaguardar sus activos, verificar la confiabilidad y corrección de los datos contables, promover la eficiencia operativa y fomentar la adhesión a la políticas administrativas prescritas

#### Componentes de un sistema de control interno

- **Controles contables internos**
	- Asegurar que el procesamiento sea efectuado sin errores que no puedan ser detectados
- **Controles operativos**
	- Inherentes a las actividades diarias
	- Garantizan que las operaciones satisfagan los objetivos del negocio
- **Controles administrativos**
	- Controlar la eficacia en un área funcional
	- Cumplimiento de las políticas gerenciales
	- Adhesión a las normas de la administración
- Objetivos del control interno
	- Resguardo de activos
	- Cumplimiento de políticas y leyes
	- Verificación de la exactitud e integridad de las transacciones
	- Aseguramiento de la confiabilidad de los procesos
	- Control de la eficacia y economía de las operaciones
- El control se ejerce principalmente hacia las acciones repetitivas

#### Tipos de controles

1. **Preventivo**
	- Evitar que se produzca un error
2. **Correctivo**
	- Corrige erroes
3. **De detección**
	- Detecta que se ha producido un error
	- Informan de su aparición

### Pruebas

#### Tipos de prueba

- **De cumplimiento**
	- lDeterminar si los controles se ajustan a las políticas y procedimientos de la organización
	1. De detalle
		- Revisión de documentos
	2. De indagación y observación
- **Sustantivas**
	- Verificar el procesmiento de la información en el sistema
	- Proteger a la organización de actividades fraudulentas
- Riesgos de la auditoría
	- **Material** --> error de caracter significativo desde el punto de vista de la auditoría
	- Riesgo inherente
		- Debido a la naturaleza de la auditoría

		  > [!warning] Consideración
		  > Impreciso: el riesgo inherente depende de la naturaleza de lo auditado (área, proceso o sistema propenso a error material por sí mismo, antes de considerar los controles), no de la auditoría. Además, "Material" no es un tipo de riesgo sino la característica de un error significativo (materialidad).

	- Riesgo de control
		- Un error material no puede ser evitado detectado por el sistema de control interno
	- Riesgo de detección
		- Pruebas exitosas a partir de un procedimietno de prueba inadecuado

		  > [!warning] Consideración
		  > Definición invertida/confusa: el riesgo de detección es que los procedimientos del auditor (pruebas o muestreo inadecuados) no detecten un error material existente. Las pruebas no son "exitosas": fallan en detectarlo.

- **Carta Fundamental del proyecto** --> define el grado de auditoridad, el alcance y responsabilidad de la función de auditoría. Determina los objetivos de la auditoría de cada área o proyecto a auditar
	- Incluye el cronograma de actividades, los recursos y áreas que abarca el trabajo e informas a formular.

	  > [!question] Consideración
	  > Término dudoso: lo que se describe (grado de autoridad, alcance y responsabilidad de la función de auditoría) corresponde a la carta de auditoría (audit charter). Objetivos por área o proyecto, cronograma y recursos son más propios de la carta o plan de cada encargo. Verificar el nombre en el material de Lardent y separar ambos conceptos.

### Evidencia

- Es el conjunto de información que ha reunido y que dispone el auditor de sistemas de información para determinar si el ente o los datos auditados han cumplido con los criterios u objetivos de auditoría.

#### Fuentes de evidencia

- Resultados de las pruebas
- Entrevistas
- Resultados de encuestas
- Documentación
- Observaciones
- **Grado de confiabilidad**
	- La evidencia de fuentes externas será mas confiable
	- Una evidencia objetiva será preferible

#### Técnicas de recopilación

1. Revisión de estructuras organizacionales
2. Revisión de documentación de sistemas de información
3. Aplicación de técnicas de muestreo

### Informes de auditoría

- El trabajo de auditorái debe concluir en un informe y en su posterior seguimiento
- Debe reflejar las conclusiones
- Recopilar las evidencias
- Contener una opinión
- El auditor de sistemas de información deberá apelar a su juicio profesional en el momento de decidir cuáles de las evidencias detectadas incorporará en su ifnorme de auditoría. Para ello evaluará el grado de materialidad de los *hallazgos*.

#### Estructura

1. Introducción
2. Descripción de hallazgos y formulación de recomendaciones
3. Detalles de las acciones correctivas a desarrollar
4. Expresión de la opinión del auditor sobre la situación encontrada
5. Anexos

## Auditoría Org. y Admin. de Ambiente Inf.

- **Ambiente informático** --> no solo el correspondiente a un Departamento de Procesamiento de Información, sino también a todos aquellos sectores de la organización que estén asociados con aquél, ya sea por ser poveedores de datos o porque son usuarios de información procesada.

### Plan de organización

#### Funciones de proyecto

- Desarrollo de sistemas
- Documentación
- Análisis cuantitativos
1. **Sector desarrollo de proyectos**
2. **Sector programación de aplicaciones**
3. **Sector mantenimiento de programas**

#### Funciones de procesamiento

- Captura de datos
- Operación de la computadora y de los equipos asociados
- Operaciones de biblioteca
- ==Características==
	- Normas de instrucción para la ejecución de operaciones
	- Estrecha supervisión sobre las operaciones repetitivas
	- Alta rotación del personal
1. **Sector Captura de Datos**
2. **Sector Operaciones de Computadora**
3. **Sector Distribucíon**

#### Funciones de control

- Además del control de entrada de datos, los resultados intermedios y finales del procesamiento de asientan en registros cronológicos (*logs*) para comparar las cifras de controll con los importes obtenidos de los datos procesados.
1. **Mesa de Control**
2. **Encargado de biblioteca**
3. **Control de Calidad (QA)**
4. **Control de formularios impresos**

#### Funciones de servicios técnicos

- Análisis de configuración de equipos
- Selección de los programas de operación y actualización
- Mantenimiento del control de calidad
- Desarrollo de instrucciones de codificación
- Administración de BD (cap)

  Administración de redes y enlaces (cap)
- Mantenimiento de programas de aplicaciones en vigencia (cap)

  > [!question] Consideración
  > "(cap)" no está definido (¿capítulo, capacidad, capacitación?). Además, "Administración de redes y enlaces" quedó como línea suelta fuera de la lista y "Administración de BD" reaparece como sector en la lista numerada de abajo. Aclarar qué son funciones y qué son sectores.

1. **Administración de seguridad**
2. **Administración de Base de Datos**
3. **Programación de sistemas**
- Procesamiento centralizado --> computadora central
	- Procesamietno descentralizado --> varios centros de procesamietno de información locales

### Segregación de funciones

- Elementos y técnicas que ayudan a delimitar funciones
	1. Controles en el ambiente físico
	2. Utilización de tablas de autorización
	3. tratamiento de excepciones
	4. Registros de firmas

## Controles de accesos lógicos y físicos

### Política de seguridad

- Requisitos
	1. Conscientización formal de la importancia de la seguridad
	2. Percepción de esa importancia por parte de la dotación de personal
	3. Entrenamiento de seguridad
- Rutas de acceso lógico
- Causas de los riesgos

### Revisión de auditoría del acceso en línea

- temas específicos que deberá abordar el auditor
	1. Uso de contraseñas
	2. Registro de tiempo de uso de cada sistema y de accesos a la computadora
	3. Criterios de autorización
	4. Reglas de protocolo en línea
	5. Confirmación de llamada
	6. *By-pass* (desvío) de serguridad
	7. Verificación de redundancia
	8. Registro cronológico de transacciones
	9. Sensibilidad de archivos

## Seguridad en los sistemas de base de datos

- Controles recomendables en un ambiente de base de datos
	1. Separación de responsabilidades
	2. Acceso a los datos
	3. Operaciones
	4. Programas de aplicación
		- Estándares de documentación, estándares de programacion, estándares de pruebas,, procedimientos de resguardos y recuperación
	5. Selección del DBMS

## Seguridad de redes y sistemas distribuidos

- Riesgos asociados a las lan
- Auditoría de las lana

  > [!todo] Consideración
  > Sección sin contenido: solo títulos ("Riesgos asociados a las LAN", "Auditoría de las LAN"). Completar o eliminar.

## Auditoría del desarrollo de sistemas

- Objetivos
- Puntos de control
- Plan maestro
- Evaluación factibilidad
- Auditoría de la adquisición de sw

## Auditoría de sist. de aplicación instalados

- Tareas del auditor
- Ambiente sistemas de aplicación

## Técnicas de auditoría y evaluación

- Verificación sergrgación de funciones
- REvisión documentación de sistema
- Plan de documentación

  > [!todo] Consideración
  > "Auditoría del desarrollo de sistemas", "Auditoría de sist. de aplicación instalados" y "Técnicas de auditoría y evaluación" tienen solo títulos de ítems, sin desarrollo. Completar.

## Recuperación de desastres: continuidad de op

- Evaluación de riesgos
	- Clasificación de sistemas
		- Críticos
		- Vitales
		- Sensibles
		- No críticos
	- Nivel de emergencia
		- Catástrofe
		- Desastre
		- No desastre
- Formulación plan de contingencias
- Metodologías de recuperación

  > [!todo] Consideración
  > "Formulación plan de contingencias" y "Metodologías de recuperación" son solo títulos. El desarrollo de estos temas (planificación de contingencias y soluciones de emergencia, intermedias y móviles) está en [[ASI - Unidad 3 - Robson]]; completar o enlazar.
