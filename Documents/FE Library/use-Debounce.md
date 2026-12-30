# useDebounce — Hook Debounce

- Status: Draft v1 — 2026-12-30
- Opsi paket: `use-debounce@10.1.3` (MIT) — atau hook custom tanpa dependensi
- Referensi: <https://www.npmjs.com/package/use-debounce>

## Ringkasan

Debounce menunda pemrosesan nilai/fungsi sampai pengguna berhenti berubah-ubah dalam
rentang waktu tertentu. Dipakai untuk input pencarian/filter agar tidak memicu query atau
perhitungan setiap keystroke.

Gunakan hook custom bila hanya butuh satu fungsi kecil; gunakan `use-debounce` bila butuh
`useDebouncedCallback`, `useDebouncedState`, dan `cancel/flush`.

## 1. Hook `useDebounce` untuk Nilai (custom)

```ts
"use client";

import { useEffect, useState } from "react";

export function useDebounce<T>(value: T, delay = 300): T {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debounced;
}
```

Contoh pemakaian (pencarian transaksi):

```tsx
const [query, setQuery] = useState("");
const debouncedQuery = useDebounce(query, 300);

const filtered = useMemo(
  () =>
    transaksi.filter((t) =>
      t.catatan?.toLowerCase().includes(debouncedQuery.trim().toLowerCase()),
    ),
  [transaksi, debouncedQuery],
);
```

## 2. Hook untuk Fungsi (custom)

```ts
"use client";

import { useCallback, useEffect, useRef } from "react";

export function useDebouncedCallback<T extends (...args: never[]) => void>(
  fn: T,
  delay = 300,
) {
  const timer = useRef<ReturnType<typeof setTimeout> | null>(null);
  const fnRef = useRef(fn);

  useEffect(() => {
    fnRef.current = fn;
  }, [fn]);

  useEffect(
    () => () => {
      if (timer.current) clearTimeout(timer.current);
    },
    [],
  );

  return useCallback(
    (...args: Parameters<T>) => {
      if (timer.current) clearTimeout(timer.current);
      timer.current = setTimeout(() => fnRef.current(...args), delay);
    },
    [delay],
  );
}
```

## 3. Alternatif: paket `use-debounce`

```bash
npm install use-debounce
```

```tsx
import { useDebounce, useDebouncedCallback } from "use-debounce";

const [text, setText] = useState("");
const [debouncedText] = useDebounce(text, 300);

const save = useDebouncedCallback((value: string) => {
  void fetch("/api/search?q=" + encodeURIComponent(value));
}, 300);
```

## Catatan

- Delay lazim 300–500 ms; terlalu panjang terasa lag, terlalu pendek memicu request
  berlebih.
- Selalu bersihkan timer (`clearTimeout`) di cleanup effect agar tidak ada state update
  setelah unmount.
- Untuk request ke server, gabungkan debounce dengan `AbortController` agar request lama
  dibatalkan.
- Simpan `fn` di ref bila memakai hook callback, supaya perubahan referensi fungsi tidak
  mereset timer.

## Referensi

- Paket: <https://www.npmjs.com/package/use-debounce>
- Dokumentasi React hooks: <https://react.dev/reference/react/useEffect>
