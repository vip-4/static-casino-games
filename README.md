# Static Casino Games — deployment copy

Production-ready, lightweight, single-page static casino site. Play-money only:
no real money, no deposits, no withdrawals, no accounts, no backend, no build step.

- **File:** `index.html` — one self-contained file, 64 KB, vanilla HTML/CSS/JS only,
  zero external resources (no CDN, no external images; graphics are inline SVG/CSS).
- **Games:** Slots, Blackjack (Hit / Stand / Double, dealer stands on 17, blackjack pays 3:2),
  European Roulette (single zero, red/black, odd/even, high/low 1:1, single number 35:1).
- **Chips:** 1,000 virtual chips on first visit, stored in `localStorage`, shared across
  all three games, with a two-step-confirm reset button. 18+ notice and responsible-gaming
  section included.

## Before deploying — one required edit

Replace the placeholder domain in `index.html` with your real domain in these places:

- `<link rel="canonical" href="https://static-casino-games.example.com/">`
- `og:url` in the Open Graph tags
- the `url` fields inside the JSON-LD (`WebSite`, `WebPage`, `VideoGame`)

Search the file for `static-casino-games.example.com` and replace every occurrence.
Optionally add an absolute `og:image` URL — none is bundled, by design, so the page
has zero external assets.

## Deploy in 3 steps

### GitHub Pages
1. Create a repo, upload `index.html` to the repo root (or a `docs/` folder).
2. Repo → Settings → Pages → Source: Deploy from a branch → select `main` (and `/docs` if used).
3. Open the published `https://<username>.github.io/<repo>/` URL and check the games load.

### Netlify
1. Drag the folder containing `index.html` onto Netlify Drop (app.netlify.com/drop),
   or connect the repo and set the publish directory to the folder with `index.html`.
2. No build command is needed (leave it blank); publish directory is the folder itself.
3. Open the assigned `https://<site>.netlify.app/` URL and verify.

### Cloudflare Pages
1. Dashboard → Workers & Pages → Create → Pages → Upload assets (or connect the repo).
2. Upload the folder with `index.html`; no build command, no output directory change.
3. Open the assigned `https://<project>.pages.dev/` URL and verify.

## Verification performed (2026-12-08)

Automated audit of the built page passed: zero console errors, zero broken resources,
zero horizontal overflow on mobile, no unreachable controls, no security findings.
Probe-driven play: Slots spin settled a balance change 1,000 → 1,025 (pair pays 50, bet 25);
Blackjack dealt correctly (player 13, Hit/Stand/Double enabled, Deal/bet disabled during a hand)
and settled on Stand; Roulette settled “31 black, red bet lost 25, balance 975”, consistent
with the previous rounds; reset (double-confirm) restored 1,000 chips. Desktop and mobile
layouts were visually checked.

Meta check on this file (grep, 2026-12-08): title, description, keywords, Open Graph
(type/site_name/title/description/url/locale), Twitter Card, canonical, robots, viewport,
theme-color all present; JSON-LD contains WebSite + 3 × VideoGame + FAQPage. `og:image` is
absent by design (zero external assets) — add one on a real domain if social previews matter.

## Sources / attribution

Original implementation, inspired by (not copied from):
- brianfertig/fertig-classic-games — fully static site, no server/database/build,
  ES modules + Phaser CDN, localStorage chip balance, 9 casino games
  (https://git.brianfertig.com/brianfertig/fertig-classic-games — GitHub fetch returned
  not-found at check time; its license was not directly confirmed in the retrieved
  snippets, so no code from it was reused).
- LucasHazardous/OpenSourceCasino (GPL-3.0) — browser casino, fake points, Slots /
  Roulette / Blackjack, balance in localStorage (https://github.com/LucasHazardous/OpenSourceCasino).
- OpenVibe Casino (AGPL-3.0) — five engines, 18+ gate, play chips worth nothing, but
  requires Node/Postgres, so not suitable for a purely static deploy.

No API keys were used. No key is stored in any file here.
