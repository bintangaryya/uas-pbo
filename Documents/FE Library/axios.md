# axios — HTTP Client

- Status: Draft v1 — 2026-12-30
- Paket acuan: `axios@1.23.0`
- Lisensi: MIT
- Dokumentasi resmi: <https://axios-http.com>

## Ringkasan

`axios` adalah HTTP client berbasis Promise untuk browser dan Node.js. Di proyek Next.js,
axios cocok untuk panggilan API dari Client Component (mutasi form, aksi pengguna) dan
integrasi dengan backend eksternal. Untuk fetch data di Server Component, prefer
`fetch` bawaan Next.js agar caching/revalidasi ikut bekerja; gunakan axios bila butuh
instance, interceptor, atau API yang sudah berbentuk axios.

## Instalasi

```bash
npm install axios
```

## Instance Tunggal

Buat satu instance di `lib/api.ts` agar `baseURL`, timeout, header, dan token konsisten:

```ts
import axios from "axios";

export const api = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL ?? "/api",
  timeout: 10_000,
  headers: { "Content-Type": "application/json" },
});
```

## Interceptor

```ts
api.interceptors.request.use((config) => {
  const token = localStorage.getItem("token");
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (axios.isAxiosError(error) && error.response?.status === 401) {
      // mis. arahkan ke halaman login / bersihkan sesi
    }
    return Promise.reject(error);
  },
);
```

## Pemakaian

```ts
// GET
const { data } = await api.get<Transaksi[]>("/transaksi", {
  params: { bulan: "2026-12" },
});

// POST
await api.post("/transaksi", { jenis: "masuk", nominal: 50000 });

// DELETE
await api.delete(`/transaksi/${id}`);
```

## Penanganan Error

```ts
import axios from "axios";

try {
  await api.post("/transaksi", payload);
} catch (error) {
  if (axios.isAxiosError(error)) {
    const status = error.response?.status;
    const message =
      (error.response?.data as { message?: string })?.message ??
      error.message;
    console.error(status, message);
  } else {
    console.error("Error tak terduga", error);
  }
}
```

## Pembatalan Request

```ts
const controller = new AbortController();
api.get("/transaksi", { signal: controller.signal });
// batalkan (mis. saat komponen unmount atau input berubah)
controller.abort();
```

## Catatan Next.js

- `NEXT_PUBLIC_API_URL` dibaca di client; variabel tanpa prefiks `NEXT_PUBLIC_` hanya
  tersedia di server.
- Axios di Client Component butuh `"use client"` pada file komponen.
- Response axios sudah di-parse JSON; akses payload lewat `response.data`.
- Hindari memakai axios di Client Component untuk data yang bisa dirender server-side.

## Referensi

- Dokumentasi: <https://axios-http.com/docs/intro>
- API reference: <https://axios-http.com/docs/api_intro>
