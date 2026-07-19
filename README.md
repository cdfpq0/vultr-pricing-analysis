# Vultr cost per month too confusing? Cloud Compute vs High Frequency vs Optimized vs Bare Metal — full pricing breakdown, hidden fees exposed, $300 free credit claim steps (with all-plan comparison table)

Last Tuesday I logged into a Vultr billing dashboard and noticed a $24/month server had quietly crept up to $38. Backup toggle. Snapshot from three weeks ago I forgot to delete. Reserved IPv4 on a sandbox I never used. The headline price was honest. The total was not.

**Vultr cost per month** is the number most people Google before they sign up — and the number that almost never matches the final invoice. Vultr is a global cloud infrastructure provider (founded 2014, 32+ data centers, 80M+ servers launched per its own marketing) that sells virtual machines, bare metal, GPUs, managed databases, and Kubernetes by the hour, capped at monthly rates. The advertised entry is $2.50/month. The number you actually pay depends on which CPU tier you pick, whether you need IPv4, how much you back up, and whether you remember that "stop" does not mean "stop billing."

This article breaks down every Vultr plan, the real monthly cost after add-ons, the three current free-credit promos, and the five billing traps that catch new users off guard.

## What "cost per month" actually means on Vultr

Vultr bills two ways depending on the product line:

- **672-hour monthly cap** — used by Cloud Compute (Regular Performance). You pay hourly until you hit 672 hours (28 days), then the rest of the calendar month is free. On a 31-day month you effectively get 3 free days.
- **730-hour monthly average** — used by High Frequency, Optimized Cloud Compute, Bare Metal, and GPU. You pay for actual calendar hours, so a 31-day month costs about 8.5% more than a 28-day month.

Most plan pages show a "monthly" price. That number is the cap or the 730-hour estimate — it is the ceiling, not the floor. A server you destroy on day 15 of a 672-cap plan costs roughly half the listed monthly price.

In plain language: the monthly price on Vultr's pricing page is the maximum you will pay if you leave the server running 24/7. Anything you shut down early is prorated by the hour.

## Vultr Cloud Compute: the shared-CPU tiers most people pick

These are the virtual machines running on shared vCPUs. Two sub-tiers matter.

**Regular Performance** uses previous-generation Intel CPUs and SATA SSD. Cheapest, slowest.

| Plan | vCPU | RAM | Storage | Bandwidth | Monthly | Hourly |
|---|---|---|---|---|---|---|
| IPv6-only starter | 1 | 0.5 GB | 10 GB | 0.5 TB | $2.50 | $0.004 |
| IPv4 starter | 1 | 0.5 GB | 10 GB | 0.5 TB | $3.50 | $0.005 |
| 1GB | 1 | 1 GB | 25 GB | 1 TB | $5 | $0.007 |
| 2GB | 1 | 2 GB | 55 GB | 2 TB | $10 | $0.015 |
| 2 vCPU / 2GB | 2 | 2 GB | 65 GB | 3 TB | $15 | $0.022 |
| 2 vCPU / 4GB | 2 | 4 GB | 80 GB | 3 TB | $20 | $0.030 |
| 4 vCPU / 8GB | 4 | 8 GB | 160 GB | 4 TB | $40 | $0.060 |
| 6 vCPU / 16GB | 6 | 16 GB | 320 GB | 5 TB | $80 | $0.119 |
| 8 vCPU / 32GB | 8 | 32 GB | 640 GB | 6 TB | $160 | $0.238 |
| 16 vCPU / 64GB | 16 | 64 GB | 1280 GB | 10 TB | $320 | $0.476 |
| 24 vCPU / 96GB | 24 | 96 GB | 1600 GB | 15 TB | $640 | $0.952 |

That $2.50 line is real, but it ships IPv6-only. Most production web apps, APIs, and integrations with legacy services still want IPv4 — so the practical entry is $3.50. 👉 [Pick a Cloud Compute plan and check current discounts](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J)

**High Frequency** runs on 3GHz+ Intel Xeon with NVMe. Disk I/O roughly triples versus the SATA tier, which matters for databases, Redis, and busy WordPress.

| Plan | vCPU | RAM | NVMe Storage | Bandwidth | Monthly | Hourly |
|---|---|---|---|---|---|---|
| HF 1GB | 1 | 1 GB | 32 GB | 1 TB | $6 | $0.009 |
| HF 2GB | 1 | 2 GB | 64 GB | 2 TB | $12 | $0.018 |
| HF 2 vCPU / 2GB | 2 | 2 GB | 80 GB | 3 TB | $18 | $0.027 |
| HF 2 vCPU / 4GB | 2 | 4 GB | 128 GB | 3 TB | $24 | $0.036 |
| HF 3 vCPU / 8GB | 3 | 8 GB | 256 GB | 4 TB | $48 | $0.071 |
| HF 4 vCPU / 16GB | 4 | 16 GB | 384 GB | 5 TB | $96 | $0.143 |
| HF 6 vCPU / 24GB | 6 | 24 GB | 448 GB | 6 TB | $144 | $0.214 |
| HF 8 vCPU / 32GB | 8 | 32 GB | 512 GB | 7 TB | $192 | $0.286 |
| HF 12 vCPU / 48GB | 12 | 48 GB | 768 GB | 8 TB | $256 | $0.381 |

A High Performance AMD line mirrors these prices and specs (same $6 to $144 range), just on AMD EPYC instead of Intel. 👉 [Compare all High Frequency plans side by side](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J)

## Optimized Cloud Compute: dedicated vCPUs when shared gets noisy

These run on dedicated AMD EPYC cores. No noisy neighbors. Four flavors.

**General Purpose** — balanced CPU/RAM/NVMe for web servers, e-commerce, game servers, APIs, relational databases.

| vCPU | RAM | NVMe | Bandwidth | Monthly |
|---|---|---|---|---|
| 1 | 4 GB | 30 GB | 4 TB | $30 |
| 2 | 8 GB | 50 GB | 5 TB | $60 |
| 4 | 16 GB | 80 GB | 6 TB | $120 |
| 8 | 32 GB | 160 GB | 7 TB | $240 |
| 16 | 64 GB | 320 GB | 8 TB | $480 |
| 24 | 96 GB | 480 GB | 9 TB | $720 |
| 32 | 128 GB | 640 GB | 9 TB | $960 |
| 40 | 160 GB | 768 GB | 10 TB | $1,200 |
| 64 | 192 GB | 960 GB | 11 TB | $1,920 |
| 96 | 256 GB | 1280 GB | 12 TB | $3,840 |

**CPU Optimized** — extra CPU relative to RAM, for video encoding, batch jobs, CI/CD, HPC, analytics.

| vCPU | RAM | NVMe | Bandwidth | Monthly |
|---|---|---|---|---|
| 1 | 2 GB | 25 GB | 4 TB | $28 |
| 2 | 4 GB | 50 GB | 5 TB | $40 |
| 2 | 4 GB | 75 GB | 5 TB | $45 |
| 4 | 8 GB | 75 GB | 6 TB | $80 |
| 4 | 8 GB | 150 GB | 6 TB | $90 |
| 8 | 16 GB | 150 GB | 7 TB | $160 |
| 8 | 16 GB | 300 GB | 7 TB | $180 |
| 16 | 32 GB | 300 GB | 8 TB | $320 |
| 16 | 32 GB | 500 GB | 8 TB | $360 |
| 32 | 64 GB | 500 GB | 9 TB | $640 |
| 32 | 64 GB | 1000 GB | 10 TB | $720 |

**Memory Optimized** — extra RAM for MySQL, Memcached, in-memory caches, real-time analytics. Ranges from $40/mo (1 vCPU / 8 GB) up to $1,565/mo (32 vCPU / 256 GB).

**Storage Optimized** — fat NVMe for Cassandra, MongoDB, OLTP. Starts at $75/mo (1 vCPU / 8 GB / 150 GB NVMe) and tops out at $2,000/mo (32 vCPU / 256 GB / 5,760 GB NVMe).

👉 [Open the Optimized Cloud Compute lineup](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J)

## Bare Metal and GPU: when you need the whole box

Bare Metal starts at $185/month for a 6-core / 12-thread / 32 GB RAM dedicated server (per Vultr's October 2024 launch announcement). Higher configs scale to several thousand per month. On-demand, billed hourly, no long contract required.

GPU pricing deserves its own line item:

- **NVIDIA GH200** — 1 GPU, 96 GB GPU RAM, 72 vCPUs, 480 GB RAM, 4,800 GB storage, 25 TB bandwidth — $2,913/mo (~$4.335/hr). Listed price reflects a 36-month, 100% prepaid reserved contract.
- **NVIDIA H100 (HGX, 8 GPU)** — 640 GB GPU RAM, 224 vCPUs, 2,048 GB RAM, 32,640 GB storage, 15 TB bandwidth — $13,432/mo (~$19.988/hr). Same 36-month prepaid structure.
- **NVIDIA A100 PCIe** — on-demand at roughly $2.397/GPU/hr (~$1,750/GPU/month at 730 hours).
- **AMD MI300X / MI325X** — available as preemptible at $1.85 and $2.00 per GPU per hour.

For context, AWS Capacity Blocks price A100 time near $1.475/GPU/hr — but require advance reservation. Vultr trades a higher hourly rate for instant availability. 👉 [Check Bare Metal and GPU live pricing](https://www.vultr.com/products/bare-metal/?ref=9738262-9J)

## Add-on services that quietly inflate the bill

A $20/month server is rarely $20/month in production. Here is the full à la carte list.

| Service | Price | Notes |
|---|---|---|
| Automated backups | +20% of instance base | Toggle at deploy time |
| Snapshot storage | $0.05/GB/month | Stored snapshots bill until deleted |
| Reserved IPv4 | $3/month per extra IP | First IP included |
| Block Storage | $0.05/GB/month | Attached disk expansion |
| Object Storage (Standard) | $18/month (1 TB + 1 TB transfer) | Relaunched March 2025; legacy was ~$6/TB |
| Load Balancer | $10/month | Up to 15 forwarding rules |
| DDoS Protection | ~$10/month per instance | 10 Gbps mitigation |
| CDN | $10/month | Pull/push zones, HTTP/3 |
| Windows license | $16–$128/month depending on size | Adds 60–160% at entry tiers |
| Bandwidth overage | $0.01/GB globally | After included allocation |
| Vultr Kubernetes Engine | $0/month control plane | You pay only for worker nodes |

That last line surprises people. Vultr Kubernetes Engine (VKE) charges nothing for the control plane — you only pay for the worker nodes at standard Cloud Compute rates. AWS EKS charges $70/month just for the control plane. A three-node VKE cluster with managed Postgres and a load balancer lands around $107/month, per independent cost modeling.

In plain language: VKE itself is free. You only pay for the worker VMs and any attached services. 👉 [Try Vultr Kubernetes Engine with $300 free credit](https://www.vultr.com/kubernetes/?ref=9738262-9J)

## The five billing traps that catch new users

I polled Reddit threads on r/Vultr, r/webhosting, and r/selfhosted plus Trustpilot reviews. The same five complaints repeat.

**1. "Stop" does not stop billing.** Powering down a Vultr instance keeps the CPU, RAM, SSD, and IP reserved — so charges continue. You must destroy the instance to stop paying. Multiple Trustpilot reviewers describe discovering months of charges on servers they believed were paused. Workaround: snapshot, destroy, restore later.

**2. Backups default-on when toggled, plus 20%.** Enable backups on a $20 server and your bill jumps to $24. On a $96 High Frequency instance, $115.20. The toggle is easy to flip and easy to forget.

**3. Snapshots accumulate silently.** $0.05/GB/month sounds trivial. A team taking 500 GB of pre-deployment snapshots pays $25/month forever until they manually purge them.

**4. Bandwidth overage is enforced hourly, not monthly.** A 2 TB monthly allocation equals roughly 3 GB/hour. Spike past that in any single hour — DDoS, misconfigured sync, viral traffic — and overage hits immediately. One Trustpilot reviewer reported $175 in surprise overage charges after using 2 TB across multiple servers.

**5. Windows license overhead is brutal at the low end.** A $10/month base instance requires a $16/month Windows license — total $26. The license shrinks proportionally on bigger plans, but for entry-tier Windows workloads, competitors with bundled licensing win.

## Vultr cost per month: what real users actually report

Trust signals matter when you are sizing a hosting budget. Two sources, two very different audiences.

According to G2 (technical small-business user base), Vultr earns **4.3/5**, with reviewers praising transparent pricing and fast deploys. According to Trustpilot (broader consumer audience), Vultr sits at **1.8/5 across 541 reviews, 68% one-star**, with complaints concentrated on support response time and account-verification friction after first payment.

That split is the story. Vultr is built for engineers who self-serve. People expecting AWS-style concierge support during an outage tend to leave angry reviews. A Reddit thread on r/sysadmin from June 2025 captures the trade-off bluntly: *"Saving the $20/mo looks great on the P&L until I lose a Saturday debugging a PHP worker issue."*

In plain language: if you have on-call capacity, Vultr's pricing advantage is real. If downtime hits revenue and you need a human in 30 minutes, the savings may not be worth the risk.

## How to claim the $300 free credit (step by step)

Vultr runs four overlapping new-customer promos as of July 2026. The biggest is $300.

1. **Open a new account** through an affiliate or promo link (existing accounts are not eligible).
2. **Add a valid payment method** — credit card or PayPal. The card is verified with a small hold, not charged.
3. **Enter promo code `FLY300VULTR`** in the Billing → Promo Codes section. Other active codes: `FLYTWOHUNDRED` ($200), `250VULTRFLY` ($250).
4. **Verify your identity if prompted** — some accounts are asked for government ID and a selfie. Have it ready; resolution can take 1–3 days.
5. **Spend the credit within 30 days** — promotional credit expires after 30 days and applies to select products only.
6. **Optional: claim the deposit match** — Vultr matches your first deposit dollar-for-dollar up to $100, on top of the promo credit.

👉 [Activate Vultr $300 free credit and pick a plan](https://www.vultr.com/?ref=9738262-9J)

One honest note from r/Vultr: a 2022 thread titled "Vultr Monthly $100 promo will expire without notification" warns that credit can vanish at the 30-day mark without a reminder. Set a calendar alert.

## How Vultr compares to DigitalOcean, Linode, Hetzner on monthly cost

Raw entry price favors Vultr. Production price does not, once DDoS and backups are added.

| Provider | IPv4 entry | 2 vCPU / 4 GB | GPU | Free DDoS | Typical production stack |
|---|---|---|---|---|---|
| Vultr | $3.50/mo | $20/mo | Yes (A100/H100/L40S/MI300X) | No (~$10/instance) | ~$59/mo |
| DigitalOcean | $4.00/mo | $24/mo | No | Yes (included) | ~$59/mo |
| Linode / Akamai | $5.00/mo | $24/mo | No | Yes (included) | ~$54/mo |
| AWS Lightsail | $5.00/mo | $20/mo | Via EC2 only | Limited | ~$80/mo |
| Hetzner | ~$4.50/mo | ~$15/mo | Limited | Yes | ~$35/mo |

According to Vultr's own comparison page, its prices run 20–40% below DigitalOcean on equivalent configurations. Independent VPSBenchmarks data confirms the headline gap but notes DigitalOcean includes DDoS protection free — so for a three-server production deployment, the gap closes to near-parity. Hetzner undercuts everyone on raw compute but offers fewer managed services and locations.

Where Vultr genuinely wins: GPU availability. Neither DigitalOcean nor Linode sells GPU instances. For ML training and inference workloads, Vultr competes with AWS and GCP, not the indie clouds.

## Three real-world deployment cost scenarios

Numbers below assume 24/7 uptime, no overage, US-East region.

**Scenario A — hobby blog, IPv6-only, Cloudflare in front:**
- Cloud Compute Regular, 1 vCPU / 0.5 GB: $2.50
- Total: **$2.50/month**

**Scenario B — small production web app:**
- High Frequency 2 vCPU / 4 GB: $24
- Load Balancer: $10
- Managed PostgreSQL: $15
- Backups (20% of $24): $4.80
- DDoS Protection: $10
- Total: **~$63.80/month**

**Scenario C — three-node Kubernetes cluster with managed DB and CDN:**
- VKE control plane: $0
- 3 × HF 2 vCPU / 4 GB workers: $72
- Load Balancer: $10
- Managed PostgreSQL: $15
- CDN: $10
- Total: **~$107/month**

Scenario C is the cleanest demonstration of VKE's value: the same stack on AWS EKS would add $70/month just for the control plane. 👉 [Start with Vultr Kubernetes Engine at $0 control plane](https://www.vultr.com/kubernetes/?ref=9738262-9J)

## FAQ: the questions people actually search

**Q: What is the cheapest Vultr plan per month?**
A: $2.50/month for an IPv6-only Cloud Compute instance (1 vCPU, 0.5 GB RAM, 10 GB storage, 0.5 TB bandwidth). If you need IPv4 — and most production apps do — the cheapest is $3.50/month with identical specs.

**Q: Does Vultr charge when a server is stopped?**
A: Yes. Stopped instances keep reserving CPU, RAM, SSD, and IP, so billing continues. To stop paying, you must destroy the instance. Snapshot first if you want to restore it later.

**Q: Is Vultr Kubernetes Engine free?**
A: The control plane is free. You pay only for the worker nodes at standard Cloud Compute rates, plus any load balancers, storage, or managed databases attached to the cluster.

**Q: How much is Vultr's free credit for new accounts?**
A: Up to $300 in promotional credit with code `FLY300VULTR`, valid 30 days, on select products. Smaller tiers ($200, $250) and a dollar-for-dollar first-deposit match up to $100 are also available. Codes cannot be combined.

**Q: Are there hidden fees on Vultr?**
A: Not hidden, but easy to miss: backups add 20% to the instance base, snapshots bill at $0.05/GB/month until deleted, reserved IPv4 costs $3/month per extra IP, and bandwidth overage is $0.01/GB globally after the included allocation is exhausted.

**Q: How does Vultr pricing compare to DigitalOcean?**
A: Vultr's IPv4 entry is $0.50 cheaper ($3.50 vs $4.00), and equivalent 2 vCPU / 4 GB tiers run $20 vs $24. Once you add DDoS protection (~$10/instance on Vultr, free on DigitalOcean), the gap narrows to near-parity for production deployments.

## Bottom line

**Vultr cost per month** is honest on the pricing page and messy on the invoice. The advertised $2.50 entry is real but IPv6-only; the practical production floor is closer to $24 for a High Frequency instance, and the realistic fully-loaded bill with backups, DDoS, and a load balancer lands around $60–110/month for a small production stack.

The good news: $300 in free credit, a free VKE control plane, hourly billing with monthly caps, and genuine GPU availability that the indie clouds do not match. The catch: stopped instances keep billing, support skews DIY, and add-ons compound if you are not paying attention.

If you can self-troubleshoot and remember to destroy what you do not use, Vultr delivers roughly 20–40% savings versus DigitalOcean at the headline level. If you need a human on the line at 2 a.m. — pick a different cloud.

👉 [Claim $300 free credit and compare every Vultr plan](https://www.vultr.com/?ref=9738262-9J)
