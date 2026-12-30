# icon-tabler — Ikon Tabler

- Status: Draft v1 — 2026-12-30
- Paket acuan: `@tabler/icons-react@3.64.0`
- Lisensi: MIT
- Katalog ikon: <https://tabler.io/icons>
- Dokumentasi: <https://docs.tabler.io/icons>

## Ringkasan

`@tabler/icons-react` menyediakan ribuan ikon SVG stroke (gaya outline 24×24, default
`stroke={2}`) sebagai komponen React. Digunakan untuk ikon navigasi, tombol, status, dan
ilustrasi kecil di UI.

## Instalasi

```bash
npm install @tabler/icons-react
```

Catatan: proyek `kasana/` dari preset `b5auLfQ8hP` memakai `iconLibrary: "remixicon"`
(`@remixicon/react`). Pasang `@tabler/icons-react` bila memang ingin memakai set Tabler;
keduanya boleh dipakai bersamaan, tetapi jangan campur dalam satu area UI.

## Pemakaian Dasar

```tsx
import { IconCash, IconShoppingCart, IconPlus } from "@tabler/icons-react";

export function Contoh() {
  return (
    <div className="flex items-center gap-2">
      <IconCash size={20} />
      <IconShoppingCart size={20} stroke={1.5} className="text-muted-foreground" />
      <IconPlus size={16} />
    </div>
  );
}
```

## Props Umum

| Prop | Default | Keterangan |
|---|---|---|
| `size` | `24` | Lebar & tinggi ikon (px) |
| `stroke` | `2` | Ketebalan garis; `1.5` terlihat lebih halus |
| `color` | `currentColor` | Warna; lebih baik atur lewat `className`/token |
| `strokeLinecap` / `strokeLinejoin` | `round` | Bentuk ujung garis |
| `className` | — | Class Tailwind, mis. `text-muted-foreground` |

## Praktik Pakai

- **Import per ikon** (`import { IconHome } from "@tabler/icons-react"`) agar tree-shaking
  bekerja; hindari `import * as TablerIcons`.
- Di Server Component ikon dapat dirender langsung (tidak butuh `"use client"`).
- Pilih warna dengan token semantik (`text-primary`, `text-destructive`), bukan hex.
- Untuk ikon dinamis, simpan komponen di map objek:

```tsx
import { IconHome, IconWallet, IconPackage, type Icon } from "@tabler/icons-react";

const iconMap: Record<string, Icon> = {
  home: IconHome,
  wallet: IconWallet,
  package: IconPackage,
};

const IconComp = iconMap[name] ?? IconHome;
<IconComp size={18} />;
```

## Integrasi shadcn/ui

Aturan skill `shadcn` untuk ikon:

- Ikon di dalam `Button`/`DropdownMenuItem` memakai `data-icon="inline-start"` atau
  `data-icon="inline-end"`; komponen mengatur ukuran otomatis, jadi **jangan** tambahkan
  `size-4`/`w-4 h-4`.
- Props `icon` menerima komponen, bukan string key.

```tsx
import { Button } from "@/components/ui/button";
import { IconPlus } from "@tabler/icons-react";

<Button>
  <IconPlus data-icon="inline-start" />
  Tambah transaksi
</Button>
```

## Mencari Nama Ikon

- Cari di <https://tabler.io/icons>; nama komponen PascalCase dengan prefiks `Icon`,
  mis. ikon `cash` → `IconCash`, `shopping-cart` → `IconShoppingCart`.
- Beberapa ikon memiliki varian `-Filled` (mis. `IconHeartFilled`).

## Referensi

- Katalog: <https://tabler.io/icons>
- Paket npm: <https://www.npmjs.com/package/@tabler/icons-react>
- Dokumentasi: <https://docs.tabler.io/icons>
