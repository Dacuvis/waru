# Waru Monorepo

Proyek ini adalah gabungan dari dua repositori:

- Backend: waru-backend
- Frontend: waru-frontend

Struktur workspace saat ini:

```text
waru/
├── backend/       # API server (Elysia + Bun + MongoDB)
├── frontend/      # Aplikasi web (Next.js)
├── README.md      # Dokumentasi gabungan
├── package.json   # Root setup awal
└── tsconfig.json
```

## Ringkasan

Waru adalah sistem manajemen restoran dan POS yang terdiri dari:

- Backend API untuk autentikasi, menu, order, payment, kitchen, inventory, promo, review, analytics, dan AI assistant.
- Frontend web untuk dashboard pelanggan dan admin.

## Prasyarat

Pastikan perangkat Anda sudah memiliki:

- Node.js 20+
- Bun 1.3+
- MongoDB instance atau MongoDB Atlas
- Akun Midtrans jika ingin menguji pembayaran
- SMTP/Gmail untuk fitur email

## Menjalankan Backend

Buka terminal baru lalu jalankan:

```bash
cd backend
cp .env.example .env
bun install
bun run dev
```

Backend akan berjalan di:

- http://localhost:3000
- Swagger docs: http://localhost:3000/docs

Pastikan file `.env` di backend sudah diisi dengan variabel yang benar, terutama:

- MONGO_URL
- JWT_SECRET
- MIDTRANS_*
- GROQ_API_KEY atau AI_API_KEY

## Menjalankan Frontend

Buka terminal terpisah lalu jalankan:

```bash
cd frontend
cp .env.example .env.local
npm install
npm run dev
```

Frontend akan berjalan di:

- http://localhost:3001

Pastikan variabel environment frontend menunjuk ke backend yang sedang aktif, misalnya:

```env
NEXT_PUBLIC_API_URL=http://localhost:3000
```

## Catatan Penting

- Backend default port: 3000
- Frontend default port: 3001
- Jika frontend menggunakan API production, sesuaikan `NEXT_PUBLIC_API_URL` ke URL backend yang benar.
- Proyek ini masih dipisah per repositori, jadi untuk pengembangan harian Anda dapat menjalankan keduanya secara bersamaan di terminal berbeda.

## Shortcut untuk Workflow Harian

```bash
# terminal 1
cd backend
bun run dev

# terminal 2
cd frontend
npm run dev
```

## Akun Dummy untuk Testing

Password untuk semua akun dummy adalah: `password123`

```json
[
  {
    "name": "Dummy Customer",
    "email": "customer@test.com",
    "password": "$2b$10$jpP9bRjqZwIKmdf9koVeaO/6QgaHGAKaNGVAUTAph4EiauBoLIuTq",
    "createdAt": { "$date": "2026-08-31T00:00:00.000Z" },
    "role": "customer"
  },
  {
    "name": "Dummy Kitchen",
    "email": "kitchen@test.com",
    "password": "$2b$10$JxRGQM07/IKwY3JadTe5Ne5S5xLOZklX0t9EmmlynPfEDzoqAIhnS",
    "createdAt": { "$date": "2026-08-31T00:00:00.000Z" },
    "role": "kitchen"
  },
  {
    "name": "Dummy Boss",
    "email": "boss@test.com",
    "password": "$2b$10$BrpXsk1NIr6RMQ5fihQoAuRjS0/OXhS4itMlky16E53ow.fwEnssK",
    "createdAt": { "$date": "2026-08-31T00:00:00.000Z" },
    "role": "boss"
  },
  {
    "name": "Dummy Cashier",
    "email": "cashier@test.com",
    "password": "$2b$10$tH11f1BtT5jcTlBR8.DwQ.wlbpGfKgJXYAZkFC43OpgtkNRMdnfhy",
    "createdAt": { "$date": "2026-08-31T00:00:00.000Z" },
    "role": "cashier"
  }
]
```

Gunakan email dan password di atas untuk mencoba login sesuai peran masing-masing.

## Kontribusi

Bila ingin mengembangkan proyek secara bersama-sama, disarankan untuk:

1. Membuat branch baru untuk setiap fitur.
2. Menjaga `.env` lokal tidak ikut masuk ke Git.
3. Menjalankan backend dan frontend dengan konfigurasi yang sesuai sebelum testing.

## Lisensi

Repositori ini mengikuti lisensi masing-masing proyek induk dari backend dan frontend.
