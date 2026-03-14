# Deployment Guide

JanVayu is deployed on Netlify with automatic builds from the `main` branch.

## Prerequisites

- Node.js 18+
- npm
- [Netlify CLI](https://docs.netlify.com/cli/get-started/) (`npm i -g netlify-cli`)
- A [Netlify](https://netlify.com) account
- A [WAQI API token](https://aqicn.org/data-platform/token/) (free tier)

## Quick Start (Local Development)

```bash
# Clone the repository
git clone https://github.com/Varnasr/JanVayu.git
cd JanVayu

# Install dependencies
npm install

# Start local dev server
netlify dev
```

This starts a local server at `http://localhost:8888` with Netlify Functions emulation.

## Environment Variables

Set these in Netlify Dashboard → Site Settings → Environment Variables:

| Variable | Required | Description |
|----------|----------|-------------|
| `BLOB_TOKEN` | Yes | Netlify Personal Access Token for Blob store |
| `NETLIFY_SITE_ID` | Yes | Your Netlify site ID |
| `RESEND_API_KEY` | For email | Resend API key for daily digest emails |
| `RESEND_FROM` | For email | Verified sender email (e.g. `JanVayu <alerts@janvayu.in>`) |

### How to get BLOB_TOKEN

1. Go to [Netlify User Settings → Applications](https://app.netlify.com/user/applications)
2. Create a new Personal Access Token
3. Set it as `BLOB_TOKEN` in your site's environment variables

### How to get NETLIFY_SITE_ID

1. Go to your Netlify site dashboard
2. Site Settings → General → Site ID
3. Copy the ID string

## Deploying to Netlify

### Option 1: Git-based Deploy (Recommended)

1. Fork/clone the repo to your GitHub account
2. Go to [Netlify](https://app.netlify.com) → Add New Site → Import from Git
3. Select the repository
4. Build settings:
   - **Build command:** (leave empty — no build step)
   - **Publish directory:** `.`
5. Set environment variables (see above)
6. Deploy

Every push to `main` triggers an automatic redeploy.

### Option 2: CLI Deploy

```bash
# Login to Netlify
netlify login

# Link to existing site (or create new)
netlify link
# or
netlify init

# Deploy to production
netlify deploy --prod
```

## Custom Domain Setup

1. Netlify Dashboard → Domain Settings → Add custom domain
2. Add `www.janvayu.in` and `janvayu.in`
3. Configure DNS at your registrar:
   - `A` record: `75.2.60.5` (Netlify load balancer)
   - `CNAME` for www: `your-site.netlify.app`
4. Enable HTTPS (automatic via Let's Encrypt)

The `CNAME` file in the repo root tells Netlify about the custom domain.

## Scheduled Functions (Cron Jobs)

Scheduled functions are configured in `netlify.toml`:

```toml
[functions."scheduled-fetch"]
schedule = "0 */4 * * *"

[functions."daily-digest"]
schedule = "30 2 * * *"
```

These run automatically after deployment. Verify they're working:

```bash
curl https://www.janvayu.in/.netlify/functions/feed-status | jq .
```

## Monitoring & Troubleshooting

### Check Function Logs

```bash
# Via CLI
netlify functions:log scheduled-fetch

# Or view in Dashboard → Functions → select function → Logs
```

### Common Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| Feeds returning empty | Blobs not configured | Set `BLOB_TOKEN` and `NETLIFY_SITE_ID` |
| Email digest not sending | Missing Resend keys | Set `RESEND_API_KEY` and `RESEND_FROM` |
| Twitter feed empty | All Nitter instances down | This is expected; Nitter uptime is unreliable |
| 429 errors in logs | Reddit rate limiting | Normal — scheduled function handles retries |
| Map not loading | WAQI token issue | Check token at `https://api.waqi.info/feed/delhi/?token=YOUR_TOKEN` |

### Health Check

Visit the feed status endpoint to verify all systems:

```
https://www.janvayu.in/.netlify/functions/feed-status
```

A healthy response shows `"ok": true` for each feed type and a recent `last_updated` timestamp.

## Updating

```bash
git pull origin main
# Netlify auto-deploys on push to main
# For manual deploy:
netlify deploy --prod
```

No build step is required — the site is a single HTML file served directly.
