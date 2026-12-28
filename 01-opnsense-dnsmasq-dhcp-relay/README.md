# Proyecto 01: Red segmentada con OPNsense, dnsmasq (DHCP/DNS) y DHCP Relay

## Estado

- [x] Instalación de herramientas base (VirtualBox, ISOs descargadas)
- [x] Creación e instalación de OPNsense (firewall/router)
- [ ] Instalación y configuración de Ubuntu Server (`dnsmasq`: DHCP + DNS)
- [ ] Configuración de DHCP Relay y reglas de firewall en OPNsense
- [ ] Configuración de Alpine Linux como cliente de prueba
- [ ] Pruebas de verificación end-to-end

## Objetivo

Construir una red segmentada en VirtualBox con un firewall/router dedicado (**OPNsense**), separando la red de **servidores** de la red de **clientes**, y centralizar los servicios de **DHCP y DNS** en un servidor Linux (**Ubuntu Server** con `dnsmasq`).

Un punto clave del laboratorio es que el servidor DHCP está en una subred distinta a la de los clientes (`10.0.10.0/24` vs. `10.0.20.0/24`). Como los mensajes DHCP *broadcast* no atraviesan un router por defecto, es necesario configurar **DHCP Relay** en OPNsense para reenviar las solicitudes entre subredes.

## Diagrama de arquitectura

```mermaid
flowchart TB
    INET["Internet (Host / VirtualBox NAT)"]
    OPN["OPNsense\nFirewall & Router\nWAN: DHCP (NAT)\nSERV: 10.0.10.1/24\nCLI: 10.0.20.1/24"]
    SRV["Ubuntu Server LTS\ndnsmasq (DHCP + DNS)\nSubred: servidores\n10.0.10.0/24"]
    CLI["Alpine Linux\nCliente de prueba\nSubred: clientes\n10.0.20.0/24"]

    INET ---|"Adaptador 1: NAT"| OPN
    OPN ---|"Adaptador 2: Internal (servidores)"| SRV
    OPN ---|"Adaptador 3: Internal (clientes)\n+ DHCP Relay"| CLI
```

### Plan de red y máquinas virtuales

| VM | Rol | SO / Imagen | Adaptadores VirtualBox | Red / IP |
| -- | --- | ----------- | ---------------------- | -------- |
| `OPNsense` | Firewall y router (DHCP Relay) | `OPNsense-26.7-dvd-amd64.iso` | 1: `NAT` (`em0`)<br>2: Red interna `servidores` (`em1`)<br>3: Red interna `clientes` (`em2`) | WAN: `10.0.2.15/24` (DHCP NAT)<br>LAN (`servidores`): `10.0.10.1/24`<br>OPT1 (`clientes`): `10.0.20.1/24` |
| `Ubuntu Server` | DHCP y DNS (`dnsmasq`) | `ubuntu-26.04.1-live-server-amd64.iso` | 1: Red interna `servidores` | `10.0.10.10/24` (GW `10.0.10.1`) |
| `Alpine Linux` | Cliente de prueba | Alpine Linux Virtual `x86_64` | Red interna `clientes` | `10.0.20.0/24` *(vía DHCP Relay)* |

## Pasos realizados

### 1. Software base descargado e instalado

- **VirtualBox** (desde `virtualbox.org`).
- **OPNsense** (`opnsense.org`): `OPNsense-26.7-dvd-amd64.iso` (1,96 GB, imagen `dvd` extraída a `.iso`).
- **Ubuntu Server LTS** (`ubuntu.com`): `ubuntu-26.04.1-live-server-amd64.iso` (2,73 GB).
- **Alpine Linux** (`alpinelinux.org`): versión `Virtual x86_64`.

### 2. Creación de la VM de OPNsense

- Nombre: `OPNsense` (sin instalación desatendida).
- Tipo: `BSD` / Versión: `FreeBSD (64-bit)`.
- Recursos para instalación: `3072 MB` de RAM (luego se puede bajar a `2048 MB`), `2` procesadores.
- Almacenamiento (controlador `IDE`):
  - Disco virtual: `OPNsense.vdi`, `16 GB` (dinámico, sin reserva de tamaño completo).
  - Unidad óptica: `OPNsense-26.7-dvd-amd64.iso`.
- Pantalla: `16 MB`, controlador gráfico `VMSVGA`.
- Red (los 3 adaptadores con `Intel PRO/1000 MT Desktop` — en FreeBSD se detectan como `em0`, `em1`, `em2`):
  - Adaptador 1: `NAT`
  - Adaptador 2: `Red interna` → nombre `servidores` (habilitado)
  - Adaptador 3: `Red interna` → nombre `clientes` (habilitado)

![Configuración de la VM OPNsense en VirtualBox](./assets/opnsense-vm-config.jpg)

### 3. Instalación y configuración inicial de OPNsense

- Arranque en *live mode* (`/dev/iso9660/OPNSENSE_INSTALL`) de **OPNsense 26.7 (`amd64`)** hasta el prompt `login:`.
- Inicio de sesión con el usuario `installer` (credencial por defecto del instalador en *live mode* — se cambia la contraseña de `root` durante el proceso).
- Teclado: `Latin American`.
- Tipo de instalación: `Install (UFS)` *(elegido sobre ZFS para reducir consumo de memoria en una VM de 2 GB)*.
- Disco destino: `VBOX HARDDISK` de `16 GB` con partición *swap* aceptada.
- Cambio de contraseña de `root` (`Root Password`, almacenada fuera del repositorio).
- Finalización con `Complete Install`; la ISO se quitó con la VM apagada desde **Configuración → Almacenamiento** y se verificó el arranque desde disco (`Root file system: /dev/gpt/rootfs`).
- Inicio de sesión con `root` y reasignación de interfaces desde la opción `1) Assign interfaces` del menú de consola:
  - `LAGGs`: `n` / `VLANs`: `n`
  - `WAN` → `em0` (Adaptador 1: `NAT`) → obtuvo `10.0.2.15/24` por DHCP (y `DHCP6` en `fd17:625c:f037:2:...`)
  - `LAN` → `em1` (Adaptador 2: `servidores`)
  - `OPT1` → `em2` (Adaptador 3: `clientes`)
- Configuración de IPs estáticas desde la opción `2) Set interface IP address` (sin servidor DHCP en OPNsense):
  - `LAN (em1)`: `10.0.10.1/24`, sin upstream gateway, sin IPv6/tracking, DHCP deshabilitado.
  - `OPT1 (em2)`: `10.0.20.1/24`, sin upstream gateway, sin IPv6/tracking, DHCP deshabilitado.
  - Web GUI accesible en `https://10.0.10.1` (desde la red `servidores`).
- *Nota para pasos siguientes:* al iniciar, OPNsense levanta sus servicios locales `Dnsmasq` y `Unbound DNS`; al configurar DHCP Relay conviene verificar que no quede ningún DHCP local escuchando en `em1`/`em2`.

### 4. Instalación y configuración de Ubuntu Server (`dnsmasq`) *(en curso)*

- VM creada en VirtualBox: `Ubuntu-Server` (`2048 MB` RAM, `2` CPUs, disco `Ubuntu-Server.vdi` de `20 GB` SATA dinámico, `VMSVGA 16 MB`, `Paravirtualización KVM`).
- Unidad óptica: `ubuntu-26.04.1-live-server-amd64.iso`.
- Red: Adaptador 1 (`Intel PRO/1000 MT Desktop` → `enp0s3` en Ubuntu) → `Red interna` → `servidores`.
- *Nota:* VirtualBox asignó el perfil de sistema operativo `Ubuntu 25.04 (Plucky Puffin) (64-bit)` al detectar el nombre, lo cual no afecta la instalación de `26.04.1`.
- Red IPv4 manual (no hay DHCP en `servidores`):
  - Subred: `10.0.10.0/24`
  - Dirección: `10.0.10.10`
  - Puerta de enlace: `10.0.10.1`
  - Servidores de nombres: `10.0.10.1` (OPNsense)
  - Dominios de búsqueda: vacío
- Almacenamiento LVM ajustado al máximo disponible: `ubuntu-lv` (`/`) expandido a `18.222G` (más `/boot` de `1.771G` y partición BIOS de `1.000M`).
- Perfil del sistema: hostname `srv-ubuntu` (usuario local creado con contraseña distinta a OPNsense, fuera del repositorio).
- Ubuntu Pro: omitido (`Skip for now`).
- Acceso remoto: `OpenSSH server` instalado y habilitado.
- Snaps adicionales: ninguno.
- Instalación finalizada y reinicio exitoso; IP estática verificada en `enp0s3` (`10.0.10.10/24`) y prueba de salida a Internet + DNS a través de OPNsense (`10.0.10.1`) exitosa:
  - `ping -c 4 google.com` → `4 packets transmitted, 4 received, 0% packet loss`, `rtt min/avg/max/mdev = 39.574/41.753/44.476/1.833 ms`.
- Actualización del sistema (`sudo apt update && sudo apt upgrade -y`), reinicio (`sudo reboot`) e instantánea en VirtualBox llamada **`ubuntu-limpio`** como punto de restauración.
- *Pendiente:* instalar y configurar `dnsmasq` (DHCP para `10.0.20.0/24` + DNS interno).

### 5. Configuración de DHCP Relay y reglas de firewall

*Pendiente.*

### 6. Cliente de prueba (Alpine Linux)

*Pendiente.*

## Pruebas de verificación

*A completar con comandos, resultados y capturas sanitizadas una vez levantadas las VMs.*

- [x] Conectividad WAN y resolución DNS desde la red `servidores` (`srv-ubuntu` → OPNsense `10.0.10.1` → `google.com`: 4/4 paquetes, 0% pérdida, ~41,7 ms promedio)
- [ ] Asignación de IP por DHCP al cliente Alpine en `10.0.20.0/24` mediante DHCP Relay
- [ ] Registro de *lease* en `dnsmasq` del Ubuntu Server
- [ ] Resolución DNS interna y externa desde Alpine
- [ ] Conectividad y filtrado de firewall entre `clientes`, `servidores` e Internet

## Problemas encontrados y cómo se resolvieron

| # | Problema | Causa | Solución |
| - | -------- | ----- | -------- |
| 1 | `WAN (em1)` aparece sin IP y `LAN` quedó en `em0` (`192.168.1.1/24`) | OPNsense asigna por defecto la primera interfaz (`em0`) como `LAN` y la segunda (`em1`) como `WAN`, pero en VirtualBox el Adaptador 1 (`em0`) es `NAT` y el Adaptador 2 (`em1`) es la red interna `servidores` | **Resuelto:** reasignadas desde `1) Assign interfaces` (`WAN` → `em0`, `LAN` → `em1`, `OPT1` → `em2`). `WAN` tomó `10.0.2.15/24` por DHCP y `LAN`/`OPT1` quedaron en `10.0.10.1/24` y `10.0.20.1/24` |
| 2 | La ISO no se podía desmontar en caliente de forma segura al reiniciar | La unidad óptica seguía vinculada desde el arranque del instalador | Se apagó la VM limpiamente, se quitó `OPNsense-26.7-dvd-amd64.iso` desde **Configuración → Almacenamiento** y se verificó el boot desde `/dev/gpt/rootfs` |

## Seguridad y sanitización antes de subir

- [ ] Sin contraseñas ni hashes en docs o capturas
- [ ] Sin claves privadas SSH/TLS
- [ ] Sin archivos `config.xml` exportados sin limpiar
- [ ] Sin archivos `.iso`, `.vdi` ni dumps de tráfico (`.pcap`)
