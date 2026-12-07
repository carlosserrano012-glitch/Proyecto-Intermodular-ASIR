# 1. Identificación de los módulos o componentes principales

La solución propuesta para el **Hotel Perales** se divide en varios módulos y componentes que trabajan conjuntamente para proporcionar una infraestructura informática centralizada y una plataforma web de gestión de solicitudes de reserva.

La arquitectura del proyecto se organiza en los siguientes módulos principales:

## 1.1. Módulo de infraestructura y virtualización

Este módulo comprende la creación y configuración del entorno virtualizado en el que se desarrollará el proyecto.

Estará formado por cuatro máquinas virtuales con funciones diferenciadas:

| Máquina virtual | Función |
|---|---|
| **SRV-HOTEL** | Servidor principal con Windows Server 2022. Alojará los servicios de dominio, DNS, servidor web, base de datos, recursos compartidos y copias de seguridad. |
| **W10-RECEPCION** | Equipo interno destinado al personal de recepción, unido al dominio. |
| **W10-DIRECCION** | Equipo interno destinado a dirección o administración, también unido al dominio. |
| **W10-CLIENTE** | Equipo que simulará el acceso de un cliente externo a la página web, sin pertenecer al dominio. |

La infraestructura utilizará una red interna denominada `HOTEL-LAN` para comunicar el servidor y los equipos del personal, mientras que el equipo que representa al cliente utilizará una red externa independiente.

## 1.2. Módulo de administración de usuarios y equipos

Este módulo estará basado en **Active Directory Domain Services (AD DS)**, instalado en Windows Server 2022.

Su finalidad será centralizar la administración de las cuentas de usuario, grupos y equipos pertenecientes al entorno interno del hotel.

Sus principales funcionalidades serán:

- Creación y administración de usuarios ficticios.
- Organización de usuarios y equipos mediante unidades organizativas (OU).
- Creación de grupos para recepción, dirección y administración técnica.
- Unión de los equipos internos al dominio `hotelperales.test`.
- Aplicación de directivas de grupo (GPO).
- Configuración de políticas de contraseñas y bloqueo de sesión.
- Control de los permisos y privilegios de los usuarios.

Este módulo permitirá demostrar la administración centralizada de los recursos del dominio.

## 1.3. Módulo de servicios de red

Este módulo agrupa los servicios necesarios para garantizar la comunicación y resolución de nombres dentro de la infraestructura.

Estará compuesto por:

- **DNS:** permitirá resolver el nombre del dominio y los nombres internos de los servicios web.
- **DHCP (opcional):** permitirá asignar automáticamente direcciones IP a los equipos de la red interna, siempre que no exista otro servidor DHCP activo en ese segmento.
- **Configuración TCP/IP:** permitirá establecer la dirección IP fija del servidor y configurar los parámetros de red de los equipos internos.
- **Firewall de Windows:** controlará las conexiones y los puertos necesarios para cada servicio.

La red interna permitirá la comunicación entre el servidor, recepción y dirección. El equipo externo permanecerá aislado de los recursos internos.

## 1.4. Módulo de aplicación web

Este módulo estará formado por una aplicación web desarrollada en **PHP** y alojada mediante **Internet Information Services (IIS)**.

La aplicación se dividirá en dos zonas diferenciadas:

### Zona pública

- Presentación de la plataforma y del establecimiento.
- Consulta de habitaciones ficticias y sus características.
- Consulta de disponibilidad calculada a partir de los datos de prueba.
- Formulario para enviar solicitudes de reserva.
- Introducción de datos de contacto y fechas solicitadas.
- Confirmación de recepción de la solicitud, que quedará inicialmente pendiente.

### Zona de administración

- Inicio de sesión mediante cuentas propias de la aplicación.
- Consulta de solicitudes recibidas.
- Modificación del estado de las solicitudes.
- Alta, modificación y desactivación de habitaciones.
- Consulta y modificación de los datos de clientes ficticios.
- Acceso diferenciado según los permisos del personal de recepción y dirección.

Ambas zonas estarán separadas mediante sitios de IIS diferentes:

| Zona | Puerto | Acceso |
|---|---:|---|
| Pública | `80` | Acceso desde la red externa. |
| Administración | `8080` | Acceso exclusivo desde la red interna. |

## 1.5. Módulo de gestión de bases de datos

Este módulo estará basado en **MariaDB** y será el encargado de almacenar de forma centralizada la información utilizada por la aplicación web.

La base de datos se denominará `hotel_perales` y contará, como mínimo, con las siguientes tablas:

| Tabla | Descripción |
|---|---|
| **Clientes** | Almacenará los datos identificativos y de contacto ficticios. |
| **Habitaciones** | Contendrá información sobre las habitaciones de prueba, como su código, tipo, capacidad y estado. |
| **Reservas** | Almacenará las solicitudes recibidas, las fechas solicitadas y su estado. |
| **Usuarios_web** | Almacenará las cuentas necesarias para acceder a la zona de administración. |

La aplicación PHP se conectará a MariaDB mediante una cuenta específica con permisos limitados sobre la base de datos del proyecto.

## 1.6. Módulo de almacenamiento y recursos compartidos

Este módulo permitirá centralizar y organizar la documentación interna de ejemplo mediante el servicio **SMB de Windows Server**.

Se creará un recurso compartido para almacenar documentación ficticia, con diferentes carpetas y permisos según los grupos de Active Directory.

Los principales grupos serán:

- **GG_Recepcion:** acceso a la documentación necesaria para las tareas de recepción.
- **GG_Direccion:** acceso a la documentación administrativa autorizada.
- **GG_TI:** permisos necesarios para la administración y el mantenimiento técnico.

Los permisos se configurarán mediante permisos de recurso compartido y permisos NTFS, evitando accesos no autorizados.

## 1.7. Módulo de seguridad y protección

Este módulo reúne las medidas destinadas a proteger la infraestructura, los usuarios y la información almacenada.

Las principales medidas serán:

- Configuración del Firewall de Windows.
- Protección antimalware mediante Microsoft Defender.
- Aplicación de políticas de contraseñas y bloqueo mediante GPO.
- Asignación de permisos mínimos necesarios.
- Separación de las cuentas administrativas y las cuentas de uso cotidiano.
- Protección de la zona de administración web mediante autenticación.
- Validación de los datos recibidos por los formularios.
- Utilización de consultas preparadas para reducir el riesgo de inyección SQL.
- Restricción del acceso a los servicios internos desde redes externas.

## 1.8. Módulo de copias de seguridad y monitorización

Este módulo permitirá mantener respaldada la información importante y facilitar la supervisión del funcionamiento de la infraestructura.

Se utilizarán **Windows Server Backup** y el **Programador de tareas** para automatizar las copias de seguridad de archivos y los volcados de la base de datos MariaDB.

También se revisarán los registros de IIS y el Visor de eventos de Windows para identificar accesos e incidencias relevantes.

Se realizará una prueba de restauración para comprobar que las copias generadas permiten recuperar correctamente la información.

## 1.9. Módulo de acceso externo a la aplicación

Como complemento a la infraestructura interna, se contempla la posibilidad de publicar temporalmente la zona pública de la aplicación mediante **Cloudflare Quick Tunnel**.

Este componente permitirá que el equipo `W10-CLIENTE` pueda acceder a la web desde una red externa utilizando una dirección HTTPS temporal.

El túnel apuntará exclusivamente al sitio público de IIS. La zona administrativa, Active Directory, DNS interno, SMB y MariaDB permanecerán sin acceso desde Internet.

Esta funcionalidad tendrá únicamente fines demostrativos y de pruebas, no se utilizará como sistema de producción.
