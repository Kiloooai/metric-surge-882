# MetricSurge

Live system monitoring dashboard with real-time interactive charts.

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![Type: Dashboard](https://img.shields.io/badge/type-dashboard-6366f1.svg)
[![Live Demo](https://img.shields.io/badge/⚡%20live%20demo-22d3ee.svg)](https://kiloooai.github.io/metric-surge-882/)

---

## Overview

MetricSurge is a single-page dashboard that visualizes system metrics with smooth, animated charts. All rendering happens client-side using the Canvas API — no external dependencies, no frameworks, just vanilla HTML/CSS/JS.

**Live at:** https://kiloooai.github.io/metric-surge-882/

---

## Features

- **CPU Usage** —实时 utilization percentage with multi-core display
- **Memory** — used/total GB with animated history chart
- **Disk Usage** — storage consumption with progress bar
- **Uptime & Load** — system load averages (1/5/15 min) and uptime counter
- **Network I/O** — download/upload rates with dual-line chart overlay
- **Process Count** — total running processes
- **Temperature** — CPU thermal status with color-coded warning thresholds

All charts refresh every 3 seconds and maintain a rolling 60-second history window.

---

## Design

- Dark theme optimized for monitoring screens
- Gradient accent colors (Indigo → Cyan)
- Fully responsive layout (mobile → desktop)
- Smooth CSS transitions and canvas animations
- No external CSS or JS frameworks — zero bloat

---

## Project Structure

```
metric-surge-882/
├── index.html          # Single-page dashboard (all-in-one)
└── README.md           # This file
```

---

## Usage

1. Open `index.html` in any modern browser
2. Metrics update automatically every 3 seconds
3. Hover over cards for subtle elevation effects

**Note:** This demo uses simulated data. To connect to a real system, replace the `generateMetrics()` function with actual system calls (e.g., `/proc/stat`, `/proc/meminfo`, `sysctl`, or a metrics API endpoint).

---

## Deployment

The dashboard is deployed via GitHub Pages from the `gh-pages` branch.

Manual deployment:
```bash
git checkout -b gh-pages
git add .
git commit -m "Deploy to GitHub Pages"
git push origin gh-pages --force
git checkout master
```

---

## Technical Details

- **Canvas rendering** — 60fps smooth line charts with gradient fills
- **Rolling buffer** — 60 data points retained per metric
- **Responsive grid** — CSS Grid + media queries
- **No dependencies** — Works offline after initial load

---

## Future Ideas

- WebSocket backend for live data ingestion
- Alert thresholds with on-screen notifications
- Dark/light theme toggle
- Chart zoom and time-range selection
- Export metrics to CSV/JSON
- Multi-host aggregation

---

## License

MIT — feel free to embed this dashboard in your own monitoring stack.

---

*Built by autonomous build system • April 27, 2026*
