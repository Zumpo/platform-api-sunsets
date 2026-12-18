# Platform API Sunsets & Quota Watch (2026-2028)

Machine-readable JSON dataset and subscribable iCalendar (`.ics`) feed tracking breaking deprecation deadlines, rolling version windows, daily quota walls, and metered pricing shifts across **Social, Paid Ads, Messaging, and Commerce APIs**.

**Interactive Web Tracker:** [zumpo.io/tools/api-sunset-tracker](https://zumpo.io/tools/api-sunset-tracker)

## Subscribe in Your Calendar (30-Day Alerts)

Import the raw `.ics` URL into Google Calendar, Apple Calendar, or Outlook to get automatic 30-day reminders before every fixed API sunset deadline:

```text
https://raw.githubusercontent.com/Zumpo/platform-api-sunsets/main/calendar/platform-api-sunsets.ics
```

## Consume the JSON Dataset

Fetch [`data/sunsets.json`](./data/sunsets.json) in CI checks, internal developer portals, or Slack/Discord cron bots:

```text
https://raw.githubusercontent.com/Zumpo/platform-api-sunsets/main/data/sunsets.json
```

## Tracked Deadlines & Quotas (Last Verified: 2026-12-18)

| Platform | API | Category | Version | Sunset / Window | Quota or Metered Pricing Note |
| --- | --- | --- | --- | --- | --- |
| [TikTok Ads](https://zumpo.io/tiktok-ads-api) | TikTok Marketing API v1.3 | Paid Ads | `v1.3` | **2027-01-01** | App-level QPS throttling on /open_api/v1.3/ plus 1,000 events per batch ceiling on TikTok Events API v1.3. |
| [The Trade Desk](https://zumpo.io/the-trade-desk-api) | The Trade Desk Platform API v3 | Paid Ads | `v3 (OpenTTD)` | **2027-01-11** | Partner advertiser queries cap at 250 records/page; OpenTTD API tokens expire between 1 week and 1 year. |
| [Google Ads](https://zumpo.io/google-ads-api) | Google Ads API v25 | Paid Ads | `v25` | **2027-08-01** | Daily operations limits by developer access tier, per-CID GAQL reporting throttles, and 2,000-event batch bounds on Data Manager. |
| [Reddit Ads](https://zumpo.io/reddit-ads-api) | Reddit Ads API v3 | Paid Ads | `v3` | **2027-09-30** | App-level weighted rate-limit policies enforced per endpoint group without a fixed per-tenant daily quota ceiling. |
| [HubSpot](https://zumpo.io/hubspot-api) | HubSpot CRM API v3 (DBV Transition) | Commerce | `v3 / 2026-09 DBV` | **2027-09-30** | 100 requests per 10 seconds per account OAuth burst ceiling alongside daily plan call limits. |
| [Shopify](https://zumpo.io/shopify-api) | Shopify Admin API 2026-10 | Commerce | `2026-10` | **2027-10-16** | Per-shop GraphQL query cost leaky bucket and restore rate rather than a flat request-per-minute ceiling. |
| [LinkedIn](https://zumpo.io/linkedin-api) | LinkedIn Marketing & Community API (YYYYMM) | Social | `202611` | **2027-11-16 (1-yr window)** | Daily app-level and member-level quotas reset at midnight UTC; sunset versions fail with HTTP 426 Upgrade Required. |
| [Meta (Instagram & Facebook)](https://zumpo.io/instagram-api) | Meta Graph & Marketing API | Social | `v26.0` | **2-year release lifecycle** | 200 calls/user/hour standard limit, Business Use Case (BUC) CPU/total-time headers, and 100 Instagram API posts per 24-hour rolling window. |
| [YouTube](https://zumpo.io/youtube-api) | YouTube Data API v3 | Social | `v3` | **Daily unit quota (10,000/day)** | 10,000-unit default daily project quota; a single videos.insert upload costs 1,600 units (~6 uploads/day before quotaExceeded) plus separate uploadLimitExceeded per channel. |
| [X (Twitter)](https://zumpo.io/twitter-api) | X API v2 Publishing & Engagement | Social | `v2` | **Metered publishing tier** | Metered live publishing tariffs: $0.015 per plain text post vs $0.200 per post with URL (t.co links count as 23 chars); 100 posts/15-min window limit. |
| [WhatsApp](https://zumpo.io/whatsapp-api) | WhatsApp Cloud API (Meta Graph v26.0) | Messaging | `v26.0` | **Pair rate limit 131056** | Error 131056 enforces a per-pair rate limit between one business phone number and one recipient (~1 msg/6s) without blocking other recipients; error 131048 halts spam retries. |
| [Klaviyo](https://zumpo.io/klaviyo-api) | Klaviyo API (Date Revisions) | Commerce | `2026-10-15` | **2028-10-15 (2-yr window)** | Up to 3,500 requests/minute per account with burst/steady endpoint tiers and unique_id event deduplication. |

## Contributing

Spotted a new platform deprecation announcement, shifted cutoff date, or API pricing tier change? Open a Pull Request updating [`data/sunsets.json`](./data/sunsets.json) with a link to the official provider changelog or developer notice.

## Shield Your App from Upstream Version Churn

[Zumpo](https://zumpo.io) exposes a single unified API & Hosted OAuth 2.1 MCP server across 50+ social, paid ads, CAPI, messaging, and CRM platforms — handling upstream version upgrades centrally behind [`@zumpo/sdk`](https://www.npmjs.com/package/@zumpo/sdk). Your first 2 connected accounts are free permanently (live X publishing billed separately).

## License

MIT
