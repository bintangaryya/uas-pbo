# 4-prd-kelola-stok — KASANA - PRD Kelola Stok (To-Be)

- Sumber BPMN: `Documents/BPMN/1-diagram-utama.md` bagian `4-detail-kelola-stok` (process `Process_KelolaStok`, alur `f0`–`f19`)
- Sumber ERD: `Documents/ERD/1-erd-final.md` (entitas `BARANG_STOK`, data turunan nilai stok & status)
- Sumber perilaku: `KASANA-FIX/app/stok/page.tsx`, `KASANA-FIX/lib/notifications.ts`
- Status: Draft v1 — 2026-12-29
- Cakupan: aktivitas `a2` pada proses utama — daftar & pencarian stok, tambah barang, sesuaikan qty, hapus item, validasi, simpan, hitung ulang

## Ringkasan

Menu Stok menampilkan daftar barang milik pengguna, nilai stok, nilai jual potensial, dan pencarian. Pengguna memilih aksi: Tambah (default), Sesuaikan qty +/- , Hapus, Cari, atau Batal. Tambah barang melewati validasi (`v` → `g`); Sesuaikan dan Hapus langsung ke simpan (`h`) sesuai BPMN. Setelah perubahan disimpan, nilai stok dan notifikasi dihitung ulang (`i`), pesan sukses ditampilkan (`j`), lalu aktivitas selesai (`e`). Input tidak valid menampilkan error dan kembali ke pilih aksi (`x` → `c`). Pembelian/perubahan stok tidak membuat transaksi otomatis dan tidak ada FK ke `TRANSAKSI`.

## Ruang Lingkup

### Termasuk

- Daftar barang stok, nilai stok, nilai jual potensial, status tiap item
- Pencarian barang berdasarkan nama
- Tambah barang baru beserta validasi
- Sesuaikan qty +/- (langsung simpan)
- Hapus item (dengan konfirmasi)
- Hitung ulang nilai stok & notifikasi
- Pesan error/sukses dan batal

### Tidak Termasuk

- Ubah data master barang (nama, satuan, batas minimum, harga modal, harga jual) — tidak ada di BPMN; hanya qty yang dapat disesuaikan
- Pencatatan transaksi otomatis dari pembelian stok (tidak ada tautan ke `TRANSAKSI`)
- Perhitungan ringkasan keuangan, skor, dan rekomendasi (PRD 1, 3, 5)
- Pengelolaan transaksi (PRD 2)

## Aktor

| Aktor | Peran |
|---|---|
| Pemilik UMKM | Membuka menu Stok, mencari barang, menambah barang, menyesuaikan qty, menghapus item |
| Sistem KASANA | Menampilkan daftar & nilai stok, memvalidasi input, menyimpan perubahan, menghitung ulang nilai stok & notifikasi |

## Alur & Pemetaan Node

| Langkah | Pemicu / aksi | Reaksi sistem | Node BPMN |
|---|---|---|---|
| 1 | Buka menu Stok | Mulai aktivitas | `s` → `a` (`f0`) |
| 2 | Tampilkan daftar, nilai stok & pencarian | Ambil `stockItems[]` milik `user_id` aktif; hitung nilai stok & nilai jual potensial | `a` → `b` (`f1`) |
| 3 | Pengguna memilih aksi | Cabang sesuai aksi | `b` → `c` → `k` (`f2`, `f3`) |
| 4 | Tambah (default) | Tampilkan form isi data barang | `k` → `d` (`f4` default) |
| 5 | Sesuaikan | Sesuaikan qty +/- pada item terpilih | `k` → `m` (`f5`, `aksi == 'sesuaikan'`) |
| 6 | Hapus | Pilih item lalu konfirmasi hapus | `k` → `r` (`f6`, `aksi == 'hapus'`) |
| 7 | Cari | Masukkan kata kunci lalu tampilkan ulang daftar tersaring | `k` → `l` → `b` (`f18`, `aksi == 'cari'`; `f19`) |
| 8 | Batal | Selesai tanpa perubahan, kembali ke proses utama | `k` → `e` (`f17`, `aksi == 'batal'`) |
| 9 | Kirim input Tambah | Validasi input stok | `d` → `v` → `g` (`f7`, `f8`) |
| 10 | Input tidak valid | Pesan error; kembali ke pilih aksi | `g` → `x` → `c` (`f9` default, `f11`) |
| 11 | Input valid | Simpan perubahan stok | `g` → `h` (`f10`, `valid == true`) |
| 12 | Sesuaikan qty | Langsung simpan perubahan stok | `m` → `h` (`f12`) |
| 13 | Hapus item | Langsung simpan perubahan stok | `r` → `h` (`f13`) |
| 14 | Setelah simpan | Hitung ulang nilai stok & notifikasi | `h` → `i` (`f14`) |
| 15 | Selesai simpan | Tampilkan pesan sukses lalu selesai | `i` → `j` → `e` (`f15`, `f16`) |

## Kebutuhan Fungsional

### FR-01 Daftar stok, nilai stok & pencarian

- Saat menu dibuka, sistem menampilkan seluruh item `stockItems[]` milik `user_id` aktif (`b`).
- Ringkasan yang ditampilkan:
  - Jumlah jenis barang dan jumlah item yang perlu perhatian (`jumlah <= batas_minimum`).
  - Nilai stok = `Σ (jumlah × harga_modal)`.
  - Nilai jual potensial = `Σ (jumlah × harga_jual)`.
- Tiap item menampilkan: nama barang (plus info harga jual/satuan bila `harga_jual > 0`), jumlah + satuan, batas minimum, harga modal, nilai stok item (`jumlah × harga_modal`), status, dan aksi.
- Status turunan dihitung runtime:
  - `Habis` bila `jumlah <= 0`
  - `Menipis` bila `0 < jumlah <= batas_minimum`
  - `Aman` selain itu
- Pencarian: kata kunci dicocokkan sebagai substring pada `nama_barang`, tidak peka huruf besar/kecil; kata kunci kosong menampilkan semua item.
- Bila daftar kosong: empty state "Stok masih kosong". Bila pencarian tidak menemukan item: empty state "Barang tidak ditemukan".
- Semua nominal ditampilkan sebagai Rupiah.

### FR-02 Tambah barang

- Aksi Tambah (`d`) menampilkan form: nama barang, jumlah stok, satuan, batas minimum, harga modal/satuan, harga jual/satuan.
- Field dan aturan validasi mengikuti FR-06.
- Input valid → buat `BARANG_STOK` baru dengan `id` UUID, `user_id` aktif, nilai yang sudah ditrim → simpan (`h`) → hitung ulang (`i`) → pesan sukses (`j`).
- Item baru ditambahkan di awal daftar (`[item, ...stockItems]`).
- Nama barang yang sama boleh ditambahkan lagi sebagai item terpisah dengan `id` berbeda.
- Input tidak valid → pesan error (`x`), tidak ada data tersimpan, kembali ke pilih aksi (`c`).

### FR-03 Sesuaikan qty +/-

- Pengguna menekan tombol `-1` atau `+1` pada item (`m`).
- `jumlah` berubah menjadi `max(0, jumlah + delta)`; nilai tidak boleh negatif.
- Mengurangi saat `jumlah = 0` tetap menghasilkan `jumlah = 0`.
- Sesuaikan qty langsung disimpan ke `stockItems[]` tanpa melewati validasi form (`m` → `h`), lalu hitung ulang (`i`) dan pesan sukses (`j`) sesuai BPMN.
- Hanya `jumlah` yang berubah; nama, satuan, batas minimum, harga modal, dan harga jual tetap.
- Perubahan melewati batas minimum/0 otomatis memperbarui status (`Habis`/`Menipis`/`Aman`) dan notifikasi.

### FR-04 Hapus item

- Pengguna memilih item lalu aksi Hapus (`r`).
- Sebelum dihapus, tampil konfirmasi pada layar yang sama (mis. "Hapus {nama} dari daftar stok?"); membatalkan konfirmasi tidak mengubah data.
- Konfirmasi → hapus item dari `stockItems[]` berdasarkan `id` (`h`) → hitung ulang (`i`) → pesan sukses (`j`).
- Tidak ada soft delete; item yang dihapus tidak muncul lagi.
- Karena tidak ada FK ke `TRANSAKSI`, menghapus item stok tidak mengubah transaksi.

### FR-05 Cari barang

- Aksi Cari (`l`) meminta kata kunci lalu menampilkan ulang daftar (`l` → `b` → `c`).
- Pencarian mencocokkan substring nama barang tanpa membedakan huruf besar/kecil.
- Pencarian hanya menyaring tampilan; tidak mengubah `stockItems[]`.
- Mengosongkan kata kunci mengembalikan seluruh daftar.
- Bila tidak ada hasil: empty state "Barang tidak ditemukan" dengan saran mengosongkan pencarian.

### FR-06 Validasi input stok

- Validasi dijalankan untuk aksi Tambah (`v` → `g`). Sesuaikan qty dan Hapus tidak melewati `v` (sesuai BPMN `f12`, `f13`).
- Input angka menerima digit saja; karakter non-digit diabaikan; nilai kosong dianggap `0` kecuali harga modal.

| Field | Wajib | Aturan |
|---|---|---|
| Nama barang (`nama_barang`) | Ya | 2–80 karakter setelah trim; form membatasi 80 karakter |
| Jumlah stok (`jumlah`) | Tidak | Bilangan bulat `>= 0`; kosong = `0` |
| Satuan (`satuan`) | Ya (default `pcs`) | Maks 20 karakter setelah trim; kosong = `'pcs'` |
| Batas minimum (`batas_minimum`) | Tidak | Bilangan bulat `>= 0`; kosong = `0` |
| Harga modal (`harga_modal`) | Ya | Angka Rupiah `> 0`; kosong/`0` ditolak |
| Harga jual (`harga_jual`) | Tidak | Angka Rupiah `>= 0`; kosong = `0`; nilai `0` valid untuk bahan baku |

- `nama_barang` dan `satuan` ditrim sebelum disimpan.
- `id` UUID untuk data pengguna; tidak ada kolom waktu (`created_at`/`updated_at`).
- Validasi gagal → tampilkan pesan error, tidak ada perubahan state, kembali ke pilih aksi (`x` → `c`).

### FR-07 Simpan & hitung ulang nilai stok dan notifikasi

- `h` menyimpan perubahan `stockItems[]` ke `kasana:state:v1:<userId>` untuk aksi tambah, sesuaikan qty, dan hapus.
- `i` menghitung ulang runtime:
  - Nilai stok total dan nilai jual potensial (FR-01).
  - Status tiap item (`Habis`/`Menipis`/`Aman`).
  - Notifikasi stok turunan (tidak disimpan): item `jumlah <= 0` → "Stok {nama} habis"; item `0 < jumlah <= batas_minimum` → "Stok {nama} menipis"; bila `stockItems` kosong → "Stok barang belum diisi".
- Notifikasi stok mengikuti aturan tampil PRD 1 (maksimal 8 item, status baca per sesi, tidak disimpan).
- `j` menampilkan pesan sukses; `e` mengakhiri aktivitas dan kembali ke proses utama (`a2` → `j` → `g5`).

### FR-08 Pesan error, sukses, dan batal

- Pesan error validasi tampil; alur kembali ke pilih aksi (`x` → `c`) tanpa perubahan state.
- Pesan sukses tampil setelah perubahan tersimpan (tambah, sesuaikan, hapus) dan menyebut item yang terpengaruh.
- Aksi Batal (`k` → `e`) menutup aktivitas tanpa perubahan.
- Semua aksi stok tidak membuat atau mengubah transaksi; pembelian stok tidak ditautkan ke menu Transaksi.

## Pemetaan Data

| Data | Kunci `localStorage` | Dipakai untuk |
|---|---|---|
| Sesi login | `kasana:auth:v1` → `sessionUserId` | Menentukan `user_id` scope stok |
| Stok | `kasana:state:v1:<userId>` → `stockItems[]` | Daftar, tambah, sesuaikan qty, hapus, cari |
| Profil usaha | `kasana:state:v1:<userId>` → `profile` | Syarat akses menu (profil ada) |
| Transaksi | `kasana:state:v1:<userId>` → `transactions[]` | Tidak dibaca/ditulis proses ini |

## Kasus Tepi

| Kasus | Perilaku yang diharapkan |
|---|---|
| Nama barang kosong atau `< 2` karakter setelah trim | Validasi gagal, error tampil, item tidak tersimpan, kembali ke `c` |
| Nama barang > 80 karakter / satuan > 20 karakter | Form membatasi panjang input; data di luar batas ditolak |
| Satuan kosong | Disimpan sebagai `pcs` |
| Jumlah atau batas minimum kosong | Disimpan sebagai `0` |
| Jumlah ditambah/dikurangi hingga melewati 0 | `jumlah` di-clamp ke `0`; tidak pernah negatif |
| Batas minimum `0` dan jumlah `> 0` | Status `Aman` (karena `0 < jumlah <= 0` tidak terpenuhi) |
| Jumlah `0` | Status `Habis`; memicu notifikasi "Stok {nama} habis" |
| `0 < jumlah <= batas_minimum` | Status `Menipis`; memicu notifikasi "Stok {nama} menipis" |
| Harga modal kosong/`0` | Validasi gagal, error tampil, item tidak tersimpan |
| Harga jual `0` atau kosong | Valid (bahan baku); nilai jual potensial item = 0 |
| Tambah barang dengan nama yang sudah ada | Boleh; menjadi item terpisah dengan `id` sendiri |
| Hapus dibatalkan pada konfirmasi | Item tetap ada; tidak ada perubahan |
| Menghapus item terakhir | Daftar kosong; empty state "Stok masih kosong"; notifikasi "Stok barang belum diisi" |
| Pencarian tanpa hasil | Empty state "Barang tidak ditemukan"; data tidak berubah |
| Pencarian huruf besar/kecil campuran | Hasil tetap cocok (tidak peka huruf besar/kecil) |
| Reload atau buka menu lagi | Data stok tetap dari `localStorage`; nilai & status dihitung ulang runtime |
| Aksi stok apa pun | `transactions[]` tidak berubah (tidak ada transaksi otomatis) |
| Akun berbeda pada perangkat yang sama | Hanya `stockItems[]` milik `user_id` aktif yang tampil/berubah |

## Keputusan PRD

- Sesuai BPMN, validasi `v` hanya untuk Tambah; Sesuaikan qty langsung simpan setelah clamp `>= 0`, dan Hapus langsung simpan setelah konfirmasi.
- Konfirmasi hapus merupakan bagian dari user task `r`; tidak ada soft delete atau undo.
- Tidak ada aksi ubah data master barang selain menyesuaikan `jumlah`; untuk mengubah nama/harga/satuan pengguna menghapus lalu menambah item baru.
- Pencarian memakai substring `nama_barang`, tidak peka huruf besar/kecil; aksi Cari mengembalikan alur ke tampilan daftar (`l` → `b` → `c`).
- Item baru ditambahkan di awal daftar; nama barang duplikat diperbolehkan.
- `jumlah`, `batas_minimum`, dan `harga_jual` yang kosong disimpan sebagai `0`; `satuan` kosong disimpan sebagai `pcs`.
- Nilai `harga_jual = 0` valid untuk bahan baku.
- Pesan error validasi mengembalikan alur ke `c` sesuai BPMN; data form tidak tersimpan.

## Kriteria Penerimaan

| ID | Skenario | Hasil yang diharapkan | Node BPMN |
|---|---|---|---|
| AC-01 | Buka menu Stok saat ada item | Daftar item `user_id` aktif tampil; nilai stok, nilai jual potensial, status tiap item, dan ringkasan jenis barang tampil; state tidak berubah | `s` → `a` → `b` → `c` |
| AC-02 | Tambah barang valid (nama, satuan, jumlah, batas minimum, harga modal, harga jual) | Item baru ber-ID UUID tersimpan di `stockItems[]`; muncul di awal daftar; nilai stok & notifikasi dihitung ulang; pesan sukses tampil | `k` → `d` → `v` → `g` → `h` → `i` → `j` → `e` |
| AC-03 | Tambah dengan nama kosong / 1 karakter / spasi saja | Pesan error tampil; item tidak tersimpan; kembali ke pilih aksi | `g` → `x` → `c` |
| AC-04 | Tambah dengan harga modal kosong atau `0` | Pesan error tampil; item tidak tersimpan | `g` → `x` → `c` |
| AC-05 | Tambah dengan satuan kosong dan harga jual kosong | Tersimpan dengan `satuan = 'pcs'`, `harga_jual = 0`, `jumlah`/`batas_minimum` sesuai input atau `0` bila kosong | `h` → `i` → `j` → `e` |
| AC-06 | Tambah dengan jumlah `0` | Tersimpan; status item `Habis`; notifikasi "Stok {nama} habis" terbentuk | `h` → `i` → `j` → `e` |
| AC-07 | Tambah dengan `0 < jumlah <= batas_minimum` | Status `Menipis`; notifikasi "Stok {nama} menipis" terbentuk | `h` → `i` → `j` → `e` |
| AC-08 | Tambah dengan `jumlah > batas_minimum` | Status `Aman`; tidak ada notifikasi stok untuk item tersebut | `h` → `i` → `j` → `e` |
| AC-09 | Tambah dengan panjang nama > 80 / satuan > 20 | Input dibatasi/ditolak; data di luar batas tidak tersimpan | `v` → `g` |
| AC-10 | Sesuaikan `+1` pada item | `jumlah` bertambah 1; tersimpan langsung; nilai stok, status, notifikasi dihitung ulang; pesan sukses | `k` → `m` → `h` → `i` → `j` → `e` |
| AC-11 | Sesuaikan `-1` pada item dengan `jumlah = 0` | `jumlah` tetap `0`; status tetap `Habis`; tidak negatif | `k` → `m` → `h` → `i` → `j` → `e` |
| AC-12 | Sesuaikan `-1` sampai `jumlah` menyentuh batas minimum / `0` | Status berubah sesuai aturan: `Menipis` saat `0 < jumlah <= batas_minimum`, `Habis` saat `jumlah = 0` | `m` → `h` → `i` |
| AC-13 | Hapus item lalu konfirmasi | Item hilang dari `stockItems[]`; nilai stok & notifikasi dihitung ulang; pesan sukses tampil | `k` → `r` → `h` → `i` → `j` → `e` |
| AC-14 | Hapus item lalu batalkan konfirmasi | Item tetap ada; tidak ada perubahan | `r` |
| AC-15 | Cari dengan kata kunci (huruf besar/kecil campuran) | Daftar hanya memuat item yang namanya cocok substring; data tidak berubah; kembali ke tampilan daftar | `k` → `l` → `b` → `c` |
| AC-16 | Cari dengan kata kunci tanpa hasil | Empty state "Barang tidak ditemukan"; mengosongkan kata kunci menampilkan seluruh daftar | `l` → `b` |
| AC-17 | Daftar stok kosong | Empty state "Stok masih kosong"; ringkasan nilai stok Rp0 | `b` |
| AC-18 | Nilai stok & nilai jual potensial beberapa item | Nilai stok = `Σ jumlah × harga_modal`; nilai jual potensial = `Σ jumlah × harga_jual`; nilai stok item per baris = `jumlah × harga_modal` | `b`, `i` |
| AC-19 | Pilih Batal dari pilih aksi | Aktivitas selesai tanpa perubahan data | `k` → `e` |
| AC-20 | Tambah/sesuaikan/hapus item | `transactions[]` tidak berubah; tidak ada transaksi baru dari aksi stok | — |
| AC-21 | Akun berbeda pada perangkat yang sama | Hanya `stockItems[]` milik akun aktif yang tampil dan dapat diubah | — |
| AC-22 | Tambah dua item dengan nama sama | Kedua item tersimpan terpisah dengan `id` berbeda | `h` → `i` → `j` → `e` |
