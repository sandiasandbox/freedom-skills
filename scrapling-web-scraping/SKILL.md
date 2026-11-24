---
name: scrapling-web-scraping
description: "Adaptive web scraping with anti-bot handling."
version: 1.0.0
author: "D4Vinci (Scrapling), Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [scraping, scrapling, anti-bot, extraction]
    homepage: https://github.com/D4Vinci/Scrapling
---


# Scrapling Web Scraping — v0.4.9

High-performance framework for scraping with anti-bot bypass (Cloudflare
Turnstile), Scrapy-like Spiders, CLI, MCP server, and adaptive parsing.

**Repo**: https://github.com/D4Vinci/Scrapling

## Environment setup

- **Venv**: `$HOME/automatizaciones/scrapling_env`
- **Python**: `$HOME/automatizaciones/scrapling_env/bin/python3`
- **Version**: 0.4.9 (updated Jun 2026)

## CLI (new in v0.4)

No code — direct extraction from the terminal:

```bash
# Basic HTTP
scrapling extract get "https://ejemplo.com" "resultado.txt"

# Stealthy (Cloudflare bypass)
scrapling extract stealthy-fetch "https://sitio-protegido.com" "data.md"

# Dynamic fetch (JS/React)
scrapling extract fetch "https://spa-ejemplo.com" "output.html"
```

Output formats: `.txt`, `.md`, `.html`.

## Fetchers

### 1. StealthyFetcher — Cloudflare bypass (new in v0.4)
Bypasses Turnstile and the Cloudflare interstitial out of the box.

```python
from scrapling.fetchers import StealthyFetcher, StealthySession

# One-off
page = StealthyFetcher.fetch('https://nopecha.com/demo/cloudflare')
data = page.css('#padded_content a').getall()

# With a persistent session (keeps the browser open)
with StealthySession(headless=True, solve_cloudflare=True) as session:
    page = session.fetch('https://sitio-protegido.com')
    data = page.css('.clase-elemento').getall()
```

### 2. DynamicFetcher — JS/React/Vue sites
Renders with Playwright, waits for network idle.

```python
from scrapling.fetchers import DynamicFetcher, DynamicSession

# One-off
page = DynamicFetcher.fetch('https://quotes.toscrape.com/')
data = page.xpath('//span[@class="text"]/text()').getall()

# With session
with DynamicSession(headless=True, network_idle=True) as session:
    page = session.fetch('https://spa-site.com', load_dom=False)
    data = page.css('.resultado').getall()
```

### 3. Basic HTTP Fetcher
Requests with TLS fingerprint impersonation + HTTP/3.

```python
from scrapling.fetchers import Fetcher, FetcherSession

page = Fetcher.get('https://quotes.toscrape.com/')
quotes = page.css('.quote .text::text').getall()

# With session
with FetcherSession(impersonate='chrome') as session:
    page = session.get('https://quotes.toscrape.com/', stealthy_headers=True)
```

## Spiders — full crawling (new in v0.4)

Scrapy-like with pause/resume, configurable concurrency, export to JSON.

```python
from scrapling.spiders import Spider, Response

class QuotesSpider(Spider):
    name = 'quotes'
    start_urls = ['https://quotes.toscrape.com/']
    crawler_concurrency = 10

    async def parse(self, response: Response):
        for quote in response.css('.quote'):
            yield {
                'text': quote.css('.text::text').get(),
                'author': quote.css('.author::text').get(),
            }

# Run
result = QuotesSpider.run()

# Export
result.items.to_json('quotes.json')
result.items.to_jsonl('quotes.jsonl')

# Streaming (new)
async for item in result.stream():
    print(item)

# Pause/Resume: Ctrl+C saves state; re-running with the same crawldir resumes
```

## Adaptive scraping

When the site changes its HTML, Scrapling relocates elements by similarity:

```python
# Save the reference structure
elements = page.css('.precio', auto_save=True)

# After a change on the site — it still finds it
elements = page.css('.precio', adaptive=True)

# Find similar elements (new)
similar = page.find_similar(elemento_referencia)
```

## MCP Server (new in v0.4)

Integrated MCP server for AI-assisted scraping (Claude, Cursor, etc.)

```bash
scrapling mcp
```

Extracts specific content before passing it to the LLM, reducing tokens.

## Proxy Rotation

```python
from scrapling.fetchers import StealthySession
from scrapling.utilities import ProxyRotator

rotator = ProxyRotator(
    proxies=['http://proxy1:port', 'http://proxy2:port'],
    strategy='cyclic'  # or 'custom'
)

with StealthySession(proxy=rotator) as session:
    page = session.fetch('https://sitio.com')
```

## Interactive Shell (new)

```bash
scrapling shell
# IPython-based, shortcuts, curl-to-scrapling conversion
```

## Flow: promo codes in JS checkouts

1. Open the exact checkout URL and preserve its product, email, and vehicle
   parameters; do not try the coupon on another slug or pack because campaigns are
   usually restricted by `productId`.
2. Extract the JavaScript chunks loaded by the page and look for `discountCode`,
   `validateCode`, `findCode`, `billingDiscountApiUrl`, and `/validation`; the
   bundle usually reveals the internal endpoint and the list of allowed products
   even when the HTML does not show them.
3. Query the code's public record first (`/api/discount/codes/<code>` when the
   frontend exposes it) to obtain campaign status, percentage/amount, dates, usage
   limit, and `allowed_products`. Then explicitly validate the code against the
   selected `productId` using the validation route indicated by the bundle
   (normally `/codes/<code>/validation?products=<ids>`).
4. Discover candidates in this order: indexed URLs with `descuento=` or
   `codigo=`, official pages, and visible campaigns; then try plausible variants
   in small batches. Deduplicate candidates and record each result as valid,
   expired, inactive, not found, or incompatible.
5. Verify the discount in the rendered checkout summary before claiming it works.
   If only the query endpoint responds but the final total is not confirmed, say
   "registered" and not "applicable".
6. Deliver the code, discount, compatible product, validity, and final price; if
   there is a preselected pack, also calculate and show the "product only"
   alternative so the user does not pay for an unrequested add-on.

Validate a public campaign with the route the frontend already uses and within
the scope the operator authorizes; document the queries made.

## Pitfalls & Tips

- **System**: Playwright requires `python3 -m playwright install --with-deps
  chromium` with sudo if missing.
- **Adaptive**: use `auto_save=True` on the first run so it learns the structure.
- **Spiders**: use `crawler_concurrency` between 5-10 to avoid bans.
- **StealthySession**: if it does not solve Cloudflare, try `google_search=True`
  (simulates a search from Google).
- **MCP**: run `scrapling mcp` in the background to use it from Cursor/Claude.
- **Coupons**: do not confuse `/codes/<code>` returning a campaign with the
  checkout accepting it; status, date, and `allowed_products` must match the
  selected product, and the final total must reflect the discount.

## Done criteria

- The fetch method matches the page type: HTTP, dynamic, or stealth.
- The response body is validated before extraction.
- Selectors or adaptive mode are recorded with the version used.
- Output is saved and its record count is reported.
