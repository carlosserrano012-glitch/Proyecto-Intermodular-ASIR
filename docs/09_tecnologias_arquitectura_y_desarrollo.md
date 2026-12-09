# 1. Selección de tecnologías y diseño de la arquitectura

Para desarrollar el proyecto se han seleccionado tecnologías que permiten construir la aplicación web y gestionar la infraestructura del Hotel Perales.

### 1.1. Tecnologías seleccionadas

| Elemento | Tecnología | Uso en el proyecto |
|---|---|---|
| Lenguaje de programación | PHP | Desarrollo de la aplicación web y conexión con la base de datos. |
| Lenguajes web | HTML y CSS | Estructura y diseño visual de las páginas. |
| Lenguaje de bases de datos | SQL | Creación y gestión de tablas, relaciones y consultas. |
| Sistema gestor de bases de datos | MariaDB | Almacenamiento de clientes, habitaciones, reservas y sus detalles. |
| Administración de la base de datos | phpMyAdmin | Gestión de MariaDB mediante una interfaz gráfica. |
| Servidor web | IIS | Alojamiento de la aplicación web en Windows Server. |
| Sistema operativo del servidor | Windows Server 2022 | Administración de la infraestructura y alojamiento de los servicios. |
| Sistemas operativos cliente | Windows 10 | Equipos de recepción, dirección y simulación de acceso externo. |

### 1.2. Servicios necesarios

El servidor Windows Server 2022 contará con los siguientes servicios y componentes:

- **Active Directory Domain Services (AD DS):** administración centralizada de usuarios, grupos y equipos internos.
- **DNS:** resolución de nombres del dominio y de los servicios internos.
- **DHCP (opcional):** asignación de direcciones a los equipos de `HOTEL-LAN`, solo si no existe otro servidor DHCP en esa red.
- **IIS y PHP mediante FastCGI:** alojamiento y ejecución de la aplicación web.
- **MariaDB:** almacenamiento de la información de la aplicación.
- **phpMyAdmin:** interfaz gráfica para administrar MariaDB; su acceso quedará limitado al entorno interno.
- **SMB:** gestión de carpetas compartidas para recepción y dirección.
- **Windows Server Backup y Programador de tareas:** realización de copias de seguridad de archivos y de la base de datos.
- **Cloudflare Quick Tunnel:** acceso externo temporal a la zona pública de la aplicación durante la demostración.

### 1.3. Justificación y viabilidad

Se han elegido estas tecnologías porque permiten desarrollar la aplicación web y gestionar los servicios del hotel desde un único servidor.

PHP y SQL permiten trabajar con la aplicación y su base de datos, mientras que MariaDB ofrece un sistema relacional adecuado para organizar la información mediante tablas y relaciones. IIS utiliza FastCGI para ejecutar las páginas PHP. phpMyAdmin facilita la administración gráfica de MariaDB.

Por otro lado, IIS y Windows Server 2022 permiten centralizar los servicios web y de infraestructura. Los equipos con Windows 10 servirán para comprobar el funcionamiento desde los puestos de recepción, dirección y el acceso externo.

La solución se considera viable para el proyecto académico, ya que aprovecha las máquinas virtuales y los recursos previstos, sin necesidad de incorporar servidores adicionales.

# 2. Organización del desarrollo colaborativo

El desarrollo del proyecto se organizará mediante un repositorio compartido en GitHub, que permitirá mantener el código y la documentación actualizados.

### 2.1. Organización del repositorio

El repositorio contendrá los archivos de la aplicación web, los scripts de la base de datos y la documentación del proyecto. Se mantendrán separados para facilitar su localización y mantenimiento.

### 2.2. Gestión de los cambios en la base de datos

La estructura de MariaDB se mantendrá mediante un archivo SQL que contendrá las instrucciones de creación de la base de datos y sus tablas.

Cuando se realicen modificaciones en la estructura, se actualizará el archivo `.sql` y se subirá la nueva versión a GitHub. De esta manera, todos los integrantes podrán disponer de la misma versión de la base de datos.

Antes de utilizar los cambios, se comprobará que el script se ejecuta correctamente en MariaDB y que las tablas y relaciones funcionan como se espera.
