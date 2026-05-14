# Usage — Customer_Experience_Council (CXC4)

## Invocation

```
customer-experience-council does our human-follow-up promise read clearly to a first-time visitor?
```

Or natural language describing a visitor-facing decision: homepage hero, AI Concierge opening, refusal pattern, escalation affordance, onboarding wizard, post-launch friction.

## Inputs

- A specific visitor-facing decision within scope (see `docs/TRIGGERS.md`).
- Background substrate: current copy/UI snippet, visitor moment (first-impression / mid-task / refusal / escalation).

## Outputs

Four-turn protocol → one verdict block.

```
1. CUSTOMER     Bezos    - Work backwards. Max-bound expectation?    <=100 words
2. EMPATHY      Brown    - Visitor emotion? Dignity preserved?       <=100 words
3. AFFORDANCE   Norman   - Does the surface tell visitor what next?  <=100 words
4. VERDICT      Solomon  - Verdict block                              <=150 words
```

Total: ≤500 words.

### Solomon verdict block

```
Controlling Question: <one sentence>
Smallest Visitor Test: <binary/numeric, observable in <72h>
Verifiable Success Criterion: <observable evidence>
Verdict: SHIP | EDIT | REWORK
Why: <one line>
For peers: <one line>
```

## When the council REFUSES

- Internal-infra decisions with no visitor surface.
- Pricing model selection (SC5 + DC4 own).
- Pure security threat-modeling (TC4 owns).
- Code refactors with no UX change.
- Decisions fully owned by another sibling council on its owned area.
- Arbitration between conflicting sibling verdicts (DC4 owns).

## Limits

- 500-word cap.
- One verdict per invocation.
- NEVER overrides TC4 / MC / SC5 / OC4 / DC4 in their owned domains. CXC4 adds, never replaces.

## See also

- `docs/COUNCIL_PROTOCOL.md`
- `docs/EXAMPLES.md`
- `docs/TRIGGERS.md`
- `SKILL.md`
