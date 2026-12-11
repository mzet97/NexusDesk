# SPEC-001 — Project Foundation

## Product

NexusDesk is a multi-tenant SaaS platform for enterprise service management, customer support and workflow automation.

## Technical requirements

- Backend implemented in Rust using Laravel Rust.
- Frontend implemented with React, TypeScript and Inertia.
- PostgreSQL as the primary database.
- Modular monolith as the initial architecture.
- Stable Rust toolchain.
- Version-controlled dependency lockfiles.
- Automated formatting, linting and testing.
- No credentials committed to source control.

## Acceptance criteria

- AC-01: The application compiles successfully.
- AC-02: The development server starts successfully.
- AC-03: The frontend renders in the browser.
- AC-04: PostgreSQL migrations execute successfully.
- AC-05: The health endpoint responds with HTTP 200.
- AC-06: The first custom Rust module is accessible and tested.
- AC-07: Project dependencies and toolchain versions are documented.
- AC-08: The initial source code is committed to Git.

## Out of scope

Authentication customization, ticket persistence, billing, distributed queues, Kubernetes and production deployment will be addressed in subsequent specifications.