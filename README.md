# G2 Reviews Scraper

Extract structured data from [G2.com](https://G2.com) — G2.com product review pages for star ratings, pros and cons, reviewer role, company size, and publish dates. Supports incremental monitoring so recurring runs return only new and updated reviews — fast, lightweight results ready for AI agents and no-code workflows.

**[G2 Reviews Scraper on Apify →](https://apify.com/blackfalcondata/g2-reviews-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from G2.com on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from G2.com.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "startUrls": [
    "https://www.g2.com/products/apify"
  ],
  "productSlugs": [
    "apify",
    "slack"
  ],
  "maxReviewsPerProduct": 25
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `startUrls` | array | `[]` | Paste G2 product or review-page URLs, e.g. https://www.g2.com/products/apify or https://www.g2.com/products/apify/reviews. Each URL becomes one product. Required if no productSlugs provided. |
| `productSlugs` | array | `[]` | Bare G2 product slugs (the part after /products/ in the URL), e.g. "apify", "slack". Required if no startUrls provided. |
| `maxReviewsPerProduct` | integer | `500` | Maximum reviews to fetch per product (newest first). The source caps this at 5000 regardless of the value entered. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `incrementalMode` | boolean | `false` | Compare against previous run state. stateKey is optional — defaults to an identifier derived from the resolved product set so different product selections never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked product set. Leave empty to auto-generate from the resolved products. |
| `emitUnchanged` | boolean | `false` | When Incremental Mode is on, also emit reviews that haven't changed since the last run (default: only NEW/UPDATED are emitted). |
| `emitExpired` | boolean | `false` | When Incremental Mode is on, also emit reviews that were previously tracked but no longer appear in the fetched window. |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `notificationLimit` | integer | `5` | Maximum number of reviews included in each notification message (1–20). |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED reviews. Has no effect outside incremental mode. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results. Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every listing returns the same 18-field schema. Missing values are `null` — never omitted.

- `reviewId`
- `reviewUrl`
- `portalUrl`
- `productSlug`
- `productName`
- `reviewTitle`
- `publishedAt`
- `rating`
- `reviewerName`
- `reviewerRole`
- `companySize`
- `likeBest`
- `dislike`
- `problemsSolved`
- `source`
- `contentHash`
- `scrapedAt`
- `changeType`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "reviewId": "apify-review-13120226",
  "reviewUrl": "https://www.g2.com/products/apify/reviews/apify-review-13120226",
  "portalUrl": "https://www.g2.com/products/apify/reviews",
  "productSlug": "apify",
  "productName": "Apify",
  "reviewTitle": "Delivers What It Promises: Easy MCP Integration and Accessible Documentation",
  "publishedAt": "2026-07-16T20:53:23.000Z",
  "rating": 5,
  "reviewerName": "VISHAL R.",
  "reviewerRole": "User",
  "companySize": "Myself Only",
  "likeBest": "It just does whats promised, for using the actors, integrating over mcp, documentations for easy access and learning, all does its best, i would say actors publised few sometimes f…"
}
```

*Truncated — full records contain 18 fields. See Output fields for the complete schema.*

**[Try G2 Reviews Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/g2-reviews-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.005 |
| Result | $0.001 |

See the [actor on Apify](https://apify.com/blackfalcondata/g2-reviews-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape G2.com?**
Use this actor on Apify to extract structured data from G2.com. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get G2.com data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape G2.com?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check G2.com's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [G2 Reviews Scraper](https://apify.com/blackfalcondata/g2-reviews-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 07*
