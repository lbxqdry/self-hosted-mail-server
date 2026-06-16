# Email Server VPS: How to Set Up a Self-Hosted Mail Server That Actually Delivers — Which VPS Should You Choose, How Much RAM Do You Really Need, and Why Most Tutorials Skip the Hard Part

---

You've probably been there. You spend a Saturday afternoon following some step-by-step guide to set up your own email server on a VPS. You install Postfix, configure Dovecot, tweak a few DNS records — and then you hit send on a test email. It arrives. You feel like a genius.

Then Monday rolls around. You send a newsletter. Half the emails land in spam. Gmail rejects a bunch outright. You go back to the guide and realize it stopped at "your server is running." It never told you how to actually make people *receive* your emails.

That's the real story of running an email server on a VPS. And this article is the one that doesn't stop at the install.

---

## Why Run Your Own Email Server VPS in the First Place?

Fair question. Google Workspace and Microsoft 365 exist. They're good. So why bother?

A few reasons people make the jump:

**Cost.** Running your own email server VPS can bring the per-mailbox cost down dramatically — instead of paying $6–$12 per user per month on a SaaS platform, you're running the whole operation on one server for a flat monthly fee. For a team of 20 people, that math gets interesting fast.

**Privacy and data control.** When you host your own mail, you know exactly where the data lives. No third party indexing your emails to serve you better ads.

**Custom infrastructure.** Transactional email, CRM integrations, bulk sending workflows — these often work better when you own the full stack. You're not fighting against someone else's rate limits or deliverability policies.

**Because you can.** Sometimes that's enough.

The tradeoff is real though: you're taking on responsibility for deliverability, security, and uptime. It's not plug-and-play. But if you pick the right VPS and follow the right setup steps, it's absolutely manageable.

---

## What Your Email Server VPS Actually Needs (The Non-Negotiable List)

Before you even think about software stacks or which hosting plan to pick, here's the minimum viable hardware and network setup for a functional mail server:

**Static IPv4 address** — your server needs a fixed IP that doesn't change. Dynamic IPs don't work for email reputation.

**Reverse DNS (PTR record) control** — this is huge and often overlooked. Your VPS provider needs to let you set a PTR record so that your IP maps back to your mail hostname (like `mail.yourdomain.com`). Without this, major mail providers will quietly reject or spam-folder your outbound mail.

**Open port 25** — this is the SMTP port that mail servers use to talk to each other. Plenty of VPS providers block it by default (or entirely) to prevent spam abuse. If port 25 is blocked and you can't get it unblocked, you cannot run a true self-hosted email server. Full stop.

**Ports 587 and 465** for authenticated submission, **143 and 993** for IMAP.

**Enough storage for your mailboxes** — email stores up fast if you're archiving. A 20GB disk might be fine for personal use; a team of 10 starts feeling squeezed.

**DNS control over your domain** — you'll need to configure MX records, SPF, DKIM, and DMARC. These aren't optional anymore; in 2026, mailbox providers treat them as the price of admission.

---

## The VPS Sizing Question: How Much Is "Enough"?

This trips people up. They either way over-provision (spending $40/month on a 16-core machine to run three mailboxes) or way under-provision (wondering why their email queue crawls).

Here's a practical breakdown:

**Personal use / small team (under 10 users, low volume):**
- 1 vCPU, 1–2 GB RAM, 20 GB storage is perfectly fine
- A $5–6/month VPS handles this easily

**Small business (10–50 users, moderate transactional volume):**
- 2 vCPU, 4 GB RAM, 30–60 GB storage
- In the $12–25/month range

**Bulk outbound / high-volume sending:**
- This is where you start needing 4+ cores, 8+ GB RAM, and ideally separate disk volumes for mail queues
- Also where you seriously consider using a relay service (like Amazon SES) for outbound and keeping inbound on your own server

One thing that matters a lot and people don't talk about enough: **single-core CPU performance**. Email servers — especially Postfix processing queues — are heavily single-threaded. A VPS with a fast single-core clock speed will outperform a higher-core-count machine with a slower CPU for this workload.

That's actually a relevant point when we get to picking a provider.

---

## Choosing the Right VPS for Email: What to Actually Compare

Not all VPS providers are equal for email hosting. The key differentiators:

| Criteria | Why It Matters |
|---|---|
| Port 25 policy | If blocked with no path to unblock, you can't self-host outbound email |
| PTR/rDNS control | Required for good deliverability — without it you'll spam-folder |
| Clean IP reputation | New IPs can start warm or cold; check if provider has a history of abuse |
| Storage type (SSD/NVMe) | Mail queues and storage benefit from fast disk I/O |
| Uptime guarantee | Email needs to be on 24/7 |
| Backup policy | Mail data is stateful; losing it hurts |
| Locations | Closer to your users = lower latency; some regions have better IP reputations |

One provider worth putting seriously on the list for email server VPS hosting is **Evoxt**.

---

## Why Evoxt Stands Out for Email Server VPS

Evoxt is a Malaysian-founded VPS provider that launched in 2020 with a clear thesis: high CPU clock speed at budget prices. And they've actually delivered on it — independent benchmarks from VPSBenchmarks ranked them **2nd Best VPS under $25 in 2025**, with consistent results across multiple testing cycles dating back to 2022.

The headline spec is their CPU frequency: **up to 6.0 GHz turbo clock**. For comparison, AWS runs around 2.4 GHz, Azure at 2.3 GHz. For email server workloads that are single-threaded by nature, this matters more than raw core count.

What makes Evoxt particularly good for an email server VPS setup:

**KVM hypervisor** — you get true isolated virtualization with full root access. No shared resources eating your I/O during mail processing peaks.

**Free weekly offsite backups** — included in every plan, no upsell. Mail data is precious. The fact that this comes included even on the $2.99 entry plan is genuinely unusual in this price range.

**16 data center locations** — US (LA, New York), UK, Canada (Montreal), Germany, Poland, Netherlands, France, Switzerland, Japan (Tokyo + Osaka), Malaysia, Indonesia, Australia, Hong Kong, and South Korea. You can position your mail server close to your users or in a region with favorable IP reputation.

**Static IPs + PTR control** — essential for mail server deliverability, and Evoxt supports this.

**Transparent pricing** — no bandwidth burst fees, no surprise charges. The price you see is what you pay.

👉 [Deploy an Evoxt email server VPS from $2.99/month](https://bit.ly/Evoxt)

---

## Evoxt Plans: Which One Do You Need for an Email Server?

Here's the full breakdown across Evoxt's three network tiers. All plans include weekly automatic backups and run on KVM with 1 Gbps ports.

### Standard Network (US, UK, Canada, Germany, Poland, Netherlands, Japan Tokyo, Malaysia, Australia)

| Plan | CPU | RAM | Storage | Monthly Transfer | Price | Deploy |
|---|---|---|---|---|---|---|
| VM-0.5 | 1 core (up to 6.0 GHz) | 512 MB | 5 GB | 500 GB | $2.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-0.75 | 1 core (up to 6.0 GHz) | 1 GB | 10 GB | 750 GB | $4.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-1 | 1 core (up to 6.0 GHz) | 2 GB | 20 GB | 1,000 GB | $5.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-1.5 | 2 cores (up to 6.0 GHz) | 2 GB | 20 GB | 1,500 GB | $6.95/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-2 | 2 cores (up to 6.0 GHz) | 4 GB | 30 GB | 2,000 GB | $11.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-3 | 4 cores (up to 6.0 GHz) | 4 GB | 30 GB | 3,000 GB | $14.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-4 | 4 cores (up to 6.0 GHz) | 8 GB | 60 GB | 4,000 GB | $23.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-6 | 8 cores (up to 6.0 GHz) | 8 GB | 60 GB | 5,000 GB | $29.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-8 | 8 cores (up to 6.0 GHz) | 16 GB | 80 GB | 6,000 GB | $47.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-12 | 16 cores (up to 6.0 GHz) | 16 GB | 80 GB | 8,000 GB | $60.95/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-16 | 16 cores (up to 6.0 GHz) | 32 GB | 100 GB | 10 TB | $95.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |

### Premium Network (Hong Kong, Japan Osaka) — Optimized for Asia

Same specs, slightly reduced transfer allowance due to premium routing (CN2 for HK). Pricing matches Standard tier.

| Plan | RAM | Storage | Transfer | Price | Deploy |
|---|---|---|---|---|---|
| VM-0.5 | 512 MB | 5 GB | 250 GB | $2.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-1 | 2 GB | 20 GB | 500 GB | $5.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-2 | 4 GB | 30 GB | 1,000 GB | $11.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-4 | 8 GB | 60 GB | 2,000 GB | $23.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-8 | 16 GB | 80 GB | 3,000 GB | $47.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-16 | 32 GB | 100 GB | 5,000 GB | $95.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |

### Premium Plus Network (Malaysia Premium) — Local ISP Optimization

| Plan | RAM | Storage | Transfer | Price | Deploy |
|---|---|---|---|---|---|
| VM-0.5 | 512 MB | 5 GB | 150 GB | $3.49/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-1 | 2 GB | 20 GB | 300 GB | $5.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-2 | 4 GB | 30 GB | 600 GB | $11.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-4 | 8 GB | 60 GB | 1,000 GB | $23.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-8 | 16 GB | 80 GB | 2,000 GB | $47.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |
| VM-16 | 32 GB | 100 GB | 4,000 GB | $95.99/mo | 👉 [Deploy](https://bit.ly/Evoxt) |

**Which plan for an email server?**

- **Personal / side project**: VM-0.75 or VM-1 (1 GB–2 GB RAM, 10–20 GB storage, sub-$6/month)
- **Small team (up to ~20 users)**: VM-1.5 or VM-2 (2–4 GB RAM, solid storage, $7–12/month)
- **Business with moderate transactional volume**: VM-3 or VM-4 (4–8 cores, 4–8 GB RAM, ~$15–24/month)
- **High-volume bulk sending setup**: VM-6 and above

---

## Save More: Evoxt Promo Codes

The most widely confirmed discount code for Evoxt right now is **EVOXT595** — reportedly a 40% recurring discount applicable to VM-1 plans and above. This is a recurring discount, meaning it applies to every billing cycle, not just the first month. Multiple coupon tracking sites and independent reviewers have documented this code as active.

Another code circulating is **BHW595**, which similarly provides 40% off on VM-1 and higher plans on a recurring basis.

> 💡 Always verify promo codes at checkout — promotions can change without notice.

👉 [Try Evoxt now and apply your promo code at checkout](https://bit.ly/Evoxt)

---

## Setting Up Your Email Server on Evoxt VPS: The Real Checklist

Once your VPS is deployed, here's the actual sequence that determines whether your mail server works *and delivers*:

### Step 1: DNS Foundation (Don't Skip Any of These)

**MX Record** — points your domain to your mail server hostname.

**A/AAAA Record** — resolves your mail hostname (`mail.yourdomain.com`) to your server's IP.

**PTR/rDNS Record** — reverse maps your IP back to your hostname. Set this via Evoxt's control panel or by opening a support ticket. This is the single most common cause of outbound deliverability failures.

**SPF Record** — tells receiving servers which IPs are authorized to send email on behalf of your domain. Example:

v=spf1 ip4:YOUR.SERVER.IP ~all


**DKIM** — cryptographic signing of outgoing mail headers. Configure via your mail software (Postfix, Mailcow, etc.) and publish the public key as a DNS TXT record.

**DMARC** — tells receiving servers what to do when SPF/DKIM checks fail. Start with a permissive policy (`p=none`) while you're warming up, then tighten it.

### Step 2: Choose Your Mail Stack

**Postfix + Dovecot (manual)** — maximum control, steeper learning curve. Good if you're comfortable with Linux administration and want to understand every moving part.

**Mailcow** — a full mail server suite (Postfix + Dovecot + SOGo webmail + spam filtering + admin UI) bundled into Docker containers. One of the most popular self-hosted options in 2026 because it handles the complex parts for you. Requires at least 2 GB RAM; the VM-1 plan on Evoxt is the sweet spot for this.

**Mail-in-a-Box** — another popular turnkey option, slightly simpler than Mailcow but less flexible.

### Step 3: Harden the Security Layer

A VPS email server faces constant attack — credential stuffing, SMTP relay abuse, brute force on port 25. The basics:

**Fail2ban** — automatically bans IPs after repeated failed authentication attempts.

**TLS certificates** — Let's Encrypt is free and works fine. Configure Postfix and Dovecot to require TLS.

**Rate limiting in Postfix** — prevents your server from being used as a spam relay if an account gets compromised.

**Evoxt's built-in firewall** — you can configure firewall rules directly from the Evoxt control panel without needing to touch iptables on the server. For an email server, you want ports 25, 465, 587, 143, and 993 open — and pretty much everything else closed.

### Step 4: Deliverability Warming

A fresh IP has no reputation. Mailbox providers don't trust it yet. If you start blasting 10,000 emails on day one, you'll get blacklisted.

The approach:

1. Start with low daily volumes (50–100 emails/day for the first week)
2. Monitor your bounce rates and spam complaint rates
3. Use tools like MXToolbox to check if your IP ends up on any blacklists
4. Gradually ramp up volume over 2–4 weeks as your reputation builds

If you need to send high volumes *immediately* from day one, consider routing outbound through a relay service (Amazon SES, Mailgun, Postmark) while keeping inbound on your own VPS. You get the control of self-hosting with the deliverability of an established sender reputation.

---

## What About Multiple Domains on One Email Server VPS?

Yes, you can run multiple domains from a single VPS mail server. The approach:

Configure virtual mailboxes in your mail stack (Mailcow handles this natively through its web UI). Each domain gets its own set of mailboxes, its own DNS records (MX, SPF, DKIM, DMARC), and routes through the same server.

The storage consideration: each domain adds mailbox data. If you're running 3–5 domains with moderate activity, the VM-2 (4 GB RAM, 30 GB storage) plan on Evoxt handles it comfortably. Scale up if needed — Evoxt lets you add extra RAM ($2/GB/month) and extra CPU cores ($3/vCore/month) without migrating to a new plan.

---

## Evoxt Add-On Resources (Scale Without Migrating)

One underrated feature: Evoxt lets you add individual resources to an existing VM rather than forcing you to jump plans.

| Add-On | Cost |
|---|---|
| Extra IP Address | $3/month |
| Extra CPU Core | $3/month per vCore |
| Extra RAM | $2/month per GB |
| Additional Transfer (Standard) | $3/TB |
| Additional Transfer (Premium) | $12/TB |
| Additional Transfer (Premium Plus) | $24/TB |
| Paid Backup Plan | Variable (based on storage size) |

For email server use cases, the most common add-on is extra storage as your mailbox archive grows. Start with a smaller plan and add what you need.

---

## Practical Thoughts on Evoxt for Email: The Honest Assessment

**What works well:**

Evoxt's CPU speed is the real thing — benchmarks confirm it. For Postfix queue processing (which is single-threaded), this translates directly to faster mail handling under load. The free weekly backups on every plan are a genuine value add for mail server use where data loss is painful. The 16 locations give you options to pick a region with clean IP reputation.

The pricing is aggressive — a VM-1 with 2 GB RAM and 20 GB storage at $5.99/month, or under $3.60/month with the EVOXT595 discount, is hard to match in the market.

**What to keep in mind:**

Support response times can stretch to 4–8 hours during busy periods. For a production email server, this means you want to do your configuration homework upfront and not rely on support to bail you out of a misconfiguration at 2am. Evoxt does have a Telegram channel that tends to be faster than tickets.

Confirm with support that port 25 is available for your account/IP before you start setting up your mail stack. This is standard due diligence with any VPS provider for email hosting.

---

## The Bottom Line

Running an email server VPS is genuinely achievable in 2026, and the barrier is mostly knowledge, not cost. The knowledge part — understanding DNS records, deliverability warming, security hardening — is a one-time investment that pays off.

The cost part: with a provider like Evoxt starting at $5.99/month (or less with a promo code), the financial argument to self-host is strong for anyone running more than a handful of mailboxes.

The recipe is simple enough: pick a VPS with open port 25, static IP, PTR control, and fast CPU. Set up your DNS correctly. Use Mailcow or a similar stack to handle the complexity. Warm up your IP. Then enjoy having actual control over your own email infrastructure.

👉 [Get started with Evoxt VPS — plans from $2.99/month](https://bit.ly/Evoxt)
