Welcome to the SSW695-Group2 wiki!
# Project Overview
buma is a GitHub first responder that automatically triages new bug issues. When a new bug report is created, buma classifies the issue, assigns a priority, and routes it to the most suitable developer based on skills and workload.

buma also posts an explanation comment describing its triage decision and maintains a detailed audit log to support transparency, analytics, and continuous improvement.
### Project vision
The vision of buma is to reduce manual bug triage effort while improving the speed, consistency, and fairness of issue routing. By automating the initial triage step in a transparent and explainable way, buma helps development teams respond to bugs faster and distribute work more evenly.
### Project Scope
- Epic 1: Intake + reliability (webhooks, security, idempotency, retries)
- Epic 2: Bug eligibility + issue snapshot (what we process and what we store)
- Epic 3: Category + priority (rules-first baseline)
- Epic 4: Assignment (skills + capacity + tie-break rules)
- Epic 5: GitHub actions + audit trail (labels, assignee, explanation, logging)
- Epic 6: Dashboard (config + triage history + workload view)
- Epic 7: Demo hardening (tests, replay, “happy path” script)

completed this semester >>
## Roles
- Project Lead: Emmanuel
- Project Manager: Luis
- Architect / Tech lead: Akshay
- Developers: Akshay
- DevOps / Automation: Emmanuel
- Test Engineer: Carlos
- UX Designer: Zeel
- Requirements Engineer: Zeel
## Project Risks
- GitHub API rate limits may restrict testing and automation
- Incorrect rule configuration could lead to misassignment
- Integration complexity with GitHub webhooks and permissions
- Limited semester timeline may constrain feature depth

## Assumptions
- Bug reports contain sufficient descriptive information
- Team members have clearly defined skill areas
- GitHub webhook events are reliably delivered
- Manual overrides may be required for edge cases

## [Project Board](https://github.com/orgs/SE4AIResearch/projects/5)
## Major Features
## Prototypes