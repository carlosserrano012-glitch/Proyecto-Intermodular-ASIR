# 5. Matriz de trazabilidad

La matriz de trazabilidad permite relacionar los requisitos definidos para el proyecto con los diferentes módulos de 2.º de ASIR que intervienen en su desarrollo.

| ID | Descripción | Tipo | ASGBD | ASO | IAW | Red | Seguridad |
|---|---|---|---|---|---|---|---|
| RF01 | Registrar clientes de prueba | Funcional | ✓ | - | ✓ | - | ✓ |
| RF02 | Consultar y modificar clientes | Funcional | ✓ | - | ✓ | - | ✓ |
| RF03 | Registrar y modificar habitaciones | Funcional | ✓ | - | ✓ | - | - |
| RF04 | Consultar disponibilidad | Funcional | ✓ | - | ✓ | ✓ | - |
| RF05 | Enviar solicitudes desde la web pública sin pertenecer al dominio | Funcional | ✓ | - | ✓ | ✓ | ✓ |
| RF06 | Consultar, modificar y cancelar solicitudes | Funcional | ✓ | - | ✓ | ✓ | ✓ |
| RF07 | Almacenar información en MariaDB | Funcional | ✓ | ✓ | ✓ | - | ✓ |
| RF08 | Disponer de web pública accesible desde red interna y, mediante túnel, desde otra red | Funcional | - | ✓ | ✓ | ✓ | ✓ |
| RF09 | Disponer de zona de administración interna protegida | Funcional | ✓ | ✓ | ✓ | ✓ | ✓ |
| RF10 | Realizar copias de seguridad y restauración | Funcional | ✓ | ✓ | - | - | ✓ |
| RF11 | Administrar usuarios, grupos y equipos con Active Directory | Funcional | - | ✓ | - | ✓ | ✓ |
| RF12 | Unir recepción y dirección al dominio | Funcional | - | ✓ | - | ✓ | ✓ |
| RF13 | Mantener el equipo de cliente fuera del dominio y acceder a la web pública | Funcional | - | ✓ | ✓ | ✓ | ✓ |
| RF14 | Acceder a carpetas compartidas con permisos diferenciados | Funcional | - | ✓ | - | ✓ | ✓ |
| RF15 | Consultar registros de acceso y eventos | Funcional | - | ✓ | ✓ | - | ✓ |
| RNF01 | Utilizar cuatro máquinas virtuales con funciones diferenciadas | No funcional | - | ✓ | - | ✓ | - |
| RNF02 | Instalar los servicios directamente en Windows Server | No funcional | - | ✓ | ✓ | ✓ | ✓ |
| RNF03 | Mantener la zona administrativa en la red interna y permitir acceso web público | No funcional | - | ✓ | ✓ | ✓ | ✓ |
| RNF04 | Proteger la información mediante medidas de seguridad | No funcional | ✓ | ✓ | ✓ | - | ✓ |
| RNF05 | Permitir mantenimiento y configuración documentados | No funcional | - | ✓ | ✓ | ✓ | ✓ |
| RNF06 | Disponer de copias de seguridad y pruebas de restauración | No funcional | ✓ | ✓ | - | - | ✓ |
| RNF07 | Mantener la documentación mediante control de versiones | No funcional | - | ✓ | ✓ | - | ✓ |
| RNF08 | Utilizar datos ficticios en las pruebas | No funcional | ✓ | - | ✓ | - | ✓ |
| RNF09 | No exponer servicios internos a Internet | No funcional | - | ✓ | - | ✓ | ✓ |
| RNF10 | Diferenciar equipos internos unidos al dominio y equipo externo | No funcional | - | ✓ | - | ✓ | ✓ |
| RN01 | Conectar servidor, recepción y dirección a la red interna | Red | - | ✓ | - | ✓ | ✓ |
| RN02 | Configurar IP fija en la interfaz interna del servidor | Red | - | ✓ | - | ✓ | - |
| RN03 | Configurar DNS del dominio en los dos equipos internos | Red | - | ✓ | - | ✓ | ✓ |
| RN04 | Resolver dominio y nombres internos de servicios | Red | - | ✓ | ✓ | ✓ | - |
| RN05 | Mantener al equipo externo en una red diferente y fuera del DNS interno | Red | - | ✓ | - | ✓ | ✓ |
| RN06 | Publicar temporalmente solo la web mediante un túnel HTTPS | Red | - | ✓ | ✓ | ✓ | ✓ |
| RN07 | Limitar puertos según el servicio y el ámbito de red | Red | - | ✓ | ✓ | ✓ | ✓ |
| RN08 | Evitar conflictos al configurar DHCP | Red | - | ✓ | - | ✓ | ✓ |
| RN09 | Probar conectividad desde redes internas y externas | Red | - | ✓ | ✓ | ✓ | ✓ |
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
| RS11 | Publicar exclusivamente el sitio público mediante el túnel | Seguridad | - | ✓ | ✓ | ✓ | ✓ |
| RS12 | Impedir que el equipo externo acceda a recursos internos | Seguridad | - | ✓ | - | ✓ | ✓ |
