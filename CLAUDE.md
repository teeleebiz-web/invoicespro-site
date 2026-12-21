# CLAUDE.md: working rules for this repo

This repo is the InvoicePro / BizHQ website (invoicespro.org, GitHub Pages from `main`) and client portal. Read `BIZHQ-PLAN.md` first, then verify live state before acting.

## How we work (Terrence's rules)
1. Claude carries the work. Terrence gives direction and yes/no decisions; Claude builds, tests, commits, deploys and verifies.
2. Once Terrence authorizes work, carry it through without stopping to report "ready". Ask only when a yes/no is truly required (irreversible or production-risk steps, choices only he can make).
3. Evidence first: read the actual files, query Supabase, check logs. Never rely on memory or an old summary. No guessing.
4. Recommend, don't survey: one clear recommendation with its trade-off.
5. Test before shipping. Check every page change at phone width; after deploy, confirm it's live.
6. Say where things live: the exact file, URL or screen path for every change.
7. Only hand Terrence steps Claude cannot do (account-owner actions in GitHub, Apple, Stripe, or on his own PC), with exact click-by-click steps.
8. Two strikes, new path: if a route fails twice, find a different one.
9. In the app folders, use `npx expo install <pkg>`, never plain `npm install <pkg>` or `npm audit fix`.
10. No Expo Go for BizHQ.
11. Customer-facing AI never gets autonomous write access to production; use human-in-the-loop escalation.

## Key facts
- Legal pages: `privacy.html`, `terms.html`, `sms-consent.html` are the live combined InvoicePro & BizHQ policies (served at /privacy, /terms, /sms-consent). `privacy/` and `terms/` folders only redirect to them. Supabase `privacy`/`terms`/`sms-consent` functions 301 here.
- Shared Supabase project `bbdlhioqdlgnwbdpejvj`. When redeploying an Edge Function, always pass `verify_jwt` explicitly, matching its current value.
