---
description: Rules for application code
applyTo: "src/**"
---
# Application Code Rules

- Follow the matching spec in `docs/specs/` strictly. Never invent business logic; if the spec is unclear, stop and ask.
- Use strict typing: no `any`, no unchecked casts, enable `strict` compiler options.
- Keep code modular: small single-purpose functions and modules, explicit inputs/outputs, no hidden global state.
- Validate all external input at boundaries and handle errors explicitly.
- Never hardcode secrets or PII; read configuration from environment variables.
- Add or update unit tests in `tests/unit/` for every behavior change.
- Do not modify `tests/e2e/` from implementation work.
