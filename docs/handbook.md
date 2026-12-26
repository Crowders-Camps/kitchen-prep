# Kitchen Prep Builder handbook

How to use the kitchen prep tool, keep it running and fix common problems. Updated Dec 26, 2026.

This copy is public. Account owners, access steps and key details stay in the owner's private handbook. Never add them here.

## How the pieces fit

- **Prep tool:** a page on GitHub Pages. Drafts are saved in each person's browser.
- **Save relay:** a Cloudflare Worker. Push live sends the draft here, and it is the only part that can write to GitHub.
- **Saved versions:** the `live-data` branch, file `data/live.json`, one commit per push.
- **Guest menu:** reads a trimmed feed from the relay with items, allergens, diet and meal times. Kitchen notes, counts and inventory are never in it.
- **Master Calendar:** the prep tool reads the public calendar file for meal counts. Read only.

Anyone with the prep tool link can view, edit and push live. There is no login. Version history is the safety net.

## Daily use

Edits stay a private draft on your device until you press **Push live**; then everyone, including the guest menu (within about a minute), sees them. Use the **Prep sheets / Inventory** switch at the top to change modes.

1. In the Headcount panel, type staff and gluten-free counts for each camp. With **Use Master Calendar meal counts** on, campers fill in per meal from the calendar. With it off, type campers here too.
2. Pick the week with Prev/Next week or Go to date, then a day tab.
3. For each meal, choose a **Menu template** to load its items, or add items from the index. Templates replace items only; campus, campers, times and notes stay.
4. Set the meal's campus (Ridge + Springs, Ridge, Springs or South Mountain), adjust campers if needed (a typed number wins over the calendar), and set each campus's time and notes.
5. Turn off meals that aren't served. Use **Copy to…** to repeat a meal on another date.
6. Press **Push live**, then **Export day PDF** or **Export week PDF** to print.

**Prep math:** prep = ROUNDUP(meal campers ÷ servings per case); To Springs = ROUNDUP(Springs total ÷ servings per case). Items with no servings per case print as AS NEEDED. Flavors: each flavor = ROUNDUP(meal campers × flavor % ÷ servings per case).

**Index tab:** edit any item's case count, unit, serving size, allergens, diet and **Flavors**, or retire/delete it. **Meal templates** sits next to Items: rename, reorder, add, duplicate or delete templates.

**Mistakes:** open **Version history**, load the last good version as a draft, check it, then Push live. Every push is kept.

**Bookmarks:** Copy link to this view saves the day, campus, meals and Kitchen view, e.g. `#today.sm.lunch.view`. Inventory links are `#inventory.ridge`, `#inventory.springs` and `#inventory.sm`.

### Add it to your home screen

The tool opens like an app, full screen, from a home screen icon. Drafts that haven't been pushed live stay on the device (and in the app or browser) where they were made, so Push live before switching.

- **iPhone (tested):** open the tool in Safari → Share → **Add to Home Screen** → Add.
- **Android (not tested on a phone yet):** open the tool in Chrome → three dots → **Add to Home screen** or **Install app** → Install.

There is no offline mode: the tool still needs signal to load and push.

### Inventory

Inventory uses the same index and the same live version as the prep sheets; it just shows each product's name and how much is on hand. Ridge, Springs and South Mountain each have their own storage locations and counts.

1. Press **Inventory**, then pick the campus.
2. Under **Storage locations**, tap a location to show only it, or **All**. **Edit locations** lets you add, rename, reorder or remove locations (removing one keeps its items and counts; they move to Not assigned).
3. Add items to a location with the box at the bottom of that location, or move any item with its **Location** menu. Items with no location yet are listed under **Not assigned**.
4. Type the amount on hand for each item, or tap **Voice count** and say it. Enter jumps to the next item. Blank means not counted; 0 means none on hand.
5. Press **Push live**, confirm your first name and last initial, and press **Push live & log**. That saves every count and adds an entry to the log. Pushing with nothing changed still logs a completed count.

**Suggested setup (in the preview until it is approved):** a campus with no items placed yet shows **Load suggested setup**. It adds six storage locations and places that campus's usual items in them. It fills in no counts and saves nothing until someone presses Push live. It is a starting point built from past order and prep sheets, so the kitchen lead should walk the shelves and fix it.

The left panel shows the campus's **last completed inventory** (when, by whom, how many items counted), the last count at the other two campuses, and the campus's inventory log. Counts carry over until someone changes them.

The inventory lists each product once: index rows that differ only by a day prefix ("(FRIDAY) BACON", "(MONDAY) BACON") are one item. Renaming an item in the index starts it fresh in inventory under its new name; retired items drop off the list.

If a menu push and an inventory count happen at the same time, the page combines them automatically. You only get the "newer live version" choice when two people changed the same thing, such as the same campus's counts.

Names in the log and on each pushed version are saved in the public repo's data, so use a first name and last initial, never a full name. The preview version shortens a full name for you.

### Voice count

Voice count shows on browsers with speech recognition. Tap it, then say the item and the number, such as "burgers four". Check the number on screen before you push. Speech becomes text through the browser, and nothing is pushed live by voice.

- **It needs signal.** In a walk-in with no signal, type the counts.
- **Android:** Chrome can send the same words more than once. The preview version filters the repeats.
- **iPhone:** use Safari first. Some iOS versions turn the mic on and never return words, and speech may not work from the home screen icon. The preview version says so after about 12 seconds of silence. This is an Apple bug, so the fix is to type the counts.
- **Turn it off on one device:** set `localStorage.kpVoice = '0'` in that browser.

## Maintaining it

Code changes go to `preview/` first, get checked, then are copied to the main `index.html`. Changes are made on a branch and merged with a pull request. GitHub publishes the site a few minutes after each merge to `main`; Cloudflare redeploys the relay from the same commit.

| Task | How |
| --- | --- |
| Change the prep tool | Edit `preview/index.html` on a branch, merge, review at /preview/, then copy it over `index.html` in a second pull request |
| Change the look | Styles follow the Crowders Camps Design System. Fonts and logos load from `/kitchen-prep/menu/assets/`; keep asset paths starting with `/kitchen-prep/` so they work from both the preview and the live page |
| Change the home screen app name, colours or icon | Edit `manifest.webmanifest` and the files in `icons/` (192, 512, maskable 512, Apple touch 180) |
| Change the guest menu | Edit `menu/index.html`; fonts and logos are in `menu/assets/` |
| Change the relay | Edit `worker/worker.js` (settings in `wrangler.jsonc`); check Cloudflare → kitchen-prep → Deployments for a green build |
| Allow a new site address (e.g. prep.crowderscamps.com) | Add it, comma-separated, to `ALLOWED_ORIGIN` in `wrangler.jsonc`, or saving from that address is refused |
| Relay didn't redeploy | Cloudflare → Deployments: if no build ran for the newest commit, push any small commit or click Retry |
| Red "Workers Builds" check on a pull request | Expected on any branch that isn't `main` (branch builds are off). The real build runs after the merge; that one must be green |

**Troubleshooting**

Start by opening the relay's `/live` address (https://kitchen-prep.nate-5ff.workers.dev/live). When GitHub refuses the relay, the `detail` line gives GitHub's own reason and the rate-limit numbers.

- **Tool says "Nothing has been pushed live yet" even though versions exist:** the page couldn't load the live version from the relay. The data is still safe in the `live-data` branch. Check `/live` for the reason. Don't re-enter menus; fix the relay and reload.
- **Push live fails or saves stop:** the relay lost its GitHub access, or a GitHub policy is blocking it. Pages can still load while saves are broken, because the repo is public. Send the `detail` text to the owner, who has the private access notes.
- **Guest menu says "Menu unavailable":** open the relay's `/public` address; a 502 means the relay can't reach GitHub (check `/live` for the reason), a 404 means the relay is on an old version.
- **"Could not load the Master Calendar":** the public calendar file didn't load, so typed counts are used. Check https://crowders-camps.github.io/crowders-calendar/data.js opens.
- **Meal campers look low:** check the staff counts in the Headcount panel; staff are typed by hand and added on top of the calendar's group count.
- **Meal campers look high vs one group's CampWise count:** meals default to Ridge + Springs, so the count adds both camps' groups plus both camps' staff. Read the split in the header, or set the meal's Campus to one camp.
- **Someone's changes vanished:** two people edited the same thing at once and one chose Push mine anyway. Recover it from Version history.
- **Staff see an old screen:** reload the page; the site caches for a few minutes after a deploy.
- **A device shows old "unpublished changes" after an outage:** choose Discard changes to load the live version, unless the changes are ones you meant to keep.

To open the guest menu on one camp, add `&camp=ridge`, `&camp=springs` or `&camp=south-mountain` to the iframe address on Squarespace.

## Allergens and diet

Allergen and diet marks are food safety information. Have a certified kitchen lead check any change to them before it is pushed live. The guest menu always keeps its peanut, tree nut, shellfish and seafood free statement.
