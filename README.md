# Copia

A budgeting app I built for myself. It pulls all my bank and investment accounts into one place,
tells me how much I can spend today, and has an AI assistant that can suggest changes but can't
make them without me. I'm [Adam Price](https://adamcraigprice.vercel.app/), a fourth-year
Computer Science co-op student at the University of Waterloo.

My income swings a lot between co-op terms and school terms, and the budgeting apps I tried all
assumed a steady paycheque, so I built my own. It holds my bank data, so privacy was the first
requirement.

**See it:** https://adamcraigprice.github.io/copia-showcase/ (videos, screenshots in light and
dark, and an architecture diagram).

**Code:** the repo is private, but I'm happy to share it if you ask through
[my website](https://adamcraigprice.vercel.app/).

Everything here comes from a demo account I made up ("Alex", a co-op student) with fake
statements, so none of it is my real data.

[![The Copia home dashboard](media/videos/dashboard-loop.jpg)](https://adamcraigprice.github.io/copia-showcase/)

## User stories

Click an image to open the page and play the clip (silent, under a minute).

| | |
| --- | --- |
| [![Start of term](media/videos/start-of-term.jpg)](https://adamcraigprice.github.io/copia-showcase/#stories) | **Start of term** (42 s). Alex drops in a month of CSV and PDF statements from three banks at once and checks them on one review screen: cleaned-up merchants, suggested categories and duplicates. Nothing saves until Alex confirms, and a whole file can be undone. |
| [![Can I spend this?](media/videos/can-i-spend-this.jpg)](https://adamcraigprice.github.io/copia-showcase/#stories) | **Can I spend this?** (29 s). The question I actually open the app for: how much can I spend today once money for funds and goals is set aside? Budgets can be daily, weekly or monthly, and leftovers roll over. |
| [![Got a co-op job](media/videos/got-a-co-op-job.jpg)](https://adamcraigprice.github.io/copia-showcase/#stories) | **Got a co-op job** (48 s). Alex tells the assistant about the job the way you'd text a friend. It proposes the income and shows how the plan changes, with Python doing the math. Nothing changes until Alex confirms. |
| [![Where's my money?](media/videos/wheres-my-money.jpg)](https://adamcraigprice.github.io/copia-showcase/#stories) | **Where's my money?** (39 s). Net worth in Canadian dollars (the US dollar account converts at the Bank of Canada rate), a TFSA's holdings and contribution room, and the Trends charts. |
| [![Linking a bank](media/videos/linking-a-bank.jpg)](https://adamcraigprice.github.io/copia-showcase/#stories) | **Linking a bank** (51 s). Plaid Link in Sandbox, using Alex's own Plaid keys. The app only asks Plaid for read-only products, so it can't move money. |

## Features

| | |
| --- | --- |
| ![Budgets: daily, weekly and monthly budgets with rollover, and what's safe to spend today across them.](media/shots/budgets-light.webp) | ![Co-op and school terms: what each one earned, spent and left over, and a weekly allowance for the term under way.](media/shots/terms-light.webp) |
| ![Net worth over a year across cash, registered accounts and debt, in CAD with US dollars converted.](media/shots/net-worth-light.webp) | ![One month's CIBC Visa statement after import: cleaned merchant names and categories learned from earlier reviews, with undo.](media/shots/imported-statement-light.webp) |

- Every account in one place: link banks through Plaid (read-only), or add accounts by hand and
  import statements. Both end up in the same accounts and transactions.
- Statement import: BMO, CIBC and Wealthsimple CSV and PDF statements, several files at once,
  a column-mapping screen for other layouts, merchant cleanup, categories that learn from your
  corrections, duplicate and transfer detection, review and undo. Brokerage activity exports
  (Wealthsimple, Qtrade, Disnat) rebuild holdings.
- Budgets that leave room to actually spend: daily, weekly and monthly category budgets, rollover,
  safe to spend today, sinking funds, goals, recurring expense detection and a subscription audit.
- Uneven income: income stored as dated periods, co-op and school terms, net pay estimates (federal
  and Ontario), runway, scenarios.
- Net worth and investments: CAD with USD converted, holdings, money-weighted returns, TFSA,
  FHSA and RRSP contribution room.
- Insights: a month-end projection, Trends charts, insight cards, weekly check-ins and
  monthly summaries.
- An optional AI assistant (off by default, on each user's own key). It answers questions from
  numbers the app has already worked out, and the changes it proposes only apply once you confirm.

## How it's built

It's one Django app on Vercel's free tier, with no background worker:

```
Browser ───────────┐                       ┌──> Neon Postgres (pooled, SSL)
Vercel Cron (daily)├──> Django 6.1 on ─────┼──> Plaid API (read-only, user's keys)
Plaid webhooks ────┘    Vercel serverless  ├──> Groq / Cloudflare Workers AI (via the gateway
                        (TimeBudget,       │    and its redaction scanner, clean fields only)
                         encrypted fields, └──> Bank of Canada (USD to CAD rates)
                         AI gateway)
```

- Anything slow runs inside a request under a time budget (Vercel allows 300 seconds) and has to
  be safe to stop and resume: Plaid cursors are saved after every page, and the one daily cron
  works through 8 jobs one user at a time until its 240-second budget is used up.
- Plaid webhooks are verified (signed JWT and body hash) before anything runs.
- Migrations run at build time, never at request time.

## Security and privacy

It holds real people's bank data, so I tried to make the important rules things the test suite
checks, instead of things I have to remember.

- Every query is scoped to the signed-in user, and a test walks every URL pattern for cross-user
  access.
- Sensitive fields (account names, notes, raw bank text, Plaid tokens, AI keys, chat messages) are
  encrypted at rest with MultiFernet, with HMAC blind indexes for lookups and a key rotation command.
- I approve each sign-up, the admin panel needs a 2FA code every session, users can turn on TOTP
  2FA, and sign-in has lockouts and rate limits.
- No banking identifiers ever reach the AI: prompts are built only from cleaned fields, a scanner
  in the gateway blocks 9 kinds of identifiers, and leak tests check the bytes the real provider
  SDKs would send.
- Everyone brings their own Plaid and AI keys, stored encrypted. Production code has no global
  keys, and a test checks that. I only use AI providers whose terms say they don't train on
  prompts.
- Money is `Decimal` and all the math happens in Python. No floats, and the model never does
  arithmetic. The AI only proposes and the user confirms. Plaid is read-only, and statements are
  parsed in memory and never written to disk.

## Stack

Python 3.13, Django 6.1, Django REST Framework, htmx, Alpine.js (CSP build), Chart.js,
django-allauth, Neon Postgres, Vercel, Plaid, pdfplumber, openpyxl, Groq and Cloudflare Workers AI
(optional Anthropic), cryptography, pytest, Playwright, ruff.

## Numbers

Counted from the repository on 4 December 2026: 3,923 automated tests, 10 Django apps, 48 models,
13 milestones shipped (99 roadmap tasks), 3 production releases, 30 kinds of AI proposal and 17
read-only chat tools.

## About this repository

This repo only holds the showcase page: `index.html`, `style.css` and `media/` (WebP
screenshots, H.264 MP4 clips and their posters). It's plain static files with no build step,
scripts, web fonts or analytics. The app itself is in a private repo.
