# Homelab

Repositorio de proyectos prácticos de redes, infraestructura, Linux y seguridad en entorno de laboratorio (VirtualBox).

Cada proyecto vive en su propia carpeta y documenta:

- **Objetivo** y conceptos que valida
- **Diagrama** de arquitectura y direccionamiento
- **Pasos** reproducibles de configuración
- **Pruebas** que verifican que todo funciona
- **Problemas y soluciones** reales encontrados durante la implementación

> **Política de seguridad:** En este repositorio nunca se suben contraseñas, claves privadas, capturas con datos sensibles ni configuraciones exportadas (por ejemplo `config.xml` de OPNsense) sin sanitizar.

## Proyectos

| # | Proyecto | Estado | Tecnologías principales |
| - | -------- | ------ | ----------------------- |
| 01 | [OPNsense + dnsmasq (DHCP/DNS) + DHCP Relay](./01-opnsense-dnsmasq-dhcp-relay/README.md) | En progreso | VirtualBox, OPNsense, Ubuntu Server LTS, Alpine Linux, dnsmasq |
