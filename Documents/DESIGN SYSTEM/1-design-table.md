# 1-design-table — KASANA - Desain Tabel Database

- Sumber ERD: `Documents/ERD/1-erd-final.md`
- Sumber PRD: `Documents/PRD/1-prd-utama.md` … `9-prd-asisten.md`
- Status: Draft v1 — 2026-12-29
- Dialek SQL acuan: PostgreSQL 15+ (standar SQL; dapat disesuaikan untuk MySQL 8+ / SQLite)
- Cakupan: 5 tabel (`USER`, `PROFIL_USAHA`, `PENGATURAN`, `TRANSAKSI`, `BARANG_STOK`)

## Ringkasan

ERD final memiliki 5 entitas relasional dengan relasi `USER` 1:0..1 ke `PROFIL_USAHA` dan `PENGATURAN`, serta 1:N ke `TRANSAKSI` dan `BARANG_STOK`. Tidak ada tabel master kategori, tabel turunan (ringkasan/skor/notifikasi/rekomendasi/simulasi), maupun tabel sesi login.

| Tabel | Entitas ERD | Relasi ke `USER` | Kolom | Index tambahan |
|---|---|---|---|---|
| `USER` | `USER` | — | 8 | `email` (UNIQUE) |
| `PROFIL_USAHA` | `PROFIL_USAHA` | 1:0..1 (`user_id` UNIQUE) | 9 | — |
| `PENGATURAN` | `PENGATURAN` | 1:0..1 (`user_id` UNIQUE) | 4 | — |
| `TRANSAKSI` | `TRANSAKSI` | 1:N | 7 | `(user_id, tanggal)` |
| `BARANG_STOK` | `BARANG_STOK` | 1:N | 8 | `user_id` |

## Konvensi

- **ID**: `VARCHAR(64)`, diisi aplikasi (UUID untuk data pengguna, prefiks `demo-` untuk data contoh). Tidak memakai auto-increment.
- **Nominal Rupiah**: `BIGINT` (bilangan bulat Rupiah sesuai Keputusan Skema ERD/PRD; bukan `DECIMAL`, karena tidak ada pecahan sen).
- **Enum**: divalidasi dengan `CHECK` (bukan tipe `ENUM` agar portabel).
- **Waktu**: hanya `USER.created_at`; `TRANSAKSI` dan `BARANG_STOK` tidak punya kolom waktu sesuai ERD.
- **Isolasi data**: semua tabel bisnis memiliki `user_id` FK ke `USER.id` dengan `ON DELETE CASCADE`.
- **Data turunan tidak disimpan**: status stok, nilai stok, ringkasan, skor, notifikasi, hasil rekomendasi/simulasi dihitung runtime.
- **Kategori transaksi statis** (`lib/categories.ts`) bukan tabel master; disimpan sebagai ID di `TRANSAKSI.kategori` dan divalidasi bersama `jenis`.

## Detail Tabel

### 1. `USER`

| Kolom | Tipe | Null | Default | Constraint | Keterangan |
|---|---|---|---|---|---|
| `id` | `VARCHAR(64)` | NO | — | `PRIMARY KEY` | UUID pengguna; prefiks `demo-` untuk data contoh |
| `nama` | `VARCHAR(100)` | NO | — | `NOT NULL` | Nama pengguna |
| `email` | `VARCHAR(255)` | NO | — | `NOT NULL`, `UNIQUE`, `CHECK (email = lower(email))` | Login; dinormalisasi lowercase; `demo@kasana.id` dicadangkan untuk akun demo |
| `password_hash` | `VARCHAR(255)` | NO | — | `NOT NULL` | Hash PBKDF2-SHA256; password asli tidak disimpan |
| `salt` | `VARCHAR(255)` | NO | — | `NOT NULL` | Salt acak |
| `hash_iterations` | `INTEGER` | NO | `60000` | `CHECK (hash_iterations > 0)` | Jumlah iterasi hashing (60.000) |
| `is_demo` | `BOOLEAN` | NO | `FALSE` | `NOT NULL` | Penanda akun demo; satu akun demo per perangkat (email unik) |
| `created_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP` | `NOT NULL` | Waktu pendaftaran akun |

### 2. `PROFIL_USAHA`

| Kolom | Tipe | Null | Default | Constraint | Keterangan |
|---|---|---|---|---|---|
| `id` | `VARCHAR(64)` | NO | — | `PRIMARY KEY` | UUID profil |
| `user_id` | `VARCHAR(64)` | NO | — | `NOT NULL`, `UNIQUE`, `FOREIGN KEY → USER(id) ON DELETE CASCADE` | Relasi 1:0..1; satu akun satu usaha |
| `nama_usaha` | `VARCHAR(60)` | NO | — | `CHECK (char_length(trim(nama_usaha)) BETWEEN 2 AND 60)` | Wajib 2–60 setelah trim |
| `nama_pemilik` | `VARCHAR(60)` | YES | `NULL` | `CHECK (nama_pemilik IS NULL OR char_length(trim(nama_pemilik)) <= 60)` | Opsional, maks 60 setelah trim |
| `jenis_usaha` | `VARCHAR(20)` | NO | — | `CHECK (jenis_usaha IN ('kuliner','retail','jasa','fashion','kerajinan','pertanian','lainnya'))` | 7 jenis tetap |
| `kas_awal` | `BIGINT` | NO | `0` | `CHECK (kas_awal >= 0)` | Rupiah |
| `biaya_tetap` | `BIGINT` | NO | — | `CHECK (biaya_tetap > 0)` | Rupiah per bulan; wajib > 0 |
| `target_laba` | `BIGINT` | NO | `0` | `CHECK (target_laba >= 0)` | Rupiah per bulan; `0` = target nonaktif |

### 3. `PENGATURAN`

| Kolom | Tipe | Null | Default | Constraint | Keterangan |
|---|---|---|---|---|---|
| `id` | `VARCHAR(64)` | NO | — | `PRIMARY KEY` | UUID pengaturan |
| `user_id` | `VARCHAR(64)` | NO | — | `NOT NULL`, `UNIQUE`, `FOREIGN KEY → USER(id) ON DELETE CASCADE` | Relasi 1:0..1 |
| `tema` | `VARCHAR(5)` | NO | `'light'` | `CHECK (tema IN ('light','dark'))` | Default `'light'` bila baris belum ada |

### 4. `TRANSAKSI`

| Kolom | Tipe | Null | Default | Constraint | Keterangan |
|---|---|---|---|---|---|
| `id` | `VARCHAR(64)` | NO | — | `PRIMARY KEY` | UUID transaksi |
| `user_id` | `VARCHAR(64)` | NO | — | `NOT NULL`, `FOREIGN KEY → USER(id) ON DELETE CASCADE` | Pemilik transaksi |
| `tanggal` | `DATE` | NO | — | `NOT NULL` | Tanggal transaksi; boleh di luar bulan input |
| `jenis` | `VARCHAR(10)` | NO | — | `CHECK (jenis IN ('masuk','keluar'))` | Jenis arus kas |
| `kategori` | `VARCHAR(20)` | NO | — | `CHECK` kombinasi `jenis`–`kategori` (lihat bawah) | ID kategori statis |
| `nominal` | `BIGINT` | NO | — | `CHECK (nominal > 0)` | Rupiah, bilangan bulat |
| `catatan` | `VARCHAR(160)` | YES | `NULL` | `CHECK (catatan IS NULL OR char_length(catatan) <= 160)` | Opsional, maks 160 karakter |

Aturan kombinasi `jenis`–`kategori`:

| `jenis` | `kategori` yang valid |
|---|---|
| `masuk` | `penjualan`, `jasa`, `lain_masuk` |
| `keluar` | `bahan_baku`, `kemasan`, `transport`, `komisi`, `promosi`, `peralatan`, `gaji`, `sewa`, `listrik`, `lain_keluar` |

Index: `idx_transaksi_user_tanggal (user_id, tanggal)` untuk daftar per periode, laporan, dan cari/filter. Tidak ada `created_at`/`updated_at`.

### 5. `BARANG_STOK`

| Kolom | Tipe | Null | Default | Constraint | Keterangan |
|---|---|---|---|---|---|
| `id` | `VARCHAR(64)` | NO | — | `PRIMARY KEY` | UUID item stok |
| `user_id` | `VARCHAR(64)` | NO | — | `NOT NULL`, `FOREIGN KEY → USER(id) ON DELETE CASCADE` | Pemilik stok |
| `nama_barang` | `VARCHAR(80)` | NO | — | `CHECK (char_length(trim(nama_barang)) BETWEEN 2 AND 80)` | Wajib 2–80 setelah trim |
| `satuan` | `VARCHAR(20)` | NO | `'pcs'` | `CHECK (char_length(trim(satuan)) BETWEEN 1 AND 20)` | Wajib; default `'pcs'` |
| `jumlah` | `INTEGER` | NO | `0` | `CHECK (jumlah >= 0)` | Qty; tidak pernah negatif |
| `batas_minimum` | `INTEGER` | NO | `0` | `CHECK (batas_minimum >= 0)` | Ambang status menipis |
| `harga_modal` | `BIGINT` | NO | — | `CHECK (harga_modal > 0)` | Rupiah per satuan |
| `harga_jual` | `BIGINT` | NO | `0` | `CHECK (harga_jual >= 0)` | Rupiah per satuan; `0` valid untuk bahan baku |

Index: `idx_barang_stok_user (user_id)`. Status (`Habis`/`Menipis`/`Aman`) dan nilai stok tidak disimpan sebagai kolom.

## Relasi & Integritas

| Relasi | Kardinalitas | Implementasi |
|---|---|---|
| `USER` → `PROFIL_USAHA` | 1:0..1 | `PROFIL_USAHA.user_id UNIQUE` + FK `ON DELETE CASCADE` |
| `USER` → `PENGATURAN` | 1:0..1 | `PENGATURAN.user_id UNIQUE` + FK `ON DELETE CASCADE` |
| `USER` → `TRANSAKSI` | 1:N | FK `ON DELETE CASCADE` + index `(user_id, tanggal)` |
| `USER` → `BARANG_STOK` | 1:N | FK `ON DELETE CASCADE` + index `(user_id)` |
| `BARANG_STOK` ↔ `TRANSAKSI` | — | Tidak ada FK (pembelian stok tidak otomatis membuat transaksi) |

## DDL PostgreSQL

```sql
CREATE TABLE "user" (
    id              VARCHAR(64)  PRIMARY KEY,
    nama            VARCHAR(100) NOT NULL,
    email           VARCHAR(255) NOT NULL UNIQUE
                    CHECK (email = lower(email)),
    password_hash   VARCHAR(255) NOT NULL,
    salt            VARCHAR(255) NOT NULL,
    hash_iterations INTEGER      NOT NULL DEFAULT 60000
                    CHECK (hash_iterations > 0),
    is_demo         BOOLEAN      NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE profil_usaha (
    id           VARCHAR(64) PRIMARY KEY,
    user_id      VARCHAR(64) NOT NULL UNIQUE
                 REFERENCES "user"(id) ON DELETE CASCADE,
    nama_usaha   VARCHAR(60) NOT NULL
                 CHECK (char_length(trim(nama_usaha)) BETWEEN 2 AND 60),
    nama_pemilik VARCHAR(60)
                 CHECK (nama_pemilik IS NULL OR char_length(trim(nama_pemilik)) <= 60),
    jenis_usaha  VARCHAR(20) NOT NULL
                 CHECK (jenis_usaha IN ('kuliner', 'retail', 'jasa', 'fashion',
                                        'kerajinan', 'pertanian', 'lainnya')),
    kas_awal     BIGINT NOT NULL DEFAULT 0 CHECK (kas_awal >= 0),
    biaya_tetap  BIGINT NOT NULL CHECK (biaya_tetap > 0),
    target_laba  BIGINT NOT NULL DEFAULT 0 CHECK (target_laba >= 0)
);

CREATE TABLE pengaturan (
    id      VARCHAR(64) PRIMARY KEY,
    user_id VARCHAR(64) NOT NULL UNIQUE
            REFERENCES "user"(id) ON DELETE CASCADE,
    tema    VARCHAR(5) NOT NULL DEFAULT 'light'
            CHECK (tema IN ('light', 'dark'))
);

CREATE TABLE transaksi (
    id       VARCHAR(64) PRIMARY KEY,
    user_id  VARCHAR(64) NOT NULL
             REFERENCES "user"(id) ON DELETE CASCADE,
    tanggal  DATE NOT NULL,
    jenis    VARCHAR(10) NOT NULL CHECK (jenis IN ('masuk', 'keluar')),
    kategori VARCHAR(20) NOT NULL,
    nominal  BIGINT NOT NULL CHECK (nominal > 0),
    catatan  VARCHAR(160)
             CHECK (catatan IS NULL OR char_length(catatan) <= 160),
    CONSTRAINT chk_transaksi_jenis_kategori CHECK (
        (jenis = 'masuk' AND kategori IN ('penjualan', 'jasa', 'lain_masuk'))
        OR (jenis = 'keluar' AND kategori IN ('bahan_baku', 'kemasan', 'transport',
                                              'komisi', 'promosi', 'peralatan',
                                              'gaji', 'sewa', 'listrik', 'lain_keluar'))
    )
);

CREATE INDEX idx_transaksi_user_tanggal ON transaksi (user_id, tanggal);

CREATE TABLE barang_stok (
    id            VARCHAR(64) PRIMARY KEY,
    user_id       VARCHAR(64) NOT NULL
                  REFERENCES "user"(id) ON DELETE CASCADE,
    nama_barang   VARCHAR(80) NOT NULL
                  CHECK (char_length(trim(nama_barang)) BETWEEN 2 AND 80),
    satuan        VARCHAR(20) NOT NULL DEFAULT 'pcs'
                  CHECK (char_length(trim(satuan)) BETWEEN 1 AND 20),
    jumlah        INTEGER NOT NULL DEFAULT 0 CHECK (jumlah >= 0),
    batas_minimum INTEGER NOT NULL DEFAULT 0 CHECK (batas_minimum >= 0),
    harga_modal   BIGINT NOT NULL CHECK (harga_modal > 0),
    harga_jual    BIGINT NOT NULL DEFAULT 0 CHECK (harga_jual >= 0)
);

CREATE INDEX idx_barang_stok_user ON barang_stok (user_id);
```

## Catatan Implementasi

- `USER` adalah reserved word di PostgreSQL sehingga ditulis `"user"`; di MySQL/SQLite gunakan backtick atau nama tabel `app_user`.
- Constraint `CHECK (email = lower(email))` menjaga normalisasi lowercase; aplikasi tetap menormalisasi sebelum insert.
- `email = 'demo@kasana.id'` dicadangkan: tolak pendaftaran biasa dengan email tersebut di lapisan aplikasi.
- Reset data (`k2`) = hapus baris `PROFIL_USAHA`, `TRANSAKSI`, `BARANG_STOK` milik `user_id` aktif dan set `PENGATURAN.tema = 'light'`; baris `USER` tetap.
- Muat data contoh (`k3`) = ganti baris `PROFIL_USAHA`, `TRANSAKSI`, `BARANG_STOK`, `PENGATURAN` milik `user_id` aktif dengan template Warung Bu Sari (ID prefiks `demo-`); `USER` tetap.
- Sesi login (`sessionUserId`) bukan tabel; disimpan di sisi aplikasi/klien sesuai ERD.
- Data turunan (skor, ringkasan, notifikasi, status stok, rekomendasi, simulasi) dihitung runtime dan tidak dibuatkan kolom/tabel.
