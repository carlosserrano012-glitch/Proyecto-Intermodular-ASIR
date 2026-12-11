# 7. Plan de implementación y pruebas

## 7.1. Secuencia de implementación

La implementación se realizará de forma progresiva. Cada fase deberá probarse antes de continuar con la siguiente. La infraestructura constará de tres máquinas virtuales y **una única LAN interna del hotel** (`HOTEL-LAN`), además de las conexiones WAN/NAT independientes necesarias para el servidor y para simular al visitante externo.

| Fase | Tareas principales | Evidencia que se conservará |
|---|---|---|
| 1. Preparación | Crear o revisar las tres máquinas virtuales (`SRV-HOTEL`, `W10-TRABAJO` y `W10-CLIENTE`); crear la red interna `HOTEL-LAN`; conectar el servidor y el cliente externo a NAT independientes del hipervisor | Capturas de las tres máquinas y de los adaptadores de red |
| 2. Servidor | Renombrar Windows Server; configurar IP fija `192.168.50.10/24` en `HOTEL-LAN`; comprobar que la interfaz WAN obtiene conexión por NAT | Capturas de nombre, IP y estado de las interfaces |
| 3. Dominio y DNS | Instalar AD DS y DNS, crear `hotelperales.test`, configurar la zona y los reenviadores DNS; evitar el registro DNS de la interfaz WAN | Capturas de Administrador del servidor, Active Directory y DNS |
| 4. DHCP | Instalar y autorizar DHCP en Active Directory; crear un único ámbito para `HOTEL-LAN`; configurar puerta de enlace y DNS para `W10-TRABAJO` | Capturas de autorización, ámbito, opciones y concesión DHCP |
| 5. Enrutamiento y NAT | Instalar RRAS; marcar WAN como interfaz pública con NAT y `HOTEL-LAN` como privada; comprobar salida a Internet desde el puesto interno | Capturas de RRAS/NAT y pruebas de navegación |
| 6. Usuarios y políticas | Crear OU, grupos y cuentas de Windows para el personal; configurar GPO básicas; preparar los roles `recepcion` y `direccion` de la aplicación | Capturas de usuarios, grupos, GPO y roles de la aplicación |
| 7. Puesto del personal | Conectar `W10-TRABAJO` a `HOTEL-LAN`; obtener su IP por DHCP; verificar DNS y unirlo al dominio; probar distintas cuentas de Windows desde el mismo equipo | Capturas de concesión DHCP, unión al dominio e inicio de sesión |
| 8. Cliente externo de pruebas | Conectar `W10-CLIENTE` a un NAT independiente del hipervisor, no a `HOTEL-LAN`; comprobar que obtiene IP/DNS del hipervisor y tiene Internet sin pasar por `SRV-HOTEL` | Capturas de adaptador, `ipconfig /all` y navegación independiente |
| 9. Servicios web y BD | Instalar IIS, PHP y MariaDB; crear la base de datos y comprobar la conexión | Capturas de IIS, páginas de prueba y tablas de MariaDB |
| 10. Aplicación | Crear el sitio público y la zona administrativa separada y conectarlos con la base de datos; implementar solicitudes con una o varias habitaciones y permisos por rol | Pruebas de formulario, alta, consulta, habitaciones asociadas y permisos de `usuarios_web` |
| 11. Recursos compartidos | Crear la carpeta SMB y aplicar permisos por grupos; probar los accesos desde `W10-TRABAJO` iniciando sesión con las cuentas de Windows correspondientes | Pruebas de acceso permitido y denegado |
| 12. Seguridad | Configurar firewall, Defender y GPO; limitar la zona administrativa a `HOTEL-LAN`; evitar publicar servicios internos | Capturas de reglas, directivas y comprobaciones de acceso |
| 13. Copias | Programar el volcado de MariaDB y las copias de archivos | Registro de ejecución y archivos de respaldo generados |
| 14. Túnel externo | Ejecutar `cloudflared` en `SRV-HOTEL` y apuntarlo solo al sitio público de IIS; abrir la URL HTTPS desde `W10-CLIENTE` usando su conexión independiente | Captura de la URL temporal y prueba de consulta y envío de formulario desde el cliente externo |
| 15. Verificación y cierre | Ejecutar pruebas funcionales, DHCP de HOTEL-LAN, salida a Internet del puesto interno, acceso externo, permisos y restauración; actualizar documentación y preparar la defensa | Tabla de resultados, evidencias y repositorio actualizado |

## 7.2. Pruebas de infraestructura, DHCP y red

| ID | Prueba | Resultado esperado |
|---|---|---|
| PT01 | Comprobar las interfaces de `SRV-HOTEL` | WAN obtiene configuración de la red NAT del hipervisor y `HOTEL-LAN` conserva `192.168.50.10/24` |
| PT02 | Comprobar conectividad entre servidor y puesto de trabajo | `SRV-HOTEL` y `W10-TRABAJO` se comunican en `HOTEL-LAN` |
| PT03 | Renovar la concesión DHCP de `W10-TRABAJO` | Recibe una IP del ámbito `192.168.50.100-192.168.50.199`, puerta de enlace `192.168.50.10` y DNS `192.168.50.10` |
| PT04 | Consultar el DNS del dominio desde `W10-TRABAJO` | Resuelve `hotelperales.test` y los registros internos mediante `192.168.50.10` |
| PT05 | Consultar `reservas.hotelperales.test` desde `W10-TRABAJO` | El nombre resuelve a la IP interna del servidor web |
| PT06 | Comprobar la unión de `W10-TRABAJO` al dominio | El equipo aparece en Active Directory y permite iniciar sesión con cuentas de Windows de prueba |
| PT07 | Comprobar una directiva de grupo | La configuración aplicada aparece en `W10-TRABAJO`, por ejemplo mediante `gpresult` |
| PT08 | Comprobar la salida a Internet desde `W10-TRABAJO` | El puesto navega utilizando `192.168.50.10` como puerta de enlace y la salida NAT de `SRV-HOTEL` |
| PT09 | Comprobar la conexión de `W10-CLIENTE` | Obtiene IP, puerta de enlace y DNS del NAT independiente del hipervisor; no utiliza DHCP ni RRAS/NAT de `SRV-HOTEL` |
| PT10 | Comprobar la navegación independiente desde `W10-CLIENTE` | Puede acceder a Internet directamente mediante el NAT del hipervisor, simulando un router doméstico; su tráfico no atraviesa `SRV-HOTEL` |
| PT11 | Abrir la URL temporal del túnel desde `W10-CLIENTE` | Se muestra la web pública HTTPS mediante Cloudflare desde la conexión externa independiente |
| PT12 | Comprobar que el túnel no publica la zona administrativa | La URL temporal solo muestra el sitio público; la administración, SMB, DNS interno y MariaDB no están publicados |
| PT13 | Comprobar que el cliente externo no está conectado a `HOTEL-LAN` | `W10-CLIENTE` no tiene adaptador en la red interna ni ruta privada hacia `192.168.50.0/24` |

## 7.3. Pruebas de aplicación y base de datos

| ID | Prueba | Resultado esperado |
|---|---|---|
| PA01 | Abrir la web pública desde `W10-TRABAJO` | Se muestra la página web alojada en IIS |
| PA02 | Abrir la web pública desde `W10-CLIENTE` mediante el túnel temporal | Se muestra la página pública mediante HTTPS |
| PA03 | Consultar habitaciones de ejemplo | Se muestran los registros almacenados en MariaDB y solo se ofrecen habitaciones activas |
| PA04 | Enviar una solicitud con datos ficticios desde `W10-CLIENTE`, utilizando la URL HTTPS pública | Se guarda una solicitud con estado `pendiente` |
| PA05 | Acceder a la zona administrativa sin iniciar sesión | El acceso se rechaza o redirige al inicio de sesión |
| PA06 | Iniciar sesión con el usuario web de rol `recepcion` desde `W10-TRABAJO` | Se permite gestionar solicitudes y las operaciones de clientes/habitaciones autorizadas |
| PA07 | Iniciar sesión con el usuario web de rol `direccion` desde `W10-TRABAJO` | Se permite consultar información, pero no modificar solicitudes, clientes ni habitaciones |
| PA08 | Intentar realizar una operación de escritura con el rol `direccion` | La aplicación deniega la operación tanto en la interfaz como en el servidor |
| PA09 | Actualizar el estado de una solicitud con el rol `recepcion` | El cambio queda guardado en la base de datos y se registra el usuario que la gestiona |
| PA10 | Introducir datos no válidos en el formulario | La aplicación valida los campos y no almacena datos incorrectos |
| PA11 | Comprobar los permisos de la cuenta de MariaDB de la web | La cuenta puede operar sobre `hotel_perales`, pero no administrar el servidor MariaDB |
| PA12 | Enviar una solicitud que incluya dos habitaciones para las mismas fechas | Se crea una fila en `reservas` y dos filas en `detalle_reservas`, vinculadas a la misma solicitud |
| PA13 | Intentar incluir dos veces la misma habitación en una solicitud | La base de datos impide duplicar la combinación de reserva y habitación |
| PA14 | Enviar el formulario sin seleccionar ninguna habitación | La aplicación no guarda la solicitud y solicita seleccionar al menos una habitación |
| PA15 | Consultar disponibilidad de una habitación con reserva confirmada y fechas solapadas | La habitación aparece como no disponible y no se puede confirmar otra solicitud que la incluya |
| PA16 | Consultar disponibilidad de una habitación con solicitud pendiente, rechazada o cancelada | Esos estados no bloquean por sí solos la disponibilidad; solo una reserva confirmada bloquea las fechas |
| PA17 | Intentar confirmar una solicitud con alguna habitación inactiva o en mantenimiento | La aplicación impide la confirmación |

## 7.4. Pruebas de permisos y seguridad

| ID | Prueba | Resultado esperado |
|---|---|---|
| PS01 | Acceder a la carpeta compartida con una cuenta de Windows del grupo de recepción | El acceso se permite solo a las carpetas autorizadas para recepción |
| PS02 | Acceder a la carpeta compartida con una cuenta de Windows del grupo de dirección | El acceso se permite solo a las carpetas autorizadas para dirección |
| PS03 | Intentar acceder a una carpeta restringida con un usuario no autorizado | El acceso se deniega |
| PS04 | Iniciar sesión en `W10-TRABAJO` con cuentas estándar de Windows | Los usuarios no disponen de privilegios administrativos innecesarios |
| PS05 | Comprobar las GPO aplicadas a `W10-TRABAJO` | Se cumple la configuración de seguridad definida para el puesto y los usuarios |
| PS06 | Revisar las reglas de Firewall de Windows y RRAS/NAT | Solo se permiten los servicios y los flujos de red necesarios |
| PS07 | Revisar registros de IIS y Visor de eventos | Se registran accesos y eventos relevantes |
| PS08 | Acceder a la web pública desde `W10-CLIENTE` mediante HTTPS | El sitio público está disponible a través del túnel de Cloudflare |
| PS09 | Intentar acceder a la zona administrativa desde la URL pública | La zona administrativa no está publicada ni es accesible mediante el túnel |
| PS10 | Comprobar que `W10-CLIENTE` no está unido al dominio ni conectado a `HOTEL-LAN` | El cliente utiliza una conexión externa independiente y no tiene interfaz en la LAN del hotel |
| PS11 | Verificar el destino del túnel | `cloudflared` publica exclusivamente el sitio público de IIS |
| PS12 | Revisar la exposición externa | No se han abierto puertos entrantes ni se han publicado AD DS, DNS interno, SMB, MariaDB o administración remota |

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
| PT03 | Pendiente | Pendiente | - | - |
| PT08 | Pendiente | Pendiente | - | - |
| PT09 | Pendiente | Pendiente | - | - |
| PT10 | Pendiente | Pendiente | - | - |
| PT11 | Pendiente | Pendiente | - | - |
| PT12 | Pendiente | Pendiente | - | - |
| PT13 | Pendiente | Pendiente | - | - |
| PA04 | Pendiente | Pendiente | - | - |
| PA07 | Pendiente | Pendiente | - | - |
| PA12 | Pendiente | Pendiente | - | - |
| PA15 | Pendiente | Pendiente | - | - |
| PA16 | Pendiente | Pendiente | - | - |
| PA17 | Pendiente | Pendiente | - | - |
| PS08 | Pendiente | Pendiente | - | - |
| PS09 | Pendiente | Pendiente | - | - |
| PS12 | Pendiente | Pendiente | - | - |
| PC03 | Pendiente | Pendiente | - | - |

Los resultados se completarán cuando las pruebas se hayan ejecutado realmente. No se marcará ninguna prueba como superada antes de disponer de la evidencia correspondiente.

## 7.7. Observación sobre el entorno de laboratorio

La documentación describe el diseño previsto; las direcciones IP y los parámetros podrán ajustarse a la configuración real del hipervisor, manteniendo la coherencia entre los tres equipos. La infraestructura tendrá exactamente tres máquinas virtuales: `SRV-HOTEL`, `W10-TRABAJO` y `W10-CLIENTE`. La única LAN interna será `HOTEL-LAN`. `SRV-HOTEL` ofrecerá DHCP y salida a Internet mediante RRAS/NAT al puesto de trabajo. `W10-TRABAJO` utilizará Windows 10 Pro, Enterprise o Education para unirse al dominio. `W10-CLIENTE` simulará un visitante doméstico: permanecerá fuera del dominio y de la LAN interna, y recibirá IP, puerta de enlace y DNS de un NAT independiente del hipervisor o de un router doméstico.
