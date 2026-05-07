# Kit Tray Calculator — 80 Acres Farms

Raw materials pull calculator for kit tray production crew.

Enter target ounces from Groloop → get cases + bags to pull from storage.

## Ingredients covered

| Kit | Ingredients |
|-----|-------------|
| Baja | Cheddar Jack, Tortilla Strips, Pepitas |
| Caesar | Parmesan, Croutons, Chickpeas |
| Eatalian | Italian Blend, Croutons, Olives (drained wt) |
| Gouda | Gouda, Pecans, Cran Apple Mix |

## Deploy

Hosted on Vercel — auto-deploys on push to `main`.

No backend or database required. All math runs client-side.

## Updating an ingredient

If a supplier changes, update the `ozPerBag` and/or `bagsPerCase` values in the `KITS` array inside `index.html`. All calculations update automatically.
