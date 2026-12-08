# Static Casino Games — deployment copy

Production-ready, lightweight, single-page static casino + puzzle site.
Play-money only: no real money, no deposits, no withdrawals, no accounts,
no backend, no build step.

- **File:** `index.html` — one self-contained file, 371,054 bytes, vanilla
  HTML/CSS/JS only, zero external resources (no CDN, no external images;
  graphics are inline SVG/CSS).
- **Live site:** https://static-casino-games.pages.dev/ (Cloudflare Pages,
  primary; canonical URL). Mirror: https://vip-4.github.io/static-casino-games/
- **Source mirrors:** https://gitee.com/vip882/static-casino-games and
  https://atomgit.com/zzw1208/static-casino-games

## Games (20 total)

**Casino — 12 games, shared 1,000-chip balance** (`localStorage`, reset button
included). Slots, Blackjack (dealer stands on 17, blackjack pays 3:2),
European Roulette (single zero), Baccarat (Punto Banco), Craps (Pass Line +
Field), Video Poker (9/6 Jacks or Better), Bingo (75-ball), Sic Bo, Keno,
Mines, Plinko, Texas Hold'em vs 3 bots (no-limit, blinds 5/10, no rake).
18+ notice and responsible-gaming section included.

**Puzzle Zone — 8 games, no chips, balance untouched:** Minesweeper
(Beginner / Intermediate / Expert), 2048, Sudoku (4 difficulties, unique
solution), Solitaire (Klondike, Draw 1/3), Sokoban (10 levels), Snake,
Chess vs computer (easy / medium), Crossword.

## SEO / GEO

Semantic HTML, unique h1, complete meta (title, description, keywords,
Open Graph, Twitter Card), canonical
`https://static-casino-games.pages.dev/`, robots, JSON-LD (WebSite +
20 × VideoGame + FAQPage), visible rules / payout tables / odds comparison /
FAQ for crawler indexing and AI-summary citation. `og:image` is absent by
design (zero external assets) — add one on a real domain if social previews
matter.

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

Local Playwright probes, desktop 1280×800 and mobile 390×844, zero console
errors and zero horizontal overflow throughout: 26/26 for the 7-game build,
34/34 for the 11-game build (plus statistical probes for Sic Bo, Mines, Keno,
Plinko), Hold'em evaluator 28/28 unit tests + 100-hand pot-conservation probe,
90/90 for the Puzzle Zone (Minesweeper / 2048 / Sudoku), 68/68 for the five
later puzzle games (Solitaire / Sokoban / Snake / Chess / Crossword). Puzzle
play leaves the 1,000-chip balance unchanged.

The 20-game build was deployed 2026-12-07 and verified live on all four
platforms with matching file content (371,054 bytes): Cloudflare Pages and
GitHub Pages serve the 20-game title, and the Gitee / AtomGit copies match.

## Sources / attribution

Original implementation, inspired by (not copied from):
- brianfertig/fertig-classic-games — fully static site, no server/database/build,
  ES modules + Phaser CDN, localStorage chip balance, 9 casino games
  (https://git.brianfertig.com/brianfertig/fertig-classic-games — GitHub fetch returned
  not-found at check time; its license was not directly confirmed in the retrieved
  snippets, so no code from it was reused).
- LucasHazardous/OpenSourceCasino (GPL-3.0) — browser casino, fake points, Slots /
  Roulette / Blackjack, balance in localStorage (https://github.com/LucasHazardous/OpenSourceCasino).
- SpecSierra/neon-casino (GPL-3.0) — Sailfish OS app, not a website; used as a
  math reference only for some paytables (Keno, Mines, Plinko, Sic Bo), no code copied.
- pokerth/pokerth (AGPL-3.0) — Texas Hold'em engine/bot logic used as reference
  only for the Hold'em game, no code copied.
- wangzifan396-wzf/mini-browser-games (MIT) — single-file HTML5 game collection,
  idea source for the later puzzle games, no code copied.

No API keys were used. No key is stored in any file here.
