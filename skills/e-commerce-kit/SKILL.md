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
| 1. Validation | up to ~€1k/day | Reliable agent, first stock order (30-50 units), unit economics known, break-even ROAS respected, simple dashboard. |
| 2. Growth | €1k-5k/day | Weekly reorders and buffer stock, creative pipeline, email/SMS at 15-25% of revenue, rituals and automated rules. |
| 3. Scale | €5k+/day | Daily P&L and MER target, hourly run rate, cohorts and payback, AQL quality control, contracts, plan B supply, margin rescue rules. |

---

## 1. Niche and product selection

A good niche sits at the intersection of three things. If one is missing, reconsider:
- **Market opportunity**: real search volume with competition you can realistically beat (compare search volume with how many strong competitors already rank and advertise).
- **Product availability**: you can actually source good products (agent, supplier, manufacturer, or own production).
- **Personal interest or knowledge**: zero interest means weak content and unconvincing answers to customers.

**Start narrow.** The case study launched with one brand, one category, fewer than 25 products, and stayed at 5 brands past €300K/year. A curated boutique of a few excellent products you can describe expertly beats a wide, shallow catalog. You cannot out-catalog Amazon.

**Find a champion product early**: something with built-in recognition or a distinctive story (in the case study, military-grade combat boots worn by real armies). A champion deserves disproportionate ad spend, detailed copy and review collection. One model drove about 13% of annual revenue. At scale, the same logic becomes the monthly 80/20 review (section 6).

**Naming products**: if wholesale products arrive as part numbers, give them real names tied to something true (a characteristic, a story), not marketing fluff.

---

## 2. Team and budget reality check

A mix of skills (build/technical, design, marketing) consistently beats solo operators. If the user is solo, name the weakest of the three and suggest a freelancer, template or tool to cover it.

- A first store can be built for well under €1,000 (theme + hosting + domain, about €60), leaving the rest for ads.
- Early ad budgets can be tiny (€4-5/day per channel). The point is learning signal, not scale.
- Before traction, reinvest revenue into ads rather than taking profit out. After traction, the rules flip: profit is protected daily (section 6).

---

## 3. Product catalog and per-product economics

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

## 4. Pricing and margin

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

## 5. Sourcing, agents and logistics

Most dropshipping problems blamed on ads are supply problems: late deliveries, broken products, slow refunds, reviews that kill the conversion rate. Supply predictability carries scale as much as ads do.

### 5.1 Questions to ask every sourcing agent (stage 1)

Ask all of them, in writing, so answers are comparable between agents:

**Shipping and lead times**
- Which warehouses are available in Europe? Average delivery times to each target country (e.g. France, Belgium, Switzerland)?
- Which carrier (GLS, DHL, DPD...)?
- A traceable tracking number for every order.
- Surcharges for remote zones (e.g. Corsica, overseas territories).

**Returns and refunds**
- Where are returns sent: EU address or China? An EU return address is strongly preferred.
- Who pays return shipping in each case?
- Are returns accepted for simple dissatisfaction?
- Refund delay after a return is validated.
- Product warranty: 3, 6 or 12 months?

**Breakage and after-sales**
- What proof is needed (photos, video)?
- Full refund or free reshipment?
- Can spare parts be sent when only one part is damaged?

**Price and terms**
- Volume price breaks (e.g. 5/10/20 pieces).
- Long-term discounts, and whether the price stays stable.
- Invoices/receipts with valid EU VAT information for accounting.

**Packaging and branding**
- Is packaging neutral or branded with the agent's name? Is neutral possible?
- Can a manual in the customer's language be added (e.g. French)?
- When can your logo be added, and at what MOQ?

**Communication**
- A responsive WhatsApp or WeChat line; a shared group for follow-up.
- Do they already work with European e-merchants?
- Real photos/videos from the EU warehouse, not catalog shots.
- A progress check-in 2-3 times per week.
- A simple SLA: response < 24 h, defects < 2%, on-time delivery >= 95%.

Close the exchange by stating the plan: aim for €0-1k/day, start with 30-50 units, then move to scheduled reorders with prices and lead times improving with volume.

### 5.2 Supply at scale (stages 2-3)

- **Buffer stock** at the agent: 7-14 days of sales, with an automated reorder point (daily sales x lead time + buffer).
- **DDP quotes** (delivered duty paid) to each main country, with correct HS codes. Wrong HS codes mean customs delays and surprise duties billed to customers.
- **AQL quality control** per batch, with a photo/video report before shipping.
- **Certifications and compliance** for materials (CE marking or other rules that apply to the category); documented tolerances (color, weight, dimensions).
- Neutral packaging + local-language manual locked in.
- **Freight mix during peaks**: express for continuity, sea or rail for margin.
- Volume COGS negotiation, at least monthly on top products.

### 5.3 Contracts, disputes and plan B (stage 3)

- **Detailed pro forma**: DDP incoterms, quantities, prices, lead times, payment terms (30/70 or escrow), late-delivery penalties, free replacement above 2% defects.
- **Dispute process** written down: required proof, deadlines, compensation. A shared quality dashboard with the agent.
- **Plan B**: a second agent already onboarded, alternative routes, and an EU 3PL when volume justifies it.
- **Weekly feedback loop**: customer returns and complaints go back to the agent each week; production is corrected fast; product pages are updated when an improvement is visible.

---

## 6. Operating system: dashboard, P&L and rituals

### 6.1 One dashboard

One spreadsheet, one tab per product. Every day, log: spend per campaign, sessions, CTR/CPC, ATC/IC (add to cart, initiate checkout), purchases, AOV, ROAS, MER, contribution profit. Add a **"cause" column** ("new hook", "bundle -15%", "agent delay") so every variation has an explanation. If a Sheets artifact type is available, build it there.

### 6.2 Daily P&L and MER target (stage 3, useful from stage 2)

- Every day, consolidate revenue, ad spend, COGS, payment fees and shipping into net contribution for the day.
- Set a **target MER that protects margin** (e.g. 3.0, derived from the product sheets) and adjust budgets when MER slips below it.
- **Hourly run rate**: daily revenue target, checkpoint at noon, correction at 16:00. Behind: push a winning creative or send an email/SMS campaign to the bundle page. Ahead: protect margin and do not burn creatives.

### 6.3 Cohorts and payback

Look beyond day one. Measure payback at 7 and 30 days: a source that only pays back at day 30, but reliably, is acceptable if cash flow allows. Compare creatives and sources on net profit, not ROAS alone, because AOV and return rates differ.

### 6.4 Rituals

- **Daily**: 09:00 read, 11:00 decide, 16:00 final check. Cut what exceeds CPA > 1.2x BE, duplicate the best ad set, add two fresh creatives (execution details in ads-kit).
- **Weekly**: rank creatives by profit, update prices if margin suffers, remove useless scripts/apps to keep the site fast, review supplier quality and returns.
- **Monthly**: review the top 20% of products (about 80% of revenue), negotiate COGS, add one AOV tier, set next month's MER target.

### 6.5 Decision thresholds

- A creative is cut if CPA > 1.2x BE after enough purchases (2 at stage 2, 3 at stage 3).
- A budget goes up when contribution profit stays positive three days in a row.
- **Margin rescue**: cut budgets by 20% when the day's (stage 3) or week's MER falls below the P&L threshold, then replace creatives before accelerating again.
- Change one important thing at a time and measure over 7 days before concluding. Write one hypothesis per day in the dashboard and keep only what improves a number.

### 6.6 The three lights (when to scale)

When in doubt, come back to three questions:
1. **CTR / CPC**: does the click-through rate confirm interest, and is the cost per click sustainable?
2. **ATC / IC**: do visitors add to cart and start checkout at the expected rate?
3. **CVR**: does the page convert at the expected rate?

All three green: you can increase spend. One turns orange: fix the creative (ads-kit) or the site (website-kit) before adding euros. This consistency is what keeps margin during scale.

---

## 7. Retention: email, SMS and LTV

Email and SMS are owned channels, immune to platform algorithm changes. Start collecting emails from day one, even before sending anything.

**Stage 0-1**: a checkout opt-in plus an abandoned cart flow with several reminders. One of the highest-leverage, most often skipped tactics. Even infrequent newsletters can bring four-figure revenue per send once a list exists.

**Stage 2+: email and SMS should reach 15-25% of revenue.** Flows to have:
- **Abandoned cart**, 3 messages: reminder, proof, limited offer.
- **Abandoned browse**.
- **Post-purchase**, 4 messages: confirmation, how to use, review request (with a photo-review link), cross-sell. A short tutorial here cuts support tickets and raises repurchase.
- **Winback** at day 30-45.

Capture: a sober pop-up with a real benefit (a soft discount or a genuinely useful guide). A generic "join our newsletter" is not a benefit. Segment by product bought and order value to offer logical complements.

Cadence: 2 email campaigns per week (new product, social proof, tutorials); 1 SMS campaign during peaks (limited stock, cart reminder). Send warm traffic to a **dedicated bundle page** rather than the main product page (built per website-kit): AOV goes up without disturbing the main page.

Measure revenue per recipient, click rate, unsubscribes. Purge contacts inactive for 90 days to protect deliverability. At stage 3, run **light 72 h holdouts** on email/SMS to check incrementality, so flows are credited with sales they actually caused.

If the product fits, a flexible subscription (light discount, one-click cancel) stabilizes LTV. The goal: more margin per visit, predictable repeat orders, and acquisition cost spread over several orders.

---

## 8. Customer support as a growth lever

A well-handled problem often creates a more loyal customer than a flawless order.
- Answer as real, named people, not "Support Team".
- Follow up after every order asking if the customer is happy, and ask happy ones for a review in the same message.
- Turn recurring questions into permanent content (size guidance, care, weight) so they stop generating tickets.
- For breakage, use the agent's agreed process: collect photo/video proof, then full refund, reshipment, or spare part if only one part is damaged. Speed matters more than the exact remedy.
- Go the extra mile on genuine mistakes, but do not build support infrastructure before there is volume.

---

## 9. Branding and differentiation

Branding compounds after the funnel works, and covers everything from product quality to the tone of support emails. The highest-leverage move for a small store: pick a real, specific point of difference and repeat it everywhere (ads, posts, product copy, emails). A bland message needs a budget the user probably does not have; a bold, specific one gets remembered on a fraction of the spend.

Once there is traction: approach creators who already bought or engaged (product or discount for content, ongoing relationships over one-off posts), reply to every social comment, and pursue earned media that reinforces the story.

---

## How to use this kit in a conversation

- Identify the stage and lead with the relevant section. Do not recite the whole playbook.
- Translate absolute numbers into ratios for the user's market, price point and budget.
- When the user gives figures (price, COGS, ROAS, spend), compute BE ROAS, BE CPA, MER and contribution profit with their numbers and state the verdict plainly: profitable, break-even or losing money.
- Be direct about what is foundational versus optional. Foundational: unit economics known, a reliable agent with an EU return address, trust pages, mobile UX, working payment. Later: subscriptions, cohorts, AQL contracts, 3PL, influencers.
- Hand off explicitly when the fix lives elsewhere: page or funnel problems to website-kit, creative or ad account problems to ads-kit.
