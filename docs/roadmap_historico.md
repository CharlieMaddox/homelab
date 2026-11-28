# Roadmap e histórico técnico --- MDXLAB

> Documento breve de evolución, incidencias y mejoras pendientes. El estado funcional vigente se mantiene en `arquitectura_activa.md`.

## 1. Roadmap actual

| # | Mejora | Estado | Objetivo |
|---:|---|---|---|
| 0 | FileBrowser Quantum | ✅ Completado | Sustituir Filebrowser por una alternativa más completa |
| 1 | Homarr | ✅ Completado | Dashboard central del homelab |
| 2 | Vaultwarden | ✅ Completado | Gestor de contraseñas self-hosted con correo funcional |
| 3 | Stalwart / correo central | 🟡 Base funcional | Centralizar SMTP y salida mediante Brevo |
| 4 | Uptime Kuma | ✅ Completado | Monitorear disponibilidad de servicios |
| 5 | Hardening / seguridad | ⏳ Pendiente | Revisar SSH, firewall, Docker, NPM/Cloudflare, usuarios y permisos |
| 6 | Monitorización de hardware | ⏳ Pendiente | CPU, RAM, temperaturas, SMART, almacenamiento y red |
| 7 | Evaluar servicios anteriores | ⏳ Pendiente | Jellyfin ya está incorporado; queda revisar Jellyseerr, Sonarr, Transmission, Kavita, Calibre, Firefly III y otros; Wallos se mantiene activo |
| 8 | Backups | ⏳ Pendiente | Diseñar estrategia de respaldo, retención y restauración |

### Referencias de seguimiento en `tudo`

Las referencias combinan el nombre o archivo de la lista de `tudo` con el UUID de la tarea o subtarea. `tudo` no utiliza un UUID independiente para cada lista. Un bloque puede incluir varias referencias cuando sus actividades están distribuidas en distintas listas. Las referencias de mantenimiento no reabren un bloque histórico ya completado; solo las tareas explícitamente vinculadas al alcance del bloque determinan su cierre.

| Bloque | Tipo | Lista en `tudo` | UUID de tarea o subtarea |
|---:|---|---|---|
| 0 — FileBrowser Quantum | Mantenimiento | `docker-updates.json` | `d19e0791-126c-48e3-bf63-9bd80bd7b3ee` |
| 1 — Homarr | Mantenimiento | `docker-updates.json` | `6256e1ed-6187-429a-854d-1dded003ff10` |
| 2 — Vaultwarden | Mantenimiento | `docker-updates.json` | `0aa1bf62-2cd9-4b79-abba-61e844e43916` |
| 3 — Stalwart / correo central | Mantenimiento | `docker-updates.json` | `8f2b84e5-3e65-493a-a9e8-159fe5ba5c11` |
| 4 — Uptime Kuma | Operación | `operacion-homelab-mdxlab.json` | tarea `bfe15a40-8116-41ac-8f25-49cee18ea42f`; subtarea `4bf06697-298a-46fa-8421-8fbf0cfbc19d` |
| 5 — Hardening / seguridad | Cierre del bloque | `hardening-estabilidad-homelab-mdxlab.json` | `bc3e27b1-f45c-4d31-87ad-5a1494c31206` |
| 6 — Monitorización de hardware | Cierre del bloque | Pendiente de lista específica | Crear referencia antes de iniciar el bloque |
| 7 — Evaluar servicios anteriores | Cierre del bloque | Pendiente de lista específica | Crear referencia antes de iniciar el bloque |
| 8 — Backups | Cierre del bloque | `hardening-estabilidad-homelab-mdxlab.json` | `601d05e7-6ae7-43bd-9ccf-32c7b31b1eea` |

El estado de cada bloque se mantiene pendiente mientras exista alguna tarea o subtarea vinculada sin finalizar. Solo se marcará como completado después de cerrar todas las referencias aplicables y validar el resultado.

---

## 2. Mejoras identificadas

### Correo

| Mejora | Estado | Nota |
|---|---|---|
| Certificado TLS válido para Stalwart | Completado | Certificado dedicado de Let’s Encrypt para `mail.mdxlab.dev`, emitido mediante DNS-01 con Cloudflare |
| Deliverability hacia Microsoft | Pendiente | Los mensajes llegan a No deseado pese a SPF/DKIM/DMARC/CompAuth en PASS |
| Tracking de Brevo | Evaluar | Brevo reescribe enlaces mediante su infraestructura de click tracking |
| Nextcloud → Stalwart | Pendiente | Centralizar su correo saliente |
| Immich → Stalwart | Pendiente | Centralizar su correo saliente si se requiere |
| Otros servicios → Stalwart | Pendiente | Incorporar conforme necesiten correo |
| MX directo en Stalwart | Futuro / opcional | Actualmente la recepción pública permanece en Cloudflare Email Routing |

### Infraestructura y hardware

| Mejora | Estado |
|---|---|
| Switch Gigabit administrable | Pendiente |
| Router MikroTik | Pendiente |
| Access Point / mejora Wi-Fi | Pendiente |
| VLAN para servidores, clientes, IoT e invitados | Pendiente |
| HDD dedicado para backups | Pendiente |
| UPS | Pendiente |
| Revisar SSD adicional de ~500 GB | Pendiente |
| Evaluar Raspberry Pi / mini-PC / ThinkCentre para futuras funciones | Pendiente |

### Red y perímetro

| Mejora | Estado | Referencia |
|---|---|---|
| Revisión de redirecciones, UPnP y administración WAN | Completado | `hardening-estabilidad-homelab-mdxlab.json`; tarea `0bfb599b-1d92-4529-97d3-fdc2c516fb26` |
| Eventos WAN y decisión sobre sustitución de red | Completado; implementación futura | El registro WAN estaba deshabilitado; se decidió posponer la sustitución del router, switch y cableado |

### Monitorización de servicios

| Mejora | Estado | Nota |
|---|---|---|
| Actualizar monitores de Uptime Kuma | Completado | Todos los monitores activos en verde. Immich y Nextcloud se comprueban mediante monitores separados por las rutas pública y LAN; las demás interfaces web se comprueban por LAN. MariaDB conserva su monitor y Jellyfin está desplegado sin monitor activo, por lo que su monitor heredado permanece pausado. |

---

## 3. Registro histórico

### 2026-08 — FileBrowser Quantum

**Cambio:** Se sustituyó el Filebrowser anterior por FileBrowser Quantum.

**Resultado:** Servicio operativo en LAN mediante `fl.mdxlab.dev`, con persistencia en el HDD del homelab y soporte multimedia mediante FFmpeg/FFprobe.

### 2026-08 — Homarr

**Cambio:** Se incorporó Homarr como dashboard central del homelab.

**Resultado:** Operativo en `hr.mdxlab.dev`, solo LAN, con integración Docker y persistencia dedicada.

### 2026-08 — Vaultwarden

**Cambio:** Se desplegó Vaultwarden, se cerró el registro público, se habilitó el panel administrativo y posteriormente se integró con Stalwart para correo.

**Resultado:** Operativo en `vw.mdxlab.dev`. Se verificaron tanto el Test SMTP como una invitación real de usuario.

### 2026-09 — Uptime Kuma

**Cambio:** Se actualizó Uptime Kuma de `1.23.17` a `2.5.3`, se habilitó su acceso LAN mediante `uk.mdxlab.dev` y se integró con Homarr.

**Resultado:** Servicio operativo con alertas de Telegram verificadas y monitores actualizados para los servicios actuales del homelab.

### 2026-10 — Resolución DNS de Pi-hole desde Uptime Kuma

**Problema:** El monitor web de Pi-hole fallaba porque el contenedor no resolvía `pi.hole`; Docker reenviaba las consultas a DNS públicos, aunque el servidor tenía Pi-hole como DNS.

**Resolución:** Se recreó únicamente el contenedor de Uptime Kuma, sin añadir un DNS explícito al Compose.

**Resultado:** Resolución de `pi.hole` a `192.168.0.102` verificada y monitor HTTP operativo mediante el nombre local.

### 2026-10 — Monitores LAN de Immich y Nextcloud

**Cambio:** Se añadieron monitores LAN para Immich (`mi.mdxlab.dev`) y Nextcloud (`cd.mdxlab.dev`), manteniendo los monitores de sus rutas públicas.

**Resultado:** Uptime Kuma distingue entre la disponibilidad interna de cada servicio y la disponibilidad de sus rutas públicas mediante Cloudflare Tunnel.

### 2026-10 — TLS SMTP de Vaultwarden y Stalwart

**Cambio:** Stalwart empezó a gestionar automáticamente un certificado Let’s Encrypt para `mail.mdxlab.dev` mediante DNS-01 con Cloudflare; Vaultwarden pasó a usar ese hostname por SMTP `465`.

**Resultado:** TLS validado con `Verify return code: 0 (ok)` y prueba SMTP de Vaultwarden completada. Se retiraron las excepciones para certificados y hostnames inválidos.

### 2026-10 — Integración de Wallos

**Cambio:** Wallos se mantuvo como servicio activo en `wl.mdxlab.dev` y se incorporó a Nginx Proxy Manager, Uptime Kuma y Homarr.

**Resultado:** Acceso LAN por HTTPS y monitor HTTP operativo en verde.

### 2026-10 — Acceso HTTPS a Pi-hole

**Cambio:** Se añadió `pihole.mdxlab.dev` como acceso LAN al WebUI de Pi-hole mediante Nginx Proxy Manager.

**Resultado:** Nginx Proxy Manager termina TLS en `443` con el certificado wildcard y reenvía por HTTP a Pi-hole en `192.168.0.102:80`.

### 2026-10 — Recuperación del Query Log de Pi-hole

**Problema:** El Query Log devolvía `Requested cursor is invalid`; FTL no podía inicializar correctamente la base histórica por una migración incompleta de `pihole-FTL.db`.

**Resolución:** Se detuvo FTL, se conservaron la base antigua y su journal como respaldo, y FTL creó una base histórica nueva al iniciar. El Query Log volvió a funcionar.

### 2026-10 — Intermitencias del Cloudflare Tunnel

**Problema:** Uptime Kuma registró timeouts, respuestas `502` y desconexiones simultáneas en los monitores públicos de Nextcloud e Immich.

**Diagnóstico y resolución:** Los logs de `cloudflared` coincidieron con fallos de actividad y reconexiones QUIC. Se forzó HTTP/2 sobre TCP para la conexión del túnel, sin modificar los servicios de origen.

**Resultado:** Las rutas se registraron correctamente mediante HTTP/2 y no se han repetido las intermitencias observadas.

### 2026-08 — Infraestructura de correo Stalwart + Brevo

**Cambio:** Se implementó Stalwart como servidor SMTP central. Brevo fue elegido como relay externo después de evaluar otras alternativas; SMTP2GO se descartó por restricciones de verificación SMS para México.

**Incidencias:** La instalación inicial encontró permisos incorrectos en los bind mounts; se corrigieron asignando los directorios persistentes al UID/GID `2000`. También se sustituyó el tracer de archivo por `Console / Info` para integrarlo correctamente con Docker.

**Resultado:** Flujo `Aplicaciones → Stalwart → Brevo → Internet` verificado. El dominio está autenticado y Microsoft reportó SPF, DKIM, DMARC y CompAuth en PASS.

### 2026-08 — Entregabilidad de correo

**Problema:** Los primeros mensajes transaccionales entregados a Hotmail fueron clasificados como No deseado.

**Diagnóstico:** Las cabeceras del mensaje mostraron autenticación correcta (`SPF`, `DKIM`, `DMARC` y `CompAuth` en PASS), por lo que no se modificó DNS a ciegas.

**Estado:** Pendiente mejorar reputación/deliverability. Se detectó además que Brevo reescribe enlaces para click tracking.

### 2026-08 — Apagado incompleto del Nodo 103

**Problema:** Debian completaba el apagado, pero ocasionalmente el servidor permanecía físicamente encendido.

**Resolución:** Tras descartar un fallo evidente de Docker/userland, se actualizó el BIOS de la MSI B460M PRO de `1.20` a `1.B2`. Después del update fue necesario desactivar Secure Boot para recuperar el arranque normal de Debian.

**Resultado:** Pruebas posteriores de `reboot` y `poweroff`, incluida una tras una sesión prolongada, finalizaron correctamente. Se mantiene en observación.

### 2026-11 — Revisión del perímetro de red

**Cambio:** Se revisaron los routers del ISP y Steren, sus redirecciones, DMZ,
UPnP, administración WAN e IPv6. Se reservó la dirección `192.168.100.4` para
la WAN del Steren.

**Resultado:** El ISP utiliza CGNAT y no reenvía puertos hacia el Steren. El
Steren no presenta exposición pública IPv4 confirmada; UPnP quedó deshabilitado
en el Steren y se conservaron las redirecciones internas existentes. El
registro WAN del ISP estaba deshabilitado y la sustitución del hardware de red
se pospone como mejora futura.

### 2026-11 — Jellyfin

**Cambio:** Se desplegó Jellyfin en el Nodo 103 y se configuró `jf.mdxlab.dev`
como acceso exclusivo de la LAN mediante Nginx Proxy Manager.

**Resultado:** El servicio utiliza el puerto `8096`; la biblioteca multimedia se
monta en `/media` como solo lectura y la configuración permanece en el HDD del
homelab. No se añadió al Cloudflare Tunnel.

---

## 4. Criterios para nuevos servicios

Cada nuevo servicio deberá documentar, como mínimo:

- Nodo donde se ejecuta.
- Datos persistentes y ubicación.
- Base de datos, si aplica.
- FQDN y tipo de acceso: LAN o público.
- Puertos relevantes.
- Información que requiere respaldo.
- Dependencias externas.
- Método de recuperación básico.

Cuando una mejora se complete:

1. Se actualiza `arquitectura_activa.md` con el nuevo estado vigente.
2. Se marca la mejora como completada en este roadmap.
3. Solo si aporta valor futuro, se añade una entrada histórica breve.

El histórico debe permanecer compacto: registrar **qué ocurrió, cómo se resolvió de forma general y cuál fue el resultado**, sin convertirse en una transcripción detallada de comandos o pruebas.
