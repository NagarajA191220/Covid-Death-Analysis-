# 🦠 COVID-19 Global Deaths Dashboard

> A fully self-contained, zero-dependency epidemiological analytics dashboard — open the HTML file and it just works.

![Dark Theme](https://img.shields.io/badge/theme-dark-0d1318?style=flat-square)
![Data](https://img.shields.io/badge/data-embedded-00d4ff?style=flat-square)
![Countries](https://img.shields.io/badge/countries-224-06d6a0?style=flat-square)
![Rows](https://img.shields.io/badge/data%20points-549k-ffd166?style=flat-square)
![Size](https://img.shields.io/badge/file%20size-351KB-a78bfa?style=flat-square)
![No Server](https://img.shields.io/badge/server-none-ff4d6d?style=flat-square)

---

## ✨ Features

### 📊 Five Interactive Charts
| Chart | Description |
|---|---|
| **Global Trend Line** | 7-day rolling average of deaths per million across all countries |
| **Peak Rate Bar** | Top 10 countries by single highest-day death rate per million |
| **Cumulative Bar** | Top 10 countries by total summed deaths per million over the period |
| **Wave Comparison** | Multi-country overlay line chart — click tags to toggle countries on/off |
| **Regional Heatmap** | Continent × year grid with heat-scaled cells showing average death rate |

### 🔢 KPI Cards
- **Countries Tracked** — total entities with recorded death data
- **Peak Single-Day Rate** — highest ever recorded rate, with country and date
- **Global Average Rate** — mean daily deaths per million across all non-zero days
- **Full Date Span** — dataset coverage from first to last data point

### 🎛️ Filter Panel
- **Country multi-select** — filter all charts to specific countries
- **Date range pickers** — narrow any chart to a custom time window
- **View mode toggle** — switch between Individual Countries and By Continent aggregates
- **Apply / Reset** buttons for one-click filter management

---

## 🚀 Usage

**No installation. No server. No dependencies to install.**

1. Download `covid19_dashboard.html`
2. Open it in any modern browser (Chrome, Firefox, Edge, Safari)
3. That's it — the full dataset decompresses and renders automatically

The file works completely offline after the initial load of two CDN scripts (Chart.js + Google Fonts). If you need full offline capability, see [Offline Mode](#offline-mode) below.

---

## 🏗️ How It Works

The entire OWID COVID-19 dataset (~549,000 rows, 224 countries, Jan 2020 – Feb 2026) is embedded directly inside the HTML file as a **gzip-compressed, base64-encoded JSON blob**.

```
Raw CSV (28 MB)
    ↓  filter to non-zero rows + thin to every 3rd day
Compact JSON (1.2 MB)
    ↓  gzip level 9
Compressed binary (325 KB)
    ↓  base64 encode
Embedded string in HTML (333 KB)
```

On page load, the browser uses the native [`DecompressionStream`](https://developer.mozilla.org/en-US/docs/Web/API/DecompressionStream) API (no library needed) to decompress the data in ~100ms, then Chart.js renders all five visualisations.

**Runtime dependencies (CDN):**
- [Chart.js 4.4.1](https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js)
- [Google Fonts — DM Mono + Syne](https://fonts.google.com)

---

## 📦 Data

| Property | Value |
|---|---|
| **Source** | [Our World in Data (OWID)](https://ourworldindata.org/covid-deaths) |
| **Metric** | New confirmed COVID-19 deaths per million people |
| **Coverage** | 224 countries and territories |
| **Date range** | 9 January 2020 – 1 February 2026 |
| **Original rows** | ~549,000 |
| **Update cadence** | Static snapshot (data frozen at build time) |

The dataset is pre-processed at build time:
- Rows with no ISO-3 country code (aggregate regions) are excluded from bar charts
- Negative values are clamped to zero
- Values are rounded to 3–4 decimal places for size efficiency
- A separate global daily average series is pre-computed and thinned for the trend line

---

## 🎨 Design

| Element | Choice |
|---|---|
| **Theme** | Dark (`#080c10` base) |
| **Accent palette** | Cyan · Crimson · Amber · Emerald · Violet |
| **Display font** | [Syne](https://fonts.google.com/specimen/Syne) — headings & KPIs |
| **Mono font** | [DM Mono](https://fonts.google.com/specimen/DM+Mono) — body & data |
| **Chart library** | [Chart.js 4.4](https://www.chartjs.org/) |
| **Layout** | CSS Grid, fully responsive |

---

## 🔌 Offline Mode

By default the dashboard loads Chart.js and fonts from CDN. To make it work with zero network access:

1. Download [chart.umd.min.js](https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js) and save it next to the HTML file
2. In the HTML, replace:
   ```html
   <script src="https://cdnjs.cloudflare.com/.../chart.umd.min.js"></script>
   ```
   with:
   ```html
   <script src="chart.umd.min.js"></script>
   ```
3. Remove the Google Fonts `<link>` tag (the dashboard will fall back to system monospace fonts)

---

## 🌐 Browser Compatibility

The dashboard requires `DecompressionStream` support for the embedded data to decompress.

| Browser | Min Version |
|---|---|
| Chrome / Edge | 80+ |
| Firefox | 113+ |
| Safari | 16.4+ |

---

## 📁 Repository Structure

```
covid19-dashboard/
├── covid19_dashboard.html   # ← The entire dashboard (open this)
└── README.md
```

---

## 📜 License

Data sourced from [Our World in Data](https://ourworldindata.org/covid-deaths), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Dashboard code is released under the [MIT License](https://opensource.org/licenses/MIT).
