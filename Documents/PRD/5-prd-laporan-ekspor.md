# 5-prd-laporan-ekspor — KASANA - PRD Laporan & Ekspor (To-Be)

- Sumber BPMN: `Documents/BPMN/1-diagram-utama.md` bagian `5-detail-laporan-ekspor` (process `Process_LaporanEkspor`, alur `f0`–`f8`)
- Sumber ERD: `Documents/ERD/1-erd-final.md` (entitas `TRANSAKSI`, `PROFIL_USAHA`, referensi `CATEGORIES`)
- Sumber perilaku: `KASANA-FIX/app/laporan/page.tsx`, `lib/export.ts`, `lib/finance.ts`, `lib/period.ts`
- Status: Draft v1 — 2026-12-29
- Cakupan: aktivitas `a3` pada proses utama — pilih rentang tanggal, hitung metrik periode, tampilkan laba rugi/arus kas/BEP/skor, ekspor CSV, cetak PDF

## Ringkasan

Menu Laporan menampilkan laporan keuangan untuk rentang tanggal yang dipilih (default: awal–akhir bulan aktif) atas data `user_id` aktif. Sistem menghitung metrik periode pembanding, lalu menampilkan perbandingan periode, laba rugi per kategori, arus kas, BEP, skor kesehatan, dan catatan metode (`b` → `c` → `d`). Setelah laporan tampil, pengguna memilih ekspor (`g`): tidak → selesai (`e`); ya → pilih CSV atau cetak PDF (`x`) → sistem mengunduh CSV atau membuka dialog cetak (`y`) → selesai (`e`). Seluruh proses hanya membaca data; tidak ada artefak laporan yang disimpan.

## Ruang Lingkup

### Termasuk

- Pilih rentang tanggal (input `dari`–`sampai`, preset, default bulan aktif)
- Hitung metrik periode terpilih beserta pembanding periode sebelumnya
- Tampilkan perbandingan periode, laba rugi per kategori, arus kas, BEP, skor kesehatan, catatan metode
- Ekspor CSV sesuai rentang tanggal
- Cetak PDF melalui dialog cetak browser
- Peringatan saat periode tidak memiliki transaksi

### Tidak Termasuk

- Ekspor semua transaksi (semua bulan) dari menu Pengaturan (`k1`, PRD 7)
- Input/ubah/hapus transaksi (PRD 2)
- Rekomendasi forward chaining (PRD 3) dan simulator (PRD 6)
- Menyimpan laporan/tabel laporan di `localStorage` atau server

## Aktor

| Aktor | Peran |
|---|---|
| Pemilik UMKM | Membuka menu Laporan, memilih rentang tanggal, membaca laporan, memilih ekspor CSV / cetak PDF |
| Sistem KASANA | Menghitung metrik periode & pembanding, menampilkan laporan, mengunduh CSV, membuka dialog cetak |

## Alur & Pemetaan Node

| Langkah | Pemicu / aksi | Reaksi sistem | Node BPMN |
|---|---|---|---|
| 1 | Buka menu Laporan | Mulai aktivitas | `s` → `a` (`f0`) |
| 2 | Pengguna memilih rentang tanggal | Default awal–akhir bulan aktif; perubahan langsung memicu hitung ulang | `a` → `b` (`f1`) |
| 3 | Sistem menghitung metrik periode | Hitung metrik rentang + metrik pembanding | `b` → `c` (`f2`) |
| 4 | Tampilkan laba rugi, arus kas, BEP & skor | Render seluruh bagian laporan | `c` → `d` (`f3`) |
| 5 | Evaluasi pilihan ekspor | Pengguna memilih ekspor atau tidak | `d` → `g` (`f4`) |
| 6 | Tidak ekspor | Selesai | `g` → `e` (`f5` default) |
| 7 | Ya, ekspor | Pengguna memilih CSV atau cetak PDF | `g` → `x` (`f6`, `ekspor == true`) |
| 8 | Unduh CSV / buka dialog cetak | Sistem mengunduh CSV atau memanggil dialog cetak browser | `x` → `y` (`f7`) |
| 9 | Selesai | Aktivitas selesai, kembali ke proses utama | `y` → `e` (`f8`) |

## Kebutuhan Fungsional

### FR-01 Rentang tanggal

- Rentang awal saat menu dibuka: tanggal 1 sampai akhir bulan aktif (mengikuti pemilih bulan bersama pada shell; default bulan berjalan).
- Mengganti bulan aktif mengatur ulang rentang ke bulan tersebut.
- Dua input tanggal: "Dari tanggal" dan "Sampai tanggal", format `YYYY-MM-DD`; rentang bersifat inklusif (tanggal `dari` dan `sampai` ikut dihitung).
- Bila `dari` > `sampai`:
  - mengubah `dari` melewati `sampai` → `sampai` ikut disetel ke `dari`;
  - mengubah `sampai` mendahului `dari` → `dari` ikut disetel ke `sampai`.
- Input tanggal yang dikosongkan sementara diabaikan (nilai sebelumnya dipertahankan).
- Preset rentang (mengacu tanggal kalender hari ini):

| Preset | Rentang |
|---|---|
| 7 hari | hari ini − 6 hari s.d. hari ini |
| 30 hari | hari ini − 29 hari s.d. hari ini |
| Bulan ini | tanggal 1 s.d. akhir bulan berjalan |
| Kuartal ini | awal s.d. akhir kuartal kalender berjalan |
| Tahun ini | 1 Januari s.d. 31 Desember tahun berjalan |

- Ditampilkan label rentang, jumlah hari inklusif (`minimal 1`), dan label periode pembanding.
- Perubahan rentang apa pun menghitung ulang seluruh metrik dan tampilan laporan.

### FR-02 Metrik periode & pembanding

- Data yang dihitung: `TRANSAKSI` milik `user_id` aktif yang `tanggal`-nya berada dalam rentang (`dari <= tanggal <= sampai`), ditambah transaksi di luar rentang yang diperlukan untuk kas, pertumbuhan, dan ketahanan kas; `PROFIL_USAHA` untuk `kas_awal`, `biaya_tetap`, `target_laba`, `nama_usaha`, `nama_pemilik`.
- Metrik periode (mengikuti `computeMetricsForRange`):

| Metrik | Simbol | Rumus / aturan |
|---|---|---|
| Omzet/Pemasukan | `income` | Jumlah `nominal` transaksi `masuk` dalam rentang |
| Pengeluaran | `expense` | Jumlah `nominal` transaksi `keluar` dalam rentang |
| Biaya variabel | `variableCost` | Jumlah `nominal` transaksi `keluar` dalam rentang dengan kategori variabel: `bahan_baku`, `kemasan`, `transport`, `komisi`, `promosi`, `peralatan`, `lain_keluar` |
| Laba bersih | `profit` | `income - expense` |
| Kas awal periode | `openingCash` | `kas_awal` profil + seluruh transaksi bertanggal sebelum `dari` (`masuk` ditambah, `keluar` dikurangi) |
| Kas akhir periode | `cash` | `openingCash + income - expense` (setara `kas_awal` profil + transaksi sampai tanggal `sampai`) |
| Biaya tetap bulanan | `fixedCost` | `PROFIL_USAHA.biaya_tetap` |
| Biaya tetap setara periode | `fixedCostPeriod` | `fixedCost × fixedCostScale` |
| Skala biaya tetap | `fixedCostScale` | Rentang bulan kalender penuh (`tanggal 1` s.d. akhir bulan yang sama) → `1`; tahun kalender penuh (`1 Jan` s.d. `31 Des` tahun sama) → `12`; rentang lain → `jumlah hari / 30` |
| Margin kontribusi | `contributionMargin` | `income > 0 ? (income - variableCost) / income : 0` |
| BEP omzet periode | `bep` | `contributionMargin > 0 ? fixedCostPeriod / contributionMargin : null` |
| Sisa aman untuk belanja | `safeToSpend` | `max(0, cash - fixedCost)` — selalu memakai biaya tetap satu bulan |
| Margin laba | `profitMargin` | `income > 0 ? profit / income : 0` |
| Rasio pengeluaran | `expenseRatio` | `income > 0 ? expense / income : (expense > 0 ? 1 : 0)` |
| Jumlah transaksi | `txCount` | Banyak transaksi dalam rentang |
| Hari aktif | `activeDays` | Banyak tanggal unik dengan transaksi dalam rentang |
| Pertumbuhan omzet | `growth` | `prevIncome > 0 ? (income - prevIncome) / prevIncome : null` |

- Periode pembanding (`prevRange`):

| Rentang terpilih | Periode pembanding |
|---|---|
| Bulan kalender penuh | Bulan kalender sebelumnya (penuh) |
| Tahun kalender penuh | Tahun kalender sebelumnya (penuh) |
| Rentang lain | Rentang dengan panjang hari sama, tepat sebelum tanggal `dari` |

- Metrik pembanding dihitung dengan aturan yang sama atas `prevRange` (`prevIncome`, `prevExpense`, `profit` pembanding, `profitMargin` pembanding, `txCount` pembanding).
- Skor kesehatan dan 5 komponennya mengikuti rumus PRD 3, dengan `fixedCostPeriod` sesuai rentang dan target hari aktif `min(20, jumlah hari rentang)`:
  - Profitabilitas 30, Ketahanan kas 25, Efisiensi biaya 20, Pertumbuhan omzet 15, Kelengkapan catatan 10;
  - Label grade: `>= 80` Sehat, `>= 60` Cukup, `>= 40` Waspada, `< 40` Kritis.
- Ketahanan kas (`runwayMonths`) memakai `cash / monthlyBurn`; `monthlyBurn` = rata-rata total pengeluaran bulan berakhir periode dan 2 bulan sebelumnya yang totalnya `> 0`, bila tidak ada memakai `fixedCost`.

### FR-03 Tampilan laporan

- Header: judul laporan, nama usaha, label rentang, navigasi bulan, tombol "Ekspor Excel (CSV)" dan "Ekspor PDF".
- Filter rentang: input "Dari tanggal", "Sampai tanggal", tombol preset, informasi jumlah hari dan periode pembanding.
- Bila `txCount = 0`: tampil peringatan bahwa belum ada transaksi pada rentang tersebut dan laporan menampilkan angka nol.
- **Perbandingan periode**: tabel metrik vs periode pembanding vs perubahan, badge "Laba naik"/"Laba turun":

| Metrik | Nilai |
|---|---|
| Pemasukan | periode ini, sebelumnya, selisih + persentase |
| Pengeluaran | periode ini, sebelumnya, selisih + persentase |
| Laba bersih | periode ini, sebelumnya, selisih + persentase |
| Margin laba | periode ini, sebelumnya, selisih poin |
| Jumlah transaksi | periode ini, sebelumnya, selisih catatan |

- **Laba rugi**:
  - Pemasukan total + rincian per kategori `masuk` (kategori diurutkan nominal menurun, hanya kategori yang ada di rentang).
  - Biaya variabel total + rincian per kategori variabel `keluar`.
  - Biaya tetap tercatat total + rincian per kategori `keluar` non-variabel (`gaji`, `sewa`, `listrik`).
  - Laba bersih (`income - expense`) dan margin laba.
  - Badge "Laba" bila `profit >= 0`, "Rugi" bila `profit < 0`.
- **Arus kas**: kas awal periode, penerimaan (`+ income`), pengeluaran (`- expense`), kas akhir periode, sisa aman untuk belanja (`max(0, cash - fixedCost)`).
- **BEP**:
  - Status badge: "Belum terhitung" bila `bep = null`; "Di atas BEP" bila `bep !== null` dan `income >= bep`; "Di bawah BEP" bila `income < bep`.
  - Nilai: biaya tetap setara periode, biaya tetap bulanan profil, margin kontribusi, BEP omzet periode.
  - Progress omzet terhadap `max(1, income, bep)`; teks surplus/kurang terhadap BEP, atau keterangan bila BEP belum dapat dihitung.
  - Keterangan cara hitung statis (margin kontribusi, BEP = biaya tetap setara periode / margin kontribusi, daftar kategori variabel, penyesuaian biaya tetap proporsional 1 bulan = 30 hari).
- **Skor kesehatan**: ring skor, label grade, skor `/100`, daftar 5 komponen (nilai/bobot + progress).
- **Catatan metode** statis: sumber data transaksi manual, periode inklusif & pembanding, definisi laba bersih, definisi BEP, rekomendasi forward chaining bukan prediksi AI, penyimpanan data di browser.
- **Kop khusus cetak** (hanya saat cetak): logo, "KASANA - Laporan Keuangan", nama usaha + label rentang, pemilik (`nama_pemilik` atau `-`), skor kesehatan dan grade.

### FR-04 Ekspor CSV

- Pengguna memilih ekspor CSV (`x` → `y`); sistem mengunduh file di sisi klien dari data yang sudah dihitung, tanpa menulis `localStorage`.
- Nama file: `KASANA-laporan-<start>_<end>.csv` (contoh `KASANA-laporan-2026-12-01_2026-12-31.csv`).
- Format: UTF-8 dengan BOM, pemisah kolom `;`, baris pertama `sep=;`, akhir baris `CRLF`.
- Isi minimal:

| Bagian | Isi |
|---|---|
| Identitas | Judul "Laporan Keuangan KASANA", Usaha, Pemilik (`-` bila kosong), Periode |
| Perbandingan Periode | Metrik, periode ini, periode sebelumnya, perubahan — untuk Pemasukan, Pengeluaran, Laba bersih, Margin laba, Jumlah transaksi |
| Laba Rugi | Pemasukan, Biaya variabel, Biaya tetap tercatat, Total pengeluaran, Laba bersih, Margin laba |
| Arus Kas | Kas awal periode, Penerimaan, Pengeluaran, Kas akhir periode, Sisa aman untuk belanja |
| Break Even Point | Biaya tetap bulanan, Biaya tetap setara periode, Margin kontribusi, BEP omzet periode (atau "Belum bisa dihitung"), Omzet periode, Status (`Di atas BEP`/`Di bawah BEP`) |
| Skor kesehatan | Nilai `score` |
| Transaksi | Header `Tanggal, Jenis, Kategori, Keterangan, Nominal` + transaksi dalam rentang, urut tanggal menaik; jenis `Pemasukan`/`Pengeluaran`; kategori memakai label; keterangan kosong = `-` |

- Nilai nominal ditulis sebagai angka; string dibungkus kutip ganda dengan kutip di dalamnya digandakan.
- Nilai string yang diawali karakter formula `=`, `+`, `-`, `@`, tab, atau CR diberi awalan `'` untuk mencegah injeksi formula spreadsheet.
- Hanya transaksi dalam rentang yang masuk bagian transaksi CSV; transaksi di luar rentang tidak ikut.
- Ekspor tidak mengubah state dan tidak membuat tabel/artefak tersimpan.

### FR-05 Cetak PDF

- Pengguna memilih "Ekspor PDF" (`x` → `y`); sistem membuka dialog cetak browser (`window.print()`), pengguna dapat menyimpan sebagai PDF.
- Saat mode cetak:
  - Kontrol input/tombol/navigasi disembunyikan.
  - Kop laporan khusus cetak tampil (logo, judul, nama usaha, label rentang, pemilik, skor + grade).
  - Blok laporan diberi pemisah halaman agar tidak terpotong di tengah kartu.
- Aplikasi tidak membuat file PDF di `localStorage` dan tidak mengunggah data ke server.
- Setelah dialog cetak ditutup, aktivitas selesai (`y` → `e`).

### FR-06 Pilihan ekspor & selesai

- Setelah laporan ditampilkan (`d`), pengguna dapat memilih ekspor atau tidak mengeskpor (`g`).
- Tidak ekspor → aktivitas selesai (`g` → `e` default).
- Ekspor → pilih CSV atau cetak PDF (`x`) → proses ekspor (`y`) → selesai (`e`).
- Tidak ada input yang mengubah data pada proses ini; semua state tetap utuh setelah ekspor maupun tidak.

## Pemetaan Data

| Data | Kunci `localStorage` | Dipakai untuk |
|---|---|---|
| Sesi login | `kasana:auth:v1` → `sessionUserId` | Menentukan `user_id` scope |
| Transaksi | `kasana:state:v1:<userId>` → `transactions[]` | Metrik, laporan, tabel kategori, CSV |
| Profil usaha | `kasana:state:v1:<userId>` → `profile` | `kas_awal`, `biaya_tetap`, `target_laba`, nama usaha/pemilik |
| Stok | `kasana:state:v1:<userId>` → `stockItems[]` | Tidak dibaca proses ini |

Semua data hanya dibaca; tidak ada penulisan ke `localStorage`.

## Kasus Tepi

| Kasus | Perilaku yang diharapkan |
|---|---|
| Rentang default | Awal bulan s.d. akhir bulan aktif |
| `dari` diubah melewati `sampai` | `sampai` ikut disetel ke `dari` |
| `sampai` diubah mendahului `dari` | `dari` ikut disetel ke `sampai` |
| Input tanggal dikosongkan | Nilai tanggal sebelumnya dipertahankan |
| `dari = sampai` | Rentang 1 hari; label satu tanggal; skala biaya tetap = `1/30` |
| Rentang bulan kalender penuh | `fixedCostScale = 1`; pembanding = bulan sebelumnya |
| Rentang tahun kalender penuh | `fixedCostScale = 12`; pembanding = tahun sebelumnya |
| Rentang 15 hari (mis. 1–15 Des) | `fixedCostScale = 15/30`; pembanding = 15 hari tepat sebelum `dari` (16–30 Nov) |
| Tidak ada transaksi dalam rentang | Peringatan tampil; semua metrik 0; BEP `null` ("Belum terhitung"); laporan tetap tampil & CSV tetap dapat dibuat |
| `income = 0` atau `contributionMargin <= 0` | `bep = null`; badge "Belum terhitung"; tidak ada pembagian nol |
| `income >= bep` / `income < bep` | Badge "Di atas BEP" / "Di bawah BEP"; teks surplus/kurang sesuai selisih |
| `prevIncome = 0` | `growth = null`; perubahan persentase ditampilkan `0%` bila selisih 0 atau `±100%` |
| Pemilik kosong | Ditampilkan `-` di kop cetak dan CSV |
| Kategori tidak ada di rentang | Tidak muncul di rincian laba rugi; semua kategori yang ada diurutkan nominal menurun |
| Transaksi sebelum rentang | Tidak masuk metrik periode; tetap memengaruhi kas awal/akhir periode |
| Transaksi dalam rentang | Masuk metrik & tabel/CSV; transaksi di luar rentang tidak masuk daftar transaksi CSV |
| Teks catatan berisi kutip/`;`/baris baru atau diawali `= + - @` | Di-escape dengan benar di CSV; nilai berawalan formula diberi awalan `'` |
| Ganti bulan aktif | Rentang direset ke bulan tersebut; laporan dihitung ulang; state tidak berubah |
| Reload / buka ulang | Laporan dihitung ulang dari data tersimpan; tidak ada cache laporan |
| Akun berbeda pada perangkat sama | Hanya transaksi & profil `user_id` aktif yang dipakai |

## Keputusan PRD

- Default rentang = bulan aktif; mengganti bulan aktif mereset rentang ke bulan tersebut.
- Preset berbasis tanggal kalender hari ini; "Bulan ini/Kuartal ini/Tahun ini" memakai periode kalender berjalan.
- Pembanding: bulan/tahun kalender sebelumnya untuk rentang penuh; selain itu rentang dengan panjang hari sama tepat sebelum `dari`.
- Skala biaya tetap: bulan kalender penuh = 1; tahun kalender penuh = 12; selain itu `jumlah hari / 30`.
- `safeToSpend` selalu memakai biaya tetap bulanan profil (`fixedCost`), bukan `fixedCostPeriod`.
- "Biaya tetap tercatat" pada laba rugi adalah total pengeluaran rentang yang kategorinya non-variabel (`gaji`, `sewa`, `listrik`), terpisah dari `biaya_tetap` profil yang dipakai untuk BEP.
- BEP `null` ditampilkan sebagai "Belum terhitung" dan CSV menulis "Belum bisa dihitung".
- Ekspor CSV menu Laporan hanya memuat transaksi dalam rentang terpilih; ekspor semua transaksi (`k1`) adalah proses Pengaturan (PRD 7).
- PDF dihasilkan melalui dialog cetak browser (bukan file PDF buatan aplikasi); CSV diunduh sebagai Blob di klien.
- Tidak ada tabel/artefak laporan yang disimpan.

## Kriteria Penerimaan

| ID | Skenario | Hasil yang diharapkan | Node BPMN |
|---|---|---|---|
| AC-01 | Buka menu Laporan | Rentang default = awal–akhir bulan aktif; laporan tampil (perbandingan, laba rugi, arus kas, BEP, skor, catatan metode); state tidak berubah | `s` → `a` → `b` → `c` → `d` → `g` → `e` |
| AC-02 | Pilih rentang 2026-12-01 s.d. 2026-12-15 | Metrik memakai transaksi 1–15 Des inklusif; `fixedCostScale = 15/30`; pembanding = 2026-11-16 s.d. 2026-11-30 | `b` → `c` → `d` |
| AC-03 | Seluruh bulan / seluruh tahun | Skala biaya tetap `1` / `12`; pembanding bulan sebelumnya / tahun sebelumnya | `b` → `c` |
| AC-04 | Ubah `dari` melewati `sampai` atau sebaliknya | Tanggal lain ikut disesuaikan sehingga `dari <= sampai` | `b` |
| AC-05 | Kosongkan input tanggal | Tanggal sebelumnya dipertahankan; laporan dihitung ulang dengan rentang lama | `b` |
| AC-06 | Rentang tanpa transaksi | Peringatan tampil; metrik 0; `bep = null` badge "Belum terhitung"; CSV tetap dapat diekspor dengan bagian transaksi kosong | `c` → `d` |
| AC-07 | Rentang dengan transaksi lintas kategori | Laba rugi memisahkan pemasukan per kategori `masuk`, biaya variabel, dan biaya tetap tercatat (`gaji`, `sewa`, `listrik`); rincian urut nominal menurun; laba bersih = `income - expense`; margin laba tampil | `c` → `d` |
| AC-08 | Transaksi sebelum rentang ada | Kas awal periode = `kas_awal` + net transaksi sebelum `dari`; kas akhir = kas awal + `income - expense`; `safeToSpend = max(0, cash - fixedCost bulanan)` | `c` → `d` |
| AC-09 | `contributionMargin > 0` dan `contributionMargin <= 0` | BEP = `fixedCostPeriod / margin` atau `null`; badge "Di atas BEP"/"Di bawah BEP"/"Belum terhitung"; progress & teks surplus/kurang sesuai | `c` → `d` |
| AC-10 | Skor kesehatan periode | 5 komponen dengan bobot 30/25/20/15/10; skor total = jumlah nilai komponen; label grade sesuai ambang; target hari aktif = `min(20, jumlah hari rentang)` | `c` → `d` |
| AC-11 | Perbandingan periode | Tabel menampilkan Pemasukan, Pengeluaran, Laba bersih, Margin laba, Jumlah transaksi untuk periode ini, pembanding, dan perubahan; badge "Laba naik"/"Laba turun" sesuai selisih laba | `d` |
| AC-12 | Ekspor CSV setelah laporan tampil | File `KASANA-laporan-<start>_<end>.csv` terunduh; diawali BOM UTF-8 dan `sep=;`; memuat bagian identitas, perbandingan, laba rugi, arus kas, BEP, skor, transaksi dalam rentang urut tanggal menaik; nilai string di-escape dan nilai berawalan formula diberi `'` | `d` → `g` → `x` → `y` → `e` |
| AC-13 | Ekspor CSV dengan transaksi di luar rentang | Transaksi di luar rentang tidak masuk bagian transaksi CSV; metrik tidak berubah | `x` → `y` |
| AC-14 | Ekspor PDF | Dialog cetak browser terbuka; tampilan cetak menampilkan kop laporan dan menyembunyikan kontrol; tidak ada file laporan tersimpan di `localStorage` | `g` → `x` → `y` → `e` |
| AC-15 | Tidak memilih ekspor | Aktivitas selesai tanpa ekspor | `d` → `g` → `e` |
| AC-16 | Selesai ekspor | Aktivitas selesai dan kembali ke proses utama (`a3` → `j` → `g5`) | `y` → `e` |
| AC-17 | Ganti bulan aktif | Rentang direset ke bulan baru; laporan dihitung ulang; tidak ada data tersimpan yang berubah | `b` → `c` → `d` |
| AC-18 | Terapkan preset 7 hari / 30 hari / Bulan ini / Kuartal ini / Tahun ini | Rentang input berubah sesuai definisi preset; laporan dihitung ulang | `b` → `c` |
| AC-19 | Akun berbeda pada perangkat sama | Laporan hanya memakai transaksi & profil milik akun aktif | — |
| AC-20 | Bandingkan hasil sebelum & sesudah ekspor | `transactions[]`, `profile`, `stockItems[]`, `theme` tidak berubah | — |
