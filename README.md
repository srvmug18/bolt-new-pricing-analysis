# Is Bolt.new worth it? What $25 a month buys, where the tokens go, and which plan to skip

Yes if you want a website, a prototype or a small app live this week. No if it's a product you'll keep rebuilding for a year: token costs rise with project size, and bug-fix loops are the complaint that shows up in every review I read.

Bolt.new is StackBlitz's browser-based app builder. You describe the site in a chat box, an agent writes the code, tests it and publishes it, and Bolt Cloud handles hosting, database and sign-in. Pro starts at **$25 a month for 10M tokens with no daily cap**. The free plan gives 1M tokens a month but caps you at **300K a day**, stamps a "Made in Bolt" badge on the site, and takes it offline when traffic passes its limits. Both sets of numbers come from Bolt's pricing page and help center, read in late October 2026.

> **Most people should start on Pro at $25 a month.** 10M tokens, no daily ceiling, your own domain, no badge, unused tokens rolling over for two months. The free plan is for testing whether the workflow suits you, not for shipping something real.
> 👉 [See what the Pro plan includes and start a build](https://bolt.cello.so/1jCAVtlxjfe)

## Every Bolt.new plan, side by side

| Plan | Price and billing | Monthly tokens | What changes | Start |
| --- | --- | --- | --- | --- |
| Free | $0 | 1M, capped at 300K a day, no rollover | Bolt badge on published sites, no custom domain, 10MB uploads, 10GB bandwidth and 333,333 requests a month, up to 3 collaborators | [Free plan](https://bolt.cello.so/1jCAVtlxjfe) |
| Pro | $25/mo, or $216/yr (about $18/mo) | 10M, no daily cap, rolls over 2 months | Custom domain, badge removed, private sharing, 100MB uploads, 30GB bandwidth and 1M requests, unlimited collaborators, newest models, connectors and MCP, SEO boost, email support | [Pro plan](https://bolt.cello.so/1jCAVtlxjfe) |
| Pro 50 | $50/mo, or $540/yr | 26M | Same features as Pro | [Pro 50](https://bolt.cello.so/1jCAVtlxjfe) |
| Pro 100 | $100/mo | 55M | Same features as Pro | [Pro 100](https://bolt.cello.so/1jCAVtlxjfe) |
| Teams | $30 per member/mo | 10M per paid member, not pooled | Centralized billing, team access management, admin controls, team templates, private NPM registries, design system knowledge, priority support | [Teams plan](https://bolt.cello.so/1jCAVtlxjfe) |
| Enterprise | Custom annual contract, billed by consumption | Unlimited, priced by usage | SSO, audit logs, data governance and retention, dedicated infrastructure, advanced security reviews, 24/7 support | [Enterprise](https://bolt.cello.so/1jCAVtlxjfe) |

Two things the table can't show. Paid prices exclude tax, so the card charge is higher wherever software sales tax applies. And only the top monthly Pro tier and annual Pro plans can buy extra tokens; the reload price appears inside your account, not on the pricing page.

## Where do all the tokens actually go?

Bolt doesn't publish a tokens-per-app figure. Its help docs say most usage comes from syncing your project's files to the AI, which means the same prompt costs several times more on a 40-file dashboard than on a fresh landing page. That single mechanic explains most of the sticker shock in reviews.

One reviewer's test on the $25 Pro plan makes the arithmetic concrete. He built a Pilates studio booking app, ran 24 checks, tried twice to reach data he shouldn't see, and requested 12 changes:

- The first version went live in about **12 minutes**, and it was broken.
- Five fix messages consumed roughly **0.8M tokens**. At 1 hour 25 minutes, 23 of the 24 checks passed.
- The whole test used **5.5M of the 10M monthly tokens**, about **$13.75** at plan price. The first *working* version alone was about **$5.25**.
- All 12 changes landed, one message each, without breaking the three user views. Data handling passed everything: filtering in the admin panel, add and delete, CSV and JSON export.
- Publishing took under two minutes, and the exported code built on his own machine in 3 seconds.

So a small app fits comfortably inside one Pro month. What that test also shows is where the first hour goes: not into building, but into fixing what the first build got wrong. On a bigger project those fix rounds cost more each time, because every message re-reads more files.

Bolt's own marketing claims its agent tests, refactors and iterates with "98% fewer errors" and handles projects "1,000 times larger than before." Treat those as vendor claims, not measured results.

## What does 12 months actually cost?

Monthly billing on Pro is $300 a year. Annual billing is **$216**, which is the 28% saving Bolt advertises, an effective $18 a month or about $1.80 per million tokens against $2.50 on monthly entry.

The 28% is specific to the entry tier. Pro 50 billed yearly is $540 against $600 at monthly rates, roughly 10% off. Pro 100 at $100 a month comes to $1,200 a year, and its per-token rate of about $1.82 is the cheapest of the monthly tiers without going to annual.

If you cancel, unused rolled-over tokens die with the billing cycle unless you resubscribe in time. Cancelling takes four steps (Settings, Subscription & Tokens, Billing details, Cancel subscription), and Bolt warns that the badge returns, private sharing switches off, and banked tokens become inaccessible. Your projects stay.

👉 [Lock in the annual Pro rate at $216](https://bolt.cello.so/1jCAVtlxjfe)

## Which limits only appear in the help docs?

None of these are on the pricing table, and all of them affect what you're buying.

**Team tokens aren't shared.** Each paid Teams member gets their own 10M allowance. A reviewer who prompts all day can't borrow from a teammate who logs in twice a week, and an idle seat still bills $30 a month. Buy Teams for centralized billing and admin controls, not for a shared pool.

**Free hosting cuts off rather than bills over.** Cross 10GB of bandwidth or 333,333 requests and the site goes offline until the next monthly reset. Paid plans include 30GB and 1M requests, then charge pay-as-you-go up to a spending cap you set yourself.

**Supabase needs a paid plan.** Using a Supabase database requires Pro or Teams, even though Bolt's own database is included on Free.

**Model training is on by default in most regions.** A model training setting appeared in early October 2026, switched on by default outside the EU, UK and Switzerland. If you don't want your projects used for training, turn it off yourself.

**Two things you may have read about don't exist as products.** Bolt Lite at $9 a month is a waitlist, not a plan you can buy. Bolt Forge, the agent running on open-source models, was a research preview that ran from 14 September to 14 October 2026 and has ended. The older v1 agent and Discussion Mode were retired on 3 August 2026.

## What does it still get wrong?

**Security has gaps you have to close yourself.** In the same test, a logged-in member sent one request that set their own role to admin, and the app accepted it. Reading other members' bookings, profiles, credits and orders was blocked, and class edits were refused, so the hole was narrow but real. Separately, the password reset link pointed at localhost, which means nobody could change a password on the published site. If you're handling accounts, budget time to review the auth code rather than trusting the default.

**Payments and email are yours to wire up.** Bolt doesn't configure Stripe or an email provider for you; it asks for your own secret keys and webhook secret. That test skipped both entirely.

**Fixing bugs is the expensive part.** The recurring complaint across Trustpilot and third-party reviews is that the agent rewrites whole files to correct its own mistakes, and that a small change to a large app can break unrelated screens.

## Do the ratings agree with each other?

Not remotely, and both numbers are worth knowing.

| Source | Score | Sample | Date |
| --- | --- | --- | --- |
| G2 | 4.3/5 | 95 reviews | 28 October 2026 |
| Trustpilot | 2.1/5 | 215 reviews | 28 October 2026 |

Trustpilot's AI summary of 92 recent reviews says most reviewers were unhappy, citing tokens "consumed without properly resolving recurring software bugs," support that's hard to reach, unexpected account blocks and subscription cost. Some reviewers praise the support and call the app easy to use. Trustpilot also notes that Bolt hasn't invited reviews recently, so the sample "may not be representative," and that it doesn't fact-check reviews. G2's crowd skews toward people who chose the tool for work and stayed.

The gap is real but it isn't mysterious: people who build small things quickly rate it highly, people who spend a week fighting the same bug rate it badly. Both groups are describing the same product.

## Who should buy it, and who shouldn't

**Buy Pro at $25 if** you're a founder testing an idea, a designer prototyping a product, or a freelancer building a small client site on a custom domain. Bolt's strengths are speed to a first version, a real backend with sign-in and storage without extra accounts, and code you can read in Code view, hand-edit for free, and sync to GitHub.

**Buy Teams if** two or more people prompt regularly and you want one bill plus admin controls. Don't buy it for a shared token pool, because there isn't one.

**Buy Pro 50 or Pro 100 if** you consistently run dry mid-month. Upgrading beats buying add-on tokens on the entry tier, because the per-token rate drops.

**Don't buy any tier if** the project will keep growing for months and you need a predictable monthly bill, or if you want the most guided experience with the least technical cleanup. The alternatives below are priced similarly, and I've listed only what's verifiable.

| Tool | Paid entry | Free tier | Where it fits better |
| --- | --- | --- | --- |
| Lovable | Pro $25/mo | 5 build credits a day, up to 30 a month | More polished default design, gentler for non-developers |
| Replit | Core $20/mo, $18/mo billed yearly | None for new users since November 2026 | A full code workspace with hosting in one place |
| v0 | Plus $30 per user/mo including $30 of usage credit; Business $100 per user/mo | 7 messages a day | React and Next.js front ends, with your own backend |

Note how v0 prices: usage is converted to dollar credit per model, rather than Bolt's fixed token allowance. If you want a monthly number you can predict to the dollar, that structure may suit you better.

👉 [Compare the paid tiers before you commit](https://bolt.cello.so/1jCAVtlxjfe)

## Questions people ask before paying

**Is the free plan enough to finish anything?**
For a one-page site or a throwaway prototype, sometimes. The 300K daily cap is the binding constraint: four heavy days empty the month's 1M, and free tokens don't roll over, so you wait for the 1st. A single weekend of long debugging sessions can hit the daily wall on its own.

**Can a team share one token pool?**
No. Teams gives each paid member 10M, and unused allowance stays with that member.

**Is annual billing worth it?**
If you're confident you'll still be building in three months, yes at the Pro tier: $216 against $300, and the per-token rate drops from $2.50 to about $1.80 per million. At Pro 50 the discount is closer to 10%, so run the numbers for your tier.

**What happens to my projects if I cancel?**
They stay, and the account drops to Free. You lose custom domain, private sharing and any banked tokens at the end of the cycle.

## The decision rule

Prototype, marketing site, or a small app you'll hand to a developer later: Pro at $25 a month, monthly billing for the first month, switch to annual once you know you're staying. Two or more people prompting every week with a need for admin controls and one invoice: Teams. Hitting the token ceiling two months running: move up a tier instead of buying add-ons. A product that will keep growing for a year with a budget you have to forecast: prototype in Bolt, then move the code to a full workspace, or start in one.

Before you enter a card, confirm two things. Whether sales tax applies to you, since every published price excludes it. And how big your project will be in three months, because that, not your prompt quality, decides what each message costs.

👉 [Start on Bolt.new and pick the plan that matches your project](https://bolt.cello.so/1jCAVtlxjfe)
