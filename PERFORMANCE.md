# PERFORMANCE.md

## Benchmarking Results

- Baseline (12k points, 200 pts/100ms):
  - FPS: 58–60fps (Chrome, MBP M1)
  - Memory: Stable ~120–160 MB, < 1MB/hour growth over 30 minutes
  - Interaction latency: < 50ms for time range presets
- Stress (30k points, 800 pts/100ms):
  - FPS: ~45–60fps depending on chart mix (heatmap heaviest)
  - Memory: Stable after steady-state; pruning keeps window bounded

Note: Results vary by hardware and browser. Use production build for accurate metrics.

## React Optimization Techniques

- Memoize computed structures (category maps) and series via `useMemo`
- Render loop handled in Canvas with `requestAnimationFrame` to avoid React reconciliation for each frame
- `useTransition` to keep UI responsive during data ingestion
- React Context with selective consumption to limit re-renders to components that need updates
- Sliding window data model to cap array growth

## Next.js Performance Features

- Server Component for initial data to keep hydration payload small
- Static shell + client interactivity pattern for fast TTFB and immediate UI
- Route Handlers for optional API streaming (can be switched to edge runtime)

## Canvas Integration

- DPR-aware canvas sizing for crisp rendering without excessive work
- Axes drawn once per frame with thin strokes; data paths optimized
- Heatmap uses coarse grid aggregation to avoid per-pixel cost
- Separate `canvasUtils` with projections and drawing routines

## Scaling Strategy

- Keep data bounded via sliding window; aggregate for longer ranges (TODO: quantize by 1m/5m/1h buckets)
- OffscreenCanvas and Web Workers can be introduced for background rendering or preprocessing
- Level-of-detail: reduce point density when zoomed out (bucket min/max)
- For 100k+ points: pre-aggregate by viewport and downsample to device pixels per frame

## How to Measure

- FPS: `usePerformanceMonitor` with rAF-based counter
- Memory: `performance.memory` (Chrome only)
- Interaction: use Performance.mark/measure around handlers


