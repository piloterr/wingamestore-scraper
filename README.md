<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=wingamestore-scraper"><img src="images/banner.png" alt="WinGameStore Scraper API by Piloterr – scrape WinGameStore data as JSON" width="100%"></a>
</p>

# WinGameStore Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=wingamestore-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr WinGameStore Scraper API** lets you extract public data from WinGameStore as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **WinGameStore Product API** — Get a WinGameStore PC game page by id or URL: current price, list price, description, genre, rating and availability, for price tracking.
- **WinGameStore Search API** — Search WinGameStore by game name and get each PC game's price, developer, genre, rating and product URL, for price tracking or catalog matching.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [WinGameStore Product API](#wingamestore-product-api) | `/v2/wingamestore/product` | 100 | Get a WinGameStore PC game page by id or URL |
| [WinGameStore Search API](#wingamestore-search-api) | `/v2/wingamestore/search` | 100 | Search WinGameStore by game name and get each PC game's price, developer, genre, rating and product URL, for price tracking or catalog matching. |

## Table of contents

- [How it works](#how-it-works)
- [WinGameStore Product API](#wingamestore-product-api)
- [WinGameStore Search API](#wingamestore-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=wingamestore-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## WinGameStore Product API

Get a WinGameStore PC game page by id or URL: current price, list price, description, genre, rating and availability, for price tracking.

`GET | POST https://api.piloterr.com/v2/wingamestore/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Numeric WinGameStore product id, or a product URL on wingamestore.com. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/wingamestore/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "13045",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type WingamestoreProduct = {
  id?: string;
  url?: string;
  name?: string;
  genre?: string;
  image?: string;
  price?: number;
  rating?: number;
  currency?: string;
  description?: string;
  availability?: string;
  price_display?: string;
  ratings_count?: number;
  regular_price?: number;
  regular_price_display?: string;
};

const params = new URLSearchParams({
  "query": "13045",
});

const response = await fetch(`https://api.piloterr.com/v2/wingamestore/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as WingamestoreProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/wingamestore/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "13045"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "13045",
  "url": "https://www.wingamestore.com/product/13045/ELDEN-RING/",
  "name": "ELDEN RING",
  "genre": "Action Game",
  "image": "https://www.wingamestore.com/images_boxshots/square/elden-ring-1797527195.webp",
  "price": 37.19,
  "rating": 4.4,
  "currency": "USD",
  "description": "THE NEW FANTASY ACTION RPG. Rise, Tarnished, and be guided by grace to brandish the power of the Elden Ring and become an Elden Lord in t…",
  "availability": "https://schema.org/InStock",
  "price_display": "$37.19",
  "ratings_count": 152,
  "regular_price": 59.99,
  "regular_price_display": "$59.99"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | WinGameStore product id. |
| `url` | string | URL of the product page. |
| `name` | string | Name of the game. |
| `genre` | string | Genre label given by the site, such as Action Game. |
| `image` | string | URL of the cover image. |
| `price` | number | Current selling price. |
| `rating` | number | Average user rating shown by the site. |
| `currency` | string | Currency of the prices, such as USD. |
| `description` | string | Short presentation of the game. |
| `availability` | string | schema.org availability value, such as InStock or OutOfStock. |
| `price_display` | string | Current price formatted with a dollar sign. |
| `ratings_count` | integer | Number of reviews behind the rating. |
| `regular_price` | number | List price before discount, reliable when the game is discounted. |
| `regular_price_display` | string | List price formatted with a dollar sign. |

## WinGameStore Search API

Search WinGameStore by game name and get each PC game's price, developer, genre, rating and product URL, for price tracking or catalog matching.

`GET | POST https://api.piloterr.com/v2/wingamestore/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Game name, or a wingamestore.com search URL carrying SearchWord or q. Up to 300 characters. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/wingamestore/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "elden ring",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type WingamestoreSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    genre?: string;
    image?: string;
    price?: number;
    rating?: number;
    currency?: string;
    developer?: string;
    price_display?: string;
    regular_price?: unknown;
    regular_price_display?: unknown;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "elden ring",
});

const response = await fetch(`https://api.piloterr.com/v2/wingamestore/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as WingamestoreSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/wingamestore/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "elden ring"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "13045",
      "url": "https://www.wingamestore.com/product/13045/ELDEN-RING/",
      "name": "ELDEN RING",
      "genre": "Action",
      "image": "https://www.wingamestore.com/images_boxshots/240x135/elden-ring-1636044327.jpg",
      "price": 37.19,
      "rating": 4.4,
      "currency": "USD",
      "developer": "FromSoftware Inc.",
      "price_display": "$37.19",
      "regular_price": null,
      "regular_price_display": null
    },
    {
      "id": "15831",
      "url": "https://www.wingamestore.com/product/15831/ELDEN-RING-NIGHTREIGN/",
      "name": "ELDEN RING NIGHTREIGN",
      "genre": "Action",
      "image": "https://www.wingamestore.com/images_boxshots/240x135/elden-ring-nightreign-1741186081.jpg",
      "price": 26.99,
      "rating": 4.7,
      "currency": "USD",
      "developer": "FromSoftware Inc.",
      "price_display": "$26.99",
      "regular_price": null,
      "regular_price_display": null
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 9,
    "total_pages": 1,
    "total_results": 9
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Matching games in site order: id, name, url, price, price_display, regular_price, regular_price_display, currency, image, genre, developer and rating. Unpublish |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].genre` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].rating` | number |  |
| `results[].currency` | string |  |
| `results[].developer` | string |  |
| `results[].price_display` | string |  |
| `results[].regular_price` | null |  |
| `results[].regular_price_display` | null |  |
| `pagination` | object | Counts for the returned page: page, per_page, total_results, total_pages and next. |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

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

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — WinGameStore plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=wingamestore-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape WinGameStore?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/wingamestore/product` **100**, `/v2/wingamestore/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=wingamestore-scraper) for plans.

### What data does the WinGameStore API return?

Each endpoint returns structured JSON: **WinGameStore Product** — `id`, `url`, `name`, `genre`, `image`, `price`; **WinGameStore Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].genre`, `results[].image`.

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

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=wingamestore-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=wingamestore-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=wingamestore-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=wingamestore-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>WinGameStore is a trademark of its respective owner. This repository is not affiliated with or endorsed by WinGameStore. Examples are released under the MIT license.</sub>
