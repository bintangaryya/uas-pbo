# 9-prd-asisten — KASANA - PRD Asisten KASANA (To-Be)

- Sumber BPMN: `Documents/BPMN/1-diagram-utama.md` bagian `9-detail-asisten` (process `Process_Asisten`, alur `f0`–`f4`)
- Sumber ERD: `Documents/ERD/1-erd-final.md` (proses `Process_Asisten` membaca metrik dari `TRANSAKSI` + `PROFIL_USAHA`; briefing = konteks halaman + metrik, tanpa tabel baru)
- Sumber perilaku: `KASANA-FIX/lib/assistant.ts`, `components/assistant-bot.tsx`
- Status: Draft v1 — 2026-12-29
- Cakupan: aktivitas `a8` pada proses utama — widget Asisten KASANA: ambil konteks halaman & metrik bulan aktif, susun briefing & insight, tampilkan tautan aksi/aksi cepat, baca & tutup

## Ringkasan

Asisten KASANA adalah widget mengapung di kanan bawah semua halaman aplikasi setelah login & onboarding. Saat dibuka (`a`), sistem mengambil konteks halaman (`pathname`), metrik bulan aktif, data stok, dan rekomendasi (`b`), lalu menyusun briefing: label halaman, mood, teks bubble, intro, maksimal 3 insight, dan aksi cepat (`c`). Pengguna membaca insight dan dapat menekan tautan aksi/aksi cepat (`d`); menutup panel atau membuka tautan menyelesaikan aktivitas (`e`). Semua konten dihitung lokal dari data di browser, read-only, tanpa AI/prediksi dan tanpa request jaringan.

## Ruang Lingkup

### Termasuk

- Tombol mengapung Asisten KASANA di halaman aplikasi yang sudah login & berprofil
- Bubble teaser otomatis (auto-hide 9,5 detik)
- Panel dialog Asisten KASANA: label halaman, intro, maksimal 3 insight, tautan aksi, aksi cepat, disclaimer
- Konten briefing per halaman: ringkasan, transaksi, stok, laporan, simulator, rekomendasi, bantuan, pengaturan
- Buka/tutup panel via tombol, X, Esc, atau klik tautan
- Mood/tone (`neutral`, `good`, `warn`, `bad`) dari insight
- Perhitungan ulang saat halaman, bulan aktif, atau data berubah

### Tidak Termasuk

- Chat bebas, input pertanyaan pengguna, atau percakapan multi-giliran (bukan chatbot/LLM)
- Menyimpan riwayat percakapan/briefing ke `localStorage`
- Mengubah data transaksi, stok, profil, atau tema
- Panggilan jaringan/AI/prediksi
- Tampil di halaman auth (`/login`, `/register`) atau layar onboarding (profil belum ada)
- Tampil saat mencetak (elemen bertanda `data-no-print`)

## Aktor

| Aktor | Peran |
|---|---|
| Pemilik UMKM | Membuka/menutup Asisten KASANA, membaca insight, menekan tautan aksi/aksi cepat |
| Sistem KASANA | Mengambil konteks halaman & metrik, menyusun briefing & insight, menampilkan panel, menavigasi tautan |

## Alur & Pemetaan Node

| Langkah | Pemicu / aksi | Reaksi sistem | Node BPMN |
|---|---|---|---|
| 1 | Buka Asisten KASANA (klik tombol mengapung / bubble) | Panel Asisten KASANA terbuka | `s` → `a` (`f0`) |
| 2 | Ambil konteks halaman & metrik | Baca `pathname`, bulan aktif, `profile`, `transactions`, `stockItems`; hitung metrik bulanan | `a` → `b` (`f1`) |
| 3 | Susun briefing & insight | Bentuk label halaman, mood, bubble, intro, insight (maks 3), aksi cepat | `b` → `c` (`f2`) |
| 4 | Tampilkan & baca insight & tautan aksi | Render panel; pengguna membaca insight/tautan aksi | `c` → `d` (`f3`) |
| 5 | Selesai | Pengguna menutup panel atau membuka tautan; aktivitas selesai | `d` → `e` (`f4`) |

## Kebutuhan Fungsional

### FR-01 Akses, buka & tutup widget

- Widget Asisten KASANA dirender di halaman aplikasi setelah login dan profil usaha ada (`AuthenticatedShell`); tidak dirender di halaman auth maupun saat profil belum ada (onboarding).
- Tombol mengapung di kanan bawah (ikon/robot dengan titik warna mood); atribut `aria-label` "Buka asisten KASANA"/"Tutup asisten KASANA", `aria-expanded`, `aria-controls` ke panel.
- Klik tombol membuka/menutup panel; panel juga ditutup oleh tombol X di header, tombol `Escape`, atau saat tautan aksi/aksi cepat diklik.
- Bubble teaser:
  - Muncul otomatis per halaman saat halaman dibuka/berpindah; memuat label "Asisten KASANA" dan teks `bubble`.
  - Hilang otomatis setelah 9,5 detik; dapat ditutup lewat tombol X; klik bubble membuka panel.
  - Tidak tampil saat panel terbuka; muncul kembali saat berpindah halaman.
- Status buka/tutup panel hanya state UI memori; tidak disimpan ke `localStorage`; saat reload kembali tertutup.
- Widget & panel disembunyikan saat mode cetak (`data-no-print`).

### FR-02 Ambil konteks halaman & metrik

- Konteks halaman ditentukan dari segmen pertama `pathname`:

| `pathname` | `PageKey` | `pageLabel` |
|---|---|---|
| `/` | `ringkasan` | Ringkasan usaha |
| `/transaksi` (dan subpath) | `transaksi` | Transaksi |
| `/stok` (dan subpath) | `stok` | Stok barang |
| `/laporan` (dan subpath) | `laporan` | Laporan keuangan |
| `/simulator` (dan subpath) | `simulator` | Simulator what-if |
| `/rekomendasi` (dan subpath) | `rekomendasi` | Rekomendasi |
| `/bantuan` (dan subpath) | `bantuan` | Pusat bantuan |
| `/pengaturan` (dan subpath) | `pengaturan` | Pengaturan |
| path tidak dikenal | `ringkasan` (fallback) | Ringkasan usaha |

- Metrik basis: `computeMetrics(profile, transactions, month)` — metrik bulanan bulan aktif (PRD 3), termasuk `income, expense, variableCost, profit, cash, growth, bep, score, txCount, prevExpense`, dll.
- Data pendukung:
  - Halaman `stok`: `stockItems[]` untuk insight stok.
  - Halaman `rekomendasi`: `evaluate(metrics)` (15 aturan forward chaining PRD 3).
  - Halaman `pengaturan`: `profile` untuk ringkasan profil.
  - Semua halaman: transaksi bulan aktif dan bulan sebelumnya untuk insight perubahan pengeluaran (`categoryTotals`).
- Bulan aktif mengikuti pemilih bulan bersama (default bulan berjalan); halaman `pathname` mengikuti halaman yang sedang dibuka.
- Proses read-only; tidak menulis state dan tidak memanggil jaringan.

### FR-03 Susun briefing & insight

Struktur briefing:

| Bagian | Isi |
|---|---|
| `pageLabel` | Label halaman (tabel FR-02) |
| `mood` | `bad` bila ada insight bertone `bad`; else `warn` bila ada `warn`; else `good` bila ada `good`; else `neutral` |
| `bubble` | Teks teaser sesuai halaman (tabel bubble) |
| `intro` | Pengantar konteks halaman (tabel meta halaman) |
| `insights[]` | Maksimal 3 insight setelah membuang body kosong; tiap insight: `tone`, `title`, `body`, `actions?[]` |
| `quickActions[]` | 2 aksi cepat (label + href) sesuai halaman |

**Meta halaman (intro & aksi cepat):**

| Halaman | Intro | Aksi cepat |
|---|---|---|
| `ringkasan` | Halaman ini merangkum kondisi usaha: kas, laba, omzet, total biaya, skor kesehatan, dan prioritas minggu ini. | Catat transaksi → `/transaksi`; Buka laporan → `/laporan` |
| `transaksi` | Di sini kamu mencatat pemasukan dan pengeluaran. Gunakan pencarian, filter kategori, atau tombol Edit untuk memperbaiki catatan. | Buka laporan → `/laporan`; Lihat ringkasan → `/` |
| `stok` | Catat bahan baku dan barang dagangan di sini. KASANA memberi peringatan saat stok menyentuh batas minimum. | Catat pembelian → `/transaksi?category=bahan_baku`; Lihat ringkasan → `/` |
| `laporan` | Halaman ini menampilkan laba rugi, arus kas, BEP, skor kesehatan, dan perbandingan periode. Atur rentang tanggal lewat filter di atas. | Lihat transaksi → `/transaksi`; Baca rekomendasi → `/rekomendasi` |
| `simulator` | Geser asumsi harga, volume, dan biaya untuk melihat dampaknya ke laba, BEP, dan skor. Hasil simulasi tidak mengubah catatan asli. | Lihat ringkasan → `/`; Baca rekomendasi → `/rekomendasi` |
| `rekomendasi` | Halaman ini menjelaskan prioritas tindakan dari aturan forward chaining berdasarkan angka keuanganmu. | Catat transaksi → `/transaksi`; Coba simulator → `/simulator` |
| `bantuan` | Panduan singkat arti angka KASANA, cara memakai tiap halaman, dan jawaban pertanyaan umum. | Buka ringkasan → `/`; Catat transaksi → `/transaksi` |
| `pengaturan` | Kelola profil usaha, perkiraan biaya tetap, tampilan, dan cadangan data. Data tiap akun tersimpan di browser ini. | Lihat ringkasan → `/`; Buka pusat bantuan → `/bantuan` |

**Insight per halaman (urutan, maks 3):**

| Halaman | Insight |
|---|---|
| `ringkasan` | [insight perubahan pengeluaran bila ada], insight keuangan, [insight komposisi pengeluaran bila ada] |
| `transaksi` | Insight ringkasan catatan bulan aktif, [insight perubahan pengeluaran bila ada] |
| `stok` | Insight stok (lihat FR-03.4) |
| `laporan` | Insight perbandingan bulan ini vs bulan lalu, [insight perubahan pengeluaran bila ada], [insight komposisi pengeluaran bila ada] |
| `simulator` | Insight "Basis perhitungan {nama bulan}" |
| `rekomendasi` | Insight dari maksimal 2 aksi teratas inferensi 15 aturan |
| `bantuan` | Insight "Mulai dari 7 transaksi pertama" |
| `pengaturan` | Insight "Profil usaha" |

**FR-03.1 Insight perubahan pengeluaran (`expenseChangeInsight`):**

- Membandingkan `metrics.expense` dengan `metrics.prevExpense` (pengeluaran bulan aktif vs bulan sebelumnya) dan peta total per kategori `keluar` kedua bulan.
- Aturan:
  - Bila pengeluaran bulan ini `0` dan bulan lalu `0` → tidak ada insight.
  - Bila bulan lalu `0` dan bulan ini `> 0` → tone `neutral`, judul "Pengeluaran bulan ini mulai tercatat", body memuat total pengeluaran bulan ini dan kategori terbesar (bila ada); action "Periksa {kategori}" → `/transaksi?category={kategori}` bila ada kategori terbesar.
  - `delta = current - previous`; `ratio = previous > 0 ? delta / previous : null`; perubahan signifikan bila `|delta| >= 100.000` dan (`ratio === null` atau `|ratio| >= 0,10`).
  - Tidak signifikan → tone `neutral`, judul "Pengeluaran bulan ini relatif stabil", body memuat pengeluaran bulan ini vs bulan lalu; action "Lihat laporan" → `/laporan`.
  - Signifikan naik → tone `warn`, judul "Pengeluaran bulan ini naik {persen}", body memuat perubahan persen, nilai sebelumnya → sekarang, 2 kategori dengan kenaikan terbesar, kalimat kenaikan biaya operasional tetap vs biaya variabel (ambang 5.000), dan saran pemeriksaan; action "Periksa {kategori}" (kategori naik terbesar, bila ada) + "Bandingkan di Laporan" → `/laporan`.
  - Signifikan turun → tone `good`, judul "Pengeluaran bulan ini turun {persen}", body memuat perubahan persen, nilai sebelumnya → sekarang, 2 kategori dengan penurunan terbesar; action "Bandingkan di Laporan" → `/laporan`.
- Pengelompokan kategori: biaya variabel = kategori `keluar` variabel (`bahan_baku`, `kemasan`, `transport`, `komisi`, `promosi`, `peralatan`, `lain_keluar`); operasional tetap = `keluar` non-variabel (`gaji`, `sewa`, `listrik`).

**FR-03.2 Insight komposisi pengeluaran (`compositionInsight`):**

- Hanya ada bila `expense > 0`.
- Tone `neutral`, judul "Komposisi pengeluaran bulan ini", body memuat total & persentase biaya operasional tetap, total & persentase biaya bahan baku/variabel, serta pos kategori terbesar; action "Periksa {kategori terbesar}" → `/transaksi?category={kategori}`.

**FR-03.3 Insight keuangan & perbandingan:**

- `ringkasan` — `financeInsight(metrics)`:
  - `txCount === 0`: tone `neutral`, judul "Belum ada transaksi bulan ini", body mengajak mencatat transaksi; action "Catat transaksi" → `/transaksi`.
  - Selain itu: judul "Skor kesehatan {score} · {grade.label}"; body memuat laba bersih (rupiah) & margin, kas (rupiah); menambahkan kalimat pertumbuhan omzet bila `growth !== null`; menambahkan kalimat posisi omzet terhadap BEP bila `bep !== null` (di atas BEP / di bawah BEP beserta kekurangan); action "Baca rekomendasi" → `/rekomendasi`.
  - Tone: `bad` bila `profit < 0`; else `good` bila `score >= 80`; else `bad` bila `score < 40`; else `warn` bila `score < 60`; else `neutral`.
- `transaksi` — insight ringkasan catatan:
  - Judul "Catatan {nama bulan}"; tone `neutral`.
  - Body: bila `txCount === 0` → "Belum ada transaksi bulan ini..." (ajakan mencatat); selain itu "{txCount} transaksi tercatat: pemasukan RpX, pengeluaran RpY, selisih RpZ."
  - Action "Buka laporan" → `/laporan`.
- `laporan` — insight perbandingan:
  - Judul "Perbandingan {nama bulan} dengan bulan lalu"; tone `bad` bila `profit < 0`, else `warn` bila `growth !== null && growth < -0.15`, else `neutral`.
  - Bila `txCount === 0`: body "Belum ada transaksi bulan ini, jadi laporan masih berisi nol."
  - Selain itu: body memuat omzet + pertumbuhan (atau "belum ada pembanding" bila `growth === null`), pengeluaran + perubahan vs bulan lalu (atau "belum ada pembanding" bila `prevExpense = 0`), dan laba bersih.
  - Action "Lihat transaksi" → `/transaksi`.
- `simulator` — insight basis:
  - Judul "Basis perhitungan {nama bulan}", tone `neutral`; body memuat omzet, laba, status BEP (`BEP RpX` atau "belum bisa dihitung"), dan ajakan mengubah slider tanpa mengubah data asli; action "Lihat ringkasan" → `/`.
- `bantuan`:
  - Judul "Mulai dari 7 transaksi pertama", tone `neutral`; body bila `txCount === 0` → ajakan mencatat 7 hari; selain itu "Data {bulan} sudah tercatat. Semua angka dihitung ulang otomatis saat transaksi berubah."; action "Catat transaksi" → `/transaksi`.
- `pengaturan`:
  - Judul "Profil usaha", tone `neutral`; body "{nama usaha} · biaya tetap RpX/bulan · target laba RpY/bulan · kas awal RpZ"; action "Lihat ringkasan" → `/`.

**FR-03.4 Insight halaman Stok (`stockInsights`):**

- Bila `stockItems` kosong: satu insight `neutral`, judul "Stok belum diisi", body ajakan menambah bahan baku/barang dagangan; action "Isi stok" → `/stok`.
- Bila ada item:
  - `low` = item dengan `jumlah <= batas_minimum`; `out` = item dengan `jumlah <= 0`.
  - Bila `low` ada: tone `bad` bila `out > 0`, else `warn`; judul "{out} stok habis, {low} perlu dicek" bila `out > 0`, else "{low} stok menipis"; body menyebut maksimal 3 item low pertama dengan format `nama (jumlah/batas_minimum satuan)` dipisah koma, ditambah ", dan {low-3} item lain" bila lebih dari 3; action "Catat pembelian bahan baku" → `/transaksi?category=bahan_baku`.
  - Selalu tambah insight `neutral` "Nilai stok saat ini": body "{jumlah jenis} jenis barang dengan nilai modal Rp{Σ jumlah × harga_modal}"; action "Kelola stok" → `/stok`.

**FR-03.5 Insight halaman Rekomendasi:**

- Jalankan inferensi 15 aturan (PRD 3) atas metrik bulan aktif (`evaluate(metrics)`); ambil 2 aksi teratas sesuai urutan prioritas.
- Bila tidak ada aksi: tone `good`, judul "Belum ada prioritas mendesak", body ajakan menambah transaksi; action "Catat transaksi" → `/transaksi`.
- Bila ada: tiap aksi menjadi insight dengan `title` = judul aturan, `body` = kalimat detail aturan, tone = `warn` untuk prioritas 1, `neutral` untuk prioritas 2, `good` untuk prioritas 3; hanya insight pertama (aksi teratas) yang memiliki action "Lihat semua rekomendasi" → `/rekomendasi`.

**Bubble per halaman:**

| Halaman | Bubble |
|---|---|
| `ringkasan` | Bila `txCount === 0`: "Belum ada transaksi bulan ini. Yuk catat pemasukan atau pengeluaran pertama."; else bila insight pengeluaran bertone `warn`/`good`: "{judul insight} dibanding bulan lalu. Klik aku untuk cek rinciannya."; else "Laba bulan ini {compactRupiah(profit)} dengan kas {compactRupiah(cash)}. Klik untuk penjelasan lengkap." |
| `transaksi` | Bila `txCount === 0`: "Belum ada catatan bulan ini. Klik aku untuk tips mencatat transaksi."; else "Bulan ini: {txCount} transaksi, pemasukan {compactRupiah(income)}, pengeluaran {compactRupiah(expense)}." |
| `stok` | Bila stok kosong: "Stok masih kosong. Klik aku untuk tips mengisi stok awal."; else bila low > 0: "{low} stok perlu perhatian (di bawah minimum). Klik untuk cek."; else "{jumlah item} item stok aman. Klik untuk lihat nilai stok." |
| `laporan` | Bila `txCount === 0`: "Belum ada data bulan ini. Laporan masih berisi nol."; else "Laba bersih bulan ini {compactRupiah(profit)} dengan margin {persen}. Klik untuk baca ringkasannya." |
| `simulator` | "Coba ubah harga, volume, atau biaya di sini. Klik aku untuk cara membaca hasilnya." |
| `rekomendasi` | Bila tidak ada aksi: "Belum ada rekomendasi mendesak. Klik untuk detail."; else "Prioritas utama: {judul aksi pertama}. Klik aku untuk penjelasan lengkap." |
| `bantuan` | "Ada panduan singkat memakai KASANA. Klik aku untuk ringkasan tiap halaman." |
| `pengaturan` | "Atur profil usaha, biaya tetap, dan data lokal di sini. Klik untuk tips." |

- `compactRupiah`: ambang ditentukan dari nilai absolut — `>= 1 miliar` → `Rp X,X M` (1 desimal), `>= 1 juta` → `Rp X,X jt` (1 desimal), `>= 1 ribu` → `Rp X rb` (0 desimal), selain itu Rupiah biasa.

### FR-04 Tampilkan panel briefing

- Panel berupa dialog (`role="dialog"`, `aria-label="Asisten KASANA"`) di kanan bawah, tinggi maksimum `min(72vh, 560px)`, lebar `min(92vw, 380px)`, body dapat di-scroll.
- Header: robot maskot dengan warna mood, teks "Asisten KASANA", `pageLabel`, tombol tutup (X).
- Body: paragraf `intro`; lalu kartu insight (maks 3) dengan titik warna tone (`neutral` biru/brand, `good` hijau, `warn` kuning, `bad` merah), judul, body, dan tautan aksi bila ada.
- Footer: label "Aksi cepat" + tautan `quickActions` (2 tautan); disclaimer "Penjelasan dibuat otomatis dari data di browser ini, bukan prediksi AI."
- Tombol mengapung menampilkan titik warna mood yang sama dengan `mood`.
- Saat panel terbuka, bubble disembunyikan. Saat halaman/bulan/data berubah, briefing dihitung ulang otomatis.

### FR-05 Tautan aksi, aksi cepat & selesai

- Semua tautan aksi & aksi cepat adalah route internal aplikasi: `/`, `/transaksi`, `/stok`, `/laporan`, `/simulator`, `/rekomendasi`, `/bantuan`, `/pengaturan`, dan `/transaksi?category=<id kategori>`.
- Klik tautan menavigasi ke halaman tujuan dan menutup panel; aktivitas selesai (`e`) dan proses utama berlanjut.
- Tidak ada tautan eksternal dan tidak ada form input di panel.
- Menutup panel (X/tombol/Esc) juga menyelesaikan aktivitas tanpa perubahan data.

### FR-06 Sifat lokal, read-only & privasi

- Briefing hanya dihitung dari state yang sudah dimuat (`profile`, `transactions`, `stockItems`, `month`, `pathname`); tidak mengakses/menulis `localStorage` secara langsung dan tidak membuat tabel baru.
- Tidak ada request jaringan/AI; bukan prediksi; semua teks disusun dari aturan aplikasi.
- Membuka, menutup, menekan tautan, atau mengganti halaman tidak mengubah `profile`, `transactions`, `stockItems`, `theme`, maupun data sesi.
- Briefing deterministik untuk input yang sama; tidak ada riwayat yang disimpan.
- Data terisolasi per `user_id` aktif (StoreProvider per pengguna).

## Pemetaan Data

| Data | Sumber | Dipakai untuk |
|---|---|---|
| Halaman aktif | `pathname` (router) | `pageLabel`, `intro`, `quickActions`, jenis insight, bubble |
| Bulan aktif | pemilih bulan bersama | `computeMetrics`, perbandingan bulan lalu, insight |
| Profil usaha | `kasana:state:v1:<userId>` → `profile` | Metrik, insight pengaturan, nama usaha |
| Transaksi | `kasana:state:v1:<userId>` → `transactions[]` | Metrik, insight keuangan, perbandingan, perubahan & komposisi pengeluaran |
| Stok | `kasana:state:v1:<userId>` → `stockItems[]` | Insight halaman Stok (peringatan & nilai stok) |
| Auth/sesi | `kasana:auth:v1` (lewat shell) | Menentukan widget tampil hanya saat login & profil ada |

Semua data hanya dibaca; tidak ada penulisan ke `localStorage`.

## Kasus Tepi

| Kasus | Perilaku yang diharapkan |
|---|---|
| Halaman auth (`/login`, `/register`) | Widget Asisten tidak dirender |
| Profil belum ada (onboarding) | Widget Asisten tidak dirender |
| Halaman tidak dikenal | Konteks jatuh ke `ringkasan` (label, intro, quickActions, insight ringkasan) |
| Bulan aktif tanpa transaksi | Insight keuangan/transaksi/laporan memakai pesan "belum ada transaksi"; aturan rekomendasi tetap dievaluasi dari metrik nol (mis. `R12`/`R13` bila kondisinya terpenuhi) |
| Pengeluaran bulan ini & bulan lalu sama-sama `0` | Insight perubahan pengeluaran tidak ditampilkan |
| Bulan lalu `0`, bulan ini `> 0` | Insight "Pengeluaran bulan ini mulai tercatat" (neutral) |
| Perubahan pengeluaran kecil (`< Rp100.000` atau `< 10%`) | Insight "Pengeluaran bulan ini relatif stabil" (neutral) |
| Kenaikan/penurunan signifikan | Insight "naik/turun X%" dengan tone `warn`/`good`, kategori pendorong, dan aksi yang sesuai |
| `expense = 0` | Insight komposisi pengeluaran tidak dibuat |
| `growth = null` | Insight keuangan tidak memuat kalimat pertumbuhan; insight laporan menulis "belum ada pembanding" |
| `bep = null` | Insight keuangan tidak memuat kalimat BEP |
| `profit < 0` | Insight keuangan & perbandingan laporan bertone `bad`; mood minimal `bad` |
| `score >= 80` / `< 40` / `< 60` | Tone insight keuangan `good` / `bad` / `warn` (urutan aturan: profit negatif lebih dulu) |
| Stok kosong | Insight "Stok belum diisi"; tanpa insight "Nilai stok saat ini" |
| Stok low lebih dari 3 item | Body menyebut 3 item pertama + ", dan N item lain" |
| Stok ada yang habis & ada yang menipis | Judul "{N} stok habis, {M} perlu dicek", tone `bad` |
| Rekomendasi tidak ada aksi aktif | Insight "Belum ada prioritas mendesak" (good); bubble rekomendasi khusus |
| Rekomendasi ada > 2 aksi | Tampil maksimal 2 aksi teratas; hanya aksi pertama punya action "Lihat semua rekomendasi" |
| Insight lebih dari 3 setelah penggabungan | Diambil 3 pertama; insight dengan body kosong dibuang |
| Mood dari beberapa insight | Prioritas `bad` > `warn` > `good` > `neutral` |
| Panel dibuka sebelum bubble hilang | Bubble hilang; panel tampil |
| Bubble ditutup manual / lewat 9,5 detik | Bubble hilang; muncul lagi saat pindah halaman |
| `Escape` ditekan saat panel terbuka | Panel tertutup |
| Klik tautan aksi/aksi cepat | Navigasi ke route tujuan, panel tertutup, aktivitas selesai; data tidak berubah |
| Ganti bulan aktif saat panel terbuka | Metrik, insight, mood, dan bubble diperbarui untuk bulan baru |
| Reload halaman | Panel kembali tertutup; bubble tampil otomatis untuk halaman aktif |
| Mode cetak | Widget & bubble tidak ikut tercetak |
| Akun berbeda pada perangkat sama | Briefing dihitung dari data akun aktif saja |
| `localStorage` tidak tersedia | Widget tetap berfungsi dengan state yang ada di memori tab |

## Keputusan PRD

- Asisten KASANA berupa widget mengapung di semua halaman authenticated setelah onboarding, bukan halaman menu tersendiri; aktivitas `a8` dipetakan ke buka widget → baca briefing → tutup/tautan.
- Konteks halaman memakai segmen pertama `pathname`; path tidak dikenal → fallback `ringkasan`.
- Briefing read-only dan dihitung runtime dari metrik bulanan PRD 3; halaman Stok memakai `stockItems[]` dan halaman Rekomendasi menjalankan `evaluate(metrics)` 15 aturan PRD 3. Tidak ada tabel baru.
- Batas & ambang insight mengikuti logika acuan: signifikansi perubahan pengeluaran `|delta| >= Rp100.000` dan `|rasio| >= 10%` (atau pembanding 0); ambang grup biaya Rp5.000; mood & tone sesuai tabel.
- Insight maksimal 3; rekomendasi maksimal 2 aksi teratas; hanya aksi pertama menampilkan tautan "Lihat semua rekomendasi".
- Semua tautan aksi/aksi cepat internal (route aplikasi); tidak ada chat, input bebas, atau tautan eksternal.
- Bubble auto-hide 9,5 detik per halaman; status panel tidak disimpan; widget/panel `data-no-print`.
- Konten memakai format Rupiah/persen konsisten (`rupiah`, `percent`) dan `compactRupiah` khusus teks bubble yang menyebut format ringkas.
- Tidak ada request jaringan/AI; teks bukan prediksi AI.

## Kriteria Penerimaan

| ID | Skenario | Hasil yang diharapkan | Node BPMN |
|---|---|---|---|
| AC-01 | Buka halaman aplikasi setelah login & onboarding | Tombol mengapung & bubble teaser tampil; tidak tampil di halaman auth atau onboarding; state tidak berubah | `s` → `a` → `b` → `c` |
| AC-02 | Klik tombol mengapung | Panel dialog terbuka dengan label "Asisten KASANA"; bubble disembunyikan; `aria-expanded` true | `a` → `b` → `c` → `d` |
| AC-03 | Tutup panel via tombol, X, atau `Escape` | Panel tertutup; aktivitas selesai; data tidak berubah | `d` → `e` |
| AC-04 | Buka panel di halaman `/` (ringkasan) | `pageLabel` = "Ringkasan usaha"; intro & 2 aksi cepat sesuai tabel meta; maks 3 insight sesuai urutan halaman | `b` → `c` → `d` |
| AC-05 | Navigasi ke `/transaksi`, `/stok`, `/laporan`, `/simulator`, `/rekomendasi`, `/bantuan`, `/pengaturan` lalu buka panel | Label, intro, aksi cepat, insight, dan bubble berganti sesuai halaman | `b` → `c` |
| AC-06 | Buka panel di path tidak dikenal | Fallback ke konteks `ringkasan` | `b` → `c` |
| AC-07 | Ringkasan dengan transaksi ada | Insight perubahan pengeluaran (bila ada), insight keuangan berjudul "Skor kesehatan {score} · {grade}", insight komposisi (bila expense > 0) tampil; tone sesuai aturan; maks 3 | `b` → `c` → `d` |
| AC-08 | Perubahan pengeluaran signifikan naik/turun | Judul "Pengeluaran bulan ini naik/turun {persen}", tone `warn`/`good`, body memuat nilai sebelumnya → sekarang & kategori pendorong; aksi sesuai tabel | `c` |
| AC-09 | Perubahan pengeluaran kecil | Judul "Pengeluaran bulan ini relatif stabil" tone `neutral`; action "Lihat laporan" | `c` |
| AC-10 | Pengeluaran bulan lalu `0`, bulan ini `> 0` | Insight "Pengeluaran bulan ini mulai tercatat" tone `neutral` | `c` |
| AC-11 | Halaman Stok: stok kosong | Satu insight "Stok belum diisi" dengan action "Isi stok"; bubble "Stok masih kosong..." | `c` → `d` |
| AC-12 | Halaman Stok: ada item low/habis | Insight "{out} stok habis, {low} perlu dicek" / "{low} stok menipis", tone `bad`/`warn`, maks 3 nama + "dan N item lain"; insight "Nilai stok saat ini"; bubble sesuai | `c` → `d` |
| AC-13 | Halaman Rekomendasi: ada aksi aktif | Maks 2 insight aturan teratas; tone priority 1 warn / 2 neutral / 3 good; hanya insight pertama punya action "Lihat semua rekomendasi"; bubble "Prioritas utama: ..." | `c` → `d` |
| AC-14 | Halaman Rekomendasi: tidak ada aksi aktif | Insight "Belum ada prioritas mendesak" tone `good`; bubble "Belum ada rekomendasi mendesak. Klik untuk detail." | `c` |
| AC-15 | Halaman Laporan: `growth = null` / `prevExpense = 0` | Body perbandingan menulis "belum ada pembanding" pada bagian yang tidak tersedia | `c` |
| AC-16 | `growth = null` / `bep = null` pada insight keuangan | Kalimat pertumbuhan / BEP tidak dimasukkan ke body | `c` |
| AC-17 | Mood dari kombinasi tone insight | `bad` > `warn` > `good` > `neutral`; titik warna tombol & maskot mengikuti mood | `c` |
| AC-18 | Klik tautan aksi/aksi cepat | Navigasi ke route tujuan dan panel tertutup; tidak ada perubahan data | `d` → `e` |
| AC-19 | Bubble teaser | Muncul otomatis; hilang setelah 9,5 detik atau saat ditutup/dibuka panel; muncul lagi saat pindah halaman; klik bubble membuka panel | `a` → `b` |
| AC-20 | Ganti bulan aktif saat panel terbuka | Insight, metrik, mood, dan bubble diperbarui sesuai bulan baru | `b` → `c` |
| AC-21 | Buka/tutup/navigasi/print Asisten | Tidak ada penulisan ke `localStorage`/state; tidak ada request jaringan; widget tidak tercetak | `e` |
| AC-22 | Akun berbeda pada perangkat sama | Briefing hanya memakai data akun aktif; tidak menampilkan data akun lain | — |
