# Orderflow Cockpit — Brand Identity Guide

---

## Brand Rationale

### The Concept: "OC Viewport"

The mark fuses the letters **O** and **C** into a single symbol that IS the product name and IS the product concept:

- **O = The Viewport** — the main circular element is a cockpit windscreen, the window you look through to watch the market. Inside it: live order flow data (depth bars, price curve, data points).
- **C = The Cockpit Frame** — a sweeping arc wraps around the left and top of the O, forming the protective cockpit structure. The open right side is the entrance — where data flows in.

The name becomes the logo. You're sitting inside the cockpit (C), watching order flow through the viewport (O).

### What's Inside the Viewport

The data visualization inside the O isn't decoration — it's the actual product:
- **Vertical bars** of varying height = depth profile / volume footprint
- **Flowing curve** = price action over time
- **Data points** = significant trade events
- **Crosshair lines** = precision targeting / HUD overlay

### Why This Works on Upwork

- **Name = Logo**: A client reads "Orderflow Cockpit," sees the OC mark, and instantly connects the two. No explanation needed.
- **Not generic**: This isn't a random shape. It's a deliberate fusion of letters and meaning.
- **Technical credibility**: The data inside the viewport shows you understand what order flow actually looks like.
- **Scalable**: The circular O + sweeping C reads cleanly from 16px to billboard.

---

## Color Palette

### Primary

| Name | Hex | RGB | Usage |
|------|-----|-----|-------|
| **Void** | `#0D1117` | 13, 17, 23 | Primary background |
| **Carbon** | `#1A2332` | 26, 35, 50 | Secondary background, ring stroke |
| **Signal Cyan** | `#00E5FF` | 0, 229, 255 | Primary accent, data highlights, glow |
| **Teal** | `#00BFA5` | 0, 191, 165 | C frame gradient end, secondary accent |
| **Ice** | `#E8EDF2` | 232, 237, 242 | Primary text (headings, wordmark) |
| **Steel** | `#5A7A94` | 90, 122, 148 | Secondary text, labels, metadata |

### Extended UI Palette

| Name | Hex | Usage |
|------|-----|-------|
| **Warm Red** | `#FF5252` | Ask-side negative, volume down |
| **Amber** | `#FFB300` | Warnings, stale data indicators |
| **Panel** | `#111820` | Card/panel backgrounds |
| **Border** | `#1E2A38` | Subtle dividers, grid lines |

### Gradients

**C Frame Gradient:**
```
stop 0%:   #00E5FF  (signal cyan)
stop 100%: #00BFA5  (teal)
```

---

## Typography

### Primary: Inter (or SF Pro Display)

| Role | Weight | Size | Tracking | Color |
|------|--------|------|----------|-------|
| Wordmark — "ORDERFLOW" | 700 (Bold) | 42px | +4px | `#E8EDF2` |
| Wordmark — "COCKPIT" | 300 (Light) | 20px | +8px | `#5A7A94` |
| UI Headings | 600 (SemiBold) | 18–24px | +0.5px | `#E8EDF2` |
| UI Body | 400 (Regular) | 13–14px | 0 | `#8B9DB5` |
| UI Labels | 500 (Medium) | 11–12px | +0.5px | `#5A7A94` |
| Data/Numbers | 500 (Mono) | 12–14px | 0 | `#00E5FF` |

### Font Stack
```
'SF Pro Display', 'Inter', 'Segoe UI', system-ui, -apple-system, sans-serif
```

### Monospace (for data values)
```
'SF Mono', 'JetBrains Mono', 'Fira Code', 'Cascadia Code', monospace
```

---

## Logo Variants

### File Inventory

| File | Description | Background |
|------|-------------|------------|
| `logo-full-dark.svg` / `.png` | Symbol + horizontal wordmark | Dark (`#0D1117`) |
| `logo-full-transparent.svg` / `.png` | Symbol + horizontal wordmark | Transparent |
| `logo-stacked-dark.svg` / `.png` | Symbol above, wordmark below | Dark (`#0D1117`) |
| `icon-mark.svg` / `.png` | Symbol only (full color) | Transparent |
| `icon-mark-mono.svg` / `.png` | Symbol only (white) | Transparent |
| `favicon.svg` / `.png` | Simplified icon for 16–64px | Dark (`#0D1117`) |

### Symbol Anatomy

```
    ╭─── C frame (cockpit structure)
    │  ╭── O viewport (main circle)
    │  │
    ▼  ▼
   ╭────────╮
  ╱  ▐▐▐▌│▐▌ ╲     ← Data bars inside viewport
 │   ▐▐▐▌│▐▌  │     ← Price curve flowing through
 │    ╶╶╶╶╶╶   │     ← Crosshair HUD lines
  ╲  ○  ○  ○  ╱     ← Data points
   ╰────┬────╯
        │
        └── Open side (data flows in)
```

### Usage Rules

**Minimum sizes:**
- Full logo: 240px wide minimum
- Icon mark: 32px minimum
- Favicon: 16px

**Clear space:** Maintain padding equal to the viewport radius on all sides.

**Backgrounds:**
- Use dark-background versions on `#0D1117` or darker surfaces
- Use transparent versions on any dark background
- Use monochrome white on dark backgrounds where color is not available
- Never place the cyan version on light/white backgrounds

**Don't:**
- Rotate the symbol
- Add drop shadows beyond the built-in glow
- Stretch or distort
- Change the C frame arc
- Place on busy backgrounds without sufficient contrast

---

## Brand Voice

**In one sentence:** *"A cockpit viewport for watching order flow in real time."*

**Tone:**
- Technical, not salesy
- Confident, not boastful
- Precise, not jargon-heavy
- Professional, not cold

**When describing the project:**
> Orderflow Cockpit is a real-time market visualization dashboard for crypto and futures markets. It renders live order book depth, liquidity heatmaps, aggressive trade detection, and footprint-style volume data using custom Canvas2D rendering. Decision-support only — no signals, no automation, no promises.

**Keywords:** real-time, visualization, order flow, market microstructure, depth, liquidity, dashboard, cockpit, precision, live data

---

*Brand identity designed for Orderflow Cockpit — a professional market microstructure visualization tool.*
