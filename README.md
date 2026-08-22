# DigitalOcean PaaS Pricing Explained: Which App Platform Plan to Pick, How Costs Add Up, and Whether It's Worth It (With a Free-Tier Walkthrough and Full Plan Breakdown)

If you've ever stared at a cloud pricing page trying to figure out whether a "shared 1 vCPU / 512 MiB" container is enough for your side project, you're in the right place. DigitalOcean PaaS pricing — specifically the App Platform — looks deceptively simple on the surface: a free tier, then $5/month and up. But the moment you start mixing web services, workers, static sites, and databases, the math gets fuzzy fast.

This guide walks through how DigitalOcean's App Platform actually charges you, what each plan gets you, where the hidden-ish costs live, and how it stacks up against Heroku, Render, and Vercel. I'll also point out where the free tier genuinely works and where it quietly stops being free. If you want to skip ahead, the full plan comparison table is further down.

## What DigitalOcean App Platform Actually Is (And Why Pricing Here Is Different)

App Platform is DigitalOcean's fully managed Platform-as-a-Service. You push code from GitHub, GitLab, or Bitbucket — or hand it a container image from Docker Hub, DOCR, or GHCR — and it builds, deploys, runs, and scales the thing for you. No SSH into a box, no nginx config files, no hand-rolled systemd units.

The pricing model is **modular and per-component**. That's the part that trips people up. An "app" on App Platform isn't a single billable unit. It's a container that holds one or more components: web services, workers, jobs, static sites, and databases. Each component is billed separately based on its container size and how many instances of it are running. So when someone asks "how much does an App Platform app cost," the honest answer is "depends on what's inside it."

This is genuinely different from Heroku's dyno model or Render's per-service pricing in one important way: DigitalOcean attaches **egress bandwidth allowance directly to each container instance**, not to a flat tier. Bigger containers come with more included transfer. That detail matters a lot once your app starts getting traffic.

## The Free Tier: What You Actually Get for $0

Let's start here because it's the most common entry point and the most commonly misunderstood.

The free tier covers **static sites only** — think Gatsby, Hugo, Jekyll, or a `next export` build. Specifically:

- Up to **3 apps** that use only static site components, at no charge
- **1 GiB of outbound data transfer per app** per month
- Deployment from GitHub and GitLab
- Automatic HTTPS, custom domains, global CDN, DDoS mitigation
- Unlimited team members

The catch: the moment you add a web service, a worker, a job, or a database to an app, it's no longer a "static-only" app and the whole app moves to paid billing. Additional static-only apps beyond the first three cost **$3.00 per app per month**. Outbound transfer past the 1 GiB allowance is **$0.02 per GiB**.

So the free tier is genuinely free for a portfolio site, a docs site, or a small marketing page. It is not free for a Next.js app with API routes, a Django backend, or anything with a server component. If you're deploying your first app and want to stay at $0, build it as a static export.

You can get started with the free tier here: 👉 [Deploy your first static site on App Platform](https://bit.ly/DigitaLocean)

## How Paid Billing Actually Works (The Part Most Guides Skip)

Once you're on a paid app, the model is **per-second billing with a one-minute minimum**. Create a component, run it for 30 seconds, destroy it — you're still charged the $0.01 minimum. Leave a $10/month container running for a full month and you pay $10. Run it for half the month and you pay roughly $5.

A few rules that catch people off guard:

- **Components are billed for the first 28 days of the month after creation.** Renaming a component restarts the 28-day count, which can produce extra charges at month-end. Don't rename things casually near the end of the month.
- **Jobs are only billed while they run**, unlike web services which bill continuously. A cron job that runs for 2 minutes a day costs almost nothing.
- **Bandwidth allowance is pooled at the team level**, not per app. All your apps' container allowances add up into one bucket. Unused transfer doesn't roll over and can't move between teams.
- **There are no build fees and no image storage fees.** This is a real cost saver versus platforms that charge for CI minutes or registry storage.

The example DigitalOcean itself gives: an app with 2 static sites, 1 worker running 2 instances of the $10 container, and 1 service running 1 instance of the $20 container. Static sites are $0. Worker: 2 × $10 = $20. Service: 1 × $20 = $20. Total: **$40/month plus any bandwidth overage**.

## The Full Plan Comparison: Every Container Size on App Platform

Here's where most articles get vague. I'm not going to do that. Below is every container plan DigitalOcean currently offers on App Platform, pulled from the official pricing page and docs. Shared plans use a vCPU shared with other tenants; dedicated plans give you a whole CPU to yourself and unlock autoscaling.

| Plan (CPU type) | vCPU | RAM | Bandwidth Allowance | Manual Scaling | Autoscaling | Price / month | Get Started |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Free tier (static only) | — | — | 1 GiB | No | No | $0 | [Start free](https://bit.ly/DigitaLocean) |
| Shared (Fixed) | 1 shared | 512 MiB | 50 GiB | No | No | $5.00 | [Deploy on $5 plan](https://bit.ly/DigitaLocean) |
| Shared (Fixed) | 1 shared | 1 GiB | 100 GiB | No | No | $10.00 | [Deploy on $10 plan](https://bit.ly/DigitaLocean) |
| Shared | 1 shared | 1 GiB | 150 GiB | Yes | No | $12.00 | [Deploy on $12 plan](https://bit.ly/DigitaLocean) |
| Shared | 1 shared | 2 GiB | 200 GiB | Yes | No | $25.00 | [Deploy on $25 plan](https://bit.ly/DigitaLocean) |
| Shared | 2 shared | 4 GiB | 250 GiB | Yes | No | $50.00 | [Deploy on $50 plan](https://m.do.co/c/4aea30b73) |
| Dedicated | 1 dedicated | 512 MiB | 100 GiB | Yes | Yes | $29.00 | [Deploy on $29 plan](https://bit.ly/DigitaLocean) |
| Dedicated | 1 dedicated | 1 GiB | 200 GiB | Yes | Yes | $34.00 | [Deploy on $34 plan](https://bit.ly/DigitaLocean) |
| Dedicated | 1 dedicated | 2 GiB | 300 GiB | Yes | Yes | $39.00 | [Deploy on $39 plan](https://bit.ly/DigitaLocean) |
| Dedicated | 1 dedicated | 4 GiB | 400 GiB | Yes | Yes | $49.00 | [Deploy on $49 plan](https://bit.ly/DigitaLocean) |
| Dedicated | 2 dedicated | 4 GiB | 500 GiB | Yes | Yes | $78.00 | [Deploy on $78 plan](https://bit.ly/DigitaLocean) |
| Dedicated | 2 dedicated | 8 GiB | 600 GiB | Yes | Yes | $98.00 | [Deploy on $98 plan](https://bit.ly/DigitaLocean) |
| Dedicated | 4 dedicated | 8 GiB | 700 GiB | Yes | Yes | $156.00 | [Deploy on $156 plan](https://bit.ly/DigitaLocean) |
| Dedicated | 4 dedicated | 16 GiB | 800 GiB | Yes | Yes | $196.00 | [Deploy on $196 plan](https://bit.ly/DigitaLocean) |
| Dedicated | 8 dedicated | 32 GiB | 900 GiB | Yes | Yes | $392.00 | [Deploy on $392 plan](https://bit.ly/DigitaLocean) |

A couple of things to notice in that table:

1. **The two "Fixed" shared plans ($5 and $10) cannot scale horizontally.** You get exactly one container, no more. That's fine for a low-traffic blog backend or a hobby API; it's a problem the day you get a Hacker News hug.
2. **Autoscaling is dedicated-only.** Shared plans support manual scaling (you bump the instance count by hand), but only dedicated plans can scale up and down automatically based on CPU usage. This is the single biggest reason people upgrade from shared to dedicated.
3. **Bandwidth scales with the box.** The $5 plan includes 50 GiB of outbound transfer. The $392 plan includes 900 GiB. If you run multiple instances, the allowances stack — five $29 dedicated instances give you 500 GiB of pooled transfer.

## The Add-Ons That Quietly Show Up on Your Bill

Beyond the container cost, there are three line items that tend to surprise people on their first invoice:

- **Development Database — $7.00/month** for 512 MiB of PostgreSQL. It's tied to the app (destroyed if the app is destroyed), not backed up by default, and only reachable from inside the app. Useful for prototyping; not a real production database.
- **Dedicated Egress IP — $25.00/month per app.** Provisions two Droplets under the hood to give your app a pair of static IPs for IP whitelisting with third-party APIs. Billed per second up to the cap.
- **Bandwidth overage — $0.02 per GiB** beyond your pooled allowance. Inbound is free. For context, AWS standard egress is around $0.09/GB, so DigitalOcean's overage is roughly a quarter of that.

There's also a small but real gotcha: **you can't currently see your cumulative App Platform bandwidth usage in the dashboard.** You can see per-app ingress, but not the pooled team-level allowance or how close you are to the limit. People who get surprised by overage bills usually get surprised here. Set a billing alert.

## How to Pick a Plan Without Overthinking It

Here's the decision tree I'd actually use:

**Static site (portfolio, docs, marketing page):** Free tier. Done. You get 3 apps and 1 GiB each, which is plenty for most personal sites.

**Single small backend (API, bot, webhook handler, low-traffic blog on Django/Flask):** Start with the **$5 shared fixed plan**. 512 MiB of RAM is tight but workable for a lot of Node and Python apps. If you outgrow it, the $10 fixed plan doubles your RAM and bandwidth for twice the price.

**Small production app with a database and occasional traffic spikes:** The **$12 shared plan** is the sweet spot. You get manual scaling (so you can run two instances during a launch), 1 GiB RAM, and 150 GiB of transfer. Pair it with a $7 dev database for prototyping, then move to a Managed Database when you need backups and real capacity.

**Anything where downtime costs money (SaaS, e-commerce, paid product):** Skip shared and go to a **dedicated plan**. The cheapest dedicated is $29/month for 1 vCPU / 512 MiB, but the value play is the **$39 dedicated plan** with 1 vCPU / 2 GiB / 300 GiB transfer — that's the one where autoscaling kicks in and you actually get to set and forget.

**AI/ML inference, heavy workers, real compute:** The dedicated 4 vCPU and 8 vCPU plans ($156 and $392). These are the ones you'd reach for if you're serving models or running data pipelines as App Platform components.

If you want to just try the paid tier without committing real money, the referral link gets you started with credit — 👉 [claim your signup credit and deploy your first paid app](https://bit.ly/DigitaLocean).

## How DigitalOcean PaaS Pricing Compares to Heroku, Render, and Vercel

This is the question everyone actually has, so let's not dance around it. Numbers below are the published entry-level paid pricing for a small web service as of the most recent check; they shift, so treat them as ballpark.

| Provider | Cheapest paid web service | What you get | Bandwidth | Autoscaling |
| --- | --- | --- | --- | --- |
| **DigitalOcean App Platform** | $5/mo | 1 shared vCPU, 512 MiB, fixed 1 instance | 50 GiB included, $0.02/GiB over | Dedicated plans only |
| **Heroku** | ~$7/mo (Eco) / ~$25/mo (Basic) | 512 MiB dyno | 0 (Heroku bills bandwidth separately, ~$0.10/GB after free tier) | Manual on Basic, autoscaling via add-ons |
| **Render** | $19/mo (Starter, has a baseline fee) | 512 MiB, 0.1 CPU | 100 GB included, $0.10/GB over | Manual; autoscaling on higher tiers |
| **Vercel** | $20/mo (Pro) | Serverless functions, usage-based | 1 TB included on Pro, then $0.15/GB | Automatic (serverless) |

A few honest observations from people who've used more than one of these:

- **DigitalOcean is meaningfully cheaper for a continuously-running small container.** A $5 App Platform container running 24/7 costs $5/month. A Render Starter with the same footprint costs $19/month because of the baseline fee. Heroku Basic is $25/month. For an always-on API or worker, DigitalOcean wins on price.
- **Vercel wins for serverless frontends with spiky traffic.** If your app is mostly static with occasional function invocations, Vercel's free hobby tier and $20 Pro tier are hard to beat. DigitalOcean's free tier is static-only too, but Vercel's DX for Next.js is more polished.
- **Heroku still wins for pure developer experience.** `git push heroku main` and add-ons via `heroku addons:create` are hard to beat for someone who's never touched a container. You pay for it.
- **Render sits in the middle** — better DX than DigitalOcean for some stacks (Elixir Phoenix comes up a lot), more expensive than DigitalOcean, cheaper than Heroku.

The Blub Blub case study on DigitalOcean's own site is a real data point here: their lead backend engineer is quoted saying App Platform was "much much cheaper than Heroku and it also abstracted away a layer of complexity that we just didn't need to deal with." That matches the math.

## Common Pain Points People Hit (And How to Avoid Them)

**"My free app suddenly started billing me."** You added a non-static component. The free tier is strictly static-only. A single API route in a Next.js app, a single Django view, a single worker — any of those flips the whole app to paid. If you want free, build static.

**"I got a bandwidth bill I didn't expect."** Two causes. One: you ran over your pooled allowance and there's no visible meter for App Platform. Set a billing alert. Two: you have multiple apps and assumed each had its own allowance — they're pooled at the team level.

**"My $5 plan can't handle traffic."** Right — the $5 and $10 shared fixed plans are capped at one instance. You can't scale horizontally. If traffic matters, you need at minimum the $12 shared plan (manual scaling) or, better, a dedicated plan with autoscaling.

**"I renamed a component and got charged extra."** That's the 28-day billing rule. Renaming restarts the count. Don't rename near month-end.

**"Autoscaling doesn't work on my shared plan."** Autoscaling is dedicated-only by design. Shared vCPUs are subject to noisy-neighbor effects, so DigitalOcean doesn't trust them for autoscaling decisions. If you need autoscaling, you need dedicated.

**"I want a database but the dev one is too limited."** The $7/mo dev database is for prototyping only — no backups, tied to the app, 512 MiB max. For anything real, use a Managed Database (PostgreSQL, MySQL, Redis, Kafka, OpenSearch) and connect it to your app over the VPC.

## A Quick Deployment Walkthrough (So You're Not Staring at a Blank Screen)

If you've never deployed to App Platform, here's the short version:

1. Push your code to GitHub, GitLab, or Bitbucket. Or build a container image and push it to Docker Hub, DOCR, or GHCR.
2. In the DigitalOcean control panel, click **Create** → **App Platform** (or use the 👉 [signup link](https://bit.ly/DigitaLocean) if you don't have an account yet).
3. Pick your source — a repo or a container image. App Platform auto-detects the framework (Node, Python, Django, Go, PHP, static site) and suggests a build. You can override with a Dockerfile if you want.
4. Choose your component type: web service, worker, job, or static site. Pick a container size from the table above.
5. Add environment variables, connect a database if you need one, set your domain (App Platform handles HTTPS automatically).
6. Hit **Deploy**. First deploy usually takes a couple of minutes. Subsequent deploys on `git push` are faster.

For a monorepo, you can deploy each service (frontend, backend, payment worker) as a separate component within a single app, each with its own container size and scaling rules. This is the part that makes the modular pricing actually useful — you can size each piece independently instead of paying for one big box that covers everything.

## The $200 Credit Question (What the Referral Link Actually Gets You)

This comes up constantly, so here's the straight answer. New DigitalOcean accounts created through a referral link get **$200 in credit valid for 60 days**. That credit applies to all billable products — App Platform, Droplets, Managed Databases, Spaces, the works. After the 60-day window, any unused credit expires. On top of that, DigitalOcean auto-applies a small $5 signup credit with a 90-day window, no promo code needed.

Practically, that means you can run a $12 shared plan, a $7 dev database, and a small static site for two months without spending a cent of your own money — and you'll have enough headroom to actually test what happens when you scale up to a $39 dedicated plan for a few days. That's a real opportunity to figure out which tier you actually need before you commit.

👉 [Use the referral link to claim the $200 credit and start deploying](https://bit.ly/DigitaLocean)

## When App Platform Is the Wrong Choice

Being honest about the flip side: App Platform isn't always the answer.

- **If you need full OS-level control** — custom kernel modules, weird system packages, systemd units — you want a Droplet, not App Platform. App Platform is opinionated about the runtime.
- **If you're running a single static site and nothing else**, Cloudflare Pages, Netlify, and Vercel all have more generous free tiers for that specific case (more bandwidth, more builds).
- **If your workload is purely serverless with long idle periods**, Vercel or AWS Lambda will likely cost less than a continuously-running App Platform container, since App Platform's smallest paid plan is a fixed $5/month whether it gets traffic or not. (App Platform does have a manual archive/restore feature to stop charges when idle, but you have to remember to use it.)
- **If you need multi-region active-active deployment**, App Platform is single-region per app. You'd be looking at a more complex setup.

## The Bottom Line on DigitalOcean PaaS Pricing

DigitalOcean's App Platform pricing is genuinely one of the more transparent models in the PaaS space. No build fees, no image storage fees, per-second billing, bandwidth bundled into the container, and a real free tier for static sites. The trade-off is that you have to understand the modular model — apps contain components, components have sizes, sizes have bandwidth allowances, and everything stacks.

If you're deploying your first app, start with the free tier if it's static, or the $5 fixed plan if it's a small backend. Use the 👉 [$200 signup credit](https://bit.ly/DigitaLocean) to test the $12 and $39 plans for a week each and see which one your app actually needs. Most small projects land on the $12 shared plan. Most production apps land on a dedicated plan between $29 and $49. The big dedicated plans ($156 and $392) are for compute-heavy workloads and you'll know if you need them.

The thing I'd actually tell a friend: don't overthink the first pick. The pricing is per-second and you can change plans without redeploying. Pick something, ship the app, watch the bill for a week, then adjust. The plan you start with is almost never the plan you end up on, and that's fine — it's priced to let you be wrong cheaply.
