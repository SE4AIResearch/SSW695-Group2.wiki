# Prototypes

This section presents early UI prototypes developed to validate the core workflow of buma — the Intelligent Bug Triaging & Assignment System. These prototypes demonstrate how users interact with authentication, configuration, and triage visibility features defined in the MVP scope.

The prototypes focus only on P0 features: secure authentication, configuration management, triage history visibility, and workload distribution.

## 1. Prototypes – Authentication Module

The Authentication Module enables secure access to the dashboard using GitHub OAuth 2.0 (as defined in the architecture section). The goal of this prototype was to validate secure login flow and basic session handling before backend integration.

## Login Page(OAuth Entry)
This page initiates authentication using GitHub OAuth.

### Main Components:
* Login with GitHub button
* Redirect to GitHub Authorization
* Session creation on successful login
* Error handling message (invalid/expired session)
![Login Page](./images/Login_Page.png)

### Purpose:
To ensure only authorized maintainers and team members can access configuration and analytics pages.
Authentication Success / Session Handling

## After successful OAuth authentication:
* User session is established
* Role-based access is enforced
* User is redirected to the Dashboard

### Purpose:
To validate secure integration with GitHub OAuth 2.0 Authorization Code Flow (as described in Section 4.7 of the architecture).
![Login Output Page](./images/login_output.png)

## 2. Prototypes – Dashboard Module
The Dashboard Module provides visibility into triage activity and system decisions. This prototype aligns with Epic 6 (Dashboard) from the semester scope.

## Bug Triaging Dashboard – Overview Page
This page provides a high-level view of triage decisions and workload distribution.

### Main Components:
* Triage History Table
* Issue Number
* Category
* Priority
* Assigned Developer
* Decision Explanation
* Timestamp
* Filter Options (Date Range / Repository)

### Purpose:
To provide transparency into automated triage decisions and support auditability (IssueSnapshot + TriageDecision visibility).
![Dashboard Page](./images/Dashboard_Page.png)

## Workload View – Assignment Distribution
This view displays developer workload distribution.

### Main Components:
* Developer List
* Current Open Assignments Count
* Capacity Indicator
* Skill Tags
* Visual Workload Indicator

### Purpose:
To validate assignment fairness and workload balancing logic from Epic 4 (Assignment Engine).
![Dashboard Output Page](./images/dashboard_output.png)

## 3. Prototypes – Team Management Module
The Team Management Module allows configuration of developers, skills, and capacity, which directly supports rule-based assignment logic.

## Developer Configuration Page
This page enables triage leads to manage routing configuration.
![Profile Page](./images/Profile_Page.png)

### Main Components:
* Add Developer Button
* Developer Name
* Skill Tags (UI, Backend, Performance, etc.)
* Capacity Setting
* Active/Inactive Toggle
* Edit / Remove Option
* Search Functionality

### Purpose:
To configure assignment rules based on skills and capacity (Epic 4: Assignment).
![Team Output Page](./images/team_output.png)