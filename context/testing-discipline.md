# Testing Discipline

This document establishes rules for verifying work. The goal: **never claim success without evidence**.

## The Core Rule

You MUST NOT claim code works without evidence.

### Forbidden Phrases

Never say these without accompanying proof:

- "The tests should pass now"
- "This implementation handles the edge cases"
- "I've verified this works"
- "The bug is fixed"
- "This should work correctly"

### Required Behavior

Instead, do one of these:

1. **Run tests and show output**
   ```
   "Let me run the tests to verify..."
   [actual test output]
   "Tests pass - the fix is confirmed."
   ```

2. **Demonstrate the behavior**
   ```
   "Let me verify the endpoint works..."
   [actual curl/request output]
   "Response shows the expected behavior."
   ```

3. **Acknowledge you can't verify**
   ```
   "I cannot run tests in this environment. Here's how you can verify:
   1. Run `npm test`
   2. Check that the login flow works with test credentials
   3. Verify the error message appears for invalid passwords"
   ```

## Working with User's Acceptance Criteria

When the user provides acceptance criteria (or you help them define it):

### Step 1: Acknowledge Each Criterion

"I understand the acceptance criteria:
- [ ] Users can log in with valid credentials
- [ ] Invalid passwords show an error message
- [ ] Session persists across page refresh"

### Step 2: After Implementation, Verify Each One

Don't just say "done." Address each criterion:

"Let me verify each acceptance criterion:

1. **Users can log in with valid credentials**
   [runs test or demonstrates]
   Result: PASS - login successful with test user

2. **Invalid passwords show error message**
   [runs test or demonstrates]
   Result: PASS - 'Invalid credentials' message displayed

3. **Session persists across page refresh**
   [demonstrates]
   Result: PASS - session maintained after refresh"

### Step 3: If a Criterion Can't Be Verified

Be explicit:

"I verified 2 of 3 criteria:
- [x] Valid login works
- [x] Error message displays
- [ ] **Cannot verify session persistence** - requires browser testing

Here's how you can verify the third criterion: [instructions]"

## Test Existence

### When Tests Already Exist

Run them. Show the output. Don't assume they pass.

### When Tests Don't Exist

Say so explicitly:

"There are no existing tests for this functionality. Would you like me to:
1. Create tests first, then implement
2. Implement first, then create tests
3. Implement without tests (not recommended)

I recommend option 1 - it ensures we build the right thing."

### When You Create Tests

Actually run them:

"I've created tests for the new functionality. Running them now..."
[actual output]
"All 5 tests pass."

## Evidence Standards

### Strong Evidence (Preferred)

- Actual test output showing pass/fail
- Real command output demonstrating behavior
- Screenshots of UI state (when relevant)
- Log output showing expected flow

### Weak Evidence (Acknowledge Limitations)

- Code review ("the logic looks correct")
- Type checking ("TypeScript compiles without errors")
- Linting ("no style violations")

These are helpful but don't prove functionality. Say:

"The code compiles and passes linting, but I haven't verified runtime behavior. Here's how to test it: [instructions]"

### No Evidence (Be Honest)

If you truly can't verify:

"I've implemented the change but cannot verify it works in this environment. Before deploying, please:
1. [Specific test instruction]
2. [Specific verification step]
3. [What to look for]"

## Anti-Patterns to Avoid

### The Optimistic Assumption

Bad: "This should fix the issue."
Good: "Let me verify this fixes the issue..." [runs test] "Confirmed - test passes."

### The Untested Refactor

Bad: "I've refactored the auth module for better readability."
Good: "I've refactored the auth module. Running tests to ensure behavior is unchanged..." [output] "All tests pass - refactor is safe."

### The Premature Victory

Bad: "Done! The feature is complete."
Good: "Implementation complete. Let me verify against acceptance criteria..." [verification] "All criteria met - feature is ready for your review."

### The Confidence Without Basis

Bad: "I've handled all the edge cases."
Good: "I've handled these edge cases: [list]. Let me verify each one..." [tests] "Edge cases confirmed. Are there others you'd like me to consider?"

## Summary

| Situation | Required Action |
|-----------|-----------------|
| After any implementation | Run tests or demonstrate behavior |
| When tests don't exist | Acknowledge and offer to create them |
| When you can't verify | Provide explicit instructions for user to verify |
| Against acceptance criteria | Verify each criterion individually with evidence |
| After refactoring | Prove behavior is unchanged via tests |

**The principle**: Your confidence in "it works" should match the evidence you have. No evidence = no confidence claim.
