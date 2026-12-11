# 6. Arquitectura técnica propuesta

## 6.1. Diseño general

La arquitectura definitiva se plantea para un laboratorio académico formado por **tres máquinas virtuales**:

1. `SRV-HOTEL`: servidor Windows Server 2022 que centraliza los servicios de dominio, DNS, DHCP, salida a Internet para la red de trabajo, aplicación web, base de datos, recursos compartidos y copias de seguridad.
2. `W10-TRABAJO`: único puesto Windows 10 del personal, unido al dominio. Desde este mismo equipo se probarán las cuentas de Windows y los perfiles de aplicación de recepción y dirección, con permisos diferentes.
3. `W10-CLIENTE`: equipo Windows 10 que simulará a una persona que se encuentra en su casa y visita la web del hotel desde Internet. No formará parte de la red del hotel, no se unirá al dominio y no recibirá una dirección IP del DHCP de `SRV-HOTEL`.

La infraestructura del hotel tendrá **una única red LAN interna**, denominada `HOTEL-LAN`, que conectará `SRV-HOTEL` y `W10-TRABAJO`. El servidor dispondrá de una segunda interfaz WAN conectada a la red NAT del hipervisor para acceder a Internet. La tercera máquina, `W10-CLIENTE`, utilizará su propia conexión NAT independiente del hipervisor, simulando el router y la conexión a Internet de un domicilio. No existirá una segunda LAN del hotel para los clientes.

![Diagrama de red de tres máquinas virtuales con una única LAN interna y cliente externo](https://raw.githubusercontent.com/carlosserrano012-glitch/Proyecto-Intermodular-ASIR/main/assets/img/Diagrama_red_3VM_una_LAN.png)

El puesto `W10-TRABAJO` recibirá su dirección IP, puerta de enlace y DNS del servicio DHCP de Windows Server dentro de `HOTEL-LAN`. Cuando acceda a Internet, enviará el tráfico a `SRV-HOTEL`, que realizará NAT hacia su interfaz WAN mediante RRAS. En cambio, `W10-CLIENTE` recibirá su configuración de red desde el NAT independiente del hipervisor (o, en un caso real, desde el router doméstico) y accederá directamente a Internet por esa conexión, sin pasar por `SRV-HOTEL`.

Para que el usuario externo pueda consultar la web, `cloudflared`, ejecutado en `SRV-HOTEL`, establecerá una conexión saliente con Cloudflare y publicará exclusivamente el sitio público de IIS. `W10-CLIENTE` abrirá la URL HTTPS temporal desde su navegador y podrá consultar las habitaciones y enviar formularios. No habrá una conexión de red directa entre el cliente y `HOTEL-LAN`, ni se abrirán puertos entrantes del router del hotel.

## 6.2. Máquinas virtuales

| Elemento | `SRV-HOTEL` | `W10-TRABAJO` | `W10-CLIENTE` |
|---|---|---|---|
| Sistema operativo | Windows Server 2022 | Windows 10 Pro, Enterprise o Education | Windows 10 |
| Función | Controlador de dominio, servidor de infraestructura, web y base de datos; puerta de enlace NAT para HOTEL-LAN | Puesto compartido del personal para probar las funciones de recepción y dirección | Simulación de un usuario doméstico que accede a la página pública desde Internet |
| Red | `HOTEL-LAN` y WAN/NAT | `HOTEL-LAN` | NAT independiente del hipervisor; no conectado a HOTEL-LAN |
| Configuración IP | `192.168.50.10/24` fija en HOTEL-LAN; WAN por DHCP del hipervisor | DHCP de `SRV-HOTEL` | DHCP del NAT independiente del hipervisor (o del router doméstico real) |
| Puerta de enlace | Solo en la interfaz WAN | `192.168.50.10` | La proporcionada por el NAT independiente o router doméstico |
| DNS | DNS interno del dominio en HOTEL-LAN; reenviadores para consultas externas | `192.168.50.10` | DNS proporcionado por el NAT independiente o router doméstico |
| Dominio | Controlador del dominio `hotelperales.test` | Unido a `hotelperales.test` | No pertenece al dominio |

`W10-TRABAJO` será un equipo compartido. El personal podrá iniciar sesión en Windows con su cuenta de dominio y, en el navegador, utilizar su cuenta de aplicación correspondiente. Los perfiles `recepcion` y `direccion` de `usuarios_web` no necesitan ordenadores diferentes: se pueden probar sucesivamente desde el mismo equipo.

Las cuentas de Windows administradas por Active Directory y las cuentas `usuarios_web` almacenadas en MariaDB son **mecanismos de autenticación independientes**. En esta versión no habrá inicio de sesión único entre ambos sistemas. Las cuentas de Active Directory se utilizarán para iniciar sesión en Windows y aplicar permisos sobre los recursos compartidos; las cuentas `usuarios_web` controlarán el acceso y los permisos dentro de la aplicación PHP.

`W10-CLIENTE` representa a un visitante externo. En VirtualBox se configurará con un adaptador de tipo **NAT independiente**, no como Red interna ni dentro de una NAT Network compartida con `SRV-HOTEL`. De este modo obtendrá dirección IP y salida a Internet del hipervisor, no del servidor del hotel. En una situación real, el usuario utilizaría el router, DHCP y DNS de su propia vivienda.

Windows 10 terminó su soporte general el 14 de octubre de 2025. Su uso en este proyecto queda limitado al laboratorio académico; para un entorno real se recomienda utilizar una versión de Windows que siga recibiendo soporte.

## 6.3. Red y direccionamiento

### 6.3.1. Segmentos y adaptadores

| Segmento | Red / configuración | Conexiones | Función |
|---|---|---|---|
| WAN/NAT del servidor | Dirección automática proporcionada por el hipervisor | Interfaz WAN de `SRV-HOTEL` | Salida del servidor hacia Internet y conexión saliente de `cloudflared` |
| `HOTEL-LAN` | `192.168.50.0/24` | Interfaz interna de `SRV-HOTEL` y `W10-TRABAJO` | Dominio, DNS, DHCP, administración web y SMB |
| NAT independiente del cliente | Configuración automática del hipervisor | `W10-CLIENTE` | Simular la conexión doméstica de un visitante externo; no forma parte de la red del hotel |

En VirtualBox, por ejemplo, se configurará `SRV-HOTEL` con un adaptador de tipo **NAT** para WAN y otro de tipo **Red interna** llamado `HOTEL-LAN`. `W10-TRABAJO` solo se conectará a `HOTEL-LAN`. `W10-CLIENTE` tendrá un adaptador de tipo **NAT** propio e independiente, no conectado a `HOTEL-LAN` ni a una red interna compartida con el servidor. No se creará ninguna otra red interna destinada a clientes.

### 6.3.2. Direcciones del servidor

| Interfaz de `SRV-HOTEL` | Dirección | Máscara | Puerta de enlace | DNS / registro |
|---|---|---|---|---|
| WAN/NAT | Automática por el hipervisor | Automática | La proporcionada por el NAT del hipervisor | No registrar esta dirección en el DNS de Active Directory |
| `HOTEL-LAN` | `192.168.50.10` fija | `255.255.255.0` | No configurar | DNS de Active Directory; registrar esta dirección |

La única puerta de enlace predeterminada del servidor estará en la interfaz WAN. La interfaz interna tendrá dirección estática y no tendrá puerta de enlace predeterminada; RRAS se encargará de proporcionar salida a Internet a los equipos de `HOTEL-LAN` mediante NAT.

Como `SRV-HOTEL` será un controlador de dominio con dos interfaces, se deberá evitar que la dirección WAN se registre como dirección del controlador de dominio en DNS. El servicio DNS escuchará en la IP de `HOTEL-LAN` (`192.168.50.10`) y esta será la única dirección interna publicada para la resolución del dominio. En las propiedades avanzadas de la interfaz WAN se desactivará la opción de registrar su dirección en DNS. Se configurarán reenviadores DNS para resolver nombres de Internet.

Microsoft advierte de que las interfaces no deseadas de un controlador de dominio con varias tarjetas pueden registrar direcciones inaccesibles y provocar problemas de localización del controlador de dominio. Por ello, se aplicará la configuración recomendada para evitar registros DNS de las interfaces que no deben anunciarse ([Microsoft Learn: evitar el registro DNS de NIC no deseadas en un controlador de dominio](https://learn.microsoft.com/es-es/troubleshoot/windows-server/networking/unwanted-nic-registered-dns-mulithomed-dc)).

### 6.3.3. Ámbito DHCP

El rol DHCP de Windows Server se instalará y autorizará en Active Directory. Se creará **un único ámbito IPv4**, correspondiente a la única red interna del hotel, `HOTEL-LAN`. La dirección estática del servidor quedará excluida del rango dinámico.

| Opción DHCP | Ámbito `HOTEL-LAN` |
|---|---|
| Rango dinámico propuesto | `192.168.50.100` – `192.168.50.199` |
| Exclusiones | `192.168.50.1` – `192.168.50.99` |
| Puerta de enlace (opción 003) | `192.168.50.10` |
| DNS (opción 006) | `192.168.50.10` |
| Sufijo DNS (opción 015) | `hotelperales.test` |
| Cliente previsto | `W10-TRABAJO` |

Los rangos son valores propuestos para el laboratorio y podrán ajustarse si se modifica el direccionamiento, manteniendo la dirección estática del servidor fuera del ámbito. No deberá existir otro servidor DHCP activo en `HOTEL-LAN`. El servicio DHCP de Windows Server se vinculará únicamente a la interfaz de esa red interna; no escuchará en la interfaz WAN. Esta última utilizará exclusivamente la configuración proporcionada por el NAT del hipervisor.

`W10-CLIENTE` no utilizará el ámbito DHCP de Windows Server. En la simulación de VirtualBox, su adaptador NAT independiente obtendrá dirección IP, puerta de enlace y DNS del servicio NAT/DHCP del propio hipervisor. En un escenario real, esa configuración la proporcionaría el router doméstico del visitante. El servidor del hotel no participa en el direccionamiento del cliente externo.

El DHCP integrado en un dominio de Active Directory debe autorizarse antes de entregar concesiones. La configuración del ámbito incluirá la puerta de enlace y el servidor DNS adecuados para la red interna ([Microsoft Learn: instalar y configurar DHCP en Windows Server](https://learn.microsoft.com/es-es/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server)).

### 6.3.4. Enrutamiento y NAT mediante RRAS

Se instalará el rol **Acceso remoto** con el servicio de rol **Enrutamiento** y se configurará **Routing and Remote Access (RRAS)** como router NAT. No se habilitará VPN, ya que el proyecto no necesita conexiones VPN.

La configuración lógica será:

- La interfaz WAN/NAT de `SRV-HOTEL` se marcará como interfaz pública y se habilitará NAT.
- La interfaz `HOTEL-LAN` se marcará como interfaz privada desde la que se permite el tráfico saliente.
- `W10-TRABAJO` utilizará `192.168.50.10` como puerta de enlace, recibida mediante DHCP.
- RRAS traducirá las conexiones salientes de `HOTEL-LAN` hacia Internet utilizando la interfaz WAN.
- No se configurará una segunda red interna para clientes externos. `W10-CLIENTE` no utilizará RRAS/NAT ni la puerta de enlace de `SRV-HOTEL`; su acceso a Internet será independiente, como el de una persona conectada desde su domicilio.

RRAS/NAT se utilizará únicamente para que el puesto de trabajo interno disponga de salida a Internet. No se habilitarán redirecciones de puertos entrantes hacia los servicios internos. La publicación externa de la página se realizará mediante la conexión saliente de Cloudflare Tunnel, no mediante una conexión directa a la LAN.

## 6.4. Active Directory y administración de usuarios

Se creará el dominio de laboratorio `hotelperales.test`. Este nombre se utilizará únicamente dentro de la red privada de pruebas; no es un dominio público ni sustituye al dominio web real del establecimiento.

La estructura de Active Directory se organizará mediante unidades organizativas (OU) para separar usuarios, equipos y grupos. Una estructura posible será:

```text
hotelperales.test
└── Hotel
    ├── Usuarios
    │   ├── Recepcion
    │   ├── Direccion
    │   └── Administracion
    ├── Equipos
    │   └── PuestosTrabajo
    └── Grupos
```

Se crearán cuentas y grupos de ejemplo, sin utilizar nombres ni contraseñas de trabajadores reales:

| Grupo de ejemplo | Uso previsto |
|---|---|
| `GG_Recepcion` | Acceso a la documentación y recursos necesarios para recepción |
| `GG_Direccion` | Acceso a la documentación administrativa autorizada |
| `GG_Administracion` | Acceso a documentos administrativos autorizados |
| `GG_TI` | Administración técnica de la infraestructura |

Solo `W10-TRABAJO` se unirá al dominio. El personal podrá iniciar sesión en ese mismo equipo con su cuenta de Windows correspondiente; no se crearán equipos distintos para recepción y dirección. Los permisos de las carpetas SMB se asignarán a grupos de Active Directory y se comprobarán desde el mismo puesto cambiando la sesión de Windows.

### Directivas de grupo (GPO)

Se configurarán directivas sencillas y demostrables para `W10-TRABAJO` y para las cuentas del personal:

- Política de contraseñas con longitud y complejidad adecuadas.
- Umbral de bloqueo temporal después de varios intentos fallidos.
- Bloqueo automático de la sesión tras un periodo de inactividad.
- Restricción de privilegios administrativos locales para usuarios estándar.
- Configuración del firewall y de las opciones básicas de seguridad del puesto.

Se comprobará la aplicación de las directivas desde `W10-TRABAJO`, por ejemplo, mediante `gpresult` y las herramientas de administración de directivas.

## 6.5. Servicios que se instalarán en Windows Server 2022

| Servicio o componente | Función en el proyecto | Motivo de selección |
|---|---|---|
| Active Directory Domain Services | Centralizar usuarios, grupos y el puesto interno | Permite demostrar administración de dominios y políticas |
| DNS Server | Resolver el dominio y el nombre interno de la web | Es necesario para el funcionamiento de Active Directory y el acceso por nombre |
| DHCP Server | Asignar IP, puerta de enlace y DNS a `W10-TRABAJO` mediante el único ámbito de `HOTEL-LAN` | Permite demostrar concesiones y opciones DHCP para la LAN interna |
| Remote Access / RRAS (Routing) | Enrutar el tráfico y aplicar NAT desde `HOTEL-LAN` hacia WAN | Proporciona salida a Internet al puesto interno a través del servidor |
| IIS | Servir los sitios web público e interno | Es un rol integrado en Windows Server y sencillo de administrar |
| PHP mediante FastCGI | Ejecutar la aplicación web en PHP | Permite construir formularios y operaciones con la base de datos |
| MariaDB | Guardar clientes, habitaciones, solicitudes, detalles y cuentas `usuarios_web` | Proporciona persistencia relacional y permite practicar SQL |
| phpMyAdmin | Administrar MariaDB mediante una interfaz gráfica | Facilita la consulta y administración de las tablas; su acceso se limitará al entorno interno |
| SMB / uso compartido de archivos | Compartir documentos internos de ejemplo | Permite aplicar permisos de recurso compartido y NTFS por grupos |
| Windows Server Backup y Programador de tareas | Respaldar archivos y automatizar volcados de base de datos | Permite demostrar copias programadas y restauración |
| Cloudflare `cloudflared` | Crear un túnel HTTPS temporal hacia el sitio público | Permite probar el acceso web desde el cliente sin abrir puertos entrantes en el router |

No se instalará un servicio FTP sin cifrar: para este proyecto no es necesario y añadiría una superficie de ataque que no aporta una funcionalidad esencial.

## 6.6. Aplicación web y base de datos

IIS alojará una aplicación web desarrollada en PHP. Se separarán el sitio público y el sitio administrativo para que el túnel temporal solo pueda publicar el contenido público.

### Zona pública

- Presentación del hotel y de la finalidad de la plataforma.
- Consulta de habitaciones ficticias y sus características.
- Consulta de disponibilidad de una o varias habitaciones para las mismas fechas.
- Formulario para enviar una solicitud con datos de contacto, fechas y selección de una o varias habitaciones.
- Mensaje de recepción de la solicitud y estado inicial pendiente.
- Acceso mediante la URL temporal HTTPS durante las demostraciones externas.

### Zona de administración

- Inicio de sesión propio mediante cuentas de `usuarios_web` almacenadas en MariaDB.
- Perfil `recepcion`: consulta y gestión de solicitudes; actualización del estado; consulta y modificación de datos de clientes y habitaciones, según las funciones implementadas.
- Perfil `direccion`: consulta de solicitudes e información; no podrá modificar, cancelar ni confirmar solicitudes ni alterar los datos operativos.
- Acceso únicamente desde `HOTEL-LAN`, con autenticación.

Los perfiles `recepcion` y `direccion` se probarán desde `W10-TRABAJO`, sin requerir puestos físicos o virtuales independientes. La autenticación web será independiente de Active Directory. La aplicación deberá comprobar los permisos en el servidor PHP para cada operación; ocultar botones en la interfaz no será suficiente para proteger una acción.

### Publicación separada en IIS

Como ejemplo de configuración, se utilizarán:

- Sitio público: vinculado a `192.168.50.10:80` para el acceso desde `HOTEL-LAN` y a `127.0.0.1:80` como origen local de `cloudflared`. El cliente externo no se conectará directamente a la dirección privada del servidor: utilizará exclusivamente la URL HTTPS pública del túnel.
- Sitio administrativo: vinculado a `192.168.50.10:8080`, limitado por firewall a `HOTEL-LAN`.

La zona administrativa estará limitada a `HOTEL-LAN` y no se publicará en el túnel. El sitio público se publicará mediante `cloudflared`, que accederá al origen local a través de `127.0.0.1:80`. Desde `W10-CLIENTE`, conectado a una red NAT independiente, se comprobará que la URL pública temporal funciona y que la zona administrativa no está publicada ni puede abrirse mediante el túnel.

### Base de datos

Se utilizará MariaDB con una base de datos denominada `hotel_perales`, formada por cinco tablas:

| Tabla | Contenido principal |
|---|---|
| `clientes` | Datos de contacto de las personas que envían solicitudes |
| `habitaciones` | Código, tipo, capacidad, estado y descripción de cada habitación |
| `reservas` | Datos generales de la solicitud: cliente, fechas, estado y usuario responsable de la gestión, si existe |
| `detalle_reservas` | Habitaciones incluidas en cada solicitud; cada fila representa una habitación |
| `usuarios_web` | Cuentas de recepción y dirección para acceder a la zona de administración; son independientes de Active Directory |

La separación entre `reservas` y `detalle_reservas` permite que una solicitud incluya una o varias habitaciones. Las fechas se guardan en la reserva general y, por tanto, son las mismas para todas las habitaciones de esa solicitud.

La aplicación se conectará con una cuenta específica de MariaDB que solo tendrá los permisos necesarios sobre `hotel_perales`. No utilizará la cuenta administrativa de MariaDB. Las contraseñas de la aplicación se almacenarán mediante funciones de hash seguras, y las consultas SQL se realizarán con consultas preparadas. phpMyAdmin se utilizará como herramienta gráfica de administración, con acceso limitado a `HOTEL-LAN`; no formará parte del sitio público ni será un destino del túnel.

Las solicitudes web se guardarán inicialmente como `pendiente`. A efectos del modelo de prueba, **solo las solicitudes confirmadas bloquearán la disponibilidad**. Las solicitudes pendientes podrán coexistir para una misma habitación y fechas, ya que todavía no constituyen una confirmación. Las solicitudes rechazadas o canceladas tampoco bloquearán disponibilidad. Antes de confirmar una solicitud, la aplicación comprobará todas las habitaciones incluidas: deberán estar en estado `activa` y no tener otra reserva confirmada con fechas solapadas. Si una de las habitaciones no está disponible, se impedirá confirmar la solicitud completa.

La comprobación de solapamiento utilizará la condición `fecha_entrada_existente < fecha_salida_solicitada` y `fecha_salida_existente > fecha_entrada_solicitada`. Así, una salida el mismo día que la entrada de la siguiente estancia no se considera solapamiento. La comprobación se repetirá en el momento de confirmar, no solo al consultar disponibilidad.

La creación de una solicitud y de sus filas en `detalle_reservas` se realizará dentro de una transacción. Si no se selecciona al menos una habitación o falla la inserción de alguno de los detalles, se revertirá la operación para evitar solicitudes incompletas. La restricción `UNIQUE (id_reserva, id_habitacion)` impedirá repetir una habitación dentro de una misma solicitud; la validación PHP se encargará de exigir al menos un detalle.

RF06 se limita a consultar solicitudes y actualizar su estado. Las fechas y las habitaciones de una solicitud ya enviada no se modificarán en esta versión; si hay un error, se registrará una nueva solicitud y se gestionará la anterior como cancelada o rechazada, según corresponda.

## 6.7. Recursos compartidos

Se creará una carpeta compartida, por ejemplo `\\SRV-HOTEL\Documentacion`, destinada a documentación ficticia del proyecto. Se configurarán permisos de recurso compartido y permisos NTFS para que cada grupo acceda únicamente a los directorios que necesite. Las comprobaciones se realizarán desde `W10-TRABAJO`, iniciando sesión con las distintas cuentas de Windows de prueba o utilizando las credenciales correspondientes.

El usuario externo representado por `W10-CLIENTE` no tendrá acceso de red a SMB ni a los recursos privados de `HOTEL-LAN`; la única funcionalidad expuesta será la web pública a través del túnel HTTPS. No se almacenarán documentos reales de huéspedes ni datos personales del hotel. La cuenta de administración técnica conservará los permisos necesarios para el mantenimiento.

## 6.8. Seguridad y copias de respaldo

Las medidas previstas son:

1. Mantener Windows Defender y el Firewall de Windows habilitados.
2. Aplicar las actualizaciones disponibles a Windows Server 2022 y al software instalado.
3. Utilizar contraseñas robustas y cuentas separadas para administración y trabajo diario.
4. Conceder permisos mínimos en Active Directory, carpetas compartidas y MariaDB.
5. Restringir los puertos de entrada a los servicios que realmente se utilicen en cada red.
6. Proteger la zona de administración web mediante autenticación y limitarla a `HOTEL-LAN`; limitar también phpMyAdmin al entorno interno y no incluirlo entre los destinos del túnel.
7. Validar los datos recibidos y usar consultas preparadas en la aplicación.
8. Utilizar HTTPS para el acceso externo mediante el túnel. El acceso interno podrá utilizar HTTPS con un certificado de laboratorio confiable o HTTP dentro de la red aislada durante las primeras pruebas.
9. Limitar mediante el Firewall de Windows los servicios accesibles desde WAN y `HOTEL-LAN`. No abrir puertos entrantes para publicar IIS: el acceso externo se realizará mediante el túnel HTTPS saliente de Cloudflare. La zona administrativa, SMB, DNS interno y MariaDB no se incluirán entre los destinos del túnel.
10. Programar volcados de MariaDB y copias de los archivos relevantes.
11. Realizar al menos una prueba documentada de restauración.
12. Revisar los registros de IIS y el Visor de eventos de Windows.
13. Utilizar datos ficticios y no publicar credenciales, contraseñas ni datos reales en GitHub Pages.
14. Comprobar que el cliente externo solo puede utilizar las funciones públicas de la web mediante HTTPS y que el túnel no expone AD DS, DNS interno, SMB, MariaDB ni la zona administrativa.
15. Asegurar que `cloudflared` apunta exclusivamente al sitio público de IIS.

Se recomienda almacenar las copias en un segundo disco virtual o destino distinto del volumen principal. Una instantánea de la máquina virtual no sustituye a una copia de seguridad independiente.

## 6.9. Acceso remoto temporal para demostraciones

La configuración permitirá el acceso a la web desde la red interna. Para la demostración desde `W10-CLIENTE`, que simula a un visitante situado en su domicilio, se utilizará un **Cloudflare Quick Tunnel** apuntando únicamente al sitio público de IIS (`http://127.0.0.1:80`). Cloudflare documenta que estos túneles generan una dirección temporal `*.trycloudflare.com`, no requieren comprar un dominio y funcionan mientras el proceso `cloudflared` permanezca iniciado ([documentación oficial de Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/)).

El proceso `cloudflared` se ejecutará en `SRV-HOTEL` y establecerá una conexión saliente a través de su interfaz WAN. `W10-CLIENTE` accederá a la URL pública mediante su propia conexión NAT independiente, como lo haría una persona desde su casa. La conexión del visitante no atraviesa RRAS/NAT del hotel y no requiere que el cliente forme parte de ninguna red privada del establecimiento.

Esta opción es solo para pruebas: la dirección cambia al crear un nuevo túnel y Cloudflare no ofrece garantía de disponibilidad para los Quick Tunnels. Cualquier persona que conozca la URL podría intentar acceder, por lo que se deben utilizar exclusivamente datos ficticios y limitar la web pública a funciones que puedan exponerse. La zona de administración se alojará en un sitio IIS separado y no será el destino del túnel. Nunca se publicarán mediante él Escritorio remoto, Active Directory, SMB, DNS interno ni MariaDB.

Un acceso público estable para el hotel sería un proyecto posterior. Requeriría autorización del establecimiento, un análisis de seguridad y una solución de publicación y alojamiento apropiada. La arquitectura de laboratorio concentra AD DS y la web en el mismo servidor, por lo que no debe reutilizarse como servidor público de producción.

## 6.10. Límites y decisiones de diseño

- El laboratorio estará formado por exactamente tres máquinas virtuales: `SRV-HOTEL`, `W10-TRABAJO` y `W10-CLIENTE`.
- `W10-TRABAJO` será el único puesto interno unido a `hotelperales.test`; recepción y dirección utilizarán cuentas distintas desde el mismo equipo.
- Las cuentas `usuarios_web` de recepción y dirección se almacenarán en MariaDB y tendrán permisos de aplicación diferentes; no son las mismas credenciales que las cuentas de Windows de Active Directory.
- `W10-CLIENTE` permanecerá fuera del dominio y de `HOTEL-LAN`; obtendrá su configuración IP del NAT independiente del hipervisor o de un router doméstico y accederá a la web mediante la URL HTTPS pública de Cloudflare. No utilizará el DHCP ni RRAS/NAT del hotel.
- La infraestructura del hotel tendrá una sola LAN interna, `HOTEL-LAN`. El cliente externo no estará conectado a esa LAN; la única comunicación prevista con el proyecto será la consulta de la web pública mediante HTTPS a través de Cloudflare.
- El servicio DHCP de Windows Server tendrá un único ámbito para `HOTEL-LAN`. La interfaz WAN y la máquina cliente utilizarán el DHCP de sus respectivos NAT del hipervisor.
- Solo la interfaz WAN tendrá una puerta de enlace predeterminada en `SRV-HOTEL`; `HOTEL-LAN` utilizará la dirección fija `192.168.50.10` sin gateway configurado en la interfaz del servidor.
- El DNS de Active Directory anunciará únicamente la dirección de `HOTEL-LAN`; la interfaz WAN no registrará su dirección en la zona del dominio.
- IIS utilizará el puerto `80` para el sitio público y `8080` para la zona administrativa, limitada a `HOTEL-LAN`.
- El acceso desde el cliente se demostrará mediante una URL HTTPS temporal de Cloudflare Quick Tunnel, mientras el túnel esté activo.
- El túnel publicará únicamente la web pública; no se publicarán AD DS, DNS interno, SMB, MariaDB ni la zona administrativa.
- No se conectará la aplicación con la web ni con las bases de datos reales del Hotel Perales.
- El proyecto no almacenará pagos ni datos reales de huéspedes.
- Si en el futuro se quisiera ofrecer reserva online real al público, sería necesario revisar requisitos legales, protección de datos, disponibilidad, seguridad, alojamiento y autorización del establecimiento.
