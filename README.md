# make.com 1 Month Free: What the 10,000-Credit Trial Includes, How to Claim It, and What Happens on Day 31

Make's one-month free offer is real, and it is a different thing from the free plan on the pricing page. A new account created through a partner link gets 30 days on a paid tier with **10,000 credits**, and no credit card is entered at any point. Eligibility is the real constraint: the promotion attaches to the link, so an existing Make login cannot claim it.

One detail to settle before you sign up. Partner pages disagree on the name of the tier you land on. Some call it the Pro plan, others call it Core. The free month gives you a full paid tier with no feature gating and the same 10,000 credits either way, and Make has been migrating customers to a simplified single plan structure through late 2026, which is why the labels drift. Check the subscription page inside your account for the actual name.

> **The short version:** 30 days on Make's paid tier, **10,000 credits** instead of the free plan's 1,000, unlimited active scenarios instead of 2, a 1-minute scheduling floor instead of 15, no card, no coupon code, new accounts only. Use the month to measure what your real workflows burn, then decide whether to keep paying.
>
> 👉 [Claim the free month with 10,000 credits](https://www.make.com/en/register?pc=mation)

## The full plan lineup, and what the free month sits on top of

Make currently shows five tiers: Free, Core, Pro, Teams and Enterprise. The table below uses the annual-billing prices displayed to US visitors on Make's pricing page on 30 November 2026.

| Plan | Credits/month | What changes | Price (annual billing, US) | Start |
| --- | --- | --- | --- | --- |
| **Free** | 1,000 | 2 active scenarios, 15-minute minimum interval, 5-minute runs, 512 MB transfer, 7-day logs, no Make API | $0 | [Free plan](https://www.make.com/en/register?pc=mation) |
| **Core** | 10,000 | Unlimited scenarios, 1-minute interval, 40-minute runs, 100 MB files, 5 GB transfer, 30-day logs, API access | from $12/mo | [Core](https://www.make.com/en/register?pc=mation) |
| **Pro** | Higher allowance, set on the pricing slider | Everything in Core plus priority execution, custom variables and full-text execution log search | from $21/mo | [Pro](https://www.make.com/en/register?pc=mation) |
| **Teams** | Higher allowance | Team roles and shared workspace features on top of Pro, for groups running automations together | from $38/mo | [Teams](https://www.make.com/en/register?pc=mation) |
| **Enterprise** | Custom | Custom functions, SSO, overage protection, 24/7 support, access to Make's Value Engineering team | Custom quote | [Talk to Make](https://www.make.com/en/register?pc=mation) |

Two things about those numbers. Make prices by billing country, not by a single global list: the same 30 November check showed Core at $11 and Pro at $20 for Western Europe and Canada, and $9/$16 for most other countries. That regional $9 is where the widely quoted "from $9 a month" figure comes from. Monthly billing costs more than the annual rates above; an October 2026 check of the same page listed Core at $16/month on monthly billing, which gives you a sense of both the annual discount and how much these figures have been moving.

On app coverage: Make's own pricing page now says **3,500+ apps**, while most third-party write-ups still repeat the older 3,000+ figure. Every plan, including Free, connects to the full catalogue.

## Free plan vs the free month, feature by feature

This is the comparison that decides whether the offer is worth the five minutes it takes to claim.

|  | Free plan | Free month (paid tier) |
| --- | --- | --- |
| Price | $0, no expiry | $0 for 30 days |
| Credits | 1,000/month | 10,000 for the month |
| Active scenarios | 2 | Unlimited |
| Fastest schedule | Every 15 minutes | Every minute |
| Max run time per execution | 5 minutes | 40 minutes |
| Max file size | 5 MB | 100 MB |
| Data transfer | 512 MB | 5 GB |
| Execution logs kept | 7 days | 30 days |
| Make API access | No | Yes |
| Priority execution, custom variables, full-text log search | No | Yes |
| Credit card required | No | No |

The 10,000 vs 1,000 gap gets the attention, but the 2-scenario cap is what actually stops people. Two automations is one real workflow plus one experiment, and most builds hit that ceiling inside a week. The 15-minute floor is the second wall: any process that needs to react in seconds cannot run on Free unless it uses a webhook trigger, which still fires instantly.

## What 10,000 credits actually pays for

Make switched its billing unit from operations to **credits in August 2025**. A standard module action costs one credit. A trigger costs one credit every time it checks for data, including the checks that find nothing. Credits are charged per item, not per run, so a trigger returning 10 rows into a two-action scenario costs 1 + 20 = 21 credits, not 3.

That last rule is where trial budgets die. Four workloads, priced at the trial allowance:

- **5-module scenario, run on demand:** 5 credits per run, so 10,000 credits covers about 2,000 runs a month, roughly 66 a day. The same build on the free plan gets 200 runs.
- **5-module scenario, hourly:** 5 × 24 × 30 = 3,600 credits a month, so two or three automations of that size fit comfortably.
- **20-module daily report:** 600 credits a month. Fits with most of the allowance untouched.
- **Polling every 15 minutes:** 96 checks a day, about 2,880 credits a month before a single module does any work. That one schedule is nearly three times the entire free allowance.

Two module types break the one-credit rule. Code steps bill at 2 credits per second of execution. AI modules bill by tokens: one credit buys about 18,080 input tokens or 2,260 output tokens on Make's small model, and 3,616 input or 452 output tokens on the large one. An AI summarisation step in a high-volume scenario will outspend the rest of the workflow combined.

The design lesson is cheap to apply: credit cost follows run frequency far more than workflow complexity. Where an app offers a webhook, use it instead of polling and the bill drops by an order of magnitude.

## How to claim it in four steps

1. Open the registration page through the partner link. The promotion travels in the link parameters, so there is nothing to type in later and no coupon field to hunt for.
2. Create a new account with email, Google or Microsoft. No card details are requested at this stage.
3. Pick the data centre region closest to you. Changing it afterwards is painful, so don't click through that screen on autopilot.
4. Open your organisation's subscription page and confirm the paid tier and the 10,000-credit allowance are showing before you start building.

Two failure modes are worth naming. Signing up from the link with an email that already has a Make account does nothing; the offer only applies to accounts created through it, and it cannot be stacked onto an existing subscription. And a free month spent reading documentation is a wasted month. Build one small scenario that touches a system you actually use on day one, then move to your most repetitive manual task in week one.

👉 [Start the 30-day paid-tier trial, no card needed](https://www.make.com/en/register?pc=mation)

## Day 31: what stops working, and what doesn't

No card was entered, so there is nothing for Make to charge automatically. The account drops back to the Free plan: 1,000 credits a month and 2 active scenarios.

Scenarios beyond those two are **deactivated, not deleted**. Everything you built stays in the account and reactivates the moment you upgrade, which removes most of the risk from building ambitiously during the trial. Nothing you assemble in the month is lost if you decide to walk away.

If you do continue, the cheapest sensible step is Core, which is the same tier the free month runs on and the one that keeps unlimited scenarios and the 1-minute schedule. Pro only becomes worth the extra money when you need custom variables shared across scenarios, full-text log search, or priority execution. Diarise the sign-up date and check the subscription page a few days before the month ends, since the plan structure has been changing and the figure you saw at sign-up may not be the one quoted at renewal.

## Who should skip this

If your entire requirement is one two-step automation, such as a form submission appended to a spreadsheet, the free plan covers it permanently and the trial adds nothing you will use. If you also want the fastest possible route to a working automation without learning a new interface, Zapier is the easier start; it runs about $20 a month for 750 tasks, which is a small task allowance next to Make's credit volumes but arrives with a gentler learning curve.

WhatAITools, which scored Make 8.5/10, makes the same point from the other direction: Make has a genuine learning curve, and simple two-step automations get working faster elsewhere. That trade is worth taking when you have several processes to connect, because the per-task economics and the unlimited-scenarios structure on the paid tier favour Make at any real volume. The free month exists precisely to let you find out which side of that line you sit on without paying to guess.

## FAQ

**Is the free plan permanent?**
Yes. It is $0 with no expiry: 1,000 credits a month, 2 active scenarios, 15-minute minimum interval, full app catalogue. It is a plan, not a lapsed trial.

**Do I need a credit card for the free month?**
No. Email, Google or Microsoft sign-in is enough. A card only appears if you choose to continue on a paid plan afterwards.

**Can I add the free month to the account I already have?**
No. It applies to new accounts created through the partner link. Existing accounts cannot stack it.

**Is the free month Pro or Core?**
Partner pages label it differently. Make's own affiliate communication describes it as one month on the Pro plan with 10,000 ops/month, while other partner pages present it as Core with 10,000 credits. Check the plan name shown on your subscription page and treat that as authoritative.

**Why do AI steps cost so much more than normal ones?**
Standard module actions are flat-rated at one credit. AI modules bill against token consumption, so a long prompt or a large document can cost many credits in a single run.

**What happens to my credits if I upgrade mid-month?**
Unused credits expire at the end of the billing cycle on paid plans, and extra credits bought beyond your allowance cost your plan's per-credit rate plus 25%, sold in blocks of 1,000. Budget for the allowance rather than planning to top up.

## Picking your path

Only one simple automation running indefinitely: stay on Free, skip the trial entirely. Several processes, or a business workflow you need to cost out before committing: claim the free month, build three real scenarios in the first two weeks, and read your usage meter at the end of week three. That number, not any table, tells you whether Core at roughly $9 to $12 a month covers you or whether you need the next tier. If you get to day 25 and the meter still shows a comfortable margin, Core is the whole answer.

Before the month ends, confirm two things on your subscription page: the plan name and credit allowance currently attached to your account, and the renewal price for your billing country. Both have shifted during Make's pricing migration, and the only version that binds you is the one displayed there.

👉 [Claim the free month with 10,000 credits](https://www.make.com/en/register?pc=mation)
