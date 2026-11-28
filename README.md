# Homelab Infrastructure

Dokumentasi environment lab pribadi berbasis **Proxmox VE** untuk simulasi operasi infrastruktur, server, jaringan, monitoring, dan deployment aplikasi.

> Repository ini berisi dokumentasi dan contoh konfigurasi yang telah disanitasi. Tidak ada kredensial, token, IP publik, domain pribadi, atau data klien di dalam repository.

## Tujuan

- Menyediakan environment server terisolasi untuk praktik administrasi sistem.
- Mempelajari DNS, filtering, monitoring, remote access, virtualisasi, storage, dan deployment.
- Mendokumentasikan troubleshooting berdasarkan pengalaman operasional.
- Menyediakan referensi portofolio untuk posisi System Administrator dan IT Operations.

## Arsitektur

```mermaid
flowchart TB
    User[Perangkat pengguna] --> NetBird[NetBird overlay network]
    User --> Pihole[Pihole DNS]
    Pihole --> Proxmox[Proxmox VE host]
    Proxmox --> Pulse[Pulse monitoring]
    Proxmox --> Cockpit[Cockpit management]
    Proxmox --> Dokploy[Dokploy deployment]
    Proxmox --> MariaDB[(MariaDB)]
    Proxmox --> Storage[(Btrfs storage)]
```

## Teknologi

| Komponen | Fungsi |
|---|---|
| Proxmox VE | Virtualization host untuk VM, LXC container, storage, snapshot, dan network |
| Pihole | Internal DNS resolver dengan ad-blocking |
| Cockpit | Antarmuka administrasi server berbasis web |
| Pulse | Monitoring resource, availability, dan health service |
| NetBird | Secure overlay network untuk remote access |
| Dokploy | Platform deployment dan hosting aplikasi |
| MariaDB | Database lab dan latihan replikasi master-master |

## Dokumentasi

- [Arsitektur](docs/architecture.md)
- [Proxmox VE](docs/proxmox.md)
- [Pihole](docs/pihole.md)
- [Cockpit](docs/cockpit.md)
- [Pulse](docs/pulse.md)
- [NetBird](docs/netbird.md)
- [Dokploy](docs/dokploy.md)
- [MariaDB](docs/mariadb.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Operasi & pemeliharaan](docs/operations.md)

## Prinsip keamanan

1. Gunakan secret berbeda untuk setiap service.
2. Jangan menyimpan password, private key, token, webhook, atau certificate dalam Git.
3. Ganti seluruh hostname dan alamat pada contoh sebelum digunakan.
4. Batasi akses management interface melalui jaringan privat atau VPN.
5. Terapkan update terjadwal dan monitoring uptime.
6. Lakukan backup sebelum perubahan storage, network, dan replication.

## Status

Project ini berkembang terus. Dokumentasi menjelaskan kondisi terbaru, dan perubahan penting dicatat melalui commit serta release.</mm:think>