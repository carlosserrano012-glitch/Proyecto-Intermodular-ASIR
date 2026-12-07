# 7. Plan de implementación y pruebas

## 7.1. Secuencia de implementación

La implementación se realizará de forma progresiva. Cada fase deberá probarse antes de continuar con la siguiente.

| Fase | Tareas principales | Evidencia que se conservará |
|---|---|---|
| 1. Preparación | Comprobar recursos del equipo, crear o revisar las cuatro máquinas virtuales y configurar la red interna y la red NAT externa | Capturas de las cuatro VMs, adaptadores y esquema de red |
| 2. Servidor | Renombrar Windows Server, configurar IP fija en `HOTEL-LAN`, habilitar la conexión NAT de salida y revisar el registro DNS de las interfaces | Capturas de nombre, IP y adaptadores |
| 3. Dominio y DNS | Instalar AD DS y DNS, crear `hotelperales.test` y comprobar los registros internos | Capturas de Administrador del servidor, Usuarios y equipos de AD y DNS |
| 4. Usuarios, equipos y políticas | Crear OU, grupos y usuarios ficticios; preparar GPO comunes y diferenciadas para recepción y dirección | Capturas de estructura, grupos y GPO |
| 5. Equipos internos | Configurar DNS de `W10-RECEPCION` y `W10-DIRECCION`, unir ambos al dominio y probar sus cuentas | Capturas de pertenencia al dominio e inicio de sesión en cada equipo |
| 6. Equipo externo | Configurar `W10-CLIENTE` en NAT o red distinta, comprobar que no está unido al dominio y que no utiliza el DNS interno | Capturas de configuración IP, pertenencia a grupo de trabajo y prueba de DNS |
| 7. Servicios web y BD | Instalar IIS, PHP y MariaDB; crear los sitios público (puerto 80) y administrativo (puerto 8080 interno) | Capturas de IIS, página de prueba y tablas de MariaDB |
| 8. Aplicación | Crear las páginas pública y administrativa y conectarlas con la base de datos | Pruebas de formulario, alta, consulta y cambio de estado |
| 9. Recursos compartidos | Crear carpetas SMB y aplicar permisos a los grupos de recepción y dirección | Pruebas de acceso permitido y denegado desde los dos equipos internos |
| 10. Acceso externo temporal | Iniciar Cloudflare Quick Tunnel hacia `http://localhost:80` y abrir la URL desde `W10-CLIENTE` | Captura de la URL temporal y de la web abierta desde el equipo externo |
| 11. Seguridad | Configurar firewall, Defender, GPO, autenticación de la zona administrativa y restricciones de acceso | Capturas de reglas, directivas y comprobaciones de acceso |
| 12. Copias | Programar el volcado de MariaDB y las copias de archivos | Registro de ejecución y archivos de respaldo generados |
| 13. Verificación | Ejecutar pruebas funcionales, de red, permisos y restauración | Tabla de resultados y evidencias de las pruebas |
| 14. Cierre | Detener el túnel, actualizar documentación, registrar incidencias y preparar la defensa | Documentación final y repositorio actualizado |

## 7.2. Pruebas de infraestructura y red

| ID | Prueba | Resultado esperado |
|---|---|---|
| PT01 | Comprobar la IP fija interna del servidor | `SRV-HOTEL` conserva la dirección definida para `HOTEL-LAN` |
| PT02 | Comprobar conectividad entre servidor, recepción y dirección | Los tres equipos de la red interna se comunican según lo previsto |
| PT03 | Consultar DNS desde `W10-RECEPCION` | Resuelve `hotelperales.test` mediante `192.168.50.10` |
| PT04 | Consultar DNS desde `W10-DIRECCION` | Resuelve el dominio y los nombres internos de la web |
| PT05 | Comprobar la unión al dominio de recepción | `W10-RECEPCION` aparece en Active Directory y permite iniciar sesión con un usuario de recepción |
| PT06 | Comprobar la unión al dominio de dirección | `W10-DIRECCION` aparece en Active Directory y permite iniciar sesión con un usuario de dirección |
| PT07 | Comprobar que `W10-CLIENTE` no pertenece al dominio | El equipo permanece en grupo de trabajo y no tiene cuenta de equipo en AD |
| PT08 | Abrir `reservas.hotelperales.test` desde recepción y dirección | La web pública interna se muestra desde ambos puestos |
| PT09 | Abrir `admin.hotelperales.test:8080` desde los equipos internos | La zona de administración está accesible en la red interna |
| PT10 | Iniciar Quick Tunnel y abrir su URL desde `W10-CLIENTE` | La web pública se muestra desde la red NAT externa mediante HTTPS |
| PT11 | Intentar resolver `hotelperales.test` desde `W10-CLIENTE` | El equipo externo no utiliza ni necesita el DNS interno del dominio |
| PT12 | Intentar acceder desde `W10-CLIENTE` a SMB, DNS interno o puerto 8080 | El acceso a los servicios internos no está disponible desde la red externa |
| PT13 | Comprobar una directiva de grupo en recepción y dirección | Las GPO previstas se aplican en los dos equipos internos, por ejemplo mediante `gpresult` |

## 7.3. Pruebas de aplicación y base de datos

| ID | Prueba | Resultado esperado |
|---|---|---|
| PA01 | Abrir la web pública desde `W10-CLIENTE` usando la URL del túnel | Se muestra la web pública de IIS mediante HTTPS |
| PA02 | Consultar habitaciones de ejemplo | Se muestran los registros almacenados en MariaDB |
| PA03 | Enviar una solicitud con datos ficticios desde `W10-CLIENTE` | Se guarda una solicitud con estado pendiente |
| PA04 | Intentar acceder al sitio administrativo desde la URL pública del túnel | La zona administrativa no se publica ni responde a través del túnel |
| PA05 | Acceder a la zona administrativa desde recepción sin iniciar sesión | El acceso se rechaza o redirige al inicio de sesión |
| PA06 | Iniciar sesión en administración con una cuenta autorizada | Se permite acceder a las funciones permitidas para ese rol |
| PA07 | Comprobar las funciones del rol de recepción | Recepción puede consultar y gestionar las solicitudes dentro de sus permisos |
| PA08 | Comprobar las funciones del rol de dirección | Dirección dispone de las funciones administrativas previstas y diferenciadas |
| PA09 | Cambiar el estado de una solicitud | El cambio queda guardado en la base de datos |
| PA10 | Introducir datos no válidos en el formulario | La aplicación valida los campos y no almacena datos incorrectos |
| PA11 | Comprobar los permisos de la cuenta de MariaDB de la web | La cuenta puede operar sobre la base de datos de la aplicación, pero no administrar el servidor MariaDB |

## 7.4. Pruebas de permisos y seguridad

| ID | Prueba | Resultado esperado |
|---|---|---|
| PS01 | Acceder a la carpeta de recepción con un usuario de recepción | El acceso se permite solo a las carpetas autorizadas |
| PS02 | Intentar acceder a una carpeta restringida con un usuario de recepción | El acceso se deniega si el grupo no tiene permisos |
| PS03 | Acceder a la documentación de dirección con un usuario autorizado de dirección | El acceso se permite según los permisos definidos |
| PS04 | Iniciar sesión con un usuario estándar | El usuario no dispone de privilegios administrativos innecesarios |
| PS05 | Comprobar el bloqueo de sesión o la política aplicada | Se cumple la configuración de GPO definida |
| PS06 | Revisar las reglas de Firewall de Windows | Los puertos internos no están disponibles desde la red externa |
| PS07 | Revisar los registros de IIS y el Visor de eventos | Se registran accesos y eventos relevantes para la prueba |
| PS08 | Comprobar que el túnel solo apunta al sitio público | La URL externa no permite acceder al sitio administrativo ni a servicios internos |

## 7.5. Pruebas de copias de seguridad

| ID | Prueba | Resultado esperado |
|---|---|---|
| PC01 | Ejecutar el volcado de MariaDB | Se genera un archivo de copia de la base de datos |
| PC02 | Ejecutar la copia de archivos | Se genera una copia de las carpetas seleccionadas |
| PC03 | Restaurar la base de datos en una base de pruebas | Los registros de ejemplo se recuperan correctamente |
| PC04 | Comprobar la fecha y el tamaño de las copias | La copia corresponde a la última ejecución correcta y no está vacía |

## 7.6. Registro de incidencias y resultados

Durante las pruebas se mantendrá una tabla de seguimiento como la siguiente:

| ID de prueba | Fecha | Resultado (correcto / incorrecto) | Incidencia detectada | Solución aplicada |
|---|---|---|---|---|
| PT01 | Pendiente | Pendiente | - | - |
| PT05 | Pendiente | Pendiente | - | - |
| PT06 | Pendiente | Pendiente | - | - |
| PT10 | Pendiente | Pendiente | - | - |
| PA03 | Pendiente | Pendiente | - | - |
| PS01 | Pendiente | Pendiente | - | - |
| PC03 | Pendiente | Pendiente | - | - |

Los resultados se completarán cuando las pruebas se hayan ejecutado realmente. No se marcará ninguna prueba como superada antes de disponer de la evidencia correspondiente.

## 7.7. Observación sobre el entorno de laboratorio

La documentación describe el diseño previsto. Las direcciones IP, los nombres de equipo y los adaptadores podrán ajustarse a la red real de las máquinas virtuales, manteniendo la separación entre `HOTEL-LAN` y la red del equipo externo. Los equipos `W10-RECEPCION` y `W10-DIRECCION` deberán utilizar Windows 10 Pro, Enterprise o Education para unirse al dominio. `W10-CLIENTE` no necesita unirse al dominio y deberá permanecer en una red distinta.

Windows 10 se utilizará únicamente con fines académicos y en un entorno controlado, dado que el soporte general del sistema operativo finalizó el 14 de octubre de 2025. No se utilizarán las máquinas del laboratorio para gestionar datos reales ni para prestar servicios de producción.
