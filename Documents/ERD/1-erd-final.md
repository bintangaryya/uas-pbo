# 1-erd-final — KASANA - ERD Final

- Sumber BPMN: `Documents/BPMN/1-diagram-utama.md` (9 proses To-Be hasil perbaikan 2026-12-29)
- Sumber data proyek: `KASANA-FIX` (`lib/auth.ts`, `lib/types.ts`, `lib/store.tsx`, `lib/categories.ts`, `lib/demo.ts`)
- Status: Final
- Model: ERD relasional konseptual; `localStorage` pada BPMN hanya detail implementasi

## Entitas & Relasi

```mermaid
erDiagram
    USER ||--o| PROFIL_USAHA : "punya"
    USER ||--o| PENGATURAN : "punya"
    USER ||--o{ TRANSAKSI : "mencatat"
    USER ||--o{ BARANG_STOK : "memiliki"

    USER {
        varchar id PK
        varchar nama
        varchar email UK
        varchar password_hash
        varchar salt
        int hash_iterations
        boolean is_demo
        datetime created_at
    }
    PROFIL_USAHA {
        varchar id PK
        varchar user_id FK
        varchar nama_usaha
        varchar nama_pemilik
        varchar jenis_usaha
        decimal kas_awal
        decimal biaya_tetap
        decimal target_laba
    }
    PENGATURAN {
        varchar id PK
        varchar user_id FK
        varchar tema
    }
    TRANSAKSI {
        varchar id PK
        varchar user_id FK
        date tanggal
        varchar jenis
        varchar kategori
        decimal nominal
        varchar catatan
    }
    BARANG_STOK {
        varchar id PK
        varchar user_id FK
        varchar nama_barang
        varchar satuan
        int jumlah
        int batas_minimum
        decimal harga_modal
        decimal harga_jual
    }
```

## Pemetaan ke Proyek KASANA-FIX

| Entitas ERD | Kunci `localStorage` | Sumber / properti di KASANA-FIX |
|---|---|---|
| `USER` | `kasana:auth:v1` → `users[]` | `AuthUser`: `id`, `name`, `email`, `passwordHash`, `salt`, `iterations`, `createdAt`, `demo` |
| Sesi login | `kasana:auth:v1` → `sessionUserId` | pointer `USER.id` atau `null`; belum login = `null` |
| `PROFIL_USAHA` | `kasana:state:v1:<userId>` → `profile` | `Profile`: `businessName`, `ownerName`, `type`, `openingCash`, `fixedCost`, `targetProfit` |
| `PENGATURAN` | `kasana:state:v1:<userId>` → `theme` | `ThemeMode`: `'light'` / `'dark'` |
| `TRANSAKSI` | `kasana:state:v1:<userId>` → `transactions[]` | `Transaction`: `id`, `date`, `kind`, `category`, `amount`, `note` |
| `BARANG_STOK` | `kasana:state:v1:<userId>` → `stockItems[]` | `StockItem`: `id`, `name`, `unit`, `quantity`, `minStock`, `costPrice`, `sellPrice` |

> Satu perangkat hanya punya satu sesi aktif (`sessionUserId`), tetapi data setiap akun disimpan terpisah per `userId` pada `kasana:state:v1:<userId>`. Kunci lama `kasana:state:v1` dimigrasikan ke akun pertama yang mendaftar.

## Aturan & Constraint

| Entitas / Kolom | Aturan |
|---|---|
| `USER.email` | `UNIQUE`, dinormalisasi lowercase; dipakai untuk login; email `demo@kasana.id` dicadangkan untuk akun demo |
| `USER.password_hash` | Hash password (PBKDF2-SHA256, `salt` acak, `hash_iterations` = 60.000); password asli tidak disimpan |
| `USER.is_demo` | Penanda akun demo; dibuat lewat "Akun demo", tidak bisa didaftarkan lewat form biasa; satu akun demo per perangkat |
| Sesi login | `sessionUserId` menunjuk `USER.id` atau `null`; logout hanya mengosongkan pointer ini, data tetap ada |
| Semua `user_id` | FK ke `USER.id`, `ON DELETE CASCADE`; `PROFIL_USAHA.user_id` dan `PENGATURAN.user_id` `UNIQUE` → relasi 1:0..1 |
| `PROFIL_USAHA` | `nama_usaha` wajib 2–60 karakter setelah trim; `nama_pemilik` opsional (maks 60); `jenis_usaha` salah satu dari 7 jenis (`kuliner`, `retail`, `jasa`, `fashion`, `kerajinan`, `pertanian`, `lainnya`); `kas_awal >= 0`; `biaya_tetap > 0`; `target_laba >= 0` (nilai `0` = aturan target nonaktif); baris boleh belum ada sebelum onboarding |
| `PENGATURAN` | `tema IN ('light', 'dark')`, default `'light'` bila baris belum ada |
| `TRANSAKSI` | `nominal > 0` (bilangan bulat Rupiah); `jenis IN ('masuk', 'keluar')`; `kategori` wajib salah satu ID kategori statis yang sesuai dengan `jenis` (lihat bagian Kategori); `tanggal` wajib format `YYYY-MM-DD` (tanggal transaksi, boleh tanggal lain dari bulan input); `catatan` opsional maks 160 karakter; index `(user_id, tanggal)` untuk daftar per periode, laporan, dan cari/filter; tidak ada `created_at`; ubah dan hapus diizinkan |
| `BARANG_STOK` | `nama_barang` wajib 2–80 karakter setelah trim; `satuan` wajib, default `'pcs'`, maks 20 karakter; `jumlah >= 0`; `batas_minimum >= 0`; `harga_modal > 0`; `harga_jual >= 0` (nilai `0` valid untuk bahan baku); index `user_id`; status turunan: `Habis` bila `jumlah <= 0`, `Menipis` bila `0 < jumlah <= batas_minimum`, `Aman` selain itu |
| Reset data (`k2`) | Mengosongkan state akun: `PROFIL_USAHA` dihapus (kembali ke onboarding), `TRANSAKSI` dan `BARANG_STOK` dihapus, `PENGATURAN.tema` direset ke `'light'`; `USER` dan sesi login tetap ada sehingga proses utama kembali ke `g5` → `g1` → `g3` → `wiz`; wajib konfirmasi |
| Muat data contoh (`k3`) | Mengganti seluruh state akun aktif dengan data contoh Warung Bu Sari (profil, transaksi contoh, 6 item stok, tema `'light'`); `USER` dan sesi tetap; hanya untuk `user_id` aktif; wajib konfirmasi lalu memuat ulang halaman |
| Ekspor CSV (`k1`, laporan) | Hanya membaca `TRANSAKSI` (semua bulan untuk ekspor dari Pengaturan; rentang tanggal untuk laporan); tidak membuat tabel/artefak tersimpan |
| `user_id` scope | Semua tabel bisnis (`PROFIL_USAHA`, `PENGATURAN`, `TRANSAKSI`, `BARANG_STOK`) selalu difilter per `user_id`; akun demo punya baris sendiri, bukan data bersama |
| ID | `varchar`: UUID untuk data pengguna, prefiks `demo-` untuk data contoh |
| Reset data (k2) vs hapus akun | Tidak ada UI hapus akun; cascade `USER` → anak hanya berlaku konseptual |

## Kategori Transaksi (Referensi Statis, Bukan Tabel)

`TRANSAKSI.kategori` menyimpan ID dari daftar tetap `CATEGORIES` di `lib/categories.ts`. Daftar ini tidak diubah pengguna sehingga tidak dijadikan tabel master.

| ID Kategori | Jenis | Biaya variabel (untuk margin kontribusi/BEP) |
|---|---|---|
| `penjualan` | masuk | — |
| `jasa` | masuk | — |
| `lain_masuk` | masuk | — |
| `bahan_baku` | keluar | ya |
| `kemasan` | keluar | ya |
| `transport` | keluar | ya |
| `komisi` | keluar | ya |
| `promosi` | keluar | ya |
| `peralatan` | keluar | ya |
| `gaji` | keluar | tidak |
| `sewa` | keluar | tidak |
| `listrik` | keluar | tidak |
| `lain_keluar` | keluar | ya |

## Data Turunan (Tidak Dijadikan Tabel)

Dihitung runtime dari `TRANSAKSI` + `PROFIL_USAHA` + `BARANG_STOK`:

| Data turunan | Sumber |
|---|---|
| Ringkasan periode, laba, kas, sisa uang aman, BEP, skor, grafik arus kas | Agregasi `TRANSAKSI` per periode + `PROFIL_USAHA` (`kas_awal`, `biaya_tetap`, `target_laba`) |
| Notifikasi lonceng (maks 8 tampil; status baca per sesi) | `TRANSAKSI` + `BARANG_STOK` + `PROFIL_USAHA`; tidak disimpan |
| Laba rugi, arus kas, BEP, laporan ekspor CSV/PDF | `TRANSAKSI` per rentang tanggal + `PROFIL_USAHA` |
| Fakta, 15 aturan forward chaining, rekomendasi | Logika aplikasi (`lib/rules.ts`) + metrik keuangan |
| Hasil simulator | Input asumsi sementara, tidak disimpan |
| Nilai stok (`jumlah × harga_modal`), nilai jual potensial (`jumlah × harga_jual`), status stok | `BARANG_STOK` |
| Briefing Asisten KASANA | Konteks halaman + metrik (`TRANSAKSI`, `PROFIL_USAHA`) |
| Konten bantuan/FAQ/glosarium | Statis di aplikasi (proses 8) |
| Sesi login | `sessionUserId` di penyimpanan auth; bukan tabel |
| Data contoh | Template `lib/demo.ts` yang mengganti state akun aktif saat "Muat data contoh" |

## Pemetaan Proses BPMN ke Tabel

| Proses | Tabel yang disentuh |
|---|---|
| 1 `proc` (auth, onboarding, dashboard) | `USER` (login/register/akun demo/validasi/sesi), `PROFIL_USAHA` (profil ada?/isi/simpan), `PENGATURAN`; baca `TRANSAKSI` + `BARANG_STOK` untuk ringkasan & notifikasi |
| 2 `Process_KelolaTransaksi` | `TRANSAKSI` (catat/ubah/hapus/cari/filter) |
| 3 `Process_Rekomendasi` | Baca `TRANSAKSI` + `PROFIL_USAHA` |
| 4 `Process_KelolaStok` | `BARANG_STOK` (tambah/sesuaikan qty/hapus/cari); tanpa FK ke transaksi |
| 5 `Process_LaporanEkspor` | Baca `TRANSAKSI` + `PROFIL_USAHA`; ekspor tidak membuat tabel |
| 6 `Process_Simulator` | Baca `TRANSAKSI` + `PROFIL_USAHA`; asumsi tidak disimpan |
| 7 `Process_Pengaturan` | `PROFIL_USAHA` (ubah profil), `PENGATURAN` (tema); aksi data: baca `TRANSAKSI` (ekspor), reset/muat contoh mengganti `PROFIL_USAHA` + `TRANSAKSI` + `BARANG_STOK` + `PENGATURAN.tema`; keluar hanya mengakhiri sesi |
| 8 `Process_Bantuan` | — (statis) |
| 9 `Process_Asisten` | Baca metrik dari `TRANSAKSI` + `PROFIL_USAHA` (tanpa tabel baru) |

## Keputusan Skema

- Pembelian stok tidak otomatis membuat transaksi; BPMN final (`Process_KelolaStok` task `j` "Tampilkan pesan sukses") tidak menautkan ke menu Transaksi → tidak ada FK antara `BARANG_STOK` dan `TRANSAKSI`.
- Kategori transaksi disimpan sebagai `varchar` berisi ID kategori statis; tidak ada master kategori di BPMN maupun tabel di aplikasi.
- Periode aktif (harian/mingguan/bulanan/tahunan) bukan tabel/kolom — dihitung dari `TRANSAKSI.tanggal` dan filter periode.
- `PROFIL_USAHA` dan `PENGATURAN` dipisah; reset menghapus profil (kembali onboarding) dan mereset tema ke `'light'`, tetapi `USER` + sesi tetap ada.
- Satu akun = satu usaha; relasi `USER`–`PROFIL_USAHA` 1:0..1. Banyak akun pada perangkat yang sama diisolasi lewat `user_id`.
- Akun demo adalah `USER` biasa dengan `is_demo = true`; datanya terisolasi pada `user_id` sendiri.
- `sessionUserId` adalah pointer sesi login satu perangkat, bukan entitas/tabel.
- `TRANSAKSI` hanya menyimpan `tanggal`; tidak ada `created_at`/`updated_at`. Demikian pula `BARANG_STOK` tidak punya kolom waktu.
- Nominal disimpan sebagai bilangan bulat Rupiah (input digit, `Math.round`); tipe `decimal` di ERD adalah representasi konseptual.

## Perbaikan BPMN yang Mendasari ERD

| Proses | Perbaikan |
|---|---|
| `proc` | Tambah Call Activity `a8` "Asisten KASANA" (`f31 pick→a8`, `f32 a8→j`); `out` = "Logout"; gateway `g5` "Lanjut?" default `f26 g5→g1` "Lanjut", `f27 g5→out` "Keluar" (`logout == true`) |
| `Process_KelolaTransaksi` | Error `f11 x→c` (kembali ke pilih aksi); tambah `f17 k→e` "Batal" (`aksi == 'batal'`); alur "Isi / ubah" + "Cari / filter" mendukung create/update/delete/search pada `TRANSAKSI` |
| `Process_KelolaStok` | Task `b` mencakup pencarian; tambah `l` "Cari barang" (`f18 k→l` untuk `aksi == 'cari'`, `f19 l→b`); error `f11 x→c`; tambah `f17 k→e` "Batal" (`aksi == 'batal'`); task `j` menjadi "Tampilkan pesan sukses" (tautan catat pembelian dihapus); "Sesuaikan qty" langsung ke simpan (`f12 m→h`) |
| `Process_Pengaturan` | Gateway `m` "Pilih aksi pengaturan?" memisahkan ubah profil (`c`), pilih tema (`t`→`ti`), aksi data (`j`), selesai; gateway `xb` "Ulangi?" (`f7 x→xb`, `f12 xb→c` jika `ulangi == true`, `f13 xb→e` default); aksi data dipecah lewat gateway `kd`: `k1` ekspor CSV, `k2` reset total (state kosong + onboarding, tema `'light'`), `k3` muat data contoh, `k4` keluar akun |
