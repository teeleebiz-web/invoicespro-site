# BizHQ Plan

**Owner:** Terrence Lee (TeeLee Biz)
**Last updated:** 2026-12-21
**Purpose:** Single source of truth for BizHQ work. Any Claude session working on BizHQ or this site reads this file first, then verifies live state before acting.

---

## 1. How we work

1. **Claude carries the work.** Terrence gives direction and yes/no decisions. Claude does the building, testing, committing, deploying and verifying.
2. **Evidence first.** Check the live state before acting: read the actual files, query Supabase, check logs. Never rely on memory or an old summary. No guessing, no assuming.
3. **Recommend, don't survey.** Present one clear recommendation with its trade-off, and ask for a yes or no.
4. **Test before shipping.** Syntax-check and render every page change at phone width before it goes live. After deploy, confirm it's live.
5. **Say where things live.** Give the exact file, URL or screen path for every change.
6. **Only hand Terrence steps Claude cannot do**, such as GitHub, Apple or Stripe account-owner actions or his own Windows PC. When that happens, give exact click-by-click steps, the next 2–3 steps together, and one clean copy-paste block with nothing extra in it.
7. **Two strikes, new path.** If a route fails twice, stop and find a different route.
8. **No `npm audit fix` / `npm install <pkg>` in the app folder.** Always use `npx expo install <pkg>`; plain npm pulls mismatched SDK versions (this caused the `ExpoAsset` crash).
9. **No Expo Go for BizHQ.** Terrence moved off it on purpose. Do not suggest it unless he raises it.
10. **Customer-facing AI never gets autonomous write access to production.** Use human-in-the-loop escalation.

---

## 2. Where everything lives

| Piece | Location |
|---|---|
| BizHQ mobile app (Expo SDK 54, custom EAS dev client) | Terrence's PC: `C:\Users\teele\bizpilot` (folder still named `bizpilot`; app brand is BizHQ) |
| Website + client portal | GitHub `teeleebiz-web/invoicespro-site` (this repo, served from `main`) |
| Backend (shared with InvoicePro) | Supabase project `bbdlhioqdlgnwbdpejvj` |
| iOS bundle ID | `com.teebiz.bizpilot` |
| EAS project ID | `34be8390-f178-485e-940a-e131b5525213` |

**BizHQ tables** (all `bp_` prefix): `bp_clients`, `bp_proposals`, `bp_contracts`, `bp_invoices`, `bp_invoice_line_items`, `bp_installments`, `bp_reminders`, `bp_ai_commands`, `bp_documents`, `bp_portal_access`, `bp_expenses`, `bp_appointments`, `bp_time_entries`.

**Shared with InvoicePro, so changes affect both apps:** Edge Functions `send-invoice` and `send-receipt`. **Always pass `verify_jwt: false` explicitly when redeploying these two.**

**Brand palette (2026-12-21, "Powder Sky Gold", sister of InvoicePro's "Powder Sky"):**
- Background `#EDF2F6`, white cards with `#C9D6E2` borders.
- Headers deep navy `#162240` with a 2px gold `#E1BE7D` bottom line; logo "Biz" white + "HQ" gold, Georgia serif.
- Primary buttons gold `#E1BE7D` with navy `#162240` text. Money amounts `#8A6A26`.
- Status: Paid `#5F7030`, Pending `#8A6A26`, Overdue `#B3412E`.
- InvoicePro uses header `#214C80`, olive `#5F7030` buttons, background `#E6F0F6`.

---

## 3. Done (verified)

| Date | Item | Evidence |
|---|---|---|
| 2026-09-25 | App color pass to olive/gold; portal-invite email redeployed; 7 missing FK indexes added; function search paths pinned | Prior session handoff |
| 2026-09-26 | `send-invoice` (v12) and `send-receipt` (v25) email palettes updated, `verify_jwt: false` kept | `list_edge_functions` 2026-09-28 |
| 2026-09-28 | **Client portal data leak fixed.** `portal.html` looks up `bp_portal_access` for the signed-in user only (`auth_user_id`), shows a "no account found" state when none is linked, and filters invoices, proposals and contracts by `client_id`. Live on `main`. | [PR #1](https://github.com/teeleebiz-web/invoicespro-site/pull/1), commit `fecaa5a` |
| 2026-09-28 | **Payment confirmation page** (`payment-complete.html`) moved to the olive/gold palette. Live on `main`. | Same PR |
| 2026-09-28 | `bizhq-transcribe` Edge Function (voice to text via Whisper) confirmed **deployed** (v1, requires login) | `list_edge_functions` |
| 2026-09-28 | Claude GitHub App installed, so Claude can push to this repo | Push succeeded |
| 2026-09-29 | `.claude/settings.json` added to `main`, pre-approving Claude's PR merges and live-site checks on this repo | Commit `f183d1b`, JSON validated |
| 2026-09-29 | **Old `client-portal.html` retired.** It was an unused duplicate with the same unfiltered data queries as the pre-fix portal. It now forwards to `portal.html`, so old links still work and the leaky code is gone. | Browser test: lands on portal sign-in, no errors |
| 2026-09-29 | Inactive `claude/settings.json` (created without the dot) deleted | Same change |
| 2026-09-29 | **Root cause of the `ExpoAsset` crash found and fixed on Terrence's PC.** `npx expo-doctor` showed (1) missing peer dependency `expo-asset` required by `expo-audio`, and (2) stray SDK-57 copies of `expo-asset`/`expo-constants` in `node_modules`. Fixed with `npx expo install expo-asset expo-constants` + `npx expo install --fix` → **18/18 checks passed**. Committed locally as `c112096`. Earlier builds used the old commit `c618051`; the three newest EAS builds use `c112096`. | expo-doctor output; EAS build list |
| 2026-09-29 | Phone connection issue solved with `npx expo start --tunnel` (LAN on `192.168.50.225:8081` was unreachable) | "iOS Bundled" in Metro log |
| 2026-12-21 | `CLAUDE.md` added with the working rules | This commit |
| 2026-12-21 | Combined legal pages live; BizHQ EAS preview build + EAS Update (preview channel); Powder Sky Gold recolor shipped OTA | Thread notes; EAS update b0be0701 |
| 2026-09-29 | **Voice mic feature working end to end on iPhone.** Speech → text in BizHQ AI chat → AI reply shown and spoken. `bizhq-transcribe` returned 200 twice at 02:17 UTC, so `OPENAI_API_KEY` is set. | Terrence's test + Supabase function logs |

---

## 4. Open items, in order

| # | Item | Status / what's needed |
|---|---|---|
| 4 | **Remove Edge Function `temp-stripe-mode-check`** (leftover diagnostic, still ACTIVE) | Supabase tools can't delete functions. Terrence clicks delete in the Supabase dashboard; Claude gives the exact steps. |
| 5 | **Stray `App.js` in this public website repo** (older BizHQ app copy) | Recommend removing it from the website repo. Needs Terrence's yes. |
| 8 | **Stripe is in LIVE mode.** Payment chain untested. | Terrence decides: small real charge, or a Stripe test key. |
| 10 | "Proposals label spacing" bug | Can't be seen in the code. Needs a screenshot from Terrence. |
| 11 | Supabase advisor housekeeping (unused indexes, duplicate permissive policies, `auth_rls_initplan`, leaked-password protection) | Low priority. |

---

## 5. Exact next step

**In a new Claude Code session on `teeleebiz-web/invoicespro-site`, Terrence types:**

continue the BizHQ plan

**Claude then:**
1. Reads this file.
2. Confirms `.claude/settings.json` loaded, meaning merges and live-site checks aren't blocked. If it didn't load, Claude says so plainly.
3. Does open item #1: writes `CLAUDE.md`, commits it, pushes it and merges it.
4. Works down the remaining open items in order, verifies each is live, and updates this file's **Done** table.
