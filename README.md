# Portfolio v2

> 🚧 **Status: Sedang dalam proses pengembangan (Work in Progress)**

Repositori ini berisi source code untuk website portfolio versi kedua yang sedang dalam tahap pembuatan.

## Tech Stack

- **Framework:** [Astro](https://astro.build/) & [React](https://react.dev/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/) & [shadcn/ui](https://ui.shadcn.com/)
- **Deployment:** [Cloudflare](https://www.cloudflare.com/) (via `@astrojs/cloudflare` & Wrangler)

## Perintah Pengembangan

Jalankan perintah berikut dari root direktori proyek:

| Perintah | Deskripsi |
| :--- | :--- |
| `npm install` | Menginstal seluruh dependensi |
| `npm run dev` | Menjalankan server lokal di `localhost:4321` |
| `npm run build` | Mem-build proyek untuk produksi ke `./dist/` |
| `npm run preview` | Pratinjau hasil build secara lokal |
| `npm run deploy` | Build dan deploy ke Cloudflare menggunakan Wrangler |
