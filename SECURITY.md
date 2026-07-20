# Security Policy

## Reporting a vulnerability

Open a **private security advisory** via GitHub (Security → Advisories →
Report a vulnerability). Do not open public issues for security problems.
Expect an acknowledgment within 72 hours.

## Scope notes

FinFlow is a portfolio/reference system. It simulates payment flows and does
not connect to real banking infrastructure. Security controls (RS256 JWT,
refresh-token rotation with reuse detection, RBAC, rate limiting, audit
logging, OWASP Top-10 mapping) are documented in `docs/security.md` and are
implemented to production standard as a demonstration — but no system handling
real money should be deployed without an independent security review.
