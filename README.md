# Copia

A private budgeting web app that puts every bank and investment account in one view, says what's
safe to spend today, and has an AI assistant that only proposes changes you confirm. Built by
[Adam Price](https://adamcraigprice.vercel.app/), a fourth-year Computer Science co-op student at
the University of Waterloo.

**See it:** https://adamcraigprice.github.io/copia-showcase/ (videos, screenshots in light and
dark, and an architecture diagram).

**Code:** Copia's repository is private. The code is available on request: get in touch through
[my website](https://adamcraigprice.vercel.app/).

Every screenshot and video here uses a made-up demo account ("Alex", a co-op student) with fake
statements. No real data.

[![The Copia home dashboard](media/videos/dashboard-loop.jpg)](https://adamcraigprice.github.io/copia-showcase/)

## User stories

Each image opens the page, where the clip plays (silent, under a minute).

| | |
| --- | --- |
| [![Start of term](media/videos/start-of-term.jpg)](https://adamcraigprice.github.io/copia-showcase/#stories) | **Start of term** (42 s). Import a month of CSV and PDF statements from three banks at once, review cleaned merchants, categories and duplicates in one screen, confirm, and undo a whole file if needed. |
| [![Can I spend this?](media/videos/can-i-spend-this.jpg)](https://adamcraigprice.github.io/copia-showcase/#stories) | **Can I spend this?** (29 s). What's safe to spend today after setting money aside for sinking funds and goals; daily, weekly and monthly budgets with rollover. |
| [![Got a co-op job](media/videos/got-a-co-op-job.jpg)](https://adamcraigprice.github.io/copia-showcase/#stories) | **Got a co-op job** (48 s). Tell the AI assistant in plain words. It proposes the income and shows the effect on the plan; nothing changes until you confirm, and the change log records it as made by the AI. |
| [![Where's my money?](media/videos/wheres-my-money.jpg)](https://adamcraigprice.github.io/copia-showcase/#stories) | **Where's my money?** (39 s). Net worth in CAD with the US dollar account converted at the Bank of Canada rate, a TFSA's holdings and contribution room, and the Trends charts. |
| [![Linking a bank](media/videos/linking-a-bank.jpg)](https://adamcraigprice.github.io/copia-showcase/#stories) | **Linking a bank** (51 s). Plaid Link in Sandbox with the user's own Plaid keys. Read-only: nothing in the app can move money. |

## Features

| | |
| --- | --- |
| ![Budgets: daily, weekly and monthly budgets with rollover, and what's safe to spend today across them.](media/shots/budgets-light.webp) | ![Co-op and school terms: what each one earned, spent and left over, and a weekly allowance for the term under way.](media/shots/terms-light.webp) |
| ![Net worth over a year across cash, registered accounts and debt, in CAD with US dollars converted.](media/shots/net-worth-light.webp) | ![One month's CIBC Visa statement after import: cleaned merchant names and categories learned from earlier reviews, with undo.](media/shots/imported-statement-light.webp) |

- **Every account in one place:** link banks through Plaid (read-only) or add accounts by hand
  and import statements; both feed the same accounts and transactions.
- **Statement import:** BMO, CIBC and Wealthsimple CSV and PDF statements, several files at once,
  a column-mapping screen for other layouts, merchant cleanup, categories that learn from your
  corrections, duplicate and transfer detection, review and undo. Brokerage activity exports
  (Wealthsimple, Qtrade, Disnat) rebuild holdings.
- **Budgets that allow spending:** daily, weekly and monthly category budgets, rollover, safe to
  spend today, sinking funds, goals, recurring expense detection and a subscription audit.
- **Uneven income:** income as dated periods, co-op and school terms, net pay estimates (federal
  and Ontario), runway, scenarios.
- **Net worth and investments:** CAD with USD converted, holdings, money-weighted returns, TFSA,
  FHSA and RRSP contribution room.
- **Insights:** a month-end projection, Trends charts, insight cards, weekly check-ins and
  monthly summaries.
- **An optional AI assistant** (off by default, on each user's own key): answers questions from
  figures the app computes and proposes changes that apply only when you confirm.

## How it's built

One Django app on Vercel's free tier, with no background worker:

```
Browser ───────────┐                       ┌──> Neon Postgres (pooled, SSL)
Vercel Cron (daily)├──> Django 6.1 on ─────┼──> Plaid API (read-only, user's keys)
Plaid webhooks ────┘    Vercel serverless  ├──> Groq / Cloudflare Workers AI (via the gateway
                        (TimeBudget,       │    and its redaction scanner, clean fields only)
                         encrypted fields, └──> Bank of Canada (USD to CAD rates)
                         AI gateway)
```

- Anything slow runs inside a request under a time budget (Vercel allows 300 seconds) and is
  idempotent and resumable: Plaid cursors are saved after every page, and the one daily cron goes
  user by user through a registry of 8 jobs until its 240-second budget runs out.
- Plaid webhooks are verified (signed JWT and body hash) before anything runs.
- Migrations run at build time, never at request time.

## Security and privacy

- Every query is scoped to the signed-in user; a test walks every URL pattern for cross-user access.
- Sensitive fields (account names, notes, raw bank text, Plaid tokens, AI keys, chat messages) are
  encrypted at rest with MultiFernet, with HMAC blind indexes for lookups and a key rotation command.
- Sign-ups are approved by an admin; the admin panel requires a 2FA code each session; users can
  turn on TOTP 2FA; sign-in has lockouts and rate limits.
- No banking identifiers ever reach the AI: prompts are built only from cleaned fields, a scanner
  in the gateway blocks 9 kinds of identifiers, and leak tests check the bytes the real provider
  SDKs would send.
- Bring your own keys: each user's own Plaid and AI keys, encrypted; no global keys in production
  code, enforced by a test. Only AI providers whose terms bar training on prompts.
- Money is `Decimal` and all math is in Python, never floats and never the model. The AI only
  proposes; the user confirms. Plaid is read-only, and statements are parsed in memory and never
  written to disk.

## Stack

Python 3.13, Django 6.1, Django REST Framework, htmx, Alpine.js (CSP build), Chart.js,
django-allauth, Neon Postgres, Vercel, Plaid, pdfplumber, openpyxl, Groq and Cloudflare Workers AI
(optional Anthropic), cryptography, pytest, Playwright, ruff.

## Numbers

Counted from the repository on 4 December 2026: 3,923 automated tests, 10 Django apps, 48 models,
13 milestones shipped (99 roadmap tasks), 3 production releases, 30 kinds of AI proposal and 17
read-only chat tools.

## About this repository

This repository holds only the showcase: `index.html`, `style.css` and `media/` (WebP
screenshots, H.264 MP4 clips and their posters), plain static files with no build step, scripts,
web fonts or analytics. The app itself lives in a private repository.
