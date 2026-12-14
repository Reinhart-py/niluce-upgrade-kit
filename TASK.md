# Niluce clean-up task list

Every issue found in the Niluce / 7strokes suite (NsWise repo, branch `audit-topbar-b35`),
smallest to biggest, with what to take from the kits in this repo. Easy English on purpose.

The goal: make it clean, mature and easy. Right now it looks like an immature first version
with AI clutter, a weak palette and screens that are harder to use than they need to be.

Scale of the problem in one line: the whole design system is **242 lines of CSS + 318 lines of JS**
(`portal/public/ui/nsw-ui.css`, `nsw-ui.js`) trying to style **206 HTML pages** across 5 modules.
That is why it looks thin and inconsistent. Fixing the design system is step 1. Everything rides on it.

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
