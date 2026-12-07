# 2. Análisis del contexto

## 2.1. Situación actual

El Hotel Perales está situado en la Avenida Pío XII, 3, 45600, Talavera de la Reina (Toledo). Su web oficial ofrece información general del establecimiento, un apartado de instalaciones y una sección de localización y contacto. En ella figuran el teléfono 925 803 900 y un correo electrónico de contacto ([web oficial](https://www.hotelperales.es/); [localización y contacto](https://www.hotelperales.es/localizacion-y-contacto-hotel-perales-talavera)).

La sección oficial de reservas explica que el cliente debe ponerse en contacto con el hotel por teléfono o correo electrónico y especifica que no se realizan reservas online. También indica que los precios deben consultarse por esos mismos canales ([reservas del Hotel Perales](https://www.hotelperales.es/reservas-hotel-perales-talavera)). Esta información permite identificar una limitación concreta de la presencia digital actual: la web sirve como escaparate informativo, pero no ofrece un proceso propio de consulta de disponibilidad y envío de reservas.

Según las observaciones iniciales facilitadas para el proyecto, parte del registro administrativo y económico se realiza mediante anotaciones y documentación manual, incluido un libro de cuentas. Este dato se incorpora como información de partida del trabajo y deberá validarse con el personal del hotel antes de formular conclusiones sobre todos sus procesos internos.

No se afirma que el establecimiento carezca de conexión a Internet, página web o de cualquier herramienta informática. El análisis se centra en la falta de una reserva online propia visible en su web y en los procedimientos manuales comunicados para la realización de este proyecto.

## 2.2. Necesidades detectadas

A partir de la información pública consultada y de las observaciones iniciales del proyecto, se identifican las siguientes necesidades:

- Disponer de una aplicación web que permita enviar solicitudes de reserva sin depender exclusivamente del teléfono o del correo electrónico.
- Centralizar la información de clientes, habitaciones y solicitudes en una base de datos.
- Permitir que recepción consulte, revise y actualice las solicitudes desde una zona de administración.
- Mantener un registro organizado del estado de cada solicitud: pendiente, confirmada, rechazada o cancelada.
- Centralizar las cuentas de los trabajadores y la administración del equipo de recepción mediante Active Directory.
- Organizar el acceso a documentos compartidos mediante grupos y permisos.
- Proteger los datos mediante medidas de seguridad y copias de respaldo.
- Disponer de una infraestructura sencilla de mantener y adecuada a los recursos de un proyecto de 2.º de ASIR.

## 2.3. Entorno tecnológico propuesto

La solución se desarrollará en un laboratorio compuesto por dos máquinas virtuales, sin necesidad de desplegar una tercera máquina:

| Máquina | Sistema operativo | Función |
|---|---|---|
| Servidor | Windows Server 2022 | Controlador de dominio, DNS, servidor web, base de datos, recurso compartido y copias de seguridad |
| Cliente | Windows 10 Pro | Equipo de recepción unido al dominio y utilizado para realizar las pruebas |

En el servidor se instalarán los siguientes servicios y componentes:

- **Active Directory Domain Services (AD DS):** administración centralizada de usuarios, grupos y equipos.
- **DNS:** resolución de nombres del dominio y de la web interna.
- **DHCP:** asignación automática de direcciones IP, únicamente si la red de laboratorio no dispone ya de otro servidor DHCP.
- **IIS:** publicación de la aplicación web.
- **PHP:** ejecución de la aplicación desarrollada en PHP mediante FastCGI de IIS.
- **MariaDB:** almacenamiento de clientes, habitaciones y solicitudes de reserva.
- **Servicios de archivos e impresión (SMB):** carpeta compartida para documentación administrativa de prueba, con permisos por grupos.
- **Windows Server Backup y tareas programadas:** copias de los archivos y volcados de la base de datos.

La virtualización se realizará mediante el hipervisor disponible en el equipo. Docker no forma parte de la arquitectura elegida: los servicios se instalarán directamente en Windows Server 2022 para mantener una configuración coherente con las dos máquinas disponibles.

## 2.4. Usuarios implicados

Los principales usuarios y participantes relacionados con el sistema serán:

- **Clientes:** consultarán la información de la web y enviarán solicitudes de reserva. En el laboratorio se utilizarán datos ficticios.
- **Personal de recepción:** utilizará el equipo cliente para acceder a la aplicación y gestionar las solicitudes.
- **Dirección o administración:** podrá consultar información y acceder a los documentos que le correspondan.
- **Administrador del sistema:** será responsable del dominio, los usuarios, los equipos, los servicios, las copias de seguridad y la seguridad de la infraestructura.

La autenticación de Windows mediante Active Directory se utilizará para los trabajadores y los equipos internos. La autenticación de la aplicación web será independiente en esta primera versión; no se integrará PHP con Active Directory para evitar añadir complejidad que no resulta necesaria para demostrar los objetivos principales.

## 2.5. Oportunidad y límites del análisis

La mejora principal no consiste en sustituir la web informativa actual, sino en diseñar una aplicación de prueba que añada una vía estructurada para enviar y gestionar solicitudes de reserva. La solicitud no se considerará una reserva confirmada automáticamente: el personal deberá revisarla y actualizar su estado.

La información pública del hotel no permite conocer todos sus procedimientos internos, el número de trabajadores, el inventario real de habitaciones ni el software que pudiera utilizar de forma privada. Por ello, esos datos no se inventarán. Para las pruebas se crearán habitaciones, usuarios y reservas ficticios.
