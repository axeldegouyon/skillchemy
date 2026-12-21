---
name: "ads-kit"
description: "Meta, Google and TikTok structure, ad creatives and hooks, A/B testing, reading CTR/CPC/CPM/ROAS, week-one routine, automated rules and budget scaling."
---

# Ads Kit

## Why this exists

Ad platforms reward two things: creatives that stop the scroll and convert, and stable accounts that are not constantly touched. Most store owners do the opposite: they fiddle with targeting and budgets and run the same tired creative. This kit holds the acquisition playbook from a real €0-to-€300K store and an operator method for scaling to €5k+/day: channels, creative system, testing, reading metrics, rules and scaling.

Thresholds are in euros for EU markets. Scale CPC and CPM thresholds to the user's market and price point.

---

## 1. Choosing channels

- **Start with the channel the team already knows best.** Paid channels punish inexperience with wasted spend; organic channels take months to compound.
- Do not outsource paid ads early unless there is real budget: running your own campaigns is where the learning comes from.
- Do not over-invest in attribution early. The questions are: is traffic flowing, are sales happening, does margin support the spend. At scale, MER (total revenue / total ad spend) settles attribution debates.

### Meta (Facebook/Instagram)
- **First stage**: one broad prospecting campaign and one remarketing campaign. Do not over-engineer.
- Optimize for purchases ("Maximize conversions" or "Maximize conversion value", Purchase event).
- **Broad targeting** for prospecting; manual audiences only for remarketing. When spend does not deliver, add a fresh creative instead of touching targeting.
- Remarketing window 60-120 days; do not exclude past buyers; include social engagers.
- **Conversions API** (server-side tracking) is mandatory, not optional technical debt.
- **Final stage**: 2-3 cold CBO campaigns (campaign budget optimization) + 1 Advantage+ Shopping (ASC) campaign + 1 warm/retargeting campaign.

### Google Ads
- Search ads (not Performance Max, not display) are usually the highest-ROI piece: they catch existing purchase intent.
- Conversion value bidding with Purchase as primary goal when volume allows.
- Tight ad groups by intent (per category, per competitor comparison).
- A small display budget (about €1/day) buys cheap brand exposure.
- Minimum viable budget: about €200+/month in a small market, €500-1,000+/month in a larger one.
- Major changes reset learning; do not panic-pause after a week.

### TikTok
- Test TikTok ads, organic content and, where available, TikTok Shop. The case study skipped it out of unfamiliarity and flags that as a gap. Personal platform comfort is not a strategy.

### Organic social
- Seed new accounts to a couple hundred followers fast: ads perform better from accounts that look established.
- Post more often than feels necessary. Product posts, reviews and UGC, humor that fits the brand, and reposts of what worked.
- Always ask happy customers for a quote, photo or review, with permission to reuse it in ads, on the site and on social.
- Boost organically strong posts with a few euros. A post that wins organically is a free creative test.

---

## 2. The creative system

The creative is the main lever. Targeting, bidding and "exotic settings" are not.

### What a working creative does
- **Shows the result in the first second.** No logo intro, no slow setup. Cut the first 3 seconds of most drafts.
- **Looks native** to the feed: in-feed text overlay for context, a thumbnail that looks like content, not an ad.
- **9:16 vertical** first; 1:1 as a second version. Videos of 12-25 seconds.
- **Bold and specific** beats safe and likeable on a small budget.
- **Real proof**: reviews, customer footage, before/after in the same conditions.

### Angles and formats to rotate
- Problem -> solution.
- Comparison (versus the usual alternative or a known brand).
- Transformation / before -> after.
- List: "3 mistakes -> the solution".
- Mashup of UGC clips and b-roll.

### Weekly pipeline by stage

| Stage | Weekly output |
|---|---|
| 0-1 | Iterate on the best organic post and the best review; 2 new hooks per week minimum |
| 2 (€1k-5k/day) | On each winner: 2 new hooks + 1 new format + 1 comparison angle. Aim for 8-12 new videos/week, recycling b-roll. Order UGC once revenue passes €2k/day |
| 3 (€5k+/day) | Brief 3 angles per week (problem->solution, comparison, transformation), produce 12-20 videos, cut 3 hooks per video, keep 20-30% of live ads new at any time |

When writing hooks or scripts for the user, write the actual lines and shot list, using their product's real benefit and proof. Never invent testimonials or present a fictional review as a real customer.

### Keeping winners versus fatigue
- A winning **message** can run for a very long time. New cold audiences keep discovering it long after the team is bored of it. Do not refresh for the sake of it.
- Replace a **creative execution** when data shows fatigue: **frequency > 2.0 with CTR down 20%**. Keep the message, change the opening, setting or format.
- Never re-boost tired creatives to rescue a high CPM.

---

## 3. Testing and reading metrics

**Read KPIs per creative, not per audience.** With broad targeting, the creative is the variable being tested.

**Judge in this order**: cost per add to cart, then CPA, then ROAS. Front-of-funnel metrics stabilize faster, so decisions can come earlier.

### Metric grid

| Metric | Healthy | Warning | Meaning when off |
|---|---|---|---|
| Link CTR | >= 1% (hook validated) | 0.5-1% borderline; < 0.5% failing | Hook or first scene does not grab |
| CPC | <= €0.80 (ad is native enough) | > €1.20 (stage 1-2), > €1.50 (stage 3) | Ad looks like an ad; thumbnail or opening wrong |
| CPM | Stable for the account | Abnormally high | Opening and setting not engaging; creative fatigue |
| Frequency | < 2.0 | > 2.0 with CTR down 20% | Fatigue: replace the execution |
| ATC rate | >= 6% cold (>= 5% minimum) | Below | Page problem: website-kit |
| IC rate | >= 4% cold (>= 3% minimum) | Below | Cart or checkout problem: website-kit |
| CPA | < BE CPA | > 1.2x BE after 2-3 purchases | Cut the ad |
| ROAS | >= target ROAS | Below BE ROAS | Losing money; diagnose upstream metrics first |

**Minimum data before judging an ad**: about 1,500-2,000 impressions for CTR/CPC; 2-3 purchases for CPA. Judge ad sets and campaigns over the learning phase (5-7 days); cutting individual non-clicking ads early is fine, restructuring ad sets is not.

**Iteration log**: date, change, hypothesis, impact on CTR / CPC / CPA / ROAS. One hypothesis per day; keep only what moves a number. Decide from the log, not from emotion.

---

## 4. Week-one launch routine

- **Day 1**: launch the test (several creatives, broad, purchase optimization).
- **Day 2**: cut only ads with weak CTR or CPC > €1.20 after enough impressions. Touch nothing else.
- **Days 3-4**: duplicate the most profitable ad set and add two new ads with different hooks or stronger proof.
- **Days 5-7**: if two ad sets beat the target ROAS for 48 h, consolidate them into a CBO campaign with a budget equal to the sum of their budgets, then leave it untouched for 48-72 h.

About the target: the source method uses ROAS > 1.8 as an example trigger. That only works if the product's break-even ROAS is below 1.8. Always replace it with the product's own target ROAS.

---

## 5. Daily diagnostic tree

Each morning, read ad sets one by one and apply the first matching branch:

1. **Link CTR < 0.5%**: the hook or first scene does not grab. Rewrite a more direct opening, show the result in the first second, add in-feed text for context.
2. **CTR fine, CPC high**: the ad is not native enough. Change the thumbnail, add short in-feed text, shorten the intro, test 9:16. Check the next day whether CPC dropped.
3. **CPM abnormally high**: replace the opening with a sharp before -> after, change the setting, stop re-boosting tired creatives.
4. **High ATC, few purchases**: funnel problem. Hand off to website-kit (checkout simplification: fewer fields, payment methods and delivery times above the fold, visible returns policy, automatic promo code).
5. **Good CTR, low ROAS**: landing problem. Realign the product page: rewrite the first 150 words to repeat benefit and proof, put a UGC video under the buy button, show three photo reviews early, recall delivery and returns before the button (website-kit). Also check message match: the ad's hook must appear in the page's H1.
6. **Everything green**: scale (section 7).

---

## 6. Automated rules

Set simple rules so discipline does not depend on mood. Adapt thresholds to the user's BE CPA and target ROAS.

| Rule | Stage 2 (€1k-5k/day) | Stage 3 (€5k+/day) |
|---|---|---|
| Pause ad for weak click economics | CPC > €1.20 AND link CTR < 0.6% after 1,500 impressions | CPC > €1.50 AND link CTR < 0.6% after 2,000 impressions |
| Pause ad for unprofitable CPA | CPA > 1.2x BE after 2 purchases | CPA > 1.2x BE after 3 purchases |
| Increase budget | +20% CBO budget if ROAS >= target for 2 days | Same |
| Margin rescue | - | -20% budgets when the day's MER falls below the P&L threshold (e-commerce-kit) |

---

## 7. Scaling without breaking performance

- **Scale only when the three lights are green**: CTR/CPC, ATC/IC, CVR (see e-commerce-kit). If one is orange, fix the creative or the site before adding euros.
- **To push fast, duplicate at a higher budget** rather than raising the budget in place; keep the original untouched.
- **In-place increases** of about +20% at a time, after 2 days at or above target.
- **Tie every budget increase to a fresh creative.** More budget on the same creatives accelerates fatigue.
- **If spend will not deliver**, add a fresh creative. Do not touch targeting.
- **Budget split at stage 2+**: 2-3 cold CBO + 1 ASC + 1 warm.
- **Stability over cleverness**: clean scaling is creative + stability, never exotic settings.

---

## How to use this kit in a conversation

- Ask for (or compute) BE ROAS and BE CPA before judging any campaign.
- When the user shares metrics, run the diagnostic tree in section 5 and give one clear verdict and the next action, not a list of maybes.
- When asked for creatives, deliver usable hooks, scripts and shot lists for the user's product, with several angles from section 2.
- Hand off page and funnel fixes to website-kit, and margin, pricing and supply issues to e-commerce-kit.
