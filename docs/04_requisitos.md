# 4. Establecimiento de requisitos

## 4.1. Requisitos funcionales

Los requisitos funcionales definen las funciones que deberá proporcionar el sistema.

| ID | Requisito | Prioridad |
|---|---|---|
| RF01 | El sistema deberá permitir registrar clientes de prueba. | Alta |
| RF02 | El sistema deberá permitir consultar y modificar los datos de los clientes. | Alta |
| RF03 | El sistema deberá permitir registrar y modificar habitaciones de prueba. | Alta |
| RF04 | El sistema deberá permitir consultar la disponibilidad de una o varias habitaciones para unas fechas determinadas, a partir de los datos de prueba. | Alta |
| RF05 | El sistema deberá permitir enviar solicitudes de reserva desde la web pública, seleccionando una o varias habitaciones para las mismas fechas. | Alta |
| RF06 | El sistema deberá permitir consultar, modificar y cancelar solicitudes existentes. | Alta |
| RF07 | El sistema deberá almacenar en MariaDB los clientes, las habitaciones, las solicitudes, los detalles de las habitaciones incluidas y las cuentas de la aplicación. | Alta |
| RF08 | El sistema deberá disponer de una plataforma web pública accesible mediante un navegador, también desde una red externa durante la demostración. | Alta |
| RF09 | El sistema deberá disponer de una zona de administración protegida y accesible únicamente desde la red interna. | Alta |
| RF10 | El sistema deberá permitir realizar copias de seguridad de la base de datos y de los archivos importantes. | Alta |
| RF11 | El administrador deberá poder crear y administrar usuarios, grupos y equipos internos mediante Active Directory. | Alta |
| RF12 | Los equipos Windows 10 de recepción y dirección/administración deberán poder unirse al dominio y permitir el inicio de sesión con cuentas de dominio. | Alta |
| RF13 | El sistema deberá permitir acceder a una carpeta compartida con permisos diferenciados por grupos. | Media |
| RF14 | El sistema deberá permitir consultar los registros básicos de acceso y los eventos relevantes para las pruebas. | Media |
| RF15 | El equipo Windows 10 externo deberá poder acceder a la web pública desde una red distinta de `HOTEL-LAN`, mediante la URL HTTPS temporal del túnel. | Alta |
| RF16 | Una misma solicitud de reserva podrá incluir una o varias habitaciones, que compartirán las mismas fechas de entrada y salida. | Alta |

Las solicitudes enviadas desde la web quedarán inicialmente en estado pendiente. La aplicación de prueba no confirmará automáticamente una reserva real ni se conectará con el inventario del hotel.

## 4.2. Requisitos no funcionales

Los requisitos no funcionales definen las características que deberá cumplir la solución.

| ID | Requisito | Prioridad |
|---|---|---|
| RNF01 | La infraestructura deberá estar formada por cuatro máquinas virtuales: un servidor Windows Server 2022 y tres equipos Windows 10. | Alta |
| RNF02 | Los servicios deberán instalarse y configurarse de forma organizada en Windows Server 2022, sin depender de Docker. | Alta |
| RNF03 | La plataforma deberá estar disponible mediante un navegador web. | Alta |
| RNF04 | La información almacenada deberá estar protegida mediante permisos, contraseñas seguras, firewall y medidas de seguridad del sistema. | Alta |
| RNF05 | La infraestructura deberá permitir tareas de administración y mantenimiento documentadas. | Media |
| RNF06 | La solución deberá disponer de mecanismos de copia de seguridad y pruebas de restauración. | Alta |
| RNF07 | La documentación del proyecto deberá mantenerse mediante un sistema de control de versiones. | Media |
| RNF08 | Para las pruebas se utilizarán datos ficticios; no se introducirán datos personales reales de huéspedes. | Alta |
| RNF09 | Los equipos internos utilizarán el dominio y la red `HOTEL-LAN`; el equipo externo permanecerá fuera del dominio y en una red separada. | Alta |
| RNF10 | La publicación externa será temporal y afectará únicamente a la web pública; no se expondrán servicios internos ni la zona de administración. | Alta |

## 4.3. Requisitos de red

Los requisitos de red establecen las necesidades de comunicación de la infraestructura.

| ID | Requisito | Prioridad |
|---|---|---|
| RN01 | El servidor, el equipo de recepción y el equipo de dirección deberán estar conectados a la misma red interna `HOTEL-LAN`. | Alta |
| RN02 | El servidor deberá disponer de una dirección IP fija en `HOTEL-LAN`. | Alta |
| RN03 | Los equipos internos deberán utilizar como DNS la dirección IP interna del controlador de dominio. | Alta |
| RN04 | La infraestructura deberá disponer de resolución DNS para el dominio y para el nombre interno de la web. | Alta |
| RN05 | Los puertos necesarios para AD DS, DNS, IIS y SMB deberán estar permitidos únicamente en los ámbitos de red requeridos. | Alta |
| RN06 | DHCP solo se habilitará en `HOTEL-LAN` si no existe otro servidor DHCP activo en esa red. | Media |
| RN07 | Deberán realizarse pruebas de conectividad, resolución de nombres y acceso a los servicios. | Alta |
| RN08 | El equipo externo deberá utilizar una red NAT independiente, disponer de salida a Internet y no tener acceso directo a `HOTEL-LAN`. | Alta |
| RN09 | El servidor deberá disponer de conectividad saliente a Internet para establecer el túnel HTTPS temporal, sin publicar directamente los servicios internos. | Alta |

## 4.4. Requisitos de seguridad

| ID | Requisito | Prioridad |
|---|---|---|
| RS01 | Las cuentas de usuario deberán disponer únicamente de los permisos necesarios para sus funciones. | Alta |
| RS02 | Las cuentas administrativas deberán separarse de las cuentas de uso cotidiano. | Alta |
| RS03 | Se aplicarán políticas de contraseñas y bloqueo de sesión mediante directivas de grupo. | Alta |
| RS04 | El Firewall de Windows deberá limitar las conexiones entrantes a los servicios necesarios. | Alta |
| RS05 | Microsoft Defender y las actualizaciones disponibles deberán mantenerse habilitados. | Alta |
| RS06 | La zona de administración web deberá requerir autenticación y solo será accesible desde la red interna. | Alta |
| RS07 | La aplicación deberá utilizar consultas preparadas y validar las entradas para reducir el riesgo de inyección SQL. | Alta |
| RS08 | La cuenta de MariaDB utilizada por la web deberá disponer solo de los permisos necesarios sobre la base de datos de la aplicación. | Alta |
| RS09 | Se deberán realizar copias de seguridad y comprobar que pueden restaurarse. | Alta |
| RS10 | Las credenciales y los datos reales de clientes no deberán incluirse en el repositorio ni en las capturas públicas del proyecto. | Alta |
| RS11 | El túnel HTTPS solo podrá apuntar al sitio público; no deberá publicar el controlador de dominio, DNS interno, SMB, MariaDB ni la zona de administración. | Alta |
| RS12 | El equipo externo no deberá pertenecer al dominio ni tener acceso a los recursos compartidos o administrativos de `HOTEL-LAN`. | Alta |

## 4.5. Prioridad de los requisitos

Los requisitos se clasificarán según su importancia para el funcionamiento del proyecto:

- **Alta:** requisitos necesarios para que el sistema pueda funcionar de forma segura y cumplir sus objetivos principales.
- **Media:** requisitos que mejoran la administración, el mantenimiento o la trazabilidad de la solución.
- **Baja:** requisitos que pueden incorporarse posteriormente sin afectar al funcionamiento principal.

## 4.6. Condiciones técnicas previas

- Las máquinas `W10-RECEPCION` y `W10-DIRECCION` deberán utilizar una edición compatible con la unión a un dominio de Active Directory, como **Windows 10 Pro, Enterprise o Education**. Windows 10 Home no permite la unión tradicional a un dominio local.
- `W10-CLIENTE` no necesita una edición compatible con la unión a dominio, ya que permanecerá fuera de Active Directory y únicamente utilizará un navegador para acceder a la web pública.
- Windows 10 alcanzó el fin de soporte general el 14 de octubre de 2025. Para el laboratorio se utilizará únicamente con fines educativos y en una red controlada; para un equipo que se utilice de forma habitual o real se recomienda sustituirlo por Windows 11 Pro o una edición de Windows que siga recibiendo soporte ([información oficial de Microsoft](https://support.microsoft.com/es-es/windows/windows-10-support-has-ended-on-october-14-2025)).
- La instalación del rol DHCP deberá evitar conflictos con el DHCP del router o del hipervisor. DHCP, si se utiliza, se configurará únicamente para `HOTEL-LAN`; la red NAT de `W10-CLIENTE` utilizará su propio servicio DHCP.
- Para ejecutar el túnel desde `SRV-HOTEL`, el servidor necesitará conectividad saliente a Internet. La interfaz conectada a `HOTEL-LAN` conservará la dirección fija y será la utilizada por los equipos del dominio para DNS. Si se añade una segunda interfaz NAT al servidor, deberá evitarse que registre su dirección externa en el DNS de Active Directory.

