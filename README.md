# Soha Playground: Onboarding Implementation Prompts

This repository contains a structured set of implementation prompts for building a Slack bot onboarding flow using **Claude Code** (or similar AI coding assistants).

## What is this?
This is a "recipe" for implementing a complex, multi-stage onboarding sequence in a Slack application. It includes logic for:
- Greeting new users.
- Collecting user preferences (name, log-off time, work patterns, voice/tone, and language).
- Routing users to different "capability" flows (daily planning, coaching, etc.).
- Integrating with Mongoose schemas and Slack action handlers.

## How to use this
The implementation is broken down into **5 sequential prompts** found in `onboarding-claude-code-prompts.md`.

1. **Step-by-Step Execution**: Paste the prompts into your AI coding assistant (like Claude Code) **one at a time**.
2. **Verify Each Step**: Ensure each prompt's changes are correctly implemented and verified before moving to the next.
3. **Follow the Order**:
   - **Prompt 1**: Analysis/Read phase.
   - **Prompt 2**: Module creation (`onboarding.js`).
   - **Prompts 3 & 4**: Wiring the logic into existing handlers.
   - **Prompt 5**: Schema updates and final testing.

## Finding the repository
You can find this repository on GitHub at:
[https://github.com/soha-wysa/sohaplayground](https://github.com/soha-wysa/sohaplayground)

### How to clone
```bash
git clone https://github.com/soha-wysa/sohaplayground.git
```
