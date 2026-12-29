# 8-prd-bantuan — KASANA - PRD Pusat Bantuan (To-Be)

- Sumber BPMN: `Documents/BPMN/1-diagram-utama.md` bagian `8-detail-bantuan` (process `Process_Bantuan`, alur `f0`, `f1`, `f2`, `f4`, `f5`, `f6`, `f7`)
- Sumber ERD: `Documents/ERD/1-erd-final.md` (proses `Process_Bantuan` — statis; konten bantuan/FAQ/glosarium statis di aplikasi)
- Sumber konten: `KASANA-FIX/app/bantuan/page.tsx`
- Status: Draft v1 — 2026-12-29
- Cakupan: aktivitas `a7` pada proses utama — panduan cepat, pintasan fitur, arti angka, FAQ, penjelasan forward chaining, tautan fitur terkait

## Ringkasan

Pusat Bantuan menampilkan konten statis: panduan cepat 5 langkah, pintasan fitur, bantuan lain & tips, glosarium 6 istilah, 6 FAQ, dan penjelasan 3 langkah forward chaining (`a` → `b`). Pengguna dapat memilih topik atau tautan fitur (`c` → `g`); bila item yang dipilih memiliki tautan fitur (`adaTautan == true`) → buka fitur terkait (`d`) → selesai (`e`); bila tidak → selesai (`e` default). Halaman ini tidak membaca maupun menulis data akun; seluruh konten berasal dari aplikasi.

## Ruang Lingkup

### Termasuk

- Konten panduan cepat 5 langkah dengan tautan fitur
- Pintasan fitur (5 tautan internal)
- Konten "Butuh bantuan lain?" & tips notifikasi
- Glosarium "Arti angka di KASANA" (6 istilah)
- FAQ (6 pertanyaan, accordion)
- Penjelasan "Cara kerja forward chaining" (3 langkah) + tautan ke Rekomendasi
- Navigasi ke fitur terkait di dalam aplikasi

### Tidak Termasuk

- Pencarian konten, chatbot, tiket, atau layanan pelanggan (tidak ada di versi ini)
- Konten yang dipersonalisasi per akun/bulan aktif
- Tautan eksternal/keluar aplikasi
- Mengubah atau menyimpan data bisnis/akun (halaman statis, read-only)
- Proses input data (PRD 2, 4, 7)

## Aktor

| Aktor | Peran |
|---|---|
| Pemilik UMKM | Membuka Pusat bantuan, membaca panduan/glosarium/FAQ, memilih topik, membuka fitur terkait |
| Sistem KASANA | Menampilkan konten statis, mengevaluasi ada/tidaknya tautan fitur, menavigasi ke fitur terkait |

## Alur & Pemetaan Node

| Langkah | Pemicu / aksi | Reaksi sistem | Node BPMN |
|---|---|---|---|
| 1 | Buka Pusat bantuan | Mulai aktivitas | `s` → `a` (`f0`) |
| 2 | Tampilkan panduan, pintasan & FAQ | Render seluruh konten statis | `a` → `b` (`f1`) |
| 3 | Pengguna memilih topik / fitur | Pengguna membaca atau memilih tautan | `b` → `c` (`f2`) |
| 4 | Evaluasi ada tautan fitur? | Periksa apakah topik/aksi yang dipilih memiliki tautan fitur | `c` → `g` (`f4`) |
| 5 | Ya, ada tautan fitur | Buka fitur terkait | `g` → `d` (`f5`, `adaTautan == true`) |
| 6 | Tidak ada tautan (default) | Selesai | `g` → `e` (`f6` default) |
| 7 | Selesai membuka fitur terkait | Aktivitas bantuan selesai | `d` → `e` (`f7`) |

## Kebutuhan Fungsional

### FR-01 Tampilan konten Panduan, Pintasan & FAQ

- Header halaman: judul **Pusat bantuan** dan subjudul "Panduan singkat memakai KASANA, arti angka, dan cara membaca rekomendasi."
- **Mulai dalam 5 menit** — 5 langkah berurutan, masing-masing berisi nomor, judul yang merupakan tautan fitur, dan deskripsi:

| # | Judul (tautan) | Deskripsi | Route |
|---|---|---|---|
| 1 | Isi profil usaha | Masukkan nama usaha, jenis UMKM, kas awal, biaya tetap, dan target laba. | `/pengaturan` |
| 2 | Catat transaksi | Catat pemasukan dan pengeluaran harian. Minimal 7 hari agar pola mulai terlihat. | `/transaksi` |
| 3 | Isi stok barang | Tambahkan bahan baku atau barang dagangan beserta batas minimumnya. | `/stok` |
| 4 | Baca ringkasan | Lihat skor, laba, kas, BEP, dan prioritas minggu ini di halaman Ringkasan. | `/` |
| 5 | Uji skenario | Buka Simulator untuk mencoba perubahan harga, volume, atau biaya sebelum mengambil keputusan. | `/simulator` |

- **Pintasan fitur** — 5 tautan internal:

| Route | Judul | Deskripsi |
|---|---|---|
| `/transaksi` | Catat transaksi | Pemasukan dan pengeluaran harian. |
| `/stok` | Kelola stok | Jumlah barang dan batas minimum. |
| `/laporan` | Lihat laporan | Laba rugi, arus kas, BEP. |
| `/simulator` | Coba what-if | Berandai-andai tanpa mengubah data. |
| `/rekomendasi` | Baca rekomendasi | Fakta dan aturan forward chaining. |

- **Butuh bantuan lain?** — teks statis: versi ini belum punya layanan pelanggan; gunakan data contoh dan halaman Rekomendasi untuk bahan presentasi; tips: buka notifikasi lewat ikon lonceng di kanan atas untuk peringatan stok dan keuangan.
- Semua teks ditampilkan statis; tidak bergantung pada data akun, transaksi, stok, atau bulan aktif.

### FR-02 Arti angka di KASANA (glosarium)

- Menampilkan 6 istilah beserta definisi:

| Istilah | Definisi |
|---|---|
| Skor kesehatan | Nilai 0–100 dari profitabilitas, ketahanan kas, efisiensi biaya, pertumbuhan omzet, dan kelengkapan catatan. |
| Arus kas | Uang masuk dikurangi uang keluar. Kas awal bulan ditambah penerimaan, lalu dikurangi pengeluaran. |
| Laba bersih | Pemasukan dikurangi seluruh biaya pada bulan yang dipilih. |
| BEP | Titik impas: omzet minimal untuk menutup biaya tetap. BEP = biaya tetap / margin kontribusi. |
| Sisa uang aman | Perkiraan uang yang boleh dibelanjakan setelah menyisihkan biaya tetap. Bukan izin belanja tanpa perhitungan. |
| Margin kontribusi | Bagian omzet yang tersisa setelah biaya variabel, dipakai untuk menutup biaya tetap. |

- Definisi konsisten dengan perhitungan pada PRD 1, 3, 5, dan 6.

### FR-03 FAQ (Pertanyaan umum)

- Menampilkan 6 pertanyaan dalam bentuk accordion (`<details>`); klik pertanyaan membuka/menutup jawaban di tempat, tanpa navigasi.
- Daftar pertanyaan dan pokok jawaban:

| Pertanyaan | Jawaban |
|---|---|
| Kenapa skor usaha saya rendah? | Lihat rincian skor di halaman Rekomendasi. Bagian dengan nilai kecil adalah prioritas perbaikan. Usaha yang baru mencatat sedikit transaksi juga mendapat skor kelengkapan catatan yang rendah. |
| Apakah simulator mengubah data asli? | Tidak. Simulator hanya menghitung ulang di layar. Data transaksi, stok, dan pengaturan tetap seperti semula. |
| Bagaimana notifikasi stok bekerja? | Notifikasi muncul saat jumlah stok sama dengan atau di bawah batas minimum, atau saat stok habis. Anda juga mendapat peringatan keuangan seperti rugi, kas tipis, dan omzet di bawah BEP. |
| Apakah data saya tersimpan di server? | Belum. Akun dan data usaha disimpan di localStorage browser pada perangkat yang sama, dengan data tiap akun dipisahkan. Data tidak otomatis pindah ke perangkat lain dan bisa hilang jika data browser dibersihkan. |
| Bagaimana rekomendasi dibuat? | KASANA mengubah angka keuangan menjadi fakta, lalu menjalankan aturan IF-THEN secara berulang (forward chaining) sampai tidak ada fakta baru. Hasilnya diurutkan berdasarkan prioritas. |
| Apakah bisa ekspor laporan? | Bisa. Di halaman Laporan tersedia ekspor CSV yang bisa dibuka di Excel dan ekspor PDF lewat dialog cetak browser. |

- Jawaban FAQ tidak memuat tautan fitur (bukan `adaTautan`), sehingga membuka/menutup FAQ tidak memicu `d`.

### FR-04 Penjelasan forward chaining

- Bagian "Cara kerja forward chaining" menampilkan 3 langkah:

| Langkah | Judul | Isi |
|---|---|---|
| 1 | Baca fakta | Contoh: RUGI, KAS_TIPIS, DI_BAWAH_BEP. |
| 2 | Jalankan aturan | Jika semua syarat aturan terpenuhi, kesimpulan baru ditambahkan. |
| 3 | Ulangi | Proses berulang sampai tidak ada kesimpulan baru, lalu aksi diurutkan. |

- Menyediakan tombol/tautan "Lihat mesin aturan" → `/rekomendasi` (fitur dengan tautan → `d`).
- Penjelasan konsisten dengan mekanisme inferensi PRD 3.

### FR-05 Pilih topik / buka fitur terkait

- Semua tautan fitur (panduan 5 langkah, pintasan 5 fitur, tombol "Lihat mesin aturan") mengarah ke route internal aplikasi; tidak ada tautan eksternal.
- Memilih tautan fitur (`c` → `g`, `adaTautan == true`) → buka halaman fitur terkait (`d`) → aktivitas bantuan selesai (`e`); pengguna berada di fitur terkait.
- Membaca konten tanpa tautan (FAQ accordion, glosarium, penjelasan tanpa klik tautan) → `g` default → selesai (`e`).
- Membuka halaman fitur terkait tidak mengubah data bisnis/akun.

### FR-06 Sifat statis & akses

- Pusat bantuan diakses lewat proses utama setelah login & onboarding (aktivitas `a7`); halaman tidak memerlukan/membaca `profile`, `transactions[]`, `stockItems[]`, maupun `theme`.
- Tidak membaca atau menulis `localStorage`; tidak ada state UI/data yang dipersistensikan.
- Konten identik untuk semua akun pada perangkat yang sama dan tidak berubah mengikuti bulan aktif.
- Reload halaman menampilkan konten yang sama.
- Halaman tetap dapat dirender meskipun data bisnis kosong atau `localStorage` tidak tersedia.
- Tidak ada request jaringan untuk memuat konten.

## Pemetaan Data

| Data | Kunci `localStorage` | Dipakai untuk |
|---|---|---|
| Konten bantuan (panduan, pintasan, glosarium, FAQ, forward chaining) | Statis di aplikasi (bukan `localStorage`) | Seluruh tampilan Pusat bantuan |
| Akun/sesi (`kasana:auth:v1`) | — | Tidak dibaca/ditulis proses ini (akses menu dijaga proses utama) |
| State bisnis (`kasana:state:v1:<userId>`) | — | Tidak dibaca/ditulis proses ini |

## Kasus Tepi

| Kasus | Perilaku yang diharapkan |
|---|---|
| Buka Pusat bantuan tanpa transaksi/stok/profil kosong | Konten tetap tampil; tidak ada akses/ketergantungan data |
| Klik tautan panduan/pintasan | Navigasi ke route internal yang sesuai (tidak ada tautan eksternal) |
| Klik pertanyaan FAQ | Jawaban buka/tutup di tempat; tidak navigasi; tidak ada perubahan |
| Baca glosarium / penjelasan forward chaining | Tidak ada navigasi; tidak ada perubahan |
| Pilih tombol "Lihat mesin aturan" | Navigasi ke `/rekomendasi` (`adaTautan == true` → `d`) |
| Topik tanpa tautan dipilih | `g` default → selesai (`e`) tanpa navigasi/ perubahan |
| Reload halaman | Konten sama; tidak ada state yang tersimpan/berubah |
| Akun berbeda pada perangkat sama | Konten sama; tidak menampilkan data akun siapa pun |
| Bulan aktif berbeda / data bulanan kosong | Konten statis tidak berubah |
| `localStorage` kosong/diblokir | Halaman tetap tampil karena konten statis |
| Kembali ke Pusat bantuan dari fitur terkait | Halaman merender konten statis yang sama |

## Keputusan PRD

- Seluruh konten Pusat bantuan statis di aplikasi (bukan tabel/`localStorage`), konsisten dengan pemetaan proses `8` di ERD.
- Halaman dapat diakses lewat proses utama (setelah login & onboarding), tetapi tidak membaca state bisnis; read-only.
- Daftar tautan fitur internal dibatasi pada route: `/pengaturan`, `/transaksi`, `/stok`, `/`, `/simulator`, `/laporan`, `/rekomendasi`.
- Pertanyaan FAQ memakai accordion dan bukan tautan fitur; klik FAQ tidak memicu `d`.
- Semua teks panduan/glosarium/FAQ/forward chaining mengikuti konten acuan; daftar pertanyaan dan istilah tidak berubah dinamis.
- Tidak ada layanan pelanggan, chatbot, pencarian, atau tiket bantuan di versi ini.
- Tidak ada persistensi state; tidak ada request jaringan.

## Kriteria Penerimaan

| ID | Skenario | Hasil yang diharapkan | Node BPMN |
|---|---|---|---|
| AC-01 | Buka Pusat bantuan | Header, panduan 5 langkah, pintasan 5 fitur, "Butuh bantuan lain?", 6 istilah glosarium, 6 FAQ, dan penjelasan forward chaining 3 langkah tampil; state tidak berubah | `s` → `a` → `b` |
| AC-02 | Klik tautan pada panduan "Mulai dalam 5 menit" | Navigasi ke route sesuai tabel (pengaturan/transaksi/stok/`/`/simulator); fitur terkait dibuka | `c` → `g` → `d` → `e` |
| AC-03 | Klik tautan pintasan fitur | Navigasi ke route sesuai tabel (transaksi/stok/laporan/simulator/rekomendasi) | `c` → `g` → `d` → `e` |
| AC-04 | Klik "Lihat mesin aturan" | Navigasi ke `/rekomendasi` | `c` → `g` → `d` → `e` |
| AC-05 | Klik salah satu pertanyaan FAQ | Jawaban buka/tutup di tempat; tidak ada navigasi; tidak ada perubahan state/data | `c` → `g` → `e` |
| AC-06 | Pilih topik tanpa tautan | Aktivitas selesai tanpa navigasi/perubahan | `c` → `g` → `e` |
| AC-07 | Baca glosarium | 6 istilah beserta definisi sesuai FR-02 tampil | `b` |
| AC-08 | Buka Pusat bantuan pada akun/bulan berbeda | Konten yang tampil identik; tidak memuat data akun | — |
| AC-09 | Buka Pusat bantuan saat data bisnis kosong atau `localStorage` diblokir | Seluruh konten statis tetap tampil | `a` → `b` |
| AC-10 | Buka lalu reload / kembali dari fitur terkait | Konten sama; tidak ada penulisan ke `localStorage` | — |
| AC-11 | Periksa seluruh tautan halaman | Semua tautan mengarah ke route internal yang ada; tidak ada tautan eksternal | `d` |
| AC-12 | Periksa isi FAQ dan bagian "Butuh bantuan lain?" | 6 pertanyaan beserta jawaban sesuai FR-03; teks bantuan lain & tips lonceng notifikasi tampil | `b` |
