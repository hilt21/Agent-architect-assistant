# Blueprint Schema

YAML blueprint schema for Copilot Studio implementation planning.

---

## Schema Overview

The blueprint is the canonical output of the Copilot Agent Architect agent. It is a structured YAML document that:
- Documents the complete workflow analysis
- Maps directly to Copilot Studio components
- Serves as the specification for implementation
- Provides the basis for implementation sequencing

---

## Schema Definitions

### Root Schema

```yaml
use_case:
  name: string              # Human-readable workflow name
  version: string           # Semantic version (1.0.0)
  created: date             # ISO 8601 date (YYYY-MM-DD)
  author: string            # Creator of blueprint

business_goal:
  objective: string         # What the workflow achieves
  success_criteria:         # How success is measured
    - criterion: string     # Criterion description
      metric: string        # How to measure
      target: string        # Target value
  pain_points:              # Current inefficiencies
    - pain_point: string
      impact: string

trigger:
  type: enum                # manual|automated|scheduled
  source: string            # What initiates the workflow
  frequency: enum           # hourly|daily|weekly|monthly|ad-hoc
  volume_estimate:           # Optional volume data
    count: number
    period: string

actors:
  - name: string             # Role name
    type: enum               # human|system|api
    participation: enum     # initiator|contributor|approver|observer
    count: number            # Number of people in role
    decision_authority: boolean
    approval_required: boolean

systems:
  - name: string             # System name
    type: enum               # CRM|ERP|HRIS|CMS|custom|none
    version: string          # System version if applicable
    integration_method: enum # api|ui|database|none
    integration_detail: string
    data_classification: enum # public|internal|confidential|restricted
    copilot_ready: boolean
    readiness_notes: string

workflow_type: enum          # linear|branching|parallel|cyclic

human_in_loop:
  enabled: boolean
  approval_points:
    - stage: string          # Workflow stage name
      approver_role: string  # Role who approves
      approval_threshold: any # Value requiring approval
      escalation_role: string
      escalation_timeout: string
      condition: string      # When approval required
  notification_points:
    - stage: string
      notify_role: string
      channel: enum          # email|teams|slack|in_app
      message_template: string

risks:
  - risk: string             # Risk description
    category: enum           # operational|compliance|technical|financial
    likelihood: enum        # low|medium|high
    impact: enum            # low|medium|high
    mitigation: string      # Mitigation strategy
    contingency: string     # What to do if risk materializes

recommended_components:
  - component: enum          # Topic|Question|Message|Condition|Branch|...
    name: string             # Component name
    purpose: string         # What it does
    configuration:          # Component-specific config
      setting: value
    dependencies:           # Components this depends on
      - component_name
    complexity_contribution: number # 1-5
    testing_approach: string

implementation_complexity:
  score: number              # 5-25 (sum of factors)
  level: enum               # simple|moderate|complex
  factors:
    - factor: string         # Dimension name
      score: number          # 1-5 for this factor
      notes: string          # Why this score

phases:
  - phase: number            # Implementation phase number
    name: string             # Phase name
    description: string      # What happens in this phase
    components:             # Components built in this phase
      - name: string
    dependencies:            # Prerequisites for this phase
      - phase: number
        reason: string
    estimated_duration: string
    risk_level: enum
    success_criteria: string

success_metrics:
  - metric: string           # What to measure
    target: string          # Target value
    measurement: string     # How to collect
    frequency: enum         # weekly|monthly|quarterly
    owner: string           # Who owns this metric

prerequisites:
  - name: string            # Prerequisite name
    description: string     # What is required
    owner: string           # Who provides this
    blocking: boolean        # Whether this blocks implementation
    estimated_effort: string

cost_considerations:
  development_effort: string
  licensing_costs: string
  ongoing_maintenance: string
  training_requirements: string
```

---

## Schema Field Reference

### Required vs Optional Fields

| Field | Required | Notes |
|-------|----------|-------|
| use_case.name | Yes | |
| use_case.version | Yes | |
| use_case.created | Yes | |
| business_goal.objective | Yes | |
| business_goal.success_criteria | Yes | At least one criterion |
| trigger | Yes | |
| actors | Yes | At least initiator |
| systems | Yes | May be empty (none) |
| workflow_type | Yes | |
| human_in_loop | Conditional | Required if risk_level > medium |
| risks | Conditional | Required if governance triggers present |
| recommended_components | Yes | |
| implementation_complexity | Yes | |
| phases | Recommended | |
| success_metrics | Recommended | |
| prerequisites | Optional | |

---

## Complete Example Blueprint

```yaml
use_case:
  name: "Procurement Approval Workflow"
  version: "1.0.0"
  created: "2026-05-22"
  author: "Copilot Agent Architect Agent"

business_goal:
  objective: "Automate purchase request routing with budget validation and multi-level approval"
  success_criteria:
    - criterion: "Reduce approval cycle time"
      metric: "Hours from request to final approval"
      target: "<4 hours (from current 72 hours)"
    - criterion: "Reduce manual routing errors"
      metric: "Percentage of requests requiring correction"
      target: "<5% (from current 25%)"
    - criterion: "Improve budget compliance"
      metric: "Percentage of requests within budget policy"
      target: ">95%"
  pain_points:
    - pain_point: "Manual email routing between departments"
      impact: "Average 72-hour approval cycle"
    - pain_point: "No visibility into approval status"
      impact: "Requesters frequently checking in"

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
    integration_detail: "Workday SOAP API for employee data"
    data_classification: "confidential"
    copilot_ready: true
    readiness_notes: "Standard API available, IT-approved integration"

  - name: "Coupa"
    type: "ERP"
    version: "2024.1"
    integration_method: "api"
    integration_detail: "Coupa procurement API"
    data_classification: "confidential"
    copilot_ready: true
    readiness_notes: "cURL-based API with OAuth authentication"

  - name: "ServiceNow"
    type: "ITSM"
    version: "Quebec"
    integration_method: "api"
    integration_detail: "ServiceNow REST API for ticket creation"
    data_classification: "internal"
    copilot_ready: true
    readiness_notes: "Standard REST API, integration already in use"

workflow_type: "branching"

human_in_loop:
  enabled: true
  approval_points:
    - stage: "Manager Approval"
      approver_role: "Manager"
      approval_threshold: "$5,000"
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
  - risk: "Budget period mismatch causing approval delays"
    category: "operational"
    likelihood: "medium"
    impact: "medium"
    mitigation: "Add budget period validation in workflow before routing"
    contingency: "Route to budget exception queue for manual review"

  - risk: "Integration failure between Workday and Coupa"
    category: "technical"
    likelihood: "low"
    impact: "high"
    mitigation: "Implement retry logic with 3 attempts; alert on persistent failure"
    contingency: "Fall back to manual data entry with validation"

  - risk: "Segregation of duties violation"
    category: "compliance"
    likelihood: "low"
    impact: "high"
    mitigation: "Enforce manager cannot approve own requests; auto-check requester-manager relationship"
    contingency: "Escalate to next-level manager"

recommended_components:
  - component: "Topic"
    name: "Procurement Request"
    purpose: "Main entry point for purchase requests"
    configuration:
      trigger_phrase: "submit purchase request"
      authentication: "required"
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

  - component: "Condition"
    name: "Amount Check"
    purpose: "Branch based on approval threshold"
    configuration:
      variable: "amount"
      operator: "greater_than"
      value: "$10,000"
    dependencies: ["Request Details"]
    complexity_contribution: 1

  - component: "Message"
    name: "Manager Approval Request"
    purpose: "Send Teams message to manager for approval"
    configuration:
      channel: "teams"
      template: "approval_request"
    dependencies: ["Amount Check"]
    complexity_contribution: 2

  - component: "Condition"
    name: "Manager Decision Check"
    purpose: "Wait for manager approval"
    configuration:
      timeout: "24 hours"
      escalation: "Director"
    dependencies: ["Manager Approval Request"]
    complexity_contribution: 1

  - component: "Message"
    name: "Finance Approval Request"
    purpose: "Route to finance for amounts over $10,000"
    configuration:
      channel: "email"
      template: "finance_approval"
    dependencies: ["Manager Decision Check"]
    complexity_contribution: 2

  - component: "Topic"
    name: "Budget Validation"
    purpose: "Validate budget code availability"
    configuration:
      api_call: "Coupa budget check API"
      cache_duration: "1 hour"
    dependencies: ["Request Details"]
    complexity_contribution: 3

implementation_complexity:
  score: 14
  level: "moderate"
  factors:
    - factor: "actor_count"
      score: 3
      notes: "4 distinct actor roles"
    - factor: "system_integrations"
      score: 3
      notes: "3 system integrations (Workday, Coupa, ServiceNow)"
    - factor: "decision_points"
      score: 3
      notes: "2 conditional branches"
    - factor: "approval_levels"
      score: 3
      notes: "2 approval levels (manager, finance)"
    - factor: "exception_paths"
      score: 2
      notes: "Budget validation exceptions"

phases:
  - phase: 1
    name: "Foundation"
    description: "Set up variables, topic structure, basic flow"
    components:
      - "Procurement Request Topic"
      - "Request Details Questions"
      - "Basic variable definitions"
    dependencies: []
    estimated_duration: "1 week"
    risk_level: "low"

  - phase: 2
    name: "Core Integration"
    description: "System integrations and budget validation"
    components:
      - "Budget Validation Topic"
      - "Coupa API integration"
      - "Workday validation"
    dependencies:
      - phase: 1
        reason: "Variables must be defined before integration"
    estimated_duration: "2 weeks"
    risk_level: "medium"

  - phase: 3
    name: "Approval Logic"
    description: "Approval routing and notifications"
    components:
      - "Approval conditions"
      - "Manager approval flow"
      - "Finance approval routing"
    dependencies:
      - phase: 2
        reason: "Need system data for approval decisions"
    estimated_duration: "1 week"
    risk_level: "medium"

  - phase: 4
    name: "Testing and Polish"
    description: "Error handling, edge cases, user training"
    components:
      - "Exception handling"
      - "Timeout logic"
      - "Documentation"
    dependencies:
      - phase: 3
        reason: "Must have complete flow before testing"
    estimated_duration: "1 week"
    risk_level: "low"

success_metrics:
  - metric: "Approval cycle time"
    target: "<4 hours average"
    measurement: "Time from submission to final approval"
    frequency: "weekly"
    owner: "Procurement Manager"

  - metric: "Routing error rate"
    target: "<5%"
    measurement: "Requests requiring manual correction"
    frequency: "weekly"
    owner: "Process Owner"

  - metric: "Budget compliance rate"
    target: ">95%"
    measurement: "Requests within policy without exception"
    frequency: "monthly"
    owner: "Finance"

prerequisites:
  - name: "Coupa API access"
    description: "OAuth credentials for Coupa procurement API"
    owner: "IT Security"
    blocking: true
    estimated_effort: "1-2 days"

  - name: "Workday integration approval"
    description: "IT approval for Workday API access"
    owner: "IT Architecture"
    blocking: true
    estimated_effort: "1 week"

  - name: "Teams channel setup"
    description: "Teams channel for approval notifications"
    owner: "IT Operations"
    blocking: false
    estimated_effort: "1 day"

cost_considerations:
  development_effort: "5 weeks (2 developers)"
  licensing_costs: "No additional Copilot Studio licensing needed"
  ongoing_maintenance: "2-4 hours per month"
  training_requirements: "2 hours for procurement team, 1 hour for managers"
```

---

## YAML Validation Rules

| Rule | Enforcement |
|------|-------------|
| All required fields present | Schema validation |
| Version follows semantic versioning | Pattern validation |
| Dates are ISO 8601 format | Format validation |
| Enum values match allowed values | Enum validation |
| Complexity score is 5-25 | Range validation |
| Phases are numbered sequentially | Order validation |
| Approval thresholds include currency | Format validation |