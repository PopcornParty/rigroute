# RigRoute monetisation readiness

Status: internal product design only. No live subscriptions, checkout, payment collection, or client-side paid entitlements are enabled.

## Product rule

RigRoute is a general-purpose product for gamers, creators, streamers, PC builders, and mixed workspaces. No plan, onboarding flow, recommendation, or demo should assume one person's hardware.

## Proposed plan shape (not customer-facing pricing)

### Free
- One personal workspace.
- Add and organise equipment from the catalogue or manually.
- Core PC profiles and compatibility checks.
- 2D room planning and the standard 3D-style room view.
- Basic build and upgrade planning.
- Product links and manufacturer references.

### Plus (candidate)
- Multiple saved workspaces and PC profiles.
- More detailed room layouts and exportable setup plans.
- Advanced, explainable setup recommendations.
- AI-assisted planning with clear usage limits and user-controlled context.
- Upgrade scenarios and saved comparisons.

### Studio (candidate)
- Shared workspaces for teams or creator setups.
- More advanced room and equipment planning.
- Reusable setup templates and client/project handover exports.
- Higher AI usage allowance and workflow automation.

These are hypotheses to validate with real users. No prices or feature promises should be published until the core features exist and operating costs are understood. The free tier must remain genuinely useful.

## Required before charging anyone

1. Accounts and secure identity: move beyond browser-only localStorage so users can securely access their own workspaces on multiple devices.
2. Server-side data model: isolate each user's workspaces and enforce ownership and access on every request.
3. Server-side entitlements: a trusted backend must determine plan access. Never rely on a JavaScript flag, localStorage value, hidden button, or client-supplied plan name.
4. Billing provider: choose a supported hosted checkout and customer portal only after the business operator, provider eligibility, legal entity/account ownership, and country requirements are settled.
5. Verified webhooks: validate provider signatures, handle duplicate and out-of-order events idempotently, and keep a subscription event/audit history.
6. Lifecycle handling: trials (if any), renewals, failed payments, cancellations, refunds, chargebacks, plan changes, grace periods, and access expiry.
7. Legal and trust: clear terms, privacy notice, cancellation/refund information, tax/VAT treatment, support contact, data export/deletion, and transparent AI data handling.
8. Cost controls: per-user AI quotas, rate limits, abuse protection, model/provider failover, and spend alerts before enabling paid AI features.
9. Security review: authorization tests, secret management, rate limiting, input validation, dependency review, and no payment secrets in the browser or repository.
10. Operational testing: sandbox checkout, webhook replay, failed payment, cancellation, refund, account deletion, and recovery scenarios.

## Implementation boundary

The current app is a static GitHub Pages site whose workspace data is stored in the visitor's browser. It is not ready to sell subscriptions or provide secure cross-device accounts. Keep all core functionality free during this stage. Build and test the account/data/entitlement architecture first; only then integrate a hosted payment flow. Do not display a fake checkout or claim a user has paid.

## AI feature boundary

The current product suggestions are catalogue/category matches, not an AI assistant. Label them honestly. A real AI advisor needs a server-side integration, explicit user consent about which setup data is sent, data minimisation, usage quotas, safe handling of provider errors, and clear explanations that hardware compatibility claims must be verified against manufacturer sources.
