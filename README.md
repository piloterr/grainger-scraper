<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=grainger-scraper"><img src="images/banner.png" alt="Grainger Scraper API by Piloterr – scrape Grainger data as JSON" width="100%"></a>
</p>

# Grainger Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=grainger-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Grainger Scraper API** lets you extract public data from Grainger as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Grainger Product API** — Grainger product API: get a Grainger US or Canada product page with SKU, brand, price, images, description and technical specifications.
- **Grainger Search API** — Search Grainger US or Canada by keyword, SKU or category URL and get products with SKU and price, or the category branches to browse.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Grainger Product API](#grainger-product-api) | `/v2/grainger/product` | 200 | Grainger product API |
| [Grainger Search API](#grainger-search-api) | `/v2/grainger/search` | 200 | Search Grainger US or Canada by keyword, SKU or category URL and get products with SKU and price, or the category branches to browse. |

## Table of contents

- [How it works](#how-it-works)
- [Grainger Product API](#grainger-product-api)
- [Grainger Search API](#grainger-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=grainger-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Grainger Product API

Grainger product API: get a Grainger US or Canada product page with SKU, brand, price, images, description and technical specifications.

`GET | POST https://api.piloterr.com/v2/grainger/product` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | SKU, full Grainger product URL, or relative `/product/...` path. |
| `region` | string | — | Grainger country when `query` is a SKU or a path. Accepts `com` (United States, USD, default) or `ca` (Canada, CAD). |
| `return_page_source` | boolean | — | When true, the response is the rendered HTML of the page in a `return` field instead of the product fields. Defaults to false. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/grainger/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "3FRU1",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type GraingerProduct = {
  sku?: string;
  url?: string;
  brand?: string;
  model?: string;
  price?: number;
  title?: string;
  images?: string[];
  region?: string;
  currency?: string;
  product_id?: string;
  description?: string;
  specifications?: {
    Brand?: string;
    Series?: string;
    "Micron Rating"?: string;
    "Filter Media Material"?: string;
  };
};

const params = new URLSearchParams({
  "query": "3FRU1",
});

const response = await fetch(`https://api.piloterr.com/v2/grainger/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as GraingerProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/grainger/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "3FRU1"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "sku": "3FRU1",
  "url": "https://www.grainger.com/product/PENTAIR-PENTEK-Water-Filter-Cartridge-5-micron-3FRU1",
  "brand": "PENTAIR/PENTEK",
  "model": "155030-43",
  "price": 6.67,
  "title": "PENTAIR/PENTEK Water Filter Cartridge: 5 micron, Melt Blown, 2 gpm, Polypropylene",
  "images": [
    "https://static.grainger.com/rp/s/is/image/Grainger/3FRU1_AS01"
  ],
  "region": "com",
  "currency": "USD",
  "product_id": "40161516",
  "description": "Product Description Melt blown filters use porous outer layers...",
  "specifications": {
    "Brand": "PENTAIR/PENTEK",
    "Series": "Pentek P",
    "Micron Rating": "5 micron",
    "Filter Media Material": "Polypropylene"
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `sku` | string | Grainger item number. |
| `url` | string | Product page URL; with a bare SKU query, the search URL that led to it. |
| `brand` | string | Brand of the product. |
| `model` | string | Manufacturer model number. |
| `price` | number | Price shown on the page, in the currency field's currency. |
| `title` | string | Name of the product. |
| `images` | string[] | URLs of the product images. |
| `region` | string | Country site that was read, com or ca. |
| `currency` | string | Currency code of the price, such as USD or CAD. |
| `product_id` | string | Internal Grainger product identifier from the page. |
| `description` | string | Product description text. |
| `specifications` | object | Technical specifications as label and value pairs. |
| `specifications.Brand` | string |  |
| `specifications.Series` | string |  |
| `specifications.Micron Rating` | string |  |
| `specifications.Filter Media Material` | string |  |

## Grainger Search API

Search Grainger US or Canada by keyword, SKU or category URL and get products with SKU and price, or the category branches to browse.

`GET | POST https://api.piloterr.com/v2/grainger/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword, SKU, category path, or full Grainger search or category URL. A full URL also sets the region. |
| `region` | string | — | Grainger store: com for the United States (USD, default) or ca for Canada (CAD). Leave it out when query is a full URL. |
| `return_page_source` | boolean | — | Return the rendered HTML in a return field instead of the parsed results. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/grainger/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "carolina",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type GraingerSearch = {
  url?: string;
  query?: string;
  region?: string;
  categories?: {
    url?: string;
    title?: string;
  }[];
  total_results?: number;
  results?: Record<string, unknown>[];
};

const params = new URLSearchParams({
  "query": "carolina",
});

const response = await fetch(`https://api.piloterr.com/v2/grainger/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as GraingerSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/grainger/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "carolina"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "url": "https://www.grainger.com/search?searchQuery=carolina&searchBar=true",
  "query": "carolina",
  "region": "com",
  "categories": [
    {
      "url": "https://www.grainger.com/category/safety/footwear-footwear-accessories/safety-toe-work-boots-shoes",
      "title": "Close Match Safety-Toe Work Boots & Shoes"
    },
    {
      "url": "https://www.grainger.com/category/safety/footwear-footwear-accessories/plain-toe-work-boots-shoes",
      "title": "Plain-Toe Work Boots & Shoes"
    }
  ],
  "total_results": 0
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `url` | string | Grainger page that was read. |
| `query` | string | Keyword from the page URL; absent for category URLs. |
| `region` | string | Store used: com or ca. |
| `categories[]` | object[] | Category branches (title, url) offered for a broad query. |
| `categories[].url` | string |  |
| `categories[].title` | string |  |
| `total_results` | integer | Product count shown by Grainger, or the number of items read when none is shown. |
| `results` | object[] | Products read from the page: sku, title, url, price, currency. |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Grainger plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=grainger-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Grainger?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/grainger/product` **200**, `/v2/grainger/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=grainger-scraper) for plans.

### What data does the Grainger API return?

Each endpoint returns structured JSON: **Grainger Product** — `sku`, `url`, `brand`, `model`, `price`, `title`; **Grainger Search** — `url`, `query`, `region`, `categories[]`, `categories[].url`, `categories[].title`.

### Can I target a specific country or language?

Yes, use `region` — see the parameter tables above for accepted values.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=grainger-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=grainger-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=grainger-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=grainger-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Grainger is a trademark of its respective owner. This repository is not affiliated with or endorsed by Grainger. Examples are released under the MIT license.</sub>
