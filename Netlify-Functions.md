# Netlify Functions

JanVayu uses 8 Netlify Functions for server-side feed aggregation, caching, and email delivery.

## Overview

| Function | Type | Schedule | Purpose |
|----------|------|----------|---------|
| `scheduled-fetch.mjs` | Scheduled | Every 4 hours | Fetches all social/news feeds |
| `daily-digest.mjs` | Scheduled | Daily 2:30 AM UTC (8 AM IST) | Sends AQI email digests |
| `reddit-feed.js` | On-demand | — | Serves Reddit posts |
| `twitter-feed.js` | On-demand | — | Serves Twitter/X posts |
| `news-proxy.js` | On-demand | — | Serves news articles |
| `instagram-feed.js` | On-demand | — | Serves Instagram posts |
| `feed-status.js` | On-demand | — | Reports system health |
| `subscribe.js` | On-demand | — | Manages email subscriptions |
| `blob-store.js` | Shared module | — | Netlify Blobs store helper |

## Scheduled Functions

### `scheduled-fetch.mjs`

**Schedule:** `0 */4 * * *` (every 4 hours)

This is the core data aggregation function. It:

1. Fetches Reddit posts from 5 subreddits (india, delhi, indianews, environment, worldnews)
2. Fetches tweets via Nitter RSS instances (tries 5 instances, 7 hashtags, 3 search queries)
3. Fetches news from 5 Google News RSS feeds
4. Fetches Instagram posts via RSS Bridge instances (6 hashtags, 2 accounts)
5. All 4 fetches run in parallel via `Promise.allSettled`
6. Results are stored in Netlify Blobs (`janvayu-feeds` store)
7. A fetch log with timestamps and counts is written to Blobs

**Blob keys written:**
- `reddit` — Reddit posts JSON
- `twitter` — Twitter posts JSON
- `news` — News articles JSON
- `instagram` — Instagram posts JSON
- `last-fetch-log` — Fetch results summary
- `last-fetch-time` — ISO timestamp string

### `daily-digest.mjs`

**Schedule:** `30 2 * * *` (2:30 AM UTC = 8:00 AM IST)

1. Reads all subscribers from `janvayu-subscribers` Blob store
2. Fetches live AQI from WAQI API for each subscriber's cities
3. Builds personalized HTML emails with:
   - Color-coded AQI table
   - Alert banner (if any city exceeds threshold)
   - PM2.5 and PM10 readings
   - Health advisory
   - Links to janvayu.in
4. Sends via Resend API
5. Writes email log to `janvayu-feeds` store (`last-email-log` key)

## On-Demand Functions

### Cache-First Pattern

All feed functions follow the same pattern:

```javascript
// 1. Try Blobs cache
const store = getBlobStore("janvayu-feeds");
const cached = await store.get("reddit", { type: "json" });
if (cached && cached.posts.length > 0) {
  return { ...cached, served_from: "cache" };
}

// 2. Fallback: live fetch
const data = await fetchLive();
return { ...data, served_from: "live" };
```

### `blob-store.js`

Shared helper that creates Netlify Blob stores with explicit configuration:

```javascript
function getBlobStore(name) {
  const siteID = process.env.NETLIFY_SITE_ID;
  const token = process.env.BLOB_TOKEN;
  if (siteID && token) {
    return getStore({ name, siteID, token, consistency: "strong" });
  }
  return getStore({ name, consistency: "strong" });
}
```

This is needed because Netlify Blobs auto-detection doesn't always work in deployed functions. The explicit `siteID` and `token` configuration ensures reliability.

## Environment Variables

| Variable | Used By | Description |
|----------|---------|-------------|
| `BLOB_TOKEN` | All functions | Netlify PAT for Blob store access |
| `NETLIFY_SITE_ID` | All functions | Site ID for Blob store |
| `RESEND_API_KEY` | daily-digest | Resend API key for email sending |
| `RESEND_FROM` | daily-digest | Verified sender address |

## Local Development

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Link to your Netlify site
netlify link

# Start local dev server (emulates functions)
netlify dev

# Test a specific function
curl http://localhost:8888/.netlify/functions/feed-status
```

## Monitoring

Check function health via the feed-status endpoint:

```bash
curl https://www.janvayu.in/.netlify/functions/feed-status | jq .
```

Or view logs in the Netlify dashboard under **Functions** → **Logs**.
