# Niluce Upgrade Kit

A collection point for the open-source parts we want to pull into the **Niluce / 7strokes suite**
(the NsWise repo). Nothing here runs on its own. It is a parts bin plus a task list.

Read `TASK.md` for the full list of what is wrong with Niluce today and what to take from where.

## Hard rule before copying anything

Niluce runs on **HostGator cPanel shared hosting**: PHP + MySQL, Node app, Python app.
**There is no Docker here.** So:

- Kits in TypeScript, Node or Python: copy the **code, components, CSS and patterns**.
- Anything that needs Docker or a Go service (Lago, OpenMeter, the full Tesseral server):
  copy the **look and the data model only**, do not try to deploy it.

Also: the Next.js kits are React. We do not ship React on cPanel. Take the **CSS, the layout,
the component structure and the colour palette**, and rebuild them in our own `nsw-ui`.

## What is in each folder

All kits live under `kits/`. Build output and dependencies were removed, so run
`npm install` (or `pnpm`, `uv`) inside a kit before running it. Each kit keeps its own license.

| Folder | Source repo | Stack | What to take |
|---|---|---|---|
| `kits/nextjs-saas-starter-kit` | openstarterkit/nextjs-saas-starter-kit | Next.js + Prisma + better-auth | **28 shadcn/ui components** (`src/components/ui`), admin MRR chart + user table (`src/components/admin`), billing cards (`src/components/billing`), signature-verified Stripe webhook with a test (`src/app/api/webhooks/stripe`), 2FA + session auth (`src/lib/auth`). Our main UI and admin reference. |
| `kits/next-saas-stripe-starter` | mickasmt/next-saas-stripe-starter (3k star) | Next.js + Prisma | Modular split (auth / billing / admin as separate parts), clean marketing + dashboard + docs layout, 12 ui components, config-driven nav. Reference for how to keep modules optional. |
| `kits/basework-saas` | fizzexual/BaseworkSaaS | TypeScript | RBAC model, usage-based credit metering, **admin impersonation**, audit logs. Reference for admin power features. |
| `kits/openshipkit` | DrisH31/OpenShipKit | TypeScript | **Razorpay** (India) beside Stripe/Polar, plan limits + usage metering, admin with bans, roles and an **audit log with restore**. |
| `kits/runsite-saas-kit` | runsite-platform/runsite-saas-kit | FastAPI + React | **Rotating refresh tokens with reuse detection**, rate limiting, platform admin panel, teams. Auth-hardening reference (also useful for bk-auto, which is FastAPI). |
| `kits/ai-saas-starter-kit` | backblaze-labs/ai-saas-starter-kit | Next.js | Admin console for an **AI product**: users, subscriptions, **jobs and files**, audit of role changes. The closest model for the agents ops dashboard we are missing (ai-voice-worker, agentic-sales). |
| `kits/basalt` | basaltkit/basalt | Node toolkit | Ready-made **API-key pages** (create / list / revoke), subscription page with Checkout and Customer Portal, queues, audit. Developer-console reference. |
| `kits/tenantscale-sdk` | TenantScale/sdk | TypeScript SDK | Tenant isolation, **api_keys and audit_logs tables**, plan enforcement, rate limiting, Stripe billing. Multi-tenant data-model reference. |
| `kits/tesseral` | tesseral-labs/tesseral (1.1k star) | TypeScript + Go | B2B auth, multi-tenancy, **API-key management UI**, user invitations, **customer-facing audit logs**, customer admins control their own users' login. Go backend is reference only; take the console UI patterns. (Tutorial GIFs were removed to keep this small.) |

## Reference only, not copied in (too big / Docker / Go)

Look at these online, do not run them here:

- **getlago/lago** (11k star, Go, AGPL): usage-based billing done properly. Plans, entitlements,
  allowances, wallets, credit grants, top-ups, usage alerts. Copy the data model and screens.
- **openmeterio/openmeter** (2.5k star, Go, Apache-2.0): versioned plans, features, add-ons,
  many price types, feature-access and usage-limit balances. Copy the metering model.
- **xueyufish/hecate** (Python, MIT): Org to Workspace to RBAC, SSO (OIDC/SAML/LDAP), SCIM,
  audit trails, PII redaction. Only if we ever sell an enterprise tier.

## Trust note

Proven: mickasmt (3k), tesseral (1.1k). Everything else here is small (0 to 29 star) and recent.
Treat their code as ideas to read and adapt, not as battle-tested libraries to trust blindly.
