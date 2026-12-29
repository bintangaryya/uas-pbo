# 1-prd-utama — KASANA - PRD Proses Utama (To-Be)

- Sumber BPMN: `Documents/BPMN/1-diagram-utama.md` (process `proc`, alur `f0`–`f32`)
- Sumber ERD: `Documents/ERD/1-erd-final.md`
- Status: Draft v1 — 2026-12-29
- Cakupan: proses `proc` (auth, onboarding, dashboard, navigasi, logout) dan aturan bersama lintas fitur; detail aktivitas `a1`–`a8` ada di PRD 2–9

## Ringkasan

Proses utama mengatur perjalanan pengguna dari membuka KASANA sampai keluar akun:

1. Aplikasi dibuka → cek sesi (`g1`). Belum login → `login` (Daftar / Masuk / Akun demo) → `val` → `g2`.
2. Akun valid → cek profil usaha (`g3`). Belum ada → `wiz` → `save` → `g4`; sudah ada → `g3` → `g4`.
3. Profil siap → `dash` menampilkan ringkasan keuangan dan notifikasi.
4. Pengguna memilih satu aktivitas (`pick` → `a1`–`a8`), lalu `j` → `g5`: "Lanjut" kembali ke `g1` (sesi masih aktif → dashboard), "Keluar" ke `out` (logout) → `e`.

## Ruang Lingkup

### Termasuk

- Pendaftaran akun, masuk, dan "Akun demo"
- Validasi akun dan pengelolaan sesi (`sessionUserId`)
- Onboarding profil usaha dan validasinya
- Dashboard: ringkasan periode, grafik arus kas, notifikasi
- Navigasi ke 8 aktivitas dan logout
- Requirement bersama: isolasi data per `user_id`, tema, format nominal Rupiah, penyimpanan `localStorage`

### Tidak Termasuk

- Perilaku detail tiap aktivitas `a1`–`a8` (lihat PRD 2–9)
- Hapus akun dari UI (tidak ada; ERD hanya menyatakan cascade konseptual)
- Sinkronisasi server, multi-perangkat, atau backend

## Aktor

| Aktor | Peran |
|---|---|
| Pemilik UMKM | Mendaftar/masuk, mengisi profil usaha, memilih aktivitas, keluar |
| Sistem KASANA | Validasi akun & profil, menyimpan state, menghitung ringkasan & notifikasi, mengarahkan layar |

## Alur & Pemetaan Node

| Langkah | Pemicu / aksi | Reaksi sistem | Node BPMN |
|---|---|---|---|
| 1 | Pengguna membuka KASANA | Cek apakah `sessionUserId` valid | `s` → `g1` |
| 2 | Belum ada sesi | Tampilkan layar Daftar / Masuk / Akun demo | `g1` → `login` (`f1` default) |
| 3 | Sesi ada | Lewati auth, cek profil usaha | `g1` → `g3` (`f2`, `sudahLogin == true`) |
| 4 | Kirim form auth | Validasi akun (format, duplikasi, kredensial, akun demo) | `login` → `val` → `g2` |
| 5 | Akun tidak valid | Tampilkan pesan error, tetap di `login` | `g2` → `login` (`f5` default) |
| 6 | Akun valid | Aktifkan sesi, cek profil | `g2` → `g3` (`f6`, `valid == true`) |
| 7 | Profil belum ada | Tampilkan onboarding `wiz` | `g3` → `wiz` (`f7` default) |
| 8 | Kirim profil | Validasi & simpan profil | `wiz` → `save` → `g4` |
| 9 | Profil sudah ada | Lewati onboarding | `g3` → `g4` (`f10`, `profilAda == true`) |
| 10 | Profil siap | Tampilkan ringkasan & notifikasi | `g4` → `dash` |
| 11 | Pilih aktivitas | Buka call activity sesuai pilihan; default Transaksi | `dash` → `pick` → `a1`–`a8` |
| 12 | Aktivitas selesai | Kembali ke dashboard atau logout | `a1`–`a8` → `j` → `g5` |
| 13 | Lanjut | Cek sesi lagi (sesi aktif → langsung dashboard) | `g5` → `g1` (`f26` default) |
| 14 | Keluar | Kosongkan sesi lalu selesai | `g5` → `out` → `e` (`f27`, `logout == true`) |

## Kebutuhan Fungsional

### FR-01 Daftar akun

- Form pendaftaran: nama, email, password.
- Email dinormalisasi lowercase, wajib unik, dan `demo@kasana.id` tidak boleh dipakai lewat form biasa.
- Akun disimpan sebagai `USER` baru: `id` UUID, `nama`, `email`, `password_hash` (PBKDF2-SHA256), `salt` acak, `hash_iterations` = 60.000, `is_demo = false`, `created_at`.
- Password asli tidak pernah disimpan; hanya hash.
- Setelah validasi berhasil, sesi aktif (`sessionUserId = USER.id`) dan pengguna lanjut ke cek profil (`g3`).

### FR-02 Masuk

- Form masuk: email, password.
- Kredensial dicocokkan terhadap `USER` (email lowercase, hash + salt + iterasi tersimpan).
- Berhasil → sesi aktif → `g3`.
- Gagal → pesan error, tidak membuat sesi, tetap di `login` (`g2` → `f5` → `login`).

### FR-03 Akun demo

- "Akun demo" tersedia di layar auth sebagai jalur masuk tersendiri.
- Akun demo adalah `USER` biasa dengan `is_demo = true` dan email `demo@kasana.id`; satu akun demo per perangkat.
- Bila akun demo belum ada, tombol "Akun demo" membuatkannya; bila sudah ada, langsung memakai akun tersebut.
- Akun demo tidak bisa didaftarkan lewat form pendaftaran biasa.
- Data akun demo terisolasi pada `user_id`-nya sendiri.

### FR-04 Validasi akun & pesan error

- Validasi mencakup: field wajib terisi, format email, email duplikat (khusus daftar), kredensial salah (khusus masuk).
- Pesan error ditampilkan di layar auth; pengguna tetap di `login` dan bisa mencoba lagi.
- Tidak ada sesi yang dibuat dan tidak ada state bisnis yang diubah saat validasi gagal.

### FR-05 Onboarding profil usaha

- Tampil hanya saat `PROFIL_USAHA` belum ada untuk `user_id` aktif (`g3` → `wiz`).
- Field dan aturan validasi:

| Field | Aturan |
|---|---|
| Nama usaha (`nama_usaha`) | Wajib; 2–60 karakter setelah trim |
| Nama pemilik (`nama_pemilik`) | Opsional; maks 60 karakter |
| Jenis usaha (`jenis_usaha`) | Wajib salah satu: `kuliner`, `retail`, `jasa`, `fashion`, `kerajinan`, `pertanian`, `lainnya` |
| Kas awal (`kas_awal`) | Wajib; `>= 0` |
| Biaya tetap (`biaya_tetap`) | Wajib; `> 0` |
| Target laba (`target_laba`) | Wajib; `>= 0` (nilai `0` = target nonaktif) |

- Input tidak valid → pesan error, tetap di layar onboarding, profil tidak tersimpan.
- Input valid → simpan `PROFIL_USAHA` untuk `user_id` aktif → `g4` → dashboard.

### FR-06 Dashboard

- Menampilkan ringkasan bulan aktif: ringkasan periode, laba, kas, sisa uang aman, BEP, skor, dan grafik arus kas.
- Semua angka dihitung runtime dari `TRANSAKSI` + `PROFIL_USAHA` + `BARANG_STOK`; tidak disimpan sebagai tabel.
- Notifikasi (lonceng): maksimal 8 item tampil; status baca berlaku per sesi dan tidak disimpan.
- Pada saat state akun belum punya transaksi/stok, dashboard tetap tampil dengan nilai nol/kosong.

### FR-07 Navigasi aktivitas

- Dashboard menyediakan 8 aktivitas:

| Pilihan | Call Activity | Kondisi |
|---|---|---|
| Kelola transaksi (default) | `a1` | default (`f13`) |
| Kelola stok | `a2` | `aktivitas == 'stok'` |
| Lihat laporan & ekspor | `a3` | `aktivitas == 'laporan'` |
| Lihat rekomendasi | `a4` | `aktivitas == 'rekomendasi'` |
| Jalankan simulator | `a5` | `aktivitas == 'simulator'` |
| Ubah pengaturan | `a6` | `aktivitas == 'pengaturan'` |
| Pusat bantuan | `a7` | `aktivitas == 'bantuan'` |
| Asisten KASANA | `a8` | `aktivitas == 'asisten'` |

- Setiap aktivitas kembali ke `j`; dari `j` pengguna dapat memilih aktivitas lain lewat dashboard (`g5` → `g1`).

### FR-08 Lanjut & logout

- Setelah aktivitas selesai, `g5` "Lanjut?" default "Lanjut" → `g1`; karena sesi masih aktif, alur langsung ke dashboard.
- "Keluar" (`logout == true`) → `out`: mengosongkan `sessionUserId` saja, data akun tetap tersimpan, lalu `e`.
- Setelah logout, membuka KASANA lagi menampilkan layar auth.

### FR-09 Sesi & isolasi data

- Penyimpanan auth: `kasana:auth:v1` berisi `users[]` dan `sessionUserId` (`USER.id` atau `null`).
- Penyimpanan bisnis: `kasana:state:v1:<userId>` berisi `profile`, `theme`, `transactions[]`, `stockItems[]`.
- Semua baca/tulis state bisnis selalu difilter oleh `user_id` aktif; akun demo memakai baris sendiri.
- Satu perangkat hanya punya satu sesi aktif; data setiap akun terpisah per `userId`.
- Kunci lama `kasana:state:v1` (sebelum ada akun) dimigrasikan ke akun pertama yang mendaftar.
- Reload halaman saat sesi aktif mempertahankan sesi dan langsung menuju `g3` → `g4`/`wiz`.

### FR-10 Tema & format nominal (bersama)

- Tema tersimpan di `PENGATURAN.tema` dengan nilai `'light'` / `'dark'`; default `'light'` bila baris belum ada.
- Tema berlaku global di semua layar dan dipertahankan setelah reload.
- Nominal Rupiah disimpan sebagai bilangan bulat (`Math.round`); input menerima digit angka.

## Pemetaan Data

| Data | Kunci `localStorage` | Dipakai proses utama untuk |
|---|---|---|
| Akun & sesi | `kasana:auth:v1` → `users[]`, `sessionUserId` | Daftar, masuk, akun demo, cek sesi, logout |
| Profil usaha | `kasana:state:v1:<userId>` → `profile` | Onboarding, ringkasan dashboard |
| Tema | `kasana:state:v1:<userId>` → `theme` | Tema default & tampilan |
| Transaksi | `kasana:state:v1:<userId>` → `transactions[]` | Ringkasan, grafik arus kas, notifikasi (baca saja) |
| Stok | `kasana:state:v1:<userId>` → `stockItems[]` | Notifikasi & ringkasan (baca saja) |

## Kasus Tepi

| Kasus | Perilaku yang diharapkan |
|---|---|
| `kasana:auth:v1` belum ada | Dianggap belum login → `g1` → `login` |
| Reload saat sesi aktif | `sessionUserId` valid → `g1` → `g3`; profil ada → dashboard, belum ada → onboarding |
| `sessionUserId` menunjuk `USER` yang tidak ada | Diperlakukan belum login; pointer sesi dikosongkan |
| Email didaftarkan dengan huruf besar | Dinormalisasi lowercase; duplikat tetap terdeteksi |
| Email sudah terdaftar | Pendaftaran ditolak, error tampil, tetap di `login` |
| `demo@kasana.id` dikirim lewat form pendaftaran | Ditolak; email dicadangkan untuk akun demo |
| Password salah | Error, tidak membuat sesi, tetap di `login` |
| Login dengan akun yang sudah punya profil | Onboarding dilewati (`g3` → `g4` → `dash`) |
| Profil tidak valid | Error tampil, tetap di onboarding, tidak tersimpan |
| Logout lalu login kembali | Sesi baru aktif; profil, transaksi, stok, dan tema sebelumnya tetap ada |
| Dua akun pada perangkat yang sama | Data terisolasi per `userId`; akun demo tidak berbagi data dengan akun biasa |
| State akun baru tanpa transaksi/stok | Dashboard tetap tampil dengan nilai nol/kosong |

## Keputusan PRD

- BPMN `proc` tidak memodelkan cabang error untuk onboarding (`save` → `g4` → `dash`). PRD menetapkan: input profil tidak valid ditahan di `wiz` dengan pesan error, `save` dan `g4` hanya dilewati setelah data valid.
- Tombol "Akun demo" tetap menjalani `login` → `val` agar konsisten dengan proses validasi akun.
- Dashboard bersifat baca-saja; seluruh perubahan data dilakukan lewat aktivitas `a1`–`a8`.
- Reset data (`k2`) dan muat data contoh (`k3`) bukan bagian proses utama; keduanya berada di PRD Pengaturan dan, untuk reset, mengembalikan pengguna ke onboarding (`g5` → `g1` → `g3` → `wiz`).

## Kriteria Penerimaan

| ID | Skenario | Hasil yang diharapkan | Node BPMN |
|---|---|---|---|
| AC-01 | Daftar akun baru dengan nama, email, password valid (email huruf besar) | Akun tersimpan dengan email lowercase, `is_demo = false`, password ter-hash; sesi aktif; lanjut cek profil | `login` → `val` → `g2` → `g3` |
| AC-02 | Daftar dengan email yang sudah terdaftar atau `demo@kasana.id` | Error tampil; akun tidak dibuat; tidak ada sesi; tetap di layar auth | `g2` → `login` |
| AC-03 | Masuk dengan email & password benar | Sesi aktif (`sessionUserId = USER.id`); lanjut cek profil | `login` → `val` → `g2` → `g3` |
| AC-04 | Masuk dengan password salah | Pesan error tampil; tidak ada sesi; tetap di layar auth | `g2` → `login` |
| AC-05 | Tekan "Akun demo" saat belum ada akun demo | Akun demo (`is_demo = true`, `demo@kasana.id`) dibuat; sesi aktif; lanjut cek profil | `login` → `val` → `g2` → `g3` |
| AC-06 | Tekan "Akun demo" saat akun demo sudah ada | Memakai akun demo yang sama; tidak membuat akun kedua | `login` → `val` → `g2` → `g3` |
| AC-07 | Akun valid tanpa profil usaha | Layar onboarding tampil | `g3` → `wiz` |
| AC-08 | Akun valid yang sudah punya profil | Onboarding dilewati; langsung dashboard | `g3` → `g4` → `dash` |
| AC-09 | Simpan profil dengan data valid | Profil tersimpan pada `kasana:state:v1:<userId>`; dashboard tampil | `wiz` → `save` → `g4` → `dash` |
| AC-10 | Simpan profil tidak valid (mis. nama usaha < 2 karakter atau biaya tetap 0) | Pesan error tampil; profil tidak tersimpan; tetap di onboarding | `wiz` → `save` (gagal) |
| AC-11 | Dashboard dibuka | Ringkasan, grafik arus kas, dan notifikasi (maks. 8 item) tampil; status baca notifikasi tidak tersimpan | `dash` |
| AC-12 | Pilih aktivitas dari dashboard | Aktivitas default membuka Kelola Transaksi; pilihan lain membuka `a1`–`a8` sesuai kondisinya | `pick` → `a1`–`a8` |
| AC-13 | Aktivitas selesai lalu pilih "Lanjut" | Kembali ke dashboard karena sesi masih aktif | `j` → `g5` → `g1` → `g3` → `g4` → `dash` |
| AC-14 | Pilih "Keluar" | `sessionUserId` menjadi `null`; data akun tetap ada; proses selesai | `g5` → `out` → `e` |
| AC-15 | Reload saat sesi aktif | Sesi tetap aktif; pengguna langsung ke cek profil/dashboard tanpa login ulang | `g1` → `g3` |
| AC-16 | Dua akun berbeda pada satu perangkat | Setiap akun hanya melihat profil, transaksi, stok, dan temanya sendiri | — |
| AC-17 | Daftar akun pertama saat kunci lama `kasana:state:v1` masih ada | Data lama dimigrasikan ke akun pertama yang mendaftar | — |

## Referensi

- BPMN: `Documents/BPMN/1-diagram-utama.md`
- ERD: `Documents/ERD/1-erd-final.md`
- PRD lanjutan: `Documents/PRD/2-prd-kelola-transaksi.md` … `Documents/PRD/9-prd-asisten.md` (satu file per PRD)
