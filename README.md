# Kariyer Scraper: export to CSV or JSON with Python, Node.js or curl

Scrape job listings from Kariyer.net, the largest job board in Turkey, by city, keyword or listing link. Each row: job title, company, location, work model, employment type, sector, listing age, sponsored flag and posting link. 50 jobs a page, up to 100 pages a search.

This repository has ready scripts for the [Kariyer Scraper: Kariyer.net Turkey Job Listings](https://apify.com/v0iddo/kariyer-scraper) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/kariyer-scraper), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "locations": [
    "istanbul"
  ],
  "maxPages": 1,
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `locations` | array | Places as Kariyer.net names them, e.g. |
| `keywords` | array | Words for the site's own job search, e.g. |
| `startUrls` | array | Kariyer.net listing links you opened in the browser, e.g. |
| `maxPages` | integer | Listing pages to read for each search (50 jobs a page; the site shows at most 100 pages). |
| `maxItems` | integer | The run stops after this many result rows. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "jobId": 4602062,
  "title": "Şoför / Sürücü",
  "company": "Loyd Tersanecilik ve Denizcilik San. ve Tic. Ltd.",
  "companyId": 136919,
  "location": "İstanbul(Asya)",
  "workModel": "On-site",
  "employmentType": "Full time",
  "sector": "Denizcilik",
  "positionCategory": "Şoför / Sürücü",
  "age": "2 days",
  "ageHours": 48,
  "dateStatus": "updated",
  "sponsored": true,
  "disabilityFriendly": false,
  "url": "https://www.kariyer.net/is-ilani/loyd-tersanecilik-ve-denizcilik-san-ve-tic-ltd-sofor-surucu-4602062",
  "search": "istanbul",
  "page": 1,
  "position": 1
}
```

Fields: `jobId`, `title`, `company`, `companyId`, `location`, `workModel`, `employmentType`, `sector`, `positionCategory`, `age`, `ageHours`, `dateStatus`, `sponsored`, `disabilityFriendly`, `url`, `search`, `page`, `position`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/kariyer-scraper').call({"locations": ["istanbul"], "maxPages": 1, "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~kariyer-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"locations": ["istanbul"], "maxPages": 1, "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$0.84 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
