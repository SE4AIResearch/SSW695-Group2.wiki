## Architecture

This section contains early prototypes used to validate the structure
and workflow of the buma system before full implementation.

## Level - 1 Context Diagram of the buma system
This diagram presents the system at the highest level of abstraction. The Intelligent Bug Triaging System is shown as a single black-box system interacting with external actors and platforms. GitHub is the primary external system that sends issue events and receives automated triage updates. Team leads interact with the system through the dashboard for configuration and analytics, while developers experience the system’s output directly in GitHub via labels, assignments, and explanation comments. This level focuses only on system boundaries and external relationships.

![C4 Context Diagram](./images/L1_SystemContex-buma(MVP)-System%20Context(C4%20L1).png)

## Level - 2 Container Diagram of the buma system
The Container Diagram decomposes the system into its major deployable units. The Webhook Ingest / API Gateway handles inbound HTTP traffic, validates requests, and manages authentication and idempotency. A Redis queue decouples intake from processing to improve reliability and scalability. The Triage Worker performs eligibility checks, categorization, priority assignment, and GitHub patch operations. PostgreSQL stores configuration data, issue snapshots, and the auditable decision log. The Web Dashboard provides configuration and analytics through authenticated API access. This level highlights technology choices and container-level responsibilities.

![C4 Container Diagram](./images/L2_ContainerDiagram-buma__MVP___P0____Container_Diagram__C4_L2_.png)

## Level - 3 Component Diagram of the buma system
### Component Diagram (Webhook Ingest / API Gateway)
This diagram shows the internal structure of the Webhook Ingest container. The gateway validates webhook signatures, performs schema validation, enforces idempotency using delivery IDs, normalizes events into a stable internal format, and publishes them to the queue. It also handles dashboard API routes with OAuth authentication and authorization checks. Cross-cutting concerns such as rate limiting, structured logging, and standardized error handling are implemented at this layer.

![C4 Component Diagram](./images/C1_WebhookIngest_APIGateway-Component.png)

### Component Diagram (Triage Worker / ML Backend)
This diagram illustrates the internal logic of the Triage Worker. The worker consumes events from the queue, loads configuration data, applies eligibility filters, performs rule-based (and optional ML-based) classification, selects an assignee, persists IssueSnapshot and TriageDecision records, and applies GitHub patch operations. It also manages retries and dead-letter handling for failed tasks. This level demonstrates orchestration of the core triage workflow.

![C4 Component Diagram](./images/C2_TriageWorker_MLBackend-Component.png)

### Web Dashboard Components
The Web Dashboard provides configuration management and visibility into triage results. It includes pages for repository configuration, developer profiles, decision history, and workload distribution. Authentication is handled through GitHub OAuth 2.0, and all data mutations are processed through the API Gateway to maintain centralized security and validation.

![C4 Component Diagram](./images/C2_TriageWorker_MLBackend-Component.png)

## Code Level - 4 / Data Contracts Diagram
This diagram represents the internal data contracts and transformations across the system. Webhook payloads are normalized into a stable internal NormalizedEvent format, which is then processed into an IssueSnapshot and a persisted TriageDecision record. These contracts ensure loose coupling between services and provide a clear, auditable decision trail. The sequence and activity diagrams further illustrate the step-by-step processing and interaction between components.

![C4 Code Diagram](./images/D1_DataContracts.png)