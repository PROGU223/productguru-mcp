---
title: How to read a recall answer
---
# How to read a recall answer

## The fields that matter first

| Field | Meaning |
|---|---|
| `recall_status` | `notice_on_file` or `none_on_file` |
| `recall_checked_on` | The date of the check |
| `recall_message` | A sentence you can show to people |
| `recalls` | The notices, newest first |

Each notice has its own fields:

| Field | Meaning |
|---|---|
| `authority_name` | The register the notice comes from |
| `issuing_body` | The body that issued it, when the register says so |
| `notice_url` | The authority's own page. Always link to it |
| `hazard` | The risk in the authority's words |
| `hazard_shortened` | `true` when the text was cut |
| `published_date` | When the authority published it |

## "None on file" does not mean safe

Many notices list no barcode, and no collection is complete. `"recalled": false` only says that no notice with this barcode is in the lists we checked.

- Good: "We found no recall notice with this barcode. Many notices list no barcode."
- Wrong: "This product is safe."

## A match may cover only some batches

Ask the person to compare the batch number, model and dates with the official notice before they act.

## Keep the authority's words

Do not soften or rewrite the hazard text. If you translate it, say so and link to the original.

To see a notice as people see it, open [today's recalls](https://product-guru.org/).

[Back to the start](index.md)
