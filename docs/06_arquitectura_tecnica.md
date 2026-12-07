# 6. Arquitectura técnica propuesta

## 6.1. Diseño general

La arquitectura se plantea para un laboratorio académico pequeño, formado por dos máquinas virtuales conectadas a una misma red. Windows Server 2022 concentrará los servicios de infraestructura y aplicación, mientras que Windows 10 Pro representará el puesto de recepción.

La concentración de varios servicios en un único servidor simplifica el montaje y permite demostrar contenidos de ASIR. No se considera una arquitectura de producción para un hotel real: en un despliegue profesional se valorarían la separación de servicios, la redundancia y una plataforma de publicación segura.

```text
                  RED INTERNA DE LABORATORIO

  +--------------------------------+      +--------------------------------+
  | Windows 10 Pro                 |      | Windows Server 2022            |
  | W10-RECEPCION                  |<---->| SRV-HOTEL                      |
  |                                |      |                                |
  | - Inicio de sesión de dominio  |      | - Active Directory (AD DS)     |
  | - Navegador web                |      | - DNS                           |
  | - Acceso a carpeta compartida  |      | - DHCP (opcional)               |
  | - Pruebas de GPO y permisos    |      | - IIS + PHP                     |
  +--------------------------------+      | - MariaDB                       |
                                          | - Carpeta SMB                   |
                                          | - Copias y registros            |
                                          +--------------------------------+
```

La web de prueba se consultará desde el navegador del cliente Windows 10 mediante el DNS interno. El nombre `reservas.hotelperales.test` solo será resoluble dentro del laboratorio. Para una demostración desde otra red se contempla, de forma opcional, un túnel temporal que publique únicamente el servicio web, sin abrir puertos de entrada en el router.

## 6.2. Máquinas virtuales

| Elemento | Servidor | Cliente |
|---|---|---|
| Nombre del equipo | `SRV-HOTEL` | `W10-RECEPCION` |
| Sistema operativo | Windows Server 2022 | Windows 10 Pro |
| Función | Controlador de dominio y servidor de servicios | Puesto de recepción |
| Dirección IP | Fija | DHCP o fija, según la red |
| DNS | A sí mismo (servicio DNS local) | IP del servidor |
| Dominio | `hotelperales.test` | Unido a `hotelperales.test` |

**Importante sobre Windows 10:** para unirse a un dominio local se necesita una edición compatible, como Pro, Enterprise o Education. Windows 10 Home no permite la unión tradicional a un dominio de Active Directory. Además, el soporte general de Windows 10 terminó el 14 de octubre de 2025; su uso en este proyecto queda limitado al laboratorio académico. Para un entorno real se recomienda Windows 11 Pro o una versión que siga recibiendo soporte.

## 6.3. Red y direccionamiento

Se propone el siguiente direccionamiento de ejemplo. Deberá adaptarse a la subred que ya esté configurada en las máquinas virtuales, evitando solapamientos con redes existentes.

| Elemento | Valor propuesto |
|---|---|
| Red | `192.168.50.0/24` |
| Máscara | `255.255.255.0` |
| Servidor | `192.168.50.10` |
| Cliente | `192.168.50.100` o dirección asignada por DHCP |
| DNS de los equipos del dominio | `192.168.50.10` |
| Puerta de enlace | La que corresponda a la red virtual; puede no existir en una red aislada |
| Dominio interno | `hotelperales.test` |
| Nombre de la web de pruebas | `reservas.hotelperales.test` |

El servidor debe tener una dirección IP fija antes de instalar y promocionar Active Directory. El cliente utilizará como DNS principal la dirección del servidor, ya que Active Directory depende de la resolución DNS para localizar el controlador de dominio.

### DHCP

Se podrá instalar el rol DHCP en Windows Server para asignar direcciones automáticamente al cliente. Solo deberá activarse si la red virtual no dispone de otro DHCP. Si VirtualBox, VMware, Hyper-V o el router ya están asignando direcciones en esa misma red, se deberá desactivar uno de los servicios o configurar el cliente con una dirección fija para evitar conflictos.

## 6.4. Active Directory y administración de usuarios

Se creará el dominio de laboratorio `hotelperales.test`. Este nombre se utilizará únicamente dentro de la red privada de pruebas; no es un dominio público ni sustituye al dominio web real del establecimiento.

La estructura de Active Directory se organizará mediante unidades organizativas (OU) para separar usuarios y equipos. La estructura puede ser:

```text
hotelperales.test
├── Hotel
│   ├── Usuarios
│   │   ├── Direccion
│   │   ├── Recepcion
│   │   └── Administracion
│   ├── Equipos
│   │   └── Recepcion
│   └── Grupos
```

Se crearán cuentas y grupos de ejemplo, sin utilizar nombres ni contraseñas de trabajadores reales:

| Grupo de ejemplo | Uso previsto |
|---|---|
| `GG_Direccion` | Acceso a documentación de dirección y consulta administrativa |
| `GG_Recepcion` | Acceso a la documentación y recursos necesarios para recepción |
| `GG_Administracion` | Acceso a documentos administrativos autorizados |
| `GG_TI` | Administración técnica de la infraestructura |

Los permisos se asignarán a grupos y no directamente a cada usuario siempre que sea posible. Las cuentas de uso cotidiano no se incluirán en el grupo de administradores del dominio.

### Directivas de grupo (GPO)

Se configurarán directivas sencillas y demostrables:

- Política de contraseñas con longitud y complejidad adecuadas.
- Umbral de bloqueo temporal después de varios intentos fallidos.
- Bloqueo automático de la sesión tras un periodo de inactividad.
- Restricción de privilegios administrativos locales para usuarios estándar.
- Configuración del firewall y de las opciones básicas de seguridad del equipo cliente.

Se comprobará la aplicación de las directivas desde el cliente, por ejemplo, mediante `gpresult` y las herramientas de administración de directivas.

## 6.5. Servicios que se instalarán en Windows Server 2022

| Servicio o componente | Función en el proyecto | Motivo de selección |
|---|---|---|
| Active Directory Domain Services | Centralizar usuarios, grupos y equipos | Permite demostrar administración de dominios y políticas |
| DNS Server | Resolver el dominio y el nombre de la web | Es necesario para el funcionamiento de Active Directory y el acceso por nombre |
| DHCP Server (opcional) | Asignar IP al cliente | Permite demostrar configuración de ámbitos y concesiones, si no hay otro DHCP |
| IIS | Servir la página web | Es un rol integrado en Windows Server y sencillo de administrar |
| PHP mediante FastCGI | Ejecutar la aplicación web en PHP | Permite construir formularios y operaciones con la base de datos |
| MariaDB | Guardar clientes, habitaciones y solicitudes | Proporciona persistencia relacional y permite practicar SQL |
| SMB / uso compartido de archivos | Compartir documentos internos de ejemplo | Permite aplicar permisos de recurso compartido y NTFS por grupos |
| Windows Server Backup y Programador de tareas | Respaldar archivos y automatizar volcados de base de datos | Permite demostrar copias programadas y restauración |

No se instalará un servicio FTP sin cifrar: para este proyecto no es necesario y añadiría una superficie de ataque que no aporta una funcionalidad esencial.

## 6.6. Aplicación web y base de datos

IIS alojará una aplicación web desarrollada en PHP. La aplicación tendrá dos zonas:

**Zona pública de prueba**

- Presentación del hotel y de la finalidad de la plataforma.
- Consulta de habitaciones ficticias y sus características.
- Formulario para enviar una solicitud con fechas y datos de contacto de prueba.
- Mensaje de recepción de la solicitud y estado inicial pendiente.

**Zona de administración**

- Inicio de sesión propio de la aplicación.
- Consulta de solicitudes recibidas.
- Alta, modificación y desactivación de habitaciones de ejemplo.
- Actualización del estado de las solicitudes.
- Consulta y modificación de registros de clientes ficticios.

La zona de administración tendrá autenticación propia en la aplicación. En esta primera versión no se integrará con Active Directory; AD se utilizará para el inicio de sesión de Windows y el acceso a los recursos internos.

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

Se creará una carpeta compartida, por ejemplo `\\SRV-HOTEL\Documentacion`, destinada a documentación ficticia del proyecto. Se configurarán permisos de recurso compartido y permisos NTFS para que cada grupo acceda únicamente a los directorios que necesite.

No se almacenarán en esta carpeta documentos reales de huéspedes ni datos personales del hotel. La cuenta de administración técnica conservará los permisos necesarios para el mantenimiento.

## 6.8. Seguridad y copias de respaldo

Las medidas previstas son:

1. Mantener Windows Defender y el Firewall de Windows habilitados.
2. Aplicar las actualizaciones disponibles a Windows Server 2022 y al software instalado.
3. Utilizar contraseñas robustas y cuentas separadas para administración y trabajo diario.
4. Conceder permisos mínimos en Active Directory, carpetas compartidas y MariaDB.
5. Restringir los puertos de entrada a los servicios que realmente se utilicen en la red interna.
6. Proteger la zona de administración web mediante autenticación.
7. Validar los datos recibidos y usar consultas preparadas en la aplicación.
8. Utilizar HTTPS en el laboratorio si se configura un certificado de prueba; el certificado deberá instalarse como confiable en el cliente para evitar advertencias en las pruebas.
9. Programar volcados de MariaDB y copias de los archivos relevantes.
10. Realizar al menos una prueba documentada de restauración.
11. Revisar los registros de IIS y el Visor de eventos de Windows.
12. Utilizar datos ficticios y no publicar credenciales, contraseñas, direcciones IP sensibles o datos reales en GitHub Pages.

Se recomienda almacenar las copias en un segundo disco virtual o destino distinto del volumen principal. Una instantánea de la máquina virtual no sustituye a una copia de seguridad independiente.

## 6.9. Acceso remoto temporal opcional para demostraciones

La configuración base funcionará en la red interna. Si se necesita que el profesor o un visitante pueda abrir la web desde otra conexión durante una demostración, se podrá utilizar un **Cloudflare Quick Tunnel** apuntando únicamente a la dirección local de IIS (por ejemplo, `http://localhost`). Cloudflare documenta que estos túneles generan una dirección temporal `*.trycloudflare.com`, no requieren comprar un dominio ni tener una cuenta y funcionan mientras el proceso `cloudflared` permanezca iniciado ([documentación oficial de Quick Tunnels](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/)).

Esta opción es solo para pruebas: la dirección cambia al crear un nuevo túnel y Cloudflare no ofrece garantía de disponibilidad para los Quick Tunnels. Cualquier persona que conozca la URL podría intentar acceder, por lo que se deben utilizar exclusivamente datos ficticios. Si la versión de `cloudflared` lo permite, se puede limitar el acceso a direcciones de correo autorizadas. El túnel debe apuntar únicamente a IIS; nunca se publicarán mediante él el Escritorio remoto, Active Directory, SMB, DNS ni MariaDB.

Un acceso público estable para el hotel sería un proyecto posterior. Requeriría autorización del establecimiento, un análisis de seguridad y una solución de publicación y alojamiento apropiada. La arquitectura de laboratorio concentra AD DS y la web en el mismo servidor, por lo que no debe reutilizarse como servidor público de producción.

## 6.10. Límites y decisiones de diseño

- Las dos máquinas virtuales son suficientes para demostrar los servicios principales, pero concentran muchas funciones en el servidor.
- El dominio `hotelperales.test` y el nombre `reservas.hotelperales.test` solo funcionarán en la red de laboratorio mediante su DNS interno.
- La web no será accesible desde Internet en esta fase. No se abrirán al exterior los puertos de Active Directory, SMB ni MariaDB.
- No se conectará la aplicación con la web ni con las bases de datos reales del Hotel Perales.
- El proyecto no almacenará pagos ni datos reales de huéspedes.
- Si en el futuro se quisiera ofrecer reserva online real al público, sería necesario revisar requisitos legales, protección de datos, disponibilidad, seguridad, alojamiento y autorización del establecimiento.
