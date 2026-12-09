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
- Administración centralizada de usuarios y equipos internos mediante Active Directory.
- Acceso controlado a documentación compartida.
- Acceso de prueba a la web pública desde un equipo que no pertenece al dominio y se encuentra en otra red.
- Configuración de servicios de red, medidas de seguridad y copias de respaldo.

La aplicación será una demostración académica. El envío de un formulario generará una solicitud pendiente; no confirmará automáticamente la disponibilidad ni realizará una reserva real en los sistemas del Hotel Perales. Una solicitud podrá incluir varias habitaciones, que compartirán las mismas fechas de entrada y salida.

## 3.2. Alcance técnico

La infraestructura estará formada por cuatro máquinas virtuales:

1. **Windows Server 2022 (`SRV-HOTEL`):** alojará Active Directory Domain Services, DNS, DHCP si procede, IIS, PHP, MariaDB, los recursos compartidos y los mecanismos de copia de seguridad. También ejecutará `cloudflared` cuando se realice la demostración externa.
2. **Windows 10 Pro (`W10-RECEPCION`):** equipo del personal de recepción, unido al dominio y utilizado para gestionar solicitudes y probar los recursos internos.
3. **Windows 10 Pro (`W10-DIRECCION`):** equipo de dirección/administración, unido al dominio y utilizado para consultar información y probar permisos diferenciados.
4. **Windows 10 (`W10-CLIENTE`):** equipo externo, conectado a una red NAT independiente, no unido al dominio y utilizado para acceder a la web pública desde Internet.

Se configurarán los siguientes servicios y componentes:

- **AD DS:** dominio, unidades organizativas, usuarios, grupos y los dos equipos internos.
- **DNS:** resolución interna del dominio y del nombre de la web.
- **DHCP:** opcional, solo para la red interna `HOTEL-LAN` y si no existe otro servidor DHCP en esa red. El equipo externo obtendrá su configuración de red de su propia red NAT.
- **IIS + PHP:** publicación y ejecución separada de la web pública y de la zona interna de administración.
- **MariaDB:** base de datos de la aplicación, accesible desde el servidor y no publicada en Internet.
- **SMB:** carpeta compartida con permisos por grupos para recepción y dirección/administración.
- **Directivas de grupo (GPO):** políticas de contraseñas, bloqueo de sesión y restricciones básicas de seguridad para los equipos del dominio.
- **Firewall de Windows y Microsoft Defender:** protección del servidor y de los equipos cliente.
- **Copias de seguridad:** copia programada de la base de datos y de los archivos relevantes.
- **Cloudflare Quick Tunnel:** publicación temporal de la web pública mediante HTTPS durante la demostración desde `W10-CLIENTE` u otra red externa.

Los servicios se instalarán directamente en Windows Server 2022. No se utilizará Docker en esta versión del proyecto, ya que el diseño se basa en los roles y servicios de Windows Server.

La web pública se publicará temporalmente mediante un túnel HTTPS. La zona de administración se alojará en un sitio IIS distinto o en una vinculación de red/puerto accesible únicamente desde `HOTEL-LAN`. El túnel apuntará exclusivamente al sitio público. En ningún caso se expondrán el controlador de dominio, DNS interno, SMB, MariaDB ni la administración web a Internet.

## 3.3. Alcance temporal

El proyecto se desarrollará durante el periodo establecido para el Proyecto Intermodular de ASIR.

Las principales fases serán:

1. Análisis de la situación y definición de requisitos.
2. Diseño de las cuatro máquinas virtuales y de las redes interna y externa.
3. Instalación y configuración inicial de Windows Server 2022.
4. Instalación de AD DS y DNS; configuración de DHCP si procede.
5. Creación de usuarios, grupos, unidades organizativas y directivas.
6. Unión de los equipos `W10-RECEPCION` y `W10-DIRECCION` al dominio.
7. Configuración de `W10-CLIENTE` en una red NAT independiente y comprobación de que no pertenece al dominio.
8. Instalación de IIS, PHP y MariaDB.
9. Creación de la base de datos y de la aplicación web pública y administrativa.
10. Configuración de recursos compartidos y permisos diferenciados.
11. Aplicación de medidas de seguridad y copias de respaldo.
12. Configuración del túnel HTTPS temporal y prueba desde la red externa.
13. Pruebas de funcionamiento, permisos, conectividad y restauración.
14. Documentación final y preparación de la defensa.

## 3.4. Recursos necesarios

Para desarrollar el proyecto serán necesarios los siguientes recursos:

- Un equipo informático capaz de ejecutar cuatro máquinas virtuales con recursos suficientes.
- Un hipervisor de virtualización.
- Una máquina virtual con Windows Server 2022.
- Dos máquinas virtuales con Windows 10 Pro, Enterprise o Education para recepción y dirección/administración.
- Una máquina virtual con Windows 10 para simular el cliente externo; no necesita unirse al dominio.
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
