# User Requirements

The buma system is designed to automate GitHub issue triage by identifying, categorizing, prioritizing, and assigning bug reports.

## Functional Requirements

- The system shall automatically receive newly created GitHub issues via webhook integration.
- The system shall validate webhook signatures to ensure secure communication.
- The system shall determine whether a new issue qualifies as a bug using predefined eligibility rules.
- The system shall store an immutable snapshot of the issue at intake time.
- The system shall categorize eligible bug issues into predefined categories.
- The system shall assign a priority level (High, Medium, Low) to each bug issue.
- The system shall match issues to developers based on skills and workload.
- The system shall maintain an audit log of all triage decisions.
- The system shall provide a dashboard for triage visibility and workload monitoring.

## Non-Functional Requirements
#### Security
- Webhook requests must be validated using signature verification.
- Secrets must be securely stored and not hardcoded.

#### Reliability
- The system must handle duplicate webhook events safely (idempotent processing).
- Audit records must persist without data loss.

#### Performance
- Triage processing should complete within a few seconds of issue creation.

#### Scalability
- The system should support multiple repositories.

#### Maintainability
- Modular architecture with separation of concerns.
- CI pipeline enforcing tests and code quality checks.
