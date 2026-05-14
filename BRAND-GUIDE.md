# Orderflow Cockpit — Brand Identity Guide

---

## Brand Rationale

### The Concept: "Depth Gauge"

The mark is a **precision instrument** — a circular gauge frame with tick marks reminiscent of a cockpit HUD or tactical display. Inside, **vertical bars of varying heights** form a depth profile that simultaneously reads as:

- **Order book depth** — the asymmetric bar heights mirror how liquidity stacks on bid/ask sides
- **Volume profile** — the graduated sizes suggest trade density at price levels
- **A targeting reticle** — the crosshair lines and tick marks evoke precision monitoring

The circle is both an **"O"** (Orderflow) and an **instrument face**. It says: *"I built a system that watches the market with surgical precision."*

The center gap between the bars represents the **spread** — the space between buyers and sellers. It's the most important number in order flow, and it's literally at the heart of the mark.

### Why This Works on Upwork

- **Immediate legibility**: A client sees a dashboard instrument, not a crypto meme
- **Technical credibility**: The asymmetric depth bars show you understand market microstructure
- **Scalable**: The circular frame + internal bars read cleanly from 16px favicon to hero banner
- **Premium signal**: Cool white on dark with restrained cyan glow = fintech, not startup

---

## Color Palette

### Primary

| Name | Hex | RGB | Usage |
|------|-----|-----|-------|
| **Void** | `#0D1117` | 13, 17, 23 | Primary background |
| **Carbon** | `#1A2332` | 26, 35, 50 | Secondary background, ring stroke |
| **Signal Cyan** | `#00E5FF` | 0, 229, 255 | Primary accent, data highlights, glow |
| **Ice** | `#E8EDF2` | 232, 237, 242 | Primary text (headings, wordmark) |
| **Steel** | `#5A7A94` | 90, 122, 148 | Secondary text, labels, metadata |

### Extended UI Palette

| Name | Hex | Usage |
|------|-----|-------|
| **Depth Teal** | `#00BFA5` | Bid-side positive, volume up |
| **Warm Red** | `#FF5252` | Ask-side negative, volume down |
| **Amber** | `#FFB300` | Warnings, stale data indicators |
| **Panel** | `#111820` | Card/panel backgrounds |
| **Border** | `#1E2A38` | Subtle dividers, grid lines |

### Gradient

**Bar Gradient** (used on depth bars for subtle dimensionality):
```
stop 0%:   #0D1117  (void)
stop 100%: #00E5FF  (signal cyan)
```

---

## Typography

### Primary: Inter (or SF Pro Display)

| Role | Weight | Size | Tracking | Color |
|------|--------|------|----------|-------|
| Wordmark — "ORDERFLOW" | 700 (Bold) | 42px | +3.5px | `#E8EDF2` |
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
| `logo-full-dark.svg` | Symbol + horizontal wordmark | Dark (`#0D1117`) |
| `logo-full-transparent.svg` | Symbol + horizontal wordmark | Transparent |
| `logo-stacked-dark.svg` | Symbol above, wordmark below | Dark (`#0D1117`) |
| `icon-mark.svg` | Symbol only (full color) | Transparent |
| `icon-mark-mono.svg` | Symbol only (white) | Transparent |
| `favicon.svg` | Simplified icon for 16–64px | Dark (`#0D1117`) |

### Usage Rules

**Minimum sizes:**
- Full logo: 240px wide minimum
- Icon mark: 32px minimum
- Favicon: 16px

**Clear space:** Maintain padding equal to the symbol radius on all sides.

**Backgrounds:**
- Use dark-background versions on `#0D1117` or darker surfaces
- Use transparent versions on any dark background
- Use monochrome white on dark backgrounds where color is not available
- Never place the cyan version on light/white backgrounds (use monochrome dark instead)

**Don't:**
- Rotate the symbol
- Add drop shadows beyond the built-in glow
- Stretch or distort
- Change the bar proportions
- Place on busy backgrounds without sufficient contrast

---

## Symbol Anatomy

```
        ┌─── Tick marks (instrument gauge)
        │
        ▼
    ╭───┤├───╮
   ╱  ╶╶╶╶╶╶  ╲      ← Outer ring (cockpit frame)
  │  ▐▐▐▌│▐▌▐▐  │     ← Depth bars (order book profile)
  │  ▐▐▐▌│▐▌▐  │      ← Asymmetric = bid/ask imbalance
   ╲  ╶╶╶╶╶╶  ╱      ← Center gap = spread
    ╰─────────╯
```

The bars are **intentionally asymmetric** — taller on the left (bid side) than the right (ask side). This references how an order book actually looks and reinforces that this is a real market visualization tool, not a generic logo.

---

## Brand Voice

**In one sentence:** *"A precision cockpit for watching market microstructure in real time."*

**Tone:**
- Technical, not salesy
- Confident, not boastful
- Precise, not jargon-heavy
- Professional, not cold

**When describing the project:**
> Orderflow Cockpit is a real-time market visualization dashboard for crypto and futures markets. It renders live order book depth, liquidity heatmaps, aggressive trade detection, and footprint-style volume data using custom Canvas2D rendering. Decision-support only — no signals, no automation, no promises.

**Keywords:** real-time, visualization, order flow, market microstructure, depth, liquidity, dashboard, cockpit, precision, live data

---

## Application Examples

### GitHub README
Use `logo-full-dark.svg` at the top of the README on the default dark GitHub background.

### Portfolio Website
Use `logo-stacked-dark.svg` as a hero element. Use `icon-mark.svg` for navigation/favicon.

### Upwork Profile
Use `icon-mark.svg` as the project thumbnail. Use `logo-full-dark.svg` in the project description images.

### Social/OG Images
Use `logo-full-dark.svg` centered on a `#0D1117` background at 1200×630.

---

*Brand identity designed for Orderflow Cockpit — a professional market microstructure visualization tool.*
