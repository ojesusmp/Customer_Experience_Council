# Contributing to Customer_Experience_Council

Thanks for your interest in improving the Customer Experience Council. This document explains how to propose changes, design constraints, and review process.

## Ways to contribute

- **Bug reports** — open an issue using the bug template.
- **Feature requests** — open an issue using the feature template.
- **Pull requests** — small, focused, with tests or a manual verification plan.
- **Documentation** — README, CHANGELOG, EXAMPLES improvements.

## Pull request workflow

1. Fork and branch from `main`.
2. Small focused diffs.
3. Update `CHANGELOG.md` under `## [Unreleased]`.
4. If you touched `SKILL.md`, update `docs/COUNCIL_PROTOCOL.md` and `README.md`.
5. Run smoke test in `docs/TESTING.md`.
6. Open PR.

## How to test changes

- Smoke test in `docs/TESTING.md`.
- JSON validation.
- `node --check install.cjs`.
- Protocol changes: invoke on 3 distinct visitor-facing decisions.

## How to avoid scope creep

- **4 seats only.** Bezos / Brown / Norman / Solomon.
- **500-word output cap.**
- **SHIP / EDIT / REWORK only.**
- **Specialized scope — visitor/customer-facing decisions ONLY.** CXC4 must NOT become a universal blocker.
- **CXC4 cannot override sibling councils on their owned domains.** CXC4 adds, never replaces.

## Coding conventions

- Match existing style. Plain ASCII unless content requires Unicode.
- No new dependencies without justification.

## Protocol change requirement

Changes to `SKILL.md` MUST update README, CHANGELOG, `docs/COUNCIL_PROTOCOL.md`, and `docs/TRIGGERS.md` if the specialized-trigger spec changed.

## Reporting security issues

See [SECURITY.md](./SECURITY.md). NO public issues for security.

## Code of conduct

[Contributor Covenant 2.1](./CODE_OF_CONDUCT.md).
