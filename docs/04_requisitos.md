# 4. Establecimiento de requisitos

## 4.1. Requisitos funcionales

Los requisitos funcionales definen las funciones que deberá proporcionar el sistema.

| ID | Requisito | Prioridad |
|---|---|---|
| RF01 | El sistema deberá permitir registrar clientes de prueba. | Alta |
| RF02 | El sistema deberá permitir consultar y modificar los datos de los clientes. | Alta |
| RF03 | El sistema deberá permitir registrar y modificar habitaciones de prueba. | Alta |
| RF04 | El sistema deberá permitir consultar la disponibilidad calculada a partir de los datos de prueba. | Alta |
| RF05 | El sistema deberá permitir enviar solicitudes de reserva desde la web pública, sin necesidad de pertenecer al dominio. | Alta |
| RF06 | El sistema deberá permitir consultar, modificar y cancelar solicitudes existentes desde la zona de administración. | Alta |
| RF07 | El sistema deberá almacenar clientes, habitaciones y solicitudes en una base de datos MariaDB. | Alta |
| RF08 | El sistema deberá disponer de una web pública accesible desde un navegador de la red interna y, mediante un túnel temporal, desde otra red. | Alta |
| RF09 | El sistema deberá disponer de una zona de administración interna protegida para gestionar la información. | Alta |
| RF10 | El sistema deberá permitir realizar copias de seguridad de la base de datos y de los archivos importantes. | Alta |
| RF11 | El administrador deberá poder crear y administrar usuarios, grupos y equipos mediante Active Directory. | Alta |
| RF12 | Los equipos `W10-RECEPCION` y `W10-DIRECCION` deberán unirse al dominio y permitir el inicio de sesión con cuentas diferenciadas. | Alta |
| RF13 | El equipo `W10-CLIENTE` deberá permanecer fuera del dominio y acceder únicamente a la web pública a través de una red externa de prueba. | Alta |
| RF14 | El sistema deberá permitir acceder a carpetas compartidas con permisos diferenciados para recepción, dirección y administración técnica. | Media |
| RF15 | El sistema deberá permitir consultar los registros básicos de acceso y los eventos relevantes para las pruebas. | Media |

Las solicitudes enviadas desde la web quedarán inicialmente en estado pendiente. La aplicación de prueba no confirmará automáticamente una reserva real ni se conectará con el inventario del hotel.

## 4.2. Requisitos no funcionales

Los requisitos no funcionales definen las características que deberá cumplir la solución.

| ID | Requisito | Prioridad |
|---|---|---|
| RNF01 | La infraestructura deberá estar formada por cuatro máquinas virtuales: un Windows Server 2022 y tres equipos Windows 10 con funciones diferenciadas. | Alta |
| RNF02 | Los servicios deberán instalarse y configurarse de forma organizada en Windows Server 2022, sin depender de Docker. | Alta |
| RNF03 | La web pública deberá poder consultarse mediante navegador; la zona administrativa permanecerá limitada a la red interna. | Alta |
| RNF04 | La información almacenada deberá estar protegida mediante permisos, contraseñas seguras, firewall y medidas de seguridad del sistema. | Alta |
| RNF05 | La infraestructura deberá permitir tareas de administración y mantenimiento documentadas. | Media |
| RNF06 | La solución deberá disponer de mecanismos de copia de seguridad y pruebas de restauración. | Alta |
| RNF07 | La documentación del proyecto deberá mantenerse mediante un sistema de control de versiones. | Media |
| RNF08 | Para las pruebas se utilizarán datos ficticios; no se introducirán datos personales reales de huéspedes. | Alta |
| RNF09 | El dominio, DNS interno, SMB, Escritorio remoto y MariaDB no deberán exponerse a Internet. | Alta |
| RNF10 | Los equipos de recepción y dirección deberán pertenecer al dominio; el equipo que simula al cliente deberá permanecer fuera de él. | Alta |

## 4.3. Requisitos de red

Los requisitos de red establecen las necesidades de comunicación de la infraestructura.

| ID | Requisito | Prioridad |
|---|---|---|
| RN01 | El servidor, recepción y dirección deberán estar conectados a la red interna del dominio. | Alta |
| RN02 | El servidor deberá disponer de una dirección IP fija en la red interna. | Alta |
| RN03 | Los equipos de recepción y dirección deberán utilizar como DNS la dirección IP interna del controlador de dominio. | Alta |
| RN04 | La infraestructura deberá disponer de resolución DNS interna para el dominio y para los nombres de los servicios web internos. | Alta |
| RN05 | El equipo `W10-CLIENTE` deberá utilizar una red distinta y no deberá consultar el DNS interno del dominio. | Alta |
| RN06 | La web pública podrá publicarse temporalmente mediante un túnel HTTPS iniciado desde el servidor, sin abrir puertos entrantes en el router. | Media |
| RN07 | Los puertos necesarios para AD DS, DNS, IIS y SMB deberán estar permitidos únicamente en los ámbitos de red requeridos. | Alta |
| RN08 | DHCP solo se habilitará en la red interna si no existe otro servidor DHCP activo en ese segmento. | Media |
| RN09 | Deberán realizarse pruebas de conectividad, resolución de nombres y acceso a los servicios desde los equipos internos y externos. | Alta |

## 4.4. Requisitos de seguridad

| ID | Requisito | Prioridad |
|---|---|---|
| RS01 | Las cuentas de usuario deberán disponer únicamente de los permisos necesarios para sus funciones. | Alta |
| RS02 | Las cuentas administrativas deberán separarse de las cuentas de uso cotidiano. | Alta |
| RS03 | Se aplicarán políticas de contraseñas y bloqueo de sesión mediante directivas de grupo. | Alta |
| RS04 | El Firewall de Windows deberá limitar las conexiones entrantes a los servicios necesarios. | Alta |
| RS05 | Microsoft Defender y las actualizaciones disponibles deberán mantenerse habilitados. | Alta |
| RS06 | La zona de administración web deberá requerir autenticación. | Alta |
| RS07 | La aplicación deberá utilizar consultas preparadas y validar las entradas para reducir el riesgo de inyección SQL. | Alta |
| RS08 | La cuenta de MariaDB utilizada por la web deberá disponer solo de los permisos necesarios sobre la base de datos de la aplicación. | Alta |
| RS09 | Se deberán realizar copias de seguridad y comprobar que pueden restaurarse. | Alta |
| RS10 | Las credenciales y los datos reales de clientes no deberán incluirse en el repositorio ni en las capturas públicas del proyecto. | Alta |
| RS11 | El túnel externo deberá apuntar exclusivamente al sitio web público; la zona de administración, AD DS, DNS interno, SMB, RDP y MariaDB no se publicarán. | Alta |
| RS12 | El equipo externo de cliente no deberá disponer de cuentas de dominio ni permisos de acceso a recursos internos. | Alta |

## 4.5. Prioridad de los requisitos

Los requisitos se clasificarán según su importancia para el funcionamiento del proyecto:

- **Alta:** requisitos necesarios para que el sistema pueda funcionar de forma segura y cumplir sus objetivos principales.
- **Media:** requisitos que mejoran la administración, el mantenimiento o la trazabilidad de la solución.
- **Baja:** requisitos que pueden incorporarse posteriormente sin afectar al funcionamiento principal.

## 4.6. Condiciones técnicas previas

- Los equipos `W10-RECEPCION` y `W10-DIRECCION` deberán utilizar una edición compatible con la unión a un dominio de Active Directory, como **Windows 10 Pro, Enterprise o Education**. Windows 10 Home no permite la unión tradicional a un dominio local. El equipo `W10-CLIENTE` no necesita una edición compatible con dominios, porque permanecerá fuera de Active Directory.
- Windows 10 alcanzó el fin de soporte general el 14 de octubre de 2025. Los tres equipos se utilizarán únicamente con fines educativos y en redes de laboratorio controladas. Para equipos de uso habitual o real se recomienda utilizar una versión de Windows que siga recibiendo soporte ([información oficial de Microsoft](https://support.microsoft.com/es-es/windows/deployment/updates-lifecycle/windows-10-support-has-ended-on-october-14-2025)).
- La red interna y la red externa de prueba deberán mantenerse separadas. El servidor podrá disponer de conectividad saliente para actualizaciones y para el túnel temporal, pero no se publicarán directamente sus servicios internos.
- La instalación del rol DHCP deberá evitar conflictos con el DHCP del router o del hipervisor. Si ya existe un servidor DHCP en la red interna, se utilizará ese servicio o se configurarán direcciones estáticas; el ámbito DHCP del servidor no deberá atender la interfaz de la red externa.
- El acceso desde otra red mediante Cloudflare Quick Tunnel será temporal y de demostración. La URL puede cambiar y cualquier persona que la conozca podría abrir la web pública mientras el túnel esté activo; por ello solo se utilizarán datos ficticios.
