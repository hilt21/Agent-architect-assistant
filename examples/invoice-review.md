# Invoice Review Workflow Example

End-to-end example showing complete workflow discovery, governance analysis, and blueprint generation for an invoice review scenario.

---

## Original Business Problem

**Organization**: Meridian Healthcare (8,000 employees)
**Department**: Accounts Payable
**Submitted by**: Controller

**Problem Statement**: "Our AP team manually matches invoices to purchase orders and receiving reports. We have a 15% exception rate where invoices don't match POs due to PO numbers not referenced correctly, quantities differing, or prices not matching. These exceptions take 2-3 days to resolve and cause payment delays. We want to automate the matching process and handle exceptions more efficiently."

**Key Issues**:
- 15% invoice exception rate
- Manual matching is time-consuming
- Exception resolution takes 2-3 days
- Many exceptions are preventable with better data entry
- Payment delays affecting vendor relationships

---

## Workflow Discovery Conversation

```markdown
User: "We need to automate our invoice matching process. Too many exceptions."

Agent: "Let's analyze your invoice workflow. What is the business goal?"

User: "Reduce the exception rate from 15% to under 5%, and speed up exception resolution."

Agent: "Why is this a priority now?"

User: "Our cash flow analysis shows we're paying late fees because invoices wait 
in exception queue. Also, our biggest vendor threatened to change payment terms 
because of consistent delays."

Agent: "Walk me through the current process. Who participates?"

User: "AP specialist receives invoice, matches it to PO and receiving report, 
and either processes it or flags it as exception. For exceptions, they research 
and either adjust or contact vendor."

Agent: "Is there approval required for processing invoices?"

User: "Invoices under $10,000 get processed automatically. Over $10,000 requires 
AP manager approval."

Agent: "What systems are involved?"

User: "SAP for accounting and PO data, our document management system for receiving 
reports, and a vendor portal for communications."

Agent: "What triggers the invoice workflow?"

User: "An invoice arrives in our SAP system either via EDI or manual entry."

Agent: "How do exceptions typically occur?"

User: "Usually three reasons: PO number not referenced on invoice, quantity or 
price doesn't match PO, or receiving report not in system."

Agent: "How will you measure success?"

User: "Exception rate, average resolution time, late payment fees incurred."

Agent: "Does this workflow involve personal data?"

User: "Only vendor company information and AP staff data. No personal health or 
financial data beyond company finances."

Agent: "For this workflow with 2-3 actors, 3 system integrations, decision branching 
for exception vs normal path, approval for large invoices, and audit trail requirements, 
your complexity score is 13 (moderate)."
```

---

## Workflow Analysis

### Collected Variables

| Variable | Value | Status |
|---------|-------|--------|
| business_goal | Reduce exception rate to <5%, speed up resolution | Complete |
| workflow_type | branching | Complete |
| actors | AP Specialist, AP Manager, Vendor | Complete |
| trigger_source | Invoice arrives in SAP | Complete |
| frequency | ad-hoc (varies) | Complete |
| complexity_score | 13 | Complete |

### Actor Mapping

| Actor | Role | Authority |
|------|------|----------|
| AP Specialist | Processor | Matches and processes ≤$10K |
| AP Manager | Approver | Approves >$10K or exceptions |
| Vendor | External | Provides invoice data |

### System Mapping

| System | Purpose | Integration | Classification |
|--------|---------|-------------|----------------|
| SAP | Accounting/PO data | API | Confidential |
| Document Management | Receiving reports | Database | Internal |
| Vendor Portal | Vendor communications | API | Internal |

---

## Governance Concerns

### Identified Triggers

| Trigger | Data Type | Risk Level |
|---------|-----------|------------|
| Financial processing | Payments | High |
| Company financial data | Confidential | Medium |
| External communication | Vendor portal | Medium |

### Risk Assessment

**Total Score: 5 (High Risk)**
- Financial processing: +2
- External communications: +2
- Multi-actor approval: +1

### Compliance Obligations

| Regulation | Implication |
|------------|-------------|
| SOX | Payment audit trail required |
| SOC 2 | Segregation of duties in AP |

### Approval Matrix

| Stage | Approver | Threshold | Escalation |
|-------|----------|-----------|------------|
| Invoice Processing | Auto (system) | ≤$10,000 | AP Specialist |
| Invoice Approval | AP Manager | >$10,000 | Controller (48hr) |
| Exception Review | AP Manager | All exceptions | Controller (24hr) |

---

## Suggested Architecture

```
┌──────────────────┐
│  Invoice         │
│  Received        │
│  (SAP)           │
└──────────────────┘
         │
         ▼
┌──────────────────┐
│  Auto-Match     │
│  Attempt        │
│  (System)       │
└──────────────────┘
         │
    ┌────┴────┐
    │         │
 Match    No Match
    │         │
  ┌──┴──┐    ▼
  │     │ ┌──────────────────┐
 ≤$10K >$10K │  Exception      │
  │     │ │  Classification  │
  ▼     ▼ │  (SAP)           │
┌──────────────┐  │    │
│ Process     │◄─┘    │    │
│ Payment     │       │    │
│ (SAP)       │       │    │
└──────────────┘       │    │
                       ▼    ▼
              ┌──────────────────┐
              │  Vendor         │
              │  Communication  │
              │  (Portal)       │
              └──────────────────┘
                       │
                       ▼
              ┌──────────────────┐
              │  Re-Match       │
              │  After Update   │
              └──────────────────┘
```

---

## YAML Blueprint

```yaml
use_case:
  name: "Invoice Review and Matching Workflow"
  version: "1.0.0"
  created: "2026-05-22"
  author: "Copilot Agent Architect Agent"

business_goal:
  objective: "Reduce invoice exception rate to <5% and accelerate exception resolution"
  success_criteria:
    - criterion: "Exception rate"
      metric: "Percentage of invoices requiring manual review"
      target: "<5% (from 15%)"
    - criterion: "Resolution time"
      metric: "Average hours for exception resolution"
      target: "<8 hours (from 48-72 hours)"
    - criterion: "Late payment fees"
      metric: "Dollar amount of late fees per quarter"
      target: "$0 (from current $15,000/qtr)"
  pain_points:
    - pain_point: "15% invoice exception rate"
      impact: "Manual review bottleneck"
    - pain_point: "2-3 day exception resolution"
      impact: "Payment delays, late fees"
    - pain_point: "Preventable exceptions from data entry"
      impact: "PO number not referenced"

trigger:
  type: "automated"
  source: "Invoice received in SAP via EDI or manual entry"
  frequency: "ad-hoc"
  volume_estimate:
    count: 2000
    period: "per month"

actors:
  - name: "AP Specialist"
    type: "human"
    participation: "contributor"
    count: 8
    decision_authority: true
    approval_required: false

  - name: "AP Manager"
    type: "human"
    participation: "approver"
    count: 2
    decision_authority: true
    approval_required: true

  - name: "Vendor"
    type: "system"
    participation: "contributor"
    count: 500
    decision_authority: false
    approval_required: false

systems:
  - name: "SAP"
    type: "ERP"
    version: "S/4HANA 2023"
    integration_method: "api"
    integration_detail: "SAP RFC/BAPI for invoice and PO data"
    data_classification: "confidential"
    copilot_ready: true
    readiness_notes: "SAP API available via integration middleware"

  - name: "Document Management System"
    type: "custom"
    version: "OnBase 21"
    integration_method: "database"
    integration_detail: "Direct DB query for receiving reports"
    data_classification: "internal"
    copilot_ready: true
    readiness_notes: "DB read access already provisioned"

  - name: "Vendor Portal"
    type: "custom"
    version: "Custom .NET app"
    integration_method: "api"
    integration_detail: "REST API for vendor communications"
    data_classification: "internal"
    copilot_ready: true
    readiness_notes: "API endpoint available for inbound updates"

workflow_type: "branching"

human_in_loop:
  enabled: true
  approval_points:
    - stage: "Invoice Processing"
      approver_role: "AP Specialist"
      approval_threshold: "≤$10,000 and matched"
      escalation_role: "AP Manager"
      escalation_timeout: "4 hours"
      condition: "Invoice matched and under threshold"

    - stage: "High-Value Approval"
      approver_role: "AP Manager"
      approval_threshold: "$10,000"
      escalation_role: "Controller"
      escalation_timeout: "48 hours"
      condition: "Matched invoices over $10,000"

    - stage: "Exception Review"
      approver_role: "AP Manager"
      approval_threshold: "All exceptions"
      escalation_role: "Controller"
      escalation_timeout: "24 hours"
      condition: "Any unmatched invoice"

risks:
  - risk: "Three-way match failure due to missing receiving report"
    category: "operational"
    likelihood: "high"
    impact: "medium"
    mitigation: "Automated receiving report status check before matching"
    contingency: "Flag for receiving team to verify before vendor contact"

  - risk: "Duplicate invoice payment"
    category: "financial"
    likelihood: "low"
    impact: "critical"
    mitigation: "Duplicate detection based on vendor + invoice number + amount"
    contingency: "Immediate stop payment notification to bank"

  - risk: "Vendor portal data quality"
    category: "operational"
    likelihood: "medium"
    impact: "medium"
    mitigation: "Input validation on portal; clear PO number requirements sent to vendors"
    contingency: "Manual entry path with validation"

  - risk: "Segregation of duties violation"
    category: "compliance"
    likelihood: "low"
    impact: "high"
    mitigation: "Different users for entry vs approval; auto-logging of all actions"
    contingency: "SOC 2 audit log review"

recommended_components:
  - component: "Topic"
    name: "Invoice Received"
    purpose: "Entry point for invoice processing"
    configuration:
      trigger: "SAP invoice creation event"
    dependencies: []
    complexity_contribution: 1

  - component: "Topic"
    name: "Invoice Matching Engine"
    purpose: "Attempt automatic three-way match"
    configuration:
      match_criteria:
        - po_number
        - vendor
        - amount
        - quantity
    dependencies: ["Invoice Received"]
    complexity_contribution: 3

  - component: "Condition"
    name: "Match Status Check"
    purpose: "Branch based on match result"
    configuration:
      variable: "match_result"
      options:
        - matched
        - partial_match
        - no_match
    dependencies: ["Invoice Matching Engine"]
    complexity_contribution: 1

  - component: "Condition"
    name: "Amount Threshold Check"
    purpose: "Route for approval based on amount"
    configuration:
      variable: "invoice_amount"
      operator: "greater_than"
      value: "$10,000"
    dependencies: ["Match Status Check"]
    complexity_contribution: 1

  - component: "Topic"
    name: "Standard Processing"
    purpose: "Process matched invoices under threshold"
    configuration:
      sap_action: "post_invoice"
    dependencies: ["Match Status Check", "Amount Threshold Check"]
    complexity_contribution: 2

  - component: "Topic"
    name: "Exception Classification"
    purpose: "Classify exception and determine resolution path"
    configuration:
      exception_types:
        - missing_po
        - price_mismatch
        - quantity_mismatch
        - missing_receiving
    dependencies: ["Match Status Check"]
    complexity_contribution: 2

  - component: "Topic"
    name: "Vendor Communication"
    purpose: "Send exception notification to vendor"
    configuration:
      channel: "vendor_portal"
      template: "exception_notification"
    dependencies: ["Exception Classification"]
    complexity_contribution: 2

  - component: "Topic"
    name: "Re-matching Engine"
    purpose: "Attempt match after exception resolution"
    configuration:
      retry_count: 2
    dependencies: ["Vendor Communication"]
    complexity_contribution: 2

  - component: "Message"
    name: "Manager Approval Alert"
    purpose: "Notify manager of invoices needing approval"
    configuration:
      channel: "email"
    dependencies: ["Amount Threshold Check"]
    complexity_contribution: 1

implementation_complexity:
  score: 13
  level: "moderate"
  factors:
    - factor: "actor_count"
      score: 2
      notes: "3 actors (AP Specialist, AP Manager, Vendor system)"
    - factor: "system_integrations"
      score: 3
      notes: "3 systems (SAP, DMS, Vendor Portal)"
    - factor: "decision_points"
      score: 3
      notes: "3 main branching decisions"
    - factor: "approval_levels"
      score: 2
      notes: "2 approval paths"
    - factor: "exception_paths"
      score: 3
      notes: "Multiple exception types and resolution paths"
```

---

## Recommended Copilot Components

| Component | Name | Purpose |
|-----------|------|---------|
| Topic | Invoice Received | Entry point |
| Topic | Invoice Matching Engine | Core matching logic |
| Condition | Match Status Check | Routing |
| Condition | Amount Threshold Check | Approval routing |
| Topic | Standard Processing | Auto-processing |
| Topic | Exception Classification | Exception handling |
| Topic | Vendor Communication | External communication |
| Topic | Re-matching Engine | Retry logic |
| Message | Manager Approval Alert | Notifications |

---

## Implementation Considerations

### Prerequisites

| Prerequisite | Owner | Duration |
|--------------|-------|----------|
| SAP API access | IT Security | 2-3 weeks |
| Vendor portal API | IT Development | 2 weeks |
| OnBase DB read access | IT Infrastructure | 1 week |
| Integration middleware | IT Architecture | 1 week |

### Estimated Timeline

**Total: 6-8 weeks**
- Phase 1 (Foundation): 1 week
- Phase 2 (SAP Integration): 2 weeks
- Phase 3 (Matching Logic): 2 weeks
- Phase 4 (Exception Handling): 1-2 weeks
- Phase 5 (Testing): 1 week