# mysql-insurance-sales-analysis

Latihan analisis data produksi asuransi menggunakan **MySQL**: agregasi GWP per MO (marketing officer) dan cabang, cancellation rate, ranking, kontribusi, tren bulanan, serta pengecekan kualitas data.

## Isi repo

| File | Keterangan |
|---|---|
| `insert_ao.sql` | Membuat isi tabel `ao` |
| `jawaban_soal_18-25.sql` | Query analisis level menengah–lanjut (CASE WHEN, window function, CTE, self-join) |

## Struktur tabel

```sql
CREATE DATABASE IF NOT EXISTS dealer;
USE dealer;

CREATE TABLE ao (
    id INT AUTO_INCREMENT PRIMARY KEY,
    tanggal DATE,
    policyno VARCHAR(50),
    mo_code VARCHAR(20),
    mo_name VARCHAR(100),
    branch VARCHAR(50),
    astatus VARCHAR(30),           -- INFORCE / CLOSE
    transaction_type VARCHAR(30),  -- NEW / CANCELLATION / ENDORSEMENT
    produksi DECIMAL(18,2),
    gwp DECIMAL(18,2),             -- Gross Written Premium
    discount DECIMAL(18,2),
    deffered DECIMAL(18,2),
    regional VARCHAR(30)
);
```

## Analisis yang dibahas

1. **Dasar**: `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`, `DISTINCT`
2. **Filter lanjutan**: `BETWEEN`, `IN`, `LIKE`, fungsi tanggal (`MONTH`, `YEAR`)
3. **Agregasi**: `COUNT`, `SUM`, `GROUP BY`, `HAVING`, `DATE_FORMAT` untuk laporan bulanan
4. **Logika bisnis**:
   - Jumlah NEW vs CANCELLATION per MO (`SUM(CASE WHEN ...)`)
   - Cancellation rate per MO
   - GWP bersih vs GWP NEW per cabang
   - Kategori MO: Top / Medium / Low
5. **Lanjutan**:
   - Ranking MO (`RANK() OVER`)
   - MO terbaik per cabang (`PARTITION BY` + CTE)
   - Pertumbuhan GWP bulanan (`LAG`)
   - Kontribusi % GWP tiap MO (`SUM() OVER ()`)
   - Polis yang di-cancel lalu di-endorse kembali (self-join)
   - Cek kualitas data: MO dengan kode ganda (`GROUP_CONCAT`)

## Cara menjalankan

1. Pastikan MySQL Server **8.0 ke atas** sudah terpasang (dibutuhkan untuk window function).
2. Jalankan bagian **Struktur tabel** di atas.
3. Jalankan `insert_ao.sql` untuk mengisi data.
4. Buka `jawaban_soal_18-25.sql` dan jalankan query satu per satu.

## Tools

- MySQL Server 26.10
- MySQL Workbench 26.10
