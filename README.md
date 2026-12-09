# Center a Div — Glowing

A single-file neon demo that shows the simplest way to **center a div** with CSS Flexbox — wrapped in a glowing, animated visual style.

No build tools, no dependencies, no installs. Just one HTML file.

---

## What it is

A visual "how-to" page demonstrating the three lines that center an element both horizontally and vertically:

```css
display: flex;
justify-content: center;
align-items: center;
```

The demo box floats over animated glowing orbs with a pulsing gradient, glassmorphism card, and a live code snippet.

---

## Requirements

**Nothing but a modern browser.** Chrome, Edge, Firefox, or Safari — any of them.

| Thing | Needed? |
|---|---|
| Node.js / Bun | No |
| npm / install command | No |
| Internet connection | Only for the Google Fonts (Orbitron + Inter) |
| Build step | No |

---

## Run it

### Option A — just open the file (easiest)

**Windows**
1. Download / clone this repo.
2. Double-click `index.html` — it opens in your default browser.

**macOS**
1. Download / clone this repo.
2. Right-click `index.html` → **Open With** → your browser.

**Linux**
```bash
xdg-open index.html
```

### Option B — local web server (recommended)

Serving over `http://` behaves closer to a real deployment.

**With Python (most systems):**
```bash
python3 -m http.server 8080
```
Then open **http://localhost:8080**.

**With Node.js:**
```bash
npx serve .
```

**With Bun:**
```bash
bunx serve .
```

### Option C — VS Code

Install the **Live Server** extension, right-click `index.html`, choose **Open with Live Server**.

---

## Deploy

This is a static file, so it works anywhere.

### GitHub Pages

1. Repo → **Settings** → **Pages**.
2. Source: **Deploy from a branch** → `main` → `/ (root)` → Save.
3. Your site: `https://0xM4NGL1.github.io/how-to-center-div/`

### Vercel

1. Import the repo at [vercel.com/new](https://vercel.com/new).
2. No framework preset needed — it's static HTML.
3. Build command: **empty** · Output directory: `.` (or leave defaults).
4. Deploy.

### Any web host

Upload `index.html` to any static host (Netlify, Cloudflare Pages, your own server). Nothing else to copy.

---

## How it works

| Part | File / CSS | What it does |
|---|---|---|
| Centering | `body` — `display: flex; align-items: center; justify-content: center;` | Puts the card dead centre of the viewport |
| Background | `.glow-bg`, `.orb` | Three blurred radial-gradient orbs drifting with `@keyframes floatOrb` |
| Title glow | `h1`, `@keyframes pulseText` | Text-shadow pulses between cyan and magenta |
| Card | `.card` | Glassmorphism panel with `backdrop-filter: blur(16px)` |
| Demo box | `.box`, `@keyframes floatBox` | Gradient box floating above a pulsing glow ring |
| Code snippet | `.snippet` | Shows the actual centering CSS with syntax colours |
| Fonts | Google Fonts | Orbitron for headings, Inter for body |

Everything lives in `index.html` — CSS is in a `<style>` block, so there's no separate stylesheet.

---

## Customise it

- **Colours:** change the gradient values in `.orb`, `.box`, and the `text-shadow` in `h1` / `@keyframes pulseText`.
- **Speed:** adjust the `animation-duration` values (`3s`, `4s`, `12s`, `14s`, `18s`).
- **Size:** change `.box { width / height }` and `.card { max-width }`.
- **Fonts:** swap the `@import` URL at the top of the `<style>` block.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Fonts look wrong / plain | The page loads Orbitron + Inter from Google Fonts — check your internet connection. Fallback system fonts are used offline. |
| Page looks unstyled | You may be viewing a raw text file — open it via a browser or local server, not a code editor. |
| Orbs don't animate | Some older browsers don't support `backdrop-filter` or complex `filter: blur()` — use Chrome or Firefox. |
| `python3` not found | Use `python -m http.server 8080` on Windows, or any of the other server options above. |
| Blank page on GitHub Pages | Make sure `index.html` is at the repo root, and Pages is set to branch `main` / root. |

---

## Project structure

```
how-to-center-div/
└── index.html   # entire demo — markup, CSS, animations, code snippet
```

---

## Tech stack

| Tech | What it does |
|---|---|
| HTML5 | Page structure |
| CSS3 | Flexbox centering, gradients, blur, keyframe animations |
| Google Fonts | Orbitron + Inter |
| No framework | Plain static file — nothing to install |

---

Made by Juliano Mangli - 0xM4NGL1🍃
