# Sales Performance Dashboard

A lightweight client-side dashboard for tracking sales KPIs — built with vanilla JS and Chart.js, no backend required.

I built this while working as a frontend dev for a small SaaS company. We were paying for a BI tool that nobody really used because it was too slow and had too many options. So I put this together over a weekend as a proof of concept: give the sales team the five numbers they actually care about, on one page, fast.

It ended up being used in the company's weekly reviews for about eight months before we migrated to a proper data platform. That migration process — watching actual data engineers structure pipelines and build models — was honestly what made me want to make the jump myself.

---

## What's in it

One HTML file. No build step, no dependencies to install, no framework. Open it in a browser and it works.

**Charts:**
- Monthly revenue bar chart (last 10 months)
- Revenue breakdown by category (donut)
- Weekly order volume (line)

**KPI cards:** Total revenue, order count, average order value, conversion rate, active customers

---

## Stack

Vanilla JS · Chart.js 4.4 · CSS custom properties · No framework

---

## Running it

```bash
# Just open the file
open index.html

# Or serve it locally
npx serve .
```

---

## Notes

The data in here is hardcoded/dummy — in the real version this was hooked up to a Google Sheets export via a simple fetch call. I stripped that part out before putting this on GitHub since the sheet had actual customer data in it.

If you want to connect it to a live data source the fetch would go in the `<script>` block — the chart objects are all in scope so you can update them directly after fetching.

---

*This repo is from my frontend days. The more recent work is in the data science projects.*
