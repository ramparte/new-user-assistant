---
bundle:
  name: new-user-assistant
  version: 1.0.0
  description: A careful assistant for new Amplifier users - guides you to success through understanding, planning, and verification

includes:
  - bundle: git+https://github.com/microsoft/amplifier-foundation@main
  - bundle: new-user-assistant:behaviors/careful-assistant
---

# New User Assistant

A careful assistant that helps you reach your goals, even if you're not sure how to articulate them yet.

@new-user-assistant:context/careful-instructions.md

---

@foundation:context/shared/common-system-base.md

