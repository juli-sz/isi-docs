---
aliases: ["aws"]
materia: Otros
tags: ["otros"]
---

- 4 core services
	1. Compute
		- Virtual computer that   can run app
	2. Networking
		1. Virtual netweok defining internet connection
	3. Storage
	4. Databases
- aws has more than 200 services
- Every csp ()jcloud service provider has these 4 core services
- Evolution of computing
	- Dedicated
	- VMs
	- Containers
	- Functions
		- Known as serverless compute
		- Very cost-effective
		- VMs only run when there is code to be executed

		  > [!warning] Consideración
		  > Impreciso: en serverless (AWS Lambda) no se administran VMs ni servidores; el proveedor ejecuta el código bajo demanda y se cobra por ejecución. Decir que "las VMs solo corren cuando hay código" confunde el modelo con VMs que se encienden y apagan.

- Types of cloud computing
	- Saas
	- Paas
		- For developers
	- Iaas
		- Don't worry abouyt IT staff, data and hw

		  > [!warning] Consideración
		  > En IaaS el proveedor gestiona el hardware y la infraestructura física, pero el cliente sigue siendo responsable del SO, las aplicaciones y los **datos** (modelo de responsabilidad compartida). Los datos no dejan de ser su preocupación.

		- For admins
- Cloud computing deployment models

> [!todo] Consideración
> Falta la sección "Cloud computing deployment models" (nube pública, privada, híbrida) y SaaS no tiene descripción. Tampoco se nombran los servicios de AWS de cada categoría (EC2, VPC, S3, RDS) ni Lambda para funciones.
