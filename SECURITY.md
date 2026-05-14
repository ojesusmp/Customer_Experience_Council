# Security policy — Customer_Experience_Council

## What lives in this repository

A Claude Code skill specification (`SKILL.md`) and supporting documentation. No application backend. No database. No secrets at rest.

## What MUST NOT live in this repository

- API keys, tokens, or credentials.
- Real customer / visitor data (names, emails, session logs, identifiers).
- Personal or private business records.
- Real visitor session recordings or transcripts.

Examples in `docs/EXAMPLES.md` MUST be generic. Anonymize if a real scenario is referenced.

## Supported versions

| Version | Supported |
|---------|-----------|
| `1.0.0` and newer | Yes |
| Older | No |

## Reporting a vulnerability

Report privately:

1. NO public GitHub issue.
2. GitHub's private vulnerability reporting (Security tab).
3. Email: ojesusmp@gmail.com.

### Include

- Description and impact.
- Reproduction steps.
- Affected version(s).
- Mitigations.

### Expect

- Acknowledgment within 7 days.
- Initial assessment within 14 days.
- Patch with CHANGELOG credit (if desired).

## Council-use security boundary

This council MUST NOT be used to:

- Approve unsafe customer-facing claims (e.g., "instant", "guaranteed", "always available" when not supported).
- Override TC4 / MC / SC5 / OC4 / DC4 on their owned domains.
- Authorize dark patterns (manufactured urgency, hidden costs, default-opt-in deceptions).
- Bypass refusal rules from sibling councils (TC4 security refusals, MC ethical floor, SC5 ethical floor).

Bezos's max-bound rule + Brown's dignity rule + Norman's affordance rule are the gates.

## Past advisories

None.
