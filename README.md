[Hugging Face Datasets Scraper](https://apify.com/parseforge/hugging-face-datasets-scraper?fpr=data)

![ParseForge Banner](https://images.apifyusercontent.com/wTxwbnRh8X878EoDysptDr1AzClsoPHSsuMaYGmWENw/w:1800/cb:1/aHR0cHM6Ly9naXRodWIuY29tL1BhcnNlRm9yZ2UvYXBpZnktYXNzZXRzL2Jsb2IvYWQzNWNjYzEzZGRkMDY4YjlkNmNiYTMzZjMyMzk2MmUzOWFlZDViMi9iYW5uZXIuanBnP3Jhdz10cnVl.webp)

# 📊 Hugging Face Datasets Scraper

> 🕒 **Last updated:** 2026-05-05

Collect comprehensive dataset metadata from Hugging Face Hub without any coding required. Perfect for researchers building ML benchmarks, companies monitoring trending datasets, or analysts comparing dataset sizes and download trends. Search by keyword, filter by task category and language, and export dataset metadata as CSV, JSON, or Excel in minutes.

> **The Hugging Face Datasets Scraper collects structured dataset metadata from Hugging Face Hub up to 1,000,000 datasets per run with no authentication needed.**

## ✨ What Does It Do

- 🎯 **Dataset ID** - Identify each dataset uniquely in author/name format for tracking and cross-referencing
- 📝 **Description** - Capture full dataset descriptions to understand what each dataset contains
- 👤 **Author** - Track which teams or creators published each dataset
- 📥 **Download Count** - Monitor how many times each dataset has been downloaded to gauge adoption
- 👍 **Like Count** - See community engagement metrics for each dataset
- 🏷️ **Tags** - Collect descriptive tags to classify datasets by topic and use case
- 💾 **Size Categories** - Get size category metrics to understand dataset scale and requirements
- 📅 **Created and Modified Dates** - Track when datasets were published and last updated
- 🔒 **Access Status** - Identify private or gated datasets requiring special permissions
- ⚖️ **License** - Collect license types to ensure legal compliance for your use case
- 🌍 **Languages** - See which languages are covered in each dataset
- 🔥 **Trending Score** - Track which datasets are gaining momentum on the platform

## 🔧 Input

- **Max Items** - Set how many datasets to collect (free users up to 100, paid users up to 1,000,000)
- **Search Query** - Enter keywords to filter datasets by name and description
- **Task Category** - Narrow results to specific ML task types like text-classification or image-classification
- **Language** - Filter datasets by language code like "en" for English or "zh" for Chinese
- **License** - Filter datasets by license type like "apache-2.0", "mit", or "cc-by-4.0"
- **Sort By** - Choose how to rank results: Trending Score, Downloads, Likes, or Last Modified
- **Sort Direction** - Order results descending (highest first) or ascending (lowest first)

Example input:

```
{
  "maxItems": 100,
  "query": "text classification",
  "taskCategory": "text-classification",
  "language": "en",
  "license": "apache-2.0",
  "sort": "downloads",
  "direction": "desc"
}
```

## 📊 Output

Each dataset includes up to 20 data fields. Download as JSON, CSV, or Excel.

| 🎯 Dataset ID | 📝 Dataset Name | 👤 Author |
| --- | --- | --- |
| 📄 Description | 🏷️ Task Categories | 💾 Size Categories |
| 🌍 Languages | ⚖️ License | 📥 Downloads |
| 👍 Likes | 🔥 Trending Score | 📅 Created At |
| 📅 Last Modified | 🔗 Dataset URL | 🔒 Is Private |
| 🔓 Is Gated | 🎫 Tags | ✅ Is Disabled |
| 🔐 Latest SHA | 📋 Scraped At | ⚠️ Error Messages |

## 💎 Why Choose the Hugging Face Datasets Scraper?

| Feature | Our Actor | Similar Tools |
| --- | --- | --- |
| No authentication required | ✔️ | ❌ |
| Direct access to live data (fastest) | ✔️ | ❌ |
| Filter by task category | ✔️ | ❌ |
| Filter by language | ✔️ | ❌ |
| Filter by license | ✔️ | ❌ |
| Sort by trending, likes, downloads, or date | ✔️ | Partial |
| Download counts included | ✔️ | ❌ |
| Like counts included | ✔️ | ❌ |
| Up to 1,000,000 datasets per run | ✔️ | ❌ |
| Free tier up to 100 datasets | ✔️ | ✔️ |
| Export to CSV, JSON, Excel | ✔️ | ✔️ |

## 📋 How to Use

No technical skills required. Follow these simple steps:

1. Sign Up: [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp)
2. Find the Tool: Search for "Hugging Face Datasets Scraper" in the Apify Store and configure your input
3. Run It: Click "Start" and watch your results appear

That's it. No coding, no setup, no complicated configuration. Now you can export your data in CSV, Excel, or JSON format.

## 🎯 Business Use Cases

- 📊 **ML Researchers** - Search for datasets by task category to find training data for natural language processing projects, saving weeks of manual research
- 🏢 **Data Scientists** - Monitor download trends on trending datasets to identify emerging benchmarks that competitors are using
- 📈 **Product Managers** - Track which datasets have the most community engagement to understand which domains are hot in AI development

---

---

## ✨ Why choose this Actor

|  | Capability |
| --- | --- |
| 🎯 | **Built for the job.** Scoped specifically to this data source so you skip the parser engineering entirely. |
| 🔖 | **Structured output.** Clean, typed fields ready for analysis, dashboards, or downstream pipelines. |
| ⚡ | **Fast.** Optimized request patterns return results in seconds, not minutes. |
| 🔁 | **Always fresh.** Every run pulls live data, so the dataset reflects the source as of run time. |
| 🌐 | **No infra to manage.** Apify handles proxies, retries, scaling, scheduling, and storage. |
| 🛡️ | **Reliable.** Battle-tested across many runs and edge cases, with graceful error handling. |
| 🚫 | **No code required.** Configure in the UI, run from CLI, schedule via cron, or call from any language with the Apify SDK. |

> 📊 Production-grade structured data without the engineering overhead of building and maintaining your own scraper.

---

## 📈 How it compares to alternatives

| Approach | Cost | Coverage | Refresh | Filters | Setup |
| --- | --- | --- | --- | --- | --- |
| **⭐ Hugging Face Datasets Scraper** *(this Actor)* | $5 free credit, then pay-per-use | Full source coverage | **Live per run** | Source-native filters supported | ⚡ 2 min |
| Build your own scraper | Engineering hours | Full once built | Whenever you maintain it | Custom code | 🐢 Days to weeks |
| Paid managed APIs | $$$ monthly | Vendor-defined | Live | Vendor-defined | ⏳ Hours |
| Third-party data dumps | Varies | Subset, often stale | Periodic | None | 🕒 Variable |

Pick this Actor when you want broad coverage, server-side filtering, and no pipeline maintenance.

---

## 🚀 How to use

1. 📝 **Sign up.** [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp) (takes 2 minutes).
2. 🌐 **Open the Actor.** Go to the Hugging Face Datasets Scraper page on the Apify Store.
3. 🎯 **Set input.** Configure the input fields in the form (or paste a JSON), then set `maxItems`.
4. 🚀 **Run it.** Click **Start** and let the Actor collect your data.
5. 📥 **Download.** Grab your results in the **Dataset** tab as CSV, Excel, JSON, or XML.

> ⏱️ Total time from signup to downloaded dataset: **3-5 minutes.** No coding required.

---

## 💼 Business use cases

| ### 📊 Data & Analytics     - Build trend reports and dashboards from live source data - Feed BI tools, warehouses, and ML pipelines with structured records - Run periodic snapshots to track changes over time - Compare segments, regions, or categories with consistent fields | ### 🏢 Operations & Strategy     - Monitor competitor moves, pricing, and inventory shifts - Build internal directories and lookup tools backed by current data - Power workflows that depend on fresh source records - Cut manual data-gathering time from hours to minutes |
| --- | --- |
| ### 🎯 Marketing & Growth     - Identify market opportunities and trending topics - Research target audiences and customer personas at scale - Power lead-generation pipelines with verified records - Track sentiment, reviews, or social signals over time | ### 🛠️ Engineering & Product     - Prototype features that need real-world data without owning a crawler - Replace fragile in-house scrapers with a managed Actor - Wire datasets into your apps via the Apify API or webhooks - Skip the proxy, retry, and parsing maintenance entirely |

---

## 🌟 Beyond business use cases

Data like this powers more than commercial workflows. The same structured records support research, education, civic projects, and personal initiatives.

| ### 🎓 Research and academia     - Empirical datasets for papers, thesis work, and coursework - Longitudinal studies tracking changes across snapshots - Reproducible research with cited, versioned data pulls - Classroom exercises on data analysis and ethical scraping | ### 🎨 Personal and creative     - Side projects, portfolio demos, and indie app launches - Data visualizations, dashboards, and infographics - Content research for bloggers, YouTubers, and podcasters - Hobbyist collections and personal trackers |
| --- | --- |
| ### 🤝 Non-profit and civic     - Transparency reporting and accountability projects - Advocacy campaigns backed by public-interest data - Community-run databases for local issues - Investigative journalism on public records | ### 🧪 Experimentation     - Prototype AI and machine-learning pipelines with real data - Validate product-market hypotheses before engineering spend - Train small domain-specific models on niche corpora - Test dashboard concepts with live input |

## 🤖 Ask an AI assistant about this scraper

Open a ready-to-send prompt about this ParseForge actor in the AI of your choice:

- 💬 [**ChatGPT**](https://chat.openai.com/?q=How%20do%20I%20use%20the%20Hugging%20Face%20Datasets%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🧠 [**Claude**](https://claude.ai/new?q=How%20do%20I%20use%20the%20Hugging%20Face%20Datasets%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🔍 [**Perplexity**](https://perplexity.ai/search?q=How%20do%20I%20use%20the%20Hugging%20Face%20Datasets%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🅒 [**Copilot**](https://copilot.microsoft.com/?q=How%20do%20I%20use%20the%20Hugging%20Face%20Datasets%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)

## ❓ Frequently Asked Questions

### 💳 Do I need a paid Apify plan to run this actor?

No. You can start right now on the free Apify plan, which includes **$5 in free monthly credit**. That is enough to run this actor several times and explore the output before committing to anything. Paid plans unlock higher limits, more concurrent runs, and larger datasets. [Create a free Apify account here](https://console.apify.com/sign-up?fpr=vmoqkp) to get started.

### 🚨 What happens if my run fails or returns no results?

Failed runs are not charged. If the source site changes, proxies get rate-limited, or a specific input matches nothing, re-run the actor or open our [contact form](https://tally.so/r/BzdKgA) and we will investigate. You can also check the run log in the Apify console to see why the run stopped.

### 📏 How many items can I scrape per run?

Free users are limited to **10 items per run** so you can preview the output and confirm the actor works for your use case. Paid users can raise `maxItems` up to **1,000,000** per run. [Upgrade here](https://console.apify.com/sign-up?fpr=vmoqkp) if you need full scale.

### 🕒 How fresh is the data?

Every run fetches live data at the moment of execution. There is no cache or delay: the records you get reflect what the source returned at that moment. Schedule the actor to maintain a rolling snapshot of the data you need.

### 🧑‍💻 Can I call this actor from my own code?

Yes. Apify exposes every actor as a REST endpoint and ships first-class SDKs for [Node.js](https://docs.apify.com/sdk/js) and [Python](https://docs.apify.com/sdk/python). You can start a run, read the dataset, and handle webhooks from your own app in a few lines. All you need is your Apify API token.

### 📤 How do I export the data?

Every Apify dataset can be downloaded in one click from the console as CSV, JSON, JSONL, Excel, HTML, XML, or RSS. You can also pull results programmatically via the [Apify API](https://docs.apify.com/api/v2) or stream them into BigQuery, S3, and other destinations through built-in integrations.

### 📅 Can I schedule the actor to run automatically?

Yes. Use the Apify scheduler to run the actor on any cadence, from hourly to monthly. Results are saved to your dataset and can be delivered to webhooks, email, Slack, cloud storage, or automation tools such as Zapier and Make.

---

## 🔌 Integrate with any app

Hugging Face Datasets Scraper connects to any cloud service via [Apify integrations](https://apify.com/integrations):

- [**Make**](https://docs.apify.com/platform/integrations/make) - Automate multi-step workflows
- [**Zapier**](https://docs.apify.com/platform/integrations/zapier) - Connect with 5,000+ apps
- [**Slack**](https://docs.apify.com/platform/integrations/slack) - Get run notifications in your channels
- [**Airbyte**](https://docs.apify.com/platform/integrations/airbyte) - Pipe results into your warehouse
- [**GitHub**](https://docs.apify.com/platform/integrations/github) - Trigger runs from commits and releases
- [**Google Drive**](https://docs.apify.com/platform/integrations/drive) - Export datasets straight to Sheets

You can also use webhooks to trigger downstream actions when a run finishes. Push fresh data into your product backend, or alert your team in Slack.

---

## 💡 More ParseForge Actors

- [Crunchbase Scraper](https://apify.com/parseforge/crunchbase-scraper) - Extract startup data, investor info, and funding rounds
- [Etsy Scraper](https://apify.com/parseforge/etsy-scraper) - Collect product listings, prices, and seller ratings
- [SEC 13F Holdings Scraper](https://apify.com/parseforge/sec-13f-holdings-scraper) - Monitor institutional investor portfolios
- [Indeed Scraper](https://apify.com/parseforge/indeed-scraper) - Extract job postings and applicant insights
- [Redfin Scraper](https://apify.com/parseforge/redfin-scraper) - Collect real estate listings and price history

Browse our complete collection of [data extraction tools](https://apify.com/parseforge) for more.

## 🚀 Ready to Start?

[Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp) and collect your first 100 datasets for free. No coding, no setup.

## 🆘 Need Help?

- Check the FAQ section above for common questions
- Visit the [Apify support page](https://docs.apify.com) for documentation and tutorials
- Contact us to request a new scraper, propose a custom project, or report an issue at [Tally contact form](https://tally.so/r/BzdKgA)

## ⚠️ Disclaimer

> This Actor is an independent tool and is not affiliated with, endorsed by, or sponsored by Hugging Face or any of its subsidiaries. All trademarks mentioned are the property of their respective owners.

---

## 🔗 Recommended Actors

- [**🔍 Google Search Scraper**](https://apify.com/parseforge/google-search-scraper) - Multi-engine SERP results with country and language targeting
- [**🗺️ Nominatim OSM Scraper**](https://apify.com/parseforge/nominatim-osm-scraper) - Geocode addresses via OpenStreetMap
- [**📊 Indexmundi Scraper**](https://apify.com/parseforge/indexmundi-scraper) - Global demographic and economic indicators
- [**📰 RAG Web Browser**](https://apify.com/parseforge/rag-web-browser) - Crawl and extract clean text from any URL for AI retrieval
- [**🌐 Website Content Crawler**](https://apify.com/parseforge/website-content-crawler) - Crawl entire sites and export structured content

> 💡 **Pro Tip:** browse the complete [ParseForge collection](https://apify.com/parseforge) for more reference-data scrapers.