# 2-prd-kelola-transaksi — KASANA - PRD Kelola Transaksi (To-Be)

- Sumber BPMN: `Documents/BPMN/1-diagram-utama.md` bagian `2-detail-catat-transaksi` (process `Process_KelolaTransaksi`, alur `f0`–`f17`)
- Sumber ERD: `Documents/ERD/1-erd-final.md` (entitas `TRANSAKSI`, referensi `CATEGORIES`)
- Status: Draft v1 — 2026-12-29
- Cakupan: aktivitas `a1` pada proses utama — lihat, catat, ubah, hapus, cari/filter transaksi

## Ringkasan

Aktivitas Kelola Transaksi membuka daftar transaksi bulan aktif, lalu pengguna memilih aksi: Catat/Edit (default), Hapus, Cari/Filter, atau Batal. Input divalidasi sebelum disimpan ke `localStorage`; setelah simpan, ringkasan, skor, dan notifikasi dihitung ulang lalu pesan sukses ditampilkan. Input tidak valid menghasilkan pesan error dan mengembalikan pengguna ke pilihan aksi (`c`).

## Ruang Lingkup

### Termasuk

- Daftar transaksi bulan aktif
- Catat transaksi baru dan ubah transaksi
- Hapus transaksi
- Cari / filter transaksi
- Validasi input dan pesan error/sukses
- Hitung ulang ringkasan, skor & notifikasi setelah simpan

### Tidak Termasuk

- Detail perhitungan ringkasan, skor, BEP, dan notifikasi (lihat PRD 1, 3, 5)
- Ekspor CSV/PDF (PRD 5)
- Pengelolaan stok (PRD 4)

## Aktor

| Aktor | Peran |
|---|---|
| Pemilik UMKM | Memilih aksi, mengisi/mengubah data, menghapus, mencari/memfilter |
| Sistem KASANA | Menampilkan daftar, memvalidasi, menyimpan, menghitung ulang turunan |

## Alur & Pemetaan Node

| Langkah | Pemicu / aksi | Reaksi sistem | Node BPMN |
|---|---|---|---|
| 1 | Buka menu Transaksi | Tampilkan daftar transaksi bulan aktif | `s` → `a` → `b` (`f0`, `f1`) |
| 2 | Pengguna memilih aksi | Cabang sesuai aksi | `b` → `c` → `k` (`f2`, `f3`) |
| 3 | Catat/Edit (default) | Form transaksi kosong atau terisi data lama | `k` → `d` (`f4` default) |
| 4 | Hapus | Pilih transaksi lalu konfirmasi hapus | `k` → `r` (`f5`, `aksi == 'hapus'`) |
| 5 | Cari/Filter | Isi filter lalu tampilkan ulang daftar tersaring | `k` → `l` → `b` (`f6`, `aksi == 'cari_filter'`; `f16`) |
| 6 | Batal | Selesai tanpa perubahan, kembali ke proses utama | `k` → `e` (`f17`, `aksi == 'batal'`) |
| 7 | Kirim input Catat/Edit | Validasi input | `d` → `v` → `g` (`f7`, `f8`) |
| 8 | Input tidak valid | Pesan error; kembali ke pilih aksi | `g` → `x` → `c` (`f9` default, `f11`) |
| 9 | Input valid | Simpan transaksi | `g` → `h` (`f10`, `valid == true`) |
| 10 | Hapus dikonfirmasi | Simpan hasil hapus | `r` → `h` (`f15`) |
| 11 | Setelah simpan | Hitung ulang ringkasan, skor & notifikasi | `h` → `i` (`f12`) |
| 12 | Selesai simpan | Tampilkan pesan sukses lalu selesai | `i` → `j` → `e` (`f13`, `f14`) |

## Kebutuhan Fungsional

### FR-01 Daftar transaksi bulan aktif

- Saat menu dibuka, sistem menampilkan transaksi milik `user_id` aktif pada bulan aktif (`b`).
- Urutan daftar: tanggal terbaru lebih dulu.
- Setiap item menampilkan tanggal, jenis, kategori, nominal (Rupiah), dan catatan bila ada.
- Bila belum ada transaksi pada periode aktif, tampilkan empty state; aksi catat tetap tersedia.
- Daftar hanya memuat transaksi milik `user_id` yang sedang login.

### FR-02 Catat transaksi

- Aksi catat membuka form kosong (`d`) dengan tanggal default hari ini; tanggal tetap boleh diubah ke tanggal lain.
- Field dan aturan validasi mengikuti FR-06.
- Submit valid → buat `TRANSAKSI` baru dengan `id` UUID dan `user_id` aktif → simpan (`h`) → hitung ulang (`i`) → pesan sukses (`j`).
- Submit tidak valid → pesan error (`x`), tidak ada data tersimpan, kembali ke pilih aksi (`c`).

### FR-03 Ubah transaksi

- Pengguna memilih transaksi dari daftar lalu memilih aksi ubah; form (`d`) terisi data lama.
- `id` dan `user_id` transaksi tidak berubah saat diubah.
- Validasi sama dengan saat catat (FR-06).
- Valid → perbarui data di `transactions[]` → hitung ulang (`i`) → pesan sukses (`j`).
- Tidak valid → data lama tidak berubah, pesan error tampil, kembali ke `c`.

### FR-04 Hapus transaksi

- Pengguna memilih transaksi lalu memilih aksi hapus (`r`).
- Sebelum dihapus, pengguna wajib mengonfirmasi pada layar yang sama; membatalkan konfirmasi tidak mengubah data.
- Konfirmasi → hapus entri transaksi dari `transactions[]` (`h`) → hitung ulang (`i`) → pesan sukses (`j`).
- Tidak ada soft delete; transaksi yang dihapus tidak muncul lagi.

### FR-05 Cari / filter transaksi

- Form filter (`l`) mendukung:

| Filter | Nilai |
|---|---|
| Rentang tanggal | `dari` dan `sampai` format `YYYY-MM-DD`; default awal–akhir bulan aktif |
| Jenis | Semua / `masuk` / `keluar` |
| Kategori | Semua atau salah satu ID kategori yang sesuai dengan jenis |
| Kata kunci catatan | Pencarian teks pada `catatan`, tidak peka huruf besar/kecil |

- Terapkan filter → tampilkan ulang daftar tersaring (`l` → `b` → `c`).
- Reset filter → kembali ke daftar transaksi bulan aktif tanpa filter.
- Filter hanya membaca data; tidak mengubah `transactions[]`.
- Bila tidak ada hasil, tampilkan empty state.

### FR-06 Validasi input transaksi

- Validasi dijalankan saat submit form Catat/Edit (`v` → `g`), untuk membuat maupun mengubah.

| Field | Wajib | Aturan |
|---|---|---|
| `tanggal` | Ya | Format `YYYY-MM-DD` dan tanggal valid; boleh tanggal di luar bulan aktif |
| `jenis` | Ya | Salah satu dari `'masuk'` atau `'keluar'` |
| `kategori` | Ya | ID kategori statis yang sesuai dengan `jenis` |
| `nominal` | Ya | Bilangan bulat Rupiah `> 0`; input hanya digit; disimpan hasil `Math.round` |
| `catatan` | Tidak | Maksimal 160 karakter |

- Kategori yang valid per jenis:

| Jenis | ID kategori |
|---|---|
| `masuk` | `penjualan`, `jasa`, `lain_masuk` |
| `keluar` | `bahan_baku`, `kemasan`, `transport`, `komisi`, `promosi`, `peralatan`, `gaji`, `sewa`, `listrik`, `lain_keluar` |

- `kategori` disimpan sebagai ID kategori statis (referensi `CATEGORIES`), bukan tabel master.
- Form mengikuti `jenis` yang dipilih untuk menyaring pilihan kategori; validasi tetap menolak kombinasi yang tidak cocok.

### FR-07 Simpan & hitung ulang turunan

- `h` menyimpan perubahan `transactions[]` ke `kasana:state:v1:<userId>`.
- `i` menghitung ulang runtime: ringkasan periode, laba, kas, sisa uang aman, BEP, skor, grafik arus kas, dan notifikasi dari `TRANSAKSI` + `PROFIL_USAHA` + `BARANG_STOK`.
- Data turunan tidak disimpan sebagai tabel; status baca notifikasi berlaku per sesi.
- `j` menampilkan pesan sukses; `e` mengakhiri aktivitas dan kembali ke proses utama (`a1` → `j` → `g5`).

### FR-08 Pesan error, sukses, dan batal

- Pesan error validasi tampil di layar; alur kembali ke pilih aksi (`x` → `c`) dan tidak ada perubahan data.
- Pesan sukses tampil setelah simpan berhasil, mencakup aksi catat, ubah, atau hapus.
- Aksi Batal (`k` → `e`) menutup aktivitas tanpa perubahan.
- `TRANSAKSI` hanya menyimpan `tanggal`; tidak ada `created_at`/`updated_at`.

## Pemetaan Data

| Data | Kunci `localStorage` | Dipakai untuk |
|---|---|---|
| Sesi login | `kasana:auth:v1` → `sessionUserId` | Menentukan `user_id` scope transaksi |
| Transaksi | `kasana:state:v1:<userId>` → `transactions[]` | Daftar, catat, ubah, hapus, cari/filter |
| Profil usaha | `kasana:state:v1:<userId>` → `profile` | Hitung ulang ringkasan/skor (baca) |
| Stok | `kasana:state:v1:<userId>` → `stockItems[]` | Hitung ulang notifikasi (baca) |

## Kasus Tepi

| Kasus | Perilaku yang diharapkan |
|---|---|
| Nominal kosong, `0`, negatif, atau desimal | Validasi gagal, error tampil, tidak tersimpan, kembali ke `c` |
| Tanggal kosong, format salah, atau tidak valid (mis. `2026-02-30`) | Validasi gagal, error tampil, tidak tersimpan |
| `kategori` tidak cocok dengan `jenis` | Validasi gagal, error tampil, tidak tersimpan |
| `catatan` lebih dari 160 karakter | Validasi gagal, error tampil, tidak tersimpan |
| Transaksi disimpan dengan tanggal di luar bulan aktif | Tersimpan; tidak muncul di daftar default bulan aktif; muncul saat filter rentang mencakup tanggal tersebut |
| Ubah tanggal transaksi ke bulan lain | Transaksi hilang dari daftar bulan aktif; data tetap ada dan ringkasan dihitung ulang |
| Hapus dibatalkan pada konfirmasi | Transaksi tetap ada; tidak ada perubahan |
| Validasi gagal saat ubah transaksi | Data lama tetap utuh; tidak ada perubahan |
| Daftar transaksi kosong | Empty state tampil; aksi catat tetap dapat dipilih |
| Filter tidak menghasilkan data | Empty state tampil; filter dapat direset ke bulan aktif |
| Batal dari pilih aksi | Tidak ada perubahan; kembali ke proses utama |
| Reload atau buka menu lagi | Data transaksi tetap dari `localStorage`; ringkasan dihitung ulang runtime |
| Akun berbeda pada perangkat yang sama | Hanya transaksi dengan `user_id` masing-masing yang tampil/berubah |

## Keputusan PRD

- Urutan daftar transaksi: tanggal terbaru lebih dulu.
- Form catat memakai tanggal default hari ini; pengguna tetap boleh mengganti tanggal ke tanggal lain.
- Hapus wajib konfirmasi sebagai bagian dari user task `r`; tidak ada soft delete atau undo.
- Filter yang disepakati: rentang tanggal (default bulan aktif), jenis, kategori, kata kunci catatan; `l` → `b` menampilkan daftar tersaring.
- Sesuai BPMN, input tidak valid dikembalikan ke `c` (pilih aksi), bukan langsung ke form; isian form tidak tersimpan.
- Kategori pada form mengikuti `jenis` yang dipilih; validasi `v` menolak kombinasi yang tidak cocok.
- `id` transaksi UUID dan tidak berubah saat diubah.

## Kriteria Penerimaan

| ID | Skenario | Hasil yang diharapkan | Node BPMN |
|---|---|---|---|
| AC-01 | Buka menu Transaksi | Daftar transaksi bulan aktif milik akun aktif tampil, urut tanggal terbaru | `s` → `a` → `b` → `c` |
| AC-02 | Catat transaksi valid | Record baru ber-ID UUID tersimpan di `transactions[]`; pesan sukses tampil; ringkasan, skor, dan notifikasi dihitung ulang | `k` → `d` → `v` → `g` → `h` → `i` → `j` → `e` |
| AC-03 | Catat dengan nominal kosong/`0`/negatif | Pesan error tampil; transaksi tidak tersimpan; kembali ke pilih aksi | `g` → `x` → `c` |
| AC-04 | Catat dengan tanggal format salah | Pesan error tampil; transaksi tidak tersimpan | `g` → `x` → `c` |
| AC-05 | Catat dengan kategori tidak sesuai jenis | Pesan error tampil; transaksi tidak tersimpan | `g` → `x` → `c` |
| AC-06 | Catat dengan catatan > 160 karakter | Pesan error tampil; transaksi tidak tersimpan | `g` → `x` → `c` |
| AC-07 | Catat transaksi dengan tanggal di luar bulan aktif | Transaksi tersimpan; tidak tampil di daftar default; tampil saat filter rentang mencakup tanggal tersebut | `h` → `i` → `j` → `e` |
| AC-08 | Ubah transaksi dengan data valid | Data berubah dengan `id` tetap; ringkasan, skor, notifikasi dihitung ulang; pesan sukses tampil | `k` → `d` → `v` → `g` → `h` → `i` → `j` → `e` |
| AC-09 | Ubah transaksi dengan data tidak valid | Pesan error tampil; data lama tetap utuh | `g` → `x` → `c` |
| AC-10 | Hapus transaksi lalu konfirmasi | Transaksi hilang dari `transactions[]`; ringkasan, skor, notifikasi dihitung ulang; pesan sukses tampil | `k` → `r` → `h` → `i` → `j` → `e` |
| AC-11 | Hapus transaksi lalu batalkan konfirmasi | Transaksi tetap ada; tidak ada perubahan | `r` |
| AC-12 | Terapkan filter kombinasi rentang tanggal, jenis, kategori, dan/atau kata kunci | Daftar hanya memuat transaksi yang cocok untuk `user_id` aktif; kembali ke layar pilih aksi | `k` → `l` → `b` → `c` |
| AC-13 | Reset filter | Daftar kembali ke transaksi bulan aktif tanpa filter | `l` → `b` → `c` |
| AC-14 | Filter tidak ada hasil / daftar kosong | Empty state tampil; filter masih dapat direset | `b` |
| AC-15 | Pilih Batal dari pilih aksi | Aktivitas selesai tanpa perubahan data | `k` → `e` |
| AC-16 | Terjadi input tidak valid | Pesan error tampil; alur kembali ke pilih aksi; tidak ada state berubah | `g` → `x` → `c` |
| AC-17 | Akun berbeda melihat menu Transaksi | Hanya transaksi milik akun aktif yang tampil dan dapat diubah | — |
