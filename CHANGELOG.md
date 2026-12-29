# Changelog

The server runs at `https://myproduct.guru/mcp`; this file records changes to the tools it exposes.

## 2026-12-29 (extension and plugin 1.3.4)

- New tool `eco_label`: checks whether a product is listed in the EU Ecolabel catalogue of the European Commission,
  by barcode or by name. A name returns entries to compare, never a "yes".

## 2026-12-27 (extension and plugin 1.3.3)

- New tool `energy_label`: EU energy label data for a brand and model code, from a copy of the European Commission's
  EPREL register, with a link to the official page.

## 2026-12-26 (extension and plugin 1.3.2)

- New tool `manual_lookup`: links the maker's own manual or support page for an appliance model.
- Texts shortened. The answers contain no affiliate links.

## 2026-12-22 (extension and plugin 1.3.1)

- Google Antigravity plugin added (`plugin.json`, `mcp_config.json`) with the `product-recall-check` skill.
- Publisher is now CEA Product Guru s.r.o. The tools and the server address are unchanged.

## 2026-12-16 (extension and plugin 1.3.0)

- New tool `car_code`: general information on generic OBD-II trouble codes and dashboard warning lights, in
  ProductGuru's own words. It does not judge whether a car can be driven; red or flashing lights and described
  danger symptoms get a stop-and-get-help answer first.
- `repair_help` covers more appliances (washers, dishwashers, dryers, ovens, cooktops, fridges, microwaves, combi boilers, heat pumps and robot vacuums)
  and more brands, with steps, safe checks and when to call a technician.
- Links in most answers: `url` (the matching public page on myproduct.guru) and, where one exists,
  `official_source_url` (the issuing authority's or the maker's own page). A stop-and-get-help `car_code`
  answer carries no link. Our page links carry
  `utm_source=productguru_mcp` so visits from assistants can be counted; no personal data is attached.
- Documentation updated to eight tools.

## 2026-12-13 (extension and plugin 1.2.0)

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
