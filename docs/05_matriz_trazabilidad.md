# 5. Matriz de trazabilidad

La matriz de trazabilidad permite relacionar los requisitos definidos para el proyecto con los diferentes módulos de 2.º de ASIR que intervienen en su desarrollo.

| ID | Descripción | Tipo | ASGBD | ASO | IAW | Red | Seguridad |
|---|---|---|---|---|---|---|---|
| RF01 | Registrar clientes de prueba | Funcional | ✓ | - | ✓ | - | ✓ |
| RF02 | Consultar y modificar clientes | Funcional | ✓ | - | ✓ | - | ✓ |
| RF03 | Registrar y modificar habitaciones | Funcional | ✓ | - | ✓ | - | - |
| RF04 | Consultar disponibilidad de una o varias habitaciones | Funcional | ✓ | - | ✓ | ✓ | - |
| RF05 | Enviar solicitudes de reserva con una o varias habitaciones | Funcional | ✓ | - | ✓ | ✓ | ✓ |
| RF06 | Consultar, modificar y cancelar solicitudes | Funcional | ✓ | - | ✓ | ✓ | ✓ |
| RF07 | Almacenar clientes, habitaciones, reservas, detalles y usuarios web en MariaDB | Funcional | ✓ | ✓ | ✓ | - | ✓ |
| RF08 | Disponer de plataforma web accesible desde navegador | Funcional | - | ✓ | ✓ | ✓ | ✓ |
| RF09 | Disponer de zona de administración interna protegida | Funcional | ✓ | ✓ | ✓ | ✓ | ✓ |
| RF10 | Realizar copias de seguridad y restauración | Funcional | ✓ | ✓ | - | - | ✓ |
| RF11 | Administrar usuarios, grupos y equipos con AD | Funcional | - | ✓ | - | ✓ | ✓ |
| RF12 | Unir recepción y dirección al dominio e iniciar sesión | Funcional | - | ✓ | - | ✓ | ✓ |
| RF13 | Acceder a carpeta compartida con permisos por grupos | Funcional | - | ✓ | - | ✓ | ✓ |
| RF14 | Consultar registros de acceso y eventos | Funcional | - | ✓ | - | - | ✓ |
| RF15 | Acceder a la web pública desde el equipo externo | Funcional | - | - | ✓ | ✓ | ✓ |
| RF16 | Incluir varias habitaciones en una misma solicitud | Funcional | ✓ | - | ✓ | - | - |
| RNF01 | Utilizar cuatro máquinas virtuales Windows | No funcional | - | ✓ | - | ✓ | - |
| RNF02 | Instalar los servicios directamente en Windows Server | No funcional | - | ✓ | ✓ | ✓ | ✓ |
| RNF03 | Acceder a la plataforma desde un navegador | No funcional | - | - | ✓ | ✓ | ✓ |
| RNF04 | Proteger la información mediante medidas de seguridad | No funcional | ✓ | ✓ | ✓ | - | ✓ |
| RNF05 | Permitir mantenimiento y configuración documentados | No funcional | - | ✓ | ✓ | ✓ | ✓ |
| RNF06 | Disponer de copias de seguridad y pruebas de restauración | No funcional | ✓ | ✓ | - | - | ✓ |
| RNF07 | Mantener la documentación mediante control de versiones | No funcional | - | ✓ | ✓ | - | ✓ |
| RNF08 | Utilizar datos ficticios en las pruebas | No funcional | ✓ | - | ✓ | - | ✓ |
| RNF09 | Separar los equipos internos del equipo externo | No funcional | - | ✓ | - | ✓ | ✓ |
| RNF10 | Publicar temporalmente solo la web pública | No funcional | - | ✓ | ✓ | ✓ | ✓ |
| RN01 | Conectar servidor, recepción y dirección a HOTEL-LAN | Red | - | ✓ | - | ✓ | ✓ |
| RN02 | Configurar IP fija interna en el servidor | Red | - | ✓ | - | ✓ | - |
| RN03 | Configurar DNS de los equipos internos hacia el controlador de dominio | Red | - | ✓ | - | ✓ | ✓ |
| RN04 | Resolver el dominio y el nombre interno de la web | Red | - | ✓ | ✓ | ✓ | - |
| RN05 | Limitar los puertos a los servicios necesarios | Red | - | ✓ | ✓ | ✓ | ✓ |
| RN06 | Evitar conflictos al configurar DHCP en HOTEL-LAN | Red | - | ✓ | - | ✓ | ✓ |
| RN07 | Probar conectividad y resolución de nombres | Red | - | ✓ | ✓ | ✓ | ✓ |
| RN08 | Mantener el equipo externo en NAT independiente | Red | - | ✓ | - | ✓ | ✓ |
| RN09 | Permitir conectividad saliente del servidor para el túnel | Red | - | ✓ | - | ✓ | ✓ |
| RS01 | Aplicar permisos mínimos necesarios | Seguridad | ✓ | ✓ | ✓ | - | ✓ |
| RS02 | Separar cuentas administrativas y cotidianas | Seguridad | - | ✓ | - | - | ✓ |
| RS03 | Aplicar políticas de contraseñas y bloqueo | Seguridad | - | ✓ | - | - | ✓ |
| RS04 | Limitar conexiones mediante Firewall de Windows | Seguridad | - | ✓ | - | ✓ | ✓ |
| RS05 | Mantener protección antimalware y actualizaciones | Seguridad | - | ✓ | - | - | ✓ |
| RS06 | Proteger la administración web y limitarla a la red interna | Seguridad | ✓ | - | ✓ | ✓ | ✓ |
| RS07 | Validar datos y utilizar consultas preparadas | Seguridad | ✓ | - | ✓ | - | ✓ |
| RS08 | Limitar los permisos de la cuenta MariaDB de la web | Seguridad | ✓ | ✓ | ✓ | - | ✓ |
| RS09 | Verificar copias y restauración | Seguridad | ✓ | ✓ | - | - | ✓ |
| RS10 | Evitar publicar credenciales o datos reales | Seguridad | ✓ | ✓ | ✓ | - | ✓ |
| RS11 | No publicar servicios internos mediante el túnel | Seguridad | - | ✓ | ✓ | ✓ | ✓ |
| RS12 | Mantener el cliente externo fuera del dominio y de los recursos internos | Seguridad | - | ✓ | - | ✓ | ✓ |
