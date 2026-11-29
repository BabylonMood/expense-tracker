# Expense Tracker

[English](README.md) · [Español](README.es.md)

Trip expenses end up split between paper receipts, card statements and a phone note nobody updates. Expense Tracker gives each trip or stage one place to record spending and see totals and category rankings instantly. It is for travelers and small groups that need multi-currency control and optional sharing without setting up a backend. You enter expenses by hand or upload a screenshot for Tesseract.js OCR, review detected rows in a modal, and switch between multiple trackers with configurable exchange rates. The result is a single `index.html` using localStorage, optional JSONBin sync and JSON backup/import.

## Features

- **Multi-tracker** — several trackers in parallel, one active at a time.
- **Multi-currency** — BRL / ARS / USD with configurable rates and a main currency for the hero.
- **OCR** — upload a screenshot or photo of a statement; Tesseract.js detects rows, which you review and confirm before importing.
- **Hero** — total in the main currency, breakdown in other currencies and count of visited stops. The route summary and averages are no longer shown.
- **Itinerary** — route between destinations with total and per-leg kilometers, confirmed route and the list of places you already visited. The stop count includes every visited place, with or without coordinates; distances use only the ones that have them. New places are added from an expandable menu. The map is gone; coordinates are reused to calculate distances.
- **Dashboard** — filters by year, month, place, category, paid currency, note and order; totals in ARS/BRL/USD, per-day and per-month averages (counted expenses divided by the days actually traveled according to place dates, excluding general expenses and the categories marked as excluded in Settings), a chart by category, a spending ranking by place, and visual cards of where the money went by place and category that wrap without horizontal scrolling. Below the totals, two blocks show a daily spend and total: the first uses the block 1 exclusions and the trip total; the second also excludes the block 2 categories (Rolé and Cosas necesarias by default). The full history lives only in Expenses. Place and month dropdowns come from loaded data, and year/month/place filters also apply to the Expenses history.
- **Categories** — renaming a category also updates all saved expenses and average exclusions.
- **Settings** — opened from the ⚙ button at the top, outside the tabs. The categories excluded by each of the two average blocks are chosen here.
- **Look** — cream/burgundy/black/white palette, disruptive typography and hard borders and shadows for a trash-style UI.
- **Optional cloud** — JSONBin sync with your own Bin ID and API key. Without configuration, everything stays local.
- **Backup** — export and import all trackers as a single JSON file.

## Usage

Open `index.html` with a double click or serve it locally:

```bash
python3 -m http.server
# http://localhost:8000
```

1. Create a tracker and choose its main currency.
2. Add expenses manually or upload a screenshot for OCR. After adding an expense, the form keeps the chosen date so you can keep entering the same month.
3. Review the route and visited places in Itinerary, totals and history in Expenses, and totals, averages and filters in the Dashboard.
4. Adjust rates, currencies and categories from the ⚙ button; renaming a category updates past expenses.
5. Optionally configure JSONBin to sync, or download the JSON backup.

> OCR loads Tesseract.js from a CDN with Spanish and Portuguese languages, so the first run needs an internet connection.

[Leer en español](README.es.md)
