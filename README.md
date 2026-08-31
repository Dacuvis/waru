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

## Integrasi Frontend dan Backend

WARU dibangun sebagai monorepo dengan dua bagian utama yang saling terhubung:

- Frontend: aplikasi web berbasis Next.js untuk customer, cashier, kitchen, dan owner.
- Backend: API berbasis Elysia/Bun yang menangani autentikasi, menu, order, pembayaran, inventaris, analytics, serta Business Assistant.

Alur integrasi secara umum:

1. Frontend mengirim request ke backend melalui URL API yang diatur pada variabel lingkungan seperti `NEXT_PUBLIC_API_URL`.
2. Backend memproses request, melakukan validasi, autentikasi, dan akses ke database MongoDB.
3. Backend mengembalikan response dalam format JSON ke frontend.
4. Frontend menampilkan data ke UI, lalu mengirim aksi pengguna kembali ke backend untuk proses lanjutan.

Komponen utama yang terintegrasi:

- Auth & User: login, register, role-based access
- Menu: katalog produk dari backend ditampilkan di frontend
- Order: frontend mengirim pesanan, backend menyimpan transaksi dan status order
- Payment: frontend memanggil metode pembayaran QRIS/tunai yang dikelola backend
- Inventory: owner mengubah stok dari dashboard frontend, backend memperbarui data stok
- Analytics: backend menghitung pendapatan, transaksi, dan rating, frontend menampilkan dashboard
- AI Assistant: query bisnis dari frontend diproses backend menggunakan model AI dan data operasional

Dengan demikian, frontend berperan sebagai antarmuka pengguna, sedangkan backend menjadi sumber data dan logika bisnis utama.

## Status Implementasi

| No. | Aspek yang Diuji | Hasil Implementasi | Status |
| --- | --- | --- | --- |
| 1 | Registrasi dan Login | Sistem menyediakan registrasi akun dan autentikasi pengguna sebelum mengakses fungsi sistem. | Terimplementasi |
| 2 | Multi-Role | Sistem membedakan akses dan fungsi berdasarkan peran pengguna dalam operasional WARU. | Terimplementasi |
| 3 | Katalog Menu | Sistem menampilkan daftar menu beserta foto, nama, kategori, harga, dan ketersediaan. | Terimplementasi |
| 4 | Pengelolaan Menu | Owner dapat menambah, melihat, mengubah, dan menghapus data menu melalui modul administrasi. | Terimplementasi |
| 5 | Pemesanan | Sistem dapat mencatat pesanan berdasarkan meja, pemesan, item, jumlah, dan total tagihan. | Terimplementasi |
| 6 | Pembayaran Tunai | Sistem menyediakan pembayaran tunai dan perhitungan nilai pembayaran. | Terimplementasi |
| 7 | Pembayaran QRIS | Sistem menyediakan metode pembayaran QRIS melalui integrasi pembayaran digital. | Terimplementasi |
| 8 | Riwayat Pembayaran | Transaksi pembayaran dapat ditampilkan kembali beserta metode, nominal, waktu, dan status pembayaran. | Terimplementasi |
| 9 | Operasional Dapur | Pesanan dapat diteruskan ke antrean dapur dan dikelola berdasarkan status proses pesanan. | Terimplementasi |
| 10 | Manajemen Inventaris | Owner dapat menambah, mengubah, menghapus, dan melakukan penyesuaian stok bahan baku. | Terimplementasi |
| 11 | Monitoring Stok | Sistem mengelompokkan kondisi inventaris menjadi stok aman, stok menipis, dan stok habis berdasarkan data persediaan. | Terimplementasi |
| 12 | Dashboard Owner | Sistem menyediakan portal administrasi untuk mengakses katalog, inventaris, analitik, dan Business Assistant. | Terimplementasi |
| 13 | Analitik Pendapatan | Sistem menyajikan total pendapatan, jumlah transaksi, rata-rata pesanan, dan tren penjualan. | Terimplementasi |
| 14 | Analitik Pembayaran | Sistem menampilkan proporsi penggunaan pembayaran tunai dan QRIS. | Terimplementasi |
| 15 | Analitik Menu | Sistem menampilkan peringkat menu berdasarkan jumlah produk terjual dan omzet. | Terimplementasi |
| 16 | Analitik Ulasan | Sistem menyediakan bagian sebaran rating pelanggan sebagai informasi evaluasi usaha. | Terimplementasi |
| 17 | Business Assistant - Inventaris | Business Assistant dapat memberikan ringkasan kondisi stok berdasarkan konteks data inventaris yang tersedia. | Terimplementasi |
| 18 | Business Chat | Owner dapat mengajukan pertanyaan bisnis menggunakan bahasa alami melalui antarmuka percakapan. | Terimplementasi |

## User Flow

![User Flow](public/USERFLOW.drawio.png)

## Keseluruhan Flow WARU

![Keseluruhan Flow WARU](public/FLOWNEW.drawio.png)

### Catatan

- Customer dapat melihat menu tanpa login, tetapi harus masuk saat checkout.
- Pembayaran dapat dilakukan melalui QRIS atau tunai.
- Cashier memverifikasi pembayaran dan mengirim pesanan ke kitchen.
- Kitchen memproses pesanan berdasarkan status yang berlaku.
- Owner memantau menu, inventaris, analitik, dan Business Assistant.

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
