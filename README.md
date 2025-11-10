# Performance Dashboard (Next.js 14 + TypeScript)

High-performance real-time dashboard that renders and updates 10,000+ data points at 60fps using a Canvas + SVG-lite (axes) approach without chart libraries.

## Setup

```bash
npm install
npm run dev
```

Open http://localhost:3000/dashboard

## Scripts

- `npm run dev` – Start dev server on port 3000
- `npm run build` – Production build
- `npm run start` – Start production server

## Features

- Multiple charts: Line, Bar, Scatter, Heatmap (Canvas)
- Real-time updates: 100ms batching, adjustable load
- Interactive controls: category filtering, time range presets
- Data aggregation ready (viewport-based windowing)
- Virtualized data table (100k+ rows)
- Performance monitor: FPS + memory usage
- Responsive layout

## Performance Notes

- Canvas rendering with requestAnimationFrame loops per chart
- Device Pixel Ratio aware canvas sizing
- Sliding window for data (prevents unbounded growth)
- useMemo/useTransition to minimize React work on updates
- Context-based state with selective consumption in client components

## Next.js Optimizations

- App Router with Server Component for initial dataset in `app/dashboard/page.tsx`
- Route Handler API `app/api/data/route.ts` for dynamic data (optional)
- Static rendering for the dashboard shell, dynamic client interactivity

## Browser Compatibility

- Modern evergreen browsers. Memory metrics require Chrome-based browsers (Performance.memory)
- Tested in Chrome/Edge

## Screenshots

Add screenshots of the dashboard, FPS monitor, and stress test.

## Folder Structure

See project tree in the assignment description. Key areas:

- `components/charts/*` Canvas-based charts
- `components/providers/DataProvider.tsx` app state
- `hooks/*` render, data stream, virtualization, performance
- `lib/*` types, data generator, canvas and performance utils

## Running Performance Tests

See PERFORMANCE.md for methodology and results. In short:

1. Start dev or production server
2. Open `/dashboard`, enable stress (increase load slider)
3. Observe FPS and memory usage
4. Interact (range changes) and observe latency


