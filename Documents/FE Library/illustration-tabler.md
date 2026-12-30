# illustration-tabler — Ilustrasi Tabler

- Status: Draft v1 — 2026-12-30
- Sumber: <https://tabler.io/illustrations>
- Dokumentasi: <https://docs.tabler.io/illustrations>
- Lisensi/akses: premium (pembelian sekali bayar); tersedia set PNG gratis — lihat halaman
  resmi untuk ketentuan terkini
- Paket npm: tidak ada; aset berupa file SVG/PNG/EPS/PDF/Figma hasil unduhan

## Ringkasan

Tabler Illustrations adalah paket **154 ilustrasi SVG** yang selaras dengan sistem desain
Tabler. Setiap ilustrasi tersedia dalam beberapa format dan varian tema:

- `svg/light/` dan `svg/dark/` — varian tema terpisah,
- `svg-css-autodark/` — otomatis gelap mengikuti preferensi sistem (inline SVG), juga
  merespons `data-bs-theme="dark"`/class `theme-dark`,
- `svg-css-variables/` — warna dapat diatur lewat CSS variable,
- `png/`, `png-background/`, `eps/`, `pdf/`, `figma/` — format lain.

Beberapa ilustrasi cocok untuk empty state, error (403/500), maintenance, onboarding, dan
dokumentasi fitur.

## Struktur Folder Unduhan

```text
tabler-illustrations/
├── eps/
│   ├── dark/
│   └── light/
├── figma/
├── pdf/
│   ├── dark/
│   └── light/
├── png/
│   ├── dark/
│   └── light/
├── png-background/
│   ├── dark/
│   └── light/
├── svg/
│   ├── dark/
│   └── light/
├── svg-css-autodark/
└── svg-css-variables/
    ├── dark/
    └── light/
```

## Menempatkan di Proyek Next.js

Salin aset yang dipakai ke `public/illustrations/`:

```text
public/
└── illustrations/
    ├── light/empty-state.svg
    └── dark/empty-state.svg
```

Tampilkan dengan `next/image` atau `<img>`:

```tsx
import Image from "next/image";

export function IlustrasiKosong() {
  return (
    <Image
      src="/illustrations/light/empty-state.svg"
      alt=""
      width={320}
      height={240}
      className="w-full max-w-xs"
    />
  );
}
```

`alt=""` bila ilustrasi hanya dekoratif; isi `alt` deskriptif bila menyampaikan makna.

## Varian Tema & Warna

- Ganti path `light/` ↔ `dark/` mengikuti tema, atau pakai `svg-css-autodark/` (inline)
  agar berganti otomatis.
- Untuk `svg-css-variables/`, warna utama diatur lewat CSS variable
  `--tblr-illustrations-primary` (fallback `--tblr-primary`):

```css
:root {
  --tblr-illustrations-primary: var(--primary);
}
```

- Untuk inline SVG, pastikan file diimpor sebagai komponen/string agar class CSS di dalam
  SVG tidak hilang.

## Pemakaian untuk Empty State (shadcn/ui)

Komponen `Empty` cocok sebagai wadah:

```tsx
import { Empty, EmptyContent, EmptyDescription, EmptyHeader, EmptyMedia, EmptyTitle } from "@/components/ui/empty";
import Image from "next/image";

<Empty>
  <EmptyMedia>
    <Image src="/illustrations/light/empty-state.svg" alt="" width={160} height={120} />
  </EmptyMedia>
  <EmptyHeader>
    <EmptyTitle>Belum ada transaksi</EmptyTitle>
    <EmptyDescription>Catat transaksi pertama untuk mulai melihat ringkasan.</EmptyDescription>
  </EmptyHeader>
</Empty>
```

## Referensi

- Galeri: <https://tabler.io/illustrations>
- Struktur & format: <https://docs.tabler.io/illustrations/introduction/contents>
- Preview & pemakaian: <https://docs.tabler.io/illustrations/introduction/preview>
- Kustomisasi warna: <https://docs.tabler.io/illustrations/customization>
- Changelog: <https://tabler.io/changelog/illustrations>
