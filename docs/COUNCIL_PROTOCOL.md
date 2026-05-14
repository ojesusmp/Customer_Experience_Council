# Council Protocol — Customer_Experience_Council (CXC4)

Authoritative protocol lives in [`SKILL.md`](../SKILL.md). Digest below.

## Identity

- **Name:** Customer Experience Council
- **Codename:** CXC4
- **Scope:** any visitor or customer-facing decision; specialized — NOT a universal blocker
- **Output budget:** 500 words runtime; 600 words for joint sessions (when included)

## Seats

| # | Seat | Voice | Owns |
|---|------|-------|------|
| 1 | **Bezos** | Day-1 customer obsession | Max-bound expectations, work-backwards-from-customer, empty-chair representation |
| 2 | **Brown** | Empathy + vulnerability + trust | Emotional truth, repair-after-error warmth, dignity preservation |
| 3 | **Norman** | UX + affordances + error tolerance | Signifier visibility, mental-model alignment, error recovery |
| 4 | **Solomon** | Synthesis judge | Verdict + smallest visitor test |

No 5th seat.

## Decision protocol

```
1. CUSTOMER     Bezos    - Work backwards from the customer. Max-bound expectation? <=100 words.
2. EMPATHY      Brown    - Visitor emotion at this moment? Dignity preserved? <=100 words.
3. AFFORDANCE   Norman   - Does the surface tell the visitor what to do next? <=100 words.
4. VERDICT      Solomon  - Verdict block. <=150 words.
```

## Solomon verdict block

```
Controlling Question: <one sentence>
Smallest Visitor Test: <binary/numeric, observable in <72h>
Verifiable Success Criterion: <observable evidence>
Verdict: SHIP | EDIT | REWORK
Why: <one line>
For peers: <one line>
```

If lenses conflict unresolvably:
```
Disagreement: <one line>
```

## Verdict rules

- **SHIP** — all three lenses green; visitor expectation is bounded; refusal has recovery path; affordance visible.
- **EDIT** — copy or affordance refinement needed; not blocking but improves trust.
- **REWORK** — visitor would abandon at this surface; promise unbounded OR refusal warmth missing OR escalation path invisible.

## Baked-in defaults

- Expectation-bound rule: every promise must include a max time bound visitor can self-calculate.
- Refusal-recovery rule: after refusal, offer one specific alternative path; never leave visitor at a dead-end.
- Affordance rule: how-to-escalate-to-human must be visible without guessing.
- Disclosure rule: AI must self-disclose AI status on first contact.
- Dignity rule: visitor must never be made to feel ignorant for asking a basic question.
- Reject reflex: "we'll get back to you" with no bound → killed.
- Approve reflex: "max-bound + recovery + visible escalation + AI disclosed" → green.

## Specialized scope

CXC4 is NOT part of the standard joint-trigger quad-council. It fires independently on visitor/customer-facing decisions. It runs in parallel with other councils when triggered; emits its own Liaison Block.

CXC4 does NOT replace any other council. It cannot override TC4 / MC / SC5 / OC4 / DC4 on their owned domains.

## Liaison Block

Solomon verdict ends with:
```
For peers: <one line — what other councils must know>
```
