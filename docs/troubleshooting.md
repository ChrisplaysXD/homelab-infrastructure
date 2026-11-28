# Troubleshooting

## Metode pendekatan

1. Identifikasi gejala dan dampaknya.
2. Tetapkan scope: satu service, satu node, atau seluruh environment.
3. Periksa status service dan resource.
4. Periksa network path dari sumber masalah.
5. Baca log terbaru.
6. Terapkan perubahan terkecil.
7. Validasi hasil dan dokumentasikan akar penyebab.

## Perintah pemeriksaan umum

```bash
systemctl --failed
journalctl -p warning -n 100
ss -lntup
ip route
df -h
free -h
```

## Service tidak dapat diakses

1. Pastikan service aktif.
2. Pastikan aplikasi listen pada interface yang benar.
3. Periksa firewall.
4. Periksa route dan DNS.
5. Uji dari localhost, jaringan lokal, kemudian overlay network.
6. Periksa log aplikasi, bukan hanya log service manager.

## Resource habis

- Disk: identifikasi file, image, log, atau snapshot lama.
- Memory: identifikasi process utama dan cache yang tidak diperlukan.
- CPU: identifikasi workload, container limit, dan log rotation.
- I/O: periksa contention storage dan proses backup.

## Service yang gagal berulang

- Dokumentasikan symptom dan timestamp.
- Simpan log sebelum melakukan perubahan.
- Buat snapshot atau backup.
- Terapkan satu perubahan pada satu waktu.
- Verifikasi bahwa masalah benar-benar hilang.
- Tulis akar penyebab dan prosedur prevention.

##Escalation

Escalate jika data berisiko hilang, replication tidak dapat dipulihkan, akses pelanggan terganggu, atau perubahan membutuhkan tindakan pada shared production environment.
