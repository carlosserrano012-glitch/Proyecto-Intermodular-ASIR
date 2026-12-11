# Proyecto Intermodular ASIR

## Hotel Perales – Talavera de la Reina

Proyecto de análisis, diseño y puesta en marcha de una infraestructura informática virtualizada de tres máquinas —un servidor Windows Server 2022, un puesto Windows 10 para el personal y un cliente Windows 10 que simula a un visitante doméstico— y una plataforma web para apoyar la gestión de solicitudes de reserva del Hotel Perales, situado en Talavera de la Reina (Toledo).

La propuesta parte de una necesidad identificada en la información pública del establecimiento y en las observaciones iniciales recopiladas para el proyecto: la web actual es principalmente informativa y el propio hotel indica que no admite reservas online. El objetivo académico es diseñar una solución centralizada y segura con una única LAN interna para el hotel. Windows Server proporcionará DHCP, DNS y salida a Internet mediante RRAS/NAT al puesto de trabajo. Un único Windows 10 permitirá probar los distintos perfiles del personal y un segundo Windows 10 simulará a una persona que visita la página desde su casa, mediante una conexión a Internet independiente. La web pública se demostrará mediante un túnel HTTPS temporal, sin modificar ni sustituir los sistemas reales del establecimiento.
