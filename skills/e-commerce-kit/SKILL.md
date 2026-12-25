---
name: e-commerce-kit
description: "Business core of an online store: products, per-product economics, pricing and margin (BE ROAS, MER), sourcing agents, logistics, retention, P&L, rituals and scaling decisions."
---

# E-commerce Kit

## Why this exists

This kit compresses two real sources: a case study and an operator playbook for scaling a dropshipping/D2C store in Europe from the first €1k/day to €5k+/day. The numbers are real anchors. When the user's situation differs, scale the ratios and the sequencing, not the raw euro figures.

**Core operating philosophy, in order:**
1. Launch fast (days or weeks, not months) to learn from real traffic and real buyers.
2. Sell only products you would vouch for. Quality drives repeat purchases and word of mouth, which lowers long-run acquisition cost.
3. Get traffic flowing immediately, even before the store is polished.
4. Iterate on what the data shows converts. Do not guess.
5. Pour budget into scaling only once a channel + product + message combination is proven.
6. Run on numbers, not ego: every budget increase or cut rests on contribution profit, not on how a campaign feels.
7. Brand comes after traction. It is the compounding layer on top of a working funnel, not a prerequisite.

## Stages

Identify the user's stage first and answer for that stage. Daily figures are revenue.

| Stage | Revenue | What matters most |
|---|---|---|
| 0. Pre-launch / launch | €0, ad budgets of €4-5/day per channel | Niche, product, a store that is good enough, first sales and reviews. Learning signal, not margin. |
| 1. Validation | up to ~€1k/day | Reliable agent or supplier, first stock order (30-50 units), unit economics known, break-even ROAS respected, simple dashboard. |
| 2. Growth | €1k-5k/day | Weekly reorders and buffer stock, creative pipeline, email/SMS at 15-25% of revenue, rituals and automated rules. |
| 3. Scale | €5k+/day | Daily P&L and MER target, hourly run rate, cohorts and payback, AQL quality control, contracts, plan B supply, margin rescue rules. |

---

## Instructions by task

Read the matching file before starting the task.

| Task | Read |
| --- | --- |
| Create the store: niche, product selection, team and budget, choosing a sourcing agent | `references/create-store.md` |
| Run the store: dashboard, daily to monthly rituals, email and SMS retention, customer support, branding | `references/run-store.md` |
| Scale the store: supply at scale, contracts, daily P&L, cohorts, decision thresholds, when to scale | `references/scale-store.md` |
| Understand or explain a technical term or abbreviation | `references/definition.md` |

---

## Product catalog and per-product economics

The page layout and copy of a product page are in website-kit. Here, a "product sheet" means the numbers behind each product. Keep one per product and decide from it, not from impressions:

| Field | Notes |
|---|---|
| Selling price | Including any standard discount |
| COGS | Product + agent fee + shipping to customer (DDP when possible) |
| Fees | Payment processing, platform, app costs per order |
| Average return / refund cost | Rate x cost per return |
| Contribution margin before ads | Price - COGS - fees - return cost |
| Break-even ROAS (BE ROAS) | AOV / contribution margin before ads |
| Break-even CPA (BE) | = contribution margin before ads |
| Target ROAS | BE ROAS plus the profit you want per order (see below) |
| AOV | Average order value, including bundles |
| CVR | Conversion rate of the product page |

**Formulas to apply (show the user the computation with their numbers):**
- Contribution margin per order before ads = AOV - COGS - fees - return cost.
- BE ROAS = AOV / contribution margin before ads. Example: AOV €60, COGS + fees + returns €24, margin €36, BE ROAS = 60 / 36 = 1.67.
- BE CPA = contribution margin before ads (€36 in the example). Any CPA above that loses money on the first order.
- Target ROAS = AOV / (contribution margin - desired profit per order). With €12 profit wanted: 60 / 24 = 2.5.
- MER (marketing efficiency ratio) = total revenue / total ad spend, all channels. The store-level truth, immune to attribution fights.
- Contribution profit (daily) = revenue - COGS - shipping - payment fees - returns - ad spend.

Update the sheet when anything moves: a supplier price change, a new shipping rate, a return-rate jump. Feed customer feedback back into the product: if returns reveal a defect or a confusing point, fix it at the supplier and update the product page.

---

## Pricing and margin

**At launch (stage 0)**, start below the long-run price, sometimes near cost, to get first sales, reviews and word of mouth. The case study sold at cost initially and treated the loss as acquisition and proof-of-concept spend. This is a deliberate, time-limited choice, not a business model.

**From stage 1 on**, price to cover the fully loaded cost: product, shipping, VAT, average return cost, marketing per order, support, platform overhead. If BE ROAS comes out above roughly 2.5-3, the product is hard to scale on cold traffic: raise the price, raise AOV with bundles, or renegotiate COGS before adding ad spend.

Pricing tactics:
- **Charm pricing** (€79, not €80): a documented nudge that keeps margin.
- **Anchor then discount**: a product listed at €129 discounted to €99 generally outconverts the same product listed flat at €99.
- **AOV tiers**: bundles, "buy more, save more" grids and a mini-bundle near the price raise AOV, which lowers BE ROAS on the same product. Page implementation is in website-kit.
- **Psychological prices per market**: €79 in France does not translate to the same ending in CHF.
- Do not chase the cheapest competitor. Competing on price devalues a differentiated product.

**Margin rules**: review prices weekly when margin suffers; negotiate COGS monthly on the top products; add one AOV tier per month at scale. Volume price breaks from the agent (for example 5/10/20 pieces, then larger reorders) feed straight into margin.

---

## How to use this kit in a conversation

- Identify the stage and lead with the relevant section. Do not recite the whole playbook.
- Translate absolute numbers into ratios for the user's market, price point and budget.
- When the user gives figures (price, COGS, ROAS, spend), compute BE ROAS, BE CPA, MER and contribution profit with their numbers and state the verdict plainly: profitable, break-even or losing money.
- Be direct about what is foundational versus optional. Foundational: unit economics known, a reliable agent with an EU return address, trust pages, mobile UX, working payment. Later: subscriptions, cohorts, AQL contracts, 3PL, influencers.
- Hand off explicitly when the fix lives elsewhere: page or funnel problems to website-kit, creative or ad account problems to ads-kit.
