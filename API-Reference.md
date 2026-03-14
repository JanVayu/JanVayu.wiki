# API Reference

All API endpoints are Netlify Functions accessible at `https://www.janvayu.in/.netlify/functions/{name}`.

---

## GET `/reddit-feed`

Returns air quality-related Reddit posts.

**Query Parameters:**
| Param | Default | Description |
|-------|---------|-------------|
| `filter` | `all` | Filter by subreddit: `india`, `delhi`, `indianews`, `environment`, `worldnews` |

**Response:**
```json
{
  "posts": [
    {
      "platform": "reddit",
      "sub": "delhi",
      "title": "AQI crosses 400 in parts of Delhi",
      "author": "username",
      "url": "https://reddit.com/r/delhi/...",
      "score": 142,
      "comments": 87,
      "created": 1710000000000,
      "text": "First 200 chars of post...",
      "thumbnail": "https://..."
    }
  ],
  "count": 40,
  "source": "reddit-proxy",
  "served_from": "cache",
  "fetched_at": "2026-03-14T12:00:00.000Z"
}
```

---

## GET `/twitter-feed`

Returns air quality-related tweets via Nitter RSS proxies.

**Response:**
```json
{
  "posts": [
    {
      "text": "Tweet text content",
      "description": "Full description",
      "link": "https://x.com/user/status/...",
      "date": "Sat, 14 Mar 2026 12:00:00 GMT",
      "author": "username",
      "source": "twitter"
    }
  ],
  "count": 30,
  "source": "nitter-rss",
  "served_from": "cache"
}
```

---

## GET `/news-proxy`

Returns air quality news articles from Google News RSS.

**Query Parameters:**
| Param | Default | Description |
|-------|---------|-------------|
| `category` | `all` | Filter: `delhi`, `pollution`, `cpcb`, `stubble`, `clean` |

**Response:**
```json
{
  "articles": [
    {
      "title": "Article headline",
      "link": "https://news.source.com/...",
      "date": "Sat, 14 Mar 2026 12:00:00 GMT",
      "source": "The Hindu",
      "snippet": "First 200 chars...",
      "category": "Delhi Air Quality"
    }
  ],
  "count": 50,
  "categories": ["Delhi Air Quality", "India Pollution", "CPCB Air Quality", "Stubble Burning", "Clean Air India"],
  "served_from": "cache"
}
```

---

## GET `/instagram-feed`

Returns air quality Instagram posts via RSS Bridge proxies.

**Response:**
```json
{
  "posts": [
    {
      "title": "Post caption",
      "content": "Full content (300 chars max)",
      "link": "https://instagram.com/p/...",
      "date": "2026-03-14T12:00:00Z",
      "author": "username",
      "image": "https://...",
      "source": "instagram"
    }
  ],
  "count": 30,
  "source": "rss-bridge",
  "served_from": "cache"
}
```

If no posts are available, returns curated hashtag links as fallback:
```json
{
  "posts": [],
  "fallback": true,
  "curated_links": [
    { "hashtag": "#delhiairquality", "url": "https://www.instagram.com/explore/tags/delhiairquality/" }
  ]
}
```

---

## GET `/feed-status`

Returns the status and timestamps of the server-side feed system.

**Response:**
```json
{
  "last_updated": "2026-03-14T12:00:00.000Z",
  "schedule": "Feeds every 4 hours, email digest daily at 8 AM IST",
  "log": {
    "started": "2026-03-14T12:00:00.000Z",
    "results": {
      "reddit": { "ok": true, "count": 40 },
      "twitter": { "ok": true, "count": 15 },
      "news": { "ok": true, "count": 477 },
      "instagram": { "ok": true, "count": 5 }
    },
    "completed": "2026-03-14T12:00:30.000Z"
  },
  "email_log": {
    "time": "2026-03-14T02:30:00.000Z",
    "subscribers": 12,
    "sent": 12,
    "failed": 0
  },
  "server_time": "2026-03-14T16:00:00.000Z"
}
```

---

## POST `/subscribe`

Manages email subscriptions for daily AQI digests.

### Subscribe

**Request:**
```json
{
  "email": "user@example.com",
  "cities": ["delhi", "mumbai"],
  "threshold": 200
}
```

**Response:**
```json
{
  "ok": true,
  "message": "Subscribed! You'll get daily AQI digests for delhi, mumbai when AQI exceeds 200."
}
```

### Unsubscribe

**Request:**
```json
{
  "email": "user@example.com",
  "action": "unsubscribe"
}
```

**Response:**
```json
{
  "ok": true,
  "message": "Unsubscribed successfully"
}
```

**Available cities:** `delhi`, `mumbai`, `kolkata`, `chennai`, `bangalore`, `hyderabad`, `lucknow`, `patna`, `gurgaon`, `noida`

**Threshold options:** `100` (Moderate), `200` (Poor), `300` (Very Poor)

---

## CORS

All endpoints return these headers:
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Headers: Content-Type
Content-Type: application/json
```

All endpoints support `OPTIONS` preflight requests (returns 204).

## Caching

| Endpoint | Cache-Control |
|----------|--------------|
| reddit-feed | `public, max-age=600` (10 min) |
| twitter-feed | `public, max-age=600` (10 min) |
| news-proxy | `public, max-age=900` (15 min) |
| instagram-feed | `public, max-age=1800` (30 min) |
| feed-status | `public, max-age=60` (1 min) |

## `served_from` Field

All feed endpoints include a `served_from` field:
- `"cache"` — data served from Netlify Blobs (pre-fetched by scheduled function)
- `"live"` — data fetched in real-time (Blobs cache was empty or unavailable)
