## **Sprint 1 – Foundations**

### **Goal:**
Establish secure and reliable infrastructure for automated triage.

### **Stories Delivered**
* GitHub App setup and repository installation
* Webhook endpoint implementation
* Webhook signature validation
* Idempotent delivery handling
* Redis queue integration
* PostgreSQL schema design (WebhookDelivery, IssueSnapshot, TriageDecision)
* Worker skeleton implementation (queue consumer with logging)

### **Outcome:**
A stable event-driven foundation that securely receives GitHub issue events, validates them, stores delivery records, and publishes them to a queue for asynchronous processing. The system is fully prepared for triage logic implementation in the next sprint.

## **Sprint 2 – Core Triage Logic**

### **Goal:**
Implement automated rule-based issue classification.

### **Planned Stories**
* Identify eligible bug issues
* Automatically categorize bug issues
* Assign priority to bug issues
* Persist triage decisions to audit log
* Apply GitHub updates (labels/comments if included in M2 scope)

### **Outcome:**
A working backend triage engine that processes incoming issues and produces categorized and prioritized decisions stored in the audit log.

## **Sprint 3 – Assignment & Dashboard**
### **Goal:**
Enable intelligent routing and system visibility.

### **Planned Stories**
* Skill-based developer matching
* Workload capacity evaluation
* Workload visualization
* Triage history view
* Configuration panel for triage rules

### **Outcome:**
The team worked on backend improvements, API development, and testing. Start web dashboard providing transparency into triage decisions and workload distribution, along with automated issue assignment.

## **Sprint 4 – Hardening & Demo Readiness**

### **Goal:**
Stabilize the system and prepare for final demonstration.

### **Planned Stories**
* Triage history view
* Skill-based developer matching
* Workload capacity evaluation
* Workload visualization
* End-to-end demo script
* Error handling improvements
* Reliability hardening (retry validation, DLQ checks)
* Documentation finalization

### **Outcome:**
A fully working system where GitHub issues are automatically processed, categorized, prioritized, and displayed in the dashboard for review. A polished, reliable, and demo-ready automated triage system with measurable performance and clear documentation.