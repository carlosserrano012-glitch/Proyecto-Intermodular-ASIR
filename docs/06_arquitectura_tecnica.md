# 6. Arquitectura técnica propuesta

## 6.1. Diseño general

La arquitectura se plantea para un laboratorio académico formado por cuatro máquinas virtuales: un servidor Windows Server 2022 y tres equipos Windows 10 con funciones distintas.

- `SRV-HOTEL` centralizará los servicios de dominio, DNS, web, base de datos, archivos y copias de seguridad.
- `W10-RECEPCION` será el equipo interno del personal de recepción y estará unido al dominio.
- `W10-DIRECCION` será el equipo interno de dirección o administración y también estará unido al dominio.
- `W10-CLIENTE` representará a una persona que visita la web desde una red externa. No pertenecerá al dominio ni tendrá acceso a los recursos internos.

La web pública y la zona de administración se separarán en IIS. La web pública será el único servicio que podrá compartirse temporalmente mediante un túnel HTTPS. La zona de administración, Active Directory, DNS interno, SMB, Escritorio remoto y MariaDB permanecerán limitados a la red interna.

```text
                      INTERNET
                         |
          +--------------+----------------+
          |                               |
  +-------------------+         +------------------------+
  | W10-CLIENTE       |         | Túnel HTTPS temporal   |
  | Red NAT externa   |-------->| Quick Tunnel           |
  | No pertenece      |         | URL *.trycloudflare.com|
  | al dominio        |         +-----------+------------+
  +-------------------+                     |
                                            v
                                  +-----------------------+
                                  | SRV-HOTEL             |
                                  | Windows Server 2022   |
                                  |                       |
                                  | IIS público :80       |
                                  | PHP + MariaDB         |
                                  +-----------+-----------+
                                              |
              RED INTERNA HOTEL-LAN            |
              192.168.50.0/24                  |
        +---------------------+---------------+-------------------+
        |                     |                                   |
  +-------------+     +---------------+                  +----------------+
  | W10-RECEPCION|    | W10-DIRECCION |                  | SRV-HOTEL      |
  | Dominio      |    | Dominio       |                  | AD DS + DNS    |
  | hotelperales |    | hotelperales  |                  | SMB + IIS      |
  | .test        |    | .test         |                  | MariaDB + GPO  |
  +-------------+     +---------------+                  +----------------+
```

La parte externa del esquema representa el acceso público a la web mediante el túnel. El equipo `W10-CLIENTE` no se conectará a la red `HOTEL-LAN`; solo accederá a la URL pública temporal que proporcione el túnel.

## 6.2. Máquinas virtuales

| Equipo | Sistema operativo | Función | Red | Dominio |
|---|---|---|---|---|
| `SRV-HOTEL` | Windows Server 2022 | Controlador de dominio y servidor de servicios | `HOTEL-LAN` y una conexión NAT de salida a Internet | Controlador de `hotelperales.test` |
| `W10-RECEPCION` | Windows 10 Pro | Puesto interno de recepción | `HOTEL-LAN` | Unido a `hotelperales.test` |
| `W10-DIRECCION` | Windows 10 Pro | Puesto interno de dirección/administración | `HOTEL-LAN` | Unido a `hotelperales.test` |
| `W10-CLIENTE` | Windows 10 | Simulación de cliente externo | NAT o red distinta de `HOTEL-LAN` | No unido al dominio |

Los equipos de recepción y dirección deben utilizar Windows 10 Pro, Enterprise o Education para unirse al dominio. El equipo de cliente puede utilizar Windows 10 Home o una edición superior, ya que no se unirá a Active Directory.

**Aviso sobre Windows 10:** su soporte general terminó el 14 de octubre de 2025. Los tres equipos se utilizarán únicamente en un laboratorio educativo y con datos ficticios. No se recomienda utilizar esta versión sin soporte en puestos reales conectados a redes de producción ([información oficial de Microsoft](https://support.microsoft.com/es-es/windows/deployment/updates-lifecycle/windows-10-support-has-ended-on-october-14-2025)).

## 6.3. Red y direccionamiento

Se propone una red privada interna llamada `HOTEL-LAN` para el servidor y los dos equipos del personal. El equipo cliente utilizará una red NAT separada. Las direcciones son un ejemplo y deberán adaptarse a las redes que ya existan en el hipervisor.

| Elemento | Dirección o configuración propuesta |
|---|---|
| Red interna `HOTEL-LAN` | `192.168.50.0/24` |
| Máscara | `255.255.255.0` |
| Interfaz interna de `SRV-HOTEL` | `192.168.50.10` (fija) |
| `W10-RECEPCION` | `192.168.50.101` (fija o DHCP interno) |
| `W10-DIRECCION` | `192.168.50.102` (fija o DHCP interno) |
| DNS de recepción y dirección | `192.168.50.10` |
| Dominio interno | `hotelperales.test` |
| Web pública en DNS interno | `reservas.hotelperales.test` → `192.168.50.10` |
| Administración en DNS interno | `admin.hotelperales.test` → `192.168.50.10` |
| `W10-CLIENTE` | Dirección automática proporcionada por su red NAT; sin DNS del dominio |

### Adaptadores de red recomendados en VirtualBox

- `SRV-HOTEL`: primer adaptador conectado a la red interna `HOTEL-LAN`, con IP fija `192.168.50.10`; segundo adaptador en modo NAT para que el servidor pueda descargar actualizaciones y establecer la conexión saliente del túnel.
- `W10-RECEPCION`: conectado únicamente a `HOTEL-LAN`.
- `W10-DIRECCION`: conectado únicamente a `HOTEL-LAN`.
- `W10-CLIENTE`: conectado a NAT, separado de `HOTEL-LAN`, con su configuración automática de red.

El servidor tendrá dos interfaces, por lo que habrá que evitar que la interfaz NAT registre su dirección en el DNS de Active Directory. En las propiedades TCP/IP de esa interfaz se desactivará **Registrar las direcciones de esta conexión en DNS**. En el servidor DNS se comprobará que la zona interna publica únicamente la IP de la interfaz `HOTEL-LAN` y que el servicio DNS escucha en la interfaz interna. La interfaz interna será la utilizada por los clientes del dominio para localizar el controlador de dominio. Para resolver nombres de Internet desde el propio servidor, se configurarán reenviadores DNS en el servicio DNS, en lugar de publicar la dirección de la interfaz NAT en la zona del dominio.

La interfaz interna del servidor tendrá IP fija. Los equipos de recepción y dirección podrán configurarse con IP fija para simplificar el laboratorio. DHCP se podrá instalar como práctica adicional, pero deberá enlazarse únicamente a la interfaz `HOTEL-LAN` y no se activará si ya existe otro servidor DHCP en esa red. El equipo externo recibirá la dirección de su red NAT, no del DHCP interno.

Los equipos internos no necesitan una puerta de enlace en una red `Internal Network` aislada para realizar las pruebas de dominio, DNS, web y SMB. Si se desea que también tengan acceso a Internet, deberá añadirse una solución de salida específica y documentarla; no se debe convertir el controlador de dominio en un router de forma improvisada.

## 6.4. Active Directory y administración de usuarios

Se creará el dominio de laboratorio `hotelperales.test`. Este nombre se utilizará únicamente dentro de la red privada de pruebas; no es un dominio público ni sustituye al dominio web real del establecimiento.

La estructura de Active Directory se organizará mediante unidades organizativas (OU) para separar usuarios y equipos:

```text
hotelperales.test
└── Hotel
    ├── Usuarios
    │   ├── Recepcion
    │   └── Direccion
    ├── Equipos
    │   ├── Recepcion
    │   └── Direccion
    └── Grupos
```

Se crearán cuentas y grupos de ejemplo, sin utilizar nombres ni contraseñas de trabajadores reales:

| Grupo de ejemplo | Uso previsto |
|---|---|
| `GG_Recepcion` | Acceso a los documentos y recursos necesarios para gestionar solicitudes y tareas de recepción |
| `GG_Direccion` | Acceso a documentación de dirección y consulta administrativa autorizada |
| `GG_TI` | Administración técnica de la infraestructura |

`W10-RECEPCION` se moverá a la OU de equipos de recepción y `W10-DIRECCION` a la OU de equipos de dirección. Se crearán usuarios ficticios de cada departamento y se añadirán a los grupos correspondientes. `W10-CLIENTE` no se registrará en Active Directory, no tendrá cuenta de dominio y no consultará el DNS interno.

Los permisos se asignarán a grupos y no directamente a cada usuario siempre que sea posible. Las cuentas de uso cotidiano no se incluirán en el grupo de administradores del dominio.

### Directivas de grupo (GPO)

Se configurarán directivas sencillas y demostrables:

- Política de contraseñas de dominio con longitud y complejidad adecuadas.
- Umbral de bloqueo temporal después de varios intentos fallidos.
- Bloqueo automático de la sesión tras un periodo de inactividad.
- Restricción de privilegios administrativos locales para usuarios estándar.
- Configuración del firewall y de las opciones básicas de seguridad de los equipos internos.
- Una GPO común para la seguridad básica y, si procede, GPO diferenciadas para las OU de recepción y dirección.

Se comprobará la aplicación de las directivas desde `W10-RECEPCION` y `W10-DIRECCION`, por ejemplo, mediante `gpresult` y las herramientas de administración de directivas.

## 6.5. Servicios que se instalarán en Windows Server 2022

| Servicio o componente | Función en el proyecto | Motivo de selección |
|---|---|---|
| Active Directory Domain Services | Centralizar usuarios, grupos y los dos equipos internos | Permite demostrar administración de dominios y políticas |
| DNS Server | Resolver el dominio y los nombres internos de la web | Es necesario para el funcionamiento de Active Directory y el acceso interno por nombre |
| DHCP Server (opcional) | Asignar IP a los equipos de `HOTEL-LAN` | Permite demostrar ámbitos y concesiones, si no hay otro DHCP |
| IIS | Servir la web pública y la zona de administración en sitios separados | Es un rol integrado en Windows Server y sencillo de administrar |
| PHP mediante FastCGI | Ejecutar la aplicación web en PHP | Permite construir formularios y operaciones con la base de datos |
| MariaDB | Guardar clientes, habitaciones y solicitudes | Proporciona persistencia relacional y permite practicar SQL |
| SMB / uso compartido de archivos | Compartir documentos internos de ejemplo | Permite aplicar permisos de recurso compartido y NTFS por grupos |
| Windows Server Backup y Programador de tareas | Respaldar archivos y automatizar volcados de base de datos | Permite demostrar copias programadas y restauración |
| Cloudflare `cloudflared` (opcional) | Crear un túnel HTTPS temporal hacia el sitio web público | Permite probar el acceso desde una red externa sin abrir puertos entrantes |

No se instalará un servicio FTP sin cifrar: para este proyecto no es necesario y añadiría una superficie de ataque que no aporta una funcionalidad esencial.

## 6.6. Aplicación web y base de datos

IIS alojará una aplicación web desarrollada en PHP. Se crearán dos sitios o puntos de publicación separados para no exponer la administración al acceso externo.

**Sitio público (puerto 80 en el servidor local)**

- Presentación del hotel y de la finalidad de la plataforma.
- Consulta de habitaciones ficticias y sus características.
- Formulario para enviar una solicitud con fechas y datos de contacto de prueba.
- Mensaje de recepción de la solicitud y estado inicial pendiente.
- Será el único destino del túnel HTTPS temporal.

**Sitio de administración (puerto 8080, solo red interna)**

- Inicio de sesión propio de la aplicación.
- Consulta de solicitudes recibidas.
- Alta, modificación y desactivación de habitaciones de ejemplo.
- Actualización del estado de las solicitudes.
- Consulta y modificación de registros de clientes ficticios.
- Acceso desde `W10-RECEPCION` y `W10-DIRECCION`, con permisos diferentes según el rol.

La zona de administración tendrá autenticación propia en la aplicación. En esta primera versión no se integrará con Active Directory: AD se utilizará para el inicio de sesión de Windows y el acceso a recursos internos. Por tanto, las cuentas de Windows del dominio y las cuentas de acceso web serán dos mecanismos separados.

En IIS se configurará el sitio público en el puerto 80 y el sitio administrativo en el puerto 8080, ligado a la dirección interna del servidor. El Firewall de Windows permitirá el puerto 8080 únicamente desde `HOTEL-LAN`. El túnel se configurará para apuntar exclusivamente a `http://127.0.0.1:80`; no se creará ninguna ruta pública hacia el puerto 8080.

### Base de datos

Se utilizará MariaDB con una base de datos denominada `hotel_perales`. Como mínimo, se plantean las siguientes tablas:

| Tabla | Contenido principal |
|---|---|
| `clientes` | Identificador, nombre, correo y teléfono ficticios |
| `habitaciones` | Identificador, número o código, tipo, capacidad y estado |
| `reservas` | Cliente, habitación solicitada, fechas, fecha de solicitud y estado |
| `usuarios_web` | Cuentas necesarias para acceder a la zona de administración |

La aplicación se conectará con una cuenta específica de MariaDB que solo tendrá los permisos necesarios sobre `hotel_perales`. No utilizará la cuenta administrativa de MariaDB. Las contraseñas de la aplicación se almacenarán mediante funciones de hash seguras, y las consultas SQL se realizarán con consultas preparadas.

MariaDB solo aceptará conexiones locales desde la aplicación del servidor. No se abrirá el puerto de base de datos a la red externa ni se publicará mediante el túnel.

Las solicitudes web no se considerarán reservas confirmadas automáticamente. La confirmación dependerá de la revisión del personal de recepción en el entorno de demostración.

## 6.7. Recursos compartidos

Se creará una carpeta compartida, por ejemplo `\\SRV-HOTEL\Documentacion`, destinada a documentación ficticia del proyecto. Dentro se podrán crear carpetas separadas para recepción y dirección. Se configurarán permisos de recurso compartido y permisos NTFS para que cada grupo acceda únicamente a los directorios que necesite.

- `GG_Recepcion`: acceso a la carpeta y documentación necesaria para recepción.
- `GG_Direccion`: acceso a documentación administrativa autorizada.
- `GG_TI`: permisos de administración técnica para mantenimiento.

El equipo `W10-CLIENTE` no podrá acceder a SMB ni a ninguna carpeta compartida. No se almacenarán documentos reales de huéspedes ni datos personales del hotel.

## 6.8. Seguridad y copias de respaldo

Las medidas previstas son:

1. Mantener Windows Defender y el Firewall de Windows habilitados.
2. Aplicar las actualizaciones disponibles a Windows Server 2022 y al software instalado.
3. Utilizar contraseñas robustas y cuentas separadas para administración y trabajo diario.
4. Conceder permisos mínimos en Active Directory, carpetas compartidas y MariaDB.
5. Restringir los puertos de entrada a los servicios que realmente se utilicen en la red interna.
6. Permitir SMB, AD DS y DNS interno solo en `HOTEL-LAN`; el equipo externo no tendrá acceso a ellos.
7. Mantener la zona de administración web en el puerto 8080 y limitarla por Firewall a la red interna.
8. Publicar mediante el túnel únicamente el sitio público de IIS en el puerto 80.
9. Proteger la zona de administración web mediante autenticación y roles diferenciados para recepción y dirección.
10. Validar los datos recibidos y usar consultas preparadas en la aplicación.
11. Programar volcados de MariaDB y copias de los archivos relevantes.
12. Realizar al menos una prueba documentada de restauración.
13. Revisar los registros de IIS y el Visor de eventos de Windows.
14. Utilizar datos ficticios y no publicar credenciales, contraseñas ni datos reales en GitHub Pages.
15. No considerar una instantánea de la máquina virtual como sustituto de una copia de seguridad independiente.

Se recomienda almacenar las copias en un segundo disco virtual o destino distinto del volumen principal.

## 6.9. Acceso desde una red externa mediante Cloudflare Quick Tunnel

La configuración base funcionará en la red interna. Para comprobar el acceso desde otra red se podrá utilizar **Cloudflare Quick Tunnel** apuntando únicamente al sitio público de IIS, por ejemplo:

```powershell
cloudflared tunnel --url http://localhost:80
```

El comando muestra una dirección temporal `*.trycloudflare.com`, por lo que no es necesario comprar un dominio web ni crear un registro DNS público para esta demostración. La máquina `W10-CLIENTE`, conectada a una red NAT distinta de `HOTEL-LAN`, abrirá esa dirección desde su navegador mientras el túnel esté activo. Cloudflare indica que Quick Tunnels no requieren cuenta ni dominio, generan una dirección temporal y están destinados a pruebas y desarrollo; la dirección deja de funcionar al detener el proceso ([documentación oficial de Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/)).

El servidor necesita conectividad saliente a Internet para establecer el túnel. No hace falta configurar redirección de puertos en el router. La URL puede cambiar al volver a crear el túnel y cualquier persona que la conozca podrá intentar acceder a la web pública mientras esté activa. Por este motivo:

- Solo se utilizarán datos ficticios.
- El túnel apuntará al sitio público del puerto 80, nunca al sitio administrativo del puerto 8080.
- No se publicarán el controlador de dominio, DNS interno, SMB, Escritorio remoto ni MariaDB.
- Se detendrá el proceso del túnel al finalizar la demostración.
- No se utilizará Quick Tunnel como alojamiento de producción ni para ofrecer reservas reales.

La documentación de Cloudflare describe expresamente Quick Tunnels como una opción de prueba y desarrollo, no como una solución de producción. Para un acceso público estable del hotel haría falta un proyecto independiente, autorización del establecimiento, evaluación de seguridad y una infraestructura de alojamiento adecuada.

## 6.10. Límites y decisiones de diseño

- Las cuatro máquinas virtuales permiten diferenciar los equipos internos de trabajo y el acceso externo de los clientes.
- Active Directory administrará únicamente las cuentas y los equipos del personal. Los clientes no tendrán cuentas del dominio.
- El dominio `hotelperales.test` y los nombres `reservas.hotelperales.test` y `admin.hotelperales.test` solo funcionarán en la red interna mediante el DNS del servidor.
- El equipo `W10-CLIENTE` accederá a la web pública mediante la URL temporal del túnel, no mediante el DNS interno.
- La zona de administración estará disponible solo en la red interna; no se publicará a través del túnel.
- No se expondrán a Internet los puertos de Active Directory, DNS interno, SMB, Escritorio remoto ni MariaDB.
- No se conectará la aplicación con la web ni con las bases de datos reales del Hotel Perales.
- El proyecto no almacenará pagos ni datos reales de huéspedes.
- La arquitectura concentra varios servicios en un servidor porque es un laboratorio académico. No debe trasladarse directamente a producción.
