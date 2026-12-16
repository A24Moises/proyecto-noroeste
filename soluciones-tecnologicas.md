# Soluciones tecnológicas para Noroeste Diseño S.L.

**Fecha de consulta:** 16 de diciembre de 2026

**Alcance:** comparación y propuesta; no incluye instalación ni configuración.

## 1. Contexto y criterios

La propuesta se basa en [la definición del proyecto](README.md) y [el análisis de requisitos](requisitos.md): 20 empleados en tres departamentos, 20 equipos Windows 11, aproximadamente 2 TB de información, un servidor físico de cinco años, un NAS de 4 TB, red Gigabit y fibra de 600 Mbps. El presupuesto máximo es de 8.000 euros y el plazo de ejecución, seis semanas. La empresa no tiene personal informático propio.

Se comparan alternativas para almacenamiento centralizado, gestión de identidades y permisos, copias de seguridad, acceso remoto y monitorización. Se priorizan la integración con Windows, el uso del hardware existente, la operación sencilla y los costes previsibles. Los precios de licencias y suscripciones pueden cambiar; las cifras publicadas en dólares no son una cotización en euros ni incluyen necesariamente impuestos.

## 2. Investigación y comparación

### 2.1 Almacenamiento centralizado de documentos

| Alternativa | Funciones y requisitos que cubre | Coste y licencia | Recursos y administración | Ventajas, inconvenientes y compatibilidad |
| --- | --- | --- | --- | --- |
| **Windows Server 2025 Standard (servicios de archivos SMB)** | Carpetas compartidas por SMB y permisos mediante grupos de Active Directory. Adecuado para centralizar los 2 TB y servir a los puestos Windows. | Licencia comercial por núcleos. Microsoft publica un MSRP de referencia de **1.176 USD** para Standard y exige CAL de Windows Server por usuario o dispositivo; para esta empresa se deben presupuestar 20 CAL de usuario o dispositivo, según el modelo que convenga. El precio local debe solicitarse a un distribuidor. | Servidor compatible, discos con capacidad útil suficiente y licencias. Administración con herramientas gráficas de Windows; complejidad baja-media para un administrador Windows. | Integración directa con Windows y AD, permisos granulares y operación conocida. Coste superior a una solución comunitaria y dependencia de un único servidor si no se diseña redundancia. Compatible con Windows 11; confirmar que las ediciones de los clientes y el hardware del servidor son aptos. |
| **TrueNAS Community Edition** | Almacenamiento NAS con SMB y OpenZFS; ofrece funciones de gestión de datos como snapshots y replicación. Satisface el acceso compartido desde equipos Windows y puede integrarse en una infraestructura de directorio. | Descarga comunitaria gratuita y de código abierto; soporte empresarial y appliances son opciones comerciales separadas. | Equipo compatible dedicado, discos y memoria suficientes para el uso previsto. La gestión web ayuda, pero el diseño de discos, ZFS, permisos y recuperación requiere conocimientos de almacenamiento. | Evita coste de licencia y ofrece protección de datos y flexibilidad. Añade una plataforma que administrar y no sustituye por sí sola el servicio de directorio. Windows accede por SMB. El servidor de cinco años no se debe reutilizar sin comprobar compatibilidad, discos y memoria. |

**Fuentes:** [Windows Server: precios y licenciamiento (Microsoft)](https://www.microsoft.com/en-us/windows-server/pricing), [TrueNAS Community Edition](https://www.truenas.com/truenas-community-edition/), [configuración del servicio SMB en TrueNAS](https://www.truenas.com/docs/scale/27/systemsettings/services/smbservice/).

### 2.2 Gestión de usuarios y permisos

| Alternativa | Funciones y requisitos que cubre | Coste y licencia | Recursos y administración | Ventajas, inconvenientes y compatibilidad |
| --- | --- | --- | --- | --- |
| **Active Directory Domain Services (AD DS), Windows Server** | Cuentas centralizadas, grupos por departamento/rol, autenticación de dominio y directivas de grupo. Los grupos pueden controlar el acceso a las carpetas compartidas. | Incluido como rol de Windows Server, pero sujeto a la licencia del servidor y a las CAL necesarias para acceder a él. | El servidor debe alojar AD DS y DNS; requiere configurar y documentar usuarios, grupos, directivas y permisos. Administración principalmente gráfica. | Integración más directa con equipos Windows y servicios SMB; menor fricción para una empresa sin experiencia Linux. Coste de licencias y dependencia del servidor. Los equipos Windows deben tener una edición que admita unión a dominio (por ejemplo, Pro o Enterprise); verificar las 20 licencias actuales. |
| **Samba como controlador de dominio de Active Directory** | Puede proporcionar un dominio AD compatible para gestionar cuentas y autenticar clientes Windows; permite organizar identidades y grupos sin comprar una licencia de servidor Windows. | Software libre y de código abierto; no hay cuota de licencia por usuario. El soporte profesional puede contratarse aparte. | Servidor Linux/Unix y administración de DNS, Kerberos y Samba. La puesta en marcha y resolución de incidencias exige experiencia Linux; las directivas de grupo no quedan habilitadas automáticamente al aprovisionar el dominio. | Reduce licencias, pero es más exigente de administrar y algunas capacidades/compatibilidades deben validarse frente a Windows Server. Los clientes Windows Pro/Enterprise pueden unirse al dominio. |

**Fuentes:** [Active Directory y unión de equipos a un dominio (Microsoft Learn)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/join-computer-to-domain), [Samba como controlador de dominio AD (SambaWiki)](https://wiki.samba.org/index.php/Setting_up_Samba_as_an_Active_Directory_Domain_Controller), [Samba: descripción del proyecto](https://www.samba.org/).

### 2.3 Copias de seguridad automatizadas

| Alternativa | Funciones y requisitos que cubre | Coste y licencia | Recursos y administración | Ventajas, inconvenientes y compatibilidad |
| --- | --- | --- | --- | --- |
| **UrBackup** | Copias de archivos e imágenes con servidor y clientes Windows/Linux; permite copias incrementales, programación, administración web y restauración de archivos o volúmenes. Puede cubrir los datos del servidor y, si se decide, los equipos cliente. | Software gratuito de código abierto bajo AGPLv3+; el almacenamiento, el hardware y la operación tienen coste. | Servidor de copias, clientes y destino con capacidad suficiente. Interfaz web relativamente sencilla; hay que fijar frecuencia, ventanas, retención, alertas y probar restauraciones. | Se ajusta a un entorno Windows de 20 equipos y no impone un límite de clientes en la página del proyecto. Requiere proteger el servidor y las credenciales de copias; un fallo o ransomware que afecte al NAS también podría afectar a los respaldos. Confirmar que el NAS admite el destino previsto y su capacidad útil. |
| **Veeam Backup & Replication Community Edition** | Copia y recuperación de cargas virtuales, servidores, estaciones de trabajo y NAS; ofrece consola central y opciones de recuperación y copias inmutables/off-site según el diseño. | Gratuito hasta 10 cargas de trabajo. Para superar el límite o recibir soporte se debe consultar una edición comercial; el almacenamiento no está incluido. | Servidor/repositorio de copias y almacenamiento independiente. Administración centralizada, pero requiere dimensionar, mantener y probar el repositorio. | Producto maduro y amplio en recuperación. El límite gratuito puede no cubrir los 20 puestos si se protegen individualmente; sí podría bastar si el alcance de protección se limita a un servidor de archivos que contiene los datos corporativos. Debe validarse el modelo de licenciamiento para el alcance final. |

**Fuentes:** [UrBackup: funciones, plataformas y licencia](https://www.urbackup.org/index.html?id=pricing), [manual de administración de UrBackup](https://www.urbackup.org/administration_manual.html), [Veeam Community Edition](https://www.veeam.com/products/free/backup-recovery).

### 2.4 Acceso remoto seguro

| Alternativa | Funciones y requisitos que cubre | Coste y licencia | Recursos y administración | Ventajas, inconvenientes y compatibilidad |
| --- | --- | --- | --- | --- |
| **OpenVPN Access Server** | VPN de acceso remoto, clientes para Windows y otras plataformas, control de acceso, gestión web, MFA TOTP e integración de autenticación con LDAP. Puede integrarse con AD DS para usuarios existentes. | Gratuito hasta 2 conexiones simultáneas. El plan Growth publica **7 USD por conexión al mes**; 20 conexiones simultáneas equivaldrían a **140 USD/mes o 1.680 USD/año**, antes de impuestos y conversión. | Instancia Linux física o virtual, gateway/firewall y configuración segura de acceso. La interfaz web simplifica altas, bajas y políticas, aunque requiere operación y actualizaciones. | Más sencillo de delegar y administrar que repartir claves manualmente; MFA y LDAP ayudan a cumplir RNF03. Implica una suscripción recurrente y dimensionar el servidor según concurrencia y uso. Compatible con los clientes Windows existentes. |
| **WireGuard** | Túneles VPN basados en claves públicas/privadas; clientes para Windows, macOS, Linux, iOS y Android. Permite acceder a la red corporativa desde fuera. | Software libre y gratuito; el gateway, hardware y administración sí tienen coste. | Gateway compatible (router/firewall o servidor) y configuración de cada par. Es ligero, pero altas, bajas, distribución de claves y restricciones de acceso requieren un proceso operativo claro. | Rápido y con poco consumo, sin cuota por usuario. El protocolo base no proporciona por sí solo un portal de usuarios, MFA ni integración de identidades; más trabajo manual para 20 empleados y riesgo de mantener claves activas al dar de baja a alguien. |

**Fuentes:** [OpenVPN Access Server: precios](https://openvpn.net/access-server/pricing/), [funciones, MFA e integración LDAP de Access Server](https://openvpn.net/as-docs/v3/access-server-features-overview/), [WireGuard](https://www.wireguard.com/).

### 2.5 Monitorización de sistemas y servicios

| Alternativa | Funciones y requisitos que cubre | Coste y licencia | Recursos y administración | Ventajas, inconvenientes y compatibilidad |
| --- | --- | --- | --- | --- |
| **Checkmk Community** | Monitorización de servidores y red mediante agentes e integraciones; vistas de estado y alertas por correo. La edición comunitaria declara más de 2.000 integraciones y cobertura adecuada para entornos pequeños (hasta aproximadamente 100 hosts). | Gratuito y de código abierto bajo GPLv2. El soporte profesional y algunas funciones avanzadas pertenecen a otras ediciones. | Una instancia de monitorización, preferiblemente en Linux, y agentes en los sistemas que se supervisen. Su enfoque de baja complejidad y despliegue guiado reduce la carga de operación. | Encaja por tamaño y no requiere licencia por host; se puede ampliar con nuevos equipos. Requiere aprender la consola, configurar notificaciones y mantener el servidor de monitorización. Tiene agente Windows. |
| **Zabbix** | Monitorización de infraestructura y servicios, métricas, eventos, paneles, alertas y agentes; admite descubrimiento y distintas formas de recogida. | Código abierto bajo AGPLv3 desde la versión 7.0; soporte y servicios profesionales disponibles con coste. | Servidor Linux/Unix, interfaz web, base de datos y agentes. Como referencia oficial, un despliegue pequeño de 1.000 métricas parte de 2 CPU y 8 GiB de memoria; el dimensionamiento real depende de métricas e históricos. | Muy flexible y escalable, pero la pila de servidor/base de datos y su ajuste añaden trabajo. Los agentes para Windows permiten supervisar los equipos existentes. |

**Fuentes:** [Checkmk Community](https://checkmk.com/product/checkmk-community), [agente Checkmk (incluye Windows)](https://checkmk.com/integrations/checkmk_agent), [funciones de Zabbix](https://www.zabbix.com/features), [requisitos de instalación de Zabbix](https://www.zabbix.com/documentation/current/en/manual/installation/requirements), [licencia de Zabbix](https://www.zabbix.com/license).

## 3. Selección y justificación

| Ámbito | Selección | Motivo y condiciones |
| --- | --- | --- |
| Almacenamiento | **Windows Server 2025 Standard, servicio de archivos SMB** | La gestión de permisos por grupos se integra directamente con AD DS y los equipos Windows. Es la alternativa más sencilla de administrar para este contexto. Reutilizar el servidor solo tras validar CPU, memoria, discos, garantía/soporte y capacidad útil; presupuestar licencia y CAL. |
| Usuarios y permisos | **AD DS en Windows Server** | Cubre cuentas para 20 personas, grupos por departamento/rol y permisos en carpetas mediante una plataforma común con el almacenamiento. Antes de decidir, confirmar que los equipos Windows 11 tienen edición Pro/Enterprise o presupuestar su actualización. |
| Copias de seguridad | **UrBackup, con destino en el NAS existente si supera las comprobaciones** | Es gratuito, compatible con clientes Windows y permite automatizar copias y restauraciones sin limitar el número de clientes. Se priorizarán los datos del servidor centralizado. El NAS de 4 TB debe revisarse: 4 TB nominales no equivalen a capacidad útil, y el espacio disponible dependerá de RAID, formato y retención. Si no alcanza para los datos y el historial de copias, habrá que ampliar almacenamiento o contratar un destino adicional. |
| Acceso remoto | **OpenVPN Access Server** | La consola, MFA y autenticación LDAP reducen la gestión manual de usuarios. Debe obtenerse el número de conexiones simultáneas real y una cotización local antes de cerrar el presupuesto. La estimación para 20 conexiones es una referencia de tarifa pública, no un coste total del proyecto. |
| Monitorización | **Checkmk Community** | La edición comunitaria es suficiente para supervisar un entorno pequeño, tiene agente Windows y no exige licencia por equipo. Requiere asignar recursos a una instancia Linux y configurar alertas dirigidas a una persona responsable. |

### Condiciones de viabilidad antes de ejecutar

1. **Hardware y capacidad:** inventariar procesador, memoria, discos, RAID, salud, espacio útil y soporte del servidor y del NAS. No se conoce el modelo ni la capacidad útil del NAS; no se puede afirmar todavía que soporte los datos y el historial de copias.
2. **Presupuesto:** solicitar precios españoles/europeos de Windows Server y 20 CAL, determinar qué costes de hardware son necesarios y sumar la suscripción anual de OpenVPN según conexiones simultáneas. Confirmar que la suma se mantiene dentro del tope de 8.000 euros.
3. **Retención y recuperación:** acordar cuánto tiempo conservar copias, pérdida máxima de datos aceptable y tiempo máximo de recuperación. Son datos pendientes en los requisitos; definirlos antes de dimensionar repositorio y programación.
4. **Resiliencia:** el NAS local separado del servidor mejora la recuperación ante fallo de un equipo, pero no protege por sí solo ante robo, incendio, ransomware o un incidente que afecte a ambos. Valorar una copia desconectada o externa dentro del presupuesto y probar restauraciones periódicamente.
5. **Especificaciones de los equipos:** confirmar la edición Windows 11 y que el hardware admite el dominio, revisar el modelo de router/firewall para publicar la VPN de forma segura, y comprobar que la conexión de 600 Mbps y el servidor soportan la concurrencia VPN esperada.
6. **Operación:** al no existir equipo informático interno, asignar quién recibirá alertas, aplicará actualizaciones, gestionará altas/bajas y ejecutará pruebas de restauración. El software sin coste no elimina el coste de operación o soporte.

## 4. Propuesta tecnológica global e integración

| Tecnología seleccionada | Finalidad | Requisitos que satisface |
| --- | --- | --- |
| Windows Server SMB | Repositorio compartido de documentos, organizado en carpetas y grupos de acceso. | RF01, RNF01 |
| Windows Server AD DS | Cuentas, grupos y autenticación centralizados para usuarios y equipos. | RF02, RF03, RNF02, RNF03 |
| UrBackup + NAS (sujeto a capacidad) | Automatizar copias y permitir restaurar archivos o sistemas. | RF04 |
| OpenVPN Access Server | Acceso remoto cifrado, MFA y control de acceso a recursos internos. | RF05, RNF03 |
| Checkmk Community | Supervisar disponibilidad de servidores/servicios y enviar alertas. | RF06 |
| Documentación de procedimientos | Registrar arquitectura, permisos, operación, respuesta a alertas y pruebas de restauración. | RF07 |

Las soluciones pueden integrarse en una misma infraestructura. AD DS proporciona las cuentas y grupos utilizados para acceder a las carpetas SMB; OpenVPN Access Server puede autenticar contra AD por LDAP y limitar el acceso a la red interna; los empleados conectados por VPN usan las mismas carpetas compartidas. UrBackup protege los datos centralizados y Checkmk supervisa los servidores y servicios con agentes.

La arquitectura es compatible conceptualmente con los recursos existentes, pero depende de verificaciones físicas y de licencia. Concentrar varios roles en el servidor de cinco años puede crear un punto único de fallo y afectar al rendimiento; antes de alojar ahí servicios adicionales, se debe validar su capacidad. La configuración final de permisos, ventanas de copia, retención, alertas y recuperación se concretará en las tareas de ejecución posteriores.