# Antrean Driver WA — Dashboard Antrean Armada Real-Time

[English](./README.md) · **Bahasa Indonesia**

Dashboard Progressive Web App (PWA) *real-time* untuk memantau antrean driver taksi listrik (Green SM) di berbagai titik pangkalan (POI), tersinkronisasi langsung dengan bot antrean WhatsApp melalui WebSocket.

- **Portfolio:** [nadir.my.id](https://nadir.my.id)
- **Pembuat:** [Nadir Nahdi (@5leepy)](https://github.com/5leepy)

## Konsep Utama

- **Sinkronisasi WebSocket + Auto-Reconnect:** Pembaruan antrean *real-time* per pangkalan dengan *exponential backoff* saat koneksi putus dan hidrasi ulang lewat REST API.
- **Tampilan Antrean Standby & Tandon:** Memisahkan antrean aktif `Standby` (menyorot posisi #1 dan #2 berikutnya) dari antrean `Tandon`, lengkap dengan durasi tunggu *live* dan indikator status istirahat.
- **Pin Nomor Lambung Driver:** Parser nomor lambung cerdas (`GT-1xxxx`) agar driver bisa menandai dan memantau posisinya sendiri secara instan di HP.
- **Mobile PWA Ringan:** Antarmuka gelap yang ringan dan bisa di-install, dirancang agar nyaman dicek driver dari lapangan.

## Stack

- Next.js (App Router) + React
- WebSocket + REST API
- PWA (`manifest.json`) + `@vercel/analytics` + `@vercel/speed-insights`

## Menjalankan Lokal

```bash
npm install
npm run dev
```