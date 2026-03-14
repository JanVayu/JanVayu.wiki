# Data Sources

JanVayu integrates 160+ verified public data sources. This page documents the primary sources used across the platform.

## Real-Time AQI Data

| Source | Type | API | Rate Limit | Used For |
|--------|------|-----|-----------|----------|
| [WAQI](https://waqi.info) | Real-time AQI | REST API (free tier) | ~1000 req/day | Dashboard, map, alerts |
| [CPCB CAAQMS](https://app.cpcbccr.com/ccr/) | Official AQI | Web scraping | — | Verification, backup |
| [IQAir](https://iqair.com) | Air quality rankings | Annual report | — | Statistics, rankings |

### WAQI API Details

- **Token:** Public free-tier key (embedded in client code)
- **Endpoint:** `https://api.waqi.info/feed/{city}/?token={token}`
- **Data returned:** AQI, PM2.5, PM10, O3, NO2, SO2, CO, temperature, humidity
- **Refresh:** Every 10 minutes (client-side)
- **Cities monitored:** Delhi, Mumbai, Kolkata, Chennai, Bengaluru, Hyderabad, Lucknow, Patna, Gurgaon, Noida, Ahmedabad, Pune, Jaipur, Chandigarh, Varanasi, Agra

## Health & Research Data

| Source | Type | Access | Used For |
|--------|------|--------|----------|
| [Lancet Countdown 2025](https://lancetcountdown.org) | Annual health report | Open access | Mortality stats, economic costs |
| [IHME Global Burden of Disease](https://vizhub.healthdata.org/gbd-results/) | Health burden data | Free | DALYs, disease attribution |
| [Harvard T.H. Chan School](https://www.hsph.harvard.edu) | Research papers | Open access | PM2.5 health impacts |
| [Karolinska Institute](https://ki.se) | Epidemiological studies | Open access | Respiratory disease data |
| [WHO Air Quality Guidelines](https://www.who.int/publications) | Standards | Free | Reference thresholds |

## Policy & Legal Data

| Source | Type | Access | Used For |
|--------|------|--------|----------|
| [PRANA Portal](https://prana.cpcb.gov.in/) | NCAP tracking | Free | City action plan progress |
| [Indian Kanoon](https://indiankanoon.org/) | Court orders | Free | NGT, Supreme Court orders |
| [MoEFCC](https://moef.gov.in) | Policy documents | Free | NCAP, regulations |
| [GRAP Notifications](https://cpcb.nic.in) | Emergency measures | Free | GRAP stage tracking |

## Social Media & News

| Source | Proxy Method | Refresh | Used For |
|--------|-------------|---------|----------|
| Reddit (5 subreddits) | Netlify Function (server-side) | Every 4 hours | Social feed, citizen voices |
| Twitter/X (7 hashtags) | Nitter RSS instances | Every 4 hours | Social feed |
| Google News (5 feeds) | Netlify Function (RSS proxy) | Every 4 hours | News feed, dashboard |
| Instagram (6 hashtags) | RSS Bridge instances | Every 4 hours | Social feed |

### Reddit Subreddits Monitored

- `r/india` — air pollution, AQI, smog, PM2.5
- `r/delhi` — pollution, AQI, smog, air quality
- `r/indianews` — air pollution, NCAP, AQI
- `r/environment` — India air pollution
- `r/worldnews` — India air pollution

### Twitter/X Hashtags Tracked

`#DelhiAirQuality` · `#DelhiPollution` · `#DelhiSmog` · `#AirQualityIndex` · `#DelhiAir` · `#StubbleBurning` · `#CleanAirIndia`

### Google News Feeds

- Delhi air quality
- India pollution AQI
- CPCB air quality
- Stubble burning pollution
- Clean air India NCAP

## Geospatial Data

| Source | Type | Access | Used For |
|--------|------|--------|----------|
| [OpenStreetMap](https://www.openstreetmap.org) | Map tiles | Free (attribution) | Interactive map base layer |
| [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/) | Fire detection | Free | Crop burning correlation |

## Data Licensing

- **WAQI API:** Free tier, attribution required
- **Lancet/IHME:** Open access, academic citation required
- **OpenStreetMap:** ODbL license, attribution required
- **Court orders:** Public domain (Indian government publications)
- **News articles:** Linked with attribution, not reproduced in full
- **Social media posts:** Embedded/linked, not stored permanently
