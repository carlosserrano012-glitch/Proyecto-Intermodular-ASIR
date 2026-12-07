# 7. Plan de implementación y pruebas

## 7.1. Secuencia de implementación

La implementación se realizará de forma progresiva. Cada fase deberá probarse antes de continuar con la siguiente.

| Fase | Tareas principales | Evidencia que se conservará |
|---|---|---|
| 1. Preparación | Comprobar recursos del equipo, crear o revisar las dos máquinas virtuales y configurar la red | Capturas de configuración de las máquinas y del adaptador de red |
| 2. Servidor | Renombrar Windows Server, configurar IP fija e instalar actualizaciones disponibles | Capturas de nombre, IP y estado del sistema |
| 3. Dominio y DNS | Instalar AD DS y DNS, crear `hotelperales.test` y comprobar la zona DNS | Capturas de Administrador del servidor, Usuarios y equipos de AD y DNS |
| 4. Usuarios y políticas | Crear OU, grupos y usuarios ficticios; configurar GPO básicas | Capturas de estructura, grupos y configuración de directivas |
| 5. Cliente | Configurar el DNS del cliente, unir Windows 10 Pro al dominio y probar inicio de sesión | Captura de pertenencia al dominio y sesión con usuario de prueba |
| 6. Servicios web y BD | Instalar IIS, PHP y MariaDB; crear la base de datos y comprobar la conexión | Capturas de IIS, página de prueba y tablas de MariaDB |
| 7. Aplicación | Crear las páginas pública y administrativa y conectarlas con la base de datos | Pruebas de formulario, alta, consulta y cambio de estado |
| 8. Recursos compartidos | Crear la carpeta SMB y aplicar permisos por grupos | Pruebas de acceso permitido y denegado desde el cliente |
| 9. Seguridad | Configurar firewall, Defender, GPO y HTTPS de laboratorio si procede | Capturas de reglas, directivas y acceso HTTPS |
| 10. Copias | Programar el volcado de MariaDB y las copias de archivos | Registro de ejecución y archivos de respaldo generados |
| 11. Verificación | Ejecutar pruebas funcionales, de red, permisos y restauración | Tabla de resultados y evidencias de las pruebas |
| 12. Cierre | Actualizar documentación, registrar incidencias y preparar la defensa | Documentación final y repositorio actualizado |

## 7.2. Pruebas de infraestructura y red

| ID | Prueba | Resultado esperado |
|---|---|---|
| PT01 | Comprobar la IP fija del servidor | El servidor conserva la dirección definida en el diseño |
| PT02 | Comprobar conectividad entre servidor y cliente | Ambos equipos se comunican en la red de laboratorio |
| PT03 | Consultar el DNS del dominio desde el cliente | El cliente resuelve el nombre del dominio mediante el DNS del servidor |
| PT04 | Consultar `reservas.hotelperales.test` desde el cliente | El nombre resuelve a la IP del servidor web |
| PT05 | Comprobar la unión al dominio | Windows 10 aparece como equipo del dominio y permite iniciar sesión con un usuario de prueba |
| PT06 | Comprobar una directiva de grupo | La configuración aplicada aparece en el cliente, por ejemplo mediante `gpresult` |
| PT07 (opcional) | Abrir la URL temporal del túnel desde otra red | Se muestra únicamente la web de prueba; no quedan publicados servicios internos |

## 7.3. Pruebas de aplicación y base de datos

| ID | Prueba | Resultado esperado |
|---|---|---|
| PA01 | Abrir la web desde el navegador del cliente | Se muestra la página web alojada en IIS |
| PA02 | Consultar habitaciones de ejemplo | Se muestran los registros almacenados en MariaDB |
| PA03 | Enviar una solicitud con datos ficticios | Se guarda una solicitud con estado pendiente |
| PA04 | Acceder a la zona administrativa sin iniciar sesión | El acceso se rechaza o redirige al inicio de sesión |
| PA05 | Iniciar sesión con una cuenta autorizada de la aplicación | Se permite acceder a la zona administrativa |
| PA06 | Cambiar el estado de una solicitud | El cambio queda guardado en la base de datos |
| PA07 | Introducir datos no válidos en el formulario | La aplicación valida los campos y no almacena datos incorrectos |
| PA08 | Comprobar los permisos de la cuenta de MariaDB de la web | La cuenta puede operar sobre la base de datos de la aplicación, pero no administrar el servidor MariaDB |

## 7.4. Pruebas de permisos y seguridad

| ID | Prueba | Resultado esperado |
|---|---|---|
| PS01 | Acceder a la carpeta compartida con un usuario de recepción | El acceso se permite solo a las carpetas autorizadas |
| PS02 | Intentar acceder a una carpeta restringida | El acceso se deniega al usuario no autorizado |
| PS03 | Iniciar sesión con un usuario estándar | El usuario no dispone de privilegios administrativos innecesarios |
| PS04 | Comprobar el bloqueo de sesión o la política aplicada | Se cumple la configuración de GPO definida |
| PS05 | Revisar las reglas de Firewall de Windows | Solo están permitidos los servicios y ámbitos de red necesarios |
| PS06 | Revisar registros de IIS y Visor de eventos | Se registran accesos y eventos relevantes para la prueba |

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
| PA01 | Pendiente | Pendiente | - | - |
| PA03 | Pendiente | Pendiente | - | - |
| PS01 | Pendiente | Pendiente | - | - |
| PC03 | Pendiente | Pendiente | - | - |

Los resultados se completarán cuando las pruebas se hayan ejecutado realmente. No se marcará ninguna prueba como superada antes de disponer de la evidencia correspondiente.

## 7.7. Observación sobre el entorno de laboratorio

La documentación describe el diseño previsto. Las direcciones IP, los nombres de equipo y los servicios podrán ajustarse a la red real de las máquinas virtuales, manteniendo la coherencia entre el servidor, el cliente y el DNS. Si la máquina cliente disponible es Windows 10 Home, será necesario sustituirla por Windows 10 Pro/Education/Enterprise o por una edición compatible antes de realizar la unión al dominio.
