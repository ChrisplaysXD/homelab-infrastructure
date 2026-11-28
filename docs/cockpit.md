# Cockpit

Cockpit menyediakan console administrasi server berbasis web untuk mengelola service, log, storage, network, dan account pada Linux host.

## Opening

```bash
systemctl enable --now cockpit.socket
ss -lntp | grep 9090
curl -I http://127.0.0.1:9090
```

## Pengaturan

- Gunakan HTTPS ketika diakses di luar loopback.
- Batasi akses melalui firewall dan network overlay.
- Buat account administratif dengan password yang kuat.
- Nonaktifkan login yang tidak diperlukan.

```bash
systemctl disable --now cockpit.socket
```

## Monitoring dasar

```bash
journalctl -u cockpit
systemctl --failed
df -h
free -h
```

## Troubleshooting

| Gejala | Pemeriksaan |
|---|---|
| Halaman tidak terbuka | status `cockpit.socket`, firewall, dan port |
| Login gagal | user Linux, expired account, dan log audit |
| Performance lambat | resource host, browser cache, dan log service |
| Koneksi terputus | route overlay network dan session service |
