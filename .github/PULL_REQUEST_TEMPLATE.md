# Pull request

## What does this PR change?

## Why is this change needed?

## Type of change

- [ ] Documentation only
- [ ] Bug fix (no protocol behavior change)
- [ ] Protocol change (modifies SKILL.md)
- [ ] Tooling / CI / packaging
- [ ] Other (describe)

## Verification

- [ ] Smoke test from `docs/TESTING.md` (visitor-facing + refusal-scope) passes
- [ ] JSON files validate
- [ ] `node --check install.cjs` passes
- [ ] Manual end-to-end invocation produced expected output shape

## Documentation

If this PR changes `SKILL.md`:

- [ ] `README.md` updated
- [ ] `CHANGELOG.md` updated under `## [Unreleased]`
- [ ] `docs/COUNCIL_PROTOCOL.md` updated
- [ ] `docs/TRIGGERS.md` updated if specialized-trigger rule changed
- [ ] Sibling councils' registry lines updated if seat list changed

## Specialized-scope guardrails

- [ ] CXC4 is still NOT part of the standard joint-trigger rule
- [ ] CXC4 still CANNOT override TC4/MC/SC5/OC4/DC4 in their owned domains
- [ ] README clearly communicates specialized scope

## Scope

- [ ] No new external dependencies
- [ ] No secrets, tokens, real visitor data, or PII
- [ ] No legacy / deprecated folders deleted

## Checklist

- [ ] Branch up to date with `main`
- [ ] CI passes
- [ ] Read CONTRIBUTING.md
