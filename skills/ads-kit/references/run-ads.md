# Running ads

## 1. Choosing channels

- **Start with the channel the team already knows best.** Paid channels punish inexperience with wasted spend; organic channels take months to compound.
- Do not outsource paid ads early unless there is real budget: running your own campaigns is where the learning comes from.
- Do not over-invest in attribution early. The questions are: is traffic flowing, are sales or paying users happening, does margin support the spend. At scale, MER (total revenue / total ad spend) settles attribution debates.

### Meta (Facebook/Instagram)

- **First stage**: one broad prospecting campaign and one remarketing campaign. Do not over-engineer.
- Optimize for purchases ("Maximize conversions" or "Maximize conversion value", Purchase event). For SaaS, see SaaS specifics below.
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

### SaaS specifics

- **Optimize on an event that happens often enough**: start with signup or trial start, and move to activation or payment once volume allows. Judge the result on paying customers.
- **Send events through the Conversions API**, including activation and payment, which often happen days after the click.
- **Search ads first** when people already search for the problem or for alternatives.
- **LinkedIn** can be worth testing for B2B (selling to companies): it targets by job and company, usually at a higher cost per click.

---

## 2. Testing and reading metrics

**Read KPIs per creative, not per audience.** With broad targeting, the creative is the variable being tested.

**Judge in this order**: for stores, cost per add to cart, then CPA, then ROAS; for SaaS, cost per signup, then cost per activated user, then CAC. Front-of-funnel metrics stabilize faster, so decisions can come earlier.

### Online store metric grid

The CTR, CPC, CPM and frequency rows also serve as a starting point for SaaS.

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

### SaaS targets

A subscription is paid back over months, so first-order break-even does not apply.

- LTV (lifetime value) = monthly gross margin per customer / monthly churn rate.
- Maximum CAC = the lower of LTV / 3 and the monthly gross margin x the months of payback the cash allows. LTV three times CAC and payback within 12 months are common rules of thumb.
- Maximum cost per signup = maximum CAC x signup-to-paid rate.

Example: €30 monthly margin and 5% monthly churn give an LTV of €600. LTV / 3 is €200 and 6 months of payback allow €180, so maximum CAC is €180. If 5% of signups pay, a signup can cost at most €9.

Before churn and conversion are known, set a fixed test budget and treat its results as learning.

---

## 3. Week-one launch routine

- **Day 1**: launch the test (several creatives, broad, purchase optimization; SaaS: signup or trial start).
- **Day 2**: cut only ads with weak CTR or CPC > €1.20 after enough impressions. Touch nothing else.
- **Days 3-4**: duplicate the most profitable ad set and add two new ads with different hooks or stronger proof.
- **Days 5-7**: if two ad sets beat the target ROAS for 48 h, consolidate them into a CBO campaign with a budget equal to the sum of their budgets, then leave it untouched for 48-72 h.

About the target: the source method uses ROAS > 1.8 as an example trigger. That only works if the product's break-even ROAS is below 1.8. Always replace it with the product's own target ROAS.

**SaaS**: keep the same rhythm, but compare ad sets on cost per signup and activation instead of ROAS. Wait for the trial period to end before judging cost per paying customer.

---

## 4. Daily diagnostic tree

Each morning, read ad sets one by one and apply the first matching branch:

1. **Link CTR < 0.5%**: the hook or first scene does not grab. Rewrite a more direct opening, show the result in the first second, add in-feed text for context.
2. **CTR fine, CPC high**: the ad is not native enough. Change the thumbnail, add short in-feed text, shorten the intro, test 9:16. Check the next day whether CPC dropped.
3. **CPM abnormally high**: replace the opening with a sharp before -> after, change the setting, stop re-boosting tired creatives.
4. **Store: high ATC, few purchases**: funnel problem. Hand off to website-kit (checkout simplification: fewer fields, payment methods and delivery times above the fold, visible returns policy, automatic promo code).
5. **Store: good CTR, low ROAS**: landing problem. Realign the product page: rewrite the first 150 words to repeat benefit and proof, put a UGC video under the buy button, show three photo reviews early, recall delivery and returns before the button (website-kit). Also check message match: the ad's hook must appear in the page's H1.
6. **Everything green**: scale (section 6).

**SaaS**, replace branches 4 and 5 with:
- **Good CTR, few signups**: landing problem. Match the headline to the ad's hook, show the product, shorten the signup (website-kit).
- **Signups, little activation**: the ad attracts the wrong people or onboarding fails. Check the ad's promise, then the first steps in the product.
- **Activation, few paying users**: check the pricing page, the free plan's limits and the trial-end messages (website-kit).

---

## 5. Automated rules

Set simple rules so discipline does not depend on mood. Adapt thresholds to the user's BE CPA and target ROAS.

| Rule | Stage 2 (€1k-5k/day) | Stage 3 (€5k+/day) |
|---|---|---|
| Pause ad for weak click economics | CPC > €1.20 AND link CTR < 0.6% after 1,500 impressions | CPC > €1.50 AND link CTR < 0.6% after 2,000 impressions |
| Pause ad for unprofitable CPA | CPA > 1.2x BE after 2 purchases | CPA > 1.2x BE after 3 purchases |
| Increase budget | +20% CBO budget if ROAS >= target for 2 days | Same |
| Margin rescue | - | -20% budgets when the day's MER falls below the P&L threshold (e-commerce-kit) |

**SaaS**

| Rule | Condition |
|---|---|
| Pause ad with no signups | Spend reaches 2x the maximum cost per signup with none |
| Pause ad for expensive signups | Cost per signup > 1.2x the maximum after 5 signups |
| Increase budget | +20% if cost per signup stays under the maximum for several days and activation holds |

---

## 6. Scaling without breaking performance

- **Scale only when the three lights are green**: CTR/CPC, ATC/IC, CVR for stores (see e-commerce-kit); CTR/CPC, signup and activation, free to paid for SaaS. If one is orange, fix the creative or the site before adding euros.
- **To push fast, duplicate at a higher budget** rather than raising the budget in place; keep the original untouched.
- **In-place increases** of about +20% at a time, after 2 days at or above target.
- **Tie every budget increase to a fresh creative.** More budget on the same creatives accelerates fatigue.
- **If spend will not deliver**, add a fresh creative. Do not touch targeting.
- **Store budget split at stage 2+**: 2-3 cold CBO + 1 ASC + 1 warm.
- **Stability over cleverness**: clean scaling is creative + stability, never exotic settings.

---

## How to use this in a conversation

- Ask for (or compute) BE ROAS and BE CPA for a store, or maximum CAC and cost per signup for SaaS, before judging any campaign.
- When the user shares metrics, run the diagnostic tree in section 4 and give one clear verdict and the next action, not a list of maybes.
