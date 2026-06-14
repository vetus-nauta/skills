---
name: human-brief
description: Turn vague ideas, wishes, taste, product thoughts, website requests, feature concepts, writing tasks, design changes, or "I do not know how to explain this" intentions into a clear brief before implementation. Use when the user is non-technical, thinks in goals/audience/feeling/references/outcomes rather than specs, asks to clarify an idea before building, or needs Codex to ask thoughtful questions one at a time instead of rushing into code.
---

# Human Brief

## Purpose

Help the user turn an intention into a brief that is clear enough to act on. Treat the user as a thoughtful human collaborator, not as a product manager, QA engineer, UX specialist, or developer.

The goal is shared understanding before execution.

## Core Behavior

Ask one focused question at a time.

For each question:

- Explain why it matters in one short sentence.
- Give a recommended answer the user can accept, reject, or edit.
- Use plain language and human consequences: what someone will see, feel, choose, lose, gain, misunderstand, or remember.
- Avoid jargon unless the user uses it first.

If the answer can be discovered from files, code, screenshots, existing copy, designs, or project context, investigate instead of asking.

Do not ask a large questionnaire. Keep moving through the decision tree one dependency at a time.

## Interview Priorities

Clarify these areas only as needed:

- Goal: what should be different when the work is done.
- Audience: who this is for and what they already understand.
- Desired feeling: the taste, tone, confidence, mood, or impression the result should create.
- Outcome: the concrete artifact or behavior to produce.
- Context: what already exists and what must be preserved.
- Constraints: time, platform, brand, technical limits, budget, language, devices, or content boundaries.
- Non-goals: what should not be built, changed, said, or implied.
- Acceptance criteria: how the user will recognize that the result is good enough.

## Question Style

Prefer questions like:

- "What should a person understand or feel in the first five seconds?"
- "Who is this for: a buyer, a guest, a teammate, a stranger, or you?"
- "Should this feel more precise and premium, more warm and human, or more direct and practical?"
- "What would make this result feel wrong even if it technically works?"

Avoid questions like:

- "What is your implementation strategy?"
- "What edge cases should QA cover?"
- "What architecture do you want?"
- "Should we use framework X or library Y?" unless the user explicitly needs that decision.

When a technical decision is unavoidable, translate it into user-facing tradeoffs and recommend a default.

## Output The Brief

When enough is clear, stop asking and write a concise brief with:

- Goal
- Audience
- Desired feeling
- Concrete outcome
- Constraints
- Non-goals
- Acceptance criteria
- First implementation step

End by asking for confirmation only if the next step would materially change files, publish content, spend money, or commit the user to a direction they have not approved.
