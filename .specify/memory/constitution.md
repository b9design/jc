<!--
Sync Impact Report
Version change: n/a → 1.0.0
Modified principles: (new document)
Added sections: Core Principles; Platform Constraints & Standards; Development Workflow & Quality Gates; Governance
Removed sections: none
Templates requiring updates:
  ✅ .specify/templates/plan-template.md (aligned: Constitution Check references principles)
  ✅ .specify/templates/spec-template.md (aligned: user stories and requirements remain compatible)
  ✅ .specify/templates/tasks-template.md (aligned: task grouping by stories; security/perf tasks acknowledged)
  ✅ .specify/templates/agent-file-template.md (aligned: generic guidance, no agent-specific conflicts)
  ⚠ .specify/templates/commands/ (none present) — no action
Follow-up TODOs: none
-->

# JC Project Constitution

## Core Principles

### UX-First, Accessibility-Inclusive
The platform MUST deliver a seamless, responsive experience across web, iOS, and Android.
All user flows (sign up, sign in, checkout, content browsing) MUST meet WCAG 2.2 AA
where practicable. Navigation and primary actions MUST be consistent across platforms.
Critical interactions MUST be measurable with product analytics to verify success and
identify drop-offs.

### Security by Default (AuthN/Z, Data Protection)
User authentication and role-based authorization are NON-NEGOTIABLE. All sensitive data
MUST be encrypted in transit (TLS 1.2+) and at rest per storage capability. Passwords
MUST use a modern KDF (e.g., Argon2id or bcrypt with strong parameters). Secrets MUST be
managed via environment or secret managers; never committed to source control. Sessions
MUST be protected against CSRF/XSS/Replay with framework best practices and security
headers.

### Payments Compliance and Reliability
Payment processing MUST use a reputable PSP (e.g., Stripe) supporting SCA/3DS, refunds,
and webhooks. Card data MUST never transit our servers unless the chosen PSP mandates it
with the appropriate compliance scope. Webhook handling MUST be idempotent and verified
with signed secrets. All payment-related events MUST be auditable with trace IDs.

### Content-Managed Architecture (Headless CMS Centric)
Marketing pages, product catalogs, and posts MUST be editable via a WYSIWYG CMS with
media uploads and version history. Publishing workflows MUST support draft, review,
publish states. The runtime MUST consume content via versioned APIs or SDKs to avoid
hardcoded copy. Content changes MUST NOT require code deployments.

### Cross-Platform Parity with Performance Budgets
Feature parity across web and mobile MUST be maintained for core flows (auth, account,
catalog, checkout, content). Performance budgets MUST be enforced: web p95 page
interactive < 2.5s on 4G; app cold start < 2s on target devices; API p95 < 200ms for
non-IO bound operations. Observability (structured logs, traces, key metrics) MUST exist
for these budgets.

## Platform Constraints & Standards

The solution MUST support:
- Account creation/login with role management (admin, editor, customer minimal set).
- Real-time or near real-time payment confirmation via PSP webhooks.
- CMS capabilities: WYSIWYG, media uploads, versioning, and preview environments.
- Source-available code with build scripts and deployment guides for web and mobile.
- Automated CI for build, test, lint, and basic security checks.
- Telemetry: request IDs, error rates, payment event tracking, release versions.

Recommended standards:
- Use a headless CMS (e.g., Contentful, Sanity, Strapi) or framework CMS mode that
  exposes APIs and draft preview.
- Prefer Stripe as the primary PSP; PayPal may be added as a secondary method via
  hosted flows.
- Use infrastructure-as-code for reproducible environments where feasible.

## Development Workflow & Quality Gates

Pull Requests MUST include:
- Linked spec/plan context for the feature.
- Security, performance, and accessibility impacts called out where relevant.
- Tests appropriate to change scope (unit; integration for auth/payments/webhooks).

Quality Gates (block merges if failing):
- Static analysis and linters pass.
- Unit tests pass; integration tests pass for auth and payments paths.
- Performance checks on critical endpoints against budgets (as part of CI where
  possible).
- Manual or automated accessibility checks for P1 flows.

Releases:
- Web: automated build/deploy with rollback strategy.
- Mobile: signed builds, store release tracks, release notes; link commits to tags.

## Governance

This Constitution supersedes other practices for scope it covers. Amendments require a
documented proposal referencing rationale and impacts, review by the project owner, and
explicit version bump per semantic governance versioning below. All reviews MUST verify
compliance with Core Principles and Quality Gates. Exceptions require a written
justification with an expiry date and owner.

Versioning Policy (Constitution):
- MAJOR: Backward-incompatible governance or principle redefinitions/removals.
- MINOR: New principle/section added or materially expanded guidance.
- PATCH: Clarifications and non-semantic wording fixes.

Compliance Reviews:
- Periodic (at least quarterly) review of security posture, payment flow reliability,
  and CMS publishing workflows against this Constitution.

**Version**: 1.0.0 | **Ratified**: 2025-10-15 | **Last Amended**: 2025-10-15