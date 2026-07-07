[Scraper Atlas Obscura Urls](https://apify.com/martin0925/scraper-atlas-obscura-urls?fpr=data)

# 🌍 Atlas Obscura URLs Scraper

**The Atlas Obscura URLs Scraper** is an Apify actor that automatically extracts links to individual place detail pages from Atlas Obscura's **country, region, or city listing pages**. This tool is perfect for developers, data analysts, and travel researchers who want to collect structured lists of unique locations. The obtained URLs can be used for further processing, for example for Apify actor Atlas Obscura Location Scraper.

---

## ✅ What It Does

- Starts from a listing page like `/things-to-do/japan/places`
- Automatically paginates using the “Next” button
- Collects all links to `/places/...` detail pages
- Stops once it reaches a specified number (`amount`) or no more pages remain
- Pushes results to a dataset as `{ "url": "..." }`

---

## 📥 Input

```
{
  "startUrls": [
    { "url": "https://www.atlasobscura.com/things-to-do/czechia/places" }
  ],
  "amount": 75
}
```

### Input Fields

| Field | Type | Description |
| --- | --- | --- |
| `startUrls` | `array` | One or more Atlas Obscura *listing pages* to start from |
| `amount` | `integer` (optional) | Maximum number of place URLs to collect. Leave empty to collect them all. |

> ⚠️ Only listing pages are supported. Do not use search results or `/places/...` detail URLs.

---

## 📤 Output

Each item in the dataset is a simple object:

```
{
  "url": "https://www.atlasobscura.com/places/brno-dragon"
}
```

These URLs are ready to be passed into a detail scraper (e.g., [Atlas Obscura Location Detail Scraper](https://apify.com/martin0925/scraper-atlas-obscura-detail-location-from-url)).

---

## 🌐 Scrape Specific Countries or Cities

Want to gather place URLs for a specific location? Just input its official Atlas Obscura listing page:

### 🔍 Example Start URLs

| Region | URL Example |
| --- | --- |
| Czechia | `https://www.atlasobscura.com/things-to-do/czechia/places` |
| Japan | `https://www.atlasobscura.com/things-to-do/japan/places` |
| France | `https://www.atlasobscura.com/things-to-do/france/places` |
| New York City | `https://www.atlasobscura.com/things-to-do/new-york/places` |

---

## 🔗 Combine with Detail Scraper

Use this actor in combination with the [Atlas Obscura Location Detail Scraper](https://apify.com/martin0925/scraper-atlas-obscura-detail-location-from-url) to extract **full details** from every place URL collected — including:

- Rarity
- Visitor stats
- Coordinates
- Tags
- Images

---

## 💰 Usage & Pricing

Usage of this Apify scraper is available from **5 EUR per month**. With this subscription, you can scrape unlimited amount of URL. A three-day free trial is also available.

---

## 📣 Feedback

I would love to hear from you! If you have any feedback, suggestions, or issues, feel free to reach out. Your input helps me improve the tool and deliver the best experience for all users. Do not hesitate and write me an email in [majanez78@gmail.com](mailto:majanez78@gmail.com).