# SecOps Lab

> Laboratorio personal de monitorización y análisis de seguridad para la infraestructura CoreLab.

> **Estado:** 🟢 Activo

![Wazuh](https://img.shields.io/badge/Wazuh-4.14.9-3A8DDE?style=flat)
![Proxmox](https://img.shields.io/badge/Proxmox_VE-9.2.18-E57000?style=flat&logo=proxmox&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-13-A81D33?style=flat&logo=debian&logoColor=white)
![OPNsense](https://img.shields.io/badge/OPNsense-D94F00?style=flat&logo=opnsense&logoColor=white)

---

## Descripción

SecOps Lab es el entorno que uso para monitorizar la seguridad de CoreLab. Wazuh se ejecuta en Proxmox y recibe eventos de los agentes a través de OPNsense. Aquí documento la instalación, la red y las comprobaciones del laboratorio.

---

## Índice

- [Infraestructura](#infraestructura)
- [Arquitectura](#arquitectura)
- [Agentes activos](#agentes-activos)
- [Entorno de pruebas](#entorno-de-pruebas)
- [Capturas de Wazuh](#capturas-de-wazuh)
- [Documentación](#documentación)
- [Estructura del repositorio](#estructura-del-repositorio)

---

## Infraestructura

| Componente | Detalle |
|---|---|
| Router | Huawei WiFi BE3 — `192.168.1.1` |
| Hipervisor | Proxmox VE 9.2.18, nodo `server` — `192.168.1.90` |
| Firewall | OPNsense — WAN `192.168.1.100`, Seguridad `10.10.20.1`, FreeBSD 15.1 |
| Servidor Wazuh | VM 202 — `10.10.20.2`, Wazuh 4.14.9 |
| Servicios | Manager, Indexer y Dashboard |
| Acceso al Dashboard | `https://siem.traore.home` — HTTPS/443 |
| NAT de agentes | `1514/TCP` para eventos y `1515/TCP` para registro |
| NAT de Kali | `3389/TCP` hacia `10.10.30.3:3389` |

---

## Arquitectura

![Diagrama de arquitectura de SecOps Lab](screenshots/architecture/secops-lab-diagram-version1.png)

> **Versión 1 · 18/11/2026**  
> Diagrama rediseñado el 29/11/2026.

Wazuh está en la VLAN 20 de Seguridad. Los agentes de Core Services y `lab-victim-01` envían eventos al Manager por `1514/TCP` a través de OPNsense. El agente del firewall también envía sus propios registros. Más detalle en [Arquitectura](docs/architecture.md) y [Red y conectividad](docs/network.md).

---

## Agentes activos

Hay **15 agentes activos: 13 Debian, 1 Windows y 1 FreeBSD**.

| Grupo | Agente | IP | Sistema |
|---|---|---|---|
| Core Services | `core-nas` | `10.10.10.2` | Debian 13 |
| Core Services | `core-adguard` | `10.10.10.3` | Debian 12 |
| Core Services | `core-bind9` | `10.10.10.4` | Debian 12 |
| Core Services | `core-nginx` | `10.10.10.5` | Debian 12 |
| Core Services | `core-vault` | `10.10.10.6` | Debian 12 |
| Core Services | `core-nextcloud` | `10.10.10.7` | Debian 12 |
| Core Services | `core-immich` | `10.10.10.8` | Debian 12 |
| Core Services | `core-uptime` | `10.10.10.9` | Debian 12 |
| Core Services | `core-grafana` | `10.10.10.10` | Debian 12 |
| Core Services | `core-dashboard` | `10.10.10.11` | Debian 13 |
| VPN | `vpn-wireguard` | `10.10.40.2` | Debian 12 |
| VPN | `vpn-tailscale` | `10.10.40.3` | Debian 12 |
| Laboratorios | `lab-victim-01` — agente 019 | `10.10.30.5` | Debian 13 |
| Equipo Windows | `DESKTOP-RHQQ7DP` — agente 010 | `192.168.1.xxx` | Windows 11 Pro |
| Firewall | OPNsense — agente 011 | `10.10.20.1` | FreeBSD 15.1 |

Los dos agentes VPN figuran en el inventario. El diagrama se centra en la VLAN 20 y en el tráfico procedente de Core Services y del laboratorio.

---

## Entorno de pruebas

En VLAN 30 están `lab-victim-01` (VM 305, Debian 13, agente 019 activo) y Kali Linux (VM 303, `10.10.30.3`), que utilizo como estación de pruebas sin agente Wazuh. OPNsense publica RDP por `3389/TCP` hacia Kali.

---

## Capturas de Wazuh

<p align="center">
  <img src="screenshots/dashboard/04-threat-hunting-lab-victim.png" alt="Threat Hunting de lab-victim-01" width="49%" />
  <img src="screenshots/dashboard/05-vulnerabilidades-lab-victim.png" alt="Detección de vulnerabilidades de lab-victim-01" width="49%" />
</p>

*Alertas y detección de vulnerabilidades del agente 019 (`lab-victim-01`). Capturas del 28/11/2026.*

Durante una prueba controlada de autenticación SSH en `lab-victim-01`, Wazuh registró fallos de inicio de sesión. La captura de Threat Hunting muestra esos eventos para el agente 019.

---

## Documentación

| Documento | Contenido |
|---|---|
| [Arquitectura](docs/architecture.md) | Diagrama, redes y recorrido de los eventos |
| [Instalación](docs/installation.md) | Despliegue inicial de Wazuh |
| [Despliegue de agentes](docs/despliegue-agentes.md) | Inventario actual y pasos de instalación |
| [Red y conectividad](docs/network.md) | Reglas NAT, puertos y comprobaciones |
| [Entorno de pruebas](docs/pentesting.md) | `lab-victim-01`, Kali y pruebas de laboratorio |
| [Dashboard](docs/dashboard.md) | Capturas y consultas de Wazuh |
| [Resolución de problemas](docs/troubleshooting.md) | Incidencias y comprobaciones aplicadas |

Las capturas están agrupadas por tema en [screenshots/](screenshots/). Las imágenes de sesiones anteriores se identifican como históricas cuando sus datos ya no representan la configuración activa.

---

## Estructura del repositorio

```text
secops-lab/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── installation.md
│   ├── despliegue-agentes.md
│   ├── network.md
│   ├── pentesting.md
│   ├── dashboard.md
│   └── troubleshooting.md
├── screenshots/
│   ├── architecture/
│   ├── agents/
│   ├── dashboard/
│   ├── install/
│   ├── network/
│   ├── pentesting/
│   └── troubleshooting/
├── wazuh/rules/
└── dashboards/
```

---

<div align="center">

**Última actualización:** 29/11/2026

---

### Author

**Amadou Traore Keita**

ASIR Student / SMR Technician · IT Infrastructure · Systems Administration

[![LinkedIn](https://img.shields.io/badge/LinkedIn-amtraorek-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amtraorek/) [![Email](https://img.shields.io/badge/Email-amtraorek-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:amtraorek@gmail.com)

</div>
