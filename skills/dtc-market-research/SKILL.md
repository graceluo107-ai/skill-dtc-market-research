---
name: dtc-market-research
description: Cross-border DTC product selection and market research workflow. Use when the user asks to evaluate a DTC product, independent-site product opportunity, cross-border ecommerce item, Shopify/Meta/TikTok launch idea, or asks in Chinese for "DTC选品调研", "跨境DTC调研", "市场容量/竞品/痛点/利润/合规/营销/物流" reports. Produces a sourced Markdown report covering market size, competitors, user pain points, profit model, compliance, marketing, and logistics.
---

# DTC Market Research

Use this skill to evaluate whether a product is suitable for cross-border DTC selling, especially via independent site, Shopify, Meta ads, TikTok ads, TikTok Shop, Amazon-adjacent validation, or similar channels.

## Inputs

Collect or infer:

- Product name, specs, material, size, target use case.
- Target markets or countries.
- Preset selling price and currency.
- Landed cost or estimated COGS. If missing, estimate and mark assumptions.
- Brand positioning: budget, mid-market, premium, niche, giftable, sustainability, outdoor, beauty, etc.
- Promotion channels: independent site, Meta, TikTok, Google, influencers, Amazon, marketplaces.
- Any required output language, folder, deadline, or file naming preference.

If details are missing but the task is still answerable, proceed with explicit assumptions instead of blocking.

## Required Research Rules

- Browse for current market data, prices, ads benchmarks, legal rules, tariffs, compliance standards, and logistics because these change frequently.
- Prefer primary or high-quality sources:
  - Market size: market research previews, public company reports, industry associations, credible press releases.
  - Compliance: official regulator pages, standards bodies, recognized labs, compliance firms.
  - Competitors: official brand sites, retailer pages, Amazon/Walmart/Target/REI listings, review sites.
  - Ads and channels: platform docs, benchmark studies, agency benchmark posts, public case studies.
  - Logistics: freight forwarder guides, carrier pages, customs/tariff databases, fulfillment providers.
- Add source links near the claims they support. Do not place all citations only at the end.
- If a data point cannot be found after reasonable searching, write `待补充` and explain what should be checked next.
- Separate sourced facts from estimates. Label estimates as `估算`, `假设`, or `推断`.
- Use concrete dates for current laws, benchmark data, market forecasts, and policy changes.
- Do not invent market share, CAGR, tariff, VAT, or regulatory requirements. If sources conflict, show a range and cite both sides.

## Workflow

Always cover these seven modules in order unless the user explicitly asks for a narrower scope:

1. Market capacity and trend.
2. Competitive landscape.
3. User pain points and buying motivations.
4. Pricing and profit model.
5. Compliance checklist.
6. Marketing recommendations.
7. Logistics and fulfillment plan.

Before writing the final report, read `references/report-template.md` and use it as the output structure.

## Module Guidance

### 1. Market Capacity

Research target-country and global demand:

- Market size, CAGR, forecast period, and source year.
- Category and adjacent category data if exact product data is unavailable.
- Search demand, seasonal peaks, trend signals, and buyer segments.
- Country-specific differences in consumer behavior, price sensitivity, and channel preference.

End this module with a short opportunity rating: `大 / 中 / 小`, and a reason.

### 2. Competitive Landscape

Map competitors by tier:

- Budget/value players.
- Mid-market players.
- Premium/category leaders.
- Emerging viral brands.
- Local-market brands in each target country.

Compare price, feature, channel, messaging, reviews, visual style, and moat. Estimate concentration only when supported by data. If using proxy signals such as Amazon ranking, TikTok virality, Google Trends, or retailer shelf presence, label them clearly as proxies.

### 3. User Pain Points

Mine at least three sources when possible:

- Low-star reviews.
- Reddit, Quora, YouTube comments, TikTok comments, forums, or community discussions.
- Expert reviews and product tests.
- Retailer Q&A and returns-related complaints.

Cluster pain points by functional failure, emotional objection, trust barrier, and purchase trigger. Convert pain points into differentiation opportunities.

### 4. Profit Model

Build a per-unit model using the user's selling price and landed cost.

Use these formulas:

```text
Gross profit = selling price - landed cost
Gross margin = gross profit / selling price
Ad cost per order = selling price / ROAS
Payment fee = selling price * payment rate + fixed fee
Return reserve = expected return handling cost * return rate
Net profit = selling price - landed cost - ad cost - payment fee - fulfillment cost - return reserve - platform allocation - tax/VAT impact
Net margin = net profit / selling price
Break-even ROAS = selling price / (selling price - landed cost - payment fee - fulfillment cost - return reserve - platform allocation - tax/VAT impact)
```

Show at least three scenarios:

- Base: plausible ROAS or CPA.
- Pressure: worse ROAS, higher CAC, or higher landed cost.
- Upside: bundle, AOV lift, or better ROAS.

For Germany/EU, call out whether the listed selling price is VAT-inclusive. If unclear, model both or mark as an assumption.

### 5. Compliance Checklist

Build country-specific checklists:

- Food contact, skin contact, electrical, batteries, children, cosmetics, supplements, claims, labeling, packaging, privacy, environmental, returns, warranty, and platform rules as relevant.
- Required vs recommended tests/certificates.
- Estimated testing/documentation cost when available.
- Owner: supplier, importer, brand, EU responsible person, lab, customs broker, fulfillment provider.
- Blocking risks and launch prerequisites.

Use official or specialized compliance sources. Mark non-applicable certifications explicitly when useful, e.g. `CE 不适用` only when supported.

### 6. Marketing Recommendations

Tie marketing to the product's differentiated wedge:

- Positioning and angle.
- Creative concepts for Meta and TikTok.
- UGC/KOC/KOL plan.
- Funnel: cold traffic, retargeting, email/SMS, post-purchase, bundles.
- Channel split and test budget.
- Landing page structure and trust assets.
- SEO/GEO topics for independent-site content.

Avoid generic advice. Every recommendation should connect to one of: pain point, competitor gap, market trend, compliance proof, or margin/AOV constraint.

### 7. Logistics Plan

Cover:

- Product logistics attributes: weight, dimensions, dangerous goods, liquid, battery, magnet, fragile, oversize.
- Sourcing and Incoterms: EXW, FOB, DDP, DAP, landed cost clarity.
- Cold-start path: direct ship, 3PL, overseas warehouse, FBA/MCF, TikTok Shop fulfillment.
- Scale path by monthly order volume.
- Target-country fulfillment options, returns handling, delivery promise, VAT/import handling.
- Freight mode and rough transit times.
- Logistics risks: tariff fluctuation, de minimis rules, customs classification, packaging damage, inventory aging.

## Decision Framework

End with a clear recommendation:

- `建议上架`: attractive margin, manageable compliance, credible differentiation, reachable channels.
- `谨慎测试`: workable but needs validation of CAC, compliance, supplier, or positioning.
- `暂不建议`: weak margin, high compliance risk, saturated without differentiation, or logistics/tariff risk too high.

Use these default thresholds unless the product category suggests otherwise:

- Gross margin target: `>= 60%`.
- Net margin after ads target: `>= 15%`.
- Break-even ROAS: preferably below realistic channel benchmark.
- Differentiation: at least one credible feature, audience, design, trust, or distribution wedge.
- Compliance: no unresolved legal blocker before paid acquisition.

## Output Requirements

- Write the final report as a Markdown file in the user's current working directory unless they ask for another folder.
- Use a deterministic filename:

```text
dtc_market_research_{short-product-slug}_{YYYYMMDD}.md
```

- If the user works primarily in Chinese, write the report in Chinese.
- Include an executive summary, the seven modules, action plan, risk table, and source list.
- Keep source links in Markdown format.
- Mark missing data as `待补充`.
- After saving, tell the user the absolute path and the core recommendation.
