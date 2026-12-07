# Proyecto Intermodular ASIR

## Hotel Perales – Talavera de la Reina

Proyecto de análisis, diseño y puesta en marcha de una infraestructura informática de laboratorio y una plataforma web para apoyar la gestión de solicitudes de reserva del Hotel Perales, situado en Talavera de la Reina (Toledo).

La propuesta parte de una necesidad identificada en la información pública del establecimiento y en las observaciones iniciales recopiladas para el proyecto: la web actual es principalmente informativa y el propio hotel indica que no admite reservas online. El objetivo académico es diseñar una solución de gestión local, centralizada y segura, con una demostración de acceso externo a la web pública, sin modificar ni sustituir los sistemas reales del establecimiento.

## Documentación

1. [Introducción](01_introduccion.md)
2. [Análisis del contexto](02_analisis_contexto.md)
3. [Definición del alcance](03_alcance.md)
4. [Establecimiento de requisitos](04_requisitos.md)
5. [Matriz de trazabilidad](05_matriz_trazabilidad.md)
6. [Arquitectura técnica propuesta](06_arquitectura_tecnica.md)
7. [Plan de implementación y pruebas](07_plan_implementacion_y_pruebas.md)

## Infraestructura prevista

El laboratorio estará formado por cuatro máquinas virtuales:

- **Windows Server 2022 (`SRV-HOTEL`)**: controlador de dominio Active Directory, DNS, DHCP si procede, IIS, aplicación web, base de datos MariaDB, recursos compartidos y copias de seguridad. Ejecutará también `cloudflared` durante la demostración externa opcional.
- **Windows 10 Pro (`W10-RECEPCION`)**: puesto de recepción unido al dominio, desde el que se gestionarán las solicitudes y se probarán las directivas y permisos.
- **Windows 10 Pro (`W10-DIRECCION`)**: puesto de dirección/administración unido al dominio, con acceso a los recursos autorizados.
- **Windows 10 (`W10-CLIENTE`)**: equipo externo no unido al dominio, conectado a una red NAT independiente y utilizado para acceder a la web pública desde Internet.

`SRV-HOTEL`, `W10-RECEPCION` y `W10-DIRECCION` estarán en la red interna `HOTEL-LAN`. `W10-CLIENTE` permanecerá en una red distinta. Como demostración opcional, la web pública podrá compartirse temporalmente mediante Cloudflare Quick Tunnel; la zona administrativa y los servicios internos no se publicarán.

> Los datos de dirección, teléfono y funcionamiento de las reservas que aparecen en la documentación se han tomado de la web oficial del Hotel Perales. Las observaciones sobre el libro de cuentas y los procedimientos manuales se identifican como información inicial facilitada para el proyecto y deberán validarse con el establecimiento si se pretende implantar una solución real.
