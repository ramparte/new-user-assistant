# New User Assistant - Technical Specification

This document describes the architecture and design of the New User Assistant bundle for developers and future maintainers.

## Overview

The New User Assistant is an Amplifier bundle designed for users who are new to AI-assisted development. It enforces careful, verified workflows through system instructions, a specialized clarifier agent, and an optional staged recipe.

### Design Philosophy

**"Careful assistant, not power tool"**

The bundle prioritizes:
1. **Understanding over action** - Ask questions before making changes
2. **Explicit over implicit** - State plans, get confirmation
3. **Verified over assumed** - Show evidence, not claims
4. **Recoverable over efficient** - Use todos, prefer reversible actions

### Problem Statement

Naive users often:
- Don't explain their goals well ("build me an app")
- Accept AI output without verification
- Don't know how to resume interrupted work
- Can't tell when the AI is guessing vs. certain

This bundle addresses these by enforcing clarification, planning visibility, and verification discipline.

## Architecture

### Bundle Structure

```
new-user-assistant/
├── bundle.md                      # Thin bundle - includes foundation + behavior
├── behaviors/
│   └── careful-assistant.yaml     # Packages hooks, agents, and context
├── agents/
│   └── clarifier.md               # Requirements gathering specialist
├── context/
│   ├── careful-instructions.md    # Core philosophy and guidelines
│   ├── readiness-checklist.md     # Three-gate verification before work
│   └── testing-discipline.md      # Anti-lying, evidence-based verification
├── recipes/
│   └── guided-start.yaml          # Optional staged workflow with approvals
├── docs/
│   └── TECHNICAL-SPEC.md          # This file
└── README.md                      # User-facing documentation
```

### Thin Bundle Pattern

This bundle follows the "thin bundle" pattern:
- **Inherits** all of foundation (tools, agents, orchestrator)
- **Adds** only its unique behavior (careful-assistant)
- **Does not** duplicate or override foundation capabilities

```yaml
# bundle.md
includes:
  - bundle: git+https://github.com/microsoft/amplifier-foundation@main
  - bundle: new-user-assistant:behaviors/careful-assistant
```

### Component Relationships

```
┌─────────────────────────────────────────────────────────┐
│                     bundle.md                           │
│  (thin wrapper - includes foundation + behavior)        │
└─────────────────────┬───────────────────────────────────┘
                      │ includes
                      ▼
┌─────────────────────────────────────────────────────────┐
│           behaviors/careful-assistant.yaml              │
│  - Loads context files (instructions, checklist, etc.)  │
│  - Includes clarifier agent                             │
│  - Configures todo-reminder hook                        │
└─────────────────────┬───────────────────────────────────┘
                      │ references
          ┌───────────┼───────────┐
          ▼           ▼           ▼
    ┌──────────┐ ┌──────────┐ ┌──────────┐
    │ context/ │ │ agents/  │ │ recipes/ │
    │ files    │ │clarifier │ │ guided-  │
    │          │ │          │ │ start    │
    └──────────┘ └──────────┘ └──────────┘
```

## Key Mechanisms

### 1. Readiness Checklist (Three Gates)

Before implementation, the assistant must verify it can answer:

| Gate | Question | Purpose |
|------|----------|---------|
| **Outcome** | What specific outcome will exist when done? | Prevents vague starts |
| **Verification** | How will we verify it works? | Ensures testability |
| **Scope** | What's NOT in scope? | Prevents scope creep |

If any gate fails → gather information before proceeding.

**Implementation**: `context/readiness-checklist.md` - loaded via behavior context.

### 2. Override Protocol (Hard Escape Hatch)

Users can bypass clarification, but must do so explicitly:

1. User says "just do your best" or similar
2. Assistant states assumptions and uncertainties
3. Assistant asks for explicit "proceed anyway"
4. Only after confirmation does work begin

This is deliberately "hard" - it requires acknowledgment of risk.

**Implementation**: `context/careful-instructions.md` - The Override Protocol section.

### 3. Clarifier Agent

A specialized agent for requirements gathering that:
- Asks focused questions (2-5 max)
- Returns structured requirements
- Never implements anything
- Explicitly hands off when done

**Delegation triggers**:
- User request is one vague sentence
- Can't answer ANY of the three gates
- Multiple reasonable interpretations exist

**Implementation**: `agents/clarifier.md`

### 4. Testing Discipline

Prevents the AI from claiming success without evidence:

| Forbidden | Required Instead |
|-----------|------------------|
| "This should work" | Run tests, show output |
| "I've verified this" | Demonstrate the behavior |
| "The bug is fixed" | Show before/after evidence |

When verification isn't possible, must provide explicit instructions for user to verify.

**Implementation**: `context/testing-discipline.md`

### 5. Planning Visibility (Todo Enforcement)

The behavior includes the `hooks-todo-reminder` hook which:
- Reminds the assistant to use todos
- Makes progress visible to users
- Enables session recovery

**Implementation**: `behaviors/careful-assistant.yaml` - hooks section.

### 6. Guided Start Recipe (Optional)

For users who want formal checkpoints:

```
Stage 1: clarify    → Approval gate
Stage 2: plan       → Approval gate  
Stage 3: build      → Approval gate
```

Each stage requires explicit user approval before proceeding.

**Implementation**: `recipes/guided-start.yaml`

## Configuration

### Default Behavior

With no additional configuration, the bundle:
- Loads all context files (instructions, checklist, testing discipline)
- Makes clarifier agent available for delegation
- Enables todo-reminder hook
- Does NOT require the recipe (it's opt-in)

### Customization Points

| What | How | File |
|------|-----|------|
| Adjust questioning threshold | Edit "When to Ask" table | `careful-instructions.md` |
| Change verification standards | Edit evidence requirements | `testing-discipline.md` |
| Modify clarifier questions | Edit question techniques | `agents/clarifier.md` |
| Adjust recipe stages | Edit stages/approval gates | `guided-start.yaml` |

## Dependencies

### Required
- `amplifier-foundation` - Provides base tools, agents, orchestrator

### Hooks Used
- `hooks-todo-reminder` - From foundation module registry

### Agents Delegated To
- `foundation:zen-architect` - Used in guided-start recipe for planning
- `foundation:modular-builder` - Used in guided-start recipe for implementation

## Testing Considerations

### Manual Testing

1. **Vague request handling**: Say "build me an app" - should ask questions
2. **Override flow**: Say "just figure it out" - should state assumptions, ask for confirmation
3. **Clear request handling**: Give specific request - should proceed with brief plan statement
4. **Verification behavior**: After implementation - should show evidence, not claims
5. **Recipe flow**: Run guided-start - should pause at each approval gate

### Edge Cases

- User gives clear request then adds vague follow-up
- User says "proceed anyway" without first triggering the override protocol
- User provides acceptance criteria that can't be automatically verified
- Session interruption mid-task (todo state should be recoverable)

## Future Enhancements

Potential improvements (not currently implemented):

1. **Adaptive questioning** - Reduce questions for users who consistently provide clear requests
2. **Verification automation** - Auto-detect testable assertions in user requests
3. **Progress persistence** - Save clarification state across sessions
4. **Team mode** - Require multiple approvals for guided-start stages

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-01-07 | Initial release |

## Related Documentation

- [Amplifier Foundation Bundle Guide](https://github.com/microsoft/amplifier-foundation/docs/BUNDLE_GUIDE.md)
- [Amplifier Recipe Schema](https://github.com/microsoft/amplifier-foundation/docs/recipes/RECIPE_SCHEMA.md)
- [Foundation Agents](https://github.com/microsoft/amplifier-foundation/agents/)
