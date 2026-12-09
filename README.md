# 22 Yards Live

A responsive cricket hub for live match coverage, upcoming fixtures, scorecards, news and tournament information.

## Stack
- Static HTML, CSS and JavaScript
- No build step required
- Deployable on Cloudflare Pages free plan

## Local preview
Open `index.html` in a browser.

## Deploy to Cloudflare Pages
1. Sign in to Cloudflare.
2. Go to **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Select `Yards22-dot/22-yards-live`.
4. Framework preset: **None**.
5. Build command: leave blank.
6. Build output directory: `/`.
7. Deploy.

## Data integrations
The initial homepage intentionally uses honest empty states instead of fabricated live scores or fixtures. Connect a licensed cricket data provider before publishing live match data. Video embeds should only use streams you own or are authorized to distribute.

## Project structure
- `index.html` — responsive homepage and styles
- `README.md` — setup and Cloudflare Pages deployment guide
