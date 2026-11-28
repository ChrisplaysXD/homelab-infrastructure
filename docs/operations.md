# Operasi dan Pemeliharaan

## Checklist harian

- Periksa service yang gagal pada semua node.
- Periksa availability Probe dan resource threshold.
- Periksa replication state untuk database.
- Periksa container yang restart atau处于 unhealthy.
- Tinjau event storage dan capacity.

## Checklist mingguan

- Review update package yang tertunda.
- Verifikasi backup terbaru dan readability.
- Review access peer dan credential yang tidak terpakai.
- Bersihkan image, log, dan snapshot lama sesuai retention policy.
- Dokumentasikan perubahan dan incidents.

## Checklist bulanan

- Uji restore backup pada environment terpisah.
- Review privilege dan service account.
- Review firewall, exposure port, dan certificate.
- Verifikasi alerting dan rotation log.
- Update dokumentasi sesuai perubahan environment.

## Change management

Setiap perubahan besar harus memiliki:

1. Tujuan dan scope.
2. Dampak dan rollback plan.
3. Snapshot atau backup.
4. Langkah implementasi yang dapat direproduksi.
5. Validasi setelah perubahan.
6. Dokumentasi hasil.

## Backup

- Snapshot Proxmox untuk perubahan singkat.
- Backup aplikasi melalui mekanisme native masing-masing service.
- Backup database menggunakan tool yang mempertahankan konsistensi data.
- Minimal satu salinan berada di host atau media terpisah.

## Disaster recovery

1. Nilaikan data dan service yang terdampak.
2. Pulihkan base image atau virtual machine.
3. Pulihkan application configuration dari secret store.
4. Pulihkan data dari backup terverifikasi.
5. Jalankan health check dan periksa integritas.
6. Dokumentasikan insiden dan tindakan perbaikan.
