# GBRO Collage B-Roll - Agent Rules & Instructions

## Project Overview
Turn a ~5s voiceover line into a premium editorial paper-collage still and a copy-ready Gemini Omni Flash first/last-frame animation prompt.

- **Workflow**: 3-Gate Approval (`Gate 1: Metaphor Approval` ➡️ `Gate 2: Still Collage Approval` ➡️ `Gate 3: Omni Prompt Delivery`).
- **Instructions & Skill**: See `SKILL.md`.

## 🧠 Project State & Continuity Protocol
1. **At Session Start**: When a new conversation begins or when the user asks for status, the agent **MUST read [`PROJECT_STATUS.md`](./PROJECT_STATUS.md)** to understand the current milestone, what was last completed, and what is next in the pending queue.
2. **At Task Completion**: Before ending any turn that completes a collage plan, prompt generation, or asset creation, the agent **MUST update [`PROJECT_STATUS.md`](./PROJECT_STATUS.md)** with the current date/time, summary of changes, and the refreshed list of next steps.
