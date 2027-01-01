---
title: Use ProductGuru from an AI agent
---
# Use ProductGuru from an AI agent

The MCP server answers at `https://myproduct.guru/mcp` over Streamable HTTP. It is read-only and needs no sign-in.

## Which tool for which question

| A person asks | Tool |
|---|---|
| Has this barcode been recalled? | `product_lookup` |
| Is there a recall for this model or batch number? | `recall_search` |
| Is there a recall for my car? | `car_recalls` |
| What does E18 on my Bosch washer mean? | `repair_help` |
| Which pump fits my model? | `spare_parts` |
| Where is the manual? | `manual_lookup` |
| What is the energy class? | `energy_label` |

The server lists more tools. Ask it for the current list instead of copying this table.

## Advice for your prompt

- Pass barcodes as text, with their leading zeros.
- For an error code, ask for the brand first. The same code can mean something else on another make.
- Never turn an empty answer into "no recalls" or "safe".
- Give people the link to the official notice.

## Only need appliance repair?

[RepairBot](https://repairbot.org/) has a smaller server at `https://repairbot.org/mcp`, with error codes, manuals and repair shops. Its [spare parts search](https://repairbot.org/parts/) works in the browser.

Setup for several clients is in the [repository](https://github.com/PROGU223/productguru-mcp).

[Back to the start](index.md)
