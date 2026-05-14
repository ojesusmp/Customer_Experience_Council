# Triggers — Customer_Experience_Council (CXC4)

## When to invoke CXC4

- First public touchpoint goes live (homepage hero, AI Concierge opening, lead form intake).
- Any decision changing visitor expectation language (follow-up promise, response time, language coverage).
- Error/refusal patterns that risk visitor frustration (refusal-rule wording, escalation gaps).
- Onboarding/wizard UX design.
- Post-launch friction review (after first 10 visitor sessions).
- Brand identity work where visitor perception is the deliverable.

## When NOT to invoke CXC4

- Internal-infra decisions with no visitor surface (deploy scripts, cost-control config, build pipelines).
- Pricing model selection (SC5 + DC4 own).
- Pure security threat-modeling (TC4 owns).
- Code refactors without UX change.
- Any decision fully owned by another council's named seat without visitor-facing implication.
- General arbitration between conflicting council verdicts (DC4 owns).

## Specialized trigger rule (CXC4 only)

CXC4 is NOT part of the standard >=2-of-7 joint-trigger rule. It fires independently when a decision touches:

- Visitor first impression
- Visitor expectation-setting language
- Refusal/escalation moment design
- Onboarding affordance
- Post-launch friction review

CXC4 may participate in a joint session as the visitor-experience lens, but it never blocks a joint session by itself.

## Cross-council rule

CXC4 does NOT override sibling councils in their owned domains:

- TC4 owns: tech-stack, hosting, security posture, recovery.
- MC owns: asset-level marketing critique, public claims, ethical floor.
- SC5 owns: deal-level closing, pricing positioning, objection handling.
- OC4 owns: post-sale delivery, support tier, scope-creep.
- DC4 owns: skeptical pre-commit, arbitration.

If CXC4 disagrees with a sibling verdict on the sibling's owned domain, CXC4 emits a Liaison Block recommending the sibling reconsider. CXC4 does NOT override.

## Liaison Block

Solomon verdict ends with:
```
For peers: <one line — what other councils must know>
```

## Anti-patterns

- CXC4 invoked on internal-infra decision → wrong scope; revert.
- CXC4 used to veto a sibling verdict on their owned area → CXC4 adds, never replaces.
- CXC4 added to standard joint-trigger as a required participant → CXC4 is specialized.
- CXC4 invoked recursively on its own output.
