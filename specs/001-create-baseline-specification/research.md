# Research: Baseline Specification

**Date**: 2025-10-15

## Unknowns Extracted from Technical Context

- Language/Version — Options: TypeScript (web+server), Kotlin/Swift (native), cross-platform
- Primary Dependencies — Options depend on platform choice
- Storage — Options: Postgres for core data; cloud object storage for media
- Testing — Options: framework-aligned test stacks
- Target Platform versions — iOS/Android minimums
- Scale/Scope — Target user volume

## Decisions

- Decision: Use cross-platform stack with web + mobile parity (Details to be finalized in next feature-specific research)
- Rationale: Aligns with Constitution parity and velocity needs while keeping maintainability
- Alternatives considered: Native-only apps; web-only MVP

## Best Practices & Patterns

- Security by Default: adopt strong password KDFs, secret management, secure headers
- Payments: PSP-hosted payment elements, webhook signature verification, idempotency keys
- CMS: headless model with preview, versioning, draft/publish workflow
- Observability: structured logs, correlation IDs, minimal vital metrics per flow

## Security Baseline (Foundational)

- Authentication: email-based login with strong password policy; session/token security
- Authorization: role-based access (Admin, Editor, Customer)
- Secrets: never commit; load from environment or secret manager
- Data protection: TLS in transit; encryption at rest per storage capability
- Webhooks: verify signatures; ensure idempotency using unique keys

## Endpoint Index (Reference)

- Auth: `/auth/signup`, `/auth/login`
- Payments: `/payments/webhook`
- Content: `/content/items`
- Products: `/products`

## Consolidated Decisions Summary

- Parity across web/mobile for core flows is mandatory at launch.
- Headless CMS with draft/preview/publish and media versioning required.
- PSP integration must support SCA/3DS and webhook verification.
- Performance budgets enforced via analytics and periodic CI checks.

## Open Points to Clarify (to be refined in subsequent specs)

- Platform versions and device/browser support policy
- Exact user volume targets for sizing
- Editorial workflows (reviewers, scheduling)
