# SecOps Lab

> Laboratorio personal de monitorización y análisis de seguridad para la infraestructura CoreLab.

> **Estado:** 🟢 Activo

![Wazuh](https://img.shields.io/badge/Wazuh-4.14.9-3A8DDE?style=flat)
![Proxmox](https://img.shields.io/badge/Proxmox_VE-9.2.18-E57000?style=flat&logo=proxmox&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-13-A81D33?style=flat&logo=debian&logoColor=white)
![OPNsense](https://img.shields.io/badge/OPNsense-D94F00?style=flat&logo=opnsense&logoColor=white)

---

## Descripción

SecOps Lab es mi entorno para monitorizar y revisar eventos de seguridad de CoreLab. He desplegado Wazuh en Proxmox y conectado los agentes a través de OPNsense. En este repositorio documento la configuración que está en uso y guardo capturas de las comprobaciones realizadas.

La versión actual del diagrama se centra en el servidor Wazuh, la VLAN 20 de Seguridad y los sistemas que envían eventos a esa red. Mantengo en el inventario los agentes activos que no aparecen en la figura para que el dibujo siga siendo legible.

<p align="center">
  <img src="screenshots/dashboard/01-vision-general.png" width="49%" />
  <img src="screenshots/network/01-nat-wazuh.png" width="49%" />
</p>

*Capturas de sesiones anteriores: dashboard de Wazuh y reglas NAT de los puertos de agentes.*

---

## Índice

- [Infraestructura](#infraestructura)
- [Arquitectura](#arquitectura)
- [Agentes activos](#agentes-activos)
- [Entorno de pruebas](#entorno-de-pruebas)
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

## Arquitectura

![Diagrama de arquitectura de SecOps Lab](screenshots/architecture/secops-lab-diagram-version1.png)

*SecOps Lab — Versión 1, 18/11/2026. La figura muestra la relación de Core Services y `lab-victim-01` con Wazuh en VLAN 20. Las VLAN 40 VPN y 100 Management no están dibujadas en esta vista.*

El flujo principal de eventos utiliza `1514/TCP`: los agentes atraviesan OPNsense y llegan al Wazuh Manager (`10.10.20.2`). OPNsense también envía sus propios registros mediante su agente. Más detalle en [docs/architecture.md](docs/architecture.md) y [docs/network.md](docs/network.md).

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
| Equipo Windows | `DESKTOP-RHQ7Q7DP` — agente 010 | `192.168.1.xxx` | Windows 11 Pro |
| Firewall | OPNsense — agente 011 | `10.10.20.1` | FreeBSD 15.1 |

La figura se centra en Core Services y VLAN 20; los dos agentes VPN se conservan aquí en el inventario, pero no se muestran en el diagrama. La dirección del equipo Windows se deja parcialmente oculta.

## Entorno de pruebas

En VLAN 30 están `lab-victim-01` (VM 305, Debian 13, agente 019 activo) y Kali Linux (VM 303, `10.10.30.3`), que utilizo como estación de pruebas sin agente Wazuh. OPNsense publica RDP por `3389/TCP` hacia Kali. Las capturas de Metasploitable 2 se mantienen en la documentación como registro de una configuración anterior.

## Documentación

| Documento | Contenido |
|---|---|
| [Arquitectura](docs/architecture.md) | Diagrama, redes y recorrido de los eventos |
| [Instalación](docs/installation.md) | Despliegue inicial de Wazuh |
| [Despliegue de agentes](docs/despliegue-agentes.md) | Inventario actual y pasos de instalación |
| [Red y conectividad](docs/network.md) | Reglas NAT, puertos y comprobaciones |
| [Entorno de pruebas](docs/pentesting.md) | `lab-victim-01`, Kali y antecedentes de Metasploitable 2 |
| [Dashboard](docs/dashboard.md) | Capturas y consultas de Wazuh |
| [Resolución de problemas](docs/troubleshooting.md) | Incidencias y comprobaciones aplicadas |

Las capturas están agrupadas por tema en [screenshots/](screenshots/). Las imágenes de sesiones anteriores se identifican como históricas cuando sus datos ya no representan la configuración activa.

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

*Última actualización: 29/11/2026*

### Autor

**Amadou Traore Keita**  
ASIR Student / SMR Technician · IT Infrastructure · Systems Administration

[![LinkedIn](https://img.shields.io/badge/LinkedIn-amtraorek-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amtraorek/) [![Email](https://img.shields.io/badge/Email-amtraorek-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:amtraorek@gmail.com)