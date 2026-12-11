# 2. Análisis del contexto

## 2.1. Situación actual

El Hotel Perales está situado en la Avenida Pío XII, 3, 45600, Talavera de la Reina (Toledo). Su web oficial ofrece información general del establecimiento, un apartado de instalaciones y una sección de localización y contacto. En ella figuran el teléfono 925 803 900 y un correo electrónico de contacto ([web oficial](https://www.hotelperales.es/); [localización y contacto](https://www.hotelperales.es/localizacion-y-contacto-hotel-perales-talavera)).

La sección oficial de reservas explica que el cliente debe ponerse en contacto con el hotel por teléfono o correo electrónico y especifica que no se realizan reservas online. También indica que los precios deben consultarse por esos mismos canales ([reservas del Hotel Perales](https://www.hotelperales.es/reservas-hotel-perales-talavera)). Esta información permite identificar una limitación concreta de la presencia digital actual: la web sirve como escaparate informativo, pero no ofrece un proceso propio de consulta de disponibilidad y envío de reservas.

Según las observaciones iniciales facilitadas para el proyecto, parte del registro administrativo y económico se realiza mediante anotaciones y documentación manual, incluido un libro de cuentas. Este dato se incorpora como información de partida del trabajo y deberá validarse con el personal del hotel antes de formular conclusiones sobre todos sus procesos internos.

No se afirma que el establecimiento carezca de conexión a Internet, página web o de cualquier herramienta informática. El análisis se centra en la falta de una reserva online propia visible en su web y en los procedimientos manuales comunicados para la realización de este proyecto.

## 2.2. Necesidades detectadas

A partir de la información pública consultada y de las observaciones iniciales del proyecto, se identifican las siguientes necesidades:

- Disponer de una aplicación web que permita enviar solicitudes de reserva sin depender exclusivamente del teléfono o del correo electrónico, pudiendo incluir una o varias habitaciones para las mismas fechas.
- Centralizar la información de clientes, habitaciones y solicitudes en una base de datos.
- Permitir que recepción consulte, revise y actualice las solicitudes desde una zona de administración.
- Mantener un registro organizado del estado de cada solicitud: pendiente, confirmada, rechazada o cancelada.
- Centralizar las cuentas de Windows mediante Active Directory y administrar en la aplicación web los perfiles `recepcion` y `direccion` mediante `usuarios_web`.
- Utilizar un único puesto Windows 10 para las tareas del personal y probar desde él los diferentes perfiles de acceso, sin disponer de un equipo físico o virtual por departamento.
- Mantener el puesto de trabajo en una única red interna del hotel y situar al cliente de pruebas fuera de ella, simulando a una persona que accede desde su domicilio a través de Internet.
- Organizar el acceso a documentos compartidos mediante grupos y permisos.
- Proteger los datos mediante medidas de seguridad y copias de respaldo.
- Disponer de una infraestructura sencilla de mantener y adecuada a los recursos de un proyecto de 2.º de ASIR.

## 2.3. Entorno tecnológico propuesto

La solución se desarrollará en un laboratorio compuesto por **tres máquinas virtuales**: un servidor y dos equipos Windows 10 con funciones diferenciadas.

| Máquina | Sistema operativo | Función | Pertenencia al dominio |
|---|---|---|---|
| `SRV-HOTEL` | Windows Server 2022 | Controlador de dominio, DNS, DHCP, RRAS/NAT, IIS, PHP, MariaDB, recurso compartido y copias de seguridad. Tendrá una interfaz interna y una interfaz WAN. | Controlador del dominio `hotelperales.test` |
| `W10-TRABAJO` | Windows 10 Pro | Puesto compartido del personal. Permitirá iniciar sesión con las cuentas de Windows que correspondan y probar los perfiles de aplicación `recepcion` y `direccion` de `usuarios_web`. | Sí |
| `W10-CLIENTE` | Windows 10 | Simulación de un usuario doméstico que accede a la web pública desde Internet. Utilizará NAT independiente del hipervisor, sin conectarse a la LAN del hotel ni recibir DHCP de `SRV-HOTEL`. | No |

`SRV-HOTEL` y `W10-TRABAJO` se conectarán a la única red interna `HOTEL-LAN` (`192.168.50.0/24`). El servidor dispondrá además de una interfaz WAN conectada a NAT del hipervisor. `W10-CLIENTE` no estará conectado a `HOTEL-LAN`: utilizará una conexión NAT independiente del hipervisor para simular la conexión de un usuario desde su casa. En una situación real, ese usuario emplearía el router y la conexión a Internet de su domicilio.

Para ofrecer la demostración pública, `SRV-HOTEL` utilizará su interfaz WAN para mantener el túnel HTTPS temporal de `cloudflared`. El proceso `cloudflared` iniciará una conexión saliente hacia Cloudflare y publicará únicamente el sitio público de IIS. `W10-CLIENTE` accederá a Internet por su propia conexión NAT independiente (o, en el caso real, por el router de su domicilio) y abrirá la URL HTTPS temporal. No recibirá ninguna dirección de `SRV-HOTEL`, no utilizará su puerta de enlace y no tendrá conexión directa con `HOTEL-LAN`.

En el servidor se instalarán los siguientes servicios y componentes:

- **Active Directory Domain Services (AD DS):** administración centralizada de usuarios, grupos y equipos internos.
- **DNS:** resolución de nombres del dominio y de la web interna.
- **DHCP:** asignación automática de dirección IP, puerta de enlace y DNS al puesto `W10-TRABAJO` dentro de `HOTEL-LAN`. El cliente externo obtendrá su configuración de red de su router doméstico o del NAT independiente del hipervisor, nunca de `SRV-HOTEL`.
- **IIS:** publicación de los sitios web público e interno de administración.
- **PHP:** ejecución de la aplicación web mediante FastCGI de IIS.
- **MariaDB:** almacenamiento de clientes, habitaciones, solicitudes de reserva, habitaciones incluidas en cada solicitud y cuentas `usuarios_web` del personal.
- **Servicios de archivos e impresión (SMB):** carpeta compartida para documentación administrativa de prueba, con permisos por grupos.
- **Windows Server Backup y tareas programadas:** copias de los archivos y volcados de la base de datos.
- **RRAS/NAT:** enrutamiento y traducción de direcciones para que el puesto interno `W10-TRABAJO` pueda acceder a Internet a través de la interfaz WAN de `SRV-HOTEL`. No se utilizará RRAS/NAT para el cliente externo, que dispondrá de su propia conexión a Internet.
- **Cloudflare Tunnel (`cloudflared`):** publicación temporal y exclusiva de la web pública durante la demostración externa, mediante una conexión saliente desde el servidor.

La virtualización se realizará mediante el hipervisor disponible en el equipo. Docker no forma parte de la arquitectura elegida: los servicios se instalarán directamente en Windows Server 2022 para mantener una configuración coherente con los contenidos y recursos del proyecto.

## 2.4. Usuarios implicados

Los principales usuarios y participantes relacionados con el sistema serán:

- **Clientes:** consultarán la información de la web pública y enviarán solicitudes de reserva. En el laboratorio se utilizarán datos ficticios. El equipo `W10-CLIENTE` representará a uno de estos usuarios externos.
- **Personal de recepción:** utilizará `W10-TRABAJO`, iniciando sesión con la cuenta de Windows correspondiente y accediendo a la aplicación con el usuario web de rol `recepcion`, que podrá gestionar solicitudes y los datos operativos autorizados.
- **Dirección o administración:** utilizará el mismo `W10-TRABAJO`, pero iniciará sesión con su propia cuenta de Windows y en la aplicación con el usuario web de rol `direccion`, con permisos de consulta. No se crea una máquina virtual independiente para dirección.
- **Administrador del sistema:** será responsable del dominio, los usuarios, los equipos, los servicios, las copias de seguridad y la seguridad de la infraestructura.

La autenticación de Windows mediante Active Directory se utilizará para las cuentas del personal y para el único equipo interno `W10-TRABAJO`. Las cuentas `usuarios_web` de MariaDB son independientes de las cuentas de Active Directory: se utilizarán para iniciar sesión en la aplicación y aplicar permisos propios de sus roles. No habrá inicio de sesión único entre ambos sistemas. `W10-CLIENTE` permanecerá fuera del dominio y utilizará la configuración DNS que le proporcione su NAT independiente o su router doméstico.

## 2.5. Oportunidad y límites del análisis

La mejora principal no consiste en sustituir la web informativa actual, sino en diseñar una aplicación de prueba que añada una vía estructurada para enviar y gestionar solicitudes de reserva. Una solicitud podrá incluir una o varias habitaciones para las mismas fechas. No se considerará una reserva confirmada automáticamente: el personal deberá revisarla y actualizar su estado.

La información pública del hotel no permite conocer todos sus procedimientos internos, el número de trabajadores, el inventario real de habitaciones ni el software que pudiera utilizar de forma privada. Por ello, esos datos no se inventarán. Para las pruebas se crearán habitaciones, usuarios y reservas ficticios.

