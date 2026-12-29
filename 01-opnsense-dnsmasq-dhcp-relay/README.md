# Proyecto 01: Red segmentada con OPNsense, dnsmasq (DHCP/DNS) y DHCP Relay

## Estado

- [x] Instalación de herramientas base (VirtualBox, ISOs descargadas)
- [x] Creación e instalación de OPNsense (firewall/router)
- [x] Instalación y configuración de Ubuntu Server (`dnsmasq`: DHCP + DNS)
- [x] Configuración de DHCP Relay y reglas de firewall en OPNsense
- [ ] Configuración de Alpine Linux como cliente de prueba *(escritorio XFCE + Firefox listos; falta pasar a la red `clientes`)*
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

### 4. Instalación y configuración de Ubuntu Server (`dnsmasq`)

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

- Validación y estado:
  - `dnsmasq --test -C /etc/dnsmasq.d/lab.conf` → `syntax check OK.`
  - `sudo systemctl restart dnsmasq` / `systemctl status dnsmasq` → `active (running)`
  - Log confirma rango DHCP `10.0.20.100 -- 10.0.20.200` (`12h`), sockets en `enp0s3` y upstream `10.0.10.1#53`.
  - Log `no address range available for DHCP request via enp0s3`: comportamiento esperado, porque no hay pool DHCP configurado para `10.0.10.0/24` (solo para `10.0.20.0/24`, que llegará vía DHCP Relay).

### 5. Configuración de DHCP Relay y reglas de firewall

- Para acceder a la Web GUI de OPNsense (`https://10.0.10.1`) desde Windows se intentó crear una red *Host-Only* y, ante las trabas de VirtualBox, se aplicó el **Plan B**: usar una VM **Alpine Linux** (`cliente`) con escritorio **XFCE + Firefox** dentro de `servidores` como puesto de administración para abrir el panel web.
- En la Web GUI de OPNsense 26.7 se omitió el *wizard* inicial (clic en el logo) y se configuró:
  - **`Services → DHCRelay`**:
    - **Destination:** `srv-ubuntu` → `10.0.10.10`
    - **Relay:** habilitado en **`OPT1`** → destino `srv-ubuntu` (**Apply** aplicado; estado en verde).
  - **`Firewall → Rules → OPT1`**:
    - Regla `Pass` IPv4 (dirección `in`, protocolo `any`, destino `any`) para permitir la comunicación/salida de la red `clientes` durante las pruebas iniciales *(debe confirmarse el botón **Apply**; luego se puede restringir para documentar el antes/después de segmentación)*.

![DHCRelay activo en OPNsense apuntando a srv-ubuntu](./assets/opnsense-dhcrelay-active.png)

### 6. Cliente de prueba (Alpine Linux) *(en curso)*

- VM `cliente` instalada en disco (`/dev/sda3`, `/boot` en `/dev/sda1`, kernel `7.3.11-0-virt`), ISO desmontada y entorno gráfico instalado (`setup-desktop xfce` + `apk add firefox`).
- Pruebas iniciales desde `servidores` (`eth0`) exitosas tras resolver el fallo ARP inicial:
  - `ping -c 3 10.0.10.1` → `3/3`, `0% packet loss`, `min/avg/max = 3.588/5.654/8.425 ms`.
  - `ping -c 3 google.com` → `3/3`, `0% packet loss`, `min/avg/max = 34.463/38.167/41.286 ms`.
- *Pendiente:* cambiar el Adaptador 1 de Alpine de `servidores` a **`clientes`**, asegurar DHCP en `eth0` y ejecutar las pruebas end-to-end (IP por DHCP Relay en `10.0.20.100–200`, *lease* en `srv-ubuntu`, DNS interno `srv-ubuntu.lab.internal` y salida a Internet).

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
| 3 | Advertencia `Failed to set DNS configuration: Link lo is loopback device.` en el log de `dnsmasq` (y posible conflicto con `systemd-resolved` en puerto 53) | El script post-arranque `resolvconf` de Ubuntu intenta registrar el DNS local en la interfaz `lo`, y `systemd-resolved` ocupa `127.0.0.53:53` | Se configuró `interface=enp0s3` y `bind-interfaces` para que `dnsmasq` escuche solo en `enp0s3` sin chocar con `systemd-resolved`. El aviso de `resolvconf` sobre `lo` es inofensivo: `dnsmasq` queda `active (running)` escuchando correctamente en `10.0.10.10` |
| 4 | Mensaje `no address range available for DHCP request via enp0s3` en `systemctl status dnsmasq` | No hay rango DHCP definido para la subred `10.0.10.0/24` (solo para `10.0.20.0/24`) | **Comportamiento esperado** (no es un fallo): `srv-ubuntu` no debe repartir IPs en `servidores`; solo responderá a las solicitudes DHCP de `clientes` (`10.0.20.0/24`) reenviadas por OPNsense vía DHCP Relay |
| 5 | VirtualBox falla al crear red *Host-Only* con `E_FAIL (0x80004005)`: `Could not find Host Interface Networking driver!` | Controlador `VBoxNetAdp6.inf` no registrado/instalado correctamente en Windows | Se registró el driver con `pnputil /add-driver "C:\Program Files\Oracle\VirtualBox\drivers\network\netadp6\VBoxNetAdp6.inf" /install` (`oem120.inf`) y se creó la interfaz con `VBoxManage hostonlyif create` (`VirtualBox Host-Only Ethernet Adapter #2`). Como la configuración manual tampoco resultó práctica para el acceso, se usó el **Plan B**: VM Alpine Linux (`cliente`) con escritorio dentro de `servidores` para abrir `https://10.0.10.1` |
| 6 | Primer `ping -c 3 10.0.10.1` desde Alpine dio `100% packet loss` y `ip neigh` mostró `10.0.10.1 dev eth0 ... FAILED` | Fallo de resolución ARP inicial entre `cliente` y OPNsense | Tras estabilizar/ajustar la conectividad en `servidores`, el ping a `10.0.10.1` (3/3, ~5,65 ms) y a `google.com` (3/3, ~38,17 ms) funcionó con `0% packet loss` |

## Seguridad y sanitización antes de subir

- [ ] Sin contraseñas ni hashes en docs o capturas
- [ ] Sin claves privadas SSH/TLS
- [ ] Sin archivos `config.xml` exportados sin limpiar
- [ ] Sin archivos `.iso`, `.vdi` ni dumps de tráfico (`.pcap`)
