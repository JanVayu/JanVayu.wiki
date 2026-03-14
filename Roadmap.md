# JanVayu Roadmap

This roadmap outlines the planned development phases for JanVayu. Track progress on the [GitHub Projects board](https://github.com/Varnasr/JanVayu/projects).

---

## Phase 1: Foundation (Completed)

**Status:** Done

- [x] Single-page real-time AQI dashboard
- [x] 16-city monitoring via WAQI API
- [x] Interactive Leaflet.js map with color-coded AQI markers
- [x] Health impact statistics panel (Lancet Countdown 2025 data)
- [x] Policy tracker (NCAP, GRAP, legal orders)
- [x] Citizen testimonials panel
- [x] Dark mode support
- [x] Mobile-responsive design
- [x] Hindi language support (bilingual headers)
- [x] Favicon and branding

---

## Phase 2: Social & News Integration (Completed)

**Status:** Done

- [x] Server-side feed aggregation (Netlify Functions)
- [x] Reddit feed integration (5 subreddits)
- [x] Twitter/X feed via Nitter RSS proxies
- [x] Google News RSS proxy (5 categories)
- [x] Instagram feed via RSS Bridge
- [x] Netlify Blobs caching layer (4-hour refresh)
- [x] Unified social feed panel with filtering
- [x] Feed health status endpoint
- [x] Scheduled fetch (cron every 4 hours)

---

## Phase 3: Alerts & Communication (Completed)

**Status:** Done

- [x] AQI threshold alerts with sound notifications
- [x] Email subscription system (subscribe.js)
- [x] Daily AQI digest emails via Resend
- [x] Personalized city selection for subscribers
- [x] Color-coded email templates
- [x] Health advisory in digest emails

---

## Phase 4: Data Depth & Analysis (Q2 2026)

**Status:** In Progress

- [ ] Historical AQI trends (Chart.js time series)
- [ ] Year-over-year comparison charts
- [ ] Seasonal pattern analysis (stubble burning correlation)
- [ ] PM2.5 vs PM10 breakdown visualization
- [ ] AQI heatmap (hourly × daily matrix)
- [ ] Export data as CSV/JSON
- [ ] Station-level drill-down (multiple sensors per city)

---

## Phase 5: Community & Engagement (Q3 2026)

**Status:** Planned

- [ ] Citizen reporting form (upload photos + location)
- [ ] Community-sourced AQI reports (low-cost sensor integration)
- [ ] Moderated testimony submission system
- [ ] Multilingual support (Hindi, Tamil, Bengali, Marathi, Telugu)
- [ ] Accessibility audit (WCAG 2.1 AA compliance)
- [ ] PWA support (offline mode, install prompt)
- [ ] Push notifications for severe AQI spikes

---

## Phase 6: Policy & Accountability (Q4 2026)

**Status:** Planned

- [ ] NCAP progress tracker (city-level compliance dashboard)
- [ ] RTI request template generator
- [ ] Legal case timeline (NGT/Supreme Court orders)
- [ ] MP/MLA constituency-level AQI scorecards
- [ ] Industrial pollution source mapping
- [ ] GRAP stage prediction model
- [ ] Automated CPCB data audit (checking for missing stations)

---

## Phase 7: Scale & Impact (2027)

**Status:** Future

- [ ] 50+ cities coverage
- [ ] South Asian expansion (Pakistan, Bangladesh, Nepal)
- [ ] Satellite imagery integration (NASA FIRMS fire data)
- [ ] Machine learning AQI forecast (24h/48h/72h)
- [ ] Hyperlocal AQI (ward-level in metros)
- [ ] API for researchers and journalists
- [ ] Annual State of Air report (automated generation)
- [ ] Partnerships with citizen science organizations

---

## Contributing

We welcome contributions at any phase. See the [GitHub Issues](https://github.com/Varnasr/JanVayu/issues) for open tasks, or propose new ideas via a [Feature Request](https://github.com/Varnasr/JanVayu/issues/new?template=feature_request.md).

Priority areas for contributors:
1. **Data visualization** — Chart.js expertise for Phase 4
2. **Translations** — Hindi, Tamil, Bengali, Marathi for Phase 5
3. **Policy research** — NCAP/GRAP/legal tracking for Phase 6
4. **Low-cost sensors** — Hardware integration for Phase 5
