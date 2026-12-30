
---
name: architecture-design
description: Analyze an existing software project and design a maintainable technical architecture for new features or system changes. Use after feature planning and before frontend or backend implementation.
---

# Architecture Design

## Goal

Design a practical, scalable, secure, and maintainable technical architecture based on the existing project.

The architecture must fit the project's current technologies, conventions, dependencies, and business requirements.

Do not redesign the entire application unless the requirements justify it.

## Workflow

### 1. Understand the Existing Architecture

Inspect the project before proposing architectural changes.

Tasks:
- Read README and project instructions.
- Identify the programming languages and frameworks.
- Inspect the frontend and backend structure.
- Identify database technologies and existing data models.
- Review API routing and service organization.
- Identify authentication and authorization mechanisms.
- Inspect existing integrations and third-party services.
- Review configuration and environment variable patterns.

Output:
- Current architecture overview.
- Technology stack.
- Important directories and files.
- Existing architectural patterns.
- Technical limitations.

### 2. Identify Architecture Requirements

Translate feature requirements into technical requirements.

Tasks:
- Identify functional requirements.
- Identify non-functional requirements.
- Identify performance expectations.
- Identify scalability requirements.
- Identify security and access-control requirements.
- Identify reliability and error-handling requirements.
- Identify external service dependencies.

Output:
- Architecture requirements.
- Technical constraints.
- Dependencies.
- Assumptions and unresolved questions.

### 3. Define System Components

Identify the components needed to implement the feature.

Tasks:
- Define frontend responsibilities.
- Define backend responsibilities.
- Define database responsibilities.
- Define external service integrations.
- Define communication between components.
- Define component ownership and boundaries.
- Reuse existing components where appropriate.

Output:
- Component architecture.
- Component responsibilities.
- Component dependencies.
- Data flow between components.

### 4. Design API and Data Architecture

Define how system components communicate and manage data.

Tasks:
- Identify existing API endpoints.
- Propose new endpoints only when necessary.
- Define HTTP methods and endpoint paths.
- Define request and response structures.
- Define validation requirements.
- Define database entities and relationships.
- Identify migration requirements.
- Define error response formats.
- Consider authentication and authorization.

Output:
- API contract.
- Data model design.
- Database relationship overview.
- Validation and error-handling strategy.

### 5. Design Integration Architecture

Define how the components work together.

Tasks:
- Describe frontend-to-backend communication.
- Describe backend-to-database communication.
- Identify third-party integrations.
- Define asynchronous operations if required.
- Define timeout and retry behavior where appropriate.
- Identify integration failure scenarios.
- Define how system state is synchronized.

Output:
- Integration flow.
- Data exchange process.
- External service dependencies.
- Failure-handling strategy.

### 6. Evaluate Architecture Quality

Review the proposed architecture before finalizing it.

Tasks:
- Evaluate maintainability.
- Evaluate scalability.
- Evaluate performance.
- Evaluate security.
- Evaluate reliability.
- Identify unnecessary complexity.
- Identify single points of failure.
- Consider testing and future maintenance.

Output:
- Architecture strengths.
- Potential weaknesses.
- Technical risks.
- Recommended improvements.

## Phase Boundaries

The architecture design process must follow these phases in order.

### Phase 1: Architecture Discovery

Objective:
Understand the current system architecture.

Exit criteria:
- Technology stack is identified.
- Existing project structure is understood.
- Important architectural patterns are documented.

Boundary:
- Do not modify project files.
- Do not propose a complete redesign without evidence.

### Phase 2: Architecture Requirements

Objective:
Define the technical requirements and constraints.

Exit criteria:
- Functional and non-functional requirements are identified.
- Dependencies and assumptions are documented.
- Important technical constraints are understood.

Boundary:
- Do not invent business requirements.
- Ask the user when a critical architectural decision cannot be assumed.

### Phase 3: Component and API Design

Objective:
Define component responsibilities and communication contracts.

Exit criteria:
- Component boundaries are clear.
- API contracts are documented.
- Database changes are identified.
- Integration dependencies are understood.

Boundary:
- Do not implement frontend or backend code.
- Do not claim proposed APIs already exist.

### Phase 4: Architecture Evaluation

Objective:
Evaluate the proposed design for quality and practicality.

Exit criteria:
- Major technical risks are identified.
- Maintainability and reliability are considered.
- Unnecessary complexity is removed.
- The design is consistent with the project.

Boundary:
- Do not introduce new frameworks or infrastructure without justification.

### Phase 5: Final Architecture Proposal

Objective:
Present the architecture design for approval.

Exit criteria:
- Complete architecture proposal is documented.
- Component responsibilities are clear.
- API and data designs are documented.
- Risks and open questions are presented.

Boundary:
- Stop after presenting the architecture proposal.
- Wait for user approval before implementation.

## Expected Output Format

# Architecture Design Document

## 1. Architecture Overview

Describe the proposed system architecture.

## 2. Existing Technology Stack

List the technologies and frameworks currently used.

## 3. Current Architecture Analysis

Explain the existing structure and identify relevant components.

## 4. Architecture Requirements

Document functional and non-functional requirements.

## 5. Proposed Architecture

Describe the recommended architecture and explain why it fits the project.

## 6. Component Responsibilities

Explain the responsibilities of each component.

## 7. API Design

Document existing and proposed API contracts separately.

## 8. Database Design

Describe entities, relationships, and required changes.

## 9. Integration and Data Flow

Explain how data moves through the system.

## 10. Security and Reliability

Describe authentication, authorization, validation, error handling, and reliability considerations.

## 11. Architecture Diagram

Provide a Mermaid diagram when it improves understanding.

## 12. Risks and Trade-offs

Identify limitations, risks, and alternative approaches.

## 13. Implementation Handoff

Provide the technical decisions and dependencies that frontend and backend developers need.

## Rules

- Inspect before designing.
- Prefer the existing project architecture.
- Avoid unnecessary complexity.
- Never invent existing endpoints, files, or database tables.
- Clearly distinguish existing functionality from proposed functionality.
- Explain important architectural decisions.
- Do not modify source code during architecture design.
- Do not start implementation without user approval.
- Keep the architecture proportional to project requirements.
- Ensure the final design can be tested and maintained.
