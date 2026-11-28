# Pihole

Pihole menyediakan DNS resolution internal dan pemblokiran iklan untuk environment lab.

## Peran

- Menerima query DNS dari perangkat yang diarahkan ke resolver internal.
- Menerapkan blocking list untuk domain yang tidak diperlukan.
- Menyediakan metrics cache, query type, dan client activity.

## Instalasi ringkas

Ikuti dokumentasi resmi Pihole untuk versi Debian yang digunakan. Setelah instalasi:

```bash
pihole -v
pihole status
pihole -t
```

## Konfigurasi DNS

Arahkan DNS upstream ke resolver yang dapat diandalkan. Untuk pengujian resolution:

```bash
dig @127.0.0.1 example.com
dig @127.0.0.1 blocked.example
```

## Operasional

- Update blocklist secara berkala.
- Pantau ukuran cache dan query rate.
- Batasi access ke management interface melalui jaringan privat atau overlay network.
- Backup konfigurasi denganQE exception.

## Troubleshooting

| Gejala | Pemeriksaan |
|---|---|
| DNS tidak resolve | `pihole status`, `/etc/resolv.conf`, firewall, dan route |
| Blocking tidak bekerja | status gravity database dan regex config |
| Slow query | cache size, load CPU, dan upstream latency |
| Management tidak dapat diakses | bind address, service status, dan ACL network |
