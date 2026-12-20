![ZE Outsourcing](banner.svg)

# ZE Outsourcing — Social Media Pilot Kit

A productised 14-day, two-platform social media pilot for small businesses:
one-page audit, content calendar, 12 ready content pieces, 30 reply scripts,
two reports — plus the delivery SOP/QA and an offline tracker that make it
repeatable. Fixed scope, fixed price, no subscription.

![ZE Outsourcing demo — synthetic data](docs/screenshot.svg)

## What it does

Packages social media delivery as a pilot a small business can actually
trial: in 14 days it receives an audit of its accounts (bio, highlights,
first 9 posts, with a ready-to-apply fix list), a 14-day content calendar,
8 posts/carousels + 4 short-video scripts (hook, script, phone-filming
instructions), 30 reply scripts for comments/DMs/WhatsApp (price, hours,
booking, objections, follow-up), and day-7/day-14 reports based only on real
platform numbers. Offer one-pagers are included in Arabic and English.

## The problem

Small businesses in Saudi Arabia, the UAE, Qatar and the USA have social
accounts but no time and no system for posting and replying. Agencies are
slow and expensive to trial, freelancers are inconsistent, and owners get
promised followers instead of deliverables. What they need first is a small,
fixed, testable batch of work with clear boundaries.

## How it works

1. **Day 0** — first payment confirmed, 8 intake questions answered, posting
   route agreed (official partner access or ready files — never a password).
2. **Days 1–3** — audit both accounts; deliver one-page audit + 14-day
   calendar for written approval.
3. **Days 4–7** — first 6 content pieces + all 30 reply scripts + mid-pilot
   report.
4. **Days 8–14** — remaining 6 pieces, final report and continuation plan;
   second payment on final delivery.
5. **QA before every delivery** — prices/hours match what the client stated,
   no sales/follower promises, no unverified medical/legal/financial claims,
   one clear CTA per post, mobile-readable designs, reports that separate
   real platform numbers from observations. One revision round per batch;
   anything outside the fixed scope is a separate offer, not a free add-on.

## Quick start

This is a service kit, not an app to install. To inspect it:

```bash
# read the offer and a full sample delivery
cat 02-offer-one-page-en.md
cat 06-sample-output.md
# open the offline client tracker in any browser (no server, no account)
open 09-tracker-offline.html   # or just double-click the file
```

The tracker stores data only in that browser's `localStorage` and exports CSV.

## Example output (synthetic demo)

From `06-sample-output.md` — a completely fictional Riyadh specialty-cafe
brand, created only to show the shape of the deliverables:

| Day | Platform | Type | Topic | CTA |
|---|---|---|---|---|
| 1 | Instagram | Carousel | 3 mistakes that make your coffee bitter | Save this post |
| 2 | TikTok | 30s video | V60 pour-over, step by step | Try it & share |
| 3 | Instagram | Post | Drink of the week + its price | Order at the branch |
| 4 | Instagram | Story | Q&A: milk or black? | Vote here |

Plus a full ready-to-post caption, a 30-second video script with shot list,
sample reply scripts (price / hours / complaint), and the empty day-7 report
template — deliberately blank, because real engagement numbers only ever come
from the client's own platform.

## Features

- Fixed scope: 1 brand, 2 platforms, 12 pieces, 30 scripts, 2 reports
- $250 flat for the pilot ($125 + $125), no subscription or lock-in
- Bilingual offer one-pagers (AR/EN) and a day-by-day delivery SOP with QA
  checklist and out-of-scope handling script
- Single-file offline tracker (vanilla HTML/JS, `localStorage`, CSV export,
  HTML-escaped rendering, zero external references)
- Clear boundaries: no ad spend, no professional filming, no 24/7 community
  management, no promised sales or follower counts, no password requests

## Tech stack

Markdown playbooks · single-file vanilla HTML/CSS/JS tracker · free tools only
in delivery (Canva Free, Meta Business Suite, CapCut Free)

## Tests / verification

No automated test suite — this is a service kit. Verified 2026-12-20: tracker
JavaScript passes `node --check`, the file has no external references and
escapes user input before rendering; offer, SOP and sample output reviewed
for consistent scope/price/dates across AR and EN versions.

## Original vs ready-made (honest)

Original playbooks, SOP and tracker — not a fork and not a scheduling tool.
Ready-made alternatives solve different problems: **Buffer/Hootsuite** schedule
posts (paid tiers for real use) but write nothing and audit nothing;
**Canva** makes designs but is not a content system; **agencies** do the whole
job at retainer prices with slow onboarding. ZE is deliberately the
lightweight middle: a fixed, two-week, human-delivered pilot using free tools,
so a small business can judge real deliverables before any retainer. It does
not run ads, film professionally or manage comments around the clock.

## Where it sits in the lead pipeline

GCC prospect research → ReachPilot (cleanup) → LeadPro (pipeline/CRM) →
sector kits. ZE sits **upstream of the pipeline**: consistent content and
fast, scripted replies are what generate and qualify the inquiries that
ReachPilot cleans and LeadPro then tracks.

## Status (honest)

Working service kit: offer, SOP/QA, sample output and tracker complete and
reviewed. Pre-revenue: outreach is prepared but no pilot client has signed
yet, and the sample brand/results are fictional — no client results are
claimed anywhere in this kit.

## Privacy note

This repository contains no client data, no prospect lists, no credentials and
no personal contact details. All demo/sample data is synthetic (`example.com`
addresses, fictional names and businesses).

---

Part of the portfolio of **Enjy Alkady** — AI operations & automation for small
businesses (Egypt / GCC). More projects: https://github.com/enjyalkady1988155-design
