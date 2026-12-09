# Changelog

The server runs at `https://myproduct.guru/mcp`; this file records changes to the tools it exposes.

## 2026-12-09 (registry version 1.0.3)

- New tool `recall_search`: official recall notices filtered by issuing country, publication date, product
  category and/or brand (exact match on the agency's own fields), newest first, up to 10 per call, each with the
  agency, date, short summary and the agency's own notice link.
- New tool `repair_help`: meaning of 30 common washing-machine and dishwasher error codes from 8 brands, with
  the checks the maker publishes and official sources; with `country`, a link to the EU repair-rights overview.
- `repair_nearby` now also accepts a city name (`city`; about 2,900 cities, most in France) and plain words for the repair type (e.g. "washing
  machine", "e-bike"), and returns the matching ProductGuru city page and any official repair bonus scheme open
  today.
- Documentation: the README now lists all six tools (`product_lookup`, `search`, `fetch`, `recall_search`,
  `repair_help`, `repair_nearby`).

## Earlier

- `search` and `fetch` (products and recall notices by words or barcode) and `repair_nearby` (repairers in the
  27 EU countries).
- `product_lookup`: one barcode per call, product facts and linked recall notices.
