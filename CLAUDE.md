# Kitchen Prep Builder — notes for Claude

Crowders Camps' kitchen prep sheet tool and guest-facing menu. Static pages on GitHub Pages, saved data in this repo, a Cloudflare Worker in between. No build step.

## Layout
- `index.html` — the live prep tool (crowders-camps.github.io/kitchen-prep/). One self-contained file: HTML, CSS, JS.
- `preview/index.html` — next version of the prep tool. Change this first; copy over `index.html` only after the owner approves.
- `manifest.webmanifest` + `icons/` — home screen app name, colours and icons (192, 512, maskable 512, Apple touch 180). No service worker: the tool has no offline mode.
- `menu/index.html` — guest menu (Crowders Camps design system), embedded on Squarespace via iframe. Reads the relay's `/public` feed, falls back to `/live`.
- `worker/worker.js` + `wrangler.jsonc` — the save relay (Cloudflare Worker `kitchen-prep`, https://kitchen-prep.nate-5ff.workers.dev). Cloudflare builds it from `main`.
- `docs/handbook.md` — public handbook: daily use, upkeep, troubleshooting. Update it with any change to how the tool works. Account owners, access steps and key details stay in the owner's private copy, never here.
- Branch `live-data`, file `data/live.json` — every Push live is a commit here. Never edit by hand; use the site's Version history to roll back.

## Look and assets
- The prep tool follows the Crowders Camps Design System (parent brand): Aftika Soft, cream page, white cards, gradient header, camp colours (Ridge yellow, Springs lake blue, South Mountain green). Bright 500 fills carry ink text; dark action fills carry white text; text meets 4.5:1.
- Dark mode follows the device (`prefers-color-scheme`, with the `data-theme` override). Dark coral text is `#F07A62` so it passes contrast on dark cards.
- Fonts, logo and topo texture load from `/kitchen-prep/menu/assets/`. Keep asset paths absolute (`/kitchen-prep/...`) so the same file works from `/preview/` and the live page.
- The printed PDFs (jsPDF) are not brand-styled; leave them plain.

## Working on it
- Make changes on a branch and open a pull request; the owner merges. The Cloudflare "Workers Builds" check fails instantly on every branch except `main` (branch builds are off). It runs for real after the merge.
- Voice count for inventory is live for everyone (Nate, Dec 4 2026) on browsers with speech recognition. A device can turn it off with `localStorage.kpVoice = '0'`. The `voice` link hash still works. Speech becomes text in the browser; nothing is pushed live by voice.
- Voice quirks: Android Chrome marks half-heard words as final with confidence 0 and repeats finals; iOS can open the mic and never return words (WebKit bug 321436). `preview/index.html` handles both (`V_ANDROID`, `V_QUIET_MS`, `voiceFlush`). Not tested on real phones yet.
- Inventory starter (`INV_STARTER`, preview only until approved): suggested locations and items for Springs and South Mountain, offered only while no item at that campus has a location. No counts, draft only. Items are matched by inventory key, so renaming an index item means updating the list.
- When GitHub refuses the relay, the relay's error `detail` carries GitHub's message and rate-limit numbers. The relay's token never expires, which only works while the GitHub enterprise allows tokens with no expiry.

## Data model (live.json `state`)
- `catalog` — the index: `{id, cbi, name, spc (servings per case), unit CS|PAN, size, meal, al[egg,dairy,gluten,sesame,soy], veg, vegan, retired, fl}`. `fl` (optional) = flavors `[{n, p (percent)}]`, set in the Index; every menu line using that item shows them. Each flavor = ROUNDUP(meal campers × p% ÷ spc).
- `menus` — keyed `"YYYY-MM-DD MEAL"`; lines `{ref (catalog id|null), name, note, gf (allergy prep), ov (prep override, e.g. AS NEEDED)}`.
- `serve`, `loc`, `mealCount`, `off`, `mt` — per-meal campus, kitchen, camper override, off switch, per-campus `{time, note}`.
- `counts` — rg/rs (Ridge campers/staff), sg/ss (Springs), mg/ms (South Mountain), gfr/gfs/gfm.
- `templates` — meal templates `{id, name, meal, lines}`; absent until first edited (page falls back to `STARTER_TEMPLATES`).
- `inv` — Inventory mode; absent until first edited. `c.RIDGE|SPRINGS|SM = {locs:[{id,name,items:[key]}], stock:{key:number}}`, one independent set per campus. `log:[{at, by, c, n (items counted), of (items listed), ch (counts changed)}]`, capped at 400. An item `key` is the index name without its day prefix, uppercased (`(FRIDAY) BACON` → `BACON`), so duplicate index rows count as one product. Every Push live from inventory mode adds a log entry for the campus shown. Never sent to the guest `/public` feed.
- Pushing: when a newer live version arrives, the page merges it with unpublished changes if they touch different parts (each top-level field, each campus's inventory; logs are combined). Only overlapping edits show the conflict choice.

## Master Calendar meal counts
- The page reads `/crowders-calendar/data.js` (public calendar on the same site, refreshed each morning by the CampWise sync in natecrowders/events-db). Read only.
- Meal campers = that meal's confirmed group count (`g:'meal'`, no `p` flag, event not pending) + the Headcount panel's staff, per campus. Staff are always typed by hand, never from CampWise (Nate, Dec 4 2026).
- A camper number typed on a meal (`mealCount`) wins. GF stays typed. Per-device switch `PREF.cal`; if the file can't load, typed counts are used.

## Rules that must not change
- Prep = ROUNDUP(meal campers ÷ servings per case); To Springs = ROUNDUP(Springs total ÷ servings per case). No servings = AS NEEDED.
- The guest menu shows only items, allergens/diet and meal times — never kitchen notes or counts.
- No camper or staff personal information anywhere in this repo (it is public).
- Kitchens are peanut, tree nut, shellfish and seafood free; that statement stays on the guest menu.

## Testing
Open the page with Playwright, routing `https://kitchen-prep.nate-5ff.workers.dev/**` to a fake relay that serves a copy of `live.json`, so tests never push to the real live version.
