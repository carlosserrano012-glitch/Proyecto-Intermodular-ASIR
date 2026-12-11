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
| RF06 | La aplicación deberá permitir consultar las solicitudes y actualizar su estado (pendiente, confirmada, rechazada o cancelada). No se modificarán las fechas ni las habitaciones de una solicitud ya enviada; para corregirla se registrará una nueva solicitud y la anterior se marcará como cancelada o rechazada, según corresponda. | Alta |
| RF07 | El sistema deberá almacenar en MariaDB los clientes, las habitaciones, las solicitudes, los detalles de las habitaciones incluidas y las cuentas de la aplicación. | Alta |
| RF08 | El sistema deberá disponer de una plataforma web pública accesible mediante un navegador, también desde una red externa durante la demostración. | Alta |
| RF09 | El sistema deberá disponer de una zona de administración protegida y accesible únicamente desde la red interna. | Alta |
| RF10 | El sistema deberá permitir realizar copias de seguridad de la base de datos y de los archivos importantes. | Alta |
| RF11 | El administrador deberá poder crear y administrar usuarios, grupos y equipos internos mediante Active Directory. | Alta |
| RF12 | El único puesto Windows 10 interno (`W10-TRABAJO`) deberá poder unirse al dominio y permitir que el personal pruebe sus respectivas cuentas de Windows desde ese mismo equipo. | Alta |
| RF13 | El sistema deberá permitir acceder a una carpeta compartida con permisos diferenciados por grupos. | Media |
| RF14 | El sistema deberá permitir consultar los registros básicos de acceso y los eventos relevantes para las pruebas. | Media |
| RF15 | El equipo Windows 10 externo deberá poder acceder a la web pública desde una red distinta de `HOTEL-LAN`, mediante la URL HTTPS temporal del túnel. | Alta |
| RF16 | Una misma solicitud de reserva podrá incluir una o varias habitaciones, que compartirán las mismas fechas de entrada y salida. | Alta |
| RF17 | La zona de administración deberá aplicar permisos diferenciados según el rol de `usuarios_web`: recepción podrá gestionar solicitudes y datos operativos, mientras que dirección dispondrá de permisos de consulta. | Alta |

Las solicitudes enviadas desde la web quedarán inicialmente en estado `pendiente`. La aplicación de prueba no confirmará automáticamente una reserva real ni se conectará con el inventario del hotel. Solo las solicitudes `confirmadas` bloquearán la disponibilidad; las pendientes, rechazadas y canceladas no la bloquearán. La confirmación exigirá volver a comprobar que todas las habitaciones estén activas y no tengan una reserva confirmada con fechas solapadas.

## 4.2. Requisitos no funcionales

Los requisitos no funcionales definen las características que deberá cumplir la solución.

| ID | Requisito | Prioridad |
|---|---|---|
| RNF01 | La infraestructura deberá estar formada por tres máquinas virtuales: un servidor Windows Server 2022, un puesto Windows 10 para el personal y un cliente Windows 10 para las comprobaciones finales. | Alta |
| RNF02 | Los servicios deberán instalarse y configurarse de forma organizada en Windows Server 2022, sin depender de Docker. | Alta |
| RNF03 | La plataforma deberá estar disponible mediante un navegador web. | Alta |
| RNF04 | La información almacenada deberá estar protegida mediante permisos, contraseñas seguras, firewall y medidas de seguridad del sistema. | Alta |
| RNF05 | La infraestructura deberá permitir tareas de administración y mantenimiento documentadas. | Media |
| RNF06 | La solución deberá disponer de mecanismos de copia de seguridad y pruebas de restauración. | Alta |
| RNF07 | La documentación del proyecto deberá mantenerse mediante un sistema de control de versiones. | Media |
| RNF08 | Para las pruebas se utilizarán datos ficticios; no se introducirán datos personales reales de huéspedes. | Alta |
| RNF09 | `W10-TRABAJO` utilizará el dominio y la única red interna `HOTEL-LAN`; `W10-CLIENTE` permanecerá fuera del dominio y utilizará una conexión externa independiente, sin conectarse a `HOTEL-LAN`. | Alta |
| RNF10 | La publicación externa será temporal y afectará únicamente a la web pública; no se expondrán servicios internos ni la zona de administración. | Alta |

## 4.3. Requisitos de red

Los requisitos de red establecen las necesidades de comunicación de la infraestructura.

| ID | Requisito | Prioridad |
|---|---|---|
| RN01 | `SRV-HOTEL` y `W10-TRABAJO` deberán estar conectados a la única red interna `HOTEL-LAN`. `W10-CLIENTE` utilizará una conexión NAT independiente del hipervisor o una conexión externa equivalente. | Alta |
| RN02 | El servidor deberá disponer de una dirección IP fija `192.168.50.10/24` en `HOTEL-LAN`. La interfaz WAN utilizará la configuración NAT proporcionada por el hipervisor. | Alta |
| RN03 | `W10-TRABAJO` deberá utilizar como DNS la dirección interna del controlador de dominio (`192.168.50.10`). `W10-CLIENTE` utilizará DNS proporcionado por su conexión NAT independiente o por el router doméstico simulado. | Alta |
| RN04 | La infraestructura deberá disponer de resolución DNS para el dominio y para el nombre interno de la web. | Alta |
| RN05 | Los puertos necesarios para AD DS, DNS, IIS y SMB deberán estar permitidos únicamente en los ámbitos de red requeridos. | Alta |
| RN06 | Windows Server deberá prestar DHCP únicamente en `HOTEL-LAN`, con un ámbito para el puesto interno y previa comprobación de que no hay otro DHCP activo en ese segmento. El servidor DHCP deberá autorizarse en Active Directory. | Alta |
| RN07 | Deberán realizarse pruebas de conectividad, resolución de nombres y acceso a los servicios. | Alta |
| RN08 | `W10-CLIENTE` deberá permanecer fuera de `HOTEL-LAN` y acceder a la web pública a través de Internet mediante la URL HTTPS del túnel. No recibirá direccionamiento del DHCP de `SRV-HOTEL`. | Alta |
| RN09 | La interfaz WAN de `SRV-HOTEL` deberá disponer de conectividad saliente a Internet para RRAS/NAT y para establecer el túnel HTTPS temporal, sin publicar directamente los servicios internos. | Alta |
| RN10 | Windows Server deberá utilizar RRAS/NAT para proporcionar salida a Internet al puesto interno conectado a `HOTEL-LAN` a través de la interfaz WAN. El cliente externo utilizará su propia conexión a Internet. | Alta |
| RN11 | La web pública deberá poder consultarse desde una red externa mediante el túnel HTTPS de Cloudflare. No se expondrán puertos entrantes del router ni servicios internos; el túnel solo publicará el sitio público de IIS. | Alta |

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
| RS12 | `W10-CLIENTE` no deberá pertenecer al dominio ni tener acceso a los recursos compartidos o administrativos de `HOTEL-LAN`. | Alta |
| RS13 | El cliente externo solo deberá poder acceder a la aplicación a través de la URL HTTPS pública. No se expondrán directamente la red `HOTEL-LAN`, la zona administrativa, SMB, DNS interno ni MariaDB. | Alta |

## 4.5. Prioridad de los requisitos

Los requisitos se clasificarán según su importancia para el funcionamiento del proyecto:

- **Alta:** requisitos necesarios para que el sistema pueda funcionar de forma segura y cumplir sus objetivos principales.
- **Media:** requisitos que mejoran la administración, el mantenimiento o la trazabilidad de la solución.
- **Baja:** requisitos que pueden incorporarse posteriormente sin afectar al funcionamiento principal.

## 4.6. Condiciones técnicas previas

- `W10-TRABAJO` deberá utilizar una edición compatible con la unión a un dominio de Active Directory, como **Windows 10 Pro, Enterprise o Education**. Windows 10 Home no permite la unión tradicional a un dominio local.
- `W10-CLIENTE` no necesita una edición compatible con la unión a dominio, ya que permanecerá fuera de Active Directory; utilizará el navegador para las pruebas finales y obtendrá su configuración IP del NAT independiente del hipervisor o de un router doméstico, nunca del DHCP de `SRV-HOTEL`.
- Windows 10 alcanzó el fin de soporte general el 14 de octubre de 2025. Para el laboratorio se utilizará únicamente con fines educativos y en una red controlada; para un equipo que se utilice de forma habitual o real se recomienda sustituirlo por Windows 11 Pro o una edición de Windows que siga recibiendo soporte ([información oficial de Microsoft](https://support.microsoft.com/es-es/windows/windows-10-support-has-ended-on-october-14-2025)).
- El rol DHCP deberá instalarse en `SRV-HOTEL`, autorizarse en Active Directory y configurarse con un único ámbito para `HOTEL-LAN`. No deberá existir otro DHCP activo en ese segmento. El adaptador WAN del servidor recibirá su configuración de la red NAT del hipervisor; `W10-CLIENTE` recibirá la suya del NAT independiente del hipervisor.
- RRAS/NAT deberá configurarse para que el servidor actúe como puerta de enlace de `W10-TRABAJO` en `HOTEL-LAN`. Solo la interfaz WAN tendrá la puerta de enlace predeterminada; la interfaz interna no tendrá gateway configurado. `W10-CLIENTE` no utilizará RRAS/NAT del hotel.
- Al tratarse de un controlador de dominio con dos interfaces, se desactivará el registro DNS en la interfaz WAN y el servicio DNS publicará la dirección interna de `HOTEL-LAN`. Se configurarán reenviadores DNS para resolver nombres de Internet. Esta precaución evita publicar direcciones que los equipos del dominio no pueden alcanzar.

