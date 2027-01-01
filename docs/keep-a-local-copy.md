---
title: Keep a local copy of recall notices
---
# Keep a local copy of recall notices

With a local copy you can search the notices as often as you like. Load them once, then ask only for what is new.

## Ask for new notices

`updated_since` returns notices that we first indexed on or after a date. This is better than `since`, which uses the date of the authority: some notices reach us days later.

```
GET https://myproduct.guru/api/v1/recalls?updated_since=2026-12-31&sort=indexed&limit=100
```

## Follow the pages

Each page holds up to 100 notices. To get the next one, send the value of `meta.next_cursor` as `cursor`, with the same filters. Stop when there is no cursor or the page is empty.

```python
import json
import time
import urllib.parse
import urllib.request

API = "https://myproduct.guru/api/v1/recalls?"


def new_notices(day):
    query = {"updated_since": day, "sort": "indexed", "limit": 100}
    while True:
        with urllib.request.urlopen(API + urllib.parse.urlencode(query), timeout=30) as r:
            page = json.load(r)
        if not page["recalls"]:
            return
        yield from page["recalls"]
        cursor = page["meta"].get("next_cursor")
        if not cursor:
            return
        query["cursor"] = cursor
        time.sleep(3)


for n in new_notices("2026-12-31"):
    print(n["first_indexed_at"], n["authority"], n["notice_id"], n["product_name"])
```

Save each notice under `authority` and `notice_id` together. Ask again from one day before your last run, so that nothing is missed.

## Keep the credit

The collection is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Each notice also carries `licence` and `credit` for its own source. Show them together with the link to the official notice.

Full files for research are on [Zenodo](https://doi.org/10.5281/zenodo.22685727).

[Back to the start](index.md)
