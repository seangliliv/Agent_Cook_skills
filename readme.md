# Full-Stack AI Skills

A reusable collection of AI agent skills for planning, building, testing, and reviewing full-stack features.

The skills are designed to work across projects. Each skill lives in its own `SKILL.md` file and describes when to use it, what steps to follow, and what output to produce.



## Available skills

| Skill | Purpose |
| --- | --- |
| [feature-planning](skills/feature-planning/SKILL.md) | Inspect an existing project and produce an implementation plan before changing code. |

## How to use

Make the skill available to your AI agent using its supported skill installation method, or open `skills/feature-planning/SKILL.md` and ask the agent to follow it.

Example prompt:

> Use the feature-planning skill to plan a Bakong KHQR payment page for my bookshop. Inspect the existing frontend and backend, verify the API contract, and propose implementation tasks. Do not modify files.

The agent should return a plan covering scope, technical design, affected files, ordered tasks, tests, and acceptance criteria.

## Planned skills

- `architecture-design` — Define component boundaries and integration contracts.
- `frontend-development` — Build React and Next.js pages and components.
- `backend-development` — Implement APIs and business logic.
- `testing` — Verify behavior with appropriate tests.
- `code-review` — Review changes for correctness and maintainability.

## Development principles

- Inspect the existing project before proposing changes.
- Reuse established patterns and dependencies.
- Distinguish verified facts from assumptions.
- Agree on API contracts before parallel frontend and backend work.
- Keep planning separate from implementation.
- Verify changes and report what was tested.

## Project status

Version 1 is in progress. The first skill is `feature-planning`; the remaining skills and agent-specific plugin packaging are planned.
Version 2 process with architecture design 
