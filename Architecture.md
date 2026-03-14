# Architecture

JanVayu uses a lightweight, zero-framework architecture with server-side feed aggregation.

## System Overview

```
┌─────────────────────────────────────────────────────────┐
│                     Client (Browser)                    │
│  Single-page HTML app · Chart.js · Leaflet.js · WAQI   │
│                                                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────┐ │
│  │Dashboard │ │   Map    │ │  Social  │ │  Alerts   │ │
│  │  Panel   │ │  Panel   │ │  Feed    │ │  Panel    │ │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └─────┬─────┘ │
│       │             │            │              │       │
│   WAQI API     Leaflet.js   Netlify Fn     localStorage│
│  (direct)     (direct)     (proxied)      (client)     │
└───────┬─────────────┬────────────┬──────────────┬──────┘
        │             │            │              │
        ▼             ▼            ▼              ▼
   waqi.info    tile.osm.org   Netlify CDN    Browser
                                   │
┌──────────────────────────────────▼──────────────────────┐
│                   Netlify Functions                      │
│                                                          │
│  Scheduled (cron)              On-demand (API)           │
│  ┌──────────────────┐   ┌───────────────────────────┐   │
│  │ scheduled-fetch   │   │ reddit-feed.js            │   │
│  │ (every 4 hours)   │   │ twitter-feed.js           │   │
│  │                   │   │ news-proxy.js             │   │
│  │ daily-digest      │   │ instagram-feed.js         │   │
│  │ (8 AM IST daily)  │   │ feed-status.js            │   │
│  └────────┬──────────┘   │ subscribe.js              │   │
│           │              └─────────────┬─────────────┘   │
│           ▼                            ▼                  │
│  ┌─────────────────────────────────────────────┐         │
│  │           Netlify Blobs (Cache)              │         │
│  │  Feeds cached as JSON · Strong consistency   │         │
│  └─────────────────────────────────────────────┘         │
│                                                          │
│  ┌─────────────────────────────────────────────┐         │
│  │         Resend (Email Delivery)              │         │
│  │  Daily AQI digest to subscribers             │         │
│  └─────────────────────────────────────────────┘         │
└──────────────────────────────────────────────────────────┘
```

## Design Decisions

### Single HTML File

The entire front-end is one `index.html` (~10,000+ lines) with inline CSS and JS. This is intentional:

- **Zero build step** — no bundler, no transpiler, no framework
- **Instant deployment** — push to GitHub, Netlify deploys in seconds
- **Full-text searchable** — the entire codebase is one file
- **Offline-friendly** — save the file and it works locally (AQI data needs internet)

### Template-Based Panel System

The UI uses HTML `<template>` elements for lazy rendering:

```html
<template id="tmpl-dashboard">
  <!-- Dashboard panel content -->
</template>
```

When a user navigates to a panel, `showPanel(panelId)` clones the template and inserts it into the DOM. This keeps initial DOM size small.

### Server-Side Feed Aggregation

Social media APIs (Reddit, Twitter, Instagram) and news feeds (Google News RSS) are fetched server-side via Netlify Functions because:

- **CORS** — Reddit and Google News block browser-side requests
- **Rate limiting** — Reddit aggressively 429s browser User-Agents
- **Caching** — Netlify Blobs store pre-fetched results, serving them instantly
- **Reliability** — Nitter/RSS Bridge instances are unreliable; server-side can retry

### Blob Caching Strategy

1. `scheduled-fetch.mjs` runs every 4 hours via Netlify cron
2. It fetches all 4 feed types (Reddit, Twitter, News, Instagram) in parallel
3. Results are written to Netlify Blobs as JSON with strong consistency
4. On-demand API functions read from Blobs first (instant), falling back to live fetch if cache is empty

### Client-Side AQI

The WAQI API is called directly from the browser because:

- It supports CORS natively
- The token is a free-tier public key (read-only, rate-limited by WAQI)
- Real-time freshness matters more than caching for AQI
- The 10-minute refresh cycle is within WAQI's rate limits

## Data Flow

### AQI Data
```
Browser → WAQI API → aqiData object → Dashboard + Map + Alerts
         (every 10 min)
```

### Social/News Feeds
```
scheduled-fetch (cron) → Reddit/Twitter/News/Instagram APIs → Netlify Blobs
                                                                    ↓
Browser → Netlify Function → Blobs (cache hit) → JSON response → UI
                          → Live fetch (cache miss) → JSON response → UI
```

### Email Digest
```
daily-digest (cron) → Read subscribers from Blobs
                   → Fetch AQI from WAQI API
                   → Build HTML email
                   → Send via Resend API
```

## File Structure

```
JanVayu/
├── index.html                          # Entire front-end (SPA)
├── favicon.svg                         # SVG favicon (wind-leaf motif)
├── package.json                        # Node dependencies
├── netlify.toml                        # Build + deploy config
├── .gitignore                          # node_modules/, .netlify/
├── CNAME                               # Custom domain
├── netlify/
│   └── functions/
│       ├── blob-store.js              # Shared: Blobs config helper
│       ├── scheduled-fetch.mjs         # Cron: all feeds every 4h
│       ├── daily-digest.mjs            # Cron: email digest at 8 AM IST
│       ├── reddit-feed.js              # API: Reddit posts
│       ├── twitter-feed.js             # API: Twitter/X posts
│       ├── news-proxy.js               # API: Google News articles
│       ├── instagram-feed.js           # API: Instagram posts
│       ├── feed-status.js              # API: cache status + timestamps
│       └── subscribe.js                # API: email subscribe/unsubscribe
└── .github/
    ├── ISSUE_TEMPLATE/                 # Bug, feature, data templates
    └── PULL_REQUEST_TEMPLATE.md        # PR template
```
