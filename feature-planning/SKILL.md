---
name: feature-planning
description: Plan a new feature or bug fix by inspecting the existing project, defining scope, and producing an actionable implementation plan. Use when the user asks to plan, design, or break down work before coding.
---

# Feature Planning

## Goal

Turn a feature request into a practical, project-specific plan
that a developer or another agent can implement and verify.

## Workflow

### 1. Inspect the project

- Read the README, project instructions, and dependency files.
- Identify the frontend, backend, database, and test tools.
- Find existing routes, components, services, and data models
  related to the request.
- Check for existing patterns to reuse.
- Cite relevant file paths and distinguish findings from assumptions.

### 2. Define the scope

- State the user goal and expected behavior.
- List what is in scope and out of scope.
- Identify missing requirements and dependencies.
- Ask a focused question if an answer is essential to the plan.
  Otherwise, state a reasonable assumption and continue.

### 3. Design the changes

- Frontend: pages, components, states, and API calls.
- Backend: routes, services, validation, and business logic.
- Database: models, migrations, and data changes if needed.
- Integration: request and response shapes, errors, and
  authentication requirements.
- Verify existing API contracts. Label new endpoints as proposals.

### 4. Break down the work

- Order tasks by dependency.
- Name the files to create or modify when known.
- Separate frontend and backend tasks after agreeing on the API.
- Identify tasks that can run in parallel.
- Include integration, testing, and documentation tasks.

### 5. Define verification

- Write measurable acceptance criteria.
- Include normal, error, and edge cases.
- Identify relevant unit, integration, and end-to-end tests.
- Note commands to run if they are available in the project.

## Output format

# Feature Implementation Plan

## Objective
## Current Project Findings
## Scope
### In scope
### Out of scope
## Proposed Technical Design
## Files to Create or Modify
## Ordered Implementation Tasks
## Testing Plan
## Acceptance Criteria
## Risks, Dependencies, and Open Questions

## Rules

- Do not edit files or implement the feature during planning.
- Do not invent existing files, endpoints, or test results.
- Prefer the project's existing architecture and dependencies.
- Keep the plan proportional to the size of the feature.
- Present the plan for approval before implementation.
