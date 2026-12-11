# 9. Selección de tecnologías, arquitectura y desarrollo

Para desarrollar el proyecto se han seleccionado tecnologías que permiten construir la aplicación web y gestionar la infraestructura del Hotel Perales.

## 9.1. Tecnologías seleccionadas

| Elemento | Tecnología | Uso en el proyecto |
|---|---|---|
| Lenguaje de programación | PHP | Desarrollo de la aplicación web y conexión con la base de datos. |
| Lenguajes web | HTML y CSS | Estructura y diseño visual de las páginas. |
| Lenguaje de bases de datos | SQL | Creación y gestión de tablas, relaciones y consultas. |
| Sistema gestor de bases de datos | MariaDB | Almacenamiento de clientes, habitaciones, solicitudes, detalles y cuentas `usuarios_web`. |
| Administración de la base de datos | phpMyAdmin | Gestión de MariaDB mediante una interfaz gráfica. |
| Servidor web | IIS | Alojamiento de la aplicación web en Windows Server. |
| Sistema operativo del servidor | Windows Server 2022 | Administración de la infraestructura y alojamiento de los servicios. |
| Sistema operativo del puesto de trabajo | Windows 10 Pro | Equipo único del personal, unido al dominio y utilizado para probar los distintos perfiles. |
| Sistema operativo del cliente de pruebas | Windows 10 | Simulación de usuario doméstico, fuera del dominio y conectado a NAT independiente del hipervisor. |
| Servicio de direccionamiento | DHCP Server | Asignación automática de IP, puerta de enlace y DNS al único puesto interno mediante el ámbito de `HOTEL-LAN`. |
| Enrutamiento y salida a Internet | RRAS/NAT | El servidor actúa como puerta de enlace del puesto interno y traduce sus conexiones de `HOTEL-LAN` hacia la interfaz WAN. |

## 9.2. Servicios necesarios

El servidor Windows Server 2022 contará con los siguientes servicios y componentes:

- **Active Directory Domain Services (AD DS):** administración centralizada de usuarios, grupos y equipos internos.
- **DNS:** resolución de nombres del dominio y de los servicios internos.
- **DHCP:** asignación automática de direcciones al equipo `W10-TRABAJO` mediante un único ámbito para `HOTEL-LAN`; se autorizará en Active Directory. El cliente externo recibirá su dirección del NAT independiente del hipervisor o de su router doméstico.
- **Remote Access / Routing and Remote Access (RRAS):** enrutamiento y NAT desde `HOTEL-LAN` hacia la interfaz WAN para proporcionar Internet al puesto de trabajo. El cliente externo no utiliza RRAS/NAT del hotel.
- **IIS y PHP mediante FastCGI:** alojamiento y ejecución de la aplicación web.
- **MariaDB:** almacenamiento de clientes, habitaciones, solicitudes, detalles y cuentas de acceso web (`usuarios_web`), independientes de las cuentas de Active Directory.
- **phpMyAdmin:** interfaz gráfica para administrar MariaDB; su acceso quedará limitado al entorno interno.
- **SMB:** gestión de carpetas compartidas con permisos por grupos de Active Directory; los distintos usuarios probarán esos permisos desde el mismo `W10-TRABAJO`.
- **Windows Server Backup y Programador de tareas:** realización de copias de seguridad de archivos y de la base de datos.
- **Cloudflare Quick Tunnel:** acceso externo temporal a la zona pública de la aplicación durante la demostración.

## 9.3. Justificación y viabilidad

Se han elegido estas tecnologías porque permiten desarrollar la aplicación web y gestionar los servicios del hotel desde un único servidor.

PHP y SQL permiten trabajar con la aplicación y su base de datos, mientras que MariaDB ofrece un sistema relacional adecuado para organizar la información mediante tablas y relaciones. IIS utiliza FastCGI para ejecutar las páginas PHP. phpMyAdmin facilita la administración gráfica de MariaDB.

Por otro lado, Windows Server 2022 centralizará los servicios de dominio, DNS, DHCP, enrutamiento/NAT, web, base de datos y almacenamiento. El único puesto interno `W10-TRABAJO` permitirá comprobar los diferentes usuarios de Windows y los roles de aplicación de recepción y dirección sin duplicar máquinas. `W10-CLIENTE` simulará a un visitante que accede desde su casa: utilizará una conexión a Internet independiente y comprobará la web pública mediante el túnel HTTPS de Cloudflare.

La solución se considera viable para el proyecto académico porque utiliza tres máquinas virtuales, una única LAN interna (`HOTEL-LAN`) y conexiones WAN/NAT independientes. No se crea una red LAN para clientes, ya que los visitantes acceden desde sus propias redes domésticas a través de Internet.

## 9.4. Organización del desarrollo colaborativo

El desarrollo del proyecto se organizará mediante un repositorio compartido en GitHub, que permitirá mantener el código y la documentación actualizados.

### 9.4.1. Organización del repositorio

El repositorio contendrá los archivos de la aplicación web, los scripts de la base de datos y la documentación del proyecto. Se mantendrán separados para facilitar su localización y mantenimiento.

### 9.4.2. Gestión de los cambios en la base de datos

La estructura de MariaDB se mantendrá mediante un archivo SQL que contendrá las instrucciones de creación de la base de datos y sus tablas.

Cuando se realicen modificaciones en la estructura, se actualizará el archivo `.sql` y se subirá la nueva versión a GitHub. De esta manera, todos los integrantes podrán disponer de la misma versión de la base de datos.

Antes de utilizar los cambios, se comprobará que el script se ejecuta correctamente en MariaDB y que las tablas y relaciones funcionan como se espera.
