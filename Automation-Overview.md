# Automation Overview

### Architecture Summary

The system consists of containerized services:

- Ingest API – Handles GitHub webhooks and queues events
- Triage Worker – Processes events and applies assignment logic
- Dashboard – Web interface for configuration and monitoring
- PostgreSQL – Persistent storage
- Queue (Redis/RabbitMQ) – Connects API and Worker

### CI/CD Pipeline

The project follows an automated workflow:

- Developers work inside a standardized devcontainer.
- Pull Requests trigger CI (lint → codegen → tests).
- Merging to main triggers CD deployment to the staging Kubernetes namespace (buma).
- Deployment uses commit-SHA image tags and runs smoke tests.

**CI ensures code quality and test coverage.**  
**CD ensures staging always reflects the latest successful merge.**

### Kubernetes & Deployment

- Manifests managed using Kustomize (base + staging overlay).
- Deployment runs on a homelab Kubernetes cluster.
- CD uses a namespace-scoped deployer identity with least privilege.
- Secrets are stored securely (GitHub Secrets & Kubernetes Secrets).

### Staging Environment

- Single namespace (buma)
- Minimal replicas/resources
- Internal (LAN-only) access
- Used to validate deployability and baseline health before production