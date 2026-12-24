# 01 — Armado del laboratorio

## Objetivo

Replicar, sobre infraestructura propia, el escenario típico de un engagement de Red Team: una máquina expuesta externamente con doble interfaz de red (pivot), que da acceso a un dominio interno de Active Directory. El objetivo de este documento es dejar registro del proceso completo — incluidos los errores reales y cómo se resolvieron — no solo el resultado final.

## 1. Elección de hypervisor

Se usó **virt-manager** sobre **libvirt/QEMU-KVM** en Arch Linux, en lugar de VMware Workstation o VirtualBox. Funcionalmente equivalente para este propósito, pero con una particularidad que generó el primer problema real del proyecto (ver sección 5).

## 2. Diseño de redes virtuales

Se crearon dos redes aisladas (sin NAT, sin forwarding a la red física) para separar el segmento "externo" del "interno", simulando una DMZ real:

| Red | Rango | DHCP | Propósito |
|---|---|---|---|
| `red-externa` | `192.168.50.0/24` | Desactivado | Simula lo que vería un atacante externo |
| `red-interna` | `10.10.10.0/24` | Desactivado | Red corporativa con el dominio AD |

Se dejó DHCP desactivado a propósito en ambas, para asignar IPs fijas manualmente en cada VM — tal como se configuraría en un entorno corporativo real con servidores críticos.

```bash
virsh net-define red-externa.xml
virsh net-start red-externa
virsh net-autostart red-externa
# (mismo proceso para red-interna)
```

## 3. Máquina atacante (Kali)

Conectada únicamente a `red-externa`, con IP estática asignada a mano:

```bash
sudo ip addr add 192.168.50.2/24 dev eth1
sudo ip link set eth1 up
```

Se mantuvo además una segunda interfaz temporal en la red `default` (NAT) para tener salida a internet durante el armado (descarga de paquetes, etc.), con la intención de removerla antes de operar el lab "en condiciones de examen".

## 4. Web-Server — el pivot dual-homed

Se usó **Metasploitable2** como Web-Server por su conjunto de servicios intencionalmente vulnerables, ideal para practicar explotación externa (documentado en profundidad en `02-recon-y-exploit.md`).

### Conversión de disco

La imagen se distribuye en formato `.vmdk` (VMware); se convirtió a `.qcow2` (nativo de QEMU) con:

```bash
qemu-img convert -O qcow2 Metasploitable.vmdk metasploitable2.qcow2
qemu-img info metasploitable2.qcow2   # validar integridad
```

### Configuración crítica: doble NIC

Es la única VM del lab con interfaces en **ambas** redes:

- NIC 1 → `red-externa` → `192.168.50.3`
- NIC 2 → `red-interna` → `10.10.10.5`

Dado que el kernel de Metasploitable2 es de 2008, se forzó el **OS type a "Generic or Unknown OS"** en virt-manager (en vez de perfiles modernos como "Generic Linux 2024"), y se configuró manualmente:

- Bus de disco: **IDE** (no virtio — el kernel no trae esos drivers)
- Modelo de red: **rtl8139** (no virtio-net)

IPs asignadas manualmente vía `/etc/network/interfaces` + `sudo /etc/init.d/networking restart` (Metasploitable2 no tiene `ip`/`dhclient` modernos).

## 5. Active Directory interno

### Domain Controller — Windows Server 2016

- IP estática `10.10.10.2`, DNS apuntando a sí mismo (`127.0.0.1`)
- Rol **Active Directory Domain Services** instalado vía Server Manager
- Promovido con **"Add a new forest"**, dominio raíz `lab.local`, nivel funcional 2016

### Application Server — Windows Server 2012 R2

- Edición **Standard (Server with a GUI)** — no Server Core, para facilitar la administración durante la práctica
- IP estática `10.10.10.3`, DNS apuntando al DC (`10.10.10.2`)
- Unido al dominio vía *System Properties → Change → Domain: `lab.local`*

### Employee-Machine — Windows 10 Enterprise LTSC 2021

- Misma lógica: IP `10.10.10.4`, DNS al DC, unión al dominio

## 6. Problemas reales encontrados (y su solución)

Esta sección documenta los errores concretos de la construcción — es la parte con más valor práctico del write-up.

### 6.1 — `virsh net-list --all` no mostraba ninguna red

**Síntoma:** las redes se veían perfectas en la GUI de virt-manager, pero `virsh net-list --all` devolvía una tabla vacía.

**Causa:** desfasaje entre contextos de conexión de libvirt. virt-manager opera por defecto sobre `qemu:///system` (requiere privilegios, usa bridges reales), mientras que `virsh` sin flags cae en `qemu:///session` (contexto de usuario, sin privilegios, networking limitado a NAT tipo slirp) — son namespaces de virtualización completamente separados en la misma máquina.

**Solución:**
```bash
virsh -c qemu:///system net-list --all      # confirmar el diagnóstico
echo 'export LIBVIRT_DEFAULT_URI="qemu:///system"' >> ~/.bashrc
```

### 6.2 — `ping` desde el Kali devolvía "Network is unreachable"

**Causa:** con DHCP desactivado en `red-externa` (decisión de diseño), la interfaz del Kali quedaba `UP` pero sin dirección IPv4 asignada.

**Solución:** asignación manual con `ip addr add`, más identificación de cuál interfaz (`eth0` vs `eth1`) correspondía a qué red, comparando MAC addresses entre la salida de `ip a` y la configuración de cada NIC en virt-manager.

### 6.3 — Fallo al unir el Employee-Machine al dominio ("usuario o contraseña inválida")

**Diagnóstico:** antes de asumir que la contraseña estaba mal, se aisló el problema probando las credenciales por fuera del wizard gráfico de "Unirse al dominio":

```cmd
net use \\10.10.10.2\c$ /user:lab\administrator *
```

Esto confirmó que las credenciales eran correctas (el comando se ejecutó sin error), lo que acotó el problema al formato específico del campo de usuario en el wizard gráfico. Reintentando con el formato exacto `lab\administrator` (en vez de solo `administrator`), la unión al dominio se completó sin problemas.

**Lección:** aislar la variable (¿son las credenciales o es el proceso que las consume?) ahorra tiempo de debugging — un patrón que se repite constantemente en troubleshooting de redes y sistemas.

## 7. Validación final

```powershell
# Desde el Domain Controller
Get-ADComputer -Filter *
```

Resultado esperado: listado de las 3 máquinas Windows como miembros del dominio (DC + App Server + Employee-Machine), confirmando que la fase de infraestructura está completa y lista para la fase de explotación.

---

**Siguiente paso:** [02 — Reconocimiento y explotación del Web-Server](02-recon-y-exploit.md)
