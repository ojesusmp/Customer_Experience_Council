# Release Checklist — Customer_Experience_Council

## Pre-flight

- [ ] `CHANGELOG.md` has new-version entry.
- [ ] `package.json` `version` matches tag.
- [ ] `.claude-plugin/marketplace.json` `metadata.version` matches.
- [ ] LICENSE year current.
- [ ] No secrets, real visitor data, or PII.

## Validation

- [ ] Smoke test passes (visitor-facing + refusal scope).
- [ ] CI passes.
- [ ] `node --check install.cjs` clean.
- [ ] `CUSTOMEREXPERIENCECOUNCIL_FORCE_INSTALL=1 node install.cjs` succeeds outside repo.
- [ ] SHA-256 verification.

## Documentation

- [ ] README.md install section accurate.
- [ ] `docs/INSTALLATION.md` references current commands.
- [ ] `docs/COUNCIL_PROTOCOL.md` matches `SKILL.md`.
- [ ] `docs/TRIGGERS.md` matches specialized-trigger rule.

## Specialized-scope guardrails

- [ ] README clearly states "specialized — visitor/customer-facing only."
- [ ] README clearly states "not part of standard joint-trigger."
- [ ] README clearly states "cannot override TC4/MC/SC5/OC4/DC4 in their owned domains."

## Tag + publish

1. Commit.
2. `git tag -a v<X.Y.Z> -m "release: v<X.Y.Z>"`
3. `git push origin main --tags`
4. GitHub release.
5. (Optional) `npm publish`.

## Post-release

- [ ] Smoke-test from clean install.
- [ ] Update sibling councils' registry if seats changed.
- [ ] Close milestone issues.

## Rollback

1. `git revert <commit>` OR previous tag.
2. Re-publish patch.
3. CHANGELOG regression entry.
