<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-marriott"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Marriott Scraper for Python. Hotel search and details." width="100%">
  </picture></a>
</p>

# Marriott Scraper for Python

Use `scrape_search` for a city and `scrape_hotels` for specific property IDs. You can reuse the IDs when you need to check the same hotels again.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-marriott) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/marriott-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [marriott.py](marriott.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_hotels` | `property_ids` | None |
| `scrape_search` | `city`, `from_date`, `to_date` | `num_rooms`, `num_adults` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"city": "CITY", "from_date": "FROM_DATE", "to_date": "TO_DATE"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "marriott_id": {"type": "string"},
      "name": {"type": ["string", "null"]},
      "url": {"type": "string"},
      "brand": {"type": ["string", "null"]},
      "latitude": {"type": ["number", "null"]},
      "longitude": {"type": ["number", "null"]},
      "lead_price": {"type": ["string", "null"]}
    }
  }
}
```

<details>
<summary><code>scrape_hotels</code> · marriott_id, name, url, address</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "marriott_id": {"type": "string"},
      "name": {"type": ["string", "null"]},
      "url": {"type": ["string", "null"]},
      "address": {"type": ["string", "null"]},
      "city": {"type": ["string", "null"]},
      "phone": {"type": ["string", "null"]},
      "check_in": {"type": ["string", "null"]},
      "check_out": {"type": ["string", "null"]},
      "parking": {"type": ["array", "null"], "items": {"type": "string"}}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/marriott-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · The [collection license](LICENSE) is NPOSL-3.0. The source [package metadata](pyproject.toml) lists MIT. This example only installs dependencies.
