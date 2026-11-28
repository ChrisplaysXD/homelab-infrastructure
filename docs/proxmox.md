# Proxmox VE

Proxmox VE digunakan sebagai virtualization host untuk lab. Environment ini menjalankan LXC container untuk DNS, monitoring, remote access, deployment, dan database.

## Resource plan

| Resource | Nilai |
|---|---|
| CPU | 8 vCPU |
| RAM | 16 GiB |
| Storage | Local Btrfs |
| Network | Bridge dan NetBird overlay |

## Container utama

| ID | Nama | Peran |
|---|---|---|
| 101 | pihole | DNS resolver dan ad-blocking |
| 102 | pulse | Monitoring infrastructure |
| 103 | cockpit | Server management console |
| 104 | netbird | Overlay network dan remote access |

## Pembuatan container

Gunakan template yang sudah diperbarui dan tentukan konfigurasi secara eksplisit.

```bash
pct create 101 local:vztmpl/debian-12-standard_12.7-1_amd64.tar.zst \
  --hostname pihole \
  --cores 2 \
  --memory 2048 \
  --swap 512 \
  --rootfs local-btrfs:8 \
  --net0 name=eth0,bridge=vmbr0,ip=dhcp,type=veth \
  --unprivileged 1 \
  --features nesting=1
```

Sesuaikan ID, template, bridge, dan ukuran resource sebelum digunakan.

## Snapshot dan backup

```bash
pct snapshot 101 pre-network-change
pct rollback 101 pre-network-change
vzdump 101 --mode snapshot --compress zstd --storage local-btrfs
```

## Validasi

```bash
pct status 101
pct config 101
pct exec 101 -- systemctl --failed
pvesm status
```

## Keamanan dan Kebersihan

- Update package secara terjadwal dan reboot terjadwal.
- Gunakan snapshot sebelum perubahan besar.
- Simpan backup di media atau host terpisah.
- Jangan menaruh credential Proxmox di repository.
