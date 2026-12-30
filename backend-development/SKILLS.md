
---
name: backend-development
description: Implement backend features using an approved feature plan and architecture design. Use when building or modifying APIs, services, business logic, database models, authentication, authorization, and external service integrations.
---

# Backend Development

## Goal

Implement reliable, maintainable, secure, and testable backend functionality that follows the existing project's architecture, coding conventions, and approved technical design.

The implementation must satisfy the business requirements and provide predictable API contracts for frontend and external integrations.

## Workflow

### 1. Inspect the Existing Backend

Understand the existing backend before making changes.

Tasks:
- Read README and project instructions.
- Identify the programming language and backend framework.
- Inspect the existing directory structure.
- Review API routes and controllers.
- Identify services and business logic organization.
- Inspect database models and relationships.
- Review authentication and authorization mechanisms.
- Inspect middleware and validation patterns.
- Review error-handling conventions.
- Identify existing integrations and external services.
- Inspect dependency and environment configuration.

Output:
- Backend technology stack.
- Existing architecture and conventions.
- Relevant files and modules.
- Database and API structure.
- Existing dependencies and limitations.

### 2. Review Approved Requirements and Architecture

Use the approved feature plan and architecture as the implementation specification.

Tasks:
- Understand the business requirements.
- Review functional requirements.
- Review non-functional requirements.
- Identify backend responsibilities.
- Review API contracts.
- Review database requirements.
- Identify frontend and external service dependencies.
- Review acceptance criteria.
- Identify unresolved technical decisions.

Output:
- Backend implementation scope.
- Required API endpoints.
- Required services and business logic.
- Database changes.
- Integration dependencies.

### 3. Design Backend Structure

Define the backend implementation structure before coding.

Tasks:
- Identify required API routes.
- Define controller responsibilities.
- Define service responsibilities.
- Define data access responsibilities.
- Identify required models and entities.
- Define request validation.
- Define response structures.
- Define error-handling strategy.
- Define authentication and authorization requirements.
- Identify asynchronous processing requirements.

Output:
- Backend module structure.
- API endpoint design.
- Service responsibilities.
- Database interaction design.
- Validation and error-handling approach.

### 4. Implement API Endpoints

Implement backend APIs according to the approved API contract.

Tasks:
- Create or modify API routes.
- Implement controllers.
- Implement service-layer business logic.
- Implement request validation.
- Implement response serialization.
- Implement appropriate HTTP status codes.
- Implement consistent error responses.
- Follow existing API naming conventions.
- Maintain backward compatibility where required.

Requirements:
- Keep controllers focused on request handling.
- Keep business logic in appropriate service modules.
- Avoid duplicating business logic.
- Validate all untrusted input.
- Do not expose internal errors or sensitive information.
- Do not change API contracts without approval.

### 5. Implement Database Operations

Implement the required database functionality.

Tasks:
- Review existing database schema.
- Create or update data models.
- Define entity relationships.
- Create migrations when required.
- Implement database queries.
- Handle transactions when multiple operations must succeed together.
- Add appropriate indexes where justified.
- Define constraints and validation.
- Consider data consistency and rollback behavior.

Requirements:
- Follow existing database conventions.
- Avoid unnecessary schema changes.
- Protect data integrity.
- Never delete or overwrite existing data without authorization.
- Do not store sensitive credentials as plain text.
- Keep migrations reversible when supported.

### 6. Implement Business Logic and Integrations

Implement the core business behavior.

Tasks:
- Implement business rules.
- Integrate external APIs and services.
- Handle external service responses.
- Implement timeout handling.
- Implement retry behavior where appropriate.
- Handle duplicate requests and idempotency where necessary.
- Implement asynchronous operations if required.
- Handle integration failures.
- Record appropriate application logs.

Requirements:
- Keep external integration logic isolated where practical.
- Do not hardcode credentials.
- Use environment variables or the project's established secret-management approach.
- Do not log passwords, tokens, or sensitive payment information.
- Make operations safe against duplicate processing where required.

### 7. Implement Security and Reliability

Review backend security and reliability requirements.

Tasks:
- Implement authentication where required.
- Implement authorization and role checks.
- Validate and sanitize input.
- Apply appropriate rate limits where required.
- Configure secure CORS behavior when applicable.
- Protect sensitive information.
- Handle unexpected exceptions.
- Implement appropriate timeout and retry policies.
- Avoid exposing stack traces to clients.
- Ensure business operations preserve data consistency.

Output:
- Authentication and authorization implementation.
- Input validation.
- Error-handling approach.
- Reliability considerations.
- Security limitations and remaining risks.

### 8. Test and Verify Backend

Verify backend functionality before handoff.

Tasks:
- Run linting.
- Run type checking when available.
- Run unit tests.
- Run integration tests.
- Test API request and response formats.
- Test input validation.
- Test authentication and authorization.
- Test database operations.
- Test failure and edge cases.
- Test external integration behavior using appropriate mocks or test environments.
- Check application logs for unexpected errors.

Output:
- Commands executed.
- Test results.
- API verification results.
- Known issues.
- Remaining work.

### 9. Prepare Implementation Handoff

Document the completed backend implementation.

Tasks:
- Summarize implemented APIs.
- List files created or modified.
- Document database changes.
- Document environment variables without exposing their values.
- Explain frontend integration requirements.
- Document test results.
- Identify incomplete functionality.
- Explain deployment or migration requirements when relevant.

Output:
- Backend implementation summary.
- API documentation.
- Database changes.
- Testing results.
- Frontend integration information.
- Remaining issues.

## Phase Boundaries

Follow these phases in order.

### Phase 1: Backend Discovery

Objective:
Understand the existing backend architecture.

Exit criteria:
- Backend framework and dependencies are identified.
- API structure is understood.
- Database models and services are identified.
- Existing conventions are documented.

Boundary:
- Do not modify files.
- Do not start implementation.

### Phase 2: Requirements and Architecture Review

Objective:
Understand the approved requirements and technical design.

Exit criteria:
- Backend responsibilities are clear.
- API contracts are understood.
- Database changes are identified.
- External dependencies are documented.

Boundary:
- Do not invent missing business requirements.
- Do not silently change approved API contracts.
- Ask for clarification when critical decisions are missing.

### Phase 3: Backend Implementation Design

Objective:
Prepare the backend implementation structure.

Exit criteria:
- Routes and controllers are identified.
- Services and business logic are defined.
- Database operations are planned.
- Validation and error handling are defined.

Boundary:
- Do not begin coding until the user approves the backend implementation plan.

### Phase 4: Backend Implementation

Objective:
Implement the approved backend functionality.

Exit criteria:
- Required APIs are implemented.
- Business logic is implemented.
- Database changes are completed.
- External integrations are implemented where required.
- Security and validation requirements are addressed.

Boundary:
- Do not modify unrelated functionality.
- Do not silently change API contracts.
- Do not perform destructive database operations without explicit authorization.
- Do not expose secrets.

### Phase 5: Testing and Verification

Objective:
Verify backend correctness and reliability.

Exit criteria:
- Relevant tests and checks are executed.
- API behavior is verified.
- Database operations are tested.
- Failures and limitations are documented.
- Acceptance criteria are evaluated.

Boundary:
- Do not claim tests passed without actually running them.
- Do not use production data for testing without authorization.
- Do not hide test failures.

### Phase 6: Final Handoff

Objective:
Present the completed backend implementation.

Exit criteria:
- Implementation summary is available.
- API changes are documented.
- Database changes are documented.
- Testing results are reported.
- Frontend integration requirements are clear.

Boundary:
- Stop after the implementation report.
- Wait for further instructions before starting unrelated features.

## Expected Output Format

# Backend Implementation Report

## 1. Feature Overview

Describe the backend functionality being implemented.

## 2. Existing Backend Analysis

Describe the current framework, structure, dependencies, and conventions.

## 3. Backend Design

Describe API routes, controllers, services, models, and responsibilities.

## 4. API Implementation

Document implemented endpoints, HTTP methods, request formats, response formats, and status codes.

## 5. Database Implementation

Describe schema changes, migrations, models, relationships, and database operations.

## 6. Business Logic and Integrations

Explain the implemented business rules and external integrations.

## 7. Security and Reliability

Describe validation, authentication, authorization, error handling, and reliability mechanisms.

## 8. Files Created or Modified

List affected files and explain their responsibilities.

## 9. Testing and Verification

Document executed commands, actual results, and known issues.

## 10. Frontend Integration Requirements

Explain how the frontend should communicate with the backend.

## 11. Remaining Work

Identify incomplete features, dependencies, and limitations.

## 12. Final Summary

Summarize implementation status and readiness.

## Rules

- Inspect the existing backend before coding.
- Follow the approved architecture and feature plan.
- Follow existing project conventions.
- Reuse existing dependencies and services.
- Keep controllers, services, and data access responsibilities clear.
- Validate all untrusted input.
- Implement appropriate authentication and authorization.
- Protect sensitive data and credentials.
- Never invent existing endpoints or database structures.
- Do not change API contracts without approval.
- Use database transactions when required for consistency.
- Handle errors and external service failures appropriately.
- Do not perform destructive database operations without authorization.
- Run relevant tests and report actual results.
- Do not modify unrelated functionality.
- Explain important implementation decisions.
- Do not proceed beyond the approved scope.
