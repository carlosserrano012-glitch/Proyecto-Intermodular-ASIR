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

La base de datos se denominará `hotel_perales` y contará con cinco tablas:

| Tabla | Descripción |
|---|---|
| **clientes** | Almacena los datos de contacto de las personas que realizan solicitudes. |
| **habitaciones** | Contiene el código, tipo, capacidad y estado de las habitaciones. |
| **reservas** | Guarda los datos generales de cada solicitud: cliente, fechas, estado y, si existe, el usuario que la ha gestionado. |
| **detalle_reservas** | Relaciona cada reserva con las habitaciones que incluye. Cada fila representa una habitación. |
| **usuarios_web** | Almacena las cuentas de recepción y dirección para acceder a la zona de administración. |

La separación entre `reservas` y `detalle_reservas` permite que una solicitud incluya una o varias habitaciones. La aplicación PHP se conectará a MariaDB mediante una cuenta específica con permisos limitados sobre la base de datos del proyecto.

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

# 3. Diseño de la base de datos

La base de datos `hotel_perales` se ha diseñado para guardar los datos de los clientes, las habitaciones, las solicitudes de reserva y las cuentas del personal. Una misma solicitud puede incluir varias habitaciones, por lo que se utiliza una tabla de detalle para relacionarlas.

## 3.1. Tablas

| Tabla | Información que almacena |
|---|---|
| `clientes` | Identificador, nombre, apellidos, correo electrónico, teléfono y fecha de alta. |
| `habitaciones` | Identificador, código, tipo, capacidad, estado y descripción. |
| `usuarios_web` | Identificador, nombre de usuario, hash de la contraseña, rol, estado de la cuenta y fecha de creación. Estas cuentas son propias de la aplicación y no sustituyen a Active Directory. |
| `reservas` | Identificador, cliente, usuario responsable de la gestión si lo hay, fechas de entrada y salida, fecha de solicitud, fecha de gestión y estado. |
| `detalle_reservas` | Identificador del detalle, reserva a la que pertenece y habitación incluida. Cada registro representa una habitación dentro de una reserva. |

## 3.2. Modelo entidad-relación

El modelo entidad-relación representa las cinco tablas y las relaciones entre ellas. Sus cardinalidades son las siguientes:

- **CLIENTES – REALIZA – RESERVAS:** un cliente puede realizar cero o muchas reservas `(0,N)`. Cada reserva pertenece a un único cliente `(1,1)`.
- **RESERVAS – INCLUYE – DETALLE_RESERVAS:** una reserva debe incluir uno o varios detalles `(1,N)`. Cada detalle pertenece a una única reserva `(1,1)`.
- **DETALLE_RESERVAS – APARECE EN – HABITACIONES:** cada detalle corresponde a una única habitación `(1,1)`. Una habitación puede no aparecer en ninguna reserva o aparecer en varias a lo largo del tiempo `(0,N)`.
- **USUARIOS_WEB – GESTIONA – RESERVAS:** un usuario puede gestionar cero o muchas reservas `(0,N)`. Una reserva puede no tener un usuario responsable o tener uno `(0,1)`.

![Modelo ER](https://raw.githubusercontent.com/carlosserrano012-glitch/Proyecto-Intermodular-ASIR/main/assets/img/Diagrama_ER_de_Reservas_Hoteleras.png)

## 3.3. Modelo relacional

El modelo relacional se implementa en MariaDB mediante el script SQL. En él se define la base de datos `hotel_perales`, las cinco tablas, sus campos y las restricciones que relacionan los datos.

De forma resumida, las claves principales y las relaciones son:

- `clientes`: clave primaria `id_cliente`.
- `habitaciones`: clave primaria `id_habitacion`.
- `usuarios_web`: clave primaria `id_usuario`.
- `reservas`: clave primaria `id_reserva`; `id_cliente` es clave foránea hacia `clientes` e `id_usuario_gestion` es una clave foránea opcional hacia `usuarios_web`.
- `detalle_reservas`: clave primaria `id_detalle`; `id_reserva` es clave foránea hacia `reservas` e `id_habitacion` es clave foránea hacia `habitaciones`.


El siguiente código SQL permite crear la base de datos `hotel_perales` y sus cinco tablas. Se incluyen las claves primarias, claves foráneas y restricciones necesarias para mantener la coherencia de los datos.

```sql
-- Base de datos del proyecto de reservas del Hotel Perales.
CREATE DATABASE IF NOT EXISTS hotel_perales
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

USE hotel_perales;


-- 1. Clientes que envían solicitudes de reserva.
CREATE TABLE clientes (
    id_cliente INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(80) NOT NULL,
    apellidos VARCHAR(120) NOT NULL,
    email VARCHAR(254) NOT NULL,
    telefono VARCHAR(20) NULL,
    fecha_alta DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;


-- 2. Habitaciones del hotel y su estado de uso.
CREATE TABLE habitaciones (
    id_habitacion INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    codigo VARCHAR(10) NOT NULL UNIQUE,
    tipo VARCHAR(40) NOT NULL,
    capacidad TINYINT UNSIGNED NOT NULL,
    estado ENUM('activa', 'mantenimiento', 'inactiva')
        NOT NULL DEFAULT 'activa',
    descripcion VARCHAR(255) NULL,

    CONSTRAINT chk_habitaciones_capacidad
        CHECK (capacidad > 0)
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;


-- 3. Cuentas de acceso a la aplicación para recepción y dirección.
-- Son independientes de las cuentas de Windows gestionadas con Active Directory.
CREATE TABLE usuarios_web (
    id_usuario INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    nombre_usuario VARCHAR(50) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    rol ENUM('recepcion', 'direccion') NOT NULL,
    activo TINYINT(1) NOT NULL DEFAULT 1,
    fecha_creacion DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT chk_usuarios_web_activo
        CHECK (activo IN (0, 1))
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;


-- 4. Solicitud general de un cliente, con fechas y estado.
-- Una reserva puede incluir varias habitaciones.
CREATE TABLE reservas (
    id_reserva INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    id_cliente INT UNSIGNED NOT NULL,
    id_usuario_gestion INT UNSIGNED NULL,
    fecha_entrada DATE NOT NULL,
    fecha_salida DATE NOT NULL,
    fecha_solicitud DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    fecha_gestion DATETIME NULL,
    estado ENUM('pendiente', 'confirmada', 'rechazada', 'cancelada')
        NOT NULL DEFAULT 'pendiente',

    INDEX idx_reservas_estado_fechas
        (estado, fecha_entrada, fecha_salida),

    CONSTRAINT chk_reservas_fechas
        CHECK (fecha_salida > fecha_entrada),

    CONSTRAINT fk_reservas_cliente
        FOREIGN KEY (id_cliente)
        REFERENCES clientes(id_cliente)
        ON UPDATE CASCADE
        ON DELETE RESTRICT,

    CONSTRAINT fk_reservas_usuario_gestion
        FOREIGN KEY (id_usuario_gestion)
        REFERENCES usuarios_web(id_usuario)
        ON UPDATE CASCADE
        ON DELETE SET NULL
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;


-- 5. Habitaciones incluidas en cada reserva: una fila por habitación.
-- Una reserva debe crearse con al menos un detalle desde la aplicación PHP.
CREATE TABLE detalle_reservas (
    id_detalle INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    id_reserva INT UNSIGNED NOT NULL,
    id_habitacion INT UNSIGNED NOT NULL,

    -- Impide repetir una habitación dentro de la misma reserva.
    CONSTRAINT uq_detalle_reserva_habitacion
        UNIQUE (id_reserva, id_habitacion),

    -- Facilita localizar las reservas en las que aparece una habitación.
    INDEX idx_detalle_habitacion_reserva
        (id_habitacion, id_reserva),

    CONSTRAINT fk_detalle_reserva
        FOREIGN KEY (id_reserva)
        REFERENCES reservas(id_reserva)
        ON UPDATE CASCADE
        ON DELETE CASCADE,

    CONSTRAINT fk_detalle_habitacion
        FOREIGN KEY (id_habitacion)
        REFERENCES habitaciones(id_habitacion)
        ON UPDATE CASCADE
        ON DELETE RESTRICT
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;
```


## 3.4. Restricciones y reglas principales

El script SQL incluye las siguientes comprobaciones para mantener la coherencia de los datos:

- El código de cada habitación y el nombre de cada usuario web no se pueden repetir.
- La capacidad de una habitación debe ser mayor que cero.
- El campo `activo` de `usuarios_web` solo admite los valores `0` y `1`.
- La fecha de salida debe ser posterior a la fecha de entrada.
- La misma habitación no puede aparecer dos veces en una misma reserva.
- Las claves foráneas impiden crear relaciones con clientes, habitaciones, usuarios o reservas que no existan.

Cuando se elimina una reserva, también se eliminan sus filas de `detalle_reservas`. En cambio, no se permite eliminar un cliente que tenga reservas relacionadas ni una habitación que aparezca en un detalle. Si se elimina un usuario que figura como responsable de una reserva, la reserva se conserva y el campo `id_usuario_gestion` queda vacío.

Hay dos comprobaciones que debe realizar la aplicación PHP: asegurarse de que cada reserva se cree con al menos una habitación y comprobar que las habitaciones seleccionadas estén disponibles para las fechas solicitadas. El script SQL no impide por sí solo que se creen reservas de distintas solicitudes para la misma habitación en fechas que se solapen.

# 4. Selección de tecnologías y diseño de la arquitectura

Para desarrollar el proyecto se han seleccionado tecnologías que permiten construir la aplicación web y gestionar la infraestructura del Hotel Perales.

### 4.1. Tecnologías seleccionadas

| Elemento | Tecnología | Uso en el proyecto |
|---|---|---|
| Lenguaje de programación | PHP | Desarrollo de la aplicación web y conexión con la base de datos. |
| Lenguajes web | HTML y CSS | Estructura y diseño visual de las páginas. |
| Lenguaje de bases de datos | SQL | Creación y gestión de tablas, relaciones y consultas. |
| Sistema gestor de bases de datos | MariaDB | Almacenamiento de clientes, habitaciones y reservas. |
| Administración de la base de datos | phpMyAdmin | Gestión de MariaDB mediante una interfaz gráfica. |
| Servidor web | IIS | Alojamiento de la aplicación web en Windows Server. |
| Sistema operativo del servidor | Windows Server 2022 | Administración de la infraestructura y alojamiento de los servicios. |
| Sistemas operativos cliente | Windows 10 | Equipos de recepción, dirección y simulación de acceso externo. |

### 4.2. Servicios necesarios

El servidor Windows Server 2022 contará con los siguientes servicios y componentes:

- **Active Directory Domain Services (AD DS):** administración centralizada de usuarios, grupos y equipos internos.
- **DNS:** resolución de nombres del dominio y de los servicios internos.
- **IIS y PHP mediante FastCGI:** alojamiento y ejecución de la aplicación web.
- **MariaDB:** almacenamiento de la información de la aplicación.
- **SMB:** gestión de carpetas compartidas para recepción y dirección.
- **Windows Server Backup y Programador de tareas:** realización de copias de seguridad de archivos y de la base de datos.
- **Cloudflare Quick Tunnel:** acceso externo temporal a la zona pública de la aplicación durante las demostraciones.

### 4.3. Justificación y viabilidad

Se han elegido estas tecnologías porque permiten desarrollar la aplicación web y gestionar los servicios del hotel desde un único servidor.

PHP y SQL permiten trabajar con la aplicación y su base de datos, mientras que MariaDB ofrece un sistema relacional adecuado para organizar la información mediante tablas y relaciones. phpMyAdmin facilita la administración de la base de datos.

Por otro lado, IIS y Windows Server 2022 permiten centralizar los servicios web y de infraestructura. Los equipos con Windows 10 servirán para comprobar el funcionamiento desde los puestos de recepción, dirección y el acceso externo.

La solución se considera viable para el proyecto académico, ya que aprovecha las máquinas virtuales y los recursos previstos, sin necesidad de incorporar servidores adicionales.

# 5. Organización del desarrollo colaborativo

El desarrollo del proyecto se organizará mediante un repositorio compartido en GitHub, que permitirá mantener el código y la documentación actualizados.

### 5.1. Organización del repositorio

El repositorio contendrá los archivos de la aplicación web, los scripts de la base de datos y la documentación del proyecto. Se mantendrán separados para facilitar su localización y mantenimiento.

### 5.2. Gestión de los cambios en la base de datos

La estructura de MariaDB se mantendrá mediante un archivo SQL que contendrá las instrucciones de creación de la base de datos y sus tablas.

Cuando se realicen modificaciones en la estructura, se actualizará el archivo `.sql` y se subirá la nueva versión a GitHub. De esta manera, todos los integrantes podrán disponer de la misma versión de la base de datos.

Antes de utilizar los cambios, se comprobará que el script se ejecuta correctamente en MariaDB y que las tablas y relaciones funcionan como se espera.
