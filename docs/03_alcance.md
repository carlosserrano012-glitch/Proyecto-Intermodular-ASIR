# 3. Definición del alcance

## 3.1. Alcance funcional

El proyecto comprenderá el diseño e implementación, en un entorno virtualizado de laboratorio, de una infraestructura Windows para el Hotel Perales y una plataforma web de prueba destinada a gestionar solicitudes de reserva.

Las principales funcionalidades serán:

- Consulta de información básica y habitaciones de ejemplo.
- Envío de solicitudes de reserva mediante un formulario web.
- Registro de clientes y sus datos de contacto ficticios.
- Gestión de habitaciones de prueba.
- Consulta de solicitudes recibidas.
- Actualización del estado de una solicitud: pendiente, confirmada, rechazada o cancelada.
- Acceso a una zona de administración protegida.
- Almacenamiento centralizado de la información en MariaDB.
- Administración centralizada de usuarios y equipos internos mediante Active Directory.
- Acceso controlado a documentación compartida.
- Configuración de servicios de red, medidas de seguridad y copias de respaldo.

La aplicación será una demostración académica. El envío de un formulario generará una solicitud pendiente; no confirmará automáticamente la disponibilidad ni realizará una reserva real en los sistemas del Hotel Perales.

## 3.2. Alcance técnico

La infraestructura estará formada por dos máquinas virtuales:

1. **Windows Server 2022:** alojará Active Directory Domain Services, DNS, IIS, PHP, MariaDB, los recursos compartidos y los mecanismos de copia de seguridad.
2. **Windows 10 Pro:** actuará como equipo cliente de recepción, unido al dominio y utilizado para probar el acceso a la web y los recursos internos.

Se configurarán los siguientes servicios y componentes:

- **AD DS:** dominio, unidades organizativas, usuarios, grupos y equipo cliente.
- **DNS:** resolución interna del dominio y del nombre de la web.
- **DHCP:** opcional, solo si no existe otro servidor DHCP en la red de laboratorio.
- **IIS + PHP:** publicación y ejecución de la aplicación web.
- **MariaDB:** base de datos de la aplicación.
- **SMB:** carpeta compartida con permisos por grupos.
- **Directivas de grupo (GPO):** políticas de contraseñas, bloqueo de sesión y restricciones básicas de seguridad.
- **Firewall de Windows y Microsoft Defender:** protección del servidor y del cliente.
- **Copias de seguridad:** copia programada de la base de datos y de los archivos relevantes.

Los servicios se instalarán directamente en Windows Server 2022. No se utilizará Docker en esta versión del proyecto, ya que el diseño definitivo se basa en los roles y servicios de Windows Server.

La web se publicará inicialmente en la red interna del laboratorio mediante un nombre DNS de prueba. Como demostración opcional, podrá exponerse temporalmente solo la web mediante un túnel HTTPS. En ningún caso se expondrán el controlador de dominio, SMB ni MariaDB a Internet.

## 3.3. Alcance temporal

El proyecto se desarrollará durante el periodo establecido para el Proyecto Intermodular de ASIR.

Las principales fases serán:

1. Análisis de la situación y definición de requisitos.
2. Diseño de la red y de las dos máquinas virtuales.
3. Instalación y configuración inicial de Windows Server 2022.
4. Instalación de AD DS y DNS; configuración de DHCP si procede.
5. Creación de usuarios, grupos, unidades organizativas y directivas.
6. Unión del cliente Windows 10 al dominio.
7. Instalación de IIS, PHP y MariaDB.
8. Creación de la base de datos y de la aplicación web.
9. Configuración de recursos compartidos y permisos.
10. Aplicación de medidas de seguridad y copias de respaldo.
11. Pruebas de funcionamiento, permisos, conectividad y restauración.
12. Documentación final y preparación de la defensa.

## 3.4. Recursos necesarios

Para desarrollar el proyecto serán necesarios los siguientes recursos:

- Un equipo informático capaz de ejecutar las dos máquinas virtuales.
- Un hipervisor de virtualización.
- Una máquina virtual con Windows Server 2022.
- Una máquina virtual con Windows 10 Pro.
- Active Directory Domain Services y DNS.
- IIS y PHP para la aplicación web.
- MariaDB como sistema gestor de bases de datos.
- Herramientas de administración de Windows Server y MariaDB.
- Un segundo disco virtual o destino separado para las copias de seguridad, si los recursos del equipo lo permiten.
- Git y GitHub para el control de versiones y documentación.
- GitHub Pages para publicar la documentación del proyecto.

## 3.5. Elementos fuera del alcance

El proyecto no contempla inicialmente:

- La integración con plataformas externas de reservas o con un programa de gestión hotelera real.
- La conexión de la aplicación con los sistemas internos reales del Hotel Perales.
- La publicación permanente de la infraestructura en Internet y la exposición del controlador de dominio, SMB o la base de datos. Podrá realizarse únicamente una demostración temporal del acceso a la web mediante un túnel seguro, sin datos reales.
- La implantación de la infraestructura en los servidores físicos del hotel.
- La gestión de pagos online reales ni el almacenamiento de datos de tarjetas bancarias.
- La gestión de facturación oficial, contabilidad real o fiscalidad.
- La migración de datos reales de clientes, trabajadores o proveedores.
- La creación de una aplicación móvil.
- La integración de los inicios de sesión de la web con Active Directory.

El acceso público desde Internet podrá estudiarse como ampliación futura, pero requeriría una arquitectura y medidas de seguridad adicionales, autorización del establecimiento y una solución de publicación adecuada. La red de laboratorio y el nombre DNS interno no proporcionan por sí solos acceso desde Internet.
