# 7. Plan de implementación y pruebas

## 7.1. Secuencia de implementación

La implementación se realizará de forma progresiva. Cada fase deberá probarse antes de continuar con la siguiente.

| Fase | Tareas principales | Evidencia que se conservará |
|---|---|---|
| 1. Preparación | Comprobar recursos del equipo, crear o revisar las cuatro máquinas virtuales y configurar `HOTEL-LAN` y la red NAT externa | Capturas de configuración de las máquinas y de los adaptadores de red |
| 2. Servidor | Renombrar Windows Server, configurar IP fija en `HOTEL-LAN` y preparar la conectividad saliente a Internet | Capturas de nombre, IP y estado de las interfaces |
| 3. Dominio y DNS | Instalar AD DS y DNS, crear `hotelperales.test` y comprobar la zona DNS | Capturas de Administrador del servidor, Usuarios y equipos de AD y DNS |
| 4. Usuarios y políticas | Crear OU, grupos y usuarios ficticios; configurar GPO básicas para los equipos internos | Capturas de estructura, grupos y configuración de directivas |
| 5. Clientes internos | Configurar DNS, unir `W10-RECEPCION` y `W10-DIRECCION` al dominio y probar el inicio de sesión | Capturas de pertenencia al dominio y sesiones con usuarios de prueba |
| 6. Cliente externo | Configurar `W10-CLIENTE` en NAT independiente, comprobar Internet y confirmar que no pertenece al dominio ni accede a `HOTEL-LAN` | Capturas de IP, salida a Internet y pruebas de acceso denegado a recursos internos |
| 7. Servicios web y BD | Instalar IIS, PHP y MariaDB; crear la base de datos y comprobar la conexión | Capturas de IIS, páginas de prueba y tablas de MariaDB |
| 8. Aplicación | Crear el sitio público y la zona administrativa separada y conectarlos con la base de datos; implementar solicitudes con una o varias habitaciones | Pruebas de formulario, alta, consulta, habitaciones asociadas y cambio de estado |
| 9. Recursos compartidos | Crear la carpeta SMB y aplicar permisos por grupos para recepción y dirección | Pruebas de acceso permitido y denegado desde ambos equipos internos |
| 10. Seguridad | Configurar firewall, Defender, GPO y HTTPS de laboratorio si procede; limitar el sitio administrativo a `HOTEL-LAN` | Capturas de reglas, directivas y comprobaciones de acceso |
| 11. Copias | Programar el volcado de MariaDB y las copias de archivos | Registro de ejecución y archivos de respaldo generados |
| 12. Túnel externo | Ejecutar `cloudflared` en `SRV-HOTEL` y apuntarlo solo al sitio público de IIS para la demostración | Captura de la URL temporal y prueba desde `W10-CLIENTE` |
| 13. Verificación | Ejecutar pruebas funcionales, de red, permisos y restauración | Tabla de resultados y evidencias de las pruebas |
| 14. Cierre | Actualizar documentación, registrar incidencias y preparar la defensa | Documentación final y repositorio actualizado |

## 7.2. Pruebas de infraestructura y red

| ID | Prueba | Resultado esperado |
|---|---|---|
| PT01 | Comprobar la IP fija interna del servidor | `SRV-HOTEL` conserva la dirección definida en `HOTEL-LAN` |
| PT02 | Comprobar conectividad entre servidor y equipos internos | `SRV-HOTEL`, `W10-RECEPCION` y `W10-DIRECCION` se comunican en `HOTEL-LAN` |
| PT03 | Consultar el DNS del dominio desde recepción y dirección | Ambos clientes resuelven el dominio mediante el DNS de `SRV-HOTEL` |
| PT04 | Consultar `reservas.hotelperales.test` desde los equipos internos | El nombre resuelve a la IP interna del servidor web |
| PT05 | Comprobar la unión al dominio de recepción y dirección | Los dos equipos aparecen en Active Directory y permiten iniciar sesión con usuarios de prueba |
| PT06 | Comprobar una directiva de grupo en ambos equipos internos | La configuración aplicada aparece en recepción y dirección, por ejemplo mediante `gpresult` |
| PT07 | Comprobar la red del cliente externo | `W10-CLIENTE` obtiene IP por NAT y tiene salida a Internet |
| PT08 | Comprobar que el cliente externo no pertenece al dominio ni alcanza `HOTEL-LAN` | El equipo no está unido a `hotelperales.test` y no puede acceder a DNS interno, SMB ni administración interna |
| PT09 | Abrir la URL temporal del túnel desde `W10-CLIENTE` | Se muestra la web pública de prueba desde otra red |
| PT10 | Intentar abrir la zona administrativa desde `W10-CLIENTE` | El acceso se bloquea o no se resuelve, al estar limitada a `HOTEL-LAN` |

## 7.3. Pruebas de aplicación y base de datos

| ID | Prueba | Resultado esperado |
|---|---|---|
| PA01 | Abrir la web pública desde el navegador de un equipo interno | Se muestra la página web alojada en IIS |
| PA02 | Abrir la web pública desde `W10-CLIENTE` mediante el túnel temporal | Se muestra la página pública mediante HTTPS |
| PA03 | Consultar habitaciones de ejemplo | Se muestran los registros almacenados en MariaDB |
| PA04 | Enviar una solicitud con datos ficticios desde la web pública | Se guarda una solicitud con estado pendiente |
| PA05 | Acceder a la zona administrativa sin iniciar sesión | El acceso se rechaza o redirige al inicio de sesión |
| PA06 | Iniciar sesión con una cuenta autorizada de la aplicación desde la red interna | Se permite acceder a la zona administrativa |
| PA07 | Cambiar el estado de una solicitud desde recepción | El cambio queda guardado en la base de datos |
| PA08 | Introducir datos no válidos en el formulario | La aplicación valida los campos y no almacena datos incorrectos |
| PA09 | Comprobar los permisos de la cuenta de MariaDB de la web | La cuenta puede operar sobre la base de datos de la aplicación, pero no administrar el servidor MariaDB |
| PA10 | Enviar una solicitud que incluya dos habitaciones para las mismas fechas | Se crea una fila en `reservas` y dos filas en `detalle_reservas`, vinculadas a la misma solicitud |
| PA11 | Intentar incluir dos veces la misma habitación en una solicitud | La base de datos impide duplicar la combinación de reserva y habitación |
| PA12 | Enviar el formulario sin seleccionar ninguna habitación | La aplicación no guarda la solicitud y solicita seleccionar al menos una habitación |
| PA13 | Comprobar la disponibilidad de todas las habitaciones seleccionadas antes de confirmar | La solicitud no se confirma si alguna de las habitaciones tiene una reserva confirmada que se solapa con las fechas solicitadas |

## 7.4. Pruebas de permisos y seguridad

| ID | Prueba | Resultado esperado |
|---|---|---|
| PS01 | Acceder a la carpeta compartida con un usuario de recepción | El acceso se permite solo a las carpetas autorizadas para recepción |
| PS02 | Acceder a la carpeta compartida con un usuario de dirección | El acceso se permite solo a las carpetas autorizadas para dirección |
| PS03 | Intentar acceder a una carpeta restringida con un usuario no autorizado | El acceso se deniega |
| PS04 | Iniciar sesión con un usuario estándar en recepción y dirección | Los usuarios no disponen de privilegios administrativos innecesarios |
| PS05 | Comprobar el bloqueo de sesión o la política aplicada | Se cumple la configuración de GPO definida en ambos equipos internos |
| PS06 | Revisar las reglas de Firewall de Windows | Solo están permitidos los servicios y ámbitos de red necesarios |
| PS07 | Revisar registros de IIS y Visor de eventos | Se registran accesos y eventos relevantes para la prueba |
| PS08 | Intentar acceder a SMB, DNS interno o administración desde `W10-CLIENTE` | El acceso queda bloqueado; el equipo externo solo utiliza la web pública |
| PS09 | Verificar el destino del túnel | `cloudflared` publica el sitio IIS público y no el sitio administrativo |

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
| PT02 | Pendiente | Pendiente | - | - |
| PT03 | Pendiente | Pendiente | - | - |
| PT05 | Pendiente | Pendiente | - | - |
| PT08 | Pendiente | Pendiente | - | - |
| PA02 | Pendiente | Pendiente | - | - |
| PA10 | Pendiente | Pendiente | - | - |
| PA11 | Pendiente | Pendiente | - | - |
| PA12 | Pendiente | Pendiente | - | - |
| PA13 | Pendiente | Pendiente | - | - |
| PS08 | Pendiente | Pendiente | - | - |
| PC03 | Pendiente | Pendiente | - | - |

Los resultados se completarán cuando las pruebas se hayan ejecutado realmente. No se marcará ninguna prueba como superada antes de disponer de la evidencia correspondiente.

## 7.7. Observación sobre el entorno de laboratorio

La documentación describe el diseño previsto. Las direcciones IP, los nombres de equipo y los servicios podrán ajustarse a la red real de las máquinas virtuales, manteniendo la coherencia entre `SRV-HOTEL`, los dos clientes internos y el DNS. `W10-RECEPCION` y `W10-DIRECCION` deberán utilizar Windows 10 Pro, Enterprise o Education para unirse al dominio. `W10-CLIENTE` permanecerá fuera del dominio y solo necesitará conexión a Internet y un navegador. Si alguna de las máquinas internas utiliza Windows 10 Home, será necesario sustituirla por una edición compatible antes de realizar la unión al dominio.
