# Fat Mammoth Works — Brand Brief

**Canonical Name:** Fat Mammoth Works  
**Domain:** `fatmammothworks.com`  
**GitHub Organization:** `github.com/fatmammothworks`  
**Email:** `hello@fatmammothworks.com` (general) · `feedback@fatmammothworks.com` (project feedback; use `?subject=[ProjectName]%20Feedback` in `mailto:` links)  
**Version:** 1.1 · 2026-12-13

---

## 1. Positioning
**Fat Mammoth Works** is an independent software and precision-tool studio building **operator-grade, local-first tools** for niche, tactile, and data-heavy domains.

We take playful or underserved craft problems (fuse-bead pattern engineering, variant-aware classic car parts datasets, vector reconstruction) and apply heavyweight, deterministic engineering to them — calm surfaces on top, built-like-a-tank internals underneath.

**One-liner:** *Operator-grade tools & software, built like a tank.*

---

## 2. Core Values & Brand DNA
*(Validated via blind brand-impact study on the name + M1 mark)*

1. **Heavyweight Capability, Zero Hype** — Built for real throughput, deterministic results, and permanence. The opposite of brittle "move fast and break things" SaaS bloat.
2. **Functional Industrial Craft** — Utilitarian honesty, clean geometry, and verifiable outputs (BOMs, QA overlays, exact tolerances). Every element earns its pixel.
3. **Dry Wit & Self-Aware Restraint** — Serious engineering delivered with quiet confidence and zero corporate self-importance.
4. **Local-First & Operator-Owned** — Software that respects the user's machine, files, and time. Offline-capable, inspectable formats, no artificial lock-in.

**Target Audience:** Software engineers, makers, enthusiasts, and power users who appreciate tactile, opinionated, high-craft tools (design lineage: *Braun / Dieter Rams, Teenage Engineering, Panic, Linear*).

---

## 3. Visual Identity System

### Logo Marks
- **Primary Mark (`logo.svg` / `avatar-512.png`):** Use at **≥32px** (GitHub org avatar, README headers, app icons, OpenGraph cards, splash screens).
- **Optical Favicon (`favicon.svg`):** Use at **16px–32px** (browser tabs, bookmarks, menu-bar icons). Drops the fine ear/eye cuts and split pip, scales the mammoth up ~8%, and thickens the tusk and baseline for zero subpixel blur.
- **Clear Space:** Keep at least `12%` padding around the outer squircle (or rely on the built-in `200×200` viewBox margins). Never stretch, recolor the tusk outside the palette, or add drop-shadows/gradients.

### Color Palette
| Token | Hex | Role |
|---|---|---|
| **Graphite** (`--fmw-bg`) | `#121418` | Primary dark surface & icon tile |
| **Warm Bone** (`--fmw-ink`) | `#F5F3EE` | Mammoth silhouette, primary light-on-dark ink, light-mode surface |
| **Signal Vermilion** (`--fmw-accent`) | `#FF5A26` | Tusk, anvil/progress bar, primary CTAs & active states |
| **Muted Slate** (`--fmw-muted`) | `#8B92A0` | Secondary labels, captions, metadata |

### Typography Pairing
- **Display / Wordmark:** `Space Grotesk` or `Inter` (Bold / Tight tracking `-0.02em`) — e.g. **`FAT MAMMOTH WORKS`** or **`Fat Mammoth Works`**.
- **UI Body:** `Inter` / system sans (`-apple-system, BlinkMacSystemFont, sans-serif`).
- **Technical / Spec / Data:** `JetBrains Mono` or `IBM Plex Mono` (`tabular-nums` for numbers, tolerances, BOMs).

---

## 4. Voice & Copy Guidelines
- **Lead with the concrete fact or capability**, not adjectives.
- **Show numbers, units, and constraints** (`2.6mm`, `CIEDE2000`, `1:1 pixel-pure`, `local-first`).
- **Avoid:** corporate buzzwords (*"empower", "seamless", "next-gen", "revolutionary"*), exclamation marks in UI copy, or cutesy mascot puns.
- **Embrace:** calm precision, dry understatement, and transparent trade-offs.

---

## 5. Multi-Project Distribution Standard
Store the canonical kit in **`github.com/fatmammothworks/.github`**:
- `profile/README.md` — Public GitHub org landing page.
- `brand/BRAND_BRIEF.md` — This document.
- `brand/logo.svg`, `brand/favicon.svg`, `brand/avatar-512.png` — Canonical artwork.

Every product repo (`dougrid`, future apps/docs) consumes the kit cleanly via:
- **READMEs:** Reference the org repo's raw SVG URL directly (single source of truth).
- **Web apps (`apps/web/public/`):** Copy `favicon.svg` + `logo.svg` (or publish a tiny `@fatmammothworks/brand` package later if you hit 5+ web apps).
- **AI coding agents:** Reference the global `fat-mammoth-brand` skill so every new project automatically inherits the palette, typography, and voice.
