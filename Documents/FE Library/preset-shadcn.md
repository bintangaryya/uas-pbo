# preset-shadcn — Preset & Template shadcn/ui

- Status: Draft v1 — 2026-12-30
- CLI acuan: `shadcn@latest` (`npx shadcn@latest`)
- Skill terpasang: `.agents/skills/shadcn/SKILL.md` (via `npx skills add shadcn/ui`)
- Situs: <https://ui.shadcn.com> · <https://ui.shadcn.com/create>

## Ringkasan

shadcn/ui menyalin kode sumber komponen (bukan dependency package) ke proyek berdasarkan
konfigurasi `components.json`. Preset menentukan style, base color, theme, chart color,
icon library, font, dan radius. Proyek dibuat dari template Next.js dengan preset code.

## Skill shadcn/ui

Pastikan skill terpasang:

```bash
npx skills add shadcn/ui
```

Hasil di proyek ini:

- `.agents/skills/shadcn/` (juga tersalin ke `.claude/skills/shadcn/`)
- `skills-lock.json` mencatat sumber `shadcn-ui/ui`
- Skill berisi aturan wajib (styling, forms, composition, icons) dan rujukan CLI.

## Membuat Proyek Baru

Perintah yang dipakai:

```bash
npx shadcn@latest init --preset b5auLfQ8hP --template next -n kasana
```

- `--preset b5auLfQ8hP`: preset code.
- `--template next`: scaffold proyek Next.js baru (create-next-app) + konfigurasi shadcn.
- `-n kasana`: nama folder proyek.

## Preset `b5auLfQ8hP`

Hasil `npx shadcn@latest preset decode b5auLfQ8hP`:

| Field | Nilai |
|---|---|
| `version` | `b` |
| `style` | `rhea` |
| `baseColor` | `mist` |
| `theme` | `emerald` |
| `chartColor` | `mist` |
| `iconLibrary` | `remixicon` |
| `font` | `geist-mono` |
| `fontHeading` | `roboto-slab` |
| `radius` | `medium` |
| `menuAccent` | `subtle` |
| `menuColor` | `inverted-translucent` |

URL preset: <https://ui.shadcn.com/create?preset=b5auLfQ8hP>

## Perintah CLI Penting

```bash
# decode preset / URL preset
npx shadcn@latest preset decode b5auLfQ8hP
npx shadcn@latest preset url b5auLfQ8hP
npx shadcn@latest preset resolve

# terapkan preset ke proyek yang sudah ada
npx shadcn@latest apply b5auLfQ8hP

# tambah komponen
npx shadcn@latest add button card input field select dialog table badge alert empty skeleton

# cari komponen di registry & lihat dokumentasi
npx shadcn@latest search
npx shadcn@latest docs button

# info konfigurasi proyek + komponen terpasang (JSON)
npx shadcn@latest info --json
```

## Struktur `components.json`

Contoh aktual hasil scaffold `kasana/components.json`:

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "base-rhea",
  "rsc": true,
  "tsx": true,
  "tailwind": {
    "config": "",
    "css": "app/globals.css",
    "baseColor": "mist",
    "cssVariables": true,
    "prefix": ""
  },
  "iconLibrary": "remixicon",
  "rtl": false,
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  },
  "menuColor": "inverted-translucent",
  "menuAccent": "subtle",
  "registries": {}
}
```

Catatan proyek `kasana/` hasil preset `b5auLfQ8hP`:

- `style: "base-rhea"` → komponen dibangun di atas **Base UI** (`@base-ui/react`), bukan Radix.
- `iconLibrary: "remixicon"` → ikon default memakai `@remixicon/react`; pasang
  `@tabler/icons-react` terpisah bila ingin ikon Tabler.
- Dependency awal: `next@16.5.3`, `react@19.3.1`, `tailwindcss@4`, `shadcn@4.24.1`,
  `class-variance-authority`, `tw-animate-css`, `next-themes`.

## Aturan Wajib dari Skill

- **Styling**: `className` untuk layout, bukan menimpa warna/typografi komponen. Pakai
  token semantik (`bg-background`, `text-muted-foreground`); jangan `dark:` manual.
  Gunakan `gap-*` (bukan `space-y-*`), `size-*` untuk lebar=tinggi, `truncate`, `cn()`.
- **Form**: `FieldGroup` + `Field`; `InputGroup` + `InputGroupInput`; validasi dengan
  `data-invalid` + `aria-invalid`; jangan `div` dengan layout form manual.
- **Komposisi**: `SelectItem` di dalam `SelectGroup`; `Dialog`/`Sheet`/`Drawer` wajib
  punya Title; `Card` pakai komposisi lengkap; `Alert` untuk callout; `Empty` untuk empty
  state; `Skeleton` untuk loading; `Badge` untuk label.
- **Ikon**: di dalam `Button` gunakan `data-icon="inline-start"`/`inline-end` tanpa class
  ukuran; kirim ikon sebagai komponen (`icon={CheckIcon}`), bukan string.
- **CLI**: jangan decode/build URL preset secara manual; pakai subperintah `preset`.

## Referensi

- Dokumentasi shadcn: <https://ui.shadcn.com/docs>
- CLI: <https://ui.shadcn.com/docs/cli>
- Skill: `.agents/skills/shadcn/SKILL.md` dan `.agents/skills/shadcn/rules/`
