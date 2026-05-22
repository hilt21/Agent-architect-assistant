# HR Onboarding Workflow Example

End-to-end example showing complete workflow discovery, governance analysis, and blueprint generation for an HR onboarding scenario.

---

## Original Business Problem

**Organization**: GlobalTech Solutions (3,500 employees)
**Department**: Human Resources
**Submitted by**: HR Director

**Problem Statement**: "Our IT onboarding is inconsistent. Managers submit tickets in different formats, IT takes 3-5 days to provision accounts, and new hires often show up on day one without their accounts ready. We need a standardized onboarding workflow that ensures consistent provisioning while handling department-specific requirements."

**Key Issues**:
- Inconsistent manager requests
- 3-5 day provisioning delays
- No standardized equipment list
- Department-specific software varies
- No visibility into onboarding status

---

## Workflow Discovery Conversation

```markdown
User: "We need to standardize our IT onboarding process. Right now it's chaos."

Agent: "Let's systematically understand your onboarding workflow. What is the primary business goal?"

User: "Have every new hire fully set up by their start date, not a day late."

Agent: "Why is this important now?"

User: "We've grown 30% this year, and our current process is breaking. We're getting 
complaints from new hires and their managers."

Agent: "Who initiates the onboarding workflow?"

User: "HR initiates when they process the hire in Workday. Then IT handles provisioning.
The manager just waits."

Agent: "What roles participate after HR initiates?"

User: "IT provisioning team handles accounts and equipment. The manager requests 
specific software. Finance does equipment approval for some departments."

Agent: "What systems are involved?"

User: "Workday for HR data, Active Directory for account provisioning, ServiceNow 
for IT tickets, and Slack for notifications. We also use a bunch of SaaS apps."

Agent: "Which system is the source of truth for new hire data?"

User: "Workday. HR enters everything there, and IT pulls from Workday."

Agent: "What triggers the onboarding workflow?"

User: "HR marks the hire as 'Confirmed' in Workday. That happens at least 5 days 
before start date."

Agent: "Are there department-specific variations?"

User: "Yes. Engineering needs special software. Sales needs CRM access. Executives 
need additional approvals."

Agent: "What types of equipment requests exist?"

User: "Standard laptop, additional monitors, special equipment for some roles. 
Over $2,000 requires manager approval."

Agent: "How will you measure onboarding success?"

User: "Percentage of new hires fully provisioned by start date, IT ticket accuracy, 
time to full productivity."

Agent: "Does this workflow involve personal data?"

User: "All new hire personal data - name, email, department, manager. That's all in Workday."

Agent: "For your onboarding workflow with 4 actor groups, 4+ system integrations, 
decision branching for departments, multiple equipment tiers, and approval for special items, 
your complexity score is 17 (moderate)."
```

---

## Workflow Analysis

### Collected Variables

| Variable | Value | Status |
|---------|-------|--------|
| business_goal | 100% new hire provisioning by start date | Complete |
| workflow_type | branching | Complete |
| actors | HR Initiator, IT Provisioner, Manager, Finance | Complete |
| trigger_source | Workday hire confirmation | Complete |
| frequency | per hire (5+ days before start) | Complete |
| complexity_score | 17 | Complete |

### Actor Mapping

| Actor | Role | Authority |
|------|------|----------|
| HR Initiator | Initiator | Creates request |
| IT Provisioner | System executor | Provisions accounts |
| Manager | Requester/Specifier | Requests software/equipment |
| Finance | Equipment approver | Approves >$2,000 |

### System Mapping

| System | Purpose | Integration | Classification |
|--------|---------|-------------|----------------|
| Workday | HR data source | API | Confidential |
| Active Directory | Account provisioning | API | Internal |
| ServiceNow | IT ticketing | API | Internal |
| Slack | Notifications | API | Internal |

---

## Governance Concerns

### Identified Triggers

| Trigger | Data Type | Risk Level |
|---------|-----------|------------|
| Personal data | New hire PII | Critical |
| System configuration | Account provisioning | High |
| Equipment approvals | Financial >$2,000 | Medium |

### Risk Assessment

**Total Score: 7 (Critical Risk)**
- Personal data processing: +2
- System configuration changes: +2
- Multi-actor process: +1
- Equipment budget: +2

### Compliance Obligations

| Regulation | Implication |
|------------|-------------|
| GDPR | New hire personal data in Workday |
| SOC 2 | Account provisioning audit trail |

### Approval Matrix

| Stage | Approver | Threshold | Escalation |
|-------|----------|-----------|------------|
| Equipment Approval | Finance | >$2,000 | CFO (48hr) |
| Executive Onboarding | IT Director | VP+ level | CIO (24hr) |

---

## Suggested Architecture

```
┌──────────────────┐
│  Onboarding      │
│  Trigger         │
│  (Workday)        │
└──────────────────┘
         │
         ▼
┌──────────────────┐
│  Collect Info    │
│  (Workday data)  │
└──────────────────┘
         │
         ▼
┌──────────────────┐
│  Department      │
│  Classification  │
└──────────────────┘
         │
    ┌────┼────┐
    │    │    │
 Eng  Sales  Std
    │    │    │
    ▼    ▼    ▼
┌───────────┐ ┌────────┐
│ SW Check  │ │ Std     │
│ (Engineering)│ │ Config │
└───────────┘ └────────┘
    │    │    │
    └────┼────┘
         ▼
┌──────────────────┐
│  Equipment       │
│  Assessment      │
└──────────────────┘
         │
    ┌────┴────┐
    │         │
 ≤$2K    >$2K
    │         │
  Skip    Finance
    │      Approval
    ▼         │
┌──────────────┐
│  Account     │
│  Provisioning│
└──────────────┘
         │
         ▼
┌──────────────────┐
│  Notify Manager  │
│  & New Hire      │
└──────────────────┘
```

---

## YAML Blueprint

```yaml
use_case:
  name: "IT Onboarding Workflow"
  version: "1.0.0"
  created: "2026-05-22"
  author: "Copilot Agent Architect Agent"

business_goal:
  objective: "Achieve 100% new hire account provisioning by start date"
  success_criteria:
    - criterion: "On-time provisioning rate"
      metric: "Percentage fully provisioned by start date"
      target: "100%"
    - criterion: "Ticket accuracy"
      metric: "Percentage of requests fulfilled without correction"
      target: ">95%"
    - criterion: "Time to productivity"
      metric: "Days until new hire has required access"
      target: "<1 day"
  pain_points:
    - pain_point: "Inconsistent manager requests"
      impact: "Provisioning delays, wrong equipment"
    - pain_point: "3-5 day provisioning delays"
      impact: "New hires without access on day one"
    - pain_point: "No standardized equipment list"
      impact: "Different setups for same roles"

trigger:
  type: "automated"
  source: "Workday hire status changed to 'Confirmed'"
  frequency: "per hire (5+ days before start)"
  volume_estimate:
    count: 50
    period: "per month"

actors:
  - name: "HR Initiator"
    type: "human"
    participation: "initiator"
    count: 4
    decision_authority: false
    approval_required: false

  - name: "IT Provisioner"
    type: "human"
    participation: "contributor"
    count: 6
    decision_authority: true
    approval_required: false

  - name: "Manager"
    type: "human"
    participation: "contributor"
    count: 150
    decision_authority: true
    approval_required: true

  - name: "Finance Approver"
    type: "human"
    participation: "approver"
    count: 3
    decision_authority: true
    approval_required: true

systems:
  - name: "Workday"
    type: "HRIS"
    version: "2024.2"
    integration_method: "api"
    integration_detail: "Workday REST API for new hire data"
    data_classification: "confidential"
    copilot_ready: true
    readiness_notes: "Webhook available for status changes"

  - name: "Active Directory"
    type: "custom"
    version: "Windows Server 2022"
    integration_method: "api"
    integration_detail: "Microsoft Graph API for account creation"
    data_classification: "restricted"
    copilot_ready: true
    readiness_notes: "Graph API requires Azure app registration"

  - name: "ServiceNow"
    type: "ITSM"
    version: "Quebec"
    integration_method: "api"
    integration_detail: "ServiceNow REST API for ticket management"
    data_classification: "internal"
    copilot_ready: true
    readiness_notes: "Already integrated with existing workflows"

  - name: "Slack"
    type: "custom"
    version: "Enterprise"
    integration_method: "api"
    integration_detail: "Slack webhooks for notifications"
    data_classification: "internal"
    copilot_ready: true
    readiness_notes: "OAuth app already configured"

workflow_type: "branching"

human_in_loop:
  enabled: true
  approval_points:
    - stage: "Equipment Approval"
      approver_role: "Finance Approver"
      approval_threshold: "$2,000"
      escalation_role: "CFO"
      escalation_timeout: "48 hours"
      condition: "Total equipment cost >$2,000"

    - stage: "Executive Onboarding"
      approver_role: "IT Director"
      approval_threshold: "VP+ titles"
      escalation_role: "CIO"
      escalation_timeout: "24 hours"
      condition: "Executive level new hires"

risks:
  - risk: "Workday webhook failure causing missed triggers"
    category: "technical"
    likelihood: "low"
    impact: "high"
    mitigation: "Polling fallback every 4 hours; alert on gap"
    contingency: "HR manual trigger option"

  - risk: "New hire personal data exposure"
    category: "compliance"
    likelihood: "low"
    impact: "critical"
    mitigation: "Minimize data passed to Slack; clear logging policy"
    contingency: "Data incident response procedure"

  - risk: "Incomplete provisioning due to missed systems"
    category: "operational"
    likelihood: "medium"
    impact: "high"
    mitigation: "Provisioning checklist with verification"
    contingency: "Manual verification before day one"

recommended_components:
  - component: "Topic"
    name: "Onboarding Trigger"
    purpose: "Receive Workday webhook and initiate workflow"
    configuration:
      trigger: "Workday webhook"
    dependencies: []
    complexity_contribution: 1

  - component: "Topic"
    name: "New Hire Data Collection"
    purpose: "Pull and validate new hire information"
    configuration:
      source: "Workday API"
    dependencies: ["Onboarding Trigger"]
    complexity_contribution: 2

  - component: "Condition"
    name: "Department Classifier"
    purpose: "Route based on department"
    configuration:
      variable: "department"
      paths:
        - engineering
        - sales
        - executive
        - standard
    dependencies: ["New Hire Data Collection"]
    complexity_contribution: 1

  - component: "Topic"
    name: "Engineering Software Check"
    purpose: "Validate engineering-specific software requests"
    configuration:
      software_list_api: "ServiceNow software catalog"
    dependencies: ["Department Classifier"]
    complexity_contribution: 2

  - component: "Topic"
    name: "Equipment Assessment"
    purpose: "Calculate total equipment requirements"
    configuration:
      standard_equipment_api: "ServiceNow"
    dependencies: ["Department Classifier"]
    complexity_contribution: 1

  - component: "Condition"
    name: "Equipment Approval Check"
    purpose: "Route for approval if over threshold"
    configuration:
      variable: "equipment_total"
      operator: "greater_than"
      value: "$2,000"
    dependencies: ["Equipment Assessment"]
    complexity_contribution: 1

  - component: "Message"
    name: "Finance Approval Request"
    purpose: "Request equipment approval from finance"
    configuration:
      channel: "email"
    dependencies: ["Equipment Approval Check"]
    complexity_contribution: 1

  - component: "Topic"
    name: "Account Provisioning"
    purpose: "Create all required accounts and access"
    configuration:
      ad_api: "Microsoft Graph API"
      saas_api: "Individual SaaS APIs"
    dependencies: ["Engineering Software Check", "Finance Approval Request"]
    complexity_contribution: 3

  - component: "Message"
    name: "Onboarding Complete Notification"
    purpose: "Notify manager and new hire"
    configuration:
      channel: "slack"
    dependencies: ["Account Provisioning"]
    complexity_contribution: 1

implementation_complexity:
  score: 17
  level: "moderate"
  factors:
    - factor: "actor_count"
      score: 3
      notes: "4 distinct roles"
    - factor: "system_integrations"
      score: 4
      notes: "4+ systems (Workday, AD, ServiceNow, Slack, SaaS)"
    - factor: "decision_points"
      score: 3
      notes: "3 branching conditions"
    - factor: "approval_levels"
      score: 2
      notes: "2 approval paths"
    - factor: "exception_paths"
      score: 3
      notes: "Webhook fallback, compliance handling"
```

---

## Recommended Copilot Components

| Component | Name | Purpose |
|-----------|------|---------|
| Topic | Onboarding Trigger | Entry point (automated) |
| Topic | New Hire Data Collection | Data aggregation |
| Condition | Department Classifier | Routing |
| Topic | Engineering Software Check | Special handling |
| Topic | Equipment Assessment | Requirements gathering |
| Condition | Equipment Approval Check | Threshold routing |
| Message | Finance Approval Request | Approval workflow |
| Topic | Account Provisioning | Core provisioning |
| Message | Onboarding Complete | Notifications |

---

## Implementation Considerations

### Prerequisites

| Prerequisite | Owner | Duration |
|--------------|-------|----------|
| Microsoft Graph API access | IT Security | 1-2 weeks |
| Workday webhook configuration | HR IT | 3-5 days |
| ServiceNow integration | IT Operations | 1 week |
| Slack app registration | IT Operations | 2-3 days |

### Estimated Timeline

**Total: 8-10 weeks**
- Phase 1 (Foundation): 1 week
- Phase 2 (Data Integration): 2 weeks
- Phase 3 (Department Logic): 2 weeks
- Phase 4 (Account Provisioning): 2 weeks
- Phase 5 (Testing): 1 week
- Security review: 1-2 weeks