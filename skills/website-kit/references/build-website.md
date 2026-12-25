# Building the website

## 1. Platform, theme and domain

- **Platform barely matters.** If the store underperforms, switching platforms will not fix it.
- **Stores**: default to Shopify for non-technical users; WooCommerce only if someone is comfortable with WordPress.
- **SaaS**: keep the marketing site easy to edit and publish without releasing the app.
- Use a popular, well-reviewed theme. This is not the place to be a design maverick.
- **Domain**: matches what is sold and what people search, or is a distinctive product name, easy to spell from hearing it, no hyphens or ambiguous sounds.
- Launch a functional first version in days to two weeks. Polishing for months loses seasonality and learning time.

## 2. Site structure and must-haves

When asked to review or build a store or SaaS website, check the shared list plus the matching one. Missing items are common, fixable causes of low trust and low conversion.

### Every website

- **Hero image** that reflects the niche and makes an immediate first impression (once it works, it can be reused for years).
- **Slogan/message matching the ads**: if ads say "handmade in Europe" or "invoices in two minutes", the homepage says it immediately.
- **Restrained design**: mainstream fonts, no dark backgrounds or "creative" fonts unless a professional designer is involved.
- **About Us / story page** with real people and ideally a photo. One of the most visited pages on a new website and the most often missing.
- **Favicon.**
- **Social icons and a footer** with policies and social links.
- **No pop-ups or push notifications** unless they offer real value (a soft discount or a useful guide, not "join our newsletter").
- **Cookie consent** through a standard plugin.
- **FAQ page** built from real recurring customer questions.
- **Terms, Privacy and Contact pages**: non-negotiable.

### Online stores

- **Shipping and Returns pages**: non-negotiable.
- **Main menu with real categories** (not a hidden burger menu on desktop), named the way people search.
- **Trusted payment methods** for the target market; buy-now-pay-later (Klarna-style) for higher prices. An obscure processor saves fees and loses more in conversion.
- **No forced account creation** at checkout.
- **Familiar UX**: cart top right, standard navigation, breadcrumbs, related products, working filters (size, category), bestsellers surfaced first.

### SaaS websites

- **A headline that says what the product does and for whom**, with one primary call to action (start a trial or sign up).
- **The product shown in use**: screenshots or a short video of the real interface.
- **Pricing page** that is easy to find, with plans, limits and billing period stated.
- **Feature and use-case pages**, named the way people search.
- **Proof**: real customer quotes, logos used with permission, case studies.
- **Trust pages**: security and data handling, plus a DPA (data processing agreement) when business customers' personal data is processed.
- **Help center or documentation**, and a visible way to reach support.
- **Login** link in the header, separate from the signup button.

### Internal linking as structure

Every guide links to its category or use-case page and to two relevant product or feature pages; every product or feature page links to one guide and the FAQ. Anchors describe the target ("waterproof hiking boot sizing guide"), never "click here". This serves both discovery and SEO (see `references/seo.md`).

## 3. Speed and technical health

**Core Web Vitals on mobile**: LCP < 2.3 s, CLS < 0.1, INP < 200 ms.
- Compress and properly size images.
- Defer non-critical scripts.
- Limit apps: every app adds scripts. Remove unused ones weekly.
- Prioritize useful content in loading order.
- Add marked-up breadcrumbs (helps users, linking and SEO).

Check event tracking after every theme or app change.
