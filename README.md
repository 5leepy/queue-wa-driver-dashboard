# Antrean Driver WA — Real-Time Fleet Queue Dashboard

A real-time Progressive Web App (PWA) dashboard for monitoring electric taxi (Green SM) driver queues across pickup points (*pangkalan*), synced live with WhatsApp queue bots via WebSocket.

- **Live App:** [driver-dashboard-sand.vercel.app](https://driver-dashboard-sand.vercel.app)
- **Portfolio:** [nadir.my.id](https://nadir.my.id)
- **Author:** [Nadir Nahdi (@5leepy)](https://github.com/5leepy)

## Key Ideas

- **Live WebSocket Sync with Auto-Reconnect:** Streams real-time queue updates per POI with exponential-backoff reconnection and REST API hydration.
- **Standby & Tandon Queue Views:** Clearly separates active `Standby` positions (highlighting #1 and #2 next-up) from overflow `Tandon` queues, complete with live wait-duration counters and rest-status indicators.
- **Driver Hull Pinning:** Smart hull-number parser (`GT-1xxxx`) lets drivers pin and track their own position immediately on mobile.
- **Installable Mobile PWA:** Lightweight dark interface built for drivers checking queue status from their phones on the road.

## Stack

- Next.js (App Router) + React
- WebSocket + REST API
- PWA (`manifest.json`) + `@vercel/analytics` + `@vercel/speed-insights`

## Local Development

```bash
npm install
npm run dev
```