# Proyecto 01: Red segmentada con OPNsense, dnsmasq (DHCP/DNS) y DHCP Relay

## Estado

- [x] Instalación de herramientas base (VirtualBox, ISOs descargadas)
- [x] Creación e instalación de OPNsense (firewall/router)
- [x] Instalación y configuración de Ubuntu Server (`dnsmasq`: DHCP + DNS)
- [x] Configuración de DHCP Relay y reglas de firewall en OPNsense
- [x] Configuración de Alpine Linux como cliente de prueba
- [x] Pruebas de verificación end-to-end

## Objetivo

Construir una red segmentada en VirtualBox con un firewall/router dedicado (**OPNsense**), separando la subred de **servidores** (`10.0.10.0/24`) de la subred de **clientes** (`10.0.20.0/24`), y centralizar los servicios de **DHCP y DNS** en un servidor Linux (**Ubuntu Server** con `dnsmasq`).

> **Por qué hace falta DHCP Relay:** los mensajes DHCP iniciales (`DISCOVER`) se envían por *broadcast* en capa 2 y **no atraviesan un router** por defecto. Como `srv-ubuntu` vive en `10.0.10.0/24` y los clientes están en `10.0.20.0/24`, **OPNsense** actúa como *DHCP Relay* (`DHCRelay` en `OPT1`): intercepta el *broadcast*, lo encapsula y lo reenvía por *unicast* a `10.0.10.10`. `dnsmasq` identifica la subred de origen gracias al campo `giaddr` (`10.0.20.1`) y devuelve una IP del rango `10.0.20.100–200`.

### En la práctica: qué demuestra

> *«Armé una red virtual segmentada con OPNsense separando servidores y clientes, centralicé DHCP y DNS con `dnsmasq` en Ubuntu y resolví la entrega de IPs entre subredes mediante DHCP Relay.»*

- **Equivalencia con una red real:** en oficinas, universidades o *datacenters*, los equipos de usuario (`clientes`) y los servicios críticos (`servidores`) se separan en zonas distintas para controlar el tráfico y reducir el impacto si un cliente se ve comprometido.
- **Base extensible:** este mismo laboratorio sirve de cimiento para endurecer reglas de firewall, sumar VLANs, VPN, IDS/IPS o monitoreo sin exponer el equipo anfitrión.
- **Habilidades validadas:** routing/NAT, segmentación de subredes, DHCP Relay, DNS interno/forwarding, administración básica de OPNsense y troubleshooting documentado de punta a punta.

## Diagrama de arquitectura

```mermaid
flowchart TB
    INET(("Internet")) --- NAT["NAT de VirtualBox"]
    NAT ---|"em0 · WAN 10.0.2.15/24"| OPN["OPNsense 26.7\nFirewall, Router y DHCP Relay"]
    OPN ---|"em1 · LAN (servidores) 10.0.10.1/24"| SRV["srv-ubuntu · 10.0.10.10/24\nUbuntu Server 26.04.1 LTS\ndnsmasq (DHCP + DNS)"]
    OPN ---|"em2 · OPT1 (clientes) 10.0.20.1/24\nDHCRelay → 10.0.10.10"| CLI["cliente · 10.0.20.168/24\nAlpine Linux 3.25 + XFCE\nIP por DHCP"]
```

### Plan de red y máquinas virtuales

| VM | Rol | SO / Imagen | Adaptadores VirtualBox | Red / IP |
| -- | --- | ----------- | ---------------------- | -------- |
| `OPNsense` | Firewall, router y DHCP Relay | `OPNsense-26.7-dvd-amd64.iso` | 1: `NAT` (`em0`)<br>2: Red interna `servidores` (`em1`)<br>3: Red interna `clientes` (`em2`) | WAN: `10.0.2.15/24` (DHCP NAT)<br>LAN (`servidores`): `10.0.10.1/24`<br>OPT1 (`clientes`): `10.0.20.1/24` |
| `Ubuntu-Server` (`srv-ubuntu`) | DHCP y DNS (`dnsmasq`) | `ubuntu-26.04.1-live-server-amd64.iso` | 1: Red interna `servidores` (`enp0s3`) | `10.0.10.10/24` (fija, GW `10.0.10.1`) |
| `Alpine` (`cliente`) | Cliente de prueba (y administración web temporal) | Alpine Linux 3.25 (`Virtual x86_64`) + XFCE | 1: Red interna `clientes` (`eth0`) | `10.0.20.100–200/24` (DHCP vía Relay; asignada `10.0.20.168`) |

## Pasos realizados

### 1. Software base

- **VirtualBox** (`virtualbox.org`).
- **OPNsense** (`opnsense.org`): `OPNsense-26.7-dvd-amd64.iso` (`1,96 GB`, extraída a `.iso`).
- **Ubuntu Server LTS** (`ubuntu.com`): `ubuntu-26.04.1-live-server-amd64.iso` (`2,73 GB`).
- **Alpine Linux** (`alpinelinux.org`): versión `Virtual x86_64` (3.25).

### 2. Creación e instalación de OPNsense

- VM `OPNsense`: `FreeBSD (64-bit)`, `3072 MB` RAM (se puede bajar a `2048 MB` tras instalar), `2` CPUs, disco `OPNsense.vdi` de `16 GB` dinámico (`IDE`), `VMSVGA 16 MB`.
- Tres adaptadores `Intel PRO/1000 MT Desktop`: `NAT` (`em0`), red interna `servidores` (`em1`), red interna `clientes` (`em2`).

![Configuración de la VM OPNsense en VirtualBox](./assets/opnsense-vm-config.jpg)

- Instalación en modo `Install (UFS)` (menor consumo de RAM que ZFS), teclado `Latin American`, disco `VBOX HARDDISK` de `16 GB` con *swap*, y cambio de contraseña de `root` (fuera del repositorio).
- Se quitó la ISO con la VM apagada desde **Configuración → Almacenamiento** y se verificó el arranque desde disco (`/dev/gpt/rootfs`).
- Desde el menú de consola:
  - `1) Assign interfaces`: `WAN` → `em0` (DHCP `10.0.2.15/24`), `LAN` → `em1`, `OPT1` → `em2` (sin LAGGs ni VLANs).
  - `2) Set interface IP address`: `LAN (em1)` en `10.0.10.1/24` y `OPT1 (em2)` en `10.0.20.1/24`, **ambas sin servidor DHCP local**.

### 3. Creación, instalación y configuración de Ubuntu Server (`dnsmasq`)

- VM `Ubuntu-Server` (`srv-ubuntu`): `2048 MB` RAM, `2` CPUs, disco `Ubuntu-Server.vdi` de `20 GB` SATA dinámico, Adaptador 1 en red interna `servidores` (`enp0s3`).
- IP estática en el instalador: `10.0.10.10/24`, gateway `10.0.10.1`, DNS `10.0.10.1`.
- LVM ajustado al máximo (`ubuntu-lv` `/` de `18.222G`, `/boot` de `1.771G`).
- Ubuntu Pro omitido, `OpenSSH server` habilitado y sin snaps extra.
- Actualización completa (`sudo apt update && sudo apt upgrade -y`), reinicio y snapshot **`ubuntu-limpio`** en VirtualBox.
- Instalación de `dnsmasq` (`sudo apt install dnsmasq -y`) y configuración en `/etc/dnsmasq.d/lab.conf`:

```ini
interface=enp0s3
bind-interfaces

# DNS
domain=lab.internal
no-resolv
server=10.0.10.1
host-record=srv-ubuntu.lab.internal,10.0.10.10

# DHCP para la red clientes (vía DHCP Relay de OPNsense)
dhcp-range=set:clientes,10.0.20.100,10.0.20.200,255.255.255.0,12h
dhcp-option=tag:clientes,option:router,10.0.20.1
dhcp-option=tag:clientes,option:dns-server,10.0.10.10
```

- Validación: `dnsmasq --test -C /etc/dnsmasq.d/lab.conf` → `syntax check OK.` y `systemctl is-active dnsmasq` → `active`.

### 4. Acceso a la Web GUI, DHCP Relay y firewall en OPNsense

- Para acceder a `https://10.0.10.1` sin depender del adaptador *Host-Only* de VirtualBox, se utilizó la VM Alpine (`cliente`) dentro de `servidores` con escritorio liviano (`setup-desktop xfce` + `apk add firefox`).
- En OPNsense 26.7 (omitiendo el *wizard* inicial):
  - **`Services → DHCRelay`**:
    - **Destination:** `srv-ubuntu` → `10.0.10.10`
    - **Relay:** habilitado en **`OPT1`** → destino `srv-ubuntu` (**Apply** aplicado; estado en verde).
  - **`Firewall → Rules → OPT1`**:
    - Regla `Pass` IPv4 (dirección `in`, protocolo `any`, destino `any`) para permitir comunicación y salida a Internet desde `clientes` durante la prueba funcional inicial. *(Ver [Mejoras pendientes](#mejoras-pendientes).)*

![DHCRelay activo en OPNsense apuntando a srv-ubuntu](./assets/opnsense-dhcrelay-active.png)

### 5. Cliente de prueba (Alpine Linux)

- VM `cliente` instalada en disco (`/dev/sda3`, `/boot` en `/dev/sda1`, kernel `7.3.11-0-virt`), ISO desmontada, XFCE + Firefox instalados.
- Se cambió el Adaptador 1 de `servidores` a **`clientes`** y se configuró `eth0` por DHCP en `/etc/network/interfaces`:

```sh
printf 'auto lo\niface lo inet loopback\n\nauto eth0\niface eth0 inet dhcp\n' > /etc/network/interfaces
rc-service networking restart
```

## Pruebas de verificación

### Desde `srv-ubuntu` (`10.0.10.10`, red `servidores`)

| Prueba | Resultado |
| ------ | --------- |
| `ping -c 4 google.com` | `4/4` recibidos, `0% packet loss`, `min/avg/max = 39.574/41.753/44.476 ms` (valida routing, NAT y DNS en OPNsense) |
| `dnsmasq --test -C /etc/dnsmasq.d/lab.conf` | `syntax check OK.` |
| `systemctl is-active dnsmasq` | `active` |

### Desde `cliente` Alpine (red `clientes`, vía DHCP Relay)

| Prueba | Resultado |
| ------ | --------- |
| Pedido DHCP (`rc-service networking restart` / `udhcpc`) | Lease **`10.0.20.168`** entregado por **`10.0.10.10`**, `lease time 43200` (12 h) |
| `ping -c 3 google.com` | `3/3` recibidos, `0% packet loss`, `min/avg/max = 38.584/40.563/43.225 ms` |
| `nslookup srv-ubuntu.lab.internal` | Respondido por `10.0.10.10:53` → **`10.0.10.10`** |

![Lease DHCP 10.0.20.168 obtenido desde 10.0.10.10 vía DHCP Relay](./assets/alpine-dhcp-relay-lease.jpg)

![Ping a google.com y nslookup de srv-ubuntu.lab.internal desde Alpine](./assets/alpine-ping-nslookup.jpg)

*(Pruebas previas desde `servidores` antes de mover Alpine a `clientes`: `ping -c 3 10.0.10.1` → `3/3`, `5.654 ms` avg; `ping -c 3 google.com` → `3/3`, `38.167 ms` avg.)*

## Problemas encontrados y cómo se resolvieron

| # | Problema | Causa | Solución |
| - | -------- | ----- | -------- |
| 1 | `WAN (em1)` aparecía sin IP y `LAN` quedó en `em0` (`192.168.1.1/24`) | OPNsense asigna por defecto la primera NIC (`em0`) como `LAN` y la segunda (`em1`) como `WAN`, pero en VirtualBox `em0` es `NAT` y `em1` es `servidores` | Reasignadas desde consola (`1) Assign interfaces`): `WAN` → `em0`, `LAN` → `em1`, `OPT1` → `em2` |
| 2 | La ISO de OPNsense no se podía desmontar en caliente al reiniciar | La unidad óptica seguía vinculada desde el arranque del instalador | Apagar la VM limpiamente, quitar la ISO en **Configuración → Almacenamiento** y verificar el arranque desde `/dev/gpt/rootfs` |
| 3 | `dnsmasq` no arrancaba inicialmente | Error de tipeo: `dhcp-renge` en lugar de `dhcp-range` en `/etc/dnsmasq.d/lab.conf` | Diagnosticado con `journalctl -u dnsmasq` / `dnsmasq --test` y corregido a `dhcp-range` |
| 4 | Advertencia `Failed to set DNS configuration: Link lo is loopback device.` en el log de `dnsmasq` | Hook post-arranque `resolvconf` de Ubuntu intentando registrar el stub local en `lo` (con `systemd-resolved` en `127.0.0.53:53`) | Con `interface=enp0s3` y `bind-interfaces`, `dnsmasq` escucha solo en `enp0s3` sin chocar con `systemd-resolved`; el aviso sobre `lo` es inofensivo |
| 5 | Log `no address range available for DHCP request via enp0s3` en `dnsmasq` | No hay rango DHCP definido para `10.0.10.0/24` (solo para `10.0.20.0/24`) | **Comportamiento esperado:** `srv-ubuntu` solo reparte IPs en `clientes` (`10.0.20.0/24`) cuando llegan vía DHCP Relay |
| 6 | Alpine no arrancaba | VM creada con perfil de 32 bits | Cambiar la versión del sistema operativo en VirtualBox a 64 bits |
| 7 | `eth0: No such device` en Alpine | Alpine no detectaba la placa de red virtual por defecto | Cambiar el adaptador en VirtualBox a `Intel PRO/1000 MT Desktop` |
| 8 | Máscara `/8` en Alpine | Se ingresó `255.255.255.0` cuando el instalador esperaba prefijo CIDR (`24`) | Corregir la configuración en `/etc/network/interfaces` |
| 9 | Sin ping al firewall (`ip neigh`: `FAILED`) | Nombre de red interna mal escrito en VirtualBox: `sevidores` | Renombrar la red interna a `servidores` |
| 10 | VirtualBox falló al crear red *Host-Only* (`E_FAIL 0x80004005`: `Could not find Host Interface Networking driver!`) | Driver `VBoxNetAdp6.inf` sin registrar correctamente en Windows | Registrado con `pnputil /add-driver "C:\Program Files\Oracle\VirtualBox\drivers\network\netadp6\VBoxNetAdp6.inf" /install` (`oem120.inf`) y creada la interfaz con `VBoxManage hostonlyif create`. Como Plan B más práctico, se administró OPNsense desde Alpine (XFCE + Firefox) dentro de `servidores` |

## Mejoras pendientes

- Restringir la regla de `OPT1` (que actualmente permite todo tráfico IPv4, con origen `*`):
  - Permitir `OPT1 net` → `10.0.10.10` en `TCP/UDP 53` (DNS).
  - Bloquear `OPT1 net` → `LAN net` (segmentación real de `servidores`).
  - Permitir `OPT1 net` → `any` (salida a Internet) y documentar el antes/después.
- Limitar el acceso a la Web GUI de OPNsense únicamente desde un equipo o red de administración autorizada.
- *(Opcional)* Verificar también el *lease* del lado servidor (`cat /var/lib/misc/dnsmasq.leases`) y deshabilitar servicios locales no usados en OPNsense si no se necesitan.

## Seguridad y sanitización

- [x] Sin contraseñas ni hashes en documentación o capturas
- [x] Sin claves privadas SSH/TLS ni *fingerprints* expuestos en las capturas subidas
- [x] Sin archivos `config.xml` exportados sin limpiar
- [x] Sin archivos `.iso`, `.vdi` ni capturas de tráfico (`.pcap`)
- [x] Sin nombres de usuario personales ni nombres de otras VMs ajenas al laboratorio
