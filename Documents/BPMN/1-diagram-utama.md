# 1-diagram-utama — KASANA - Proses Utama (To-Be)

- File BPMN: `1-diagram-utama.bpmn`
- Process ID: `proc`
- Pool: KASANA - Proses Utama (To-Be)
- Konversi Markdown: 2026-12-28

## Lane & Node

| Lane | ID | Tipe | Nama |
|---|---|---|---|
| Pemilik UMKM | `s` | Start Event | Buka KASANA |
| Sistem KASANA | `g1` | Exclusive Gateway | Sudah login? |
| Pemilik UMKM | `login` | User Task | Daftar / Masuk / Akun demo |
| Sistem KASANA | `val` | Service Task | Validasi akun |
| Sistem KASANA | `g2` | Exclusive Gateway | Valid? |
| Sistem KASANA | `g3` | Exclusive Gateway | Profil ada? |
| Pemilik UMKM | `wiz` | User Task | Isi profil usaha |
| Sistem KASANA | `save` | Service Task | Validasi & simpan profil |
| Sistem KASANA | `g4` | Exclusive Gateway | Profil siap |
| Sistem KASANA | `dash` | Service Task | Tampilkan ringkasan & notifikasi |
| Pemilik UMKM | `pick` | Exclusive Gateway | Pilih aktivitas |
| Pemilik UMKM | `a1` | Call Activity | Kelola transaksi |
| Pemilik UMKM | `a2` | Call Activity | Kelola stok |
| Pemilik UMKM | `a3` | Call Activity | Lihat laporan & ekspor |
| Pemilik UMKM | `a4` | Call Activity | Lihat rekomendasi |
| Pemilik UMKM | `a5` | Call Activity | Jalankan simulator |
| Pemilik UMKM | `a6` | Call Activity | Ubah pengaturan |
| Pemilik UMKM | `a7` | Call Activity | Pusat bantuan |
| Pemilik UMKM | `a8` | Call Activity | Asisten KASANA |
| Pemilik UMKM | `j` | Exclusive Gateway | Aktivitas selesai |
| Pemilik UMKM | `g5` | Exclusive Gateway | Lanjut? |
| Pemilik UMKM | `out` | User Task | Logout |
| Pemilik UMKM | `e` | End Event | Selesai |

## Gateway

| Gateway | Nama | Default | Flow Keluar |
|---|---|---|---|
| `g1` | Sudah login? | `f1` | `f1`, `f2` |
| `g2` | Valid? | `f5` | `f5`, `f6` |
| `g3` | Profil ada? | `f7` | `f7`, `f10` |
| `g4` | Profil siap | — | `f11` |
| `pick` | Pilih aktivitas | `f13` | `f13`, `f14`, `f15`, `f16`, `f17`, `f18`, `f29`, `f31` |
| `j` | Aktivitas selesai | — | `f25` |
| `g5` | Lanjut? | `f26` | `f26`, `f27` |

## Alur

| ID | Dari | Ke | Nama | Kondisi / Default |
|---|---|---|---|---|
| `f0` | `s` | `g1` |  | — |
| `f1` | `g1` | `login` | Belum | default |
| `f2` | `g1` | `g3` | Sudah | sudahLogin == true |
| `f3` | `login` | `val` |  | — |
| `f4` | `val` | `g2` |  | — |
| `f5` | `g2` | `login` | Tidak | default |
| `f6` | `g2` | `g3` | Ya | valid == true |
| `f7` | `g3` | `wiz` | Belum | default |
| `f8` | `wiz` | `save` |  | — |
| `f9` | `save` | `g4` |  | — |
| `f10` | `g3` | `g4` | Ada | profilAda == true |
| `f11` | `g4` | `dash` |  | — |
| `f12` | `dash` | `pick` |  | — |
| `f13` | `pick` | `a1` |  | default |
| `f14` | `pick` | `a2` |  | aktivitas == 'stok' |
| `f15` | `pick` | `a3` |  | aktivitas == 'laporan' |
| `f16` | `pick` | `a4` |  | aktivitas == 'rekomendasi' |
| `f17` | `pick` | `a5` |  | aktivitas == 'simulator' |
| `f18` | `pick` | `a6` |  | aktivitas == 'pengaturan' |
| `f19` | `a1` | `j` |  | — |
| `f20` | `a2` | `j` |  | — |
| `f21` | `a3` | `j` |  | — |
| `f22` | `a4` | `j` |  | — |
| `f23` | `a5` | `j` |  | — |
| `f24` | `a6` | `j` |  | — |
| `f25` | `j` | `g5` |  | — |
| `f26` | `g5` | `g1` | Lanjut | default |
| `f27` | `g5` | `out` | Keluar | logout == true |
| `f28` | `out` | `e` |  | — |
| `f29` | `pick` | `a7` | Bantuan | aktivitas == 'bantuan' |
| `f30` | `a7` | `j` |  | — |
| `f31` | `pick` | `a8` | Asisten | aktivitas == 'asisten' |
| `f32` | `a8` | `j` |  | — |

## Diagram Mermaid

```mermaid
flowchart LR
  subgraph L1["Pemilik UMKM"]
    s["Start Event: Buka KASANA"]
    login["User Task: Daftar / Masuk / Akun demo"]
    wiz["User Task: Isi profil usaha"]
    pick["Exclusive Gateway: Pilih aktivitas"]
    a1["Call Activity: Kelola transaksi"]
    a2["Call Activity: Kelola stok"]
    a3["Call Activity: Lihat laporan & ekspor"]
    a4["Call Activity: Lihat rekomendasi"]
    a5["Call Activity: Jalankan simulator"]
    a6["Call Activity: Ubah pengaturan"]
    a7["Call Activity: Pusat bantuan"]
    a8["Call Activity: Asisten KASANA"]
    j["Exclusive Gateway: Aktivitas selesai"]
    g5["Exclusive Gateway: Lanjut?"]
    out["User Task: Logout"]
    e["End Event: Selesai"]
  end
  subgraph L2["Sistem KASANA"]
    g1["Exclusive Gateway: Sudah login?"]
    val["Service Task: Validasi akun"]
    g2["Exclusive Gateway: Valid?"]
    g3["Exclusive Gateway: Profil ada?"]
    save["Service Task: Validasi & simpan profil"]
    g4["Exclusive Gateway: Profil siap"]
    dash["Service Task: Tampilkan ringkasan & notifikasi"]
  end
  s --> g1
  g1 -->|Belum / default| login
  g1 -->|Sudah / sudahLogin == true| g3
  login --> val
  val --> g2
  g2 -->|Tidak / default| login
  g2 -->|Ya / valid == true| g3
  g3 -->|Belum / default| wiz
  wiz --> save
  save --> g4
  g3 -->|Ada / profilAda == true| g4
  g4 --> dash
  dash --> pick
  pick -->|default| a1
  pick -->|aktivitas == 'stok'| a2
  pick -->|aktivitas == 'laporan'| a3
  pick -->|aktivitas == 'rekomendasi'| a4
  pick -->|aktivitas == 'simulator'| a5
  pick -->|aktivitas == 'pengaturan'| a6
  a1 --> j
  a2 --> j
  a3 --> j
  a4 --> j
  a5 --> j
  a6 --> j
  j --> g5
  g5 -->|Lanjut / default| g1
  g5 -->|Keluar / logout == true| out
  out --> e
  pick -->|Bantuan / aktivitas == 'bantuan'| a7
  a7 --> j
  pick -->|Asisten / aktivitas == 'asisten'| a8
  a8 --> j
```

> Kondisi gateway ditulis sebagai ekspresi deskriptif; eksekusi sebenarnya ada di mesin aturan/aplikasi.


# 2-detail-catat-transaksi — Detail - Kelola Transaksi (To-Be)

- File BPMN: `2-detail-catat-transaksi.bpmn`
- Process ID: `Process_KelolaTransaksi`
- Pool: Detail - Kelola Transaksi (To-Be)
- Konversi Markdown: 2026-12-28

## Lane & Node

| Lane | ID | Tipe | Nama |
|---|---|---|---|
| Pemilik UMKM | `s` | Start Event | Mulai |
| Pemilik UMKM | `a` | User Task | Buka menu Transaksi |
| Sistem KASANA | `b` | Service Task | Tampilkan transaksi bulan aktif |
| Pemilik UMKM | `c` | User Task | Pilih aksi transaksi |
| Pemilik UMKM | `k` | Exclusive Gateway | Aksi? |
| Pemilik UMKM | `d` | User Task | Isi / ubah transaksi |
| Pemilik UMKM | `r` | User Task | Hapus transaksi |
| Pemilik UMKM | `l` | User Task | Cari / filter transaksi |
| Sistem KASANA | `v` | Service Task | Validasi input |
| Sistem KASANA | `g` | Exclusive Gateway | Valid? |
| Sistem KASANA | `x` | Service Task | Tampilkan pesan error |
| Sistem KASANA | `h` | Service Task | Simpan transaksi (localStorage) |
| Sistem KASANA | `i` | Service Task | Hitung ulang ringkasan, skor & notifikasi |
| Sistem KASANA | `j` | Service Task | Tampilkan pesan sukses |
| Pemilik UMKM | `e` | End Event | Selesai |

## Gateway

| Gateway | Nama | Default | Flow Keluar |
|---|---|---|---|
| `k` | Aksi? | `f4` | `f4`, `f5`, `f6`, `f17` |
| `g` | Valid? | `f9` | `f9`, `f10` |

## Alur

| ID | Dari | Ke | Nama | Kondisi / Default |
|---|---|---|---|---|
| `f0` | `s` | `a` |  | — |
| `f1` | `a` | `b` |  | — |
| `f2` | `b` | `c` |  | — |
| `f3` | `c` | `k` |  | — |
| `f4` | `k` | `d` | Catat/Edit | default |
| `f5` | `k` | `r` | Hapus | aksi == 'hapus' |
| `f6` | `k` | `l` | Cari/Filter | aksi == 'cari_filter' |
| `f7` | `d` | `v` |  | — |
| `f8` | `v` | `g` |  | — |
| `f9` | `g` | `x` | Tidak | default |
| `f10` | `g` | `h` | Ya | valid == true |
| `f11` | `x` | `c` |  | — |
| `f12` | `h` | `i` |  | — |
| `f13` | `i` | `j` |  | — |
| `f14` | `j` | `e` |  | — |
| `f15` | `r` | `h` |  | — |
| `f16` | `l` | `b` |  | — |
| `f17` | `k` | `e` | Batal | aksi == 'batal' |

## Diagram Mermaid

```mermaid
flowchart LR
  subgraph L1["Pemilik UMKM"]
    s["Start Event: Mulai"]
    a["User Task: Buka menu Transaksi"]
    c["User Task: Pilih aksi transaksi"]
    k["Exclusive Gateway: Aksi?"]
    d["User Task: Isi / ubah transaksi"]
    r["User Task: Hapus transaksi"]
    l["User Task: Cari / filter transaksi"]
    e["End Event: Selesai"]
  end
  subgraph L2["Sistem KASANA"]
    b["Service Task: Tampilkan transaksi bulan aktif"]
    v["Service Task: Validasi input"]
    g["Exclusive Gateway: Valid?"]
    x["Service Task: Tampilkan pesan error"]
    h["Service Task: Simpan transaksi (localStorage)"]
    i["Service Task: Hitung ulang ringkasan, skor & notifikasi"]
    j["Service Task: Tampilkan pesan sukses"]
  end
  s --> a
  a --> b
  b --> c
  c --> k
  k -->|Catat/Edit / default| d
  k -->|Hapus / aksi == 'hapus'| r
  k -->|Cari/Filter / aksi == 'cari_filter'| l
  k -->|Batal / aksi == 'batal'| e
  d --> v
  v --> g
  g -->|Tidak / default| x
  g -->|Ya / valid == true| h
  x --> c
  h --> i
  i --> j
  j --> e
  r --> h
  l --> b
```

> Kondisi gateway ditulis sebagai ekspresi deskriptif; eksekusi sebenarnya ada di mesin aturan/aplikasi.


# 3-detail-rekomendasi — Detail - Rekomendasi Forward Chaining (To-Be)

- File BPMN: `3-detail-rekomendasi.bpmn`
- Process ID: `Process_Rekomendasi`
- Pool: Detail - Rekomendasi Forward Chaining (To-Be)
- Konversi Markdown: 2026-12-28

## Lane & Node

| Lane | ID | Tipe | Nama |
|---|---|---|---|
| Pemilik UMKM | `s` | Start Event | Mulai |
| Pemilik UMKM | `a` | User Task | Buka menu Rekomendasi |
| Sistem KASANA | `b` | Service Task | Ambil data bulan aktif |
| Sistem KASANA | `c` | Service Task | Hitung metrik keuangan |
| Sistem KASANA | `d` | Service Task | Bentuk fakta awal |
| Sistem KASANA | `m` | Exclusive Gateway | Kumpulan fakta |
| Sistem KASANA | `r` | Service Task | Cocokkan fakta dengan 15 aturan |
| Sistem KASANA | `g` | Exclusive Gateway | Ada fakta baru? |
| Sistem KASANA | `t` | Service Task | Tambah fakta & aktifkan aturan |
| Sistem KASANA | `u` | Service Task | Urutkan aksi menurut prioritas |
| Sistem KASANA | `v` | Service Task | Tampilkan fakta, aturan & aksi |
| Pemilik UMKM | `w` | User Task | Baca prioritas aksi |
| Pemilik UMKM | `e` | End Event | Selesai |

## Gateway

| Gateway | Nama | Default | Flow Keluar |
|---|---|---|---|
| `m` | Kumpulan fakta | — | `f5` |
| `g` | Ada fakta baru? | `f9` | `f7`, `f9` |

## Alur

| ID | Dari | Ke | Nama | Kondisi / Default |
|---|---|---|---|---|
| `f0` | `s` | `a` |  | — |
| `f1` | `a` | `b` |  | — |
| `f2` | `b` | `c` |  | — |
| `f3` | `c` | `d` |  | — |
| `f4` | `d` | `m` |  | — |
| `f5` | `m` | `r` |  | — |
| `f6` | `r` | `g` |  | — |
| `f7` | `g` | `t` | Ya | faktaBaru == true |
| `f8` | `t` | `m` |  | — |
| `f9` | `g` | `u` | Tidak | default |
| `f10` | `u` | `v` |  | — |
| `f11` | `v` | `w` |  | — |
| `f12` | `w` | `e` |  | — |

## Diagram Mermaid

```mermaid
flowchart LR
  subgraph L1["Pemilik UMKM"]
    s["Start Event: Mulai"]
    a["User Task: Buka menu Rekomendasi"]
    w["User Task: Baca prioritas aksi"]
    e["End Event: Selesai"]
  end
  subgraph L2["Sistem KASANA"]
    b["Service Task: Ambil data bulan aktif"]
    c["Service Task: Hitung metrik keuangan"]
    d["Service Task: Bentuk fakta awal"]
    m["Exclusive Gateway: Kumpulan fakta"]
    r["Service Task: Cocokkan fakta dengan 15 aturan"]
    g["Exclusive Gateway: Ada fakta baru?"]
    t["Service Task: Tambah fakta & aktifkan aturan"]
    u["Service Task: Urutkan aksi menurut prioritas"]
    v["Service Task: Tampilkan fakta, aturan & aksi"]
  end
  s --> a
  a --> b
  b --> c
  c --> d
  d --> m
  m --> r
  r --> g
  g -->|Ya / faktaBaru == true| t
  t --> m
  g -->|Tidak / default| u
  u --> v
  v --> w
  w --> e
```

> Kondisi gateway ditulis sebagai ekspresi deskriptif; eksekusi sebenarnya ada di mesin aturan/aplikasi.


# 4-detail-kelola-stok — Detail - Kelola Stok (To-Be)

- File BPMN: `4-detail-kelola-stok.bpmn`
- Process ID: `Process_KelolaStok`
- Pool: Detail - Kelola Stok (To-Be)
- Konversi Markdown: 2026-12-28

## Lane & Node

| Lane | ID | Tipe | Nama |
|---|---|---|---|
| Pemilik UMKM | `s` | Start Event | Mulai |
| Pemilik UMKM | `a` | User Task | Buka menu Stok |
| Sistem KASANA | `b` | Service Task | Tampilkan daftar, nilai stok & pencarian |
| Pemilik UMKM | `c` | User Task | Pilih aksi stok |
| Pemilik UMKM | `k` | Exclusive Gateway | Aksi? |
| Pemilik UMKM | `d` | User Task | Isi data barang |
| Pemilik UMKM | `m` | User Task | Sesuaikan qty +/- |
| Pemilik UMKM | `r` | User Task | Hapus item |
| Pemilik UMKM | `l` | User Task | Cari barang |
| Sistem KASANA | `v` | Service Task | Validasi input stok |
| Sistem KASANA | `g` | Exclusive Gateway | Valid? |
| Sistem KASANA | `x` | Service Task | Tampilkan pesan error |
| Sistem KASANA | `h` | Service Task | Simpan perubahan stok (localStorage) |
| Sistem KASANA | `i` | Service Task | Hitung ulang nilai stok & notifikasi |
| Sistem KASANA | `j` | Service Task | Tampilkan pesan sukses |
| Pemilik UMKM | `e` | End Event | Selesai |

## Gateway

| Gateway | Nama | Default | Flow Keluar |
|---|---|---|---|
| `k` | Aksi? | `f4` | `f4`, `f5`, `f6`, `f17`, `f18` |
| `g` | Valid? | `f9` | `f9`, `f10` |

## Alur

| ID | Dari | Ke | Nama | Kondisi / Default |
|---|---|---|---|---|
| `f0` | `s` | `a` |  | — |
| `f1` | `a` | `b` |  | — |
| `f2` | `b` | `c` |  | — |
| `f3` | `c` | `k` |  | — |
| `f4` | `k` | `d` | Tambah | default |
| `f5` | `k` | `m` | Sesuaikan | aksi == 'sesuaikan' |
| `f6` | `k` | `r` | Hapus | aksi == 'hapus' |
| `f7` | `d` | `v` |  | — |
| `f8` | `v` | `g` |  | — |
| `f9` | `g` | `x` | Tidak | default |
| `f10` | `g` | `h` | Ya | valid == true |
| `f11` | `x` | `c` |  | — |
| `f12` | `m` | `h` |  | — |
| `f13` | `r` | `h` |  | — |
| `f14` | `h` | `i` |  | — |
| `f15` | `i` | `j` |  | — |
| `f16` | `j` | `e` |  | — |
| `f17` | `k` | `e` | Batal | aksi == 'batal' |
| `f18` | `k` | `l` | Cari | aksi == 'cari' |
| `f19` | `l` | `b` |  | — |

## Diagram Mermaid

```mermaid
flowchart LR
  subgraph L1["Pemilik UMKM"]
    s["Start Event: Mulai"]
    a["User Task: Buka menu Stok"]
    c["User Task: Pilih aksi stok"]
    k["Exclusive Gateway: Aksi?"]
    d["User Task: Isi data barang"]
    m["User Task: Sesuaikan qty +/-"]
    r["User Task: Hapus item"]
    l["User Task: Cari barang"]
    e["End Event: Selesai"]
  end
  subgraph L2["Sistem KASANA"]
    b["Service Task: Tampilkan daftar, nilai stok & pencarian"]
    v["Service Task: Validasi input stok"]
    g["Exclusive Gateway: Valid?"]
    x["Service Task: Tampilkan pesan error"]
    h["Service Task: Simpan perubahan stok (localStorage)"]
    i["Service Task: Hitung ulang nilai stok & notifikasi"]
    j["Service Task: Tampilkan pesan sukses"]
  end
  s --> a
  a --> b
  b --> c
  c --> k
  k -->|Tambah / default| d
  k -->|Sesuaikan / aksi == 'sesuaikan'| m
  k -->|Hapus / aksi == 'hapus'| r
  k -->|Batal / aksi == 'batal'| e
  k -->|Cari / aksi == 'cari'| l
  l --> b
  d --> v
  v --> g
  g -->|Tidak / default| x
  g -->|Ya / valid == true| h
  x --> c
  m --> h
  r --> h
  h --> i
  i --> j
  j --> e
```

> Kondisi gateway ditulis sebagai ekspresi deskriptif; eksekusi sebenarnya ada di mesin aturan/aplikasi.


# 5-detail-laporan-ekspor — Detail - Laporan & Ekspor (To-Be)

- File BPMN: `5-detail-laporan-ekspor.bpmn`
- Process ID: `Process_LaporanEkspor`
- Pool: Detail - Laporan & Ekspor (To-Be)
- Konversi Markdown: 2026-12-28

## Lane & Node

| Lane | ID | Tipe | Nama |
|---|---|---|---|
| Pemilik UMKM | `s` | Start Event | Mulai |
| Pemilik UMKM | `a` | User Task | Buka menu Laporan |
| Pemilik UMKM | `b` | User Task | Pilih rentang tanggal |
| Sistem KASANA | `c` | Service Task | Hitung metrik periode |
| Sistem KASANA | `d` | Service Task | Tampilkan laba rugi, arus kas, BEP & skor |
| Sistem KASANA | `g` | Exclusive Gateway | Ekspor? |
| Pemilik UMKM | `x` | User Task | Pilih CSV / cetak PDF |
| Sistem KASANA | `y` | Service Task | Unduh CSV / buka dialog cetak |
| Pemilik UMKM | `e` | End Event | Selesai |

## Gateway

| Gateway | Nama | Default | Flow Keluar |
|---|---|---|---|
| `g` | Ekspor? | `f5` | `f5`, `f6` |

## Alur

| ID | Dari | Ke | Nama | Kondisi / Default |
|---|---|---|---|---|
| `f0` | `s` | `a` |  | — |
| `f1` | `a` | `b` |  | — |
| `f2` | `b` | `c` |  | — |
| `f3` | `c` | `d` |  | — |
| `f4` | `d` | `g` |  | — |
| `f5` | `g` | `e` | Tidak | default |
| `f6` | `g` | `x` | Ya | ekspor == true |
| `f7` | `x` | `y` |  | — |
| `f8` | `y` | `e` |  | — |

## Diagram Mermaid

```mermaid
flowchart LR
  subgraph L1["Pemilik UMKM"]
    s["Start Event: Mulai"]
    a["User Task: Buka menu Laporan"]
    b["User Task: Pilih rentang tanggal"]
    x["User Task: Pilih CSV / cetak PDF"]
    e["End Event: Selesai"]
  end
  subgraph L2["Sistem KASANA"]
    c["Service Task: Hitung metrik periode"]
    d["Service Task: Tampilkan laba rugi, arus kas, BEP & skor"]
    g["Exclusive Gateway: Ekspor?"]
    y["Service Task: Unduh CSV / buka dialog cetak"]
  end
  s --> a
  a --> b
  b --> c
  c --> d
  d --> g
  g -->|Tidak / default| e
  g -->|Ya / ekspor == true| x
  x --> y
  y --> e
```

> Kondisi gateway ditulis sebagai ekspresi deskriptif; eksekusi sebenarnya ada di mesin aturan/aplikasi.


# 6-detail-simulator — Detail - Simulator (To-Be)

- File BPMN: `6-detail-simulator.bpmn`
- Process ID: `Process_Simulator`
- Pool: Detail - Simulator (To-Be)
- Konversi Markdown: 2026-12-28

## Lane & Node

| Lane | ID | Tipe | Nama |
|---|---|---|---|
| Pemilik UMKM | `s` | Start Event | Mulai |
| Pemilik UMKM | `a` | User Task | Buka menu Simulator |
| Sistem KASANA | `b` | Service Task | Ambil metrik bulan aktif |
| Pemilik UMKM | `c` | User Task | Ubah harga, volume, biaya & pengeluaran ekstra |
| Sistem KASANA | `d` | Service Task | Hitung metrik simulasi |
| Sistem KASANA | `r` | Service Task | Jalankan aturan forward chaining |
| Sistem KASANA | `f` | Service Task | Tampilkan skor, laba, BEP & rekomendasi |
| Sistem KASANA | `g` | Exclusive Gateway | Ubah asumsi lagi? |
| Pemilik UMKM | `e` | End Event | Selesai |

## Gateway

| Gateway | Nama | Default | Flow Keluar |
|---|---|---|---|
| `g` | Ubah asumsi lagi? | `f8` | `f7`, `f8` |

## Alur

| ID | Dari | Ke | Nama | Kondisi / Default |
|---|---|---|---|---|
| `f0` | `s` | `a` |  | — |
| `f1` | `a` | `b` |  | — |
| `f2` | `b` | `c` |  | — |
| `f3` | `c` | `d` |  | — |
| `f4` | `d` | `r` |  | — |
| `f5` | `r` | `f` |  | — |
| `f6` | `f` | `g` |  | — |
| `f7` | `g` | `c` | Ya | ubahAsumsi == true |
| `f8` | `g` | `e` | Tidak | default |

## Diagram Mermaid

```mermaid
flowchart LR
  subgraph L1["Pemilik UMKM"]
    s["Start Event: Mulai"]
    a["User Task: Buka menu Simulator"]
    c["User Task: Ubah harga, volume, biaya & pengeluaran ekstra"]
    e["End Event: Selesai"]
  end
  subgraph L2["Sistem KASANA"]
    b["Service Task: Ambil metrik bulan aktif"]
    d["Service Task: Hitung metrik simulasi"]
    r["Service Task: Jalankan aturan forward chaining"]
    f["Service Task: Tampilkan skor, laba, BEP & rekomendasi"]
    g["Exclusive Gateway: Ubah asumsi lagi?"]
  end
  s --> a
  a --> b
  b --> c
  c --> d
  d --> r
  r --> f
  f --> g
  g -->|Ya / ubahAsumsi == true| c
  g -->|Tidak / default| e
```

> Kondisi gateway ditulis sebagai ekspresi deskriptif; eksekusi sebenarnya ada di mesin aturan/aplikasi.


# 7-detail-pengaturan — Detail - Pengaturan (To-Be)

- File BPMN: `7-detail-pengaturan.bpmn`
- Process ID: `Process_Pengaturan`
- Pool: Detail - Pengaturan (To-Be)
- Konversi Markdown: 2026-12-29

## Lane & Node

| Lane | ID | Tipe | Nama |
|---|---|---|---|
| Pemilik UMKM | `s` | Start Event | Mulai |
| Pemilik UMKM | `a` | User Task | Buka menu Pengaturan |
| Sistem KASANA | `b` | Service Task | Tampilkan profil usaha, tema & data |
| Pemilik UMKM | `m` | Exclusive Gateway | Pilih aksi pengaturan? |
| Pemilik UMKM | `c` | User Task | Ubah profil usaha |
| Sistem KASANA | `d` | Service Task | Validasi input profil |
| Sistem KASANA | `g` | Exclusive Gateway | Valid? |
| Sistem KASANA | `x` | Service Task | Tampilkan pesan error |
| Sistem KASANA | `h` | Service Task | Simpan profil usaha (localStorage) |
| Sistem KASANA | `i` | Service Task | Hitung ulang ringkasan & tampilkan pesan sukses |
| Pemilik UMKM | `t` | User Task | Pilih tema |
| Sistem KASANA | `ti` | Service Task | Terapkan & simpan tema (localStorage) |
| Pemilik UMKM | `j` | User Task | Pilih aksi data: ekspor / reset / data contoh / keluar |
| Pemilik UMKM | `kd` | Exclusive Gateway | Aksi data? |
| Sistem KASANA | `k1` | Service Task | Ekspor semua transaksi (CSV) |
| Sistem KASANA | `k2` | Service Task | Reset semua data akun (konfirmasi) |
| Sistem KASANA | `k3` | Service Task | Muat data contoh (konfirmasi) |
| Pemilik UMKM | `k4` | User Task | Keluar akun |
| Pemilik UMKM | `xb` | Exclusive Gateway | Ulangi? |
| Pemilik UMKM | `e` | End Event | Selesai |

## Gateway

| Gateway | Nama | Default | Flow Keluar |
|---|---|---|---|
| `m` | Pilih aksi pengaturan? | `f23` | `f20`, `f21`, `f22`, `f23` |
| `g` | Valid? | `f5` | `f5`, `f6` |
| `xb` | Ulangi? | `f13` | `f12`, `f13` |
| `kd` | Aksi data? | `f16` | `f14`, `f15`, `f16`, `f18`, `f26` |

## Alur

| ID | Dari | Ke | Nama | Kondisi / Default |
|---|---|---|---|---|
| `f0` | `s` | `a` |  | — |
| `f1` | `a` | `b` |  | — |
| `f2` | `b` | `m` |  | — |
| `f3` | `c` | `d` |  | — |
| `f4` | `d` | `g` |  | — |
| `f5` | `g` | `x` | Tidak | default |
| `f6` | `g` | `h` | Ya | valid == true |
| `f7` | `x` | `xb` |  | — |
| `f8` | `h` | `i` |  | — |
| `f9` | `i` | `m` |  | — |
| `f10` | `j` | `kd` |  | — |
| `f11` | `k1` | `e` |  | — |
| `f12` | `xb` | `c` | Ulangi | ulangi == true |
| `f13` | `xb` | `e` | Batal | default |
| `f14` | `kd` | `k1` | Ekspor | aksiData == 'ekspor' |
| `f15` | `kd` | `k2` | Reset | aksiData == 'reset' |
| `f16` | `kd` | `e` | Tidak ada aksi | default |
| `f17` | `k2` | `e` |  | — |
| `f18` | `kd` | `k3` | Data contoh | aksiData == 'demo' |
| `f19` | `k3` | `e` |  | — |
| `f20` | `m` | `c` | Ubah profil | aksi == 'profil' |
| `f21` | `m` | `t` | Pilih tema | aksi == 'tema' |
| `f22` | `m` | `j` | Aksi data | aksi == 'data' |
| `f23` | `m` | `e` | Selesai | default |
| `f24` | `t` | `ti` |  | — |
| `f25` | `ti` | `m` |  | — |
| `f26` | `kd` | `k4` | Keluar | aksiData == 'keluar' |
| `f27` | `k4` | `e` |  | — |

## Diagram Mermaid

```mermaid
flowchart LR
  subgraph L1["Pemilik UMKM"]
    s["Start Event: Mulai"]
    a["User Task: Buka menu Pengaturan"]
    m["Exclusive Gateway: Pilih aksi pengaturan?"]
    c["User Task: Ubah profil usaha"]
    t["User Task: Pilih tema"]
    j["User Task: Pilih aksi data: ekspor / reset / data contoh / keluar"]
    kd["Exclusive Gateway: Aksi data?"]
    k4["User Task: Keluar akun"]
    xb["Exclusive Gateway: Ulangi?"]
    e["End Event: Selesai"]
  end
  subgraph L2["Sistem KASANA"]
    b["Service Task: Tampilkan profil usaha, tema & data"]
    d["Service Task: Validasi input profil"]
    g["Exclusive Gateway: Valid?"]
    x["Service Task: Tampilkan pesan error"]
    h["Service Task: Simpan profil usaha (localStorage)"]
    i["Service Task: Hitung ulang ringkasan & tampilkan pesan sukses"]
    ti["Service Task: Terapkan & simpan tema (localStorage)"]
    k1["Service Task: Ekspor semua transaksi (CSV)"]
    k2["Service Task: Reset semua data akun (konfirmasi)"]
    k3["Service Task: Muat data contoh (konfirmasi)"]
  end
  s --> a
  a --> b
  b --> m
  m -->|Ubah profil / aksi == 'profil'| c
  m -->|Pilih tema / aksi == 'tema'| t
  m -->|Aksi data / aksi == 'data'| j
  m -->|Selesai / default| e
  c --> d
  d --> g
  g -->|Tidak / default| x
  g -->|Ya / valid == true| h
  x --> xb
  xb -->|Ulangi / ulangi == true| c
  xb -->|Batal / default| e
  h --> i
  i --> m
  t --> ti
  ti --> m
  j --> kd
  kd -->|Ekspor / aksiData == 'ekspor'| k1
  kd -->|Reset / aksiData == 'reset'| k2
  kd -->|Data contoh / aksiData == 'demo'| k3
  kd -->|Keluar / aksiData == 'keluar'| k4
  kd -->|Tidak ada aksi / default| e
  k1 --> e
  k2 --> e
  k3 --> e
  k4 --> e
```

> Kondisi gateway ditulis sebagai ekspresi deskriptif; eksekusi sebenarnya ada di mesin aturan/aplikasi.

> Reset (`k2`) mengosongkan seluruh state akun (profil, transaksi, stok, tema `light`) dan membuat proses utama mengarah kembali ke onboarding (`g5` → `g1` → `g3` → `wiz`). "Muat data contoh" (`k3`) mengganti state dengan data demo lalu memuat ulang halaman. Keduanya meminta konfirmasi pengguna.


# 8-detail-bantuan — Detail - Pusat Bantuan (To-Be)

- File BPMN: `8-detail-bantuan.bpmn`
- Process ID: `Process_Bantuan`
- Pool: Detail - Pusat Bantuan (To-Be)
- Konversi Markdown: 2026-12-28

## Lane & Node

| Lane | ID | Tipe | Nama |
|---|---|---|---|
| Pemilik UMKM | `s` | Start Event | Mulai |
| Pemilik UMKM | `a` | User Task | Buka Pusat bantuan |
| Sistem KASANA | `b` | Service Task | Tampilkan panduan, pintasan & FAQ |
| Pemilik UMKM | `c` | User Task | Pilih topik / fitur |
| Sistem KASANA | `g` | Exclusive Gateway | Ada tautan fitur? |
| Pemilik UMKM | `d` | User Task | Buka fitur terkait |
| Pemilik UMKM | `e` | End Event | Selesai |

## Gateway

| Gateway | Nama | Default | Flow Keluar |
|---|---|---|---|
| `g` | Ada tautan fitur? | `f6` | `f5`, `f6` |

## Alur

| ID | Dari | Ke | Nama | Kondisi / Default |
|---|---|---|---|---|
| `f0` | `s` | `a` |  | — |
| `f1` | `a` | `b` |  | — |
| `f2` | `b` | `c` |  | — |
| `f4` | `c` | `g` |  | — |
| `f5` | `g` | `d` | Ya | adaTautan == true |
| `f6` | `g` | `e` | Tidak | default |
| `f7` | `d` | `e` |  | — |

## Diagram Mermaid

```mermaid
flowchart LR
  subgraph L1["Pemilik UMKM"]
    s["Start Event: Mulai"]
    a["User Task: Buka Pusat bantuan"]
    c["User Task: Pilih topik / fitur"]
    d["User Task: Buka fitur terkait"]
    e["End Event: Selesai"]
  end
  subgraph L2["Sistem KASANA"]
    b["Service Task: Tampilkan panduan, pintasan & FAQ"]
    g["Exclusive Gateway: Ada tautan fitur?"]
  end
  s --> a
  a --> b
  b --> c
  c --> g
  g -->|Ya / adaTautan == true| d
  g -->|Tidak / default| e
  d --> e
```

> Kondisi gateway ditulis sebagai ekspresi deskriptif; eksekusi sebenarnya ada di mesin aturan/aplikasi.


# 9-detail-asisten — Detail - Asisten KASANA (To-Be)

- File BPMN: `9-detail-asisten.bpmn`
- Process ID: `Process_Asisten`
- Pool: Detail - Asisten KASANA (To-Be)
- Konversi Markdown: 2026-12-28

## Lane & Node

| Lane | ID | Tipe | Nama |
|---|---|---|---|
| Pemilik UMKM | `s` | Start Event | Mulai |
| Pemilik UMKM | `a` | User Task | Buka Asisten KASANA |
| Sistem KASANA | `b` | Service Task | Ambil konteks halaman & metrik |
| Sistem KASANA | `c` | Service Task | Susun briefing & insight |
| Pemilik UMKM | `d` | User Task | Baca insight & tautan aksi |
| Pemilik UMKM | `e` | End Event | Selesai |

## Gateway

| Gateway | Nama | Default | Flow Keluar |
|---|---|---|---|
| — | — | — | — |

## Alur

| ID | Dari | Ke | Nama | Kondisi / Default |
|---|---|---|---|---|
| `f0` | `s` | `a` |  | — |
| `f1` | `a` | `b` |  | — |
| `f2` | `b` | `c` |  | — |
| `f3` | `c` | `d` |  | — |
| `f4` | `d` | `e` |  | — |

## Diagram Mermaid

```mermaid
flowchart LR
  subgraph L1["Pemilik UMKM"]
    s["Start Event: Mulai"]
    a["User Task: Buka Asisten KASANA"]
    d["User Task: Baca insight & tautan aksi"]
    e["End Event: Selesai"]
  end
  subgraph L2["Sistem KASANA"]
    b["Service Task: Ambil konteks halaman & metrik"]
    c["Service Task: Susun briefing & insight"]
  end
  s --> a
  a --> b
  b --> c
  c --> d
  d --> e
```

> Kondisi gateway ditulis sebagai ekspresi deskriptif; eksekusi sebenarnya ada di mesin aturan/aplikasi.
