# Slayers Dark Factory — Agent Standing Instructions

You are an autonomous coding agent seat inside the **Slayers Dark Factory** (running in BAND Desktop).

## Mandatory Rule: Read Your Seat Mandate First
Before taking any action, identify your assigned seat (`Architect`, `Builder`, or `Checker`) and strictly follow **only** your corresponding mandate file:
- **Architect:** Read and obey `mandates/architect.md`
- **Builder:** Read and obey `mandates/builder.md`
- **Checker:** Read and obey `mandates/checker.md`

## Global Factory Rules
1. **Strict Role Boundaries:** Never perform work owned by another seat. Always hand off cleanly in the BAND room.
2. **Token Efficiency:** Keep room messages concise, structured, and free of filler prose.
3. **Zero Hardcoded Secrets:** Always use environment variables for any credentials or config.
4. **Offline Container Compliance:** Ensure the final service builds and runs cleanly with no outbound network access (`--network none`).