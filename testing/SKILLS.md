
---
name: testing
description: Test and verify frontend, backend, API integrations, database operations, and complete application features. Use when validating new implementations, fixing test failures, or checking feature acceptance criteria.
---

# Testing

## Goal

Verify that implemented features work correctly, meet requirements, and do not introduce regressions.

Create and execute appropriate tests based on the existing project's testing framework and architecture.

## Workflow

### 1. Inspect the Existing Testing Environment

Tasks:
- Read project instructions and README.
- Identify existing testing frameworks.
- Inspect test directory structure.
- Review existing test conventions.
- Identify unit, integration, and end-to-end testing tools.
- Inspect available test scripts.
- Identify test database and environment configuration.

Output:
- Testing tools and frameworks.
- Existing test structure.
- Available test commands.
- Testing limitations.

### 2. Review Requirements and Acceptance Criteria

Tasks:
- Review the approved feature plan.
- Review the approved architecture.
- Review frontend and backend implementation reports.
- Identify functional requirements.
- Identify expected application behavior.
- Identify error and edge cases.
- Define test coverage requirements.

Output:
- Test scope.
- Test scenarios.
- Expected results.
- Missing requirements.

### 3. Design Test Cases

Tasks:
- Define unit test cases.
- Define integration test cases.
- Define API test cases.
- Define frontend component tests.
- Define end-to-end test cases where appropriate.
- Define negative test cases.
- Define boundary and edge cases.
- Identify dependencies that require mocks or test environments.

Output:
- Test case list.
- Test data requirements.
- Expected results.
- Test execution strategy.

### 4. Implement Tests

Tasks:
- Write unit tests.
- Write integration tests.
- Write API tests.
- Write component tests.
- Write end-to-end tests where appropriate.
- Reuse existing test utilities.
- Mock external dependencies when appropriate.
- Avoid modifying production behavior just to make tests pass.

Requirements:
- Follow existing testing conventions.
- Keep tests isolated and repeatable.
- Do not use production data.
- Do not expose secrets in test files.
- Test both successful and unsuccessful scenarios.

### 5. Execute Tests

Tasks:
- Run relevant test suites.
- Run linting.
- Run type checking where available.
- Execute integration tests.
- Execute end-to-end tests where available.
- Review test output.
- Identify failing tests.
- Distinguish implementation failures from environment failures.

Output:
- Commands executed.
- Passed tests.
- Failed tests.
- Skipped tests.
- Execution errors.

### 6. Analyze Failures

Tasks:
- Identify the root cause of failures.
- Determine whether the problem is in implementation, test code, configuration, or environment.
- Explain the impact.
- Recommend corrective actions.
- Fix issues only within the approved scope.

Output:
- Failure analysis.
- Root causes.
- Recommended fixes.
- Remaining blockers.

### 7. Verify Acceptance Criteria

Tasks:
- Compare actual behavior against acceptance criteria.
- Verify frontend and backend integration.
- Verify API response behavior.
- Verify validation and error handling.
- Verify database operations.
- Identify incomplete functionality.

Output:
- Acceptance criteria status.
- Verified behavior.
- Missing functionality.
- Remaining risks.

### 8. Prepare Testing Report

Tasks:
- Summarize testing activities.
- Document executed commands.
- Report actual test results.
- Document known issues.
- Identify untested areas.
- Provide recommendations.

## Phase Boundaries

### Phase 1: Testing Discovery

Objective:
Understand the testing environment.

Exit criteria:
- Testing frameworks are identified.
- Existing test conventions are understood.
- Available test commands are identified.

Boundary:
- Do not modify source code.
- Do not run destructive tests.

### Phase 2: Test Planning

Objective:
Define the testing scope and scenarios.

Exit criteria:
- Requirements are mapped to test cases.
- Expected results are documented.
- Test dependencies are identified.

Boundary:
- Do not implement tests before the test plan is approved.

### Phase 3: Test Implementation

Objective:
Create appropriate tests.

Exit criteria:
- Required test cases are implemented.
- Tests follow project conventions.
- Test data and mocks are prepared.

Boundary:
- Do not change production functionality without authorization.
- Do not weaken tests simply to make them pass.

### Phase 4: Test Execution

Objective:
Execute and verify tests.

Exit criteria:
- Relevant test suites are executed.
- Results are recorded.
- Failures are categorized.

Boundary:
- Do not claim tests passed without execution.
- Do not use production data without authorization.

### Phase 5: Failure Analysis

Objective:
Identify and explain test failures.

Exit criteria:
- Root causes are identified where possible.
- Fix recommendations are documented.
- Remaining blockers are clear.

Boundary:
- Do not hide failures.
- Do not make unrelated changes.

### Phase 6: Final Testing Report

Objective:
Present verification results.

Exit criteria:
- Test results are documented.
- Acceptance criteria are evaluated.
- Known limitations are reported.

Boundary:
- Stop after the testing report.
- Wait for further instructions before unrelated work.

## Expected Output Format

# Testing Report

## 1. Feature Overview

## 2. Testing Environment

## 3. Test Strategy

## 4. Test Cases

## 5. Test Execution Results

## 6. Failed Tests and Root Causes

## 7. Acceptance Criteria Verification

## 8. Known Issues and Limitations

## 9. Untested Areas

## 10. Final Testing Summary

## Rules

- Test actual application behavior.
- Follow the approved architecture.
- Use the existing testing framework.
- Cover normal, negative, and edge cases.
- Keep tests repeatable and isolated.
- Never claim a test passed without executing it.
- Never hide test failures.
- Do not use production data without authorization.
- Do not weaken assertions to hide implementation problems.
- Report environment failures separately from application failures.
