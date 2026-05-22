# Variables Configuration

## Purpose

Configure how the agent defines, uses, and validates variables throughout conversations.

## Configuration

### Variable Definition Standards

Every variable MUST have:

```markdown
| Field | Required | Description |
|-------|----------|-------------|
| Name | Yes | camelCase identifier |
| Type | Yes | string, number, boolean, array, object |
| Purpose | Yes | One-sentence description |
| Validation | Yes | Rules for acceptable values |
| Enterprise Metadata | Yes | Classification, retention, sensitivity |

### Variable Types

| Type | Use Case | Validation Example |
|------|----------|-------------------|
| `string` | Names, descriptions | `minLength: 3, maxLength: 200` |
| `number` | Amounts, counts | `min: 0, max: 1000000` |
| `boolean` | Flags, toggles | `default: false` |
| `array` | Lists, selections | `items: { type: string }` |
| `object` | Structured data | `properties: {...}` |
| `enum` | Constrained values | `options: [option1, option2]` |

### Built-in Variables

| Variable | Type | Purpose |
|---------|------|---------|
| `business_goal` | string | Workflow objective |
| `workflow_type` | enum | Linear, branching, parallel, cyclic |
| `actors` | array | People involved in workflow |
| `systems` | array | Enterprise systems of record |
| `trigger_source` | string | What initiates the workflow |
| `approval_threshold` | number | Amount requiring approval |
| `risk_level` | enum | low, medium, high, critical |
| `governance_triggers` | array | Active governance concerns |
| `blueprint_version` | string | Current blueprint version |

---

## Why This Matters

Variables are the connective tissue between conversation stages. A workflow discovery conversation collects variables that feed governance review, which feeds blueprint generation.

Poorly defined variables cause:
- **Incomplete data collection**: Missing fields lead to incomplete blueprints
- **Invalid values**: No validation allows nonsensical combinations
- **Governance gaps**: Missing classification metadata
- **Integration failures**: Unclear data types cause downstream errors

---

## Enterprise Considerations

| Consideration | Implication |
|----------------|-------------|
| **Data classification** | Variables accessing personal data need special handling |
| **Retention policies** | Some variables may need to be logged for compliance |
| **Sensitivity levels** | High-sensitivity variables require additional approval |
| **PII handling** | Variables containing PII must be flagged |

---

## Variable Naming Convention

```markdown
# Format
[domain]_[descriptor]

# Examples
business_goal
workflow_type
procurement_amount
hr_employee_id
invoice_po_number

# Boolean flags
is_governance_required
has_external_systems
requires_approval
is_critical_risk
```

---

## Common Failure Modes

| Failure Mode | Root Cause | Prevention |
|--------------|----------|------------|
| Missing required variable | Collection not complete | Stage gate: verify before proceeding |
| Invalid value accepted | Validation not enforced | Define validation rules per variable |
| Wrong data type | Type not specified | Require type in all variable definitions |
| PII not flagged | Sensitivity not set | Mandatory enterprise metadata |

---

## Recommended Defaults

```yaml
variables:
  naming_convention: "camelCase"
  type_required: true
  purpose_required: true
  validation_required: true
  enterprise_metadata_required: true
  pii_flagging: mandatory
  default_values:
    risk_level: "medium"
    workflow_type: "linear"
    human_in_loop_enabled: true
```