# AD Red Team Lab

Laboratorio propio de práctica de Red Team, construido desde cero sobre **KVM/QEMU (virt-manager)** en Arch Linux, para entrenar el flujo completo de un engagement: reconocimiento externo → explotación → pivoting → ataques a Active Directory.

No es una guía genérica copiada de un curso: cada paso documentado acá fue efectivamente ejecutado y troubleshooteado en este entorno.

## Topología

![Topología del lab](assets/topologia.png)

| Máquina | IP(s) | Red | Rol |
|---|---|---|---|
| Kali Linux | `192.168.50.2` | `red-externa` | Atacante |
| Web-Server (Metasploitable2) | `192.168.50.3` / `10.10.10.5` | `red-externa` + `red-interna` | Pivot dual-homed |
| Domain Controller | `10.10.10.2` | `red-interna` | Windows Server 2016 — `lab.local` |
| Application Server | `10.10.10.3` | `red-interna` | Windows Server 2012 R2 (domain-joined) |
| Employee-Machine | `10.10.10.4` | `red-interna` | Windows 10 LTSC (domain-joined) |

La idea central es la **configuración dual-homed** del Web-Server: es la única máquina con un pie en cada red, por lo que comprometerla es el único camino posible hacia el dominio interno. Ni el DC, ni el App Server, ni el Employee-Machine son alcanzables directamente desde el Kali.

## Stack usado

- **Hypervisor:** virt-manager / libvirt / QEMU-KVM (no VMware ni VirtualBox)
- **Redes virtuales:** 2 redes aisladas tipo "Isolated network" (sin NAT), creadas en `qemu:///system`
- **Atacante:** Kali Linux
- **Pivot:** Metasploitable2 (convertido de `.vmdk` a `.qcow2`)
- **Dominio:** Active Directory `lab.local`, Windows Server 2016 / 2012 R2 / 10 LTSC

## Roadmap de documentación

- [x] **[01 — Armado del laboratorio](docs/01-lab-setup.md)**: redes virtuales, VMs, pivot dual-homed, Active Directory
- [ ] 02 — Reconocimiento y escaneo del Web-Server (en progreso)
- [ ] 03 — Explotación externa y post-explotación
- [ ] 04 — Pivoting, enumeración y ataques a Active Directory
- [ ] 05 — Lecciones aprendidas / cheatsheet final

## Disclaimer

Todo el contenido de este repositorio corresponde a un entorno **100% propio y aislado**, armado para práctica personal. No contiene material de ningún examen o curso con acuerdo de confidencialidad — es documentación original de un lab construido desde cero, sin copiar contenido de terceros.
