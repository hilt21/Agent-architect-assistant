# Procurement Approval Workflow Example

End-to-end example showing complete workflow discovery, governance analysis, and blueprint generation for a procurement approval scenario.

---

## Original Business Problem

**Organization**: Acme Manufacturing (10,000 employees)
**Department**: Procurement
**Submitted by**: VP of Operations

**Problem Statement**: "Our purchase approval process takes 72 hours on average because we route all requests through email. We have no visibility into where requests are stuck, and about 25% of requests get sent to the wrong approver because employees don't know the approval thresholds. We need to streamline this while ensuring we meet our financial controls."

**Key Issues**:
- Manual email routing causing delays
- No visibility into approval status
- Frequent mis-routing due to unclear thresholds
- Budget policy compliance is inconsistent

---

## Workflow Discovery Conversation

```markdown
User: "I want to automate our purchase request workflow. We spend too much time on email approvals."

Agent: "Let's analyze your workflow systematically. What business outcome are you trying to achieve?"

User: "Reduce approval time from 72 hours to under 4 hours, and reduce the number of mis-routed requests."

Agent: "Why is this a priority now?"

User: "We just completed a cost reduction initiative, and our CFO wants to extend the savings to procurement. 
Slow approvals are creating budget carryover problems."

Agent: "Who participates in this workflow?"

User: "Employees submit requests, their managers approve, and for larger amounts, finance needs to sign off."

Agent: "What is the approval threshold for when finance needs to be involved?"

User: "Over $10,000 requires finance approval. Under that, the manager can approve."

Agent: "Are there different approval thresholds for different departments?"

User: "Yes, but we can ignore that for now and start with a simple two-tier model."

Agent: "What systems does this workflow interact with?"

User: "We use Workday for HR data, Coupa for procurement, and ServiceNow for IT tickets."

Agent: "Which system holds the budget information?"

User: "Coupa has the budget codes and availability. Workday has the employee-manager relationships."

Agent: "What initiates this workflow?"

User: "An employee fills out a form in our internal portal and submits it."

Agent: "How frequently does this happen?"

User: "About 150 requests per month."

Agent: "How will you measure success?"

User: "Average approval time, percentage of requests requiring correction, budget compliance rate."

Agent: "Does this workflow involve personal data, financial amounts, or external communications?"

User: "Financial amounts for sure. Employee names and emails. No external comms."

Agent: "Based on your workflow type being 'branching' (different paths based on amount), 
actor count of 4, system integrations with 3 systems, decision points at 2 levels, 
approval levels at 2 tiers, and exception handling for budget validation, 
your complexity score is 14 (moderate)."
```

---

## Workflow Analysis

### Collected Variables

| Variable | Value | Status |
|---------|-------|--------|
| business_goal | Reduce approval time to <4hrs, <5% correction rate | Complete |
| workflow_type | branching | Complete |
| actors | Requester, Manager, Finance Analyst, Procurement System | Complete |
| trigger_source | Employee submits purchase request | Complete |
| frequency | ad-hoc (150/month) | Complete |
| complexity_score | 14 | Complete |

### Actor Mapping

| Actor | Role | Authority |
|------|------|----------|
| Requester | Initiator | None |
| Manager | Approver (≤$10K) | Up to $10,000 |
| Finance Analyst | Approver (>$10K) | Over $10,000 |
| Procurement System | System of record | None |

### System Mapping

| System | Purpose | Integration Method | Classification |
|--------|---------|-------------------|----------------|
| Workday | Employee/manager data | API | Confidential |
| Coupa | Budget validation | API | Confidential |
| ServiceNow | Ticket creation | API | Internal |

---

## Governance Concerns

### Identified Triggers

| Trigger | Data Type | Risk Level |
|---------|-----------|------------|
| Financial amounts | Currency | High |
| Approval routing | Decision authority | High |
| Employee data | Personal | Medium |

### Risk Assessment

**Total Score: 5 (High Risk)**
- Financial transaction: +2
- System changes: +2
- Multi-actor approval: +1

### Compliance Obligations

| Regulation | Implication |
|------------|-------------|
| SOX | Financial approval audit trail required |
| SOC 2 | Segregation of duties enforced |

### Approval Matrix

| Stage | Approver | Threshold | Escalation |
|-------|----------|-----------|------------|
| Manager Approval | Manager | ≤$10,000 | Director (24hr) |
| Finance Approval | Finance Analyst | >$10,000 | Finance Manager (48hr) |

---

## Suggested Architecture

```
┌──────────────────┐
│  Procurement     │
│  Request Topic   │
└──────────────────┘
         │
         ▼
┌──────────────────┐
│  Collect Details │
│  (Question)      │
└──────────────────┘
         │
         ▼
┌──────────────────┐
│  Budget Check    │
│  (API: Coupa)    │
└──────────────────┘
         │
         ▼
┌──────────────────┐
│  Amount Branch   │
│  (Condition)     │
└──────────────────┘
    ┌────┴────┐
    │         │
 ≤$10K    >$10K
    │         │
    ▼         ▼
┌───────┐ ┌────────┐
│Manager│ │ Finance│
│Apprvl │ │ Apprvl │
└───────┘ └────────┘
    │         │
    └────┬────┘
         ▼
┌──────────────────┐
│  Coupa Record    │
│  Create PO       │
└──────────────────┘
         │
         ▼
┌──────────────────┐
│  Notify Result   │
│  (Message)       │
└──────────────────┘
```

---

## YAML Blueprint

```yaml
use_case:
  name: "Procurement Approval Workflow"
  version: "1.0.0"
  created: "2026-05-22"
  author: "Copilot Agent Architect Agent"

business_goal:
  objective: "Reduce purchase approval cycle time to <4 hours while enforcing financial controls"
  success_criteria:
    - criterion: "Approval cycle time"
      metric: "Hours from submission to final approval"
      target: "<4 hours average"
    - criterion: "Routing accuracy"
      metric: "Percentage requiring correction"
      target: "<5%"
    - criterion: "Budget compliance"
      metric: "Percentage within policy"
      target: ">95%"
  pain_points:
    - pain_point: "Manual email routing"
      impact: "72-hour average approval cycle"
    - pain_point: "No status visibility"
      impact: "Requester check-ins"
    - pain_point: "Unclear thresholds"
      impact: "25% mis-routing rate"

trigger:
  type: "manual"
  source: "Employee submits purchase request via internal portal"
  frequency: "ad-hoc"
  volume_estimate:
    count: 150
    period: "per month"

actors:
  - name: "Requester"
    type: "human"
    participation: "initiator"
    count: 200
    decision_authority: false
    approval_required: false

  - name: "Manager"
    type: "human"
    participation: "approver"
    count: 40
    decision_authority: true
    approval_required: true

  - name: "Finance Analyst"
    type: "human"
    participation: "approver"
    count: 8
    decision_authority: true
    approval_required: true

  - name: "Procurement System"
    type: "system"
    participation: "contributor"
    count: 1
    decision_authority: false
    approval_required: false

systems:
  - name: "Workday"
    type: "HRIS"
    version: "2024.2"
    integration_method: "api"
    integration_detail: "Workday SOAP API for employee-manager relationships"
    data_classification: "confidential"
    copilot_ready: true
    readiness_notes: "Standard API available, IT-approved"

  - name: "Coupa"
    type: "ERP"
    version: "2024.1"
    integration_method: "api"
    integration_detail: "Coupa REST API for budget validation and PO creation"
    data_classification: "confidential"
    copilot_ready: true
    readiness_notes: "OAuth authentication, current integration in use"

  - name: "ServiceNow"
    type: "ITSM"
    version: "Quebec"
    integration_method: "api"
    integration_detail: "ServiceNow REST API for ticket creation"
    data_classification: "internal"
    copilot_ready: true
    readiness_notes: "Already integrated with other automation"

workflow_type: "branching"

human_in_loop:
  enabled: true
  approval_points:
    - stage: "Manager Approval"
      approver_role: "Manager"
      approval_threshold: "$10,000"
      escalation_role: "Director"
      escalation_timeout: "24 hours"
      condition: "All requests"

    - stage: "Finance Approval"
      approver_role: "Finance Analyst"
      approval_threshold: "$10,000"
      escalation_role: "Finance Manager"
      escalation_timeout: "48 hours"
      condition: "Amount >$10,000"

risks:
  - risk: "Budget period mismatch causing delays"
    category: "operational"
    likelihood: "medium"
    impact: "medium"
    mitigation: "Validate budget period before routing"
    contingency: "Route to exception queue"

  - risk: "Integration failure with Coupa"
    category: "technical"
    likelihood: "low"
    impact: "high"
    mitigation: "Retry logic with 3 attempts, alert on failure"
    contingency: "Manual fallback with validation"

  - risk: "Segregation of duties violation"
    category: "compliance"
    likelihood: "low"
    impact: "high"
    mitigation: "Auto-check requester-manager relationship"
    contingency: "Escalate to next-level manager"

recommended_components:
  - component: "Topic"
    name: "Procurement Request"
    purpose: "Main entry point for purchase requests"
    configuration:
      trigger_phrase: "submit purchase request"
    dependencies: []
    complexity_contribution: 1

  - component: "Question"
    name: "Request Details"
    purpose: "Collect vendor, amount, budget code, justification"
    configuration:
      required_variables:
        - vendor_name
        - amount
        - budget_code
        - justification
    dependencies: ["Procurement Request"]
    complexity_contribution: 1

  - component: "Topic"
    name: "Budget Validation"
    purpose: "Validate budget code availability"
    configuration:
      api_call: "Coupa budget check API"
    dependencies: ["Request Details"]
    complexity_contribution: 2

  - component: "Condition"
    name: "Amount Threshold"
    purpose: "Branch based on approval requirements"
    configuration:
      variable: "amount"
      operator: "greater_than"
      value: "$10,000"
    dependencies: ["Budget Validation"]
    complexity_contribution: 1

  - component: "Message"
    name: "Manager Approval Request"
    purpose: "Notify manager of pending approval"
    configuration:
      channel: "teams"
    dependencies: ["Amount Threshold"]
    complexity_contribution: 2

  - component: "Message"
    name: "Finance Approval Request"
    purpose: "Route to finance for high-value requests"
    configuration:
      channel: "email"
    dependencies: ["Amount Threshold"]
    complexity_contribution: 2

  - component: "Topic"
    name: "PO Creation"
    purpose: "Create purchase order in Coupa"
    configuration:
      api_call: "Coupa PO creation API"
    dependencies: ["Manager Approval Request", "Finance Approval Request"]
    complexity_contribution: 2

implementation_complexity:
  score: 14
  level: "moderate"
  factors:
    - factor: "actor_count"
      score: 3
      notes: "4 distinct roles"
    - factor: "system_integrations"
      score: 3
      notes: "3 systems (Workday, Coupa, ServiceNow)"
    - factor: "decision_points"
      score: 3
      notes: "2 branching conditions"
    - factor: "approval_levels"
      score: 3
      notes: "2 approval tiers"
    - factor: "exception_paths"
      score: 2
      notes: "Budget validation exceptions"
```

---

## Recommended Copilot Components

| Component | Name | Purpose |
|-----------|------|---------|
| Topic | Procurement Request | Entry point |
| Question | Request Details | Data collection |
| Topic | Budget Validation | System integration |
| Condition | Amount Threshold | Routing logic |
| Message | Manager Approval | Notification |
| Message | Finance Approval | Notification |
| Topic | PO Creation | Final action |

---

## Implementation Considerations

### Prerequisites

| Prerequisite | Owner | Duration |
|--------------|-------|----------|
| Coupa API credentials | IT Security | 1-2 days |
| Workday API access | IT Architecture | 1 week |
| Teams channel setup | IT Operations | 1 day |

### Estimated Timeline

**Total: 7-8 weeks**
- Phase 1 (Foundation): 1 week
- Phase 2 (Integration): 2 weeks
- Phase 3 (Approval Logic): 2 weeks
- Phase 4 (Testing): 1 week
- External reviews: 1-2 weeks