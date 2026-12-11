# 3. Definición del alcance

## 3.1. Alcance funcional

El proyecto comprenderá el diseño e implementación, en un entorno virtualizado de laboratorio, de una infraestructura Windows para el Hotel Perales y una plataforma web de prueba destinada a gestionar solicitudes de reserva.

Las principales funcionalidades serán:

- Consulta de información básica y habitaciones de ejemplo.
- Envío de solicitudes de reserva mediante un formulario web, pudiendo seleccionar una o varias habitaciones para las mismas fechas.
- Registro de clientes y sus datos de contacto ficticios.
- Gestión de habitaciones de prueba.
- Consulta de solicitudes recibidas.
- Actualización del estado de una solicitud: pendiente, confirmada, rechazada o cancelada.
- Acceso a una zona de administración protegida y disponible únicamente desde la red interna.
- Almacenamiento centralizado de la información en MariaDB.
- Administración centralizada de cuentas de Windows mediante Active Directory y de perfiles de aplicación mediante `usuarios_web`.
- Utilización de un único puesto Windows 10 por el personal, desde el que se probarán los permisos diferenciados de recepción y dirección.
- Acceso controlado a documentación compartida.
- Asignación automática de IP, puerta de enlace y DNS mediante DHCP al puesto de trabajo de la única red interna `HOTEL-LAN`.
- Enrutamiento y NAT en Windows Server para proporcionar salida a Internet al puesto interno. El cliente externo utilizará una conexión propia a Internet, independiente de la red del hotel.
- Acceso de prueba a la web pública desde un equipo que no pertenece al dominio.
- Configuración de servicios de red, medidas de seguridad y copias de respaldo.

La aplicación será una demostración académica. El envío de un formulario generará una solicitud pendiente; no confirmará automáticamente la disponibilidad ni realizará una reserva real en los sistemas del Hotel Perales. Una solicitud podrá incluir varias habitaciones, que compartirán las mismas fechas de entrada y salida.

## 3.2. Alcance técnico

La infraestructura estará formada por **tres máquinas virtuales**:

1. **Windows Server 2022 (`SRV-HOTEL`):** alojará Active Directory Domain Services, DNS, DHCP, RRAS/NAT, IIS, PHP, MariaDB, los recursos compartidos y los mecanismos de copia de seguridad. Dispondrá de una interfaz interna conectada a `HOTEL-LAN` y una interfaz WAN conectada a NAT del hipervisor. También ejecutará `cloudflared` durante la demostración externa.
2. **Windows 10 Pro (`W10-TRABAJO`):** único puesto interno del personal, unido al dominio. Desde él se probarán las cuentas de Windows y los perfiles de aplicación `recepcion` y `direccion` de `usuarios_web`, con permisos diferenciados.
3. **Windows 10 (`W10-CLIENTE`):** equipo de pruebas que simulará a una persona que visita la web desde su casa. Permanecerá fuera del dominio y de `HOTEL-LAN`; utilizará una conexión NAT independiente del hipervisor (o una red física externa) y accederá a la web pública mediante la URL HTTPS del túnel de Cloudflare. Su dirección IP y puerta de enlace no serán proporcionadas por `SRV-HOTEL`.

Se configurarán los siguientes servicios y componentes:

- **AD DS:** dominio, unidades organizativas, usuarios, grupos y el único equipo interno `W10-TRABAJO`.
- **DNS:** resolución interna del dominio y del nombre de la web; `W10-TRABAJO` usará el DNS del servidor y el cliente aislado utilizará DNS público.
- **DHCP:** asignación automática de parámetros de red al equipo `W10-TRABAJO` mediante un único ámbito para `HOTEL-LAN`. `W10-CLIENTE` recibirá su configuración de red desde el NAT del hipervisor o del router doméstico simulado, no desde el servicio DHCP del hotel.
- **IIS + PHP:** publicación y ejecución separada de la web pública y de la zona interna de administración.
- **MariaDB:** base de datos de la aplicación, con clientes, habitaciones, solicitudes, detalles y cuentas `usuarios_web`; accesible desde el servidor y no publicada en Internet.
- **SMB:** carpeta compartida con permisos por grupos para recepción y dirección/administración.
- **Directivas de grupo (GPO):** políticas de contraseñas, bloqueo de sesión y restricciones básicas de seguridad para los equipos del dominio.
- **Firewall de Windows y Microsoft Defender:** protección del servidor y de los equipos cliente.
- **RRAS/NAT:** enrutamiento y traducción de direcciones desde `HOTEL-LAN` hacia la interfaz WAN, para que el puesto interno pueda acceder a Internet. El cliente externo no utilizará RRAS/NAT del hotel; llegará únicamente al sitio público a través del túnel HTTPS de Cloudflare.
- **Copias de seguridad:** copia programada de la base de datos y de los archivos relevantes.
- **Cloudflare Quick Tunnel:** publicación temporal de la web pública mediante HTTPS durante la demostración desde `W10-CLIENTE`.

Los servicios se instalarán directamente en Windows Server 2022. No se utilizará Docker en esta versión del proyecto, ya que el diseño se basa en los roles y servicios de Windows Server.

La web pública se publicará temporalmente mediante un túnel HTTPS. La zona de administración se alojará en un sitio IIS distinto o en una vinculación de red/puerto accesible únicamente desde `HOTEL-LAN`. El túnel apuntará exclusivamente al sitio público. En ningún caso se expondrán el controlador de dominio, DNS interno, SMB, MariaDB ni la administración web a Internet.

## 3.3. Alcance temporal

El proyecto se desarrollará durante el periodo establecido para el Proyecto Intermodular de ASIR.

Las principales fases serán:

1. Análisis de la situación y definición de requisitos.
2. Diseño de las tres máquinas virtuales, de la única red interna `HOTEL-LAN` y de las conexiones WAN/NAT independientes del servidor y del cliente externo.
3. Instalación y configuración inicial de Windows Server 2022 y de sus dos interfaces de red: `HOTEL-LAN` y WAN/NAT.
4. Instalación de AD DS y DNS; creación del dominio y configuración de DNS.
5. Instalación y autorización de DHCP; creación de un único ámbito para `HOTEL-LAN`.
6. Instalación de RRAS y configuración de NAT para dar salida a Internet al puesto interno a través de la interfaz WAN.
7. Creación de usuarios, grupos, unidades organizativas y directivas.
8. Unión de `W10-TRABAJO` al dominio y prueba de las cuentas del personal.
9. Configuración de `W10-CLIENTE` con NAT independiente del hipervisor y comprobación de acceso a Internet y a la URL pública de Cloudflare, simulando a un visitante doméstico.
10. Instalación de IIS, PHP y MariaDB.
11. Creación de la base de datos y de la aplicación web pública y administrativa.
12. Configuración de recursos compartidos y permisos diferenciados.
13. Aplicación de medidas de seguridad y copias de respaldo.
14. Configuración del túnel HTTPS temporal y prueba desde `W10-CLIENTE`.
15. Pruebas de funcionamiento, permisos, conectividad, DHCP, NAT y restauración.
16. Documentación final y preparación de la defensa.

## 3.4. Recursos necesarios

Para desarrollar el proyecto serán necesarios los siguientes recursos:

- Un equipo informático capaz de ejecutar tres máquinas virtuales con recursos suficientes.
- Un hipervisor de virtualización.
- Una máquina virtual con Windows Server 2022.
- Una máquina virtual con Windows 10 Pro, Enterprise o Education para el puesto compartido `W10-TRABAJO`, que se unirá al dominio.
- Una máquina virtual con Windows 10 para `W10-CLIENTE`; permanecerá fuera del dominio y utilizará una conexión NAT independiente del hipervisor, sin conectarse a `HOTEL-LAN`.
- Active Directory Domain Services y DNS.
- IIS y PHP para la aplicación web.
- MariaDB como sistema gestor de bases de datos.
- `cloudflared` para la demostración externa mediante Quick Tunnel.
- Herramientas de administración de Windows Server y MariaDB.
- Un segundo disco virtual o destino separado para las copias de seguridad, si los recursos del equipo lo permiten.
- Git y GitHub para el control de versiones y documentación.
- GitHub Pages para publicar la documentación del proyecto.

## 3.5. Elementos fuera del alcance

El proyecto no contempla inicialmente:

- La integración con plataformas externas de reservas o con un programa de gestión hotelera real.
- La conexión de la aplicación con los sistemas internos reales del Hotel Perales.
- La publicación permanente de la infraestructura en Internet ni la exposición del controlador de dominio, DNS interno, SMB, MariaDB o la zona de administración. La publicación externa se limitará a una demostración temporal de la web pública mediante un túnel HTTPS.
- La implantación de la infraestructura en los servidores físicos del hotel.
- La gestión de pagos online reales ni el almacenamiento de datos de tarjetas bancarias.
- La gestión de facturación oficial, contabilidad real o fiscalidad.
- La migración de datos reales de clientes, trabajadores o proveedores.
- La creación de una aplicación móvil.
- La integración de los inicios de sesión de la web con Active Directory.
- La selección de fechas diferentes para cada habitación dentro de una misma solicitud; las habitaciones agrupadas en una solicitud compartirán las mismas fechas.

El acceso público estable para el hotel sería una ampliación futura. Requeriría autorización del establecimiento, un análisis de seguridad y una solución de publicación y alojamiento apropiada. El túnel temporal se utilizará únicamente para demostrar el funcionamiento de la web pública, no como solución de producción.
