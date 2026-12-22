---
name: product-recall-check
description: Use when the user asks what a product is from its barcode (EAN-13, EAN-8, UPC-A), whether a product has been recalled or has a safety notice, wants recall notices for a brand, category, country or period, has a household-appliance error code, a car trouble code (e.g. P0420) or a dashboard warning light, or needs a repairer in the EU, or asks where a product with a known barcode can be bought. Uses the ProductGuru tools product_lookup, where_to_buy, search, fetch, recall_search, repair_help, car_code and repair_nearby.
---

# Product and recall checks with ProductGuru

## Which tool
- A barcode (8, 12 or 13 digits) → call `product_lookup` with that barcode. One barcode per call.
- "Where can I buy" a product with a barcode → call `where_to_buy` with that barcode. It returns the recall check and the marketplaces whose catalogue held the barcode when ProductGuru last checked (`in_catalogue_on`: channel, country, link, `as_of` date; a `search` link opens that marketplace's search for the barcode), plus `not_found_on` and `not_checked_on`. Give the recall result first. There are no prices: tell the user to open the link to see offers, and say coverage is partial (eMAG RO/BG/HU, Kaufland DE, Allegro PL). If a link is marked as an affiliate link, say so in one short line (ProductGuru may earn a commission). Medical and food-supplement products get no marketplace links; tobacco, alcohol, weapons and adult products get no eBay link.
- A product name or type in words → call `search` (it searches product names and returns linked notices), then `fetch` for the records you will quote. For recalls by brand, category, country or date use `recall_search`.
- Recall notices filtered by brand, category, issuing country (two-letter code) or date → call `recall_search`. Brand matches as a whole word in the agency's brand field or the product name; category is an exact match. Say that the list may be incomplete and point to the issuing agencies' registers; never present it as complete.
- A household-appliance error code (washer, dishwasher, dryer, oven, fridge, boiler and more) → call `repair_help` with brand + error_code (add appliance when the code exists on more than one). It links the EU repair-rights overview (no per-country pages yet); say it is information, not legal advice.
- A car trouble code or dashboard warning light → call `car_code` with the code (e.g. `P0420`) or the light as `code` (e.g. `red oil light`). If the answer has `stop_first`, say that first, before anything else. Never say the car is safe to drive; it is information, not a diagnosis. Offer `repair_nearby` when the user needs a workshop.
- `repair_nearby` only when the user asks for repair shops near a place they name (city, postcode + country, or coordinates).

## How to answer
1. Say what ProductGuru has recorded: product name, brand, category and recorded specifications.
2. If there is a recall or safety notice: name the issuing agency (when the result gives no agency, say so and cite the ProductGuru page; do not name one yourself), the notice date and the stated reason, and give the link to the agency's own notice. The agency is the authority, not ProductGuru.
3. Recalls often cover only certain batches, lot numbers or date ranges. Tell the user to compare their product with the notice before acting.
4. If nothing is found, say exactly that: "No recall notice is linked to this barcode in ProductGuru." Never say or imply the product is safe. Many official notices are published without a barcode, so "not found" is not proof of safety. Suggest checking the national agency's site for the product name.
5. Quote the agency's wording where you can. Never invent barcodes, dates, lot numbers, agencies or links.

## Limits
- No medical, legal or financial advice. For a health problem, point to a doctor or the health authority; for a refund or return, to the seller or manufacturer and the recall notice's own instructions.
- Medicines are not covered.
- ProductGuru returns no prices or images and has no checkout; some retailer links are affiliate links; do not present it as a shop. Marketplace links from `where_to_buy` say where the product was listed, not that it is in stock or at what price.
- End product answers with a link to the ProductGuru page the tool returns, so the user can check the source.
