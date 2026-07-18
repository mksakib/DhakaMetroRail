# Dhaka MRT Line-6 — Fare Chart & Calculator (বাংলা)

A single-page, mobile-friendly, **Bangla-language** website for the Dhaka Metro Rail (MRT Line-6) fare chart. Pick two stations and instantly see the fare, which direction to board, and current service hours by ticket type — no backend, no build step, just one HTML file.

Station names, labels, and all page content are in Bangla; common transit terms (MRT, DMTCL) are kept as-is. The page title stays in English.

**Live look:** open `index.html` in any browser, or deploy it as a static site (see below).

---

## Features

- **Interactive route + dropdowns** — select From/To stations via dropdown or by tapping the route line directly; a swap button flips the selection.
- **Fare ticket card** — shows the exact fare in Taka for any station pair.
- **Large direction banner** — an animated train icon shows which direction to board (Uttara North–bound vs Motijheel–bound).
- **Full fare matrix** — all 17×17 station-pair fares in one scrollable, searchable table, with the selected pair highlighted.
- **Service hours section** — official DMTCL timetable: Regular days, Friday, and Government holidays for MRT/Rapid Pass holders (including the Motijheel platform switch), plus a dedicated restricted-window card for Single Journey Ticket users.
- **Mobile-optimized** — 44px+ tap targets, no iOS zoom-on-focus, swipe hints, momentum scrolling, and auto-scroll to results after selection.
- **Kamalapur flagged** as under construction / not yet in service throughout.

## Tech

Pure HTML/CSS/JS in a single file (`index.html`). Fonts (Space Grotesk, IBM Plex Mono, Inter) load from Google Fonts via CDN — an internet connection is required to render the intended typography, but the page still works without it (falls back to system fonts).

No dependencies, no package manager, no build process.

---

## Deploying

Since this is a static file, any static host works. A few options:

### GitHub Pages (this repo)
1. Push this repo to GitHub with `index.html` at the root.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`.
4. Save — your site will be live at `https://<your-username>.github.io/<repo-name>/`.

### Netlify Drop
Drag the `index.html` file onto [app.netlify.com/drop](https://app.netlify.com/drop) for an instant live URL — no account required.

### Vercel / Cloudflare Pages
Connect this repo through either dashboard and deploy with default static-site settings — no build command needed.

---

## Updating fare data

All station names and fares live in two JS arrays near the top of the `<script>` block in `index.html`:

```js
const stations = [ "উত্তরা উত্তর", "উত্তরা সেন্টার", ... ]; // Bangla station names
const fares = [ [0,20,20,...], [20,0,20,...], ... ]; // symmetric matrix, Taka
```

Edit these arrays directly to update fares, station names, or add/remove stations — the calculator, matrix, and route diagram all read from the same data, so nothing else needs to change.

---

## Credits

Fare data and service-hour figures are based on the DMTCL (Dhaka Mass Transit Company Ltd.) published MRT Line-6 information, including the [official DMTCL schedule page](https://dmtcl.gov.bd/pages/static-pages/6922df5f933eb65569e218ed). Schedules and fares are subject to change — always confirm on the official site before travelling.

Developed by **[Md Khalid Sakib](https://www.linkedin.com/in/mdkhalidsakib)**.

## License

Free to use and adapt. No warranty — always verify fares and schedules against official DMTCL sources before relying on them for travel.
