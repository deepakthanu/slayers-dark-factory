# Slayers Dark Factory

An autonomous, token-efficient 3-agent coding factory built on **BAND Desktop** using **Gemini CLI**.

## Architecture
Our factory minimizes token overhead and avoids infinite agent loops by using three strictly scoped seats in a single BAND room:

1. **Architect (`mandates/architect.md`)** — Converts raw task specs into staged implementation plans, interfaces, and testable acceptance criteria.
2. **Builder (`mandates/builder.md`)** — Implements production code, automated tests, and an offline-ready `Dockerfile`.
3. **Checker (`mandates/checker.md`)** — Independently executes tests, audits offline container compliance, and either loops exact fixes back to Builder (max 3 retries before Architect escalation) or issues final sign-off.

## Workflow
```text
Task Spec -> Architect (Plan) -> Builder (Code + Tests + Dockerfile) -> Checker (Verify)
                                      ^                                      |
                                      |________ Reject (Exact Fixes) ________|