# Soluciones tecnológicas

Propuesta para Noroeste Diseño S.L.: 20 empleados, equipos Windows 11, 2 TB de datos, servidor de cinco años, NAS de 4 TB, presupuesto máximo de 8.000 € y plazo de seis semanas. Se comparan alternativas para los requisitos de [proyecto](README.md) y [requisitos](requisitos.md). No se incluyen instalaciones.

## Comparación de alternativas

### Almacenamiento centralizado

| Alternativa | Funciones y requisitos | Coste, recursos y administración | Ventajas, inconvenientes y compatibilidad |
| --- | --- | --- | --- |
| [Windows Server SMB](https://www.microsoft.com/en-us/windows-server/pricing) | Carpetas compartidas y permisos para RF01. | Licencia por núcleos y 20 CAL; requiere servidor y discos. Administración gráfica, dificultad baja-media. | Integración directa con Windows y AD; coste de licencia. Comprobar hardware y edición de Windows. |
| [TrueNAS Community](https://www.truenas.com/truenas-community-edition/) | Almacenamiento SMB y snapshots para RF01. | Software gratuito; requiere equipo y discos compatibles. Administración web, dificultad media-alta. | Evita licencias y ofrece flexibilidad; requiere más conocimientos de almacenamiento. Acceso SMB desde Windows. |

### Gestión de usuarios y permisos

| Alternativa | Funciones y requisitos | Coste, recursos y administración | Ventajas, inconvenientes y compatibilidad |
| --- | --- | --- | --- |
| [Active Directory (AD DS)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/join-computer-to-domain) | Cuentas, grupos y permisos por departamento para RF02 y RF03. | Rol de Windows Server; requiere servidor y CAL. Administración gráfica, dificultad media. | Integración nativa con Windows y SMB; confirmar licencias y que los equipos permiten unirse a dominio (Pro/Enterprise). |
| [Samba AD](https://wiki.samba.org/index.php/Setting_up_Samba_as_an_Active_Directory_Domain_Controller) | Dominio, cuentas y grupos para RF02 y RF03. | Gratuito; requiere servidor Linux y conocimientos especializados. | Reduce licencias, pero es más complejo; las directivas de grupo no se habilitan automáticamente. Compatible con clientes Windows. |

### Copias de seguridad

| Alternativa | Funciones y requisitos | Coste, recursos y administración | Ventajas, inconvenientes y compatibilidad |
| --- | --- | --- | --- |
| [UrBackup](https://www.urbackup.org/index.html?id=pricing) | Copias programadas e incrementales y restauración para RF04. | Gratuito (AGPLv3+); requiere servidor, clientes y almacenamiento. Administración web, dificultad baja-media. | Compatible con Windows y sin límite de clientes; confirmar capacidad y uso del NAS. |
| [Veeam Community Edition](https://www.veeam.com/products/free/backup-recovery) | Copias y recuperación de servidores y equipos para RF04. | Gratuito hasta 10 cargas de trabajo; requiere servidor de copias y repositorio. Administración central, dificultad media. | Buenas opciones de recuperación; el límite puede ser insuficiente si se protegen los 20 equipos por separado. |

### Acceso remoto seguro

| Alternativa | Funciones y requisitos | Coste, recursos y administración | Ventajas, inconvenientes y compatibilidad |
| --- | --- | --- | --- |
| [OpenVPN Access Server](https://openvpn.net/as-docs/v3/access-server-features-overview/) | VPN, MFA e integración LDAP para RF05 y RNF03. | Gratis hasta 2 conexiones; después, precio publicado de 7 USD por conexión/mes. Requiere servidor Linux y administración media. | Gestión de usuarios y MFA; coste recurrente. 20 conexiones simultáneas serían 1.680 USD/año, antes de impuestos. Cliente Windows disponible. |
| [WireGuard](https://www.wireguard.com/) | VPN para acceso remoto seguro, RF05 y RNF03. | Gratuito; requiere gateway compatible y configuración de claves. Administración media-alta. | Ligero y sin cuota; no incluye por sí solo portal de usuarios ni MFA. Compatible con Windows. |

### Monitorización

| Alternativa | Funciones y requisitos | Coste, recursos y administración | Ventajas, inconvenientes y compatibilidad |
| --- | --- | --- | --- |
| [Checkmk Community](https://checkmk.com/product/checkmk-community) | Supervisión de sistemas y alertas para RF06; dispone de agente Windows. | Gratuito (GPLv2); requiere una instancia Linux. Administración baja-media. | Adecuado para entornos pequeños; soporte comunitario. |
| [Zabbix](https://www.zabbix.com/features) | Métricas, alertas y agentes para RF06. | Gratuito (AGPLv3); requiere servidor Linux, base de datos y configuración. Administración media-alta. | Flexible y ampliable, pero requiere más recursos y conocimientos. Compatible con Windows mediante agentes. |

## Selección y propuesta global

| Ámbito | Tecnología seleccionada y finalidad | Requisitos |
| --- | --- | --- |
| Almacenamiento | **Windows Server SMB:** compartir documentos con permisos por grupos; integrado con AD. | RF01, RNF01 |
| Usuarios y permisos | **AD DS:** gestionar cuentas y grupos de los tres departamentos. | RF02, RF03, RNF02, RNF03 |
| Copias | **UrBackup + NAS:** automatizar copias diarias y restauraciones, si el NAS tiene capacidad suficiente. | RF04 |
| Acceso remoto | **OpenVPN Access Server:** VPN con MFA e integración con AD; confirmar coste según conexiones simultáneas. | RF05, RNF03 |
| Monitorización | **Checkmk Community:** supervisar equipos/servicios y enviar alertas. | RF06 |

AD DS puede gestionar los permisos de las carpetas SMB y autenticar usuarios de la VPN mediante LDAP. UrBackup protegería los datos centralizados y Checkmk supervisaría los servicios. Las soluciones pueden integrarse, pero el servidor existente debe tener recursos suficientes.

## Comprobaciones antes de ejecutar

- Validar hardware, discos y capacidad útil del servidor y del NAS. Los 4 TB nominales del NAS no garantizan espacio suficiente para 2 TB de datos y su retención.
- Confirmar edición de Windows, coste de licencia y CAL, número de conexiones VPN y que el presupuesto total no supere 8.000 €.
- Acordar retención de copias y tiempos de recuperación; valorar una copia externa o desconectada y probar restauraciones.
