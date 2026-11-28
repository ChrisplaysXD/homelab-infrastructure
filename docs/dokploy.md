# Dokploy

Dokploy digunakan sebagai platform deployment aplikasi untuk kebutuhan tim dan klien.

## Peran dalam homelab

- Menyediakan environment deployment berbasis container.
- Mempermudah deployment aplikasi dan konfigurasi environment.
- Mendukung kebutuhan hosting project internal maupun situs klien.
- Integrasi dengan storage dan network pada Proxmox host.

## Deployment lifecycle

1. Menentukan image, port, volume, dan environment variable.
2. Membuat konfigurasi non-sensitive dalam repository.
3. Menyimpan secret melalui secret manager atau UI terproteksi.
4. Deploy ke environment pengujian.
5. Melakukan health check dan monitoring.
6. Promote ke production setelah verifikasi.
7. Menjadwalkan backup dan review konfigurasi.

## Praktik aman

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
docker compose config
curl -fsS http://127.0.0.1:3000
```

- Jangan commit `.env` yang berisi secret.
- Gunakan reference variabel, bukan nilainya, dalam contoh konfigurasi.
- Batasi port yang dipublikasikan hanya jika diperlukan.
- Pisahkan environment development, staging, dan production.

## Troubleshooting

| Gejala | Pemeriksaan |
|---|---|
| Container unhealthy | `docker inspect`, health check, dan application log |
| Domain tidak terbuka | DNS, proxy, TLS, dan port mapping |
| Deploy gagal | image availability, storage, dan resource limit |
| Service lambat | CPU, memory, I/O, dan log aplikasi |
