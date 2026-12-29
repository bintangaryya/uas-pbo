# 3-prd-rekomendasi — KASANA - PRD Rekomendasi Forward Chaining (To-Be)

- Sumber BPMN: `Documents/BPMN/1-diagram-utama.md` bagian `3-detail-rekomendasi` (process `Process_Rekomendasi`, alur `f0`–`f12`)
- Sumber ERD: `Documents/ERD/1-erd-final.md` (entitas `TRANSAKSI`, `PROFIL_USAHA`, penanda biaya variabel `CATEGORIES`)
- Sumber logika: `KASANA-FIX/lib/rules.ts` (15 aturan) dan `KASANA-FIX/lib/finance.ts` (metrik)
- Status: Draft v1 — 2026-12-29
- Cakupan: aktivitas `a4` pada proses utama — metrik bulan aktif, fakta awal, inferensi 15 aturan, urutan prioritas aksi, tampilan fakta/aturan/aksi

## Ringkasan

Menu Rekomendasi mengambil data bulan aktif milik pengguna, menghitung metrik keuangan, membentuk fakta awal, lalu menjalankan forward chaining atas 15 aturan sampai tidak ada fakta baru (titik tetap). Aturan yang aktif diurutkan menurut prioritas (1 → 2 → 3) dan ditampilkan sebagai rencana aksi bersama fakta awal, kesimpulan baru, skor kesehatan, dan basis aturan. Seluruh hasil adalah turunan runtime; proses ini hanya membaca data dan tidak menulis state.

## Ruang Lingkup

### Termasuk

- Ambil data bulan aktif (`TRANSAKSI` + `PROFIL_USAHA`) untuk `user_id` aktif
- Hitung metrik keuangan bulan aktif (termasuk skor kesehatan dan komponennya)
- Bentuk fakta awal dari metrik
- Jalankan inferensi 15 aturan forward chaining sampai titik tetap
- Urutkan aksi menurut prioritas
- Tampilkan fakta awal, kesimpulan baru, aturan aktif/nonaktif, dan rencana aksi

### Tidak Termasuk

- Mengubah transaksi, profil, stok, atau tema (PRD 2, 4, 7)
- Simulator dengan asumsi sementara (PRD 6)
- Ekspor laporan (PRD 5)
- Perhitungan notifikasi (PRD 1)

## Aktor

| Aktor | Peran |
|---|---|
| Pemilik UMKM | Membuka menu Rekomendasi, membaca fakta, aturan, dan prioritas aksi |
| Sistem KASANA | Mengambil data, menghitung metrik, membentuk fakta, menjalankan inferensi, mengurutkan & menampilkan hasil |

## Alur & Pemetaan Node

| Langkah | Pemicu / aksi | Reaksi sistem | Node BPMN |
|---|---|---|---|
| 1 | Buka menu Rekomendasi | Mulai aktivitas | `s` → `a` (`f0`) |
| 2 | Sistem mengambil data bulan aktif | Ambil `TRANSAKSI` + `PROFIL_USAHA` milik `user_id` aktif | `a` → `b` (`f1`) |
| 3 | Hitung metrik keuangan | Hitung omzet, pengeluaran, laba, kas, margin, BEP, skor, dll. | `b` → `c` (`f2`) |
| 4 | Bentuk fakta awal | Fakta awal dari metrik (tabel fakta awal) | `c` → `d` (`f3`) |
| 5 | Masukkan ke kumpulan fakta | Kumpulan fakta = fakta awal (tanpa duplikat) | `d` → `m` (`f4`) |
| 6 | Cocokkan fakta dengan 15 aturan | Evaluasi aturan R01–R15 terhadap kumpulan fakta | `m` → `r` (`f5`) |
| 7 | Cek ada fakta baru? | Ada aturan yang aktif dan `THEN`-nya belum ada di fakta | `r` → `g` (`f6`) |
| 8 | Ya | Tambah fakta `THEN` dan aktifkan aturan; kembali ke kumpulan fakta | `g` → `t` → `m` (`f7` `faktaBaru == true`, `f8`) |
| 9 | Tidak | Tidak ada fakta baru (titik tetap); lanjut urutkan aksi | `g` → `u` (`f9` default) |
| 10 | Urutkan aksi menurut prioritas | Urutkan aturan aktif: prioritas 1 → 2 → 3 | `u` → `v` (`f10`) |
| 11 | Tampilkan fakta, aturan & aksi | Render fakta awal, kesimpulan baru, skor, rencana aksi, basis aturan | `v` → `w` (`f11`) |
| 12 | Baca prioritas aksi | Pengguna membaca; aktivitas selesai | `w` → `e` (`f12`) |

## Kebutuhan Fungsional

### FR-01 Data bulan aktif

- Data yang dibaca: `PROFIL_USAHA` dan `TRANSAKSI` milik `user_id` aktif dari `kasana:state:v1:<userId>`.
- Bulan aktif mengikuti pemilih bulan bersama pada shell aplikasi (default bulan berjalan); seluruh metrik, fakta, dan aksi dihitung untuk bulan tersebut.
- Menu hanya dapat diakses bila profil usaha sudah ada (dijaga proses utama `g3`/`g4`).
- Proses ini read-only: tidak ada perubahan pada `profile`, `transactions`, `stockItems`, maupun `theme`.
- Bila bulan aktif berubah, seluruh metrik, fakta, dan aksi dihitung ulang untuk bulan baru.

### FR-02 Hitung metrik keuangan

Metrik dihitung dari data bulan aktif beserta data pendukung (bulan sebelumnya, transaksi sampai akhir bulan aktif):

| Metrik | Simbol | Rumus / aturan |
|---|---|---|
| Omzet | `income` | Jumlah `nominal` transaksi `masuk` pada bulan aktif |
| Pengeluaran | `expense` | Jumlah `nominal` transaksi `keluar` pada bulan aktif |
| Biaya variabel | `variableCost` | Jumlah `nominal` transaksi `keluar` pada bulan aktif yang kategorinya biaya variabel: `bahan_baku`, `kemasan`, `transport`, `komisi`, `promosi`, `peralatan`, `lain_keluar` |
| Laba | `profit` | `income - expense` |
| Kas | `cash` | `kas_awal` + seluruh transaksi bertanggal sampai akhir bulan aktif (`masuk` ditambah, `keluar` dikurangi) |
| Kas awal periode | `openingCash` | Saldo kas di awal bulan aktif; ekuivalen `cash - profit` |
| Biaya tetap | `fixedCost` | `PROFIL_USAHA.biaya_tetap` |
| Target laba | `targetProfit` | `PROFIL_USAHA.target_laba` (`0` = target nonaktif) |
| Margin kontribusi | `contributionMargin` | `income > 0 ? (income - variableCost) / income : 0` |
| BEP | `bep` | `contributionMargin > 0 ? fixedCost / contributionMargin : null` |
| Sisa uang aman | `safeToSpend` | `max(0, cash - fixedCost)` |
| Ketahanan kas | `runwayMonths` | `cash / monthlyBurn`; `monthlyBurn` = rata-rata total pengeluaran bulan aktif dan 2 bulan sebelumnya yang totalnya `> 0`, bila tidak ada memakai `fixedCost`; `null` bila pembagi 0 |
| Rasio pengeluaran | `expenseRatio` | `income > 0 ? expense / income : (expense > 0 ? 1 : 0)` |
| Margin laba | `profitMargin` | `income > 0 ? profit / income : 0` |
| Pertumbuhan omzet | `growth` | `prevIncome > 0 ? (income - prevIncome) / prevIncome : null`; `prevIncome` = pemasukan bulan sebelum bulan aktif |
| Jumlah transaksi | `txCount` | Banyak transaksi pada bulan aktif |
| Hari aktif | `activeDays` | Banyak tanggal unik transaksi pada bulan aktif |
| Skor | `score` | Jumlah nilai komponen skor (tabel skor) |

Skor kesehatan (maksimal 100):

| Komponen | Bobot | Rumus |
|---|---|---|
| Profitabilitas | 30 | `clamp(profitMargin / 0.25, 0, 1) × 30` |
| Ketahanan kas | 25 | `runwayMonths === null ? 0 : clamp(runwayMonths / 6, 0, 1) × 25` |
| Efisiensi biaya | 20 | `expenseRatio <= 0.6 ? 20 : expenseRatio >= 1 ? 0 : ((1 - expenseRatio) / 0.4) × 20` |
| Pertumbuhan omzet | 15 | `growth === null ? (income > 0 ? 7.5 : 0) : clamp(0.5 + growth × 1.5, 0, 1) × 15` |
| Kelengkapan catatan | 10 | `clamp(activeDays / min(20, jumlah hari bulan aktif), 0, 1) × 10` |

- Nilai tiap komponen dibulatkan, lalu `score = round(jumlah nilai komponen)`.
- Label skor: `>= 80` Sehat; `>= 60` Cukup; `>= 40` Waspada; `< 40` Kritis.
- `clamp(x, min, max)` membatasi `x` pada rentang `min..max`.

### FR-03 Bentuk fakta awal

Fakta awal (base facts) diturunkan dari metrik memakai kondisi berikut (semua kondisi dapat menghasilkan fakta sekaligus bila terpenuhi):

| Fakta | Label | Kondisi |
|---|---|---|
| `TANPA_DATA` | Belum ada catatan | `txCount === 0` |
| `RUGI` | Sedang rugi | `income > 0` dan `profit < 0` |
| `LABA` | Sedang laba | `income > 0` dan `profit >= 0` |
| `TARGET_TERCAPAI` | Target laba tercapai | `targetProfit > 0` dan `profit >= targetProfit` |
| `KAS_KRITIS` | Kas di bawah biaya tetap | `cash < fixedCost` |
| `KAS_TIPIS` | Kas tipis | `cash >= fixedCost` dan `cash < fixedCost × 2` |
| `KAS_SEHAT` | Kas sehat | `cash >= fixedCost × 3` |
| `MARGIN_TIPIS` | Margin tipis | `income > 0` dan `contributionMargin < 0.25` |
| `MARGIN_SEHAT` | Margin sehat | `contributionMargin >= 0.35` |
| `BIAYA_TETAP_TINGGI` | Biaya tetap berat | `income > 0` dan `fixedCost / income > 0.4` |
| `BIAYA_VARIABEL_TINGGI` | Biaya variabel tinggi | `income > 0` dan `variableCost / income > 0.55` |
| `MARGIN_NEGATIF` | Margin negatif | `income > 0` dan `contributionMargin <= 0` |
| `DI_BAWAH_BEP` | Omzet di bawah BEP | `bep !== null` dan `income < bep` |
| `OMZET_TURUN` | Omzet turun | `growth !== null` dan `growth < -0.15` |
| `OMZET_NAIK` | Omzet naik | `growth !== null` dan `growth > 0.15` |
| `DATA_SEDIKIT` | Catatan sedikit | `txCount > 0` dan `txCount < 5` |

- Kumpulan fakta awal tidak boleh berisi duplikat.
- Bila tidak ada kondisi yang terpenuhi, fakta awal boleh kosong.

### FR-04 Forward chaining 15 aturan

Basis aturan berisi 15 aturan (`R01`–`R15`). Setiap aturan memiliki: `id`, daftar syarat `JIKA` (fakta), fakta kesimpulan `MAKA`, prioritas, judul saran, kalimat detail yang memakai metrik, dan langkah tindakan.

| Aturan | JIKA | MAKA | Prioritas | Judul saran |
|---|---|---|---|---|
| `R01` | `RUGI`, `KAS_TIPIS` | `RISIKO_BAYAR` | 1 | Amankan kas untuk 2 minggu ke depan |
| `R02` | `RUGI`, `BIAYA_TETAP_TINGGI` | `BEBAN_TETAP_BERAT` | 1 | Negosiasi ulang biaya tetap |
| `R03` | `DI_BAWAH_BEP`, `BIAYA_TETAP_TINGGI` | `STRUKTUR_BERAT` | 1 | Turunkan titik impas usaha |
| `R04` | `MARGIN_TIPIS`, `BIAYA_VARIABEL_TINGGI` | `MARGIN_TERGERUS` | 1 | Perbaiki harga jual dan biaya bahan |
| `R05` | `MARGIN_NEGATIF` | `JUAL_RUGI` | 1 | Hentikan penjualan yang merugi |
| `R06` | `RISIKO_BAYAR`, `DI_BAWAH_BEP` | `FOKUS_OMZET_CEPAT` | 2 | Kejar omzet cepat tanpa menambah utang |
| `R07` | `OMZET_TURUN` | `JAGA_PELANGGAN` | 2 | Tahan pelanggan yang sudah ada |
| `R08` | `DATA_SEDIKIT` | `LENGKAPI_DATA` | 2 | Catat transaksi 7 hari ke depan |
| `R09` | `KAS_TIPIS`, `LABA` | `LABA_BUKAN_KAS` | 2 | Cek laba yang belum menjadi kas |
| `R10` | `LABA`, `KAS_SEHAT`, `MARGIN_SEHAT` | `SIAP_SISIHKAN` | 3 | Sisihkan laba untuk modal cadangan |
| `R11` | `TARGET_TERCAPAI`, `KAS_SEHAT` | `SIAP_KEMBANG` | 3 | Siap menambah kapasitas secara hati-hati |
| `R12` | `TANPA_DATA` | `MULAI_CATAT` | 1 | Mulai dari 7 transaksi pertama |
| `R13` | `KAS_KRITIS` | `TUNDA_BELANJA` | 1 | Tunda semua belanja non-esensial |
| `R14` | `STRUKTUR_BERAT` | `HITUNG_ULANG_HARGA` | 2 | Hitung ulang harga setelah biaya tetap turun |
| `R15` | `OMZET_NAIK`, `MARGIN_SEHAT` | `PERTAHANKAN_BAURAN` | 3 | Pertahankan bauran produk yang berjalan |

Aturan inferensi:

- Evaluasi aturan dilakukan berurutan `R01` → `R15`.
- Aturan aktif bila **semua** fakta `JIKA` ada di kumpulan fakta dan fakta `MAKA` belum ada di kumpulan fakta.
- Aturan aktif menambahkan fakta `MAKA` ke kumpulan fakta dan masuk daftar aturan aktif.
- Setelah ada fakta baru, seluruh aturan dievaluasi ulang (`t` → `m`); proses berulang sampai satu putaran tidak menghasilkan fakta baru (titik tetap, `g` → `u`).
- Aturan yang fakta `MAKA`-nya sudah ada tidak aktif lagi (setiap aturan aktif maksimal sekali; total aktif maksimal 15).
- Inferensi bersifat idempoten: menjalankannya lagi dengan kumpulan fakta hasil tidak menghasilkan aturan aktif baru.

Label fakta turunan (`MAKA`):

| Fakta | Label |
|---|---|
| `RISIKO_BAYAR` | Risiko tidak bisa bayar |
| `BEBAN_TETAP_BERAT` | Beban tetap memberatkan |
| `STRUKTUR_BERAT` | Struktur biaya berat |
| `MARGIN_TERGERUS` | Margin tergerus |
| `JUAL_RUGI` | Menjual di bawah biaya |
| `FOKUS_OMZET_CEPAT` | Butuh omzet cepat |
| `JAGA_PELANGGAN` | Perlu menjaga pelanggan |
| `LENGKAPI_DATA` | Perlu melengkapi catatan |
| `LABA_BUKAN_KAS` | Laba belum menjadi kas |
| `SIAP_SISIHKAN` | Siap menyisihkan laba |
| `SIAP_KEMBANG` | Siap mengembangkan usaha |
| `HITUNG_ULANG_HARGA` | Perlu hitung ulang harga |
| `PERTAHANKAN_BAURAN` | Pertahankan bauran usaha |
| `TUNDA_BELANJA` | Tunda belanja |
| `MULAI_CATAT` | Mulai mencatat |

### FR-05 Urutkan aksi menurut prioritas

- Aturan aktif diurutkan menaik berdasarkan prioritas: `1` (Prioritas tinggi) → `2` (Prioritas sedang) → `3` (Rutin).
- Aturan dengan prioritas sama mempertahankan urutan definisi aturan (`R01` → `R15`).
- Setiap aksi menampilkan nomor urut, label prioritas, ID aturan, judul, kalimat detail, dan langkah tindakan berurutan (3 langkah per aturan sesuai basis aturan).

### FR-06 Tampilkan fakta, aturan & aksi

- Header: nama usaha, bulan aktif, navigasi bulan, tautan "Catat transaksi".
- Skor kesehatan: ring skor, label grade, skor total `/100`, dan 5 komponen (nilai/bobot + progress).
- Fakta yang terbaca:
  - Fakta awal dari metrik (badge netral); bila kosong tampil keterangan belum ada fakta.
  - Kesimpulan baru dari aturan, yaitu fakta hasil inferensi yang bukan fakta awal (badge brand); bila kosong tampil keterangan belum ada kesimpulan tambahan.
  - Ringkasan metrik: omzet, laba, kas, margin kontribusi.
- Rencana aksi: daftar aturan aktif terurut prioritas beserta badge prioritas, ID aturan, judul, detail, dan langkah; jumlah aturan aktif ditampilkan.
  - Bila tidak ada aturan aktif: empty state "Belum ada aksi mendesak" dengan ajakan catat transaksi.
- Basis aturan: teks "`X` dari 15 aturan aktif" dan tabel 15 aturan berisi kolom Aturan, JIKA, MAKA, Status (`Aktif` / `Tidak aktif`).
- Penjelasan singkat mekanisme forward chaining (4 langkah: kumpulkan fakta, cocokkan aturan, tambahkan kesimpulan, berhenti di titik tetap) sebagai konten statis.
- Nominal ditampilkan sebagai Rupiah; rasio/margin ditampilkan sebagai persen.

### FR-07 Baca prioritas aksi & selesai

- Pengguna membaca daftar prioritas aksi (`w`); tidak ada aksi tulis atau simpan.
- Aktivitas selesai (`e`) dan kembali ke proses utama (`a4` → `j` → `g5`).

## Pemetaan Data

| Data | Kunci `localStorage` | Dipakai untuk |
|---|---|---|
| Sesi login | `kasana:auth:v1` → `sessionUserId` | Menentukan `user_id` scope |
| Profil usaha | `kasana:state:v1:<userId>` → `profile` | `kas_awal`, `biaya_tetap`, `target_laba`, nama usaha |
| Transaksi | `kasana:state:v1:<userId>` → `transactions[]` | Metrik, fakta awal, inferensi, skor |
| Stok | `kasana:state:v1:<userId>` → `stockItems[]` | Tidak dibaca proses ini |

Semua data hanya dibaca; tidak ada penulisan ke `localStorage`.

## Kasus Tepi

| Kasus | Perilaku yang diharapkan |
|---|---|
| Bulan aktif belum punya transaksi (`txCount = 0`) | Fakta `TANPA_DATA`; aturan lain hanya aktif bila kondisinya terpenuhi (mis. `KAS_KRITIS` memicu `R13`); rencana aksi tetap tampil |
| Tidak ada transaksi dan `cash < fixedCost` | Fakta `TANPA_DATA` dan `KAS_KRITIS`; aksi `R12` lalu `R13` (prioritas 1, urutan aturan) |
| `income = 0` tetapi ada pengeluaran | `profit` negatif; fakta `RUGI`, `MARGIN_*` tidak terbentuk karena mensyaratkan `income > 0`; `bep = null` |
| `targetProfit = 0` | `TARGET_TERCAPAI` tidak pernah terbentuk meskipun `profit >= 0` |
| `prevIncome = 0` | `growth = null`; `OMZET_TURUN` dan `OMZET_NAIK` tidak terbentuk |
| `contributionMargin <= 0` | `bep = null`; `DI_BAWAH_BEP` tidak terbentuk |
| Fakta turunan memicu aturan lain | Loop `t` → `m` berulang sampai titik tetap; contoh: `RUGI + KAS_TIPIS` → `RISIKO_BAYAR` (R01), lalu dengan `DI_BAWAH_BEP` → `FOKUS_OMZET_CEPAT` (R06); `DI_BAWAH_BEP + BIAYA_TETAP_TINGGI` → `STRUKTUR_BERAT` (R03) → `HITUNG_ULANG_HARGA` (R14) |
| Aturan yang `MAKA`-nya sudah ada | Dilewati; tidak ada fakta/aksi duplikat |
| Tidak ada aturan aktif | Tabel basis aturan menampilkan semua "Tidak aktif"; rencana aksi menampilkan empty state |
| Ganti bulan aktif | Semua metrik, fakta, skor, dan aksi dihitung ulang; state tidak berubah |
| Buka ulang menu / reload | Hasil sama untuk data yang sama (deterministik); tidak ada cache tersimpan |
| Akun berbeda pada perangkat yang sama | Hanya profil & transaksi milik `user_id` aktif yang dibaca |

## Keputusan PRD

- Bulan aktif memakai pemilih bulan bersama pada shell aplikasi (default bulan berjalan); semua menu memakai bulan yang sama.
- Hasil inferensi (fakta, aturan aktif, aksi) adalah turunan runtime; tidak disimpan di `localStorage`.
- Urutan evaluasi aturan `R01`–`R15`; urutan aksi: prioritas menaik lalu urutan aturan.
- Label prioritas: `1` = Prioritas tinggi, `2` = Prioritas sedang, `3` = Rutin.
- Kalimat detail dan 3 langkah tiap aturan ditampilkan sesuai basis aturan (`KASANA-FIX/lib/rules.ts`); angka di dalam detail diformat Rupiah/persen.
- Skor dan label grade mengikuti ambang pada FR-02.

## Kriteria Penerimaan

| ID | Skenario | Hasil yang diharapkan | Node BPMN |
|---|---|---|---|
| AC-01 | Buka menu Rekomendasi saat profil & transaksi ada | Metrik dihitung; skor, fakta awal, kesimpulan, rencana aksi, dan basis aturan tampil; state tidak berubah | `s` → `a` → `b` → `c` → `d` → `m` → `r` → `g` → `u` → `v` → `w` → `e` |
| AC-02 | Bulan aktif tanpa transaksi, `cash < fixedCost` | Fakta `TANPA_DATA` + `KAS_KRITIS`; aksi aktif `R12` lalu `R13` (prioritas 1) | `d` → `m` → `r` → `g` → `t` → `m` → `g` → `u` → `v` |
| AC-03 | Fakta awal untuk kas: `cash < fixedCost`, `fixedCost <= cash < 2×fixedCost`, `cash >= 3×fixedCost` | Berturut-turut menghasilkan `KAS_KRITIS`, `KAS_TIPIS`, dan `KAS_SEHAT`; `KAS_KRITIS` dan `KAS_TIPIS` tidak bersamaan | `d` |
| AC-04 | Fakta `RUGI` + `KAS_TIPIS` + `DI_BAWAH_BEP` | `R01` menurunkan `RISIKO_BAYAR`; fakta baru memicu `R06` → `FOKUS_OMZET_CEPAT`; loop berhenti di titik tetap | `m` → `r` → `g` → `t` → `m` → `r` → `g` → `u` |
| AC-05 | Fakta `DI_BAWAH_BEP` + `BIAYA_TETAP_TINGGI` | `R03` menurunkan `STRUKTUR_BERAT`; fakta baru memicu `R14` → `HITUNG_ULANG_HARGA` | `g` → `t` → `m` → `r` → `g` → `t` → `m` → `g` → `u` |
| AC-06 | Inferensi dijalankan ulang dengan fakta hasil inferensi pertama | Tidak ada aturan aktif baru (idempoten) | `m` → `r` → `g` → `u` |
| AC-07 | Aturan yang `MAKA`-nya sudah ada di fakta | Aturan tidak aktif lagi; tidak ada fakta ganda di daftar | `r` → `g` |
| AC-08 | Beberapa aturan aktif lintas prioritas | Aksi diurutkan prioritas 1 → 2 → 3; dalam prioritas sama urut `R01` → `R15`; nomor urut tampil | `u` → `v` |
| AC-09 | Ada fakta turunan | Daftar "Kesimpulan baru" = fakta hasil inferensi yang bukan fakta awal, tanpa duplikat; "Fakta awal" tetap terpisah | `v` |
| AC-10 | Skor dihitung untuk kondisi tertentu | Nilai 5 komponen tampil dengan bobot 30/25/20/15/10; skor total = jumlah nilai komponen; label sesuai ambang | `c` → `v` |
| AC-11 | Aturan aktif sebagian | Basis aturan menampilkan 15 aturan dengan kolom Aturan, JIKA, MAKA, Status; teks "X dari 15 aturan aktif" sesuai | `v` |
| AC-12 | Tidak ada aturan aktif | Rencana aksi menampilkan empty state "Belum ada aksi mendesak"; semua status aturan "Tidak aktif" | `v` |
| AC-13 | Pengguna mengganti bulan aktif | Metrik, fakta, skor, dan aksi dihitung ulang untuk bulan baru; tidak ada data tersimpan yang berubah | `b` → `c` → `d` → `m` → `r` → `u` → `v` |
| AC-14 | `target_laba = 0` dan `profit >= 0` | `TARGET_TERCAPAI` tidak terbentuk; aturan yang membutuhkan fakta tersebut tidak aktif | `c` → `d` |
| AC-15 | `prevIncome = 0` | `growth = null`; `OMZET_TURUN` dan `OMZET_NAIK` tidak terbentuk | `c` → `d` |
| AC-16 | `contributionMargin <= 0` | `bep = null`; `DI_BAWAH_BEP` tidak terbentuk | `c` → `d` |
| AC-17 | Akun berbeda pada perangkat yang sama | Hanya profil & transaksi milik akun aktif yang dihitung dan ditampilkan | — |
| AC-18 | Aktivitas selesai lalu kembali ke proses utama | Rute kembali ke dashboard lewat proses utama (`a4` → `j` → `g5`), tanpa perubahan data | `w` → `e` |
