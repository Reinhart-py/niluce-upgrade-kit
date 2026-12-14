# Niluce / 7strokes: what to borrow, and what is lame

Scope: the NsWise repo, branch `audit-topbar-b35` (fullest). Compared against the 12 pasted
starter kits (all 12 exist on GitHub; several are tiny and unproven, flagged below).

## Hard constraint that decides everything

The suite runs on **HostGator cPanel shared hosting**: PHP + MySQL, "Setup Node.js App",
"Setup Python App". **No Docker, no Kubernetes, no always-on container platform.**

So the kits split into two buckets:

- **Portable (lift patterns, CSS, logic):** the Next.js / Node / plain-TS kits.
- **Reference only (cannot deploy here):** Go platforms `getlago/lago`, `openmeterio/openmeter`,
  and the full `tesseral` / `hecate` servers. Use their data model and screens as a design target,
  do not try to run them on cPanel.

## First, what is actually GOOD (do not throw this away)

The backend is not amateur. Before "rewriting," keep:

- `portal/src/apiclients.js`: real OAuth2 client-credentials, scoped API keys, hashed secrets,
  timing-safe compare, max-10-per-company, PHP parity copy. Solid.
- `portal/src/dashboards.js`: configurable widget dashboards with CSV export, per-company isolation.
- 2FA/TOTP (`totp.js`, `twostep.js`), security monitoring (`secmon.js`), SLO/status page,
  quotas, wallet, credits, grants (entitlements), audit log, N-Genius + Stripe + bank pay.

The problem is almost entirely the **presentation layer and the clutter**, not the logic.

## What is lame (ranked)

1. **The "design system" is 242 lines of CSS + 318 lines of JS** (`portal/public/ui/nsw-ui.*`)
   driving **206 HTML pages** across 5 modules. That is far too thin to stay consistent.
   Result: immature, inconsistent UI, weak color palette.
2. **AI clutter in code and copy.** Every file carries long batch-note comment headers
   ("Batch 4 PLUS item 15 (2026-11-19)...", "PHP copy ... byte for byte") and verbose
   user-facing text blobs (the `T = { sub: 'Your own views of the numbers from your Niluce...' }`
   pattern). Over-explained on screen and in source.
3. **No proper admin dashboard.** `backoffice.js` exists but there is no modern admin console
   (searchable user table, live MRR/revenue chart, impersonation, role management, audit view).
4. **No developer dashboard.** API keys exist in the account area, but there is no developer
   console (keys UI, usage, rate-limit view, live API docs) and scopes are limited to `billing:read`.
5. **Agents have almost no ops UI.** `ai-voice-worker` is a headless `worker.mjs` with zero
   dashboard; `agentic-sales` has minimal `static/`. No run log, call outcomes, job/queue view.
6. **Billing is capable but missing surfaces:** no self-serve customer billing portal screen,
   no clean plan-compare cards, no usage-based metering model, no PDF invoice polish.
7. **Multi-tenant / RBAC is partial:** `shared-customers.js`, `team.js`, `module-users.js` exist,
   but no first-class Org -> Role -> Permission model or customer-facing audit log.
8. **153 markdown files + a full baked-in docs site.** Docs are fine, but the volume reads as
   noise and some belongs outside the product.

## Borrow map (gap -> best source -> exact part -> how)

| Niluce gap | Take from | Exact part | How on cPanel |
|---|---|---|---|
| Real component library + tokens | `openstarterkit/nextjs-saas-starter-kit` (28 shadcn/ui components), `mickasmt/next-saas-stripe-starter` | `src/components/ui/*` (button, card, table, dialog, tabs, pagination, badge, form, select, sheet, skeleton, tooltip...) | Port the **CSS design tokens + component HTML/CSS** into an expanded `nsw-ui.css`. Do not ship React; copy the look, spacing, radius, states. |
| Color palette / theme | openstarter + mickasmt | their Tailwind theme + dark mode tokens | Lift the palette as CSS variables. Pick one restrained scheme (monochrome + 1 accent). |
| Admin dashboard | `openstarterkit` (live MRR), `fizzexual/BaseworkSaaS` (impersonation, audit), `DrisH31/OpenShipKit` (bans, roles, audit-with-restore) | `components/admin/revenue-chart.tsx`, `user-parts.tsx`, `promote-user-button.tsx`; Basework impersonation + audit; OpenShipKit admin | Rebuild `backoffice` pages with the new component CSS: searchable user table, MRR chart (reuse your inline-SVG chart style from `dashboards.js`), impersonate, ban, role change, audit view. |
| Developer dashboard | `tesseral-labs/tesseral`, `basaltkit/basalt`, `TenantScale/sdk` | API-key create/list/revoke UI; `api_keys` + `audit_logs` tables; rate-limit + plan enforcement | You already have `apiclients.js`; add a dev console UI, widen scopes beyond `billing:read`, show usage + live API docs (you have `/docs/api`). |
| Agents ops dashboard | `backblaze-labs/ai-saas-starter-kit` | admin console for AI products: users, subscriptions, **jobs, files**, audit of role changes | Add a run/queue/outcome dashboard for `ai-voice-worker` and `agentic-sales` (calls, status, transcripts, cost). This is the biggest hole. |
| Customer billing portal + plan cards | `openstarterkit`, `mickasmt`, `basaltkit/basalt` | `components/billing/*` (plan-cards, manage-billing, subscription badge, upgrade), Basalt subscription/portal page | Rebuild your billing account pages with these as the visual template; keep your Stripe + N-Genius backend. |
| Stripe webhook hardening | `openstarterkit` | `app/api/webhooks/stripe/route.ts` + `route.test.ts` (signature-verified, tested) | Compare against `portal/src/payments/stripe.js`; adopt their verify + idempotency + test pattern. |
| Auth hardening | `openstarterkit` (2FA, sessions), `runsite-platform/runsite-saas-kit` | better-auth 2FA + session mgmt; **rotating refresh tokens with reuse detection + rate limiting** | You have TOTP already; adopt refresh-token rotation + reuse detection and consistent rate limiting across endpoints. |
| Multi-tenant / RBAC | `fizzexual/BaseworkSaaS`, `xueyufish/hecate` (reference) | RBAC model, usage credit metering; Hecate Org -> Workspace -> RBAC, SCIM, PII redaction (enterprise, reference) | Formalize Org -> Role -> Permission over `team.js`/`module-users.js`. SSO/SCIM only if you sell enterprise. |
| Usage-based billing model | `getlago/lago`, `openmeterio/openmeter` (**reference only, Go/Docker**) | plans, features, allowances, wallets, credit grants, usage alerts; feature-access + usage-limit balances | Copy the **data model and screens**, implement in your Node/PHP layer. Do not deploy their servers on cPanel. |
| India billing | `DrisH31/OpenShipKit` | Razorpay integration, plan limits, usage metering | If you bill India, add Razorpay beside Stripe/N-Genius. |

## Repo trust note

Proven / large: `mickasmt` (3.0k star), `lago` (11k), `openmeter` (2.5k), `tesseral` (1.1k).
Small / unproven (read before trusting as code, fine as ideas): `openstarterkit` (29),
`backblaze-labs/ai-saas-starter-kit` (19), `hecate` (7), `basalt` (4), `TenantScale/sdk` (3),
`OpenShipKit` (2), `BaseworkSaaS` (0), `runsite-saas-kit` (0).

## Suggested order of work

1. Expand `nsw-ui.css` into a real token + component set (palette first). Everything else rides on this.
2. Strip code/comment and on-screen clutter as each page is reskinned.
3. Admin dashboard, then developer dashboard, then agents ops dashboard.
4. Billing portal reskin + Stripe webhook hardening + auth refresh-token rotation.
5. RBAC formalization and usage metering model (only if the business needs them).
