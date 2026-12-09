# ProductGuru product lookup

ProductGuru's MCP tools are read-only and return factual data. ProductGuru compiles public notices; the issuing
agency's notice is the authoritative record.

- `product_lookup`: one barcode per call (EAN-13, EAN-8 or 12-digit UPC-A, check digit validated). Name, brand,
  category, recorded specifications and any government recall notice linked to the barcode (agency, date, stated
  reason, link to the agency's notice).
- `search` / `fetch`: find products and recall notices by words or barcode, then fetch one by its id.
- `recall_search`: recall notices by issuing country, date (YYYY-MM-DD), category and/or brand, newest first,
  up to 10. Brand and category are exact matches on the agency's fields; many notices have no brand field, so
  a brand list is never complete; point to the agency's own register.
- `repair_help`: meaning of a washing-machine or dishwasher error code (brand + code; 30 codes, 8 brands) with
  the checks the maker publishes; with `country`, a link to the EU repair-rights overview. Information only.
- `repair_nearby`: repairers near a postcode + country (27 EU countries), lat/lon, or a city name (about
  2,900 cities, most in France).

Rules for answers:
- A "not found" product answer means ProductGuru has no published page for that barcode.
- No linked or matching notice is not a safety guarantee: many official notices carry no barcode.
- Medicines are not covered. No medical, legal or financial advice. Fair-use limit: 20 calls per minute.
