# 🏷️ eBay Product Scraper (vulnv/ebay-product-scraper)

Extract detailed **eBay listing** data—title, price, condition, seller, shipping, and item specifics—from any eBay item URL across marketplaces.

> ▶️ **Run it now on Apify:** **[eBay Product Scraper](https://apify.com/vulnv/ebay-product-scraper?fpr=redditscrapers)**

---

## 🚀 Features

- Scrape **title, price, and condition**
- Capture **seller name, feedback, and shipping**
- Pull **item specifics and images**
- Works across eBay **.com / .co.uk / .de** and more
- Concurrent requests for fast bulk extraction

---

## 💡 Example: Run via Apify API (Python)

```python
from apify_client import ApifyClient

# 1. Install:
# pip install apify-client

# 2. Initialize (get your token at https://apify.com?fpr=redditscrapers):
client = ApifyClient("<YOUR_API_TOKEN>")

# 3. Configure input:
run_input = {
    "product_urls": [
        "https://www.ebay.co.uk/itm/389059492765"
    ],
    "max_concurrent_requests": 5
}

# 4. Execute actor:
run = client.actor("vulnv/ebay-product-scraper").call(run_input=run_input)

# 5. Fetch results:
dataset_id = run["defaultDatasetId"]
for item in client.dataset(dataset_id).iterate_items():
    print(item)
```

---

## 🔧 Input

| Parameter | Type | Description |
|-----------|------|-------------|
| `product_urls` | array | eBay item URLs to scrape |
| `max_concurrent_requests` | integer | Parallel request limit (default 5) |

---

## 🔍 Output Example (JSON)

```json
[
  {
    "title": "Apple iPhone 13 128GB Unlocked",
    "price": 329.0,
    "currency": "GBP",
    "condition": "Used",
    "seller": "techdeals_uk",
    "shipping": "Free 2-3 day delivery"
  }
]
```

---

## 🎯 Use Cases

- **Price comparison**: benchmark against other marketplaces
- **Reseller research**: spot arbitrage and sourcing opportunities
- **Market analysis**: track demand and condition pricing
- **Inventory intelligence**: monitor competitor listings

---

## 📡 Programmatic Access & API

- **Python / JavaScript SDK, CLI, and HTTP API** — see the [API docs](https://apify.com/vulnv/ebay-product-scraper/api/python?fpr=redditscrapers)
- **OpenAPI** definition — [openapi](https://apify.com/vulnv/ebay-product-scraper/api/openapi?fpr=redditscrapers)
- **MCP server** for real-time AI-agent integration — [MCP](https://apify.com/vulnv/ebay-product-scraper/api/mcp?fpr=redditscrapers)

---

## 🧠 Why Choose This Actor?

- ✅ No login or platform API token required
- ✅ Clean, structured JSON output
- ✅ Export to **JSON, CSV, Excel, XML**
- ✅ Fully SDK & REST compatible via the Apify ecosystem
- ✅ Built-in Apify Proxy support to avoid blocks

---

## 📦 Getting Started

1. **[Create a free Apify account](https://apify.com?fpr=redditscrapers)**
2. Open the actor: **[eBay Product Scraper](https://apify.com/vulnv/ebay-product-scraper?fpr=redditscrapers)**
3. Paste your input and click **Run** — or call it via the API above
4. Export your data in JSON, CSV, or Excel

---

## 🔗 Learn More

- ▶️ **[Run eBay Product Scraper on Apify](https://apify.com/vulnv/ebay-product-scraper?fpr=redditscrapers)**
- 📘 [API & Python examples](https://apify.com/vulnv/ebay-product-scraper/api/python?fpr=redditscrapers)
- 🤖 [MCP server for AI agents](https://apify.com/vulnv/ebay-product-scraper/api/mcp?fpr=redditscrapers)
- 🆕 [Create your free Apify account](https://apify.com?fpr=redditscrapers)

---

*Powered by [Apify](https://apify.com?fpr=redditscrapers) — the full-stack web scraping & automation platform.*
