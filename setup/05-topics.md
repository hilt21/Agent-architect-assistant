# Topics Configuration

## Purpose

Configure the conversation topics that define the agent's interaction patterns, including the variables used across topics and the lifecycle flow between topics.

---

## Variable System Overview

Agent Architect uses a **hierarchical variable system** with three tiers:

| Tier | Scope | Lifetime | Examples |
|------|-------|----------|----------|
| **System Variables** | Auto-available | Read-only | `System.User.DisplayName`, `Conversation.Id` |
| **Global Variables** | Cross-topic | Session | `/Global.business_goal`, `/Global.actors` |
| **Topic Variables** | Per-topic | Topic-level | `/Topic.wd_complexity_score`, `/Topic.gr_risk_level` |

### Variable Reference Syntax

In Instructions, reference variables using `/`:
- **Global**: `/Global.VariableName` — cross-topic shared state
- **Topic**: `/Topic.VariableName` — topic-specific state
- **System**: `/System.VariableName` — read-only system data

---

## Global Variables (Cross-Topic Shared State)

These variables are shared across all topics and maintain session continuity:

### Core Workflow Variables

| Variable | Type | Purpose | Validation |
|----------|------|---------|------------|
| `/Global.business_goal` | string | High-level workflow objective | minLength: 10, maxLength: 500 |
| `/Global.workflow_type` | enum | Flow pattern classification | `linear\|branching\|parallel\|cyclic` |
| `/Global.actors` | array | All participants in the workflow | minItems: 1 |
| `/Global.systems` | array | Enterprise systems of record | minItems: 0 |
| `/Global.trigger_source` | string | What initiates the workflow | minLength: 5 |
| `/Global.complexity_score` | number | Overall complexity (5-25) | min: 5, max: 25 |
| `/Global.current_topic` | enum | Active topic identifier | `workflow-discovery\|governance-review\|blueprint-generation\|implementation-recommendation` |

### Workflow Discovery Output Variables

| Variable | Type | Purpose | Validation |
|----------|------|---------|------------|
| `/Global.wd_business_goal_description` | string | Detailed objective description | minLength: 20, maxLength: 1000 |
| `/Global.wd_trigger_frequency` | enum | How often workflow is triggered | `hourly\|daily\|weekly\|monthly\|ad-hoc` |
| `/Global.wd_success_criteria` | array | Success metrics with targets | maxItems: 10 |
| `/Global.wd_current_pain_points` | array | Current workflow pain points | optional, maxItems: 10 |
| `/Global.wd_workflow_maturity` | enum | Current automation level | `manual\|partial\|automated` |

### Governance Review Output Variables

| Variable | Type | Purpose | Validation |
|----------|------|---------|------------|
| `/Global.gr_risk_level` | enum | Overall risk classification | `low\|medium\|high\|critical` |
| `/Global.gr_governance_triggers` | array | Active governance concerns | maxItems: 15 |
| `/Global.gr_approval_required` | boolean | Whether approval is needed | default: false |
| `/Global.gr_approval_threshold_amount` | number | Amount triggering approval | min: 0 |
| `/Global.gr_audit_trail_required` | boolean | Whether audit logging needed | default: false |
| `/Global.gr_regulatory_framework` | enum | Applicable regulations | `none\|gdpr\|hipaa\|sox\|fedramp\|industry_specific` |

### Blueprint Generation Output Variables

| Variable | Type | Purpose | Validation |
|----------|------|---------|------------|
| `/Global.bg_blueprint_version` | string | Semantic version of blueprint | format: x.y.z |
| `/Global.bg_blueprint_status` | enum | Current blueprint state | `draft\|review\|confirmed\|archived` |
| `/Global.bg_recommended_components` | array | Copilot Studio components | maxItems: 50 |

### Implementation Recommendation Output Variables

| Variable | Type | Purpose | Validation |
|----------|------|---------|------------|
| `/Global.ir_implementation_phases` | array | Ordered implementation stages | maxItems: 10 |
| `/Global.ir_prerequisites` | array | Required conditions before start | maxItems: 20 |
| `/Global.ir_success_metrics` | array | How to measure success | maxItems: 10 |

---

## Topic Variables (Per-Topic State)

Topic variables are scoped to their respective topic and are not shared.

### Topic: Workflow Discovery

| Variable | Type | Purpose | Reference |
|---------|------|---------|-----------|
| `/Topic.wd_actor_count` | number | Number of workflow participants | min: 1, max: 50 |
| `/Topic.wd_system_count` | number | Number of systems involved | min: 0, max: 20 |
| `/Topic.wd_actor_details` | array | Detailed actor objects | Schema: see Actor Details |
| `/Topic.wd_system_details` | array | Detailed system objects | Schema: see System Details |
| `/Topic.wd_completion_status` | enum | Discovery stage completion | `incomplete\|partial\|complete` |

#### Actor Details Schema

```yaml
wd_actor_details:
  - name: string                    # Role name (e.g., "Requester", "Manager")
    type: enum                       # human | system | api | bot
    participation: enum            # initiator | contributor | approver | observer | reviewer
    decision_authority: boolean     # Can make decisions
    approval_required: boolean      # Needs to approve
    notification_required: boolean # Needs to be notified
    fallback_actor: string         # Backup approver role
```

#### System Details Schema

```yaml
wd_system_details:
  - name: string                    # System name
    type: enum                       # CRM | ERP | HRIS | helpdesk | custom | none
    integration_method: enum        # api | ui_automation | database | file_export | none
    data_classification: enum      # public | internal | confidential | restricted
    copilot_ready: boolean         # Ready for copilot integration
    authentication_method: enum   # sso | api_key | oauth | basic | none
    api_availability: enum         # full | limited | none
```

### Topic: Governance Review

| Variable | Type | Purpose | Reference |
|---------|------|---------|-----------|
| `/Topic.gr_risk_factors` | array | Identified risk factors | maxItems: 15 |
| `/Topic.gr_compliance_obligations` | array | Applicable compliance requirements | maxItems: 10 |
| `/Topic.gr_approval_matrix` | array | Approval stages and thresholds | Schema: see Approval Matrix |
| `/Topic.gr_escalation_path` | string | Description of escalation flow | minLength: 10 |
| `/Topic.gr_documentation_required` | array | Required documentation types | optional |
| `/Topic.gr_data_retention_days` | number | Days to retain data | min: 30, max: 2555 |

#### Governance Trigger Schema

```yaml
gr_governance_triggers:
  - trigger: string           # Identifier (e.g., "financial_amount", "personal_data")
    data_type: string         # Data category (e.g., "currency", "PII", "health_record")
    risk_level: enum         # low | medium | high | critical
    mitigation_required: string
    applicable_regulation: string
```

#### Approval Matrix Schema

```yaml
gr_approval_matrix:
  - stage: string             # Stage name (e.g., "Initial Review", "Final Approval")
    approver_role: string    # Required role (e.g., "Manager", "Director")
    approval_threshold: any  # Amount, risk_score, or complexity threshold
    escalation_role: string   # Backup approver role
    escalation_timeout: string # Duration (e.g., "24h", "48h", "5d")
    delegation_allowed: boolean
```

### Topic: Blueprint Generation

| Variable | Type | Purpose | Reference |
|---------|------|---------|-----------|
| `/Topic.bg_component_count` | number | Number of recommended components | min: 1, max: 50 |
| `/Topic.bg_implementation_order` | array | Ordered component list | ordered |
| `/Topic.bg_component_dependencies` | object | Component dependency map | key-value |
| `/Topic.bg_blueprint_yaml` | string | Generated YAML content | valid YAML |

#### Component Schema

```yaml
bg_recommended_components:
  - component: string          # Component type (Topic, Action, Condition, etc.)
    name: string               # Display name
    purpose: string            # Functional description
    configuration: object     # Component-specific settings
    dependencies: array        # Dependent component names
    complexity_contribution: number
    estimated_effort_hours: number
```

### Topic: Implementation Recommendation

| Variable | Type | Purpose | Reference |
|---------|------|---------|-----------|
| `/Topic.ir_component_guidance` | array | Per-component setup instructions | maxItems: 50 |
| `/Topic.ir_risk_mitigations` | array | Risk reduction strategies | maxItems: 15 |
| `/Topic.ir_estimated_duration` | string | ISO 8601 duration format | e.g., "P2W" for 2 weeks |
| `/Topic.ir_required_resources` | object | Skills, systems, budget needed | Schema: see Resources |

#### Implementation Phase Schema

```yaml
ir_implementation_phases:
  - phase: integer             # Phase number (1-based)
    name: string              # Phase name (e.g., "Foundation")
    description: string      # What this phase does
    components: array        # Component names to implement
    dependencies: array       # Phase numbers this depends on
    estimated_duration: string # ISO 8601 duration
    risk_level: enum         # low | medium | high
    parallel_capable: boolean # Can run concurrently with other phases
```

#### Resources Schema

```yaml
ir_required_resources:
  skills: array              # Required skills (e.g., ["Power Fx", "Dataverse"])
  systems: array             # Systems to access
  budget_range: string       # e.g., "$10,000-$25,000"
  team_size: string          # e.g., "2-3 FTE"
```

---

## System Variables (Auto-Available)

These are read-only variables automatically provided by Microsoft Copilot Studio:

| Variable | Type | Description |
|---------|------|-------------|
| `/System.Conversation.Id` | string | Unique conversation identifier |
| `/System.Conversation.InTestMode` | boolean | Whether in test canvas |
| `/System.Bot.Id` | string | Agent's unique identifier |
| `/System.Bot.Name` | string | Agent's display name |
| `/System.Bot.EnvironmentId` | string | Environment identifier |
| `/System.User.DisplayName` | string | User's display name |
| `/System.User.Id` | string | User's unique identifier |
| `/System.Activity.Input` | string | User's most recent message |
| `/System.Activity.Channel` | string | Channel name (web, Teams, etc.) |
| `/System.Now` | datetime | Current timestamp |

---

## Power Fx Expressions

Power Fx expressions can combine variables for conditional logic and calculations.

### Workflow Discovery Expressions

```yaml
# Complexity score calculation
/complexity_score = /Global.wd_actor_count + /Global.wd_system_count + decision_points + approval_levels + exception_paths

# Workflow type auto-detection
/workflow_type = If(
  /Global.wd_trigger_frequency = "ad-hoc" And /Global.wd_workflow_maturity = "manual",
  "linear",
  If(branching_required = true, "branching", "linear")
)
```

### Governance Review Expressions

```yaml
# Risk level determination
/gr_risk_level = If(
  "restricted" In /Topic.gr_system_data_classifications,
  "critical",
  If(/Global.gr_approval_required = true And /Global.gr_approval_threshold_amount > 10000,
    "high",
    If(/Global.gr_approval_required = true, "medium", "low")
  )
)

# Approval matrix requirement
/gr_approval_required = Or(
  /Global.gr_approval_threshold_amount > 0,
  "PII" In /Topic.gr_governance_triggers[*].data_type,
  "financial" In /Topic.gr_governance_triggers[*].data_type
)
```

### Blueprint Generation Expressions

```yaml
# Component count limit based on complexity
/bg_component_count = If(
  /Global.complexity_score <= 10,
  Min(CalculatedComponents, 10),
  If(/Global.complexity_score <= 17,
    Min(CalculatedComponents, 25),
    Min(CalculatedComponents, 50)
  )
)

# Blueprint version increment
/bg_blueprint_version = Concatenate(
  Major, ".",
  Minor, ".",
  Patch + 1
)
```

### Implementation Recommendation Expressions

```yaml
# Phase count based on complexity
/ir_phase_count = If(
  /Global.complexity_score <= 10, 2,  # Simple: Foundation + Core Flow
  If(/Global.complexity_score <= 17, 3, 5)  # Moderate: + Integrations, Complex: + Governance + Polish
)

# Duration estimation
/ir_estimated_duration = Concatenate(
  "P",
  /Global.complexity_score * 3,  # 3 days per complexity point
  "D"
)
```

---

## Topic Registry

| Topic | Purpose | Priority | States | Entry Variables |
|-------|---------|----------|--------|-----------------|
| `workflow-discovery` | Collect workflow requirements | 1 | 8 | None |
| `governance-review` | Assess governance risks | 2 | 6 | `business_goal`, `actors`, `systems`, `workflow_type` |
| `blueprint-generation` | Produce YAML blueprint | 3 | 5 | `risk_level`, `governance_triggers`, `approval_matrix` |
| `implementation-recommendation` | Recommend next steps | 4 | 4 | `blueprint_version` |

### Topic Activation Rules

```
┌─────────────────────────────────────────────────────────────┐
│ Session Start                                               │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ workflow-discovery                                          │
│ REQUIRES: None                                              │
│ COLLECTS: /Global.business_goal, /Global.actors,          │
│           /Global.systems, /Global.workflow_type,          │
│           /Topic.wd_completion_status                       │
│ EXITS TO: governance-review (when /Topic.wd_completion_     │
│           status = "complete")                             │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ governance-review                                           │
│ REQUIRES: /Global.business_goal, /Global.actors,           │
│           /Global.systems, /Global.workflow_type            │
│ ASSESSES: /Global.gr_risk_level, /Global.gr_governance_    │
│           triggers, /Global.gr_approval_required           │
│ EXITS TO: blueprint-generation (when risk assessment       │
│           complete)                                         │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ blueprint-generation                                        │
│ REQUIRES: /Global.gr_risk_level, /Global.gr_governance_    │
│           triggers, /Global.gr_approval_matrix             │
│ GENERATES: /Global.bg_blueprint_version,                   │
│            /Global.bg_recommended_components               │
│ VALIDATES: Blueprint schema completeness                    │
│ EXITS TO: implementation-recommendation (when blueprint    │
│           confirmed)                                        │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ implementation-recommendation                               │
│ REQUIRES: /Global.bg_blueprint_version                      │
│ GENERATES: /Global.ir_implementation_phases,               │
│            /Global.ir_prerequisites, /Global.ir_success_    │
│            metrics                                         │
│ EXITS TO: Session End                                      │
└─────────────────────────────────────────────────────────────┘
```

---

## Variable Flow Diagram

```
WORKFLOW DISCOVERY                    GOVERNANCE REVIEW
─────────────────────────────────    ─────────────────────────────────
/Topic.wd_actor_count ──────────────► /Global.actors (consolidated)
/Topic.wd_system_count ─────────────► /Global.systems (consolidated)
/Topic.wd_completion_status ───────► /Global.current_topic = "governance-review"
/Topic.wd_complexity_score ─────────► /Global.complexity_score

GOVERNANCE REVIEW                     BLUEPRINT GENERATION
─────────────────────────────────    ─────────────────────────────────
/Global.gr_risk_level ───────────────► /Global.gr_risk_level
/Global.gr_governance_triggers ──────► /Global.gr_governance_triggers
/Global.gr_approval_required ────────► /Global.gr_approval_required
/Global.gr_approval_matrix ─────────► /Global.gr_approval_matrix

BLUEPRINT GENERATION                  IMPLEMENTATION RECOMMENDATION
─────────────────────────────────    ─────────────────────────────────
/Global.bg_blueprint_version ───────► /Global.bg_blueprint_version
/Global.bg_recommended_components ──► /Global.bg_recommended_components
/Topic.bg_component_count ──────────► /Global.ir_prerequisites (derived)
```

---

## Topic Limit

Microsoft Copilot Studio supports a maximum of **1,000 topics** per agent. Agent Architect uses exactly **4 custom topics** plus system topics.

---

## Variable Definition Standards

Every variable in topics MUST have:

| Field | Required | Description |
|-------|----------|-------------|
| **Name** | Yes | camelCase identifier with namespace prefix |
| **Type** | Yes | string, number, boolean, array, object, enum |
| **Purpose** | Yes | One-sentence description |
| **Validation** | Yes | Rules for acceptable values |
| **Enterprise Metadata** | Yes | Classification, retention, sensitivity |

### Built-in Variables (Original Set)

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

Variables enable:
1. **Context continuity** — Data persists across conversation turns
2. **Stage gates** — Variables control topic transitions
3. **Conditional logic** — Power Fx expressions route based on values
4. **Schema validation** — Output completeness enforced
5. **Blueprint generation** — Variables populate YAML templates

---

## Topic Design Principles

| Principle | Implementation |
|-----------|----------------|
| **Single responsibility** | Each topic has one clear purpose |
| **Complete states** | All states have defined transitions |
| **Explicit triggers** | Every transition has named trigger conditions |
| **Named outputs** | Each topic outputs to a specific schema |
| **Variable validation** | Required variables enforced before topic exit |

---

## Enterprise Considerations

| Consideration | Implication |
|---------------|-------------|
| **Variable versioning** | Changes require regression testing |
| **Data classification** | Variables containing PII require special handling |
| **Audit requirements** | Variable changes should be logged for governance-sensitive workflows |
| **Session persistence** | Long-running sessions may need variable timeout handling |

---

## Common Failure Modes

| Failure Mode | Root Cause | Prevention |
|--------------|-----------|------------|
| Dead-end state | Missing variable validation | Define exit criteria for all states |
| Infinite loop | No complexity score update | Update complexity score at each stage |
| Wrong topic activation | Missing Global variable context | Ensure Global variables are set before topic transition |
| Incomplete blueprint | Missing required variables | Validate all required fields before blueprint generation |
| Premature governance | Variables not yet set | Use stage gates to enforce order |

---

## Recommended Defaults

```yaml
topics:
  default_activation: "workflow-discovery"
  topic_completion_required: true

  global_variables:
    - business_goal
    - workflow_type
    - actors
    - systems
    - trigger_source
    - complexity_score
    - current_topic
    - gr_risk_level
    - gr_governance_triggers
    - gr_approval_required
    - bg_blueprint_version
    - bg_blueprint_status
    - bg_recommended_components
    - ir_implementation_phases
    - ir_prerequisites
    - ir_success_metrics

  topic_variables:
    workflow-discovery:
      - wd_actor_count
      - wd_system_count
      - wd_actor_details
      - wd_system_details
      - wd_completion_status
      - wd_trigger_frequency
      - wd_success_criteria
      - wd_current_pain_points
      - wd_workflow_maturity
    governance-review:
      - gr_risk_factors
      - gr_compliance_obligations
      - gr_approval_matrix
      - gr_escalation_path
      - gr_documentation_required
      - gr_data_retention_days
    blueprint-generation:
      - bg_component_count
      - bg_implementation_order
      - bg_component_dependencies
      - bg_blueprint_yaml
    implementation-recommendation:
      - ir_component_guidance
      - ir_risk_mitigations
      - ir_estimated_duration
      - ir_required_resources

  exit_conditions:
    workflow-discovery:
      required_variables:
        - business_goal
        - actors
        - systems
        - workflow_type
      completion_status: "complete"
    governance-review:
      required_variables:
        - risk_level
        - governance_triggers
      risk_assessment_complete: true
    blueprint-generation:
      required_variables:
        - blueprint_version
        - recommended_components
      schema_validation: true
    implementation-recommendation:
      required_variables:
        - implementation_phases
        - success_metrics

  max_topic_activations: 10
  escalation_available: true
  variable_validation_at_transition: true
```

---

## Version History

| Version | Date | Change |
|---------|------|--------|
| 1.2.0 | 2026-05-23 | Expanded with Global/Topic variable hierarchy, Power Fx expressions, and variable flow diagrams |
| 1.1.0 | 2026-05-23 | Updated to reflect real Copilot Studio Agent Overview page structure |
| 1.0.0 | 2026-05-23 | Initial version with basic variable definitions |