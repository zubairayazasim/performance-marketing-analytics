# performance-marketing-analytics

> Ad tracking and funnel attribution system — built by **Zubair Ayaz Asim** ([@zubairayazasim](https://github.com/zubairayazasim)), software engineer and performance marketing operator.

## What this does

Aggregates paid campaign data across ad platforms, tracks user journeys through conversion funnels, and calculates channel-level attribution for ROAS and CAC analysis.

## Core features

- Multi-channel ingestion (Meta Ads, Google Ads, TikTok via webhooks / API sync)
- UTM parameter parsing and session stitching
- Funnel stage tracking: Impression → Click → Lead → Qualified → Sale
- ROAS calculation per campaign, ad set, creative
- CAC breakdown by channel and funnel step
- Daily/weekly performance digest (email or webhook)

## Stack

- **Backend:** Node.js, Express
- **Database:** MongoDB (event storage), Redis (session cache)
- **Visualization:** React dashboard (lightweight)
- **Integrations:** Meta Marketing API, Google Ads API, webhook receivers
- **Notifications:** Slack webhook, email (SendGrid)

## Why I built this

Running paid acquisition for multiple ventures, I needed a single attribution layer that wasn't locked to one ad platform. This is that layer — it treats all platforms as data sources and does the math in one place.

## Author

**Zubair Ayaz Asim** — operator, software engineer, performance marketing practitioner.
- GitHub: [github.com/zubairayazasim](https://github.com/zubairayazasim)
- LinkedIn: [linkedin.com/in/zubairayazasim](https://www.linkedin.com/in/zubairayazasim)
