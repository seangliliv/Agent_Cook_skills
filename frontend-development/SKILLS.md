
---
name: frontend-development
description: Implement frontend features using the approved feature plan and architecture design. Use when building or modifying frontend pages, components, forms, state management, API integration, and user interfaces in an existing project.
---

# Frontend Development

## Goal

Implement high-quality, responsive, accessible, maintainable frontend features that follow the existing project's architecture, coding conventions, and design system.

The implementation must satisfy the approved requirements and integrate correctly with the backend API.

## Workflow

### 1. Inspect the Existing Frontend

Understand the current frontend before making changes.

Tasks:
- Read README and project instructions.
- Identify the frontend framework and version.
- Inspect the existing directory structure.
- Identify routing and navigation patterns.
- Review existing components and layouts.
- Inspect styling and design system conventions.
- Identify state management solutions.
- Review API clients and data-fetching patterns.
- Identify existing authentication and authorization handling.
- Inspect package.json and available dependencies.

Output:
- Frontend technology stack.
- Relevant existing components and files.
- Existing coding and styling conventions.
- Dependencies that can be reused.
- Potential implementation constraints.

### 2. Review Approved Requirements and Architecture

Use the approved feature plan and architecture design as the implementation specification.

Tasks:
- Understand the feature objective.
- Review functional requirements.
- Review UI and UX requirements.
- Identify frontend responsibilities.
- Review API contracts.
- Identify backend dependencies.
- Review acceptance criteria.
- Identify unresolved design decisions.

Output:
- Frontend implementation scope.
- Required pages and components.
- Required API integrations.
- Dependencies and assumptions.

### 3. Design the Frontend Structure

Define the frontend implementation before coding.

Tasks:
- Identify pages and routes.
- Define reusable components.
- Define component responsibilities.
- Define layouts and navigation.
- Define state management.
- Define API service organization.
- Define form validation.
- Define loading and error states.
- Define responsive behavior.

Output:
- Frontend component structure.
- Page and route structure.
- Component dependencies.
- State management approach.
- API integration approach.

### 4. Implement Frontend Components

Implement the approved frontend design.

Tasks:
- Create or modify pages.
- Build reusable components.
- Implement forms and validation.
- Implement navigation.
- Implement user interactions.
- Integrate the existing design system.
- Follow project naming conventions.
- Reuse existing dependencies.
- Avoid unnecessary duplication.

Requirements:
- Keep components maintainable.
- Separate business logic from presentation where appropriate.
- Use appropriate TypeScript types when the project uses TypeScript.
- Avoid unnecessary component complexity.
- Do not introduce a new UI framework without justification.

### 5. Integrate Backend APIs

Connect frontend functionality to the backend.

Tasks:
- Use the approved API contract.
- Implement API requests using the project's existing approach.
- Handle request and response data.
- Handle authentication when required.
- Implement loading states.
- Handle API errors.
- Handle network failures.
- Handle timeout and retry behavior where appropriate.
- Avoid exposing secret credentials in frontend code.

Requirements:
- Do not invent backend endpoints.
- Do not assume an API is available without verification.
- Do not expose private API keys or secrets.
- Keep API configuration in the project's established environment configuration.
- Follow the existing error-handling conventions.

### 6. Implement UI States and Responsiveness

Ensure the interface handles different application states.

Tasks:
- Implement loading states.
- Implement empty states.
- Implement success states.
- Implement error states.
- Implement disabled states.
- Implement responsive layouts.
- Verify mobile, tablet, and desktop behavior.
- Check keyboard accessibility.
- Provide appropriate labels and accessible controls.

### 7. Test and Verify Frontend

Verify the implementation before handing it off.

Tasks:
- Run linting.
- Run type checking if available.
- Run existing unit tests.
- Add component tests where appropriate.
- Test user interactions.
- Test form validation.
- Test API integration.
- Test loading and error behavior.
- Verify responsive layouts.
- Check browser console errors.

Output:
- Commands executed.
- Test results.
- Known issues.
- Remaining work.

### 8. Prepare Implementation Handoff

Document the completed frontend work.

Tasks:
- Summarize implemented features.
- List files created or modified.
- Explain API integration.
- Document configuration requirements.
- Identify backend dependencies.
- Document tests and results.
- Identify remaining integration work.

Output:
- Implementation summary.
- Modified files.
- Testing results.
- Backend integration status.
- Remaining issues.

## Phase Boundaries

Follow these phases in order.

### Phase 1: Frontend Discovery

Objective:
Understand the existing frontend architecture.

Exit criteria:
- Framework and dependencies are identified.
- Relevant components and routes are identified.
- Existing coding conventions are understood.

Boundary:
- Do not modify files.
- Do not start implementation.

### Phase 2: Requirement and Architecture Review

Objective:
Understand the approved feature requirements and technical design.

Exit criteria:
- Frontend responsibilities are clear.
- UI requirements are understood.
- API contracts are available or missing details are documented.
- Dependencies are identified.

Boundary:
- Do not change approved architecture without explaining why.
- Request clarification for critical missing requirements.

### Phase 3: Frontend Design

Objective:
Prepare the component and page implementation structure.

Exit criteria:
- Pages and components are identified.
- State management is defined.
- API integration approach is documented.
- Implementation tasks are clear.

Boundary:
- Do not start coding until the user approves the frontend implementation plan.

### Phase 4: Frontend Implementation

Objective:
Build the approved frontend functionality.

Exit criteria:
- Required pages and components are implemented.
- UI states are handled.
- API integration follows the agreed contract.
- Implementation follows project conventions.

Boundary:
- Do not modify unrelated application functionality.
- Do not silently change API contracts.
- Do not claim incomplete features are implemented.

### Phase 5: Testing and Verification

Objective:
Verify frontend correctness and quality.

Exit criteria:
- Relevant checks and tests are executed.
- Failures are documented.
- Known limitations are reported.
- Acceptance criteria are evaluated.

Boundary:
- Do not claim a test passed unless it was actually executed successfully.
- Do not hide errors or warnings.

### Phase 6: Final Handoff

Objective:
Present the completed frontend implementation.

Exit criteria:
- Implementation summary is available.
- Modified files are documented.
- Testing results are reported.
- Backend integration dependencies are identified.

Boundary:
- Stop after the implementation report.
- Wait for further instructions before starting unrelated features.

## Expected Output Format

# Frontend Implementation Report

## 1. Feature Overview

Describe the frontend feature being implemented.

## 2. Existing Frontend Analysis

Describe the current framework, structure, and conventions.

## 3. Frontend Design

Describe pages, routes, components, and state management.

## 4. Implementation Details

Explain the components and functionality implemented.

## 5. API Integration

Document the API endpoints used and their integration status.

## 6. UI and UX

Describe responsive behavior, accessibility, and UI states.

## 7. Files Created or Modified

List the affected files and explain their responsibilities.

## 8. Testing and Verification

Document commands, test results, and known issues.

## 9. Remaining Work

Identify incomplete features and backend dependencies.

## 10. Final Summary

Summarize the implementation and its readiness.

## Rules

- Inspect the existing project before coding.
- Follow the approved architecture.
- Follow existing project conventions.
- Reuse existing components and dependencies.
- Prioritize maintainability and accessibility.
- Use responsive design.
- Handle loading, empty, success, and error states.
- Never expose secrets in frontend code.
- Never invent API endpoints or response structures.
- Do not modify unrelated files.
- Run relevant tests and report actual results.
- Explain important implementation decisions.
- Do not proceed beyond the approved scope.
