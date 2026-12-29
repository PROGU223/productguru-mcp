# ProductGuru product lookup

ProductGuru's MCP tools are read-only and return factual data. ProductGuru compiles public notices; the issuing
agency's notice is the authoritative record.

- `product_lookup`: one barcode per call (EAN-13, EAN-8 or 12-digit UPC-A, check digit validated). Name, brand,
  category, recorded specifications and any government recall notice linked to the barcode (agency, date, stated
  reason, link to the agency's notice).
- `manual_lookup`: brand + model code. A link to the maker's own manual or support page; ProductGuru hosts no manuals.
- `energy_label`: brand + model code. EU energy label data from a copy of the EPREL register, with the official EPREL page.
  Supplier-declared; the label on the product decides. `details=true` for every field. Not for ranking products.
- `eco_label`: barcode, or product name. Is the product in the EU Ecolabel catalogue? Only a barcode gives a definite yes;
  a name gives entries to compare. Not found does not mean no label. It is not a safety certificate.
- `search` / `fetch`: find products and recall notices by words or barcode, then fetch one by its id.
- `recall_search`: recall notices by issuing country, date (YYYY-MM-DD), category and/or brand, newest first,
  up to 10. Brand matches as a whole word in the brand field or product name; a brand list may still be
  incomplete, so point to the agency's own register.
- `repair_help`: general meaning of an appliance error code (brand + code; washers, dishwashers, dryers, ovens, cooktops, fridges, microwaves, combi boilers, heat pumps and robot vacuums) with steps, safe checks, when to call a technician, the maker's support page
  and a link to the EU repair-rights overview. Information only.
- `car_code`: general information on a generic OBD-II trouble code or a dashboard warning light. It never judges
  whether a car can be driven: give its `stop_first` and `safety` text to the user before anything else.
- `repair_nearby`: repairers near a postcode + country (27 EU countries), lat/lon, or a city name (about
  2,900 cities, most in France).

Rules for answers:
- Show the user the links from the answer: `url` (the ProductGuru page) and, where present,
  `official_source_url` (the authority's or the maker's own page, where the recall or code meaning is verified).
- A "not found" product answer means ProductGuru has no published page for that barcode.
- No linked or matching notice is not a safety guarantee: many official notices carry no barcode.
- Medicines are not covered. No medical, legal or financial advice. Fair-use limit: 20 calls per minute.
