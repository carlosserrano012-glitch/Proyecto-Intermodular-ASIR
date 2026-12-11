# 5. Matriz de trazabilidad

La matriz de trazabilidad permite relacionar los requisitos definidos para el proyecto con los diferentes módulos de 2.º de ASIR que intervienen en su desarrollo.

| ID | Descripción | Tipo | ASGBD | ASO | IAW | Red | Seguridad |
|---|---|---|---|---|---|---|---|
| RF01 | Registrar clientes de prueba | Funcional | ✓ | - | ✓ | - | ✓ |
| RF02 | Consultar y modificar clientes | Funcional | ✓ | - | ✓ | - | ✓ |
| RF03 | Registrar y modificar habitaciones | Funcional | ✓ | - | ✓ | - | - |
| RF04 | Consultar disponibilidad de una o varias habitaciones | Funcional | ✓ | - | ✓ | ✓ | - |
| RF05 | Enviar solicitudes de reserva con una o varias habitaciones | Funcional | ✓ | - | ✓ | ✓ | ✓ |
| RF06 | Consultar solicitudes y actualizar sus estados | Funcional | ✓ | - | ✓ | ✓ | ✓ |
| RF07 | Almacenar clientes, habitaciones, reservas, detalles y usuarios web en MariaDB | Funcional | ✓ | ✓ | ✓ | - | ✓ |
| RF08 | Disponer de plataforma web accesible desde navegador | Funcional | - | ✓ | ✓ | ✓ | ✓ |
| RF09 | Disponer de zona de administración interna protegida | Funcional | ✓ | ✓ | ✓ | ✓ | ✓ |
| RF10 | Realizar copias de seguridad y restauración | Funcional | ✓ | ✓ | - | - | ✓ |
| RF11 | Administrar usuarios, grupos y equipos con AD | Funcional | - | ✓ | - | ✓ | ✓ |
| RF12 | Unir el único puesto interno Windows 10 al dominio y probar cuentas de personal | Funcional | - | ✓ | - | ✓ | ✓ |
| RF13 | Acceder a carpeta compartida con permisos por grupos | Funcional | - | ✓ | - | ✓ | ✓ |
| RF14 | Consultar registros de acceso y eventos | Funcional | - | ✓ | - | - | ✓ |
| RF15 | Acceder a la web pública desde el cliente de pruebas | Funcional | - | - | ✓ | ✓ | ✓ |
| RF16 | Incluir varias habitaciones en una misma solicitud | Funcional | ✓ | - | ✓ | - | - |
| RF17 | Aplicar permisos diferentes a los roles recepción y dirección de `usuarios_web` | Funcional | ✓ | - | ✓ | - | ✓ |
| RNF01 | Utilizar tres máquinas virtuales: servidor, puesto de trabajo y cliente de pruebas | No funcional | - | ✓ | - | ✓ | - |
| RNF02 | Instalar los servicios directamente en Windows Server | No funcional | - | ✓ | ✓ | ✓ | ✓ |
| RNF03 | Acceder a la plataforma desde un navegador | No funcional | - | - | ✓ | ✓ | ✓ |
| RNF04 | Proteger la información mediante medidas de seguridad | No funcional | ✓ | ✓ | ✓ | - | ✓ |
| RNF05 | Permitir mantenimiento y configuración documentados | No funcional | - | ✓ | ✓ | ✓ | ✓ |
| RNF06 | Disponer de copias de seguridad y pruebas de restauración | No funcional | ✓ | ✓ | - | - | ✓ |
| RNF07 | Mantener la documentación mediante control de versiones | No funcional | - | ✓ | ✓ | - | ✓ |
| RNF08 | Utilizar datos ficticios en las pruebas | No funcional | ✓ | - | ✓ | - | ✓ |
| RNF09 | Mantener una sola LAN interna para el trabajo y al cliente externo fuera de ella | No funcional | - | ✓ | - | ✓ | ✓ |
| RNF10 | Publicar temporalmente solo la web pública | No funcional | - | ✓ | ✓ | ✓ | ✓ |
| RN01 | Conectar servidor y puesto interno a la única red HOTEL-LAN; cliente externo mediante NAT independiente | Red | - | ✓ | - | ✓ | ✓ |
| RN02 | Configurar IP fija en las interfaces internas del servidor | Red | - | ✓ | - | ✓ | - |
| RN03 | Configurar DNS interno para el puesto; DNS externo proporcionado por el NAT independiente al cliente | Red | - | ✓ | - | ✓ | ✓ |
| RN04 | Resolver el dominio y el nombre interno de la web | Red | - | ✓ | ✓ | ✓ | - |
| RN05 | Limitar los puertos a los servicios necesarios | Red | - | ✓ | ✓ | ✓ | ✓ |
| RN06 | Instalar, autorizar y configurar un único ámbito DHCP para HOTEL-LAN | Red | - | ✓ | - | ✓ | ✓ |
| RN07 | Probar conectividad y resolución de nombres | Red | - | ✓ | ✓ | ✓ | ✓ |
| RN08 | Mantener el cliente externo fuera del dominio y de HOTEL-LAN; acceder a la web mediante HTTPS público | Red | - | ✓ | - | ✓ | ✓ |
| RN09 | Proporcionar conectividad WAN al servidor para Internet y el túnel de Cloudflare | Red | - | ✓ | - | ✓ | ✓ |
| RN10 | Proporcionar salida a Internet mediante RRAS/NAT desde HOTEL-LAN al puesto de trabajo | Red | - | ✓ | - | ✓ | ✓ |
| RN11 | Publicar solo la web pública mediante el túnel HTTPS; no exponer servicios internos | Red | - | ✓ | ✓ | ✓ | ✓ |
| RS01 | Aplicar permisos mínimos necesarios | Seguridad | ✓ | ✓ | ✓ | - | ✓ |
| RS02 | Separar cuentas administrativas y cotidianas | Seguridad | - | ✓ | - | - | ✓ |
| RS03 | Aplicar políticas de contraseñas y bloqueo | Seguridad | - | ✓ | - | - | ✓ |
| RS04 | Limitar conexiones mediante Firewall de Windows | Seguridad | - | ✓ | - | ✓ | ✓ |
| RS05 | Mantener protección antimalware y actualizaciones | Seguridad | - | ✓ | - | - | ✓ |
| RS06 | Proteger la administración web y limitarla a la red interna | Seguridad | ✓ | - | ✓ | ✓ | ✓ |
| RS07 | Validar datos y utilizar consultas preparadas | Seguridad | ✓ | - | ✓ | - | ✓ |
| RS08 | Limitar los permisos de la cuenta MariaDB de la web | Seguridad | ✓ | ✓ | ✓ | - | ✓ |
| RS09 | Verificar copias y restauración | Seguridad | ✓ | ✓ | - | - | ✓ |
| RS10 | Evitar publicar credenciales o datos reales | Seguridad | ✓ | ✓ | ✓ | - | ✓ |
| RS11 | No publicar servicios internos mediante el túnel | Seguridad | - | ✓ | ✓ | ✓ | ✓ |
| RS12 | Mantener W10-CLIENTE fuera del dominio y acceder solo a la web pública mediante HTTPS | Seguridad | - | ✓ | - | ✓ | ✓ |
| RS13 | Permitir DHCP e Internet al cliente, bloquear los servicios no necesarios del servidor y el tráfico entre las dos LAN en ambos sentidos | Seguridad | - | ✓ | - | ✓ | ✓ |
