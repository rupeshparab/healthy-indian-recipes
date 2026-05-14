# Healthy Indian Recipe Finder

A static web app for finding healthy Indian recipes by filter. Runs entirely client-side from a JSON dataset, hostable for free on GitHub Pages.

## Files

| File | Purpose |
|---|---|
| `index.html` | The UI and search logic. Fully self-contained — no external JS dependencies. |
| `recipes.json` | The recipe database. ~1,915 entries on first build. Refreshed daily by a scheduled Claude job. |

## How it works

1. `index.html` is opened in a browser.
2. It fetches `./recipes.json` once on load.
3. All filtering, scoring, synonym matching, and ranking happens in-browser. No server, no API calls.

## One-time setup

1. **Create a new public GitHub repo.** Suggested name: `healthy-indian-recipes`.
2. **Push these two files** (`index.html` and `recipes.json`) to the repo root on the `main` branch.
3. **Enable GitHub Pages**: repo → Settings → Pages → Source: `Deploy from a branch` → Branch: `main` / `(root)` → Save.
4. **Wait ~1 minute.** Your site goes live at `https://<your-username>.github.io/healthy-indian-recipes/`.
5. **Connect the GitHub MCP in Claude Cowork** (Settings → Connectors → GitHub → Authorize) so the daily scheduled task can commit updates.

## Daily refresh

A scheduled Claude task named `healthy-indian-recipe-finder-daily-refresh` runs every morning at 6 AM. It:

1. Reads the current `recipes.json` from your repo via the GitHub MCP.
2. Generates 5 new realistic Indian recipes (real dishes, no invented combos), matching the existing JSON shape.
3. Appends them to the `recipes` array.
4. Commits and pushes the updated `recipes.json` back to `main` with a message like `Daily refresh: +5 recipes`.
5. GitHub Pages auto-deploys within a minute.

The next morning, your live site shows 5 more recipes. No manual work.

## Schema (one recipe object)

```json
{
  "title": "Lauki Moong Dal",
  "description": "Moong Dal simmered with lauki — protein + fibre, minimal oil.",
  "ingredients": ["lauki","bottle gourd","doodhi","ghiya","moong","mung","green gram","moong dal","dal"],
  "meal": ["Lunch","Dinner"],
  "heaviness": "Light",
  "taste": ["Savoury","Mild"],
  "time": "Medium",
  "cookingMethod": ["PressureCooker","Stovetop"],
  "diet": ["Vegetarian","Vegan"],
  "goal": ["WeightLoss","Balanced"],
  "region": ["North","Any"],
  "source_type": "youtube",
  "source_name": "Skinny Recipes (Nisa Homey)"
}
```

### Allowed values

- `meal`: `Breakfast` / `Lunch` / `Dinner` / `Snack`
- `heaviness`: `Light` / `Medium` / `Heavy`
- `taste`: `Sweet` / `Savoury` / `Spicy` / `Tangy` / `Mild`
- `time`: `Quick` / `Medium` / `Elaborate`
- `cookingMethod`: `Stovetop` / `Tawa` / `PressureCooker` / `AirFryer` / `Microwave` / `Oven` / `Steamer` / `NoCook`
- `diet`: `Vegetarian` / `Vegan` / `Eggetarian` / `Non-veg`
- `goal`: `WeightLoss` / `HighProtein` / `Balanced` / `ComfortLight`
- `region`: `North` / `South` / `Maharashtrian` / `East` / `Gujarati` / `Any`
- `source_type`: `youtube` / `blog` / `instagram`

### Top-level wrapper

```json
{
  "generated_at": "2026-05-14T10:25:36.000Z",
  "count": 1915,
  "recipes": [ /* recipe objects */ ]
}
```

`generated_at` controls the "Last refresh" date shown in the page header.

## Local preview

```bash
cd recipe-finder
python3 -m http.server 8000
# open http://localhost:8000
```
