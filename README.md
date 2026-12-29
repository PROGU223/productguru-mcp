# ProductGuru MCP server: product lookup by barcode

[![mcptry](https://mcptry.com/badge/guru.myproduct/product-lookup)](https://mcptry.com/servers/guru.myproduct/product-lookup)

A public, read-only MCP server at `https://myproduct.guru/mcp` (Streamable HTTP, no account, no API key).
This repository holds its client configuration: a [Gemini CLI](https://github.com/google-gemini/gemini-cli)
extension, a Google Antigravity plugin, a Grok Build (formerly Cursor) plugin manifest and setup notes for other MCP clients.

Give it a barcode and it returns what ProductGuru has recorded for that product: name, brand, category and
recorded specifications such as dimensions, weight or model number, plus any product-safety recall notice linked
to that barcode in the government registers ProductGuru follows, with the agency's name, the date, the stated
reason and a link to the agency's own notice. It can also filter those recall notices by issuing country, date, product category or brand, explain
appliance error codes (washers, dishwashers, dryers, ovens, cooktops, fridges, microwaves, combi boilers, heat pumps and robot vacuums), explain generic OBD-II car trouble codes and
dashboard warning lights, list repairers in the EU, and return EU energy label data (EPREL) for an appliance, phone, screen or tyre model.

Most answers carry links: `url`, the matching public page on myproduct.guru (a product page there shows a basic
card; recall, repair and error-code pages are open in full), and, where one exists, `official_source_url`, the
issuing authority's or the maker's own page, where a recall or an error-code meaning can be verified.

ProductGuru compiles public notices; it is not a government body. The issuing agency's notice is the record.

## Android app

[**ProductGuru: Barcode & Recalls** on Google Play](https://play.google.com/store/apps/details?id=guru.myproduct.app)

The same recall data for people who would rather scan than type:

- Scan an EAN, UPC or GTIN barcode with the camera, or enter the digits.
- See the product facts on file and any official recall notice that matches the barcode, with the authority, the date, the
  stated hazard and a link to the original notice.
- Search by product name or brand.
- Save products to a list on your phone. While you use the app, they are checked again against the latest recall notices.

No account is needed. A product without a matching notice is not a safety guarantee; the authority's own notice is the record.

## Fixing an appliance?

[RepairBot](https://repairbot.org) is our guided helper for appliance error codes: choose the appliance and the code, see what
you can safely check yourself, and find a repairer nearby where we have listings.

## Install in Gemini CLI

```bash
gemini extensions install https://github.com/PROGU223/productguru-mcp
```

Restart Gemini CLI, then check the connection with `/mcp`. You should see the `productguru` server and its tools
(listed below).

No account, API key or sign-in is needed for this server.

Server documentation: https://myproduct.guru/developers

### Without the extension

Add the server to `~/.gemini/settings.json` (all projects) or `.gemini/settings.json` (one project):

```json
{
  "mcpServers": {
    "productguru": {
      "httpUrl": "https://myproduct.guru/mcp"
    }
  }
}
```

or run:

```bash
gemini mcp add --transport http productguru https://myproduct.guru/mcp
```

## Install in Google Antigravity

```bash
agy plugin install https://github.com/PROGU223/productguru-mcp
```

This adds the ProductGuru tools and the `product-recall-check` skill. No account or API key is needed.

## Other MCP clients

The server needs no account, key or local process. Point any client that supports remote (Streamable HTTP)
MCP servers at `https://myproduct.guru/mcp`.

**Claude Code**

```bash
claude mcp add --transport http productguru https://myproduct.guru/mcp
```

**Claude (web and desktop):** Settings → Connectors → Add custom connector → URL `https://myproduct.guru/mcp`.

**Grok Build (formerly Cursor):** one-click install: [Add to Grok Build](cursor://anysphere.cursor-deeplink/mcp/install?name=productguru&config=eyJ1cmwiOiJodHRwczovL215cHJvZHVjdC5ndXJ1L21jcCJ9) (opens the app; also listed in the community directory at https://grok-build.directory/plugins/productguru). Or add it by hand to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "productguru": {
      "url": "https://myproduct.guru/mcp"
    }
  }
}
```

**Cline:** add to `cline_mcp_settings.json` (details in [llms-install.md](llms-install.md)):

```json
{
  "mcpServers": {
    "productguru": {
      "type": "streamableHttp",
      "url": "https://myproduct.guru/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

**VS Code:** add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "productguru": {
      "type": "http",
      "url": "https://myproduct.guru/mcp"
    }
  }
}
```

The server is also listed in the [Official MCP Registry](https://registry.modelcontextprotocol.io) as
`guru.myproduct/product-lookup`.

## Example prompts

- "Look up the barcode 3000121297768. Has it been recalled?"
- "What product is EAN 5908274117071?"
- "Where can I buy barcode 0818290018311, and has it been recalled?"
- "Show recall notices for the brand IKEA published since 2024-01-01."
- "My Bosch washing machine shows E18. What does it mean, and where can I get it repaired near Brno?"
- "My Bosch dishwasher shows E15. What does it mean?"
- "My car shows the code P0420. What does it mean?"
- "Where can I get an iPhone screen repaired near Vienna?"
- "Find a bike repair shop near postcode 11000 in Czechia."
- "Who repairs TVs near Berlin, and what are my repair rights in the EU?"
- "Find a washing-machine repairer in Lyon."

## Tools

All tools are read-only, non-destructive, idempotent and closed-world. No account or key.

| Tool | Input | Returns |
|---|---|---|
| `product_lookup` | `ean`: one EAN-13, EAN-8 or 12-digit UPC-A barcode (check digit validated) | name, brand, manufacturer website (when known), category, recorded attributes, recall notices linked to that barcode (agency, date, reason, notice link as `notice_url` and `official_source_url`), and `url`, the product's page on myproduct.guru |
| `manual_lookup` | `brand` + `model` (the code on the rating plate); optional `country` | the maker's own manual or support page for that model, as a link. ProductGuru hosts no manuals |
| `search` | `query`: a barcode or words (e.g. "power bank") | published products and recall notices, each with its page `url` and an id for `fetch` |
| `fetch` | `id` from `search` (`p:<ean>` or `r:<recall>`) | one product or one recall notice |
| `recall_search` | any of `brand`, `category`, `country` (two-letter code of the issuing country), `since` (YYYY-MM-DD), `limit` (1-10) | official recall notices, newest first (up to 10): issuing authority (where stated), date, short summary, the authority's notice link (`notice_url`, also given as `official_source_url`), and `url`, the ProductGuru page for the notice. `brand` matches as a whole word in the authority's brand field or the product name; `category` is an exact match. A brand list may still be incomplete; check the authority's own register |
| `repair_help` | `brand` + `error_code` (optional `appliance`), and/or `country` (two-letter EU code) | general meaning of the code, steps and safe checks, when to call a technician, the maker's support page (`official_sources`, first one also as `official_source_url`), `url` of the ProductGuru page for the code where one exists (washing-machine and dishwasher codes), and a link to the EU repair-rights overview. Coverage: washers, dishwashers, dryers, ovens, cooktops, fridges, microwaves, combi boilers, heat pumps and robot vacuums; brands include AEG, Baxi, Bosch, Electrolux, GE, Hoover, Hotpoint, Ideal, LG, Samsung, Siemens, Vaillant, Viessmann, Whirlpool and iRobot. An unknown code gets a plain "no checked page" answer |
| `energy_label` | `brand` + `model` (code on the energy label or rating plate; for tyres the size or the model); optional `appliance`, `details` | EU energy label data from a copy of the European Commission's EPREL register: energy class and its scale, on-market dates, the link to the official EPREL page and registered values such as energy use, water, noise, capacity and size; `details=true` returns every field held. The values are the supplier's own entries; the label on the product and the EPREL page decide. Current light bulbs are not covered |
| `eco_label` | `barcode` (8, 12, 13 or 14 digits) and/or `product` (name with brand); optional `label`, `limit` | whether the product is listed in the EU Ecolabel catalogue: catalogue name, product group, licence number, holder and end date, with the date of our copy. Only a barcode gives a yes; a name gives entries to compare. Not found does not mean the product has no label |
| `car_code` | `code`: a generic OBD-II trouble code (e.g. P0420; several may be given) or the name or colour of a dashboard warning light | general information in ProductGuru's own words: what the code or light refers to, common causes, simple first checks, how to find a car repairer. It does not judge whether a car can be driven; a red or flashing light or a described symptom such as a fuel smell, smoke, brake or oil-pressure trouble gets a stop-and-get-help answer first. Manufacturer-specific codes (P1xxx etc.) are recognised but not interpreted |
| `repair_nearby` | `repair_type` or `ean`, plus `city`, `postcode`+`country`, or `lat`+`lon` | up to 10 repairers (OpenStreetMap and ADEME data; postcode works in the 27 EU countries, city names for about 2,900 cities, most in France) with distance, address, website, opening hours and source line, plus `url`, the ProductGuru page listing repairers for that town |

## What it does not do

- It returns no prices, images, reviews or marketing descriptions, and has no checkout.
- It gives no medical, legal or financial advice. Medicines are not covered. `repair_help` gives information,
  not legal advice. `car_code` gives general information, not a diagnosis, and never says a car is safe to drive.
- When ProductGuru has no published page for a barcode, the answer says so; recall notices linked to that
  barcode are still returned.
- A product without a linked notice is not a safety guarantee: many official notices carry no barcode, and no
  match in `recall_search` means no matching notice in the registers ProductGuru indexes. The agency is always
  the source of a recall; confirm any single case with the agency.
- Error-code coverage is limited to the appliances and brands listed above, and `car_code` covers generic
  OBD-II codes only; an empty answer states the current coverage. Some recall notices are withheld from `recall_search` when their text carries marketplace or price
  data (the answer says how many). City names work where ProductGuru has a repair page for that city (most are in France);
  elsewhere use a postcode.

See [CHANGELOG.md](CHANGELOG.md) for what changed.

## Limits

Fair use: 20 calls per minute and 200 per day per client. For a higher limit, write to
support@myproduct.guru.

## Privacy

The server keeps a call log (tool, barcode, result, response time and a salted hash of the client address or
MCP session) for 30 days. Search words that assistants send are kept for 14 days after anything that could
identify a person is removed, with no address, hash or session. A location given to `repair_nearby` is rounded
to about 1 km, used only to find repairers and never stored. The server receives the tool input, not your
conversation. Like every request to the site, the call also appears in the web server log (IP address, time, no tool input), kept up to 90 days. Full policy: https://myproduct.guru/privacy

## Licence

The files in this repository (configuration and documentation) are released under the MIT licence. The licence
does not cover the data the server returns.
