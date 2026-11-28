# Despliegue de agentes

## Alcance

Los agentes Wazuh envían eventos al manager `10.10.20.2`. Los endpoints fuera de VLAN 20 llegan a él a través de OPNsense; el tráfico de eventos utiliza `1514/TCP`.

## Inventario activo

El inventario documentado comprende **15 agentes activos: 13 Debian, 1 Windows y 1 FreeBSD**.

| Grupo | Agente | IP | Sistema operativo | Estado |
|---|---|---|---|---|
| Core Services | `core-nas` | `10.10.10.2` | Debian 13 | Activo |
| Core Services | `core-adguard` | `10.10.10.3` | Debian 12 | Activo |
| Core Services | `core-bind9` | `10.10.10.4` | Debian 12 | Activo |
| Core Services | `core-nginx` | `10.10.10.5` | Debian 12 | Activo |
| Core Services | `core-vault` | `10.10.10.6` | Debian 12 | Activo |
| Core Services | `core-nextcloud` | `10.10.10.7` | Debian 12 | Activo |
| Core Services | `core-immich` | `10.10.10.8` | Debian 12 | Activo |
| Core Services | `core-uptime` | `10.10.10.9` | Debian 12 | Activo |
| Core Services | `core-grafana` | `10.10.10.10` | Debian 12 | Activo |
| Core Services | `core-dashboard` | `10.10.10.11` | Debian 13 | Activo |
| VPN | `vpn-wireguard` | `10.10.40.2` | Debian 12 | Activo |
| VPN | `vpn-tailscale` | `10.10.40.3` | Debian 12 | Activo |
| Laboratorios | `lab-victim-01` — agente 019 | `10.10.30.5` | Debian 13 | Activo |
| Equipo Windows | `DESKTOP-RHQ7Q7DP` — agente 010 | `192.168.1.xxx` | Windows 11 Pro | Activo |
| Firewall | OPNsense — agente 011 | `10.10.20.1` | FreeBSD 15.1 | Activo |

La vista de arquitectura destaca Core Services y la VLAN 20 de Seguridad. Por legibilidad no muestra los dos agentes VPN. Kali Linux es una estación de pruebas y no tiene agente Wazuh.

![Listado anterior de agentes](../screenshots/agents/04-agentes-registrados.png)

*Captura de una sesión anterior; el inventario vigente es la tabla de esta página.*

## Instalación y registro

### Desde el dashboard

1. Abrir **Endpoints → Deploy new agent**.
2. Seleccionar el sistema operativo y la arquitectura.
3. Indicar el manager `10.10.20.2`.
4. Asignar un nombre único y el grupo configurado para el endpoint.
5. Ejecutar en el endpoint el comando generado por el asistente.
6. Iniciar el servicio y comprobar en **Endpoints** que el agente está `active`.

### Linux (DEB)

El ejemplo siguiente refleja el paquete usado durante el despliegue. Para cada equipo, el nombre del agente debe ser único.

```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.9-1_amd64.deb && \
WAZUH_MANAGER="10.10.20.2" WAZUH_AGENT_GROUP="default" WAZUH_AGENT_NAME="<nombre-del-agente>" \
  dpkg -i ./wazuh-agent_4.14.9-1_amd64.deb

systemctl enable --now wazuh-agent
systemctl status wazuh-agent
```

![Agente Linux activo](../screenshots/agents/03-agente-linux-activo.png)

*Captura del servicio `wazuh-agent` en `core-nextcloud`.*

### Windows (MSI)

La instalación debe apuntar al manager `10.10.20.2` y utilizar el nombre registrado para el equipo. El endpoint actual es `DESKTOP-RHQ7Q7DP` (agente 010). Las credenciales de instalación no se guardan en este repositorio.

![Despliegue de agente Windows](../screenshots/agents/02-despliegue-agente-windows.png)

*Captura del asistente de despliegue de Windows.*

### OPNsense (FreeBSD)

OPNsense se monitoriza con el agente 011 en `10.10.20.1` (FreeBSD 15.1). El agente envía los registros del firewall al manager. El archivo `/etc/rc.conf` debe contener la variable de configuración, no el comando `sysrc`:

```text
wazuh_agent_enable="YES"
```

Para habilitar el servicio desde la consola:

```bash
sysrc wazuh_agent_enable="YES"
service wazuh-agent start
```

![Detalle del agente OPNsense](../screenshots/agents/05-detalle-agente-opnsense.png)

*Captura anterior del agente OPNsense; para incidencias de arranque, consulta [Resolución de problemas](troubleshooting.md#opnsense-línea-incorrecta-en-rcconf).*

## Verificación

- El agente aparece en **Endpoints** con estado `active`.
- El detalle del agente muestra la dirección y el sistema operativo esperados.
- Para comprobar el acceso al manager desde Windows:

```powershell
Test-NetConnection 10.10.20.2 -Port 1514
```

Si no conecta, revisar las reglas NAT y de firewall en OPNsense antes de reinstalar el agente.

## Documentación relacionada

- [Arquitectura de SecOps Lab](architecture.md)
- [Instalación de Wazuh](installation.md)
- [Red y conectividad](network.md)
- [Dashboard y detección](dashboard.md)
- [Resolución de problemas](troubleshooting.md)