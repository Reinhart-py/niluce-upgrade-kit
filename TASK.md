# Niluce clean-up task list

Every issue found in the Niluce / 7strokes suite (NsWise repo, branch `audit-topbar-b35`),
smallest to biggest, with what to take from the kits in this repo. Easy English on purpose.

The goal: make it clean, mature and easy. Right now it looks like an immature first version
with AI clutter, a weak palette and screens that are harder to use than they need to be.

Scale of the problem in one line: the whole design system is **242 lines of CSS + 318 lines of JS**
(`portal/public/ui/nsw-ui.css`, `nsw-ui.js`) trying to style **206 HTML pages** across 5 modules.
That is why it looks thin and inconsistent. Fixing the design system is step 1. Everything rides on it.

---

## Suite-wide audit (2026-12-15 pass)

This pass looked at every module, not just the portal. Nothing changed in the portal since the
first audit. The only recent work was in `smart-audit` (shared sign-in and welcome panel, a home
button, common wording). The portal verdict below still stands.

| Module | Version | State | Main issue |
|---|---|---|---|
| portal | 1.0.0 | strong backend, weak UI | thin shared UI, clutter (sections A to H below) |
| sales-crm | 1.89 | huge, no safety net | 2087 files, own CSS 59 files / ~17.8k lines, **0 tests**, dated AdminLTE look |
| accounting | 2.11.0 | mature | 113 tests, fine; UI not aligned with the suite |
| einvoicing | 1.41.9 | mature | most iterated backend, 76 tests |
| smart-audit | 1.16.2 | most polished UI | SPA, actively worked, good shape |
| smart-expense | 1.6.9 | ok | small, iterated |
| smart-marketing | 1.7.1 | ok | small, iterated |
| hr-suite | 1.0.0 | ok, still v1 | 52 tests, plain UI |
| data-gen | 1.0.0 | ok | 1 test only |
| bk-auto | 0.1.0 | immature | FastAPI + React, needs Docker (not cPanel), 11 tests |
| agentic-sales | - | prototype | 32 files, no UI, **0 tests** |
| ai-voice-worker | - | barely started | 7 files, headless, **0 tests** |
| landing-page-builder | - | nascent | 13 files |
| in-dialer-android | 1.3.0 | works | Kotlin app, **0 unit tests** |
| integrations / tally-connector | - | small connectors | **0 tests** |

Key points from this pass:

- **sales-crm is the biggest risk, not the portal.** 2087 files, about 17.8k lines of own CSS in
  59 files, and zero tests. The UI is a dated AdminLTE theme that does not match the rest of the
  suite. Untested plus sprawling means fragile and inconsistent. See new issue S below.
- **Three UI worlds, no shared design.** Portal hand-rolled kit, accounting and smart-audit as JS
  apps, CRM on AdminLTE. Nothing shares a palette or components. This is why the whole suite feels
  immature. One shared design system across all three is the biggest single lever (section A).
- **The AI agents are still the weakest** (agentic-sales, ai-voice-worker). No change. See section D.
- **Mature and fine, leave mostly alone:** einvoicing, accounting, smart-audit, smart-expense,
  smart-marketing.
- **Correction to the first audit:** the portal has about 3920 CSS lines in total, but the reusable
  `nsw-ui` layer is still only about 242 lines. Styling is scattered, not centralized. The verdict
  is the same, the earlier number was just understated.

---

## S. sales-crm (new, high priority)

23. **Zero tests on a 2087-file app.** The CRM has no test suite at all. Any change is a gamble.
    - Fix: add a basic test harness and cover the money and lead paths first (pipeline, dialer,
      billing hooks). Reference the test layout in `kits/runsite-saas-kit` (FastAPI) if you move
      logic to the API, else a simple PHP test runner.
24. **CSS sprawl and dated theme.** 59 own CSS files, ~17.8k lines, on top of AdminLTE and Bootstrap.
    The look is old and does not match the portal or the JS apps.
    - Fix: once the shared design system exists (section A), reskin the CRM views on top of it and
      retire most of the own CSS. Keep AdminLTE only if the timeline does not allow a reskin yet.
25. **Not aligned with the rest of the suite.** Different palette, different components, different
    feel from the portal and accounting.
    - Fix: same shared design system. This is the clearest example of the "three UI worlds" problem.

---

## A. UI and layout (fix these first)

1. **Not responsive on all screens.** The user had to zoom from 100% to 150% for the ratio to look right.
   Pages are built for one screen width and do not scale. This is the single most visible problem.
   - Fix: a real responsive grid and fluid type. Take the layout and breakpoints from
     `kits/nextjs-saas-starter-kit` and `kits/next-saas-stripe-starter` (container widths,
     `rem`-based spacing, mobile-first CSS). Test at 1280, 1440, 1920 and on a laptop at 100%.
2. **Weak colour palette.** Looks childish. Pick one restrained scheme: near-black, greys, white,
   and one accent. No green, no rainbow of status colours.
   - Fix: copy the CSS variable palette and dark-mode tokens from `nextjs-saas-starter-kit` /
     `next-saas-stripe-starter`, trim to our one accent.
3. **A description line under every header.** Each page and section has a long explainer sub-line
   (the `T = { sub: '...' }` text). It reads as noise and makes pages feel heavy.
   - Fix: drop most sub-lines. Keep a header. Explain only where a first-time user truly needs it,
     in one short sentence. The kits show pages that trust the user and stay quiet.
4. **No real component set.** Buttons, cards, tables, dialogs, tabs, badges, inputs are all one-off.
   - Fix: port the **28 components** from `kits/nextjs-saas-starter-kit/src/components/ui` into an
     expanded `nsw-ui` (as plain CSS + small JS, not React): button, card, table, dialog, tabs,
     pagination, badge, form, select, sheet, skeleton, tooltip, dropdown, switch, etc.
5. **Inconsistent spacing and type.** Pages do not share a scale.
   - Fix: one spacing scale and one type scale as CSS variables, used everywhere.

## B. Admin dashboard

6. **Admin UI is not easy.** Extra things are on screen that should not be there, and simple tasks
   are made hard. (`portal/src/backoffice.js` renders it.)
   - Fix: rebuild it with the new components. Model it on `kits/nextjs-saas-starter-kit`
     (`src/components/admin`: searchable user table, revenue/MRR chart, promote-user) and
     `kits/next-saas-stripe-starter` admin. Show less per screen. One clear action per row.
7. **No live MRR / revenue view.** Take the MRR chart from `nextjs-saas-starter-kit`
   (`src/components/admin/revenue-chart.tsx`) and draw it with our inline-SVG chart style from
   `portal/src/dashboards.js`.
8. **No admin impersonation.** Take it from `kits/basework-saas`.
9. **No clean role / ban management.** Take roles, bans and an **audit log with restore** from
   `kits/openshipkit`; audit view from `kits/basework-saas`.

## C. Developer dashboard

10. **API keys exist but there is no developer console.** We already have real OAuth2 scoped keys in
    `portal/src/apiclients.js`, but no proper UI and scopes stop at `billing:read`.
    - Fix: build a developer console (create / list / revoke keys, usage, rate-limit view,
      live API docs). Take the key pages from `kits/basalt` and `kits/tesseral`, and the
      `api_keys` + `audit_logs` table shape from `kits/tenantscale-sdk`. Widen scopes past billing.

## D. Agents ops dashboard (biggest gap)

11. **The AI agents have almost no operations UI.** `ai-voice-worker` is a headless `worker.mjs`
    with no dashboard at all. `agentic-sales` has only a thin `static/` folder.
    - Fix: build an agents ops dashboard: live runs, call outcomes, transcripts, queue/jobs, cost,
      and an audit of changes. Model it on `kits/ai-saas-starter-kit` (admin console for an AI
      product: users, subscriptions, jobs, files, role-change audit).

## E. Billing

12. **No self-serve customer billing portal screen.** Backend has Stripe + N-Genius + bank + wallet
    + credits, but the account billing pages are plain.
    - Fix: reskin with plan-compare cards, manage-billing button, subscription badge and upgrade
      flow from `kits/nextjs-saas-starter-kit/src/components/billing` and `kits/basalt`.
13. **Stripe webhook should be hardened and tested.** Compare `portal/src/payments/stripe.js`
    against `kits/nextjs-saas-starter-kit/src/app/api/webhooks/stripe` (signature verify,
    idempotency, a real test).
14. **No usage-based metering model.** If we move to usage billing, copy the data model from
    Lago / OpenMeter (reference, see README): plans, features, allowances, wallets, credit grants,
    usage alerts, usage-limit balances.
15. **India billing.** If we bill India, add **Razorpay** beside Stripe / N-Genius, from `kits/openshipkit`.

## F. Auth and security

16. **Add refresh-token rotation with reuse detection.** We have TOTP / 2FA already. Take rotation,
    reuse detection and consistent rate limiting from `kits/runsite-saas-kit`.
17. **Session management UI.** Let a user see and revoke their sessions. Take from
    `kits/nextjs-saas-starter-kit` (better-auth sessions).

## G. Multi-tenant and RBAC

18. **RBAC is partial.** We have `shared-customers.js`, `team.js`, `module-users.js` but no clear
    Org to Role to Permission model.
    - Fix: formalize it using `kits/basework-saas` (RBAC) and `kits/tenantscale-sdk` (tenant
      isolation). Add a **customer-facing audit log** (customers see their own events) from `kits/tesseral`.
19. **SSO / SCIM** only if we sell an enterprise tier. Reference: `hecate` (see README).

## H. Clutter clean-up (cross-cutting)

20. **Verbose code comments.** Files carry long batch-note headers like
    "Batch 4 PLUS item 15 (2026-11-19) ..." and "PHP copy ... byte for byte." Trim to short,
    useful comments as each file is touched.
21. **153 markdown files plus a full baked-in docs site** (`portal/public/docs`). Keep real docs,
    move the rest out of the product, cut duplication. Docs should not read as noise.
22. **On-screen copy is too long everywhere**, not just sub-lines. Shorten labels, button text and
    helper text. The kits are a good tone reference: say less.

---

## Suggested order

1. Design system: palette, responsive grid, type scale, the 28 components. (Section A)
2. Strip clutter page by page as you reskin. (Sections A3, H)
3. Admin dashboard. (Section B)
4. Developer dashboard. (Section C)
5. Agents ops dashboard. (Section D)
6. Billing reskin + webhook hardening + auth rotation. (Sections E, F)
7. RBAC and usage metering, only if the business needs them. (Sections G, E14)
