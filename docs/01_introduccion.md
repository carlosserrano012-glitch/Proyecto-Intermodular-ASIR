# 1. Introducción

## 1.1. Título del reto

Diseño e implementación de una infraestructura informática virtualizada y una plataforma web para apoyar la gestión de reservas del Hotel Perales de Talavera de la Reina.

## 1.2. Contexto

El Hotel Perales es un establecimiento hotelero situado en la Avenida Pío XII, 3, 45600, Talavera de la Reina (Toledo). En su página web oficial publica información general del alojamiento, sus instalaciones, los datos de contacto y la información necesaria para solicitar una reserva. El establecimiento indica que las reservas deben realizarse por teléfono y que no se reservan habitaciones online. También facilita el teléfono 925 803 900 y el correo electrónico de contacto para consultas y reservas ([web oficial](https://www.hotelperales.es/); [página de reservas](https://www.hotelperales.es/reservas-hotel-perales-talavera); [localización y contacto](https://www.hotelperales.es/localizacion-y-contacto-hotel-perales-talavera)).

La presencia de una web informativa permite consultar datos básicos del hotel, pero no ofrece al visitante un proceso propio para consultar disponibilidad y enviar una solicitud de reserva online. Por tanto, existe una oportunidad de mejora en el canal digital de atención al cliente.

Según las observaciones iniciales facilitadas para este proyecto, parte de la gestión administrativa y económica se apoya en anotaciones y registros manuales, entre ellos un libro de cuentas. Esta información se utilizará como punto de partida académico y deberá contrastarse directamente con el establecimiento antes de considerarla una descripción exhaustiva de sus procedimientos internos.

El proyecto plantea una solución de laboratorio que permita estudiar cómo una infraestructura centralizada y una aplicación web podrían facilitar la gestión de solicitudes de reserva y la organización de la información. No se realizará una conexión con los sistemas reales del Hotel Perales ni se modificarán sus servicios actuales.

## 1.3. Problemática o necesidad

La página oficial del Hotel Perales indica expresamente que no se realizan reservas online y dirige al usuario al teléfono o al correo electrónico para solicitar información y reservar. La web desempeña, por tanto, una función principalmente informativa y de contacto, sin un formulario o motor propio de reserva disponible para el visitante ([reservas del Hotel Perales](https://www.hotelperales.es/reservas-hotel-perales-talavera)).

Además, de acuerdo con las observaciones iniciales aportadas para el proyecto, determinadas tareas de registro y control se realizan mediante documentación y anotaciones manuales, incluido un libro de cuentas. La combinación de procedimientos manuales y ausencia de un canal propio de solicitud online puede dificultar la consulta centralizada, la actualización de los datos y el seguimiento de las solicitudes.

La necesidad que aborda el proyecto es diseñar una solución que permita:

- Centralizar los datos de clientes, habitaciones y solicitudes de reserva.
- Facilitar que un visitante envíe una solicitud de reserva desde una página web accesible desde Internet durante las demostraciones.
- Proporcionar al personal una zona de administración para revisar y actualizar las solicitudes.
- Organizar los usuarios y equipos internos mediante Active Directory.
- Separar los equipos de trabajo internos del equipo que simula el acceso de un cliente externo.
- Proteger la información mediante permisos, políticas de seguridad y copias de respaldo.

La solución será una simulación académica. No se presupone que el hotel carezca de cualquier otro sistema informático interno: el análisis se limita a la información pública consultada y a las observaciones iniciales indicadas para este trabajo.

## 1.4. Objetivos

### Objetivo general

Diseñar e implementar, en un entorno virtualizado de laboratorio, una infraestructura formada por un servidor Windows Server 2022 y tres equipos Windows 10, que centralice la administración de usuarios y equipos internos y aloje una plataforma web con base de datos para gestionar solicitudes de reserva del Hotel Perales.

### Objetivos específicos

1. Diseñar una red de laboratorio que separe los equipos internos del equipo que simula el acceso de un cliente externo.
2. Instalar y configurar Windows Server 2022 con una dirección IP fija en la red interna.
3. Implementar Active Directory Domain Services para centralizar las cuentas del personal y la administración de los equipos internos.
4. Configurar DNS y, si la red interna de laboratorio lo requiere, DHCP.
5. Unir al dominio los equipos Windows 10 destinados a recepción y dirección/administración.
6. Configurar un tercer equipo Windows 10 como cliente externo, sin pertenencia al dominio, para probar el acceso público a la web.
7. Configurar IIS como servidor web.
8. Instalar PHP para ejecutar la aplicación web y MariaDB como sistema gestor de bases de datos.
9. Desarrollar o configurar una web que permita consultar información de habitaciones y enviar solicitudes de reserva, pudiendo incluir una o varias habitaciones para las mismas fechas.
10. Crear una zona de administración protegida para consultar y actualizar clientes, habitaciones y solicitudes, accesible únicamente desde la red interna.
11. Configurar un recurso compartido de archivos con permisos asignados mediante grupos.
12. Aplicar medidas de seguridad mediante directivas de grupo, permisos, firewall, protección antimalware y contraseñas seguras.
13. Establecer copias de seguridad de la base de datos y de los archivos importantes y comprobar su restauración.
14. Registrar y revisar los eventos y los registros de acceso relevantes.
15. Realizar una demostración de acceso a la web pública desde el equipo externo mediante un túnel HTTPS temporal, sin publicar los servicios internos.
16. Documentar la instalación, configuración, pruebas e incidencias de la infraestructura.

## 1.5. Interesados

Los principales interesados del proyecto son las personas que participan en la gestión del hotel, utilizan el sistema o tienen relación con su desarrollo y mantenimiento.

| Interesado | Relación con el proyecto | Necesidad principal |
|---|---|---|
| Dirección o propiedad del hotel | Beneficiario potencial de la solución | Mejorar la organización y el seguimiento de las solicitudes de reserva |
| Personal de recepción | Usuario interno de la solución | Consultar y gestionar solicitudes y datos de clientes |
| Dirección o administración | Usuario interno de la solución | Consultar información administrativa y documentación autorizada |
| Clientes del hotel | Usuarios de la web propuesta | Consultar información y enviar solicitudes de reserva online |
| Responsable del proyecto | Diseño, configuración y documentación | Desarrollar y justificar la solución técnica |
| Administrador del sistema | Administración de la infraestructura | Mantener usuarios, equipos, servicios, permisos y copias de seguridad |

## 1.6. Fuentes de información del establecimiento

- [Web oficial del Hotel Perales](https://www.hotelperales.es/).
- [Información de reservas](https://www.hotelperales.es/reservas-hotel-perales-talavera).
- [Localización y contacto](https://www.hotelperales.es/localizacion-y-contacto-hotel-perales-talavera).

La información pública de dirección, teléfono y procedimiento de reserva se ha consultado el 7 de diciembre de 2026. Las observaciones sobre los registros manuales y el libro de cuentas proceden de la información inicial facilitada para el proyecto, no de la web pública.

