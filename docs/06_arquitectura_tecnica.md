# 6. Arquitectura técnica propuesta

## 6.1. Diseño general

La arquitectura se plantea para un laboratorio académico formado por cuatro máquinas virtuales: un servidor Windows Server 2022 y tres equipos Windows 10. El servidor concentrará los servicios de infraestructura y aplicación. Los equipos de recepción y dirección estarán unidos al dominio; el tercer Windows 10 simulará el acceso de un cliente externo y permanecerá fuera del dominio.

La solución separará la red interna del hotel (`HOTEL-LAN`) de la red NAT utilizada por el cliente externo. El servidor deberá disponer, además, de conectividad saliente a Internet para actualizaciones y para establecer el túnel HTTPS temporal durante las demostraciones externas. La configuración concreta de adaptadores dependerá del hipervisor.

![Arquitectura de red del Hotel Perales](https://raw.githubusercontent.com/carlosserrano012-glitch/Proyecto-Intermodular-ASIR/main/assets/img/Diagrama_de_red_del_hotel_con_Cloudflare.png)

```text
                         INTERNET
                            |
             +--------------+-------------------+
             |                                  |
      +--------------+                 +----------------------+
      | W10-CLIENTE  |                 | Cloudflare            |
      | Windows 10   | -- HTTPS -----> | URL *.trycloudflare   |
      | NAT externa  |                 | Quick Tunnel          |
      | No dominio   |                 +----------+-----------+
      +--------------+                            ^
                                                  | conexión saliente cifrada
                                                  | cloudflared en SRV-HOTEL
                                      +-----------+----------------+
                                      | SRV-HOTEL                   |
                                      | Windows Server 2022        |
                                      | AD DS + DNS + IIS + PHP    |
                                      | MariaDB + SMB + GPO        |
                                      +-------------+--------------+
                                                    |
                         RED INTERNA HOTEL-LAN      |
                         192.168.50.0/24            |
                  +-----------------+---------------+----------------+
                  |                 |                                |
           +------+-------+  +------+--------+                +------+------+
           | W10-RECEPCION|  | W10-DIRECCION|                | SRV-HOTEL   |
           | Windows 10   |  | Windows 10   |                | 192.168.50.10|
           | Dominio      |  | Dominio      |                | Servicios   |
           +--------------+  +--------------+                +-------------+
```

El recorrido externo correcto es el siguiente: `W10-CLIENTE` abre la URL pública de Cloudflare; el proceso `cloudflared`, ejecutado en `SRV-HOTEL`, mantiene una conexión saliente con Cloudflare y entrega las solicitudes al sitio público de IIS. El equipo externo no se conecta directamente a la red interna ni al dominio.

La web pública se consultará desde el equipo externo mediante la URL temporal del túnel. La zona de administración se consultará desde los equipos internos mediante una dirección/puerto de IIS limitado a `HOTEL-LAN`. El túnel no deberá apuntar a la zona de administración.

## 6.2. Máquinas virtuales

| Elemento | Servidor | Recepción | Dirección/administración | Cliente externo |
|---|---|---|---|---|
| Nombre del equipo | `SRV-HOTEL` | `W10-RECEPCION` | `W10-DIRECCION` | `W10-CLIENTE` |
| Sistema operativo | Windows Server 2022 | Windows 10 Pro | Windows 10 Pro | Windows 10 |
| Función | Controlador de dominio y servidor de servicios | Puesto de recepción | Puesto de dirección/administración | Simulación de huésped que visita la web pública |
| Red | HOTEL-LAN y conectividad saliente a Internet | HOTEL-LAN | HOTEL-LAN | NAT independiente |
| Dirección IP | `192.168.50.10` en HOTEL-LAN | `192.168.50.101` o DHCP | `192.168.50.102` o DHCP | Automática por NAT |
| DNS | DNS interno de AD en la interfaz HOTEL-LAN | `192.168.50.10` | `192.168.50.10` | DNS proporcionado por NAT/Internet |
| Dominio | `hotelperales.test` | Unido a `hotelperales.test` | Unido a `hotelperales.test` | No pertenece al dominio |

**Ediciones de Windows 10:** `W10-RECEPCION` y `W10-DIRECCION` deben utilizar Windows 10 Pro, Enterprise o Education. Windows 10 Home no permite la unión tradicional a un dominio local de Active Directory. `W10-CLIENTE` no necesita una edición compatible con el dominio porque permanecerá fuera de Active Directory.

Windows 10 terminó su soporte general el 14 de octubre de 2025. Su uso en este proyecto queda limitado al laboratorio académico; para un entorno real se recomienda Windows 11 Pro o una versión que siga recibiendo soporte.

## 6.3. Red y direccionamiento

Se proponen dos segmentos de red diferenciados. Los nombres concretos de las redes virtuales podrán variar según se utilice VirtualBox, VMware o Hyper-V.

### Red interna HOTEL-LAN

| Elemento | Valor propuesto |
|---|---|
| Nombre de red virtual | `HOTEL-LAN` |
| Red | `192.168.50.0/24` |
| Máscara | `255.255.255.0` |
| Servidor, interfaz interna | `192.168.50.10` |
| W10-RECEPCION | `192.168.50.101` o DHCP |
| W10-DIRECCION | `192.168.50.102` o DHCP |
| DNS de los equipos internos | `192.168.50.10` |
| Dominio interno | `hotelperales.test` |
| Nombre interno de la web | `reservas.hotelperales.test` |

`SRV-HOTEL`, `W10-RECEPCION` y `W10-DIRECCION` estarán conectados a esta red. El servidor debe conservar una dirección IP fija antes de instalar y promocionar Active Directory.

### Red externa/NAT

`W10-CLIENTE` se conectará a una red NAT independiente, con asignación automática de IP y DNS. Esta red le proporcionará salida a Internet, pero no conectividad directa con `HOTEL-LAN`.

`SRV-HOTEL` necesitará salida a Internet para establecer el túnel. En el laboratorio puede proporcionarse mediante una segunda interfaz NAT o mediante otra configuración equivalente del hipervisor. Si se utiliza una segunda interfaz en el controlador de dominio, se deberá evitar que su dirección NAT se registre en el DNS de Active Directory. La interfaz `HOTEL-LAN` seguirá siendo la dirección DNS que utilizarán los equipos internos. Se evitarán rutas o reglas que permitan al cliente externo acceder directamente a `HOTEL-LAN`.

La configuración de doble interfaz en un controlador de dominio requiere cuidado: la interfaz interna tendrá la IP fija y el DNS de Active Directory; la conectada a NAT se utilizará para salida a Internet. No se configurará una puerta de enlace predeterminada en la interfaz interna si la ruta de salida corresponde a la interfaz NAT.

### DHCP

Se podrá instalar el rol DHCP en Windows Server para asignar direcciones a `W10-RECEPCION` y `W10-DIRECCION` dentro de `HOTEL-LAN`. Solo deberá activarse si esa red virtual no dispone de otro DHCP. La red NAT externa utilizará el DHCP proporcionado por el hipervisor. No se configurará el ámbito DHCP de Windows Server para la red NAT.

## 6.4. Active Directory y administración de usuarios

Se creará el dominio de laboratorio `hotelperales.test`. Este nombre se utilizará únicamente dentro de la red privada de pruebas; no es un dominio público ni sustituye al dominio web real del establecimiento.

La estructura de Active Directory se organizará mediante unidades organizativas (OU) para separar usuarios y equipos. La estructura puede ser:

```text
hotelperales.test
└── Hotel
    ├── Usuarios
    │   ├── Direccion
    │   ├── Recepcion
    │   └── Administracion
    ├── Equipos
    │   ├── Recepcion
    │   └── Direccion
    └── Grupos
```

Se crearán cuentas y grupos de ejemplo, sin utilizar nombres ni contraseñas de trabajadores reales:

| Grupo de ejemplo | Uso previsto |
|---|---|
| `GG_Direccion` | Acceso a documentación de dirección y consulta administrativa |
| `GG_Recepcion` | Acceso a la documentación y recursos necesarios para recepción |
| `GG_Administracion` | Acceso a documentos administrativos autorizados |
| `GG_TI` | Administración técnica de la infraestructura |

Los equipos `W10-RECEPCION` y `W10-DIRECCION` se unirán al dominio. `W10-CLIENTE` no se añadirá a Active Directory ni tendrá cuentas de dominio. Los permisos se asignarán a grupos y no directamente a cada usuario siempre que sea posible. Las cuentas de uso cotidiano no se incluirán en el grupo de administradores del dominio.

### Directivas de grupo (GPO)

Se configurarán directivas sencillas y demostrables para los equipos internos:

- Política de contraseñas con longitud y complejidad adecuadas.
- Umbral de bloqueo temporal después de varios intentos fallidos.
- Bloqueo automático de la sesión tras un periodo de inactividad.
- Restricción de privilegios administrativos locales para usuarios estándar.
- Configuración del firewall y de las opciones básicas de seguridad de los equipos internos.

Se comprobará la aplicación de las directivas desde `W10-RECEPCION` y `W10-DIRECCION`, por ejemplo, mediante `gpresult` y las herramientas de administración de directivas.

## 6.5. Servicios que se instalarán en Windows Server 2022

| Servicio o componente | Función en el proyecto | Motivo de selección |
|---|---|---|
| Active Directory Domain Services | Centralizar usuarios, grupos y equipos internos | Permite demostrar administración de dominios y políticas |
| DNS Server | Resolver el dominio y el nombre interno de la web | Es necesario para el funcionamiento de Active Directory y el acceso por nombre |
| DHCP Server (opcional) | Asignar IP a los dos equipos internos | Permite demostrar configuración de ámbitos y concesiones, si no hay otro DHCP en HOTEL-LAN |
| IIS | Servir los sitios web público e interno | Es un rol integrado en Windows Server y sencillo de administrar |
| PHP mediante FastCGI | Ejecutar la aplicación web en PHP | Permite construir formularios y operaciones con la base de datos |
| MariaDB | Guardar clientes, habitaciones y solicitudes | Proporciona persistencia relacional y permite practicar SQL |
| SMB / uso compartido de archivos | Compartir documentos internos de ejemplo | Permite aplicar permisos de recurso compartido y NTFS por grupos |
| Windows Server Backup y Programador de tareas | Respaldar archivos y automatizar volcados de base de datos | Permite demostrar copias programadas y restauración |
| Cloudflare `cloudflared` (opcional) | Crear un túnel HTTPS temporal hacia el sitio público | Permite probar el acceso desde una red externa sin abrir puertos entrantes en el router |

No se instalará un servicio FTP sin cifrar: para este proyecto no es necesario y añadiría una superficie de ataque que no aporta una funcionalidad esencial.

## 6.6. Aplicación web y base de datos

IIS alojará una aplicación web desarrollada en PHP. Se separarán el sitio público y el sitio administrativo para que el túnel temporal solo pueda publicar el contenido público.

### Zona pública

- Presentación del hotel y de la finalidad de la plataforma.
- Consulta de habitaciones ficticias y sus características.
- Formulario para enviar una solicitud con fechas y datos de contacto de prueba.
- Mensaje de recepción de la solicitud y estado inicial pendiente.
- Acceso mediante la URL temporal HTTPS durante las demostraciones externas.

### Zona de administración

- Inicio de sesión propio de la aplicación.
- Consulta de solicitudes recibidas.
- Alta, modificación y desactivación de habitaciones de ejemplo.
- Actualización del estado de las solicitudes.
- Consulta y modificación de registros de clientes ficticios.
- Acceso únicamente desde `HOTEL-LAN`, con autenticación.

La zona de administración tendrá autenticación propia en la aplicación. En esta primera versión no se integrará con Active Directory; AD se utilizará para el inicio de sesión de Windows y el acceso a los recursos internos. La separación de sitios/bindings de IIS y las reglas del firewall impedirán que la zona administrativa quede publicada por el túnel.

### Publicación separada en IIS

Como ejemplo de configuración, se pueden utilizar:

- Sitio público: vinculado a `localhost:8081` (o a una dirección local equivalente), que será el único destino de `cloudflared`.
- Sitio administrativo: vinculado a `192.168.50.10:8080`, limitado por firewall a la subred `192.168.50.0/24`.

Los puertos son valores de ejemplo y podrán adaptarse a la configuración final de IIS. Se comprobará desde `W10-CLIENTE` que la zona pública se abre, pero que la dirección interna/administrativa no es accesible.

### Base de datos

Se utilizará MariaDB con una base de datos denominada `hotel_perales`. Como mínimo, se plantean las siguientes tablas:

| Tabla | Contenido principal |
|---|---|
| `clientes` | Identificador, nombre, correo y teléfono ficticios |
| `habitaciones` | Identificador, número o código, tipo, capacidad y estado |
| `reservas` | Cliente, habitación solicitada, fechas, fecha de solicitud y estado |
| `usuarios_web` | Cuentas necesarias para acceder a la zona de administración |

La aplicación se conectará con una cuenta específica de MariaDB que solo tendrá los permisos necesarios sobre `hotel_perales`. No utilizará la cuenta administrativa de MariaDB. Las contraseñas de la aplicación se almacenarán mediante funciones de hash seguras, y las consultas SQL se realizarán con consultas preparadas.

Las solicitudes web no se considerarán reservas confirmadas automáticamente. La confirmación dependerá de la revisión del personal de recepción en el entorno de demostración.

## 6.7. Recursos compartidos

Se creará una carpeta compartida, por ejemplo `\\SRV-HOTEL\Documentacion`, destinada a documentación ficticia del proyecto. Se configurarán permisos de recurso compartido y permisos NTFS para que cada grupo acceda únicamente a los directorios que necesite. Se realizarán pruebas desde `W10-RECEPCION` y `W10-DIRECCION` para demostrar las diferencias de permisos.

`W10-CLIENTE` no tendrá acceso a SMB ni a los recursos de `HOTEL-LAN`. No se almacenarán en esta carpeta documentos reales de huéspedes ni datos personales del hotel. La cuenta de administración técnica conservará los permisos necesarios para el mantenimiento.

## 6.8. Seguridad y copias de respaldo

Las medidas previstas son:

1. Mantener Windows Defender y el Firewall de Windows habilitados.
2. Aplicar las actualizaciones disponibles a Windows Server 2022 y al software instalado.
3. Utilizar contraseñas robustas y cuentas separadas para administración y trabajo diario.
4. Conceder permisos mínimos en Active Directory, carpetas compartidas y MariaDB.
5. Restringir los puertos de entrada a los servicios que realmente se utilicen en cada red.
6. Proteger la zona de administración web mediante autenticación y limitarla a `HOTEL-LAN`.
7. Validar los datos recibidos y usar consultas preparadas en la aplicación.
8. Utilizar HTTPS para el acceso externo mediante el túnel. El acceso interno podrá utilizar HTTPS con un certificado de laboratorio confiable o HTTP dentro de la red aislada durante las primeras pruebas.
9. Programar volcados de MariaDB y copias de los archivos relevantes.
10. Realizar al menos una prueba documentada de restauración.
11. Revisar los registros de IIS y el Visor de eventos de Windows.
12. Utilizar datos ficticios y no publicar credenciales, contraseñas, direcciones IP sensibles o datos reales en GitHub Pages.
13. Comprobar que `W10-CLIENTE` no puede resolver el dominio interno ni alcanzar los servicios de AD DS, SMB o administración.
14. Asegurar que `cloudflared` apunta exclusivamente al sitio público de IIS.

Se recomienda almacenar las copias en un segundo disco virtual o destino distinto del volumen principal. Una instantánea de la máquina virtual no sustituye a una copia de seguridad independiente.

## 6.9. Acceso remoto temporal opcional para demostraciones

La configuración base permitirá el acceso a la web desde la red interna. Para demostrar que un cliente externo puede abrirla desde otra conexión, se podrá utilizar un **Cloudflare Quick Tunnel** apuntando únicamente al sitio público de IIS (por ejemplo, `http://localhost:8081`). Cloudflare documenta que estos túneles generan una dirección temporal `*.trycloudflare.com`, no requieren comprar un dominio ni tener una cuenta y funcionan mientras el proceso `cloudflared` permanezca iniciado ([documentación oficial de Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/)).

El proceso `cloudflared` se ejecutará en `SRV-HOTEL` y establecerá una conexión saliente con Cloudflare. `W10-CLIENTE` accederá a la URL pública mediante su navegador desde la red NAT externa. El cliente no se conecta directamente al servidor ni al dominio interno.

Esta opción es solo para pruebas: la dirección cambia al crear un nuevo túnel y Cloudflare no ofrece garantía de disponibilidad para los Quick Tunnels. Cualquier persona que conozca la URL podría intentar acceder, por lo que se deben utilizar exclusivamente datos ficticios y limitar la web pública a funciones que puedan exponerse. La zona de administración se alojará en un sitio IIS separado y no será el destino del túnel. Nunca se publicarán mediante él el Escritorio remoto, Active Directory, SMB, DNS interno ni MariaDB.

Un acceso público estable para el hotel sería un proyecto posterior. Requeriría autorización del establecimiento, un análisis de seguridad y una solución de publicación y alojamiento apropiada. La arquitectura de laboratorio concentra AD DS y la web en el mismo servidor, por lo que no debe reutilizarse como servidor público de producción.

## 6.10. Límites y decisiones de diseño

- El laboratorio estará formado por cuatro máquinas virtuales: un servidor y tres equipos Windows 10.
- `W10-RECEPCION` y `W10-DIRECCION` pertenecerán a `hotelperales.test`; `W10-CLIENTE` permanecerá fuera del dominio.
- `SRV-HOTEL`, `W10-RECEPCION` y `W10-DIRECCION` estarán en `HOTEL-LAN`. `W10-CLIENTE` utilizará una red NAT independiente.
- El dominio `hotelperales.test` y el nombre `reservas.hotelperales.test` solo funcionarán en la red interna mediante el DNS del servidor.
- El acceso desde otra red se demostrará mediante una URL HTTPS temporal de Cloudflare Quick Tunnel, mientras el túnel esté activo.
- El túnel publicará únicamente la web pública; no se publicarán AD DS, DNS interno, SMB, MariaDB ni la zona administrativa.
- No se conectará la aplicación con la web ni con las bases de datos reales del Hotel Perales.
- El proyecto no almacenará pagos ni datos reales de huéspedes.
- Si en el futuro se quisiera ofrecer reserva online real al público, sería necesario revisar requisitos legales, protección de datos, disponibilidad, seguridad, alojamiento y autorización del establecimiento.
