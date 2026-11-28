# NetBird

NetBird menyediakan overlay network untuk akses remote ke service internal tanpa membuka management port langsung ke internet.

## Model keamanan

- Device dan peer diberi identitas yang dikelola.
- Policy membatasi kelompok pengguna ke kelompok resource.
- Akses management interface hanya diberikan kepada peer yang diperlukan.
- Service tetap menggunakan autentikasi milik aplikasi.

## Validasi

```bash
netbird status
netbird version
ip addr show wt0
```

## Operasional

- Pantau status peer, relay, dan management service.
- Rotasi access token secara berkala.
- Cabut device yang sudah tidak digunakan.
- Gunakan policy least privilege.

## Troubleshooting

| Gejala | Pemeriksaan |
|---|---|
| Peer offline | `netbird status`, service, dan clock host |
| Tidak dapat mengakses service | policy, route, dan status peer |
| Koneksi lambat | relay usage dan kondisi network |
| Login gagal | identity provider, token, dan account status |
