# SecOps Lab

> Laboratorio personal de monitorización y análisis de seguridad para la infraestructura CoreLab.

> **Estado:** activo

![Wazuh](https://img.shields.io/badge/Wazuh-4.14.9-3A8DDE?style=flat)
![Proxmox](https://img.shields.io/badge/Proxmox_VE-9.2.18-E57000?style=flat&logo=proxmox&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-13-A81D33?style=flat&logo=debian&logoColor=white)
![OPNsense](https://img.shields.io/badge/OPNsense-D94F00?style=flat&logo=opnsense&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat&logo=kalilinux&logoColor=white)

---

## Descripción

SecOps Lab recoge y analiza eventos de la infraestructura CoreLab mediante Wazuh. El servidor funciona en una VM de Proxmox y los endpoints envían eventos al manager a través de OPNsense. Este repositorio documenta la instalación, la red, los agentes activos y el entorno de pruebas.

## Arquitectura

![Diagrama de arquitectura de SecOps Lab](screenshots/architecture/secops-lab-diagram-version1.png)

*Diagrama SecOps Lab — Versión 1, 18/11/2026. La vista destaca la VLAN 20 de Seguridad y los sistemas monitorizados; no pretende mostrar todas las redes del laboratorio.*

Wazuh monitoriza Core Services y `lab-victim-01`. Los eventos de agentes de otras redes pasan por OPNsense antes de llegar al manager. El detalle está en [docs/architecture.md](docs/architecture.md).

## Infraestructura

| Componente | Detalle |
|---|---|
| Router | Huawei WiFi BE3 — `192.168.1.1` |
| Hipervisor | Proxmox VE 9.2.18, nodo `server` — `192.168.1.90` |
| Firewall | OPNsense — WAN `192.168.1.100`, interfaz de Seguridad `10.10.20.1`, FreeBSD 15.1; agente 011 activo |
| Servidor Wazuh | VM 202 — `10.10.20.2`, Wazuh 4.14.9: Manager, Indexer y Dashboard |
| Dashboard | `https://siem.traore.home` — HTTPS/443 |
| Puertos de agentes | `1514/TCP` (eventos) y `1515/TCP` (registro), publicados mediante NAT en OPNsense |
| Core Services | VLAN 10 — `10.10.10.0/24` |
| Laboratorios | VLAN 30 — `10.10.30.0/24` |
| Seguridad | VLAN 20 — `10.10.20.0/24` |
| Equipo Windows | `DESKTOP-RHQ7Q7DP` — Windows 11 Pro, agente 010 activo; IP omitida en la vista pública |

## Agentes activos

Hay **15 agentes activos**: 13 Debian, 1 Windows y 1 FreeBSD.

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
| Equipo Windows | `DESKTOP-RHQ7Q7DP` — agente 010 | `192.168.1.xxx` | Windows 11 Pro |
| Firewall | OPNsense — agente 011 | `10.10.20.1` | FreeBSD 15.1 |

El diagrama se centra en la monitorización de VLAN 20 y Core Services; por legibilidad no incluye el grupo VPN. El inventario de agentes se amplía en [docs/despliegue-agentes.md](docs/despliegue-agentes.md).

## Entorno de pruebas

La VLAN 30 contiene `lab-victim-01` (VM 305, Debian 13, agente 019 activo) y Kali Linux (VM 303, `10.10.30.3`), que se usa como estación de pruebas sin agente Wazuh. OPNsense publica RDP `3389/TCP` hacia Kali. El despliegue y las evidencias se describen en [docs/pentesting.md](docs/pentesting.md); los registros de Metasploitable 2 allí conservados son históricos.

## Documentación

| Documento | Contenido |
|---|---|
| [Arquitectura](docs/architecture.md) | Topología actual, alcance del diagrama y flujo hacia Wazuh |
| [Instalación](docs/installation.md) | Instalación inicial de Wazuh en Proxmox |
| [Despliegue de agentes](docs/despliegue-agentes.md) | Inventario vigente e instalación de agentes |
| [Red y conectividad](docs/network.md) | NAT de Wazuh y RDP, puertos y comprobaciones |
| [Entorno de pruebas](docs/pentesting.md) | `lab-victim-01`, Kali y evidencias históricas de Metasploitable 2 |
| [Dashboard](docs/dashboard.md) | Capturas y consultas de Wazuh |
| [Resolución de problemas](docs/troubleshooting.md) | Incidencias de agentes, OPNsense y evidencias históricas |

Las capturas se organizan en [screenshots/](screenshots/). Las capturas de sesiones anteriores se mantienen como evidencia histórica.

## Estructura del repositorio

```text
secops-lab/
├── README.md
├── docs/
├── screenshots/
├── wazuh/rules/
└── dashboards/
```

---

**Documentación revisada:** 29/11/2026

### Autor

**Amadou Traore Keita**  
ASIR Student · Cloud · Cybersecurity · Systems Administration

[![LinkedIn](https://img.shields.io/badge/LinkedIn-amtraorek-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amtraorek/) [![Email](https://img.shields.io/badge/Email-amtraorek-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:amtraorek@gmail.com)