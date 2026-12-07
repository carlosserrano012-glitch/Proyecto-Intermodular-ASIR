# 5. Matriz de trazabilidad

La matriz de trazabilidad permite relacionar los requisitos definidos para el proyecto con los diferentes módulos de 2.º de ASIR que intervienen en su desarrollo.

| ID | Descripción | Tipo | ASGBD | ASO | IAW | Red | Seguridad |
|---|---|---|---|---|---|---|---|
| RF01 | Registrar clientes de prueba | Funcional | ✓ | - | ✓ | - | ✓ |
| RF02 | Consultar y modificar clientes | Funcional | ✓ | - | ✓ | - | ✓ |
| RF03 | Registrar y modificar habitaciones | Funcional | ✓ | - | ✓ | - | - |
| RF04 | Consultar disponibilidad | Funcional | ✓ | - | ✓ | ✓ | - |
| RF05 | Enviar solicitudes de reserva desde la web | Funcional | ✓ | - | ✓ | ✓ | ✓ |
| RF06 | Consultar, modificar y cancelar solicitudes | Funcional | ✓ | - | ✓ | ✓ | ✓ |
| RF07 | Almacenar información en MariaDB | Funcional | ✓ | ✓ | ✓ | - | ✓ |
| RF08 | Disponer de plataforma web en la red de laboratorio | Funcional | - | ✓ | ✓ | ✓ | ✓ |
| RF09 | Disponer de zona de administración protegida | Funcional | ✓ | ✓ | ✓ | - | ✓ |
| RF10 | Realizar copias de seguridad y restauración | Funcional | ✓ | ✓ | - | - | ✓ |
| RF11 | Administrar usuarios, grupos y equipos con AD | Funcional | - | ✓ | - | ✓ | ✓ |
| RF12 | Unir el cliente al dominio e iniciar sesión | Funcional | - | ✓ | - | ✓ | ✓ |
| RF13 | Acceder a carpeta compartida con permisos por grupos | Funcional | - | ✓ | - | ✓ | ✓ |
| RF14 | Consultar registros de acceso y eventos | Funcional | - | ✓ | - | - | ✓ |
| RNF01 | Utilizar dos máquinas virtuales Windows | No funcional | - | ✓ | - | ✓ | - |
| RNF02 | Instalar los servicios directamente en Windows Server | No funcional | - | ✓ | ✓ | ✓ | ✓ |
| RNF03 | Acceder a la plataforma desde un navegador | No funcional | - | - | ✓ | ✓ | ✓ |
| RNF04 | Proteger la información mediante medidas de seguridad | No funcional | ✓ | ✓ | ✓ | - | ✓ |
| RNF05 | Permitir mantenimiento y configuración documentados | No funcional | - | ✓ | ✓ | ✓ | ✓ |
| RNF06 | Disponer de copias de seguridad y pruebas de restauración | No funcional | ✓ | ✓ | - | - | ✓ |
| RNF07 | Mantener la documentación mediante control de versiones | No funcional | - | ✓ | ✓ | - | ✓ |
| RNF08 | Utilizar datos ficticios en las pruebas | No funcional | ✓ | - | ✓ | - | ✓ |
| RNF09 | Mantener el laboratorio en una red interna | No funcional | - | ✓ | - | ✓ | ✓ |
| RN01 | Conectar servidor y cliente a la misma red | Red | - | ✓ | - | ✓ | ✓ |
| RN02 | Configurar IP fija en el servidor | Red | - | ✓ | - | ✓ | - |
| RN03 | Configurar el DNS del cliente hacia el controlador de dominio | Red | - | ✓ | - | ✓ | ✓ |
| RN04 | Resolver el dominio y el nombre interno de la web | Red | - | ✓ | ✓ | ✓ | - |
| RN05 | Limitar los puertos a los servicios necesarios | Red | - | ✓ | ✓ | ✓ | ✓ |
| RN06 | Evitar conflictos al configurar DHCP | Red | - | ✓ | - | ✓ | ✓ |
| RN07 | Probar conectividad y resolución de nombres | Red | - | ✓ | ✓ | ✓ | ✓ |
| RS01 | Aplicar permisos mínimos necesarios | Seguridad | ✓ | ✓ | ✓ | - | ✓ |
| RS02 | Separar cuentas administrativas y cotidianas | Seguridad | - | ✓ | - | - | ✓ |
| RS03 | Aplicar políticas de contraseñas y bloqueo | Seguridad | - | ✓ | - | - | ✓ |
| RS04 | Limitar conexiones mediante Firewall de Windows | Seguridad | - | ✓ | - | ✓ | ✓ |
| RS05 | Mantener protección antimalware y actualizaciones | Seguridad | - | ✓ | - | - | ✓ |
| RS06 | Proteger la administración web mediante autenticación | Seguridad | ✓ | - | ✓ | - | ✓ |
| RS07 | Validar datos y utilizar consultas preparadas | Seguridad | ✓ | - | ✓ | - | ✓ |
| RS08 | Limitar los permisos de la cuenta MariaDB de la web | Seguridad | ✓ | ✓ | ✓ | - | ✓ |
| RS09 | Verificar copias y restauración | Seguridad | ✓ | ✓ | - | - | ✓ |
| RS10 | Evitar publicar credenciales o datos reales | Seguridad | ✓ | ✓ | ✓ | - | ✓ |
