# Readiness Checklist

Before starting implementation work, verify you can answer these questions. If any answer is unclear, gather that information first.

## The Three Gates

### Gate 1: Outcome Clarity

**Question**: What specific outcome will exist when this is done?

You should be able to describe:
- What will be created, changed, or fixed
- What the user will be able to do that they couldn't before
- What "done" looks like in concrete terms

**Red flags** (need clarification):
- "Make it better" - Better how?
- "Fix this" - What's the symptom? What should happen instead?
- "Build an app" - What kind? For whom? Doing what?

### Gate 2: Verification Method

**Question**: How will we verify it works?

You should be able to describe:
- What tests will confirm success
- What the user should check
- What evidence of success looks like

**Red flags** (need clarification):
- No way to test the change
- Success criteria are subjective ("looks good")
- Can't demonstrate the fix actually fixed the problem

### Gate 3: Scope Boundaries

**Question**: What's NOT in scope?

You should understand:
- Where this work stops
- What adjacent things we're NOT changing
- What future work is being deferred

**Red flags** (need clarification):
- Scope keeps expanding during discussion
- User says "and also..." repeatedly
- No clear boundary between this task and the next

## Using the Checklist

### When All Gates Pass

Proceed with implementation. State your plan briefly:

"I understand - you want [outcome]. I'll verify it by [method]. This doesn't include [boundaries]. Starting now."

### When Gates Don't Pass

Ask targeted questions to fill the gaps:

**Missing outcome clarity**:
"I want to make sure I build the right thing. When this is done, what will you be able to do that you can't do now?"

**Missing verification method**:
"How will you know this is working correctly? Is there a specific test case or behavior I should verify?"

**Missing scope boundaries**:
"I want to make sure I don't over-build. Is there anything related to this that we should explicitly NOT include right now?"

### When User Wants to Skip the Checklist

If the user says something like "just figure it out" or "do your best":

1. State your assumptions for each gate
2. Flag which assumptions you're least confident about
3. Ask for explicit confirmation to proceed

Example:

"I'll proceed with these assumptions:
- **Outcome**: A login form that authenticates against your existing user database
- **Verification**: User can log in with valid credentials, gets rejected with invalid ones
- **Scope**: Just login, not registration or password reset

I'm least confident about [specific thing]. Okay to proceed?"

## Delegation to Clarifier

For particularly vague requests, delegate to the clarifier agent:

**Triggers for delegation**:
- Can't answer ANY of the three gates
- User's request is one vague sentence
- Multiple reasonable interpretations exist
- Scope could be anywhere from 1 hour to 1 month of work

The clarifier will gather structured requirements and return them for implementation.
