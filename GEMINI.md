# ProductGuru product lookup

ProductGuru's MCP tools are read-only and return factual data. ProductGuru compiles public notices; the issuing
agency's notice is the authoritative record.

- `product_lookup`: one barcode per call (EAN-13, EAN-8 or 12-digit UPC-A, check digit validated). Name, brand,
  category, recorded specifications and any government recall notice linked to the barcode (agency, date, stated
  reason, link to the agency's notice).
- `where_to_buy`: one barcode per call. The recall check plus the marketplaces whose catalogue held the barcode
  when ProductGuru last checked (`in_catalogue_on`: channel, country, link, `as_of` date; a `search` link opens
  that marketplace's search for the barcode), and `not_found_on` / `not_checked_on`. Coverage: eMAG RO/BG/HU,
  Kaufland DE, Allegro PL. No prices: the user opens the link to see offers. Give the recall result first.
  Medical and food-supplement products get no marketplace links.
- `search` / `fetch`: find products and recall notices by words or barcode, then fetch one by its id.
- `recall_search`: recall notices by issuing country, date (YYYY-MM-DD), category and/or brand, newest first,
  up to 10. Brand matches as a whole word in the brand field or product name; a brand list may still be
  incomplete, so point to the agency's own register.
- `repair_help`: meaning of a washing-machine or dishwasher error code (brand + code; 30 codes, 8 brands) with
  the checks the maker publishes and a link to the EU repair-rights overview. Information only.
- `repair_nearby`: repairers near a postcode + country (27 EU countries), lat/lon, or a city name (about
  2,900 cities, most in France).

Rules for answers:
- A "not found" product answer means ProductGuru has no published page for that barcode.
- No linked or matching notice is not a safety guarantee: many official notices carry no barcode.
- Medicines are not covered. No medical, legal or financial advice. Fair-use limit: 20 calls per minute.
