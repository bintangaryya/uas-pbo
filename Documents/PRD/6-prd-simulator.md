# 6-prd-simulator — KASANA - PRD Simulator What-If (To-Be)

- Sumber BPMN: `Documents/BPMN/1-diagram-utama.md` bagian `6-detail-simulator` (process `Process_Simulator`, alur `f0`–`f8`)
- Sumber ERD: `Documents/ERD/1-erd-final.md` (proses `Process_Simulator` membaca `TRANSAKSI` + `PROFIL_USAHA`; asumsi tidak disimpan)
- Sumber perilaku: `KASANA-FIX/app/simulator/page.tsx`, `lib/simulator.ts`, `lib/rules.ts`
- Status: Draft v1 — 2026-12-29
- Cakupan: aktivitas `a5` pada proses utama — ambil metrik bulan aktif, ubah asumsi, hitung metrik simulasi, jalankan forward chaining, tampilkan skor/laba/BEP/rekomendasi, ulangi atau selesai

## Ringkasan

Menu Simulator mengambil metrik bulan aktif milik pengguna sebagai basis (`b`). Pengguna mengubah asumsi harga jual, volume penjualan, biaya variabel, biaya tetap, dan pengeluaran ekstra (`c`). Sistem menghitung metrik simulasi (`d`), menjalankan ulang 15 aturan forward chaining atas metrik simulasi (`r`), lalu menampilkan skor, omzet, laba, BEP, sisa uang aman, dan rekomendasi (`f`). Pengguna dapat mengubah asumsi lagi (`g` → `c`) atau selesai (`g` → `e`). Semua asumsi dan hasil hanya ada di memori; tidak ada perubahan pada data tersimpan.

## Ruang Lingkup

### Termasuk

- Basis metrik bulan aktif dari data asli (`TRANSAKSI` + `PROFIL_USAHA`)
- Input asumsi sementara: perubahan harga jual, volume penjualan, biaya variabel, biaya tetap, belanja tambahan
- Perhitungan metrik simulasi (omzet, biaya, laba, kas, BEP, margin, skor)
- Inferensi forward chaining 15 aturan atas metrik simulasi
- Tampilan skor simulasi, statistik, rekomendasi, preset skenario
- Loop ubah asumsi lagi atau selesai

### Tidak Termasuk

- Menyimpan skenario/asumsi ke `localStorage` atau menerapkannya ke data asli
- Mengubah transaksi, profil, stok, atau tema (PRD 2, 4, 7)
- Rekomendasi bulan aktif dari data asli (PRD 3 — aturan yang sama dipakai ulang di sini)
- Laporan & ekspor (PRD 5)

## Aktor

| Aktor | Peran |
|---|---|
| Pemilik UMKM | Membuka Simulator, mengubah asumsi, membaca hasil, mengulang skenario, atau selesai |
| Sistem KASANA | Mengambil metrik bulan aktif, menghitung metrik simulasi, menjalankan aturan, menampilkan hasil |

## Alur & Pemetaan Node

| Langkah | Pemicu / aksi | Reaksi sistem | Node BPMN |
|---|---|---|---|
| 1 | Buka menu Simulator | Mulai aktivitas | `s` → `a` (`f0`) |
| 2 | Sistem mengambil metrik bulan aktif | Hitung metrik basis bulan aktif dari data asli | `a` → `b` (`f1`) |
| 3 | Pengguna mengubah asumsi | Ubah slider/input skenario | `b` → `c` (`f2`) |
| 4 | Hitung metrik simulasi | Terapkan asumsi pada metrik basis | `c` → `d` (`f3`) |
| 5 | Jalankan aturan forward chaining | Evaluasi 15 aturan atas metrik simulasi | `d` → `r` (`f4`) |
| 6 | Tampilkan skor, laba, BEP & rekomendasi | Render hasil simulasi | `r` → `f` (`f5`) |
| 7 | Evaluasi ubah asumsi lagi? | Pengguna memilih ulangi atau selesai | `f` → `g` (`f6`) |
| 8 | Ya, ubah asumsi lagi | Kembali ke input asumsi | `g` → `c` (`f7`, `ubahAsumsi == true`) |
| 9 | Tidak (default) | Selesai, kembali ke proses utama | `g` → `e` (`f8` default) |

## Kebutuhan Fungsional

### FR-01 Basis metrik bulan aktif

- Basis simulasi adalah metrik bulan aktif untuk `user_id` aktif dari data asli, dihitung dengan metrik bulanan PRD 3 (`computeMetrics`):
  `income, expense, variableCost, profit, cash, openingCash, fixedCost, targetProfit, contributionMargin, bep, safeToSpend, runwayMonths, expenseRatio, profitMargin, prevIncome, prevExpense, growth, txCount, activeDays, score, scoreParts`.
- `fixedCost` basis = `PROFIL_USAHA.biaya_tetap`; `prevIncome`/`prevExpense` = bulan sebelumnya; `targetProfit` = `PROFIL_USAHA.target_laba`.
- Bulan aktif mengikuti pemilih bulan bersama pada shell (default bulan berjalan); mengganti bulan aktif menghitung ulang basis.
- Bila `txCount = 0`: tampil peringatan bahwa belum ada transaksi bulan ini dan simulator tetap dapat dicoba dengan hasil nol.
- Basis dihitung read-only; proses ini tidak menulis state.

### FR-02 Ubah asumsi

Semua kontrol memperbarui hasil secara langsung (tanpa tombol submit):

| Asumsi | Kontrol | Rentang | Default | Makna |
|---|---|---|---|---|
| Perubahan harga jual (`priceChange`) | Slider persen, step 1 | `-50` s.d. `+50` | `0%` | Mengubah omzet saja |
| Perubahan jumlah penjualan (`volumeChange`) | Slider persen, step 1 | `-50` s.d. `+100` | `0%` | Mengubah omzet dan biaya variabel |
| Perubahan biaya variabel (`variableCostChange`) | Slider persen, step 1 | `-30` s.d. `+30` | `0%` | Mengubah biaya variabel |
| Perubahan biaya tetap (`fixedCostChange`) | Slider persen, step 1 | `-50` s.d. `+50` | `0%` | Mengubah biaya tetap |
| Belanja tambahan bulan ini (`extraExpense`) | Input Rupiah | Angka `>= 0`; input digit (non-digit diabaikan); kosong = `0` | `0` | Menambah pengeluaran |

- Nilai persen ditampilkan dengan tanda `+` bila positif.
- Preset skenario (mengubah asumsi lain kembali ke default `0` / `0`):

| Tombol preset | Asumsi yang disetel |
|---|---|
| Reset | Semua `0`, belanja tambahan `0` |
| Harga +10% | `priceChange = 10`, lainnya default |
| Diskon 10%, volume +20% | `priceChange = -10`, `volumeChange = 20`, lainnya default |
| Biaya tetap -15% | `fixedCostChange = -15`, lainnya default |
| Promosi Rp 300 rb | Semua persen `0`, `extraExpense = 300000` |

- Asumsi hanya disimpan di memori halaman; tidak ditulis ke `localStorage`.

### FR-03 Hitung metrik simulasi

Metrik simulasi dihitung dari basis dan asumsi (`simulate`):

| Metrik | Simbol | Rumus |
|---|---|---|
| Faktor harga | `priceFactor` | `1 + priceChange / 100` |
| Faktor volume | `volumeFactor` | `1 + volumeChange / 100` |
| Omzet simulasi | `income` | `max(0, base.income × priceFactor × volumeFactor)` |
| Biaya variabel simulasi | `variableCost` | `max(0, base.variableCost × volumeFactor × (1 + variableCostChange / 100))` |
| Biaya tetap simulasi | `fixedCost` | `max(0, base.fixedCost × (1 + fixedCostChange / 100))` |
| Belanja tambahan | `extraExpense` | `max(0, extraExpense)` |
| Total pengeluaran | `expense` | `variableCost + fixedCost + extraExpense` |
| Laba simulasi | `profit` | `income - expense` |
| Kas simulasi | `cash` | `base.cash + (profit - base.profit)` |
| Margin kontribusi | `contributionMargin` | `income > 0 ? (income - variableCost) / income : 0` |
| BEP simulasi | `bep` | `contributionMargin > 0 ? fixedCost / contributionMargin : null` |
| Sisa uang aman | `safeToSpend` | `max(0, cash - fixedCost)` |
| Ketahanan kas | `runwayMonths` | `expense > 0 ? cash / expense : null` |
| Rasio pengeluaran | `expenseRatio` | `income > 0 ? expense / income : (expense > 0 ? 1 : 0)` |
| Margin laba | `profitMargin` | `income > 0 ? profit / income : 0` |
| Pertumbuhan omzet | `growth` | `base.prevIncome > 0 ? (income - base.prevIncome) / base.prevIncome : null` |

- Metrik yang tidak dihitung ulang diambil dari basis: `prevIncome`, `prevExpense`, `targetProfit`, `txCount`, `activeDays`.
- Skor simulasi memakai 5 komponen yang sama dengan PRD 3, dengan ketentuan khusus:

| Komponen | Bobot | Rumus simulasi |
|---|---|---|
| Profitabilitas | 30 | `clamp(profitMargin / 0.25, 0, 1) × 30` |
| Ketahanan kas | 25 | `runwayMonths === null ? 0 : clamp(runwayMonths / 6, 0, 1) × 25` |
| Efisiensi biaya | 20 | `expenseRatio <= 0.6 ? 20 : expenseRatio >= 1 ? 0 : ((1 - expenseRatio) / 0.4) × 20` |
| Pertumbuhan omzet | 15 | `growth === null ? (income > 0 ? 7.5 : 0) : clamp(0.5 + growth × 1.5, 0, 1) × 15` |
| Kelengkapan catatan | 10 | `clamp(base.activeDays / 20, 0, 1) × 10` — memakai hari aktif data asli dengan target 20 |

- Nilai tiap komponen dibulatkan; `score = round(jumlah nilai komponen)`; label grade mengikuti ambang PRD 3 (`>= 80` Sehat, `>= 60` Cukup, `>= 40` Waspada, `< 40` Kritis).
- Biaya tetap simulasi memakai `biaya_tetap` profil (bukan "biaya tetap tercatat" dari transaksi), sehingga hasil dengan asumsi default dapat berbeda dari laba asli; selisih terhadap kondisi asli selalu ditampilkan.

### FR-04 Jalankan aturan forward chaining

- Aturan inferensi, 16 fakta awal, 15 aturan `R01`–`R15`, label fakta, prioritas, dan urutan evaluasi mengikuti PRD 3.
- Fakta awal dibentuk dari metrik simulasi (bukan metrik asli); inferensi berjalan sampai titik tetap: jika fakta `MAKA` belum ada dan semua fakta `JIKA` ada, tambahkan fakta & aktifkan aturan, ulangi sampai tidak ada fakta baru.
- Rekomendasi yang ditampilkan: maksimal 2 aksi teratas setelah diurutkan prioritas `1` → `2` → `3` lalu urutan aturan; tiap aksi menampilkan nomor urut, judul, dan kalimat detail.
- Bila tidak ada aturan aktif: tampilkan pesan belum ada rekomendasi dari skenario.
- Inferensi hanya membaca metrik simulasi di memori; tidak mengubah basis, data asli, atau notifikasi tersimpan.

### FR-05 Tampilkan hasil simulasi

- Header: judul simulator, nama usaha, bulan aktif, navigasi bulan.
- Peringatan `txCount = 0` (lihat FR-01) bila bulan aktif belum punya transaksi.
- Panel kontrol asumsi: 4 slider (FR-02) dengan nilai persen ber-tanda dan teks petunjuk, input belanja tambahan dengan awalan `Rp` dan tampilan nilai Rupiah, serta 5 tombol preset.
- Kartu skor simulasi: ring skor, badge grade, selisih skor terhadap skor asli (`+/- X poin`), dan catatan "Skor asli {base.score}; skor simulasi tidak mengubah data asli".
- Kartu statistik:

| Statistik | Nilai | Keterangan |
|---|---|---|
| Omzet simulasi | `rupiah(income)` | Naik/turun `rupiah(|income - base.income|)` dari kondisi asli |
| Laba simulasi | `rupiah(profit)` | Naik/turun `rupiah(|profit - base.profit|)` dari laba asli; warna baik bila `profit >= 0`, buruk bila `< 0` |
| BEP simulasi | `rupiah(bep)` atau "Belum bisa dihitung" bila `null` | Bila `bep = null`: margin kontribusi harus > 0; bila `income >= bep`: di atas BEP; selain itu di bawah BEP |
| Sisa uang aman | `rupiah(safeToSpend)` | Kas simulasi `rupiah(cash)` |

- Kartu rekomendasi: badge margin laba simulasi, daftar maksimal 2 rekomendasi (FR-04) atau pesan kosong, dan catatan statis asumsi sederhana: volume memengaruhi omzet & biaya variabel, harga hanya memengaruhi omzet; hasil bukan jaminan.
- Semua perubahan asumsi langsung memperbarui skor, statistik, dan rekomendasi.

### FR-06 Ulangi atau selesai

- Setelah hasil tampil (`f`), `g` "Ubah asumsi lagi?":
  - Ya (`ubahAsumsi == true`) → kembali ke input asumsi (`c`); asumsi saat ini tetap terisi dan hasil langsung dihitung ulang saat diubah.
  - Tidak (default) → aktivitas selesai (`e`) dan kembali ke proses utama (`a5` → `j` → `g5`).
- Tidak ada aksi simpan, terapkan, atau kirim ke data asli.

### FR-07 Data sementara

- Asumsi, metrik simulasi, skor simulasi, dan rekomendasi simulasi tidak disimpan di `localStorage` maupun state akun.
- Reload halaman atau membuka ulang menu mengembalikan seluruh asumsi ke default dan menghitung ulang dari basis.
- Mengganti bulan aktif menghitung ulang basis; asumsi yang sedang diisi tetap berlaku pada basis bulan baru sampai diubah/direset.
- Data asli (`profile`, `transactions`, `stockItems`, `theme`) tidak berubah oleh aktivitas ini.

## Pemetaan Data

| Data | Kunci `localStorage` | Dipakai untuk |
|---|---|---|
| Sesi login | `kasana:auth:v1` → `sessionUserId` | Menentukan `user_id` scope |
| Profil usaha | `kasana:state:v1:<userId>` → `profile` | Nama usaha, `kas_awal`, `biaya_tetap`, `target_laba` |
| Transaksi | `kasana:state:v1:<userId>` → `transactions[]` | Metrik basis bulan aktif |
| Stok | `kasana:state:v1:<userId>` → `stockItems[]` | Tidak dibaca proses ini |

Semua data hanya dibaca; tidak ada penulisan ke `localStorage`.

## Kasus Tepi

| Kasus | Perilaku yang diharapkan |
|---|---|
| Bulan aktif tanpa transaksi (`txCount = 0`) | Peringatan tampil; basis nol; simulator tetap berjalan; fakta `TANPA_DATA` dan aturan terkait dapat muncul sesuai metrik simulasi |
| Slider pada batas minimum/maksimum | Nilai dibatasi rentang kontrol (`price -50..50`, `volume -50..100`, `variable -30..30`, `fixed -50..50`) |
| Kombinasi harga & volume menurunkan omzet | `income` di-clamp minimal `0`; biaya variabel & fixed juga `>= 0` |
| `income = 0` | `contributionMargin = 0`, `bep = null`, `profitMargin = 0`, semua pembagian terlindungi |
| `contributionMargin <= 0` | `bep = null`; kartu BEP menampilkan "Belum bisa dihitung" dengan keterangan margin kontribusi harus > 0 |
| `expense = 0` | `runwayMonths = null`; komponen skor ketahanan kas = 0 |
| `prevIncome = 0` | `growth = null`; komponen skor pertumbuhan = `7.5` bila `income > 0`, selain itu `0` |
| `extraExpense` kosong / berisi huruf/`Rp`/titik | Karakter non-digit diabaikan; kosong/tidak ada digit = `0` |
| Tombol preset ditekan | Asumsi lain direset ke default lalu nilai preset diterapkan |
| Skor simulasi lebih rendah/sama/lebih tinggi dari skor asli | Selisih ditampilkan dengan tanda `+`/`-` yang benar |
| Tidak ada aturan aktif atas metrik simulasi | Pesan "belum ada rekomendasi dari skenario ini" tampil; statistik & skor tetap tampil |
| Inferensi bercabang | Fakta turunan memicu aturan lanjutan sampai titik tetap (sama seperti PRD 3) |
| Ganti bulan aktif | Basis dihitung ulang; asumsi saat ini tetap dipakai; hasil diperbarui |
| Reload / buka ulang menu | Asumsi kembali default; tidak ada data simulasi tersimpan |
| Akun berbeda pada perangkat sama | Basis & hasil hanya memakai profil/transaksi milik `user_id` aktif |
| Setelah selesai atau tidak selesai | Data asli tidak berubah; tidak ada notifikasi/skrip baru yang tersimpan |

## Keputusan PRD

- Basis simulasi adalah metrik bulanan bulan aktif (`b`), bukan rentang tanggal bebas.
- Asumsi disimpan hanya di memori halaman; tidak ada persistensi; reload/menu ulang = default.
- Mengganti bulan aktif tidak mereset asumsi yang sedang diisi (hanya basis yang dihitung ulang).
- Rentang slider & preset mengikuti perilaku UI acuan; nilai persen selalu bilangan bulat step 1.
- Harga jual hanya memengaruhi omzet; volume memengaruhi omzet dan biaya variabel; biaya variabel hanya memengaruhi biaya variabel; biaya tetap hanya memengaruhi biaya tetap; belanja tambahan menambah pengeluaran.
- Biaya tetap simulasi memakai `biaya_tetap` profil, sehingga hasil default dapat berbeda dari laba asli; selisih terhadap data asli ditampilkan di kartu statistik.
- Skor simulasi memakai komponen PRD 3 dengan `activeDays` basis dan target 20 hari, `runwayMonths = cash / expense` simulasi.
- Rekomendasi simulasi memakai inferensi 15 aturan PRD 3 dan hanya menampilkan maksimal 2 aksi teratas.
- Tidak ada perubahan data asli maupun artefak tersimpan.

## Kriteria Penerimaan

| ID | Skenario | Hasil yang diharapkan | Node BPMN |
|---|---|---|---|
| AC-01 | Buka menu Simulator saat profil & transaksi bulan aktif ada | Basis bulan aktif diambil; semua kontrol default `0`/`0`; skor simulasi, statistik, rekomendasi tampil; state tidak berubah | `s` → `a` → `b` → `c` → `d` → `r` → `f` → `g` → `e` |
| AC-02 | Ubah `priceChange = +10`, asumsi lain default | `income = base.income × 1.1`; `variableCost` tidak berubah; `profit`, `cash`, `score`, rekomendasi dihitung ulang | `c` → `d` → `r` → `f` |
| AC-03 | Ubah `volumeChange = +20`, asumsi lain default | `income = base.income × 1.2`; `variableCost = base.variableCost × 1.2`; metrik turunan dihitung ulang | `c` → `d` → `r` → `f` |
| AC-04 | `priceChange = -10`, `volumeChange = +20` | `income = base.income × 0.9 × 1.2`; `variableCost = base.variableCost × 1.2` | `c` → `d` |
| AC-05 | `variableCostChange = +10` (volume 0) | `variableCost = base.variableCost × 1.1`; `fixedCost` tetap | `c` → `d` |
| AC-06 | `fixedCostChange = -15` | `fixedCost = base.fixedCost × 0.85`; BEP = `fixedCost baru / contributionMargin` (bila margin > 0); `safeToSpend` memakai fixedCost baru | `c` → `d` |
| AC-07 | `extraExpense = 300000` | `expense` bertambah 300000; `profit = income - expense`; `cash = base.cash + (profit - base.profit)`; input non-digit diabaikan; kosong = 0 | `c` → `d` |
| AC-08 | Klik preset "Diskon 10%, volume +20%" / "Promosi Rp 300 rb" / "Reset" | Preset mengeset nilai sesuai tabel preset dan mereset asumsi lain ke default; hasil diperbarui | `c` → `d` |
| AC-09 | Nilai asumsi ekstrem dalam rentang slider | `income`, `variableCost`, `fixedCost`, `extraExpense` tidak pernah negatif (clamp `>= 0`) | `d` |
| AC-10 | `contributionMargin <= 0` / `> 0` | BEP `null` → "Belum bisa dihitung" + keterangan; bila > 0 tampil Rupiah + keterangan di atas/di bawah BEP sesuai `income` vs `bep` | `d` → `r` → `f` |
| AC-11 | Skor simulasi dengan kondisi tertentu | 5 komponen berbobot 30/25/20/15/10 dihitung sesuai rumus; komponen data memakai `activeDays` basis target 20; total = jumlah komponen yang dibulatkan; grade sesuai ambang; selisih vs skor asli tampil | `d` → `f` |
| AC-12 | Metrik simulasi memicu aturan | Fakta awal dibentuk dari metrik simulasi; forward chaining berjalan sampai titik tetap; rekomendasi menampilkan maksimal 2 aksi teratas urut prioritas; tiap aksi memuat nomor, judul, detail | `d` → `r` → `f` |
| AC-13 | Tidak ada aturan aktif | Pesan belum ada rekomendasi tampil; skor & statistik tetap tampil | `r` → `f` |
| AC-14 | Ubah asumsi lagi lalu pilih selesai | Alur kembali ke `c` saat ubah asumsi; saat selesai alur menuju `e` dan kembali ke proses utama; tidak ada perubahan data asli | `f` → `g` → `c` / `g` → `e` |
| AC-15 | Bulan aktif tanpa transaksi | Peringatan tampil; basis nol; simulator tetap berjalan; hasil nol dan rekomendasi sesuai fakta yang terbentuk | `a` → `b` → `c` → `d` → `r` → `f` |
| AC-16 | `prevIncome = 0` | `growth = null`; komponen pertumbuhan = 7.5 bila `income > 0`, selain itu 0 | `d` |
| AC-17 | `expense = 0` | `runwayMonths = null`; komponen ketahanan kas = 0 | `d` |
| AC-18 | Ganti bulan aktif saat asumsi terisi | Basis dihitung ulang untuk bulan baru; asumsi tetap; skor, statistik, rekomendasi diperbarui | `b` → `c` → `d` → `r` → `f` |
| AC-19 | Reload halaman / buka ulang menu | Seluruh asumsi kembali default; tidak ada data simulasi tersimpan | `a` → `b` → `c` |
| AC-20 | Selesai / tidak selesai dari simulator | `profile`, `transactions`, `stockItems`, `theme` tidak berubah; tidak ada artefak baru di `localStorage` | `g` → `e` |
| AC-21 | Akun berbeda pada perangkat sama | Basis & hasil hanya memakai profil/transaksi akun aktif | — |
