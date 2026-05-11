# Project Instructions

## Project Context

- This repository is a TypeScript boilerplate project.
- Prefer simple, maintainable setup choices that are useful for starting new TypeScript projects.
- Keep project structure, tooling, and scripts easy to understand for future reuse.

## Coding Style

- Prefer arrow functions.
- Use TypeScript-first patterns and keep types explicit when they improve readability or safety.
- Avoid unnecessary abstractions in setup code.
- Keep formatting and naming consistent with the existing project style.

## Working With `.agents/`

- Use `.agents/plans/` for implementation plans, task breakdowns, and setup notes.
- Use `.agents/decisions/` for important project decisions.
- When working on a task, check relevant files under `.agents/decisions/` if their file names match or appear related to the task.
- If a task introduces a meaningful decision, add or update a decision document under `.agents/decisions/`.

## Decision Records

Decision files should be concise and named so they are easy to find later.

Recommended file name format:

```text
.agents/decisions/short-topic.md
```

Recommended content:

```markdown
# Short Decision Title

## Context

What problem or tradeoff led to this decision.

## Decision

What was chosen.

## Rationale

Why this choice is appropriate for this project.

## Consequences

Expected benefits, tradeoffs, or follow-up work.
```
