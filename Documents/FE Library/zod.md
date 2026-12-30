# zod — Validasi Skema & Inferensi Tipe

- Status: Draft v1 — 2026-12-30
- Paket acuan: `zod@4.6.7`
- Lisensi: MIT
- Dokumentasi resmi: <https://zod.dev>

## Ringkasan

`zod` adalah library validasi skema TypeScript-first. Satu skema dipakai untuk:

- memvalidasi data runtime (input form, body API, data CSV/kirim dari luar),
- menghasilkan tipe TypeScript lewat `z.infer<typeof schema>` (single source of truth),
- menjadi resolver `react-hook-form` lewat `@hookform/resolvers/zod`.

## Instalasi

```bash
npm install zod
```

## Contoh Skema

Contoh domain KASANA (transaksi):

```ts
import { z } from "zod";

export const kategoriMasuk = ["penjualan", "jasa", "lain_masuk"] as const;
export const kategoriKeluar = [
  "bahan_baku",
  "kemasan",
  "transport",
  "komisi",
  "promosi",
  "peralatan",
  "gaji",
  "sewa",
  "listrik",
  "lain_keluar",
] as const;

export const transaksiSchema = z
  .object({
    tanggal: z.iso.date(), // format YYYY-MM-DD
    jenis: z.enum(["masuk", "keluar"]),
    kategori: z.string().min(1, "Kategori wajib dipilih"),
    nominal: z.coerce.number().int().positive("Nominal harus > 0"),
    catatan: z
      .string()
      .trim()
      .max(160, "Catatan maksimal 160 karakter")
      .optional()
      .or(z.literal("")),
  })
  .superRefine((val, ctx) => {
    const valid =
      val.jenis === "masuk"
        ? (kategoriMasuk as readonly string[]).includes(val.kategori)
        : (kategoriKeluar as readonly string[]).includes(val.kategori);

    if (!valid) {
      ctx.addIssue({
        code: "custom",
        path: ["kategori"],
        message: "Kategori tidak cocok dengan jenis transaksi",
      });
    }
  });

export type TransaksiInput = z.infer<typeof transaksiSchema>;
```

## Parsing Data

```ts
const result = transaksiSchema.safeParse(rawData);

if (!result.success) {
  // Zod v4: daftar issue (path + message)
  console.log(result.error.issues);
  // atau bentuk pohon yang ramah form
  console.log(z.treeifyError(result.error));
  return;
}

const data = result.data; // sudah bertipe TransaksiInput
```

`parse()` melempar `ZodError`; `safeParse()` mengembalikan `{ success, data }` atau
`{ success: false, error }`. Untuk handler/form, gunakan `safeParse()` agar error tidak
melempar exception.

## Integrasi react-hook-form

```ts
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const schema = z.object({
  email: z.email("Email tidak valid"),
  password: z.string().min(8, "Minimal 8 karakter"),
});

type FormValues = z.infer<typeof schema>;

const form = useForm<FormValues>({
  resolver: zodResolver(schema),
  defaultValues: { email: "", password: "" },
});
```

## Catatan Zod v4

- Format dibawakan oleh namespace `z` bawaan, mis. `z.email()`, `z.iso.date()`,
  `z.url()`; bentuk lama `z.string().email()` sudah deprecated.
- `z.coerce.number()` berguna karena nilai `<input>` berupa string.
- `form` lain yang umum: `z.number()` (jika sumber sudah angka), `z.string().trim()`,
  `z.enum(["a", "b"])`, `z.array(...)`, `z.record(...)`, `z.discriminatedUnion(...)`.
- Tipe hasil inferensi: `z.infer<typeof schema>` (output), `z.input<typeof schema>`
  (input sebelum transformasi/coerce).

## Referensi

- Dokumentasi: <https://zod.dev>
- Error formatting v4: <https://zod.dev/error-formatting>
- Contoh proyek: `Documents/PRD/2-prd-kelola-transaksi.md`, `Documents/DESIGN SYSTEM/1-design-table.md`
