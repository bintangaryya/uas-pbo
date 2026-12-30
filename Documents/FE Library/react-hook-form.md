# react-hook-form — Manajemen Form

- Status: Draft v1 — 2026-12-30
- Paket acuan: `react-hook-form@7.94.0`, `@hookform/resolvers@7.1.0`
- Lisensi: MIT
- Dokumentasi resmi: <https://react-hook-form.com>

## Ringkasan

`react-hook-form` mengelola state form tanpa re-render berlebihan (uncontrolled input
secara default), dengan validasi yang dapat didelegasikan ke `zod` via resolver.
Digunakan bersama komponen form shadcn/ui.

## Instalasi

```bash
npm install react-hook-form @hookform/resolvers zod
```

## Dasar `useForm` + `zodResolver`

```tsx
"use client";

import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const schema = z.object({
  nama_usaha: z.string().trim().min(2, "Minimal 2 karakter").max(60),
  kas_awal: z.coerce.number().min(0, "Tidak boleh negatif"),
  jenis_usaha: z.enum(["kuliner", "retail", "jasa"]),
});

type FormValues = z.infer<typeof schema>;

export function ProfilForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<FormValues>({
    resolver: zodResolver(schema),
    defaultValues: { nama_usaha: "", kas_awal: 0, jenis_usaha: "kuliner" },
  });

  const onSubmit = async (values: FormValues) => {
    await fetch("/api/profil", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(values),
    });
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("nama_usaha")} />
      {errors.nama_usaha && <p>{errors.nama_usaha.message}</p>}

      <input type="number" {...register("kas_awal")} />
      {errors.kas_awal && <p>{errors.kas_awal.message}</p>}

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Menyimpan…" : "Simpan"}
      </button>
    </form>
  );
}
```

## Komponen Custom: `Controller` / `useController`

Untuk komponen terkontrol yang tidak menerima `ref` (mis. `Select` shadcn/ui), gunakan
`Controller`:

```tsx
import { Controller } from "react-hook-form";

<Controller
  control={control}
  name="jenis_usaha"
  render={({ field }) => (
    <Select value={field.value} onValueChange={field.onChange}>
      <SelectTrigger>
        <SelectValue placeholder="Jenis usaha" />
      </SelectTrigger>
      <SelectContent>
        <SelectItem value="kuliner">Kuliner</SelectItem>
        <SelectItem value="retail">Retail</SelectItem>
      </SelectContent>
    </Select>
  )}
/>
```

## Daftar Dinamis: `useFieldArray`

```tsx
import { useFieldArray } from "react-hook-form";

const { fields, append, remove } = useFieldArray({ control, name: "barang" });
```

## Nilai Awal & Reset

```ts
useForm<FormValues>({ resolver: zodResolver(schema), defaultValues });
// isi ulang form saat data async datang:
useEffect(() => {
  if (data) reset(data);
}, [data, reset]);
```

## Integrasi shadcn/ui

Pasang komponen form yang dibutuhkan:

```bash
npx shadcn@latest add field input button label select
```

Aturan komponen form shadcn (dari skill `shadcn`):

- Layout memakai `FieldGroup` + `Field`, bukan `div` dengan `space-y-*`.
- Validasi memakai `data-invalid` pada `Field` dan `aria-invalid` pada kontrol.
- Deskripsi/error memakai `FieldDescription`; tidak memakai styling warna manual.
- Tombol submit: `Button` + teks/ikon `Spinner`, bukan prop `isLoading`.

Contoh dengan `Field`:

```tsx
<FieldGroup>
  <Field data-invalid={!!errors.nama_usaha}>
    <FieldLabel htmlFor="nama_usaha">Nama usaha</FieldLabel>
    <Input id="nama_usaha" aria-invalid={!!errors.nama_usaha} {...register("nama_usaha")} />
    {errors.nama_usaha && <FieldDescription>{errors.nama_usaha.message}</FieldDescription>}
  </Field>
</FieldGroup>
```

## Referensi

- Dokumentasi: <https://react-hook-form.com/docs/useform>
- Resolver Zod: <https://github.com/react-hook-form/resolvers>
- Skill shadcn: `.agents/skills/shadcn/rules/forms.md`
