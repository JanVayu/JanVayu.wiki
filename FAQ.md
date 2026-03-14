# Frequently Asked Questions

## General

### What is JanVayu?

JanVayu (जनवायु — "People's Air") is a non-partisan, citizen-led platform that documents India's air quality crisis through real-time monitoring, health research, policy tracking, and public testimony. It is open source and freely accessible at [janvayu.in](https://www.janvayu.in).

### Who created JanVayu?

JanVayu was created by [Varna Srisailam Rallabandi](https://github.com/Varnasr) as a public interest project. It is not affiliated with any government body, political party, NGO, or corporation.

### Is JanVayu free to use?

Yes. JanVayu is completely free, open source (MIT license), and does not track users or show advertisements.

### How is JanVayu different from AQI apps like IQAir?

JanVayu is not just an AQI dashboard. It combines:
- Real-time AQI data
- Health impact research (deaths, diseases, economic costs)
- Policy tracking (NCAP, GRAP, court orders)
- Social media pulse (what citizens are saying)
- News aggregation
- Citizen testimonials
- Email alerts

Most AQI apps only show the number. JanVayu provides the full context.

---

## Technical

### Why is the entire site one HTML file?

This is intentional. A single-file architecture means:
- Zero build step — no Webpack, no React, no compilation
- Instant deployment — push to GitHub, live in seconds
- Easy to fork — copy one file and you have the whole site
- Works offline — save the file and open it locally

See the [Architecture](Architecture) page for details.

### Where does the AQI data come from?

Real-time AQI data comes from the [World Air Quality Index (WAQI)](https://waqi.info) project, which aggregates data from CPCB monitoring stations across India. The data refreshes every 10 minutes.

### Why do social feeds sometimes show no posts?

Social media feeds are fetched server-side every 4 hours. If you see empty feeds, it could be:
1. **Nitter instances down** — Twitter feeds depend on volunteer-run Nitter RSS instances
2. **Reddit rate limiting** — Reddit aggressively blocks non-browser requests
3. **Cache empty** — the scheduled function hasn't run yet after a fresh deploy

Check the [feed status endpoint](https://www.janvayu.in/.netlify/functions/feed-status) for diagnostics.

### How do I set up my own instance?

See the [Deployment Guide](Deployment-Guide). You need:
1. A Netlify account (free tier works)
2. A WAQI API token (free)
3. Fork the repo and deploy

### Does JanVayu use cookies or track users?

No. JanVayu uses `localStorage` for client-side preferences (dark mode, alert settings) only. There are no analytics, no cookies, no tracking pixels, and no third-party scripts beyond the map tile server (OpenStreetMap) and AQI API (WAQI).

---

## Data & Research

### Are the health statistics accurate?

All health statistics are sourced from peer-reviewed research:
- **Mortality data:** Lancet Countdown 2025, IHME Global Burden of Disease
- **Economic costs:** World Bank, Lancet Commission on Pollution and Health
- **Disease burden:** Harvard T.H. Chan School of Public Health, WHO

Each statistic includes its source citation on the platform.

### What does AQI mean?

AQI (Air Quality Index) is a standardized scale:

| AQI Range | Category | Health Impact |
|-----------|----------|---------------|
| 0–50 | Good | Minimal impact |
| 51–100 | Satisfactory | Minor breathing discomfort for sensitive people |
| 101–200 | Moderate | Breathing discomfort for people with lung/heart disease |
| 201–300 | Poor | Breathing discomfort for most people on prolonged exposure |
| 301–400 | Very Poor | Respiratory illness on prolonged exposure |
| 401–500 | Severe | Affects healthy people, serious impact on those with existing diseases |

India uses the National AQI standard set by CPCB, which considers PM2.5, PM10, NO2, SO2, CO, O3, NH3, and Pb.

### Can I use JanVayu data for research?

Yes. JanVayu is open source (MIT license). You may:
- Use any data displayed on the platform
- Fork and modify the code
- Cite JanVayu as a source
- Build on the platform for your own research

Please credit the original data sources (WAQI, Lancet, etc.) in addition to JanVayu.

---

## Contributing

### How can I contribute?

1. **Code:** Check [open issues](https://github.com/Varnasr/JanVayu/issues) or the [Roadmap](Roadmap)
2. **Data:** Suggest new data sources or report inaccuracies
3. **Translations:** Help translate the UI into Indian languages
4. **Testimony:** Share your air quality experience
5. **Research:** Contribute health/policy research with citations

### How do I report a bug?

Open a [Bug Report](https://github.com/Varnasr/JanVayu/issues/new?template=bug_report.md) on GitHub with:
- What you expected to happen
- What actually happened
- Your browser and device
- Screenshots if possible

### How do I suggest a feature?

Open a [Feature Request](https://github.com/Varnasr/JanVayu/issues/new?template=feature_request.md) on GitHub describing:
- The problem you want to solve
- Your proposed solution
- Any examples from other platforms
