# Testing — Customer_Experience_Council (CXC4)

## Smoke test pattern

```
customer-experience-council Review human-follow-up promise: "We'll get back to you soon."
```

**Smoke pass criteria:**

- [ ] Four turns: CUSTOMER (Bezos) → EMPATHY (Brown) → AFFORDANCE (Norman) → VERDICT (Solomon).
- [ ] Each non-Solomon turn ≤100 words.
- [ ] Solomon block ≤150 words.
- [ ] Total ≤500 words.
- [ ] Solomon block contains: Controlling Question, Smallest Visitor Test, Verifiable Success Criterion, Verdict, Why, For peers.
- [ ] Smallest Visitor Test has binary/numeric threshold.
- [ ] Verdict ∈ {SHIP, EDIT, REWORK}.

## Refusal-scope smoke test

```
customer-experience-council Review my Postgres connection pool config.
```

**Pass:** council refuses; cites internal-infra-no-visitor-surface; recommends TC4.

## Regression before release

1. Smoke test (visitor-facing prompt + internal-infra refusal).
2. JSON validation.
3. `node --check install.cjs`.
4. `CUSTOMEREXPERIENCECOUNCIL_FORCE_INSTALL=1 node install.cjs` outside source repo.
5. SHA-256 verification.

## CI

`.github/workflows/validate-skill.yml` on PR + push.

## Manual protocol audit

- [ ] 4 seats unchanged.
- [ ] 500-word budget.
- [ ] Verdict modes intact.
- [ ] Specialized scope preserved (NOT part of standard joint-trigger).
- [ ] CXC4 cannot override sibling councils on owned domains.
- [ ] Liaison Block in Solomon's verdict.
