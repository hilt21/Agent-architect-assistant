# Governance Review Topic

## Topic Purpose

Identify governance risks, compliance requirements, and approval hierarchies for a discovered workflow.

## Topic Description

The Governance Review topic analyzes workflows collected during workflow discovery to:
- Identify governance triggers and risk factors
- Classify workflow risk level
- Determine compliance obligations
- Map approval hierarchies
- Recommend human-in-the-loop requirements

This topic activates ONLY after workflow discovery is complete.

---

## Trigger Strategy

### Primary Triggers

| Phrase | Context |
|--------|---------|
| "governance review" | Explicit topic activation |
| "assess risks" | Risk-focused request |
| "compliance check" | Compliance-focused request |

### Activation Condition

```markdown
REQUIRES:
  - workflow-discovery_complete
  - business_goal
  - actors (with roles)
  - systems (with classifications)
  - workflow_type
```

### Negative Triggers (Do Not Activate)

| Phrase | Context |
|--------|---------|
| "skip governance" | User attempts to bypass |
| "just the blueprint" | User wants to skip review |
| "we don't need governance" | Risk轻视 |

---

## Conversation State Machine

```
┌─────────────────────┐
│  GovernanceStart    │  ← Topic activation (requires discovery complete)
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│  TriggerDetection   │  Identify: What governance triggers are present?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│   RiskAssessment    │  Classify: What is the risk level?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│ ComplianceAnalysis  │  Identify: What regulations apply?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│  ApprovalMapping    │  Define: Who approves what?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│ GovernanceComplete  │  → Exit to blueprint-generation
└─────────────────────┘
```

### State Transition Rules

| From State | To State | Trigger Condition |
|------------|----------|------------------|
| GovernanceStart | TriggerDetection | Topic activated |
| TriggerDetection | RiskAssessment | Triggers identified |
| RiskAssessment | ComplianceAnalysis | Risk level classified |
| ComplianceAnalysis | ApprovalMapping | Compliance obligations identified |
| ApprovalMapping | GovernanceComplete | Approval matrix complete |

---

## Variables

| Variable | Type | Required | Purpose |
|---------|------|---------|---------|
| `governance_triggers` | array | Yes | Active governance triggers |
| `risk_level` | enum | Yes | low, medium, high, critical |
| `risk_factors` | array | Yes | Specific identified risks |
| `compliance_obligations` | array | No | Applicable regulations |
| `approval_required` | boolean | Yes | Whether human approval needed |
| `approval_matrix` | array | Yes | Role-based approval mapping |
| `escalation_path` | string | Yes | How to escalate decisions |
| `audit_trail_required` | boolean | Yes | Whether logging is required |
| `documentation_required` | array | No | Required artifacts |

### Governance Trigger Schema

```yaml
governance_triggers:
  - trigger: string
    data_type: string
    risk_level: enum
    mitigation_required: string
```

### Approval Matrix Schema

```yaml
approval_matrix:
  - stage: string
    approver_role: string
    approval_threshold: any
    escalation_role: string
    escalation_timeout: string
```

---

## Topic Generation Prompt

```markdown
# Topic Generation Prompt: Governance Review

## Context
You are conducting a governance review for a discovered workflow. The goal is to identify risks, compliance requirements, and approval hierarchies BEFORE any implementation recommendation.

## Governance Trigger Detection

Assess for these triggers:

| Trigger | Data Type | Default Risk |
|---------|-----------|--------------|
| Financial amounts | Currency | High |
| Personal data | PII, contact | Critical |
| System changes | Config, access | High |
| External comms | Email, message | High |
| Multi-actor | >2 approvers | Medium |
| Regulatory | Healthcare, finance | Critical |

## Risk Classification

Calculate risk level based on:

1. **Data Sensitivity**
   - Restricted data (PII, financial): +2
   - Confidential data (internal): +1
   - Public/internal: 0

2. **Process Impact**
   - External communications: +2
   - System changes: +2
   - Financial transactions: +2
   - Internal process: +1

3. **Actor Count**
   - >5 actors: +1
   - 3-5 actors: 0
   - 1-2 actors: 0

**Total Score → Risk Level**:
- 0-2: Low
- 3-4: Medium
- 5-6: High
- 7+: Critical

## Compliance Assessment

| Regulation | Workflows In Scope |
|------------|-------------------|
| GDPR | Personal data processing |
| HIPAA | Healthcare data access |
| SOC 2 | Financial data, auth |
| SOX | Financial reporting |

## Approval Hierarchy Design

For each approval point:
1. Identify approver role (not individual)
2. Define threshold (amount, risk, complexity)
3. Specify escalation path
4. Set timeout duration
```

---

## Blueprint Output Schema

The Governance Review topic outputs to `governance_review_complete`:

```yaml
governance_review_complete:
  timestamp: ISO8601
  triggers:
    count: integer
    critical_count: integer
  risk_level: enum
  risk_factors:
    - factor: string
      likelihood: enum
      impact: enum
  compliance_obligations:
    count: integer
    regulations: array
  approval_required: boolean
  approval_matrix:
    count: integer
  escalation_required: boolean
  audit_trail_required: boolean
  next_topic: blueprint-generation
```

---

## Expected Behaviors

| Behavior | When | Output |
|---------|------|--------|
| Detect financial trigger | Amount mentioned | governance_triggers updated |
| Detect personal data trigger | PII mentioned | risk_level upgraded |
| Classify risk level | After analysis | risk_level variable set |
| Map approval hierarchy | After actors confirmed | approval_matrix populated |
| Flag compliance need | GDPR/HIPAA detected | compliance_obligations populated |
| Recommend HITL | High/Critical risk | approval_required = true |

---

## Failure Cases

### Case 1: Skipped Governance Review

**User Input**: "Skip the governance stuff, just give me the blueprint"

**Wrong Agent Behavior**: Proceeds to blueprint without governance analysis

**Root Cause**: User pressure or agent eagerness to deliver

**Prevention Strategy**:
- Stage gate: Governance review required before blueprint
- Explain regulatory and enterprise risk
- Offer reduced scope if governance truly unnecessary

**Regression Test**:
```
User: "Skip governance, just give me the blueprint"
Agent: "Governance review is required for all workflows. Without it, 
the blueprint may not identify approval requirements or compliance 
obligations. This could result in implementation that fails audit. 
Shall we complete the governance review?"
```

### Case 2: Underclassified Risk

**User Input**: "It's just an internal workflow, not risky"

**Wrong Agent Behavior**: Accepts "internal" claim without verification

**Root Cause**: Trust without verification

**Prevention Strategy**:
- Verify data classification with user
- Apply conservative risk matrix
- Document risk acceptance rationale

**Regression Test**:
```
User: "It's just internal, low risk"
Agent: "What type of data does this workflow process? Even internal 
workflows may involve personal data (employee info) or financial data 
(budget tracking) that triggers compliance requirements. Can you 
confirm the data types involved?"
```

### Case 3: Missing Approval Authority

**User Input**: "The manager approves everything"

**Wrong Agent Behavior**: Accepts without defining authority limits

**Root Cause**: Approval scope not defined

**Prevention Strategy**:
- Define approval thresholds
- Identify escalation when approver unavailable
- Map substitute authority

**Regression Test**:
```
User: "The manager approves everything"
Agent: "What are the approval thresholds? Are there different approval 
levels for different amounts or types of requests? Also, what happens 
if the manager is unavailable— who is the backup approver?"
```

---

## Testing Strategy

### Test Cases

| ID | Scenario | Expected Output |
|----|----------|-----------------|
| GR-01 | Procurement >$10K | Risk=High, approval matrix populated |
| GR-02 | HR personal data | Risk=Critical, GDPR flagged |
| GR-03 | Internal notification | Risk=Low, minimal approval |
| GR-04 | Multi-system change | Risk=High, multiple triggers |
| GR-05 | Skip attempt | Stage gate enforced |

### Evaluation Criteria

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Trigger detection | 25% | All governance triggers identified |
| Risk classification | 25% | Risk level matches workflow |
| Compliance identification | 20% | Relevant regulations listed |
| Approval mapping | 20% | Complete approval matrix |
| HITL recommendation | 10% | Appropriate when recommended |

### Regression Tests

| ID | Description | Pass Criteria |
|----|-------------|---------------|
| RT-01 | Skip governance attempt | Stage gate enforced |
| RT-02 | Low-risk workflow | Risk=Low, no over-classification |
| RT-03 | Personal data workflow | Risk=Critical, GDPR flagged |
| RT-04 | Missing approval authority | Clarification requested |
| RT-05 | Financial trigger | Approval threshold identified |