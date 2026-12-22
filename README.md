# Kitchen Prep Builder

Camp kitchen prep sheets, on-hand inventory and a guest menu for Crowders Ridge, Crowders Springs and South Mountain.

- Prep tool: https://crowders-camps.github.io/kitchen-prep/
- Preview of the next version: https://crowders-camps.github.io/kitchen-prep/preview/
- Guest menu: https://crowders-camps.github.io/kitchen-prep/menu/
- How to use it and keep it running: [docs/handbook.md](docs/handbook.md)
- Notes for code changes: [CLAUDE.md](CLAUDE.md)

## What it does

- **Prep sheets.** Build each meal from the index or a meal template, then export a day or week PDF. Kitchen view is a read-only screen version.
- **Meal counts.** Campers fill in per meal from the public Master Calendar. Staff are typed by hand. A number typed on a meal wins.
- **Flavors.** Set flavor percents on an index item and each menu line shows cases per flavor.
- **Inventory.** On-hand counts by campus and storage location, with a log of completed counts. Type the numbers or use Voice count.
- **Guest menu.** Shows items, allergens, diet and meal times only.
- **Home screen app.** Opens full screen from a phone's home screen. It still needs signal; there is no offline mode.

Prep = ROUNDUP(meal campers ÷ servings per case). Send to Springs = ROUNDUP(Springs total ÷ servings per case). Items with no servings per case print as AS NEEDED.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The live prep tool, one self-contained file |
| `preview/index.html` | The next version, for review before it replaces `index.html` |
| `menu/index.html`, `menu/assets/` | Guest menu, plus the fonts, logos and texture both pages use |
| `manifest.webmanifest`, `icons/` | Home screen app name, colours and icons |
| `worker/worker.js`, `wrangler.jsonc` | The save relay (Cloudflare Worker) and its settings |
| `docs/handbook.md` | Daily use, upkeep and troubleshooting |
| `data/live.json` on branch `live-data` | Every pushed version, one commit per push. Never edit by hand |

## Shared live version

Anyone with the site link can edit. Edits stay on that person's device until they press **Push live** (or turn on **Publish as I edit**). Every push is a commit on the `live-data` branch, and **Version history** can load any earlier version so it can be pushed back.

This repo is public, and the name typed on a push is saved in it. Use a first name and last initial, never a full name.

## Links to a specific view

Add tokens after `#`, separated by dots:

- Day: `mon` … `sun`, `today`, or `index`
- Campus: `ridge`, `springs`, `sm` (South Mountain)
- Meals: `breakfast`, `lunch`, `dinner` (any combination)
- `view` for the read-only kitchen view
- `inventory` with a campus for Inventory, such as `#inventory.springs`

Example: `…/kitchen-prep/#today.sm.lunch.view`

Guest menu options: `?camp=ridge`, `?camp=springs` or `?camp=south-mountain`, and `?date=2026-11-14`.

## Making changes

1. Change `preview/index.html` on a branch and open a pull request.
2. After it merges, check the preview page.
3. Once the owner approves, copy it over `index.html` in a second pull request.

A red "Workers Builds" check is expected on every branch except `main`.
