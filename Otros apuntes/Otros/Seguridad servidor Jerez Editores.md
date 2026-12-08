---
materia: Otros
tags: ["otros"]
---

- El RDP está desactivado
- Tengo que fijarme qué puertos se están escuchando y ver que solo estén los de tango
- Otra forma de que entren es que lo hagan por la cuenta de telecom (proveedor)
- La forma en que se comparte la pantalla de la vps está una capa por encima del sistema operativo por lo que no sería una vulnerabilidad

> [!warning] Consideración
> Afirmación dudosa y en tensión con las líneas sobre acceso por el proveedor: la consola/pantalla del VPS desde el panel del proveedor da control total sin pasar por el SO (no depende de RDP), así que sigue siendo un vector si se compromete esa cuenta.

- PUeden entrar por el sitio del proveedor
- zerotier es para armar una lan virtual y que sea mas seguro

> [!todo] Consideración
> Lista sin conclusiones: faltan resultado del chequeo de puertos abiertos y un plan de acción. Con ZeroTier la mejora solo existe si los servicios dejan de estar expuestos públicamente (cerrar puertos al exterior); conviene anotarlo, junto con activar 2FA en la cuenta del proveedor.
