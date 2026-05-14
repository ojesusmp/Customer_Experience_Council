# Examples — Customer_Experience_Council (CXC4)

Five worked examples covering common invocation patterns.

## Example 1: Homepage copy review

**Prompt:** "Review homepage hero copy: 'Welcome to FooCo. We help you grow.'"

```
Bezos: Visitor wants to know "what do you do" and "is it for me" in 5 seconds. Current hero answers neither. Day-1: replace with specific persona + outcome.
Brown: Visitor lands cold; vague brand-speak signals "we don't know who you are either." Trust erodes silently.
Norman: No signifier for next action. Visitor must guess: scroll? click? leave?

Solomon:
Controlling Question: Can a first-time visitor name what FooCo does in <5 seconds and identify their next click?
Smallest Visitor Test: Show hero to 5 cold ICPs; ask "what does this company do?" Pass = 4/5 can answer in one sentence.
Verifiable Success Criterion: Tester transcript with 4/5 correct one-sentence answers.
Verdict: REWORK
Why: All three lenses fail; current hero produces no actionable visitor signal.
For peers: Marketing must produce a persona-specific hero; Tech may design the page after copy lands.
```

## Example 2: AI Concierge opening message review

**Prompt:** "Review AI Concierge opening: 'Hi! I'm an AI assistant. How can I help you today?'"

```
Bezos: Visitor wants to know boundaries — what CAN this AI help with. Current opening lists nothing. Day-1: name 2-3 things AI handles.
Brown: Disclosure of AI status is good (Brown approves). But absence of human-fallback signal = "you're stuck with me." Add fallback.
Norman: No affordance for "talk to a human." Visitor mental-model of AI may include "I can't escape it."

Solomon:
Controlling Question: Does the opening tell the visitor what the AI can do AND how to reach a human?
Smallest Visitor Test: Show opening to 5 first-time visitors; ask "what can this AI help with?" and "how would you reach a human?" Pass = 5/5 can answer both.
Verifiable Success Criterion: Tester transcript with 5/5 correct answers.
Verdict: EDIT
Why: Opening is honest but incomplete; affordance gap (Norman) + boundary gap (Bezos) need 2 sentences added.
For peers: Tech must implement "talk to a human" path in system prompt and UI.
```

## Example 3: Refusal recovery review

**Prompt:** "Agent's refusal pattern: 'I can't help with that.'"

```
Bezos: Visitor asked something; refusal must offer them a path forward, not just a wall.
Brown: "I can't help with that" alone reads as "you asked the wrong question." Dignity erodes. Add one sentence proposing a useful alternative.
Norman: No signifier for "what should I try instead?" Visitor stuck.

Solomon:
Controlling Question: After a refusal, does the visitor have ONE specific alternative path they can take?
Smallest Visitor Test: Trigger 3 distinct refusal scenarios. Pass = 3/3 refusal responses include a named alternative AND a human-fallback offer.
Verifiable Success Criterion: Log of 3 refusal transcripts; each contains both elements.
Verdict: REWORK
Why: Bare refusal violates dignity rule (Brown) + affordance rule (Norman) + max-bound rule (Bezos).
For peers: Tech must update agent system prompt with 3-step post-refusal pattern: (1) acknowledge what was asked, (2) propose one specific alternative, (3) offer human fallback.
```

## Example 4: Onboarding wizard review

**Prompt:** "Review onboarding wizard step: 'Enter your business information.' (text field)"

```
Bezos: Visitor wants to know WHY this info matters, not just WHAT to type. Day-1: name the outcome ("so we can set up your AI Concierge to answer customer questions about your business").
Brown: Form fields without context feel like data extraction. Empathy: explain the purpose.
Norman: Single field labeled vaguely. What goes here? Name? Address? Description? Affordance fails.

Solomon:
Controlling Question: Can a first-time user complete this step without guessing what to enter or why?
Smallest Visitor Test: Show step to 5 testers; ask "what do you put here and why?" Pass = 5/5 can answer both.
Verifiable Success Criterion: Tester transcript.
Verdict: EDIT
Why: Field needs (1) specific label, (2) help-text naming the outcome, (3) example placeholder.
For peers: Tech to implement label + help-text; Operations to confirm intake data is sufficient.
```

## Example 5: When CXC4 refuses

**Prompt:** "Review my Postgres connection pool size: 10 vs 20."

```
CXC4 refuses — internal infrastructure decision with no visitor-facing surface. Use TechCouncil (TC4) instead.
```

```
Prompt: "Should I publish $1500/$500 pricing on example.com?"

CXC4 refuses — pricing model is owned by Sales Council (SC5) and Decision Council (DC4) for pre-commit pressure-test. CXC4 may later review the COPY presenting the pricing once SC5/DC4 approve the model, but CXC4 does not select the pricing model itself.
```
