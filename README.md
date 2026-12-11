# Walmart Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=walmart-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=walmart-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=walmart-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=walmart-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Oxylabs’ [Walmart Scraper](https://oxylabs.io/products/web-api/scrape/ecommerce/walmart?utm_source=github&utm_medium=referral&utm_content=walmart-scraper&groupid=877) is a dedicated endpoint for collecting public Walmart data, so you do not have to build and maintain the fetching layer yourself. New projects reach it through [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=walmart-scraper&groupid=877); this guide explains how the Walmart Scraper works and provides code examples you can run.

- [What is the Walmart Scraper?](#what-is-the-walmart-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Walmart Scraper?

Walmart is both a retailer and a marketplace, and the distinction runs through every page. A
product can be sold by Walmart itself or by a third-party seller, often both at once on the same
listing, and the price, shipping and return terms follow the seller rather than the product.

The other thing to plan for is that Walmart prices and stock are store-aware. The same item can
differ between stores and between in-store and online, so a scrape without a store context is an
online national view, not a local one. This repository returns **structured (parsed) output for
product, search and offer listing pages**, which saves writing a parser for the three page types
that matter most.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=walmart-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=walmart-scraper&groupid=877) instead.

## How it works

You can get Walmart results by providing your own URLs to our service. We can return the HTML for any Walmart page you like. Additionally, we can deliver **structured (parsed) output for Walmart product, search, and offer listing pages**.

### Python code example

The example below illustrates how you can get a parsed Walmart product page result.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.walmart.com/ip/Adidas-Moves-Body-Spray-for-Men-2-5-Oz/710726462',
    'geo_location': 'United States',
    'parse': True,
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```

Find code examples for other programming languages [**here**](https://github.com/oxylabs/walmart-scraper/tree/main/code%20examples)

### Output Example
```json
{
    "results": [
        {
            "content": {
                "url": "https://www.walmart.com/ip/Adidas-Moves-Body-Spray-for-Men-2-5-Oz/710726462",
                "meta": {
                    "sku": "710726462",
                    "gtin": null
                },
                "price": 8.12,
                "title": "Adidas Moves Body Spray for Men, 2.5 Oz",
                "rating": {
                    "count": 0,
                    "rating": 0
                },
                "currency": "USD",
                "_warnings": [
                    "Could not determine if shipping is free. Perhaps no product variant is selected.",
                    "Could not parse seller info. Perhaps no product variant is selected."
                ],
                "breadcrumbs": [
                    "Beauty",
                    "Travel Size Beauty",
                    "Travel Size Fragrance",
                    "Travel Size Body Spray"
                ],
                "description": "<p>Adidas Moves for Him is an energetic, aromatic Fougere fragrance. It is invigorating, stimulating, and crisp for all the ways you play. Top notes of the men's fragrance include fresh green apple, anise, Italian parsley, peppermint, mandarin and black peppercorn. Heart notes include cedarwood, musk, lavender, and jasmine. Base notes include muguet, sandalwood, oakmoss, and thyme. Adidas Moves for Him: -Energetic and aromatic -Lasts longer than traditional applications -Provides all-day confidence</p>",
                "specifications": [
                    {
                        "key": "Body Spray Type",
                        "value": "Spray"
                    },
                    {
                        "key": "Gender",
                        "value": "Male"
                    },
                    {
                        "key": "Size",
                        "value": "2.5 oz"
                    },
                    {
                        "key": "Brand",
                        "value": "Adidas"
                    },
                    {
                        "key": "Manufacturer",
                        "value": "Hfc Prestige International Us Llc"
                    },
                    {
                        "key": "Assembled Product Dimensions (L x W x H)",
                        "value": "0.98 x 6.65 x 6.10 Inches"
                    }
                ],
                "parse_status_code": 12005
            },
            "created_at": "2022-11-17 14:42:27",
            "updated_at": "2022-11-17 14:42:31",
            "page": 1,
            "url": "https://www.walmart.com/ip/Adidas-Moves-Body-Spray-for-Men-2-5-Oz/710726462",
            "job_id": "6999018925149157377",
            "status_code": 200,
            "parser_type": "walmart_product"
        }
    ]
}
```

With our Walmart Scraper, you can easily extract publicly available data from any Walmart web page. Quickly access product prices, descriptions, reviews, and much more in real-time to gain a competitive edge.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Price monitoring | Product prices over time, with the seller and any rollback flag kept alongside each observation |
| Assortment and availability research | Which products appear for a search or category, and when they go out of stock |
| Marketplace seller analysis | Third-party offers beside Walmart's own on the same listing |
| Promotion tracking | Rollbacks and clearance pricing against the preceding regular price |
| Store-level pricing | Prices and stock tied to a chosen store, which can differ from the national view |
| Review and rating signals | Rating, review count and review text, as a measure of how a listing performs |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=walmart-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Can I get structured output?

Yes. Walmart product, search and offer listing pages have dedicated parsers, so you can request parsed fields instead of HTML. The example below asks for a parsed product page.

### Who is selling the item — Walmart or a marketplace seller?

Either, and often both on one listing. The offer carries the seller, and price, shipping and returns follow it, so store the seller with every price you record.

### Do prices differ by store?

They can. Walmart varies price and stock by location, and in-store differs from online, so a request without a store context gives you the national online view.

### Does it render JavaScript?

Walmart pages are largely client-side. The parsed sources handle rendering for you; if you request raw HTML, ask for a rendered result.

### Is scraping Walmart legal?

Collecting publicly available information is generally permitted, but it depends on your jurisdiction, the data and your use of it. Review the site's terms and take your own legal advice.

## Learn more

- [Walmart Scraper API](https://oxylabs.io/products/web-api/scrape/ecommerce/walmart?utm_source=github&utm_medium=referral&utm_content=walmart-scraper&groupid=877) — the product page for this target
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=walmart-scraper&groupid=877) — parameters, sources and response formats
- [E-commerce scraping targets](https://oxylabs.io/products/web-api/scrape/ecommerce?utm_source=github&utm_medium=referral&utm_content=walmart-scraper&groupid=877) — other marketplaces and retailers
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=walmart-scraper&groupid=877) — usage, credentials and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=walmart-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
