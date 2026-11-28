# Arquitectura de SecOps Lab

## Alcance

SecOps Lab utiliza Wazuh para recoger y analizar eventos de CoreLab. El servidor central está en la VLAN 20 de Seguridad (`10.10.20.0/24`). Los agentes de redes externas a esa VLAN alcanzan el manager a través de OPNsense.

El diagrama de esta documentación es **SecOps Lab — Versión 1 (18/11/2026)**. La vista prioriza la relación entre VLAN 20, Wazuh, Core Services y el endpoint de laboratorio monitorizado. Es una vista resumida: no incluye todas las redes ni todos los agentes activos.

![Diagrama de arquitectura de SecOps Lab](../screenshots/architecture/secops-lab-diagram-version1.png)

## Componentes

| Elemento | Detalle |
|---|---|
| Router | Huawei WiFi BE3 — `192.168.1.1` |
| Hipervisor | Proxmox VE 9.2.18, nodo `server` — `192.168.1.90` |
| Firewall | OPNsense — WAN `192.168.1.100`, interfaz de Seguridad `10.10.20.1`, FreeBSD 15.1 |
| Servidor Wazuh | VM 202 — `10.10.20.2`, Wazuh 4.14.9 |
| Servicios Wazuh | Manager, Indexer y Dashboard |
| Dashboard | `https://siem.traore.home` por HTTPS/443 |
| Core Services | VLAN 10 — `10.10.10.0/24`, diez agentes Debian |
| Laboratorios | VLAN 30 — `10.10.30.0/24` |
| Seguridad | VLAN 20 — `10.10.20.0/24` |

El inventario vigente, con los 15 agentes activos, está en [Despliegue de agentes](despliegue-agentes.md).

## Flujo de eventos y acceso

- Los agentes de Core Services, `lab-victim-01` y los equipos de otras redes envían eventos por `1514/TCP` hacia Wazuh a través de OPNsense.
- OPNsense publica por NAT los puertos `1514/TCP` para eventos y `1515/TCP` para el registro de agentes fuera de VLAN 20.
- El agente Wazuh instalado en OPNsense envía los registros del firewall al manager por `1514/TCP`. En el diagrama, este flujo se distingue con línea discontinua.
- El administrador accede al Dashboard mediante HTTPS/443 en `siem.traore.home`.
- OPNsense publica RDP `3389/TCP` hacia Kali Linux (`10.10.30.3:3389`) en la VLAN 30.

## Sistemas destacados en el diagrama

- **Core Services:** diez agentes Linux Debian entre `10.10.10.2` y `10.10.10.11`; los nombres y sistemas operativos se detallan en el inventario.
- **lab-victim-01:** VM 305, Debian 13, `10.10.30.5`, agente Wazuh 019 activo.
- **Kali Linux:** VM 303, `10.10.30.3`, estación de pruebas sin agente Wazuh.
- **Equipo Windows:** `DESKTOP-RHQ7Q7DP`, Windows 11 Pro, agente 010 activo. Su dirección se omite en la imagen.
- **OPNsense:** `10.10.20.1`, FreeBSD 15.1, agente 011 activo.
- **Wazuh Server:** VM 202, `10.10.20.2`, versión 4.14.9; incluye Manager, Indexer y Dashboard.

## Documentación relacionada

- [Instalación de Wazuh](installation.md)
- [Despliegue de agentes](despliegue-agentes.md)
- [Red y conectividad](network.md)
- [Entorno de pruebas](pentesting.md)
- [Dashboard y detección](dashboard.md)
- [Resolución de problemas](troubleshooting.md)