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

# 2. Diagrama de casos de uso – Hotel Perales

El siguiente diagrama representa las principales funcionalidades del sistema propuesto para el **Hotel Perales** y los diferentes perfiles de usuario que interactuarán con él.

![Diagrama de casos de uso](https://raw.githubusercontent.com/carlosserrano012-glitch/Proyecto-Intermodular-ASIR/main/assets/img/DiagramaDeCasosDeUso.png)

Se identifican cuatro actores principales: **cliente, personal de recepción, dirección y administrador del sistema**. Cada uno dispone de diferentes funcionalidades en función de sus responsabilidades y de los permisos de acceso establecidos.

---

## 2.1. Identificación de los actores

### Cliente

Representa a cualquier persona que accede a la página web pública del hotel. No necesita disponer de una cuenta ni pertenecer al dominio para utilizar las funcionalidades públicas.

**Principales acciones:**

- Consultar información del hotel.
- Consultar las habitaciones disponibles.
- Consultar la disponibilidad de las habitaciones.
- Enviar una solicitud de reserva mediante el formulario web.

### Personal de recepción

Representa a los trabajadores encargados de atender y gestionar las solicitudes de reserva. Accederán a la aplicación desde un equipo interno autorizado.

**Principales acciones:**

- Iniciar sesión en la zona de administración.
- Consultar las solicitudes recibidas.
- Gestionar las solicitudes de reserva.
- Actualizar el estado de las solicitudes.
- Gestionar los datos de los clientes.
- Gestionar las habitaciones registradas en el sistema.

La gestión de solicitudes incluye su revisión y las operaciones necesarias para su seguimiento. La actualización del estado permite indicar si una solicitud está pendiente, confirmada, rechazada o cancelada.

### Dirección

Representa al personal responsable de la supervisión y consulta de la información administrativa del establecimiento.

**Principales acciones:**

- Iniciar sesión en la aplicación.
- Consultar información general del sistema.
- Consultar las solicitudes de reserva.
- Consultar la documentación almacenada en las carpetas compartidas a las que tenga acceso.

### Administrador del sistema

Es el responsable del mantenimiento y la administración de la infraestructura informática del proyecto.

**Principales acciones:**

- Administrar usuarios, grupos y equipos mediante Active Directory.
- Gestionar los permisos y las carpetas compartidas.
- Configurar y mantener los servicios de red y web.
- Realizar copias de seguridad y restauraciones.
- Revisar los registros y eventos del sistema.
- Aplicar políticas de seguridad a los equipos y usuarios.

---

## 2.2. Descripción general del funcionamiento

El funcionamiento del sistema se divide principalmente en dos entornos: la **aplicación web** y la **infraestructura informática interna**.

Por un lado, los clientes podrán acceder a la zona pública de la aplicación para consultar información del hotel, visualizar las habitaciones y comprobar su disponibilidad. También podrán enviar solicitudes de reserva mediante un formulario web. Estas solicitudes quedarán almacenadas en la base de datos MariaDB con estado pendiente hasta que sean revisadas por el personal autorizado.

Por otro lado, el personal de recepción y dirección accederá a las funcionalidades internas que tenga autorizadas mediante la zona de administración de la aplicación y los recursos compartidos de la infraestructura.

El personal de recepción será el encargado de revisar y gestionar las solicitudes recibidas, actualizar sus estados y mantener la información de clientes y habitaciones.

La dirección podrá consultar la información y las solicitudes de reserva, además de acceder a la documentación compartida que le corresponda.

Por último, el administrador del sistema tendrá responsabilidades centradas en la configuración, el mantenimiento y la seguridad de los servicios informáticos, así como en la administración de usuarios y equipos mediante Active Directory.

---

## 2.3. Organización de las funcionalidades

Las funcionalidades representadas en el diagrama se agrupan según el tipo de usuario:

| Perfil | Funcionalidades principales |
|---|---|
| **Cliente** | Consultar información del hotel, visualizar habitaciones, comprobar disponibilidad y enviar solicitudes de reserva. |
| **Recepción** | Consultar y gestionar solicitudes, actualizar estados y mantener los datos de clientes y habitaciones. |
| **Dirección** | Consultar información del sistema y solicitudes de reserva, además de acceder a la documentación compartida autorizada. |
| **Administrador del sistema** | Mantener la infraestructura, gestionar usuarios y permisos, configurar servicios, aplicar medidas de seguridad y realizar copias de respaldo. |

---

## 2.4. Consideraciones de acceso y seguridad

El acceso a las funcionalidades estará limitado según el perfil y las responsabilidades de cada actor.

La zona pública podrá utilizarse sin autenticación, ya que está destinada a los visitantes de la web. En cambio, la zona de administración requerirá iniciar sesión mediante las cuentas propias de la aplicación.

La autenticación de la aplicación web será independiente de Active Directory. Este último se utilizará para gestionar las cuentas de Windows, los grupos y los equipos internos del laboratorio.

Además, los permisos de acceso a las carpetas compartidas se establecerán mediante grupos de Active Directory, evitando que los usuarios puedan consultar documentación que no les corresponda.

Las funciones de administración técnica estarán reservadas al administrador del sistema, con el objetivo de mantener la seguridad y el correcto funcionamiento de la infraestructura.

Por último, se utilizarán datos ficticios durante las pruebas, ya que se trata de una simulación académica que no estará conectada a los sistemas reales del Hotel Perales.
