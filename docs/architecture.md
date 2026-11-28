# Arsitektur

## Topologi

```mermaid
flowchart LR
    subgraph Client[Perangkat klien]
        Laptop[Laptop]
        Phone[Perangkat mobile]
    end

    subgraph Network[Overlay network]
        NetBird[NetBird]
    end

    subgraph Host[Proxmox VE host]
        Pihole[Pihole LXC]
        Cockpit[Cockpit LXC]
        Pulse[Pulse LXC]
        Dokploy[Dokploy LXC]
        MariaDB[MariaDB LXC]
        Storage[(Local Btrfs)]
    end

    Laptop --> NetBird
    Phone --> NetBird
    NetBird --> Cockpit
    NetBird --> Dokploy
    Pihole --> Host
    Pulse --> Pihole
    Pulse --> MariaDB
    Dokploy --> MariaDB
    Host --> Storage
```

## Pola deployment

- Satu physical host menjalankan Proxmox VE.
- LXC container dipakai untuk service yang ringan dan mudah direplikasi.
- Virtual machine digunakan ketika diperlukan kernel atau isolation berbeda.
- Local Btrfs menyimpan disk, container, dan backup.
- NetBird menjadi jalur akses management yang tidak bergantung pada port publik langsung.
- Pulse memeriksa health service dan konsumsi sumber daya.
- Dokploy menjadi control plane deployment aplikasi.

## Prinsip desain

- Least privilege untuk akses service.
- Management interface tidak diekspos langsung ke internet.
- Konfigurasi disimpan sebagai Infrastructure as Code atau template lokal yang tidak mengandung secret.
- Perubahan besar selalu disertai snapshot atau backup.
- Dokumentasi menggunakan hostname generik seperti `lab.example.com`.
