# Next.js Starter Template

Starter pack Next.js modern dengan TypeScript dan Tailwind CSS, siap digunakan untuk membangun aplikasi web.

## Tech Stack

- **[Next.js 16](https://nextjs.org/)** — React framework dengan App Router
- **[React 19](https://react.dev/)** — UI library
- **[TypeScript 5](https://www.typescriptlang.org/)** — Type safety
- **[Tailwind CSS 4](https://tailwindcss.com/)** — Utility-first CSS framework
- **[ESLint 9](https://eslint.org/)** — Linting

## Struktur Folder

```
src/
└── app/
    ├── favicon.ico
    ├── globals.css
    ├── layout.tsx
    └── page.tsx
```

## Memulai

Clone repository:

```bash
git clone https://github.com/mahesgya/nextjs-template.git
cd nextjs-template
```

Install dependencies:

```bash
npm install
```

Jalankan development server:

```bash
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000) di browser.

## Scripts

| Command | Deskripsi |
|---------|-----------|
| `npm run dev` | Jalankan development server |
| `npm run build` | Build untuk production |
| `npm run start` | Jalankan production server |
| `npm run lint` | Cek kode dengan ESLint |

## Deploy

Deploy paling mudah menggunakan [Vercel](https://vercel.com/new):

1. Push kode ke GitHub
2. Import repository di Vercel
3. Deploy otomatis setiap push ke `main`
