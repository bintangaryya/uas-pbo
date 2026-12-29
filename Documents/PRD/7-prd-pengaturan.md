# 7-prd-pengaturan — KASANA - PRD Pengaturan (To-Be)

- Sumber BPMN: `Documents/BPMN/1-diagram-utama.md` bagian `7-detail-pengaturan` (process `Process_Pengaturan`, alur `f0`–`f27`)
- Sumber ERD: `Documents/ERD/1-erd-final.md` (entitas `USER`, `PROFIL_USAHA`, `PENGATURAN`, `TRANSAKSI`, `BARANG_STOK`)
- Sumber perilaku: `KASANA-FIX/app/pengaturan/page.tsx`, `lib/store.tsx`, `lib/auth.ts`, `lib/export.ts`, `lib/demo.ts`
- Status: Draft v1 — 2026-12-29
- Cakupan: aktivitas `a6` pada proses utama — ubah profil usaha, pilih tema, ekspor semua transaksi (CSV), reset data akun, muat data contoh, keluar akun

## Ringkasan

Menu Pengaturan menampilkan profil usaha, pilihan tema, dan informasi data akun (`b`). Dari gateway `m`, pengguna memilih aksi: ubah profil (`c`), pilih tema (`t`), aksi data (`j`), atau selesai (`e`). Ubah profil divalidasi (`d` → `g`); valid → simpan & hitung ulang ringkasan (`h` → `i` → `m`), tidak valid → error (`x`) lalu ulangi (`xb` → `c`) atau batal (`e`). Pilih tema langsung diterapkan & disimpan (`ti` → `m`). Aksi data (`kd`) mencakup ekspor semua transaksi CSV (`k1`), reset data akun dengan konfirmasi (`k2`), muat data contoh dengan konfirmasi lalu reload (`k3`), keluar akun (`k4`), atau tidak ada aksi (`e`).

## Ruang Lingkup

### Termasuk

- Tampilan profil usaha, tema aktif, informasi akun, dan ringkasan data
- Ubah & validasi profil usaha
- Pilih tema (`light`/`dark`) dan simpan
- Ekspor semua transaksi ke CSV
- Reset seluruh state akun aktif (dengan konfirmasi)
- Muat data contoh Warung Bu Sari ke akun aktif (dengan konfirmasi + reload)
- Keluar akun (hapus sesi saja)
- Pesan error/sukses, ulangi/batal, dan navigasi kembali ke gateway pengaturan

### Tidak Termasuk

- Hapus akun (`USER`) — tidak ada UI; reset hanya mengosongkan state bisnis akun
- Menambah/mengubah transaksi atau stok (PRD 2, 4)
- Ekspor CSV laporan per rentang tanggal (PRD 5 — di sini ekspor semua transaksi)
- Onboarding awal (PRD 1); setelah reset, alur utama mengarahkan ke onboarding
- Login/daftar akun (PRD 1)

## Aktor

| Aktor | Peran |
|---|---|
| Pemilik UMKM | Mengubah profil, memilih tema, mengeskpor CSV, reset/muat data contoh, keluar akun |
| Sistem KASANA | Menampilkan pengaturan, memvalidasi & menyimpan profil, menerapkan tema, mengekspor CSV, mereset/mengganti state akun, mengakhiri sesi |

## Alur & Pemetaan Node

| Langkah | Pemicu / aksi | Reaksi sistem | Node BPMN |
|---|---|---|---|
| 1 | Buka menu Pengaturan | Mulai aktivitas | `s` → `a` (`f0`) |
| 2 | Tampilkan profil usaha, tema & data | Tampilkan form profil, pilihan tema, info akun/data | `a` → `b` (`f1`) |
| 3 | Pengguna memilih aksi pengaturan | Cabang sesuai aksi | `b` → `m` (`f2`) |
| 4 | Ubah profil | Buka form profil usaha | `m` → `c` (`f20`, `aksi == 'profil'`) |
| 5 | Pilih tema | Pilih `light`/`dark` | `m` → `t` (`f21`, `aksi == 'tema'`) |
| 6 | Aksi data | Pilih ekspor/reset/data contoh/keluar | `m` → `j` (`f22`, `aksi == 'data'`) |
| 7 | Selesai | Aktivitas selesai (default) | `m` → `e` (`f23` default) |
| 8 | Kirim form profil | Validasi input profil | `c` → `d` → `g` (`f3`, `f4`) |
| 9 | Input tidak valid | Tampilkan pesan error | `g` → `x` (`f5` default) |
| 10 | Ulangi isi profil | Kembali ke form profil | `x` → `xb` → `c` (`f7`, `f12`, `ulangi == true`) |
| 11 | Batal setelah error | Selesai (default) | `x` → `xb` → `e` (`f13` default) |
| 12 | Input valid | Simpan profil usaha (localStorage) | `g` → `h` (`f6`, `valid == true`) |
| 13 | Setelah simpan profil | Hitung ulang ringkasan & tampilkan pesan sukses, kembali ke pilih aksi | `h` → `i` → `m` (`f8`, `f9`) |
| 14 | Pilih tema | Terapkan & simpan tema (localStorage), kembali ke pilih aksi | `t` → `ti` → `m` (`f24`, `f25`) |
| 15 | Pilih aksi data | Cabang aksi data | `j` → `kd` (`f10`) |
| 16 | Ekspor | Ekspor semua transaksi (CSV), selesai | `kd` → `k1` → `e` (`f14`, `f11`) |
| 17 | Reset | Reset semua data akun (konfirmasi), selesai | `kd` → `k2` → `e` (`f15`, `f17`) |
| 18 | Data contoh | Muat data contoh (konfirmasi), selesai | `kd` → `k3` → `e` (`f18`, `f19`) |
| 19 | Keluar | Keluar akun, selesai | `kd` → `k4` → `e` (`f26`, `f27`) |
| 20 | Tidak ada aksi data | Selesai (default) | `kd` → `e` (`f16` default) |

## Kebutuhan Fungsional

### FR-01 Tampilan menu Pengaturan

- Menu hanya dapat diakses bila profil usaha ada (dijaga proses utama); data diambil dari `kasana:state:v1:<userId>` milik pengguna aktif.
- Bagian yang ditampilkan:
  - **Profil usaha**: form berisi nilai profil saat ini — nama usaha, nama pemilik, jenis UMKM, kas awal, biaya tetap/bulan, target laba/bulan — beserta tombol "Simpan pengaturan".
  - **Tampilan**: dua pilihan tema (Putih & navy = `light`, Mode gelap = `dark`) dengan status pilihan aktif (`aria-pressed`).
  - **Data dan cadangan**: identitas akun (nama & email) + tombol "Keluar"; tombol "Unduh semua transaksi (CSV)", "Muat data contoh", "Hapus semua data"; ringkasan jumlah transaksi dan jenis usaha; catatan bahwa data tersimpan di browser.
  - **Tentang KASANA**: informasi statis versi/aplikasi.
- Membuka menu tidak mengubah state.
- Ringkasan jumlah transaksi = `transactions.length`; jenis usaha mengikuti `profile.type`.

### FR-02 Ubah profil usaha

- Form profil (`c`) memuat nilai `PROFIL_USAHA` saat ini.
- Field dan aturan validasi (`d` → `g`):

| Field | Wajib | Aturan |
|---|---|---|
| Nama usaha (`nama_usaha`) | Ya | 2–60 karakter setelah trim; input dibatasi 60 karakter |
| Nama pemilik (`nama_pemilik`) | Tidak | Maks 60 karakter setelah trim; kosong valid |
| Jenis usaha (`jenis_usaha`) | Ya | Salah satu dari 7: `kuliner`, `retail`, `jasa`, `fashion`, `kerajinan`, `pertanian`, `lainnya` |
| Kas awal (`kas_awal`) | Ya | Angka Rupiah `>= 0`; input digit; kosong = `0` |
| Biaya tetap per bulan (`biaya_tetap`) | Ya | Angka Rupiah `> 0`; kosong/`0` ditolak |
| Target laba per bulan (`target_laba`) | Ya | Angka Rupiah `>= 0`; kosong = `0`; nilai `0` = target nonaktif |

- Input angka hanya menerima digit; karakter non-digit diabaikan.
- Valid (`g` → `h`) → simpan `profile` ke `kasana:state:v1:<userId>` → hitung ulang ringkasan, skor, & notifikasi (`i`) → tampilkan pesan sukses → kembali ke gateway `m`.
- Tidak valid (`g` → `x`) → tampilkan pesan error, profil lama tidak berubah; gateway `xb`: ulangi (`ulangi == true`) → form `c`, atau batal (default) → selesai `e`.
- Mengubah `kas_awal` menggeser saldo kas di semua bulan; `biaya_tetap` digunakan untuk BEP & sisa uang aman; perubahan langsung memengaruhi perhitungan turunan setelah disimpan.
- Nama usaha dan nama pemilik ditrim sebelum disimpan.

### FR-03 Pilih tema

- Dua pilihan tema: `light` ("Putih & navy") dan `dark` ("Mode gelap").
- Klik pilihan tema (`t`) → terapkan & simpan `theme` ke `kasana:state:v1:<userId>` (`ti`) → kembali ke gateway `m`.
- Tema aktif ditandai pada tombol pilihannya; tema diterapkan global dan bertahan setelah reload.
- Nilai default tema `light` bila belum ada/state kosong.
- Tidak ada konfirmasi untuk mengganti tema.

### FR-04 Ekspor semua transaksi (CSV)

- Aksi `k1` mengunduh **seluruh** transaksi milik `user_id` aktif (semua bulan), bukan hanya bulan aktif atau rentang laporan.
- Nama file: `KASANA-transaksi-<nama usaha spasi diganti ->.csv` (contoh `KASANA-transaksi-Warung-Bu-Sari.csv`).
- Format CSV: UTF-8 dengan BOM, pemisah kolom `;`, baris pertama `sep=;`, akhir baris `CRLF`.
- Header: `Tanggal;Jenis;Kategori;Keterangan;Nominal`.
- Baris transaksi diurutkan tanggal menurun (terbaru dulu); `Jenis` = `Pemasukan` untuk `masuk` / `Pengeluaran` untuk `keluar`; `Kategori` memakai label kategori; `Keterangan` = `note` atau `-` bila kosong; `Nominal` = angka.
- Nilai string dibungkus kutip ganda (kutip di dalam digandakan); nilai string yang diawali `=`, `+`, `-`, `@`, tab, atau CR diberi awalan `'` untuk mencegah injeksi formula spreadsheet.
- Ekspor hanya membaca data; tidak mengubah state dan tidak membuat tabel/artefak tersimpan. Selesai → `e` → kembali ke proses utama.

### FR-05 Reset semua data akun

- Aksi `k2` meminta konfirmasi pengguna terlebih dahulu (mis. "Hapus semua data akun ini di browser ini? Pengaturan dan seluruh transaksi akan hilang dan tidak bisa dikembalikan.").
- Bila dibatalkan: tidak ada perubahan, tetap di menu Pengaturan.
- Bila dikonfirmasi: state akun aktif dikosongkan menjadi `{ profile: null, transactions: [], stockItems: [], theme: "light" }` — `PROFIL_USAHA` dihapus, `TRANSAKSI` dan `BARANG_STOK` dihapus, `PENGATURAN.tema` direset ke `light`.
- `USER` dan sesi login tetap ada; hanya state bisnis `user_id` aktif yang dihapus, akun lain tidak tersentuh.
- Setelah reset, proses utama (`g5` → `g1` → `g3`) melihat profil belum ada dan mengarahkan ke onboarding (`wiz`). Aktivitas selesai → `e`.
- Reset bukan hapus akun; tidak ada UI hapus akun.

### FR-06 Muat data contoh

- Aksi `k3` meminta konfirmasi pengguna (mis. "Muat data contoh? Semua transaksi dan pengaturan saat ini akan diganti dengan data Warung Bu Sari.").
- Bila dibatalkan: tidak ada perubahan.
- Bila dikonfirmasi: seluruh state akun aktif (`profile`, `transactions`, `stockItems`, `theme`) diganti dengan template data contoh Warung Bu Sari; `USER` dan sesi tetap; hanya `user_id` aktif yang berubah, akun lain tidak tersentuh.
- Template data contoh (`createDemoState` di `KASANA-FIX/lib/demo.ts`):
  - Profil: `Warung Bu Sari`, pemilik `Sari Wulandari`, jenis `kuliner`, kas awal Rp 3.500.000, biaya tetap Rp 2.500.000, target laba Rp 1.500.000.
  - Stok: 6 item (`demo-stock-1`…`demo-stock-6`): Beras, Minyak goreng, Telur, Ayam fillet, Gas LPG 3 kg, Kemasan makanan.
  - Transaksi contoh: transaksi ID `demo-N` untuk bulan aktif + 3 bulan sebelumnya (penjualan harian & pengeluaran berkala; bulan aktif dibatasi sampai tanggal referensi), nominal dibulatkan ke ribuan.
  - Tema: `light`.
- Setelah state diganti, halaman dimuat ulang (reload); setelah reload profil ada → pengguna masuk dashboard.
- Aktivitas selesai → `e` → kembali ke proses utama.

### FR-07 Keluar akun

- Aksi `k4` mengakhiri sesi: `sessionUserId` di `kasana:auth:v1` disetel ke `null`; data akun (`kasana:state:v1:<userId>`) dan `USER` tetap tersimpan.
- Tidak ada konfirmasi; tidak ada penghapusan data akun.
- Pengguna kembali ke layar auth (proses utama menangani keluar); login kembali dengan akun sama memakai data yang utuh.
- Aktivitas selesai → `e`.

### FR-08 Pesan, konfirmasi, dan navigasi

- Pesan error validasi profil tampil pada layar; alur ke `x`, lalu `xb`: ulangi (`ulangi == true`) ke `c`, atau batal default ke `e`.
- Pesan sukses tampil setelah simpan profil (`i`) sebelum kembali ke `m`.
- Perubahan tema tidak menampilkan konfirmasi, langsung tersimpan dan kembali ke `m`.
- Konfirmasi wajib untuk reset (`k2`) dan muat data contoh (`k3`); batal = tanpa perubahan.
- Batal/selesai dari `m` (default `f23`) atau tidak ada aksi data dari `kd` (default `f16`) mengakhiri aktivitas tanpa perubahan.
- Data yang disimpan ke `localStorage`: perubahan `profile`/`theme` di `kasana:state:v1:<userId>`; logout di `kasana:auth:v1`; reset/muat data mengganti seluruh state `kasana:state:v1:<userId>`.

## Pemetaan Data

| Data | Kunci `localStorage` | Dipakai untuk |
|---|---|---|
| Akun & sesi | `kasana:auth:v1` → `users[]`, `sessionUserId` | Identitas akun di kartu data; logout mengosongkan `sessionUserId`; reset & data contoh tidak mengubah `USER`/sesi |
| Profil usaha | `kasana:state:v1:<userId>` → `profile` | Form ubah profil, simpan, reset (hapus), muat data contoh (ganti) |
| Transaksi | `kasana:state:v1:<userId>` → `transactions[]` | Ekspor CSV semua transaksi; ringkasan jumlah; reset/data contoh mengganti |
| Stok | `kasana:state:v1:<userId>` → `stockItems[]` | Tidak diedit di sini; reset (hapus) dan muat data contoh (ganti) |
| Tema | `kasana:state:v1:<userId>` → `theme` | Pilih tema; reset/data contoh menyetel `light` |

## Kasus Tepi

| Kasus | Perilaku yang diharapkan |
|---|---|
| Buka Pengaturan saat profil belum ada | Menu tidak tampil / dijaga proses utama; alur utama ke onboarding |
| Nama usaha kosong, 1 karakter, atau hanya spasi | Validasi gagal, error tampil, profil lama tetap, alur ke `x` |
| Nama usaha / nama pemilik lebih dari 60 karakter | Input dibatasi 60 karakter; data di luar batas ditolak |
| Nama pemilik kosong | Valid; disimpan sebagai string kosong |
| Biaya tetap kosong atau `0` | Validasi gagal, error tampil |
| Kas awal atau target laba kosong | Disimpan sebagai `0` |
| Kas awal / target laba berisi karakter non-digit | Karakter non-digit diabaikan; nilai digit tersisa |
| Jenis usaha di luar 7 pilihan | Tidak dapat dipilih/ditolak; profil tidak berubah |
| Validasi profil gagal lalu ulangi | Form tampil lagi dengan data sesuai keadaan; profil lama tidak berubah |
| Validasi profil gagal lalu batal | Aktivitas selesai tanpa perubahan |
| Ubah `kas_awal` | Setelah simpan, seluruh saldo kas bulanan bergeser sesuai nilai baru; ringkasan dihitung ulang |
| Ganti tema lalu reload | Tema tersimpan dan diterapkan setelah reload |
| Ekspor CSV tanpa transaksi | File tetap terunduh berisi `sep=;` dan baris header saja |
| Ekspor CSV dengan catatan berisi kutip/`;`/baris baru atau diawali `= + - @` | Nilai di-escape; nilai berawalan formula diberi awalan `'` |
| Ekspor CSV dengan nama usaha berspasi | Spasi diganti `-` pada nama file |
| Reset dibatalkan | State tidak berubah; tetap di Pengaturan |
| Reset dikonfirmasi | Profil, transaksi, stok dihapus; tema kembali `light`; `USER` & sesi tetap; pengguna diarahkan ke onboarding |
| Muat data contoh dibatalkan | State tidak berubah |
| Muat data contoh dikonfirmasi | Seluruh state akun aktif diganti data Warung Bu Sari; halaman reload; akun lain tidak terpengaruh |
| Keluar akun | `sessionUserId = null`; data akun tetap; login lagi data utuh |
| Dua akun pada perangkat sama | Reset/data contoh hanya mengganti state akun aktif; akun lain tidak berubah |
| Reload / buka ulang menu | Form profil & tema menampilkan nilai tersimpan saat ini |

## Keputusan PRD

- Validasi profil yang gagal memakai gateway `xb`: `ulangi == true` → kembali ke form (`c`), default batal → selesai (`e`); pesan error tampil lewat `x`.
- Simpan profil valid memicu hitung ulang ringkasan, skor, & notifikasi (`i`) lalu kembali ke gateway `m` dengan pesan sukses.
- Klik tema langsung menyimpan tanpa konfirmasi dan kembali ke `m`.
- Ekspor CSV dari Pengaturan memuat seluruh transaksi semua bulan, urut tanggal menurun; berbeda dari ekspor laporan yang mengikuti rentang tanggal (PRD 5).
- Reset (`k2`) mengosongkan state bisnis akun (`profile = null`, `transactions = []`, `stockItems = []`, `theme = "light"`) tetapi mempertahankan `USER` & sesi; alur utama kemudian mengarah ke onboarding. Reset bukan penghapusan akun.
- Muat data contoh (`k3`) mengganti seluruh state akun aktif dengan template Warung Bu Sari lalu reload halaman; `USER` & sesi tetap.
- Keluar akun (`k4`) hanya mengosongkan `sessionUserId`; tanpa konfirmasi; data akun tetap.
- Konfirmasi wajib untuk reset dan muat data contoh; batal tidak mengubah state.
- Tidak ada UI hapus akun.

## Kriteria Penerimaan

| ID | Skenario | Hasil yang diharapkan | Node BPMN |
|---|---|---|---|
| AC-01 | Buka menu Pengaturan saat profil ada | Form profil terisi nilai saat ini, tema aktif ditandai, info akun & ringkasan jumlah transaksi/jenis usaha tampil; state tidak berubah | `s` → `a` → `b` → `m` |
| AC-02 | Ubah profil dengan data valid lalu simpan | Profil tersimpan (nama/pemilik ter-trim, nilai angka sesuai), ringkasan/skor/notifikasi dihitung ulang, pesan sukses tampil, alur kembali ke `m` | `m` → `c` → `d` → `g` → `h` → `i` → `m` |
| AC-03 | Simpan dengan nama usaha kosong/<2 karakter | Pesan error tampil; profil lama tetap; `xb` mengizinkan ulangi ke `c` atau batal ke `e` | `g` → `x` → `xb` → `c` / `e` |
| AC-04 | Simpan dengan biaya tetap kosong/`0` | Pesan error tampil; profil lama tetap | `g` → `x` → `xb` |
| AC-05 | Simpan dengan nama usaha/pemilik > 60 karakter | Input dibatasi/ditolak; profil tidak tersimpan di luar batas | `c` → `d` → `g` |
| AC-06 | Simpan dengan kas awal/target laba kosong | Tersimpan sebagai `0`; nilai valid `> 0` tersimpan sebagai angka | `h` → `i` |
| AC-07 | Ubah `kas_awal` lalu simpan | Profil tersimpan; saldo kas semua bulan bergeser sesuai nilai baru; ringkasan dihitung ulang | `h` → `i` → `m` |
| AC-08 | Pilih tema `dark` lalu reload | Tema diterapkan global & tersimpan; setelah reload tetap `dark`; alur `t` → `ti` → `m` | `m` → `t` → `ti` → `m` |
| AC-09 | Pilih tema `light` kembali | Tema kembali `light` dan tersimpan | `m` → `t` → `ti` → `m` |
| AC-10 | Ekspor semua transaksi (CSV) saat ada transaksi lintas bulan | File `KASANA-transaksi-<nama-usaha>.csv` terunduh; diawali BOM UTF-8 + `sep=;`; header `Tanggal;Jenis;Kategori;Keterangan;Nominal`; semua transaksi semua bulan urut tanggal menurun; jenis & kategori berlabel; catatan kosong `-`; escaping & prefix `'` benar; state tidak berubah | `m` → `j` → `kd` → `k1` → `e` |
| AC-11 | Ekspor CSV saat belum ada transaksi | File terunduh dengan header saja; tidak error | `kd` → `k1` → `e` |
| AC-12 | Reset lalu batalkan konfirmasi | State tidak berubah; tetap di menu Pengaturan | `kd` → `k2` (batal) |
| AC-13 | Reset lalu konfirmasi | `profile = null`, `transactions = []`, `stockItems = []`, `theme = "light"`; `USER` & sesi tetap; proses utama mengarah ke onboarding (`g3` → `wiz`) | `kd` → `k2` → `e` |
| AC-14 | Muat data contoh lalu batalkan konfirmasi | State tidak berubah | `kd` → `k3` (batal) |
| AC-15 | Muat data contoh lalu konfirmasi | State akun aktif berisi profil Warung Bu Sari, 6 item stok contoh, transaksi contoh 4 bulan, tema `light`; `USER` & sesi tetap; halaman reload; akun lain tidak berubah | `kd` → `k3` → `e` |
| AC-16 | Keluar akun | `sessionUserId` menjadi `null`; `USER` & `kasana:state:v1:<userId>` tetap; kembali ke layar auth; login lagi data utuh | `kd` → `k4` → `e` |
| AC-17 | Pilih Selesai dari gateway pengaturan / tidak ada aksi data | Aktivitas selesai tanpa perubahan; kembali ke proses utama | `m` → `e`; `kd` → `e` |
| AC-18 | Dua akun pada perangkat sama; reset/muat data contoh | Hanya state akun aktif yang berubah; state akun lain tidak tersentuh | — |
| AC-19 | Reload / buka ulang menu setelah menyimpan perubahan | Form profil & pilihan tema menampilkan nilai tersimpan terbaru | `b` → `m` |
| AC-20 | Validasi gagal lalu pilih ulangi | Form profil tampil kembali; profil lama tetap sampai disimpan valid | `x` → `xb` → `c` |
