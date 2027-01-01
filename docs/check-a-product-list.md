---
title: Check a whole product list for recalls
---
# Check a whole product list for recalls

A shop or a warehouse can check its whole list once a day. This page shows how to do that without hitting the limit.

## Plan the time

You can check 60 barcodes a minute from one IP address. One request a second is a safe pace, so 1,000 products take about 17 minutes.

For a large list, [keep a local copy](keep-a-local-copy.md) instead and compare it on your side.

## Example

The script reads one barcode per line from `barcodes.txt` and prints the matches.

```python
import json
import time
import urllib.error
import urllib.request

API = "https://myproduct.guru/api/v1/recalls/"


def lookup(barcode):
    for _ in range(3):
        try:
            with urllib.request.urlopen(API + barcode, timeout=20) as r:
                return json.load(r)
        except urllib.error.HTTPError as e:
            if e.code == 400:
                return None  # not a valid barcode
            if e.code != 429:
                raise
            time.sleep(60)
    raise RuntimeError("limit reached, try again later")


with open("barcodes.txt") as f:
    for line in f:
        barcode = line.strip()
        if not barcode:
            continue
        answer = lookup(barcode)
        if answer is None:
            print(barcode, "is not a valid barcode")
        elif answer["recalled"]:
            for n in answer["recalls"]:
                print(barcode, n["published_date"], n["authority_name"], n["notice_url"])
        time.sleep(1)
```

## What to do with a match

1. Open the official notice.
2. Compare the batch numbers, model and dates with your stock.
3. Stop selling the items that are covered, and follow the authority's instructions.

## Keep the barcodes as text

Spreadsheets often turn barcodes into numbers and drop the leading zeros. Format the column as text before you export it.

[Back to the start](index.md)
