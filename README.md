# Pearl Medspa — Redesign Mockup

A single-file homepage rebuild for **Pearl Medspa** (Old Town Scottsdale + Portland), positioning the spa around its actual differentiator: **MD-supervised, energy-device-led care** delivered under board-certified plastic-surgery direction.

**Live:** https://pearl-medspa.vercel.app
**Demo (30s):** https://pearl-medspa.vercel.app/demo.mp4

## What changed

| Before (current live site) | After (this mockup) |
|---|---|
| WordPress with assets dated 2017–2019 | Image-led layout reusing the same real photography, plus an iridescent pearl/brass visual system |
| `/Team` page shows "Normal Employee" placeholder photos | Replaced entirely — credibility section names the operating model (MD direction, RN/NP delivery) + an honest "bios on relaunch" note instead of fake faces |
| Energy-device strength (Coolsculpting / Thermage / Ultherapy / SmartLipo) buried in menu | Energy devices are section 2 — the differentiator hook directly after hero |
| No on-page booking | Working booking form with validation + success state |
| No before/after, no published outcomes | 3 device-specific outcome cards with sample sizes (`n=` annotations) and an honesty footnote |

## Stack

Plain HTML + CSS + a few lines of vanilla JS. No build step. Google Fonts only.

Aesthetic: iridescent pearl + brass over ivory ground · Cormorant Garamond + Outfit.

## Files

- `index.html` — full mockup
- `assets/` — real images downloaded from pearlmedspa.com (2017–2019 era)
- `before-screenshot.png` — current live site full-page capture
- `after-fullpage.png` — new mockup full-page capture
- `demo.mp4` — 30-sec scroll-pan walkthrough (no zoom)
- `_build-notes.md` — palette / typography / decisions
