---
title: Check a barcode with the recall API
---
# Check a barcode with the recall API

One request answers one question: does an official notice list this barcode?

```
GET https://myproduct.guru/api/v1/recalls/{barcode}
```

## Python example

It uses only the standard library and waits when the server asks it to.

```python
import json
import time
import urllib.error
import urllib.request

BASE = "https://myproduct.guru/api/v1/recalls/"


def check(barcode, tries=3):
    for _ in range(tries):
        try:
            with urllib.request.urlopen(BASE + barcode, timeout=15) as r:
                return json.load(r)
        except urllib.error.HTTPError as e:
            if e.code != 429:
                raise
            wait = e.headers.get("Retry-After", "")
            time.sleep(int(wait) if wait.isdigit() else 60)
    raise RuntimeError("still over the limit")


answer = check("3109850018511")
for notice in answer["recalls"]:
    print(notice["published_date"], notice["product_name"], notice["notice_url"])
```

## Limits

- 60 requests a minute for each IP address, for barcodes with 8 to 13 digits
- 20 requests a minute for other barcode addresses, such as 14-digit codes

Over the limit you get status 429 with a `Retry-After` header. Answers carry an `ETag`, so you can ask again with `If-None-Match` and save traffic.

## Barcodes

Send the barcode as text. As a number it loses its leading zeros and becomes another code.

## Licence

The collection is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Each notice also names the licence of its own source.

The [full API description](https://myproduct.guru/developers) lists every address and field.

[Back to the start](index.md)
