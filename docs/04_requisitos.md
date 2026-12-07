# 4. Establecimiento de requisitos

## 4.1. Requisitos funcionales

Los requisitos funcionales definen las funciones que deberá proporcionar el sistema.

| ID | Requisito | Prioridad |
|---|---|---|
| RF01 | El sistema deberá permitir registrar clientes de prueba. | Alta |
| RF02 | El sistema deberá permitir consultar y modificar los datos de los clientes. | Alta |
| RF03 | El sistema deberá permitir registrar y modificar habitaciones de prueba. | Alta |
| RF04 | El sistema deberá permitir consultar la disponibilidad calculada a partir de los datos de prueba. | Alta |
| RF05 | El sistema deberá permitir enviar solicitudes de reserva desde la web. | Alta |
| RF06 | El sistema deberá permitir consultar, modificar y cancelar solicitudes existentes. | Alta |
| RF07 | El sistema deberá almacenar clientes, habitaciones y solicitudes en una base de datos MariaDB. | Alta |
| RF08 | El sistema deberá disponer de una plataforma web accesible desde un navegador de la red de laboratorio. | Alta |
| RF09 | El sistema deberá disponer de una zona de administración protegida para gestionar la información. | Alta |
| RF10 | El sistema deberá permitir realizar copias de seguridad de la base de datos y de los archivos importantes. | Alta |
| RF11 | El administrador deberá poder crear y administrar usuarios, grupos y equipos mediante Active Directory. | Alta |
| RF12 | El equipo cliente Windows deberá poder unirse al dominio y permitir el inicio de sesión con una cuenta de dominio. | Alta |
| RF13 | El sistema deberá permitir acceder a una carpeta compartida con permisos diferenciados por grupos. | Media |
| RF14 | El sistema deberá permitir consultar los registros básicos de acceso y los eventos relevantes para las pruebas. | Media |

Las solicitudes enviadas desde la web quedarán inicialmente en estado pendiente. La aplicación de prueba no confirmará automáticamente una reserva real ni se conectará con el inventario del hotel.

## 4.2. Requisitos no funcionales

Los requisitos no funcionales definen las características que deberá cumplir la solución.

| ID | Requisito | Prioridad |
|---|---|---|
| RNF01 | La infraestructura deberá estar formada por dos máquinas virtuales: Windows Server 2022 y Windows 10 Pro. | Alta |
| RNF02 | Los servicios deberán instalarse y configurarse de forma organizada en Windows Server 2022, sin depender de Docker. | Alta |
| RNF03 | La plataforma deberá estar disponible mediante un navegador web en la red de laboratorio. | Alta |
| RNF04 | La información almacenada deberá estar protegida mediante permisos, contraseñas seguras, firewall y medidas de seguridad del sistema. | Alta |
| RNF05 | La infraestructura deberá permitir tareas de administración y mantenimiento documentadas. | Media |
| RNF06 | La solución deberá disponer de mecanismos de copia de seguridad y pruebas de restauración. | Alta |
| RNF07 | La documentación del proyecto deberá mantenerse mediante un sistema de control de versiones. | Media |
| RNF08 | Para las pruebas se utilizarán datos ficticios; no se introducirán datos personales reales de huéspedes. | Alta |
| RNF09 | El dominio y la web se utilizarán inicialmente en la red interna del laboratorio y no se expondrán directamente a Internet. | Alta |

## 4.3. Requisitos de red

Los requisitos de red establecen las necesidades de comunicación de la infraestructura.

| ID | Requisito | Prioridad |
|---|---|---|
| RN01 | El servidor y el cliente deberán estar conectados a la misma red de laboratorio. | Alta |
| RN02 | El servidor deberá disponer de una dirección IP fija. | Alta |
| RN03 | El cliente deberá utilizar como DNS la dirección IP del controlador de dominio. | Alta |
| RN04 | La infraestructura deberá disponer de resolución DNS para el dominio y para el nombre interno de la web. | Alta |
| RN05 | Los puertos necesarios para AD DS, DNS, IIS y SMB deberán estar permitidos únicamente en los ámbitos de red requeridos. | Alta |
| RN06 | DHCP solo se habilitará en el servidor si no existe otro servidor DHCP activo en la red de laboratorio. | Media |
| RN07 | Deberán realizarse pruebas de conectividad, resolución de nombres y acceso a los servicios. | Alta |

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

## 4.5. Prioridad de los requisitos

Los requisitos se clasificarán según su importancia para el funcionamiento del proyecto:

- **Alta:** requisitos necesarios para que el sistema pueda funcionar de forma segura y cumplir sus objetivos principales.
- **Media:** requisitos que mejoran la administración, el mantenimiento o la trazabilidad de la solución.
- **Baja:** requisitos que pueden incorporarse posteriormente sin afectar al funcionamiento principal.

## 4.6. Condiciones técnicas previas

- La máquina Windows 10 deberá utilizar una edición compatible con la unión a un dominio de Active Directory, como **Windows 10 Pro, Enterprise o Education**. Windows 10 Home no permite la unión tradicional a un dominio local.
- Windows 10 alcanzó el fin de soporte general el 14 de octubre de 2025. Para el laboratorio se utilizará únicamente con fines educativos y en una red controlada; para un equipo que se utilice de forma habitual o real se recomienda sustituirlo por Windows 11 Pro o una edición de Windows que siga recibiendo soporte ([información oficial de Microsoft](https://support.microsoft.com/es-es/windows/windows-10-support-has-ended-on-october-14-2025)).
- La instalación del rol DHCP deberá evitar conflictos con el DHCP del router o del hipervisor. Si ya existe un servidor DHCP en la red virtual, el cliente podrá configurarse con IP manual o se deshabilitará el otro servicio antes de habilitar DHCP en Windows Server.
