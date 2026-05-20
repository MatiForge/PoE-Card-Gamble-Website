# 🌿 Harvest Card Gamble

> *A fan-made Path of Exile simulator for the Sacred Grove's Thaumaturgical Seed Device.*

![Path of Exile](https://img.shields.io/badge/Path%20of%20Exile-Harvest%20League-00e5a0?style=flat-square&labelColor=0b0918)
![HTML](https://img.shields.io/badge/HTML5-Static-00d4c8?style=flat-square&labelColor=0b0918)
![CSS](https://img.shields.io/badge/CSS3-Vanilla-00e5a0?style=flat-square&labelColor=0b0918)
![JS](https://img.shields.io/badge/JavaScript-Vanilla-00d4c8?style=flat-square&labelColor=0b0918)
![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-00e5a0?style=flat-square&labelColor=0b0918)

---

## What Is This?

Harvest Card Gamble is a browser-based simulator inspired by the **Harvest league** mechanic in Path of Exile, where players could feed Divination Cards into a Seed Device and receive a random outcome — double, burn, unchanged, or modified.

This tool replicates that experience with full Harvest visual fidelity: neon green bioluminescence, deep void-purple backgrounds, and the Sacred Grove's signature aesthetic.

---

## Features

- **4 equally-weighted outcomes** — each with a 25% chance
  - 🌿 **Doubled** — cards multiply × 2
  - 💀 **Burned** — everything is consumed, result is 0
  - ⚖️ **Unchanged** — the device returns cards as-is
  - 🌀 **Modified** — a random count, different from input and double
- **Session statistics** — total rolls, doubled count, burned count, best result
- **Roll history table** — last 30 rolls with input, outcome badge, result, and delta (Δ)
- **Particle effects** — color-coded bursts on every outcome
- **Screen flash** — green on double, red on burn
- **Device shake** — physical feedback animation on burn
- **Harvest aesthetic** — animated top bar, pulsing seeds, glowing title, Cinzel typography
- **Fully responsive** — works on desktop, tablet, and mobile
- **Zero dependencies** — pure HTML, CSS, and vanilla JavaScript

---

## Project Structure

```
/
├── index.html      # Markup and inline JavaScript
├── style.css       # All styling, design tokens, animations
├── vercel.json     # Vercel deployment config
└── README.md       # This file
```

---

## Getting Started

### Run Locally

No build step, no dependencies. Just open the file:

```bash
# Clone the repo
git clone https://github.com/your-username/harvest-gamble.git
cd harvest-gamble

# Open directly in your browser
open index.html
```

Or serve it with any static server:

```bash
# Python
python -m http.server 3000

# Node (npx)
npx serve .
```

Then visit `http://localhost:3000`.

---

## Deploy to Vercel

### Option A — Via GitHub (recommended)

1. Push this repository to GitHub
2. Go to [vercel.com](https://vercel.com) and click **Add New Project**
3. Import your repository
4. Set **Framework Preset** to `Other`
5. Click **Deploy** — done

### Option B — Via Vercel CLI

```bash
# Install Vercel CLI globally
npm install -g vercel

# Deploy from the project folder
vercel --prod
```

The included `vercel.json` handles routing and cache headers automatically — no additional configuration needed.

---

## Design System

The visual language is faithful to the **Harvest league** color palette.

| Token | Value | Usage |
|---|---|---|
| `--h-green` | `#00e5a0` | Primary accent, glows, active states |
| `--h-teal` | `#00d4c8` | Secondary accent, modified outcome |
| `--h-void` | `#060510` | Page background |
| `--h-deep` | `#0b0918` | Panel backgrounds |
| `--h-border` | `rgba(0,229,160,0.18)` | Subtle borders |
| `--h-text` | `#a8f0d8` | Body text |

Typography uses **Cinzel Decorative** for headings and **IM Fell English** for body text, both loaded from Google Fonts.

---

## Probability Reference

All outcomes are equally weighted at **25% each**.

| Outcome | Chance | Result |
|---|---|---|
| 🌿 Doubled | 25% | `input × 2` |
| 💀 Burned | 25% | `0` |
| ⚖️ Unchanged | 25% | `input` |
| 🌀 Modified | 25% | Random value ≠ input, double, or 0 |

---

## Disclaimer

This is an **unofficial fan-made tool** and is not affiliated with, endorsed by, or connected to Grinding Gear Games in any way. Path of Exile and all related assets are property of Grinding Gear Games.

---

<div align="center">
  <sub>Made with 🌿 for the Exiles · Feed the device, tempt the Grove</sub>
</div>
