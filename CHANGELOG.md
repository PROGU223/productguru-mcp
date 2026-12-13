# Changelog

The server runs at `https://myproduct.guru/mcp`; this file records changes to the tools it exposes.

## 2026-12-13 (extension and plugin 1.2.0)

- New tool `where_to_buy`: for one barcode, the recall check plus the marketplaces whose catalogue held the
  barcode when ProductGuru last checked (eMAG RO/BG/HU, Kaufland DE, Allegro PL), each with a link and the date of
  the check, and the marketplaces where it was not found or not checked. No prices. Medical and food-supplement
  products get no marketplace links.
- Gemini extension, Cursor plugin manifest and README updated to seven tools.

## 2026-12-09 (registry version 1.0.3)

- New tool `recall_search`: official recall notices filtered by issuing country, publication date, product
  category and/or brand (whole word in the agency's brand field or the product name), newest first, up to 10 per
  call, each with the issuing authority where the result states it, date, short summary and the notice link where available.
- New tool `repair_help`: meaning of 30 common washing-machine and dishwasher error codes from 8 brands, with
  the checks the maker publishes and official sources, and a link to the EU repair-rights overview.
- `repair_nearby` now also accepts a city name (`city`; about 2,900 cities, most in France) and plain words for the repair type (e.g. "washing
  machine", "e-bike"), and returns the matching ProductGuru city page and any official repair bonus scheme open
  today.
- Documentation: the README now lists all six tools (`product_lookup`, `search`, `fetch`, `recall_search`,
  `repair_help`, `repair_nearby`).

## Earlier

- `search` and `fetch` (products and recall notices by words or barcode) and `repair_nearby` (repairers in the
  27 EU countries).
- `product_lookup`: one barcode per call, product facts and linked recall notices.
