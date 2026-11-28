# Pulse

Pulse digunakan untuk monitoring health, availability, dan resource usage pada service di homelab.

## Fungsi

- Monitoring uptime dan response service.
- Pemeriksaan CPU, memory, disk, dan network.
- Deteksi service yang berhenti atau tidak responsif.
- Trend operasional untuk membantu capacity planning.

## Endpoint pemeriksaan

```bash
curl -fsS http://127.0.0.1:9001/api/health
systemctl status pulse-server
```

## Dokumenasi lokal

Untuk versi Pulse yang digunakan, simpan export dashboard sebagai dokumentasi internal. Pastikan export tidak memuat:

- Internal hostname yang sensitif.
- Token API.
- Alamat email.
- Data query atau label pelanggan.

## Alert yang relevan

| Service | Pemeriksaan | Dampak |
|---|---|---|
| Pihole | DNS query dan API health | Resolusi hostname terganggu |
| Cockpit | HTTPS health | Monitoring server terhambat |
| NetBird | Peer dan relay status | Akses remote terganggu |
| Dokploy | Deployment health | Service klien tidak dapat dipublikasikan |
| MariaDB | Port dan replication state | Data service tidak tersinkron |

## Troubleshooting

- Periksa timestamp dan timezone.
- Pastikan target health check dapat dijangkau dari monitoring node.
- Verifikasi resource container tidak sedang berada pada kondisi memory pressure.
- Uji endpoint dengan `curl` sebelum memeriksa dashboard.
