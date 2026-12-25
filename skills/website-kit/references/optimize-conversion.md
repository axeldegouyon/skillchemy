# Optimizing conversion

## 1. Funnel benchmarks and diagnosis

### Store benchmarks on cold traffic

| Step | Target | If below |
|---|---|---|
| Add to cart (ATC) / sessions | >= 6% | Page does not convince: rewrite the intro, raise proof, clarify the value proposition |
| Initiate checkout (IC) / sessions | >= 4% | Cart friction or price shock: show shipping costs, delivery times and returns earlier |
| Conversion rate (purchases / sessions) | >= 2% | Checkout friction (see below) |

For reference, the €300K case study ran at about 1.49% site-wide conversion, €77 AOV and 1.5 orders per customer, for a considered purchase category. Use it as a sanity check, not a universal target.

**ATC >= 5% and IC >= 3% but few purchases = the checkout is the problem.** Simplify:
- Remove non-essential fields.
- Show payment methods and delivery times above the fold.
- Make return policies visible.
- Put payment options high on the page.
- Make sure any promo code applies automatically and without friction.

### SaaS benchmarks

| Entry offer | Visitor to signup | Free to paid: good | Free to paid: great |
|---|---|---|---|
| Freemium | 9% | 3-5% | 8-12% |
| Free trial | 4.5% | 4-6% | 10-15% |
| Free trial, card required | 3.5% | 25-35% | 50-60% |

Source: [ChartMogul SaaS Conversion Report](https://chartmogul.com/reports/saas-conversion-report/), February 2026: 200 B2B products, self-reported; free to paid is counted within 6 months. Use it as a sanity check, not a target.

**Activation** (the share of signups reaching the first real result) has no benchmark here: define the event for the product and track it from day one.

### Cost per funnel step

At final stage, track cost per ATC, cost per IC and cost per purchase (SaaS: cost per signup, per activated user and per paying customer). Act on the weakest step, not on everything at once.

### Measuring changes

Measure every change over several hundred sessions before concluding, change one thing at a time, and log the change with its cause in the dashboard (for stores, see e-commerce-kit). Small samples produce false winners.

## 2. Store walkthrough: "I have traffic but no sales"

Go through these in order:

1. **Tracking**: are ATC, IC and Purchase events firing correctly (pixel and server-side)? Wrong data leads to wrong fixes.
2. **Promise/inventory mismatch**: does the page deliver what the ad promised? Advertising "a wide selection" with three products wastes spend.
3. **Message match**: the ad's hook is in the H1, the benefit shown above the fold is the same as in the ad, and proof is visible without scrolling.
4. **Page-level analytics**: find the highest-traffic pages with the worst drop-off and fix those first.
5. **Product page structure**: compare against the product page structure in `references/product-page.md`. Most often missing: proof high on the page, a result-oriented hero, delivery and returns info near the button.
6. **Description length**: shorter and scannable beats long.
7. **Checkout friction**: see section 1.
8. **Shipping and returns policy**: free shipping above a threshold and free returns help considered purchases. Build the cost into pricing (e-commerce-kit).
9. **Reviews**: solicit after every order; display photo reviews early.
10. **Mobile friction**: chat widgets covering the CTA, buried navigation, missing "Shop now" on the mobile homepage.
11. **Remarketing and abandoned cart**: most visitors of non-impulse products do not buy on the first visit. Remarketing ads (ads-kit) and cart flows (e-commerce-kit) close the loop.
12. **Pricing mechanics**: anchor-then-discount versus flat price; countdowns only for genuinely time-limited offers.

## 3. SaaS walkthrough: "I have traffic but no paying users"

Go through these in order, and fix the first step that fails:

1. **Tracking**: are visit, signup, activation and payment events firing?
2. **Message match**: does the headline repeat the promise of the ad or query?
3. **Visitor to signup is low**: show the product in use, add proof, clarify who it is for.
4. **Signup friction**: ask only for what is needed, offer one-click sign-in, delay optional setup.
5. **Signup to activation is low**: shorten the path to the first result with templates, sample data or a checklist.
6. **Activation is fine, few upgrades**: check that the paid limit is reached in normal use, that the pricing page is clear and that trial-end messages are sent.
7. **Users cancel quickly**: ask why, and check whether the site promised more than the product does.
