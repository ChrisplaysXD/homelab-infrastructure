# MariaDB

MariaDB digunakan sebagai database pada lab, termasuk latihan replikasi master-master.

## Topologi replikasi

```mermaid
flowchart LR
    NodeA[MariaDB Node A - Master] -->|binlog| NodeB[MariaDB Node B - Master]
    NodeB -->|binlog| NodeA
```

Setiap node menjalankan `master-master`, sehingga perubahan dapat mengalir dua arah. Replication harus dipantau untuk memastikan kedua status running.

## Validasi master

```sql
SHOW MASTER STATUS;
SHOW BINARY LOG STATUS;
```

## Menghentikan dan memulai replication

```sql
STOP REPLICA;
START REPLICA;
SHOW REPLICA STATUS\G
```

## Status yang diharapkan

- `Slave_IO_Running: Yes`
- `Slave_SQL_Running: Yes`
- `Seconds_Behind_Master: 0`

MariaDB dapat menampilkan terminology `Replica_*`; sesuaikan nama status dengan versi yang digunakan.

## Troubleshooting replikasi

| Gejala | Penyebab umum |
|---|---|
| Connection refused | `bind-address` hanya listen di localhost |
| ERROR 1064 | Using MySQL-only `CHANGE REPLICATION SOURCE TO` |
| IO thread berhenti | Posisi log tidak sama atau kredensial replikasi salah |
| SQL thread berhenti | Schema atau data tidak konsisten |
| Lag meningkat | I/O lambat, network, atau query berat |

## Pemecahan masalah yang pernah dilakukan

1. Mengubah `bind-address` agar MariaDB dapat diakses dari node peer.
2. Mengambil `MASTER_LOG_FILE` dan `MASTER_LOG_POS` langsung dari `SHOW MASTER STATUS` pada node tujuan.
3. Menggunakan `CHANGE MASTER TO` yang kompatibel dengan MariaDB.
4. Memastikan table dan user replikasi tersedia pada kedua node.

## Backup

```bash
mariadb-dump --single-transaction --routines --triggers db_name > backup.sql
```

Simpan backup di lokasi terpisah dan uji restore secara berkala.
