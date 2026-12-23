# Greenhouse, Lever & Ashby Jobs API (with Salaries & MCP Support)

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify%20Store-00C853?style=for-the-badge&logo=apify)](https://apify.com/tuca/greenhouse-lever-ashby-jobs-scraper)
[![Pricing](https://img.shields.io/badge/Pricing-%241.20%20%2F%201%2C000%20matched%20jobs-blue?style=for-the-badge)](https://apify.com/tuca/greenhouse-lever-ashby-jobs-scraper)

Ultra-fast **pure-HTTP** job scraper & REST API covering **Greenhouse**, **Lever**, and **Ashby** career boards in one unified JSON schema — with **structured USD/EUR/GBP salary extraction**, **56 curated AI/Tech/Fintech/Crypto presets (16,000+ live roles)**, and **pre-charge filtering**.

> **Live hosted Actor (no setup, no proxies, 3-second runs):**
> 👉 **https://apify.com/tuca/greenhouse-lever-ashby-jobs-scraper**

---

## Key Features

- **3 Major ATS Platforms, 1 Normalized Schema**: Greenhouse, Lever, and Ashby unified into identical flat JSON fields.
- **56 Verified Top Company Presets Built In**: One click to scan `ai_labs` (OpenAI, Anthropic, Databricks, Perplexity, Scale AI, Cohere, ElevenLabs...), `fintech_crypto` (Stripe, Coinbase, OKX, Robinhood, Ramp, Brex, Ripple, Block...), `big_tech_saas` (SpaceX, Anduril, Cloudflare, Datadog, Figma, Notion, Airbnb, Palantir...), or paste **any custom company board URL**.
- **Automatic Salary & Equity Extraction**: Native Ashby compensation API + multi-currency regex parser for Greenhouse & Lever descriptions (`salaryMin`, `salaryMax`, `salaryCurrency`, `offersEquity`).
- **Pre-Charge Filtering**: Filter by `keywords`, `locations`, `workTypes` (`remote` / `hybrid` / `onsite`), `departments`, `minSalaryUsd`, and `postedWithinDays` **before billing** — pay only for matched roles.
- **Transparent Pricing**: **$1.20 / 1,000 matched jobs** with **$0 start fee**.

---

## Quick Start (Python)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("tuca/greenhouse-lever-ashby-jobs-scraper").call(run_input={
    "presetGroup": "ai_labs",
    "keywords": ["backend", "engineer", "ai"],
    "workTypes": ["remote", "hybrid"],
    "minSalaryUsd": 180000,
    "postedWithinDays": 14,
    "maxJobs": 100,
})

for job in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(job["company"], "|", job["title"], "|", job["salaryMin"], "-", job["salaryMax"], job["salaryCurrency"])
```

## Quick Start (Node.js)

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('tuca/greenhouse-lever-ashby-jobs-scraper').call({
  companyUrls: [
    'https://job-boards.greenhouse.io/anthropic',
    'https://jobs.ashbyhq.com/openai',
    'https://job-boards.greenhouse.io/stripe',
    'https://jobs.lever.co/palantir',
  ],
  keywords: ['engineer'],
  maxJobs: 50,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items[0]);
```

## Use with AI Agents (MCP Server)

Connect via Apify's official MCP server (`https://mcp.apify.com`) and enable `tuca/greenhouse-lever-ashby-jobs-scraper` to let Claude, Cursor, or ChatGPT query live tech salaries and openings directly.

## Sample Output

```json
{
  "ats": "ashby",
  "company": "OpenAI",
  "companySlug": "openai",
  "title": "Technical Program Manager, Compute Infrastructure",
  "department": "Technical Program Management",
  "location": "San Francisco",
  "workType": "hybrid",
  "isRemote": true,
  "seniority": "mid",
  "salaryMin": 207000,
  "salaryMax": 285000,
  "salaryCurrency": "USD",
  "offersEquity": true,
  "jobUrl": "https://jobs.ashbyhq.com/openai/8fb1615c-34bf-47c4-a1d1-b7b2f836bbd3"
}
```

---

## More Fast Pure-HTTP Data APIs by [Tuca](https://apify.com/tuca)

- 🚗 **[AutoScout24 Europe Cars Scraper](https://apify.com/tuca/autoscout24-europe-cars-scraper)** — Used cars across 8 EU countries, deal ratings & dealer contacts
- 🛍️ **[Shopify Store Products Scraper](https://apify.com/tuca/shopify-store-products-scraper)** — Any Shopify catalog, SKUs, inventory & discounts
- 🔨 **[Yahoo! Auctions Japan Scraper](https://apify.com/tuca/yahoo-auctions-japan-scraper)** — Live auctions & historical sold comps
- 🏷️ **[Yahoo! Shopping Japan Scraper](https://apify.com/tuca/yahoo-shopping-japan-scraper)** — Prices, PayPay cashback & JAN/EAN barcodes
