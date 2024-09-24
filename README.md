# Sales Performance Dashboard

A single-file sales dashboard built with vanilla JS and Chart.js. No framework, no build step, no backend — just open `index.html` in a browser.

I built this in the summer of 2024 while working as a frontend developer for a SaaS company. We had a BI tool that cost a few hundred dollars a month and nobody actually used it. It was slow, the interface was cluttered, and the sales team had started doing their Monday reviews off a Google Sheet someone had half-maintained since 2021.

So I put this together over a couple of weekends. Five KPI cards across the top, a monthly revenue bar chart, a category breakdown donut, a weekly orders trend line, and a top products table with trend badges. Dark theme because it was going on a TV in the meeting room and we needed contrast.

It ran in their weekly reviews for about eight months.

---

## What's in it

Everything lives in `index.html`. Chart.js is pulled from a CDN — that's the only external dependency. The layout uses CSS Grid with custom properties for theming.

**KPI cards:** total revenue, order count, average order value, conversion rate, active customers

**Charts:**
- Monthly revenue — bar chart, last 10 months, current month highlighted
- Category breakdown — donut with legend
- Weekly order volume — filled line chart with tension

**Table:** top 5 products with revenue, unit count, and a trend badge (High / Stable / Declining)

The data is hardcoded in the script block. In the version we actually ran, there was a `fetch()` call pulling from a Google Sheets export endpoint — I stripped that out before putting this on GitHub because the sheet had real customer data in it.

---

## The thing that happened while building this

About a week in, I'd finished the monthly revenue chart and was looking at a dip in October. I spent maybe twenty minutes going back through Slack to figure out what actually happened in October. Turned out there was a pricing change that went live mid-month and nobody had flagged it in the data.

That twenty minutes was more interesting to me than anything I'd done in the previous month of frontend work.

I started asking questions the dashboard wasn't built to answer. Why did certain categories spike in Q3? Was the conversion rate drop a traffic quality issue or a product issue? I didn't have the tools to answer any of it — I was just a frontend developer, I'd built the display layer and that was my job.

But I couldn't stop thinking about it. I started learning SQL in the evenings. Then Python. Then statistics. Then I built a logistic regression model on some loan data just to see if I could. And then I couldn't really go back to just building interfaces.

This dashboard is the last thing I shipped as a pure frontend developer. I'm putting it here mostly because it's honest about where the data curiosity came from — not from a course or a career plan, just from staring at a chart and wanting to know why.

---

## Running it

```bash
open index.html
# or
npx serve .
```

That's it.

---

## Stack

Vanilla JS · Chart.js 4.4 · CSS custom properties · HTML

No npm, no bundler, no TypeScript. Intentionally. The people who needed to maintain this after me weren't developers.

---

## Where I went from here

→ [credit-risk-analysis](https://github.com/GOLDENIG37/credit-risk-analysis) — first real data science project. EDA on 255K loan records, logistic regression pipeline.

→ [employee-attrition](https://github.com/GOLDENIG37/employee-attrition) — three models compared, threshold optimization, business cost framing.

→ [customer-clv-segmentation](https://github.com/GOLDENIG37/customer-clv-segmentation) — RFM segmentation, XGBoost CLV prediction, SHAP explainability.

The progression probably makes more sense starting from this one.
