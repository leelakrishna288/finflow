# Decision Log

Lightweight decisions not warranting a full ADR. Newest first.
Format: date — decision — why — alternatives.

- 2026-07-20 — Trunk-based development, no gitflow — solo continuous delivery;
  long-lived branches add merge overhead without benefit — alt: gitflow.
- 2026-07-20 — MIT license — maximum portfolio reuse/visibility — alt: Apache-2.0
  (patent grant irrelevant here).
- 2026-07-20 — LF line endings enforced via .gitattributes — mixed-OS
  contributors (WSL2) — alt: core.autocrlf per-machine (unreliable).
