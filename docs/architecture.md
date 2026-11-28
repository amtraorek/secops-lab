# Arquitectura de SecOps Lab

## Diagrama

![Diagrama de arquitectura de SecOps Lab](../screenshots/architecture/secops-lab-diagram-version1.png)

> La figura corresponde a la Versión 1, fechada el 18/11/2026. Resume la monitorización de Core Services y `lab-victim-01` desde Wazuh en VLAN 20. Las VLAN 40 VPN y 100 Management se omiten en esta vista; siguen formando parte del inventario de red de CoreLab.

## Segmentación representada

| Segmento | VLAN | Red | Puerta de enlace |
|---|---:|---|---|
| Core Services | 10 | `10.10.10.0/24` | OPNsense |
| Seguridad (Wazuh) | 20 | `10.10.20.0/24` | `10.10.20.1` |
| Laboratorios | 30 | `10.10.30.0/24` | `10.10.30.1` |

## Equipos principales

| Equipo | Identificador | Dirección | Función |
|---|---|---|---|
| Huawei WiFi BE3 | — | `192.168.1.1` | Router de acceso a Internet |
| Proxmox Node `server` | — | `192.168.1.90` | Hipervisor del laboratorio |
| OPNsense | — | WAN `192.168.1.100`; VLAN 20 `10.10.20.1` | Firewall, NAT y enrutamiento |
| Wazuh Server | VM 202 | `10.10.20.2` | Manager, Indexer y Dashboard — Wazuh 4.14.9 |
| `lab-victim-01` | VM 305 | `10.10.30.5` | Debian 13, agente 019 activo |
| Kali Linux | VM 303 | `10.10.30.3` | Estación de pruebas, sin agente Wazuh |
| `DESKTOP-RHQ7Q7DP` | Agente 010 | IP parcialmente omitida | Windows 11 Pro |

Los diez agentes Debian de Core Services están en la red `10.10.10.0/24`. La lista completa, junto con los agentes VPN, está en [Despliegue de agentes](despliegue-agentes.md).

## Flujo de eventos y acceso

- Los agentes de Core Services, `lab-victim-01` y los endpoints de otras redes envían eventos por `1514/TCP` hacia el Wazuh Manager a través de OPNsense.
- OPNsense aplica NAT a los puertos `1514/TCP` (eventos) y `1515/TCP` (registro) para los agentes que acceden desde fuera de VLAN 20.
- El agente Wazuh de OPNsense envía los registros del firewall al manager. El diagrama representa este flujo con línea discontinua.
- El administrador accede al Dashboard por HTTPS/443 en `siem.traore.home`.
- La regla RDP de OPNsense publica `3389/TCP` hacia Kali Linux en `10.10.30.3:3389`.

## Alcance del laboratorio

Wazuh recibe eventos de los diez servicios de Core Services y del endpoint `lab-victim-01`. Kali se mantiene como estación de pruebas y no se registra como agente. El inventario también contiene dos agentes Debian en VPN, que no aparecen en el diagrama para mantener el foco en VLAN 20.

## Documentación relacionada

- [Instalación de Wazuh](installation.md)
- [Despliegue de agentes](despliegue-agentes.md)
- [Red y conectividad](network.md)
- [Entorno de pruebas](pentesting.md)
- [Dashboard y detección](dashboard.md)
- [Resolución de problemas](troubleshooting.md)