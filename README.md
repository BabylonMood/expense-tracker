# Expense Tracker

[English](README.md) · [Español](README.es.md)

Trip expenses end up split between paper receipts, card statements and a phone note nobody updates. Expense Tracker gives each trip or stage one place to record spending and see totals and category rankings instantly. It is for travelers and small groups that need multi-currency control and optional sharing without setting up a backend. You enter expenses by hand or upload a screenshot for Tesseract.js OCR, review detected rows in a modal, and switch between multiple trackers with configurable exchange rates. The result is a single `index.html` using localStorage, optional JSONBin sync and JSON backup/import.

## Features

- **Multi-tracker** — several trackers in parallel, one active at a time.
- **Multi-currency** — BRL / ARS / USD with configurable rates and a main currency for the hero.
- **OCR** — upload a screenshot or photo of a statement; Tesseract.js detects rows, which you review and confirm before importing.
- **Hero and ranking** — total in the main currency, breakdown by other currencies, entry count and category ranking.
- **Itinerary** — route between destinations with total and per-leg kilometers, confirmed route and all saved places. The map is gone; coordinates are reused to calculate distances.
- **Dashboard** — filters by year, month, place, category, paid currency, note and order; totals in ARS/BRL/USD, charts by category and place, place × category matrix and full expense detail. Place and month dropdowns come from loaded data, and filters also apply to the Expenses history.
- **Categories** — renaming a category also updates all saved expenses and average exclusions.
- **Settings** — opened from the ⚙ button at the top, outside the tabs.
- **Optional cloud** — JSONBin sync with your own Bin ID and API key. Without configuration, everything stays local.
- **Backup** — export and import all trackers as a single JSON file.

## Usage

Open `index.html` with a double click or serve it locally:

```bash
python3 -m http.server
# http://localhost:8000
```

1. Create a tracker and choose its main currency.
2. Add expenses manually or upload a screenshot for OCR.
3. Review the route in Itinerary, totals and rankings in Expenses, and filters in the Dashboard.
4. Adjust rates, currencies and categories from the ⚙ button; renaming a category updates past expenses.
5. Optionally configure JSONBin to sync, or download the JSON backup.

> OCR loads Tesseract.js from a CDN with Spanish and Portuguese languages, so the first run needs an internet connection.

[Leer en español](README.es.md)
