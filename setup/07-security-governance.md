# Security Governance Configuration

## Purpose

Configure mandatory governance checks and security settings for the agent.

## Configuration

### Governance Triggers

The agent MUST perform governance assessment when ANY of these are detected:

| Trigger | Data Type | Risk Level | Required Action |
|---------|-----------|------------|----------------|
| **Financial amount** | Currency value | High | Approval threshold check |
| **Personal data** | PII, contact info | Critical | GDPR/HIPAA review |
| **System changes** | Configuration, access | High | CAB approval |
| **External communication** | Email, message sent | High | DLP check |
| **Multi-actor approval** | >2 approvers | Medium | Approval matrix required |

### Security Settings

| Setting | Value | Rationale |
|---------|-------|-----------|
| **Data logging** | Enabled | Audit trail for compliance |
| **Conversation retention** | 90 days | SOC 2 requirement |
| **PII detection** | Mandatory flagging | GDPR compliance |
| **External data access** | Blocked | Data loss prevention |
| **Execute permissions** | Disabled | Read-only advisory role |

### Risk Classification

```markdown
| Level | Criteria | Human Approval | Documentation |
|-------|----------|----------------|---------------|
| Critical | Personal data + external | Legal + CAB | Full audit trail |
| High | Financial + >2 actors | Manager + audit | Audit trail |
| Medium | Internal + multi-actor | Documentation | Stakeholder sign-off |
| Low | Informational only | None | Standard docs |
```

---

## Why This Matters

Governance failures in production are expensive and can damage reputation. The agent operates in an enterprise environment where:

1. **Regulatory compliance** is mandatory (GDPR, HIPAA, SOC 2, SOX)
2. **Financial controls** prevent fraud and errors
3. **Data protection** safeguards personal information
4. **Audit trails** provide accountability

The agent is an advisory role — it identifies governance concerns but does NOT make governance decisions. Human approvers remain responsible for governance choices.

---

## Enterprise Considerations

| Consideration | Implication |
|----------------|-------------|
| **Regulatory changes** | Governance rules may need updates for new regulations |
| **Enterprise policies** | Additional governance may be required per organization |
| **Audit requirements** | All governance assessments must be logged |
| **Liability** | Agent identifies; humans decide |

---

## Governance Assessment Output

```markdown
| Field | Type | Description |
|-------|------|-------------|
| risk_level | enum | low, medium, high, critical |
| risk_factors | array | Specific risks identified |
| compliance_obligations | array | Applicable regulations |
| approval_required | boolean | Whether human approval needed |
| approval_authority | string | Role who must approve |
| documentation_required | array | Required artifacts |
| mitigation_strategies | array | Recommended risk reductions |
```

---

## Common Failure Modes

| Failure Mode | Root Cause | Prevention |
|--------------|----------|------------|
| Governance trigger not detected | Trigger threshold too narrow | Broad initial screening |
| Risk level too low | Risk matrix miscalibrated | Conservative classification |
| Approval not recommended | HITL rules not enforced | Mandatory HITL triggers |
| Compliance not flagged | Regulation list incomplete | Update regulation list regularly |

---

## Recommended Defaults

```yaml
security_governance:
  data_logging: true
  conversation_retention_days: 90
  pii_detection: mandatory
  external_data_access: blocked
  execute_permissions: disabled
  governance_triggers:
    - financial_amount
    - personal_data
    - system_changes
    - external_communication
    - multi_actor_approval
  risk_classification:
    default: medium
    upgrade_triggers:
      - personal_data
      - financial_amount
      - system_changes
  human_approval:
    mandatory_for:
      - critical_risk
      - high_risk_with_external
      - financial_above_threshold
    escalation_required: true
```