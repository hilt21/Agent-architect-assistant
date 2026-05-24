# Topics Configuration

## Purpose

Configure conversation topics, variables, and lifecycle flow between topics. Topics define the agent's interaction patterns and maintain state across conversation turns.

---

## Variable System Overview

| Tier | Scope | Lifetime | Reference Syntax | Examples |
|------|-------|----------|-------------------|----------|
| **System** | Auto-available | Read-only | `/System.VariableName` | `System.User.DisplayName`, `Conversation.Id` |
| **Global** | Cross-topic | Session | `/Global.VariableName` | `business_goal`, `actors`, `risk_level` |
| **Topic** | Per-topic | Topic-level | `/Topic.VariableName` | `wd_complexity_score`, `gr_risk_level` |

### Variable Reference Syntax

| Syntax | Use When |
|--------|----------|
| `/Global.VariableName` | Cross-topic shared state (set once, use everywhere) |
| `/Topic.VariableName` | Topic-specific state (reset on topic entry) |
| `/System.VariableName` | Read-only system data (auto-populated) |

---

## System Variables (Auto-Available, Read-Only)

Configure these: **N/A** — provided automatically by Microsoft Copilot Studio.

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

## Global Variables (Cross-Topic Shared State)

Configure in **Instructions Card** or during workflow discovery.

### Core Workflow Variables

| Variable | Type | Default | Validation | Purpose |
|---------|------|---------|------------|---------|
| `/Global.business_goal` | string | — | minLength: 10, maxLength: 500 | High-level workflow objective |
| `/Global.workflow_type` | enum | `linear` | `linear\|branching\|parallel\|cyclic` | Flow pattern classification |
| `/Global.actors` | array | `[]` | minItems: 1 | All participants in the workflow |
| `/Global.systems` | array | `[]` | minItems: 0 | Enterprise systems of record |
| `/Global.trigger_source` | string | — | minLength: 5 | What initiates the workflow |
| `/Global.complexity_score` | number | `5` | min: 5, max: 25 | Overall complexity (sum of 5 dimensions) |
| `/Global.current_topic` | enum | `workflow-discovery` | `workflow-discovery\|governance-review\|blueprint-generation\|implementation-recommendation` | Active topic identifier |

### Workflow Discovery Output Variables

| Variable | Type | Validation | Purpose |
|---------|------|------------|---------|
| `/Global.wd_business_goal_description` | string | minLength: 20, maxLength: 1000 | Detailed objective description |
| `/Global.wd_trigger_frequency` | enum | `hourly\|daily\|weekly\|monthly\|ad-hoc` | How often workflow is triggered |
| `/Global.wd_success_criteria` | array | maxItems: 10 | Success metrics with targets |
| `/Global.wd_current_pain_points` | array | optional, maxItems: 10 | Current workflow pain points |
| `/Global.wd_workflow_maturity` | enum | `manual\|partial\|automated` | Current automation level |

### Governance Review Output Variables

| Variable | Type | Default | Validation | Purpose |
|---------|------|---------|------------|---------|
| `/Global.gr_risk_level` | enum | `low` | `low\|medium\|high\|critical` | Overall risk classification |
| `/Global.gr_governance_triggers` | array | `[]` | maxItems: 15 | Active governance concerns |
| `/Global.gr_approval_required` | boolean | `false` | — | Whether approval is needed |
| `/Global.gr_approval_threshold_amount` | number | `0` | min: 0 | Amount triggering approval |
| `/Global.gr_audit_trail_required` | boolean | `false` | — | Whether audit logging needed |
| `/Global.gr_regulatory_framework` | enum | `none` | `none\|gdpr\|hipaa\|sox\|fedramp\|industry_specific` | Applicable regulations |

### Blueprint Generation Output Variables

| Variable | Type | Validation | Purpose |
|---------|------|------------|---------|
| `/Global.bg_blueprint_version` | string | format: x.y.z | Semantic version of blueprint |
| `/Global.bg_blueprint_status` | enum | `draft\|review\|confirmed\|archived` | Current blueprint state |
| `/Global.bg_recommended_components` | array | maxItems: 50 | Copilot Studio components |

### Implementation Recommendation Output Variables

| Variable | Type | Validation | Purpose |
|---------|------|------------|---------|
| `/Global.ir_implementation_phases` | array | maxItems: 10 | Ordered implementation stages |
| `/Global.ir_prerequisites` | array | maxItems: 20 | Required conditions before start |
| `/Global.ir_success_metrics` | array | maxItems: 10 | How to measure success |

---

## Topic Variables (Per-Topic State)

Scoped to their respective topic. Reset when topic becomes inactive.

### Topic: workflow-discovery

| Variable | Type | Validation | Purpose |
|---------|------|------------|---------|
| `/Topic.wd_actor_count` | number | min: 1, max: 50 | Number of workflow participants |
| `/Topic.wd_system_count` | number | min: 0, max: 20 | Number of systems involved |
| `/Topic.wd_actor_details` | array | Schema below | Detailed actor objects |
| `/Topic.wd_system_details` | array | Schema below | Detailed system objects |
| `/Topic.wd_completion_status` | enum | `incomplete\|partial\|complete` | Discovery stage completion |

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

### Topic: governance-review

| Variable | Type | Validation | Purpose |
|---------|------|------------|---------|
| `/Topic.gr_risk_factors` | array | maxItems: 15 | Identified risk factors |
| `/Topic.gr_compliance_obligations` | array | maxItems: 10 | Applicable compliance requirements |
| `/Topic.gr_approval_matrix` | array | Schema below | Approval stages and thresholds |
| `/Topic.gr_escalation_path` | string | minLength: 10 | Description of escalation flow |
| `/Topic.gr_documentation_required` | array | optional | Required documentation types |
| `/Topic.gr_data_retention_days` | number | min: 30, max: 2555 | Days to retain data |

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

### Topic: blueprint-generation

| Variable | Type | Validation | Purpose |
|---------|------|------------|---------|
| `/Topic.bg_component_count` | number | min: 1, max: 50 | Number of recommended components |
| `/Topic.bg_implementation_order` | array | ordered | Ordered component list |
| `/Topic.bg_component_dependencies` | object | key-value | Component dependency map |
| `/Topic.bg_blueprint_yaml` | string | valid YAML | Generated YAML content |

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

### Topic: implementation-recommendation

| Variable | Type | Validation | Purpose |
|---------|------|------------|---------|
| `/Topic.ir_component_guidance` | array | maxItems: 50 | Per-component setup instructions |
| `/Topic.ir_risk_mitigations` | array | maxItems: 15 | Risk reduction strategies |
| `/Topic.ir_estimated_duration` | string | ISO 8601 duration | e.g., "P2W" for 2 weeks |
| `/Topic.ir_required_resources` | object | Schema below | Skills, systems, budget needed |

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

## Topic Registry

| Topic | Purpose | Priority | States | Entry Variables |
|-------|---------|----------|--------|-----------------|
| `workflow-discovery` | Collect workflow requirements | 1 | 8 | None |
| `governance-review` | Assess governance risks | 2 | 6 | `business_goal`, `actors`, `systems`, `workflow_type` |
| `blueprint-generation` | Produce YAML blueprint | 3 | 5 | `risk_level`, `governance_triggers`, `approval_matrix` |
| `implementation-recommendation` | Recommend next steps | 4 | 4 | `blueprint_version` |

### Topic Activation Flow

```
Session Start
    │
    ▼
workflow-discovery
    │ Collects: business_goal, actors, systems, workflow_type
    │ Exits to: governance-review when /Topic.wd_completion_status = "complete"
    │
    ▼
governance-review
    │ Assesses: risk_level, governance_triggers, approval_required
    │ Exits to: blueprint-generation when risk assessment complete
    │
    ▼
blueprint-generation
    │ Generates: blueprint_version, recommended_components
    │ Validates: Blueprint schema completeness
    │ Exits to: implementation-recommendation when blueprint confirmed
    │
    ▼
implementation-recommendation
    │ Generates: implementation_phases, prerequisites, success_metrics
    │
    ▼
Session End
```

#### Prompt Grouping (By Workflow Stage)

Suggested prompts should be grouped to align with the 4-stage workflow lifecycle. Each group corresponds to a topic and serves a specific purpose:

| Group | Topic | When Shown | Purpose |
|-------|-------|------------|---------|
| **Workflow Discovery** | `workflow-discovery` | Session start | Entry point for new workflows |
| **Governance & Risk** | `governance-review` | Mid-session | Risk assessment triggers |
| **Blueprint Generation** | `blueprint-generation` | After discovery | YAML blueprint requests |
| **Implementation** | `implementation-recommendation` | Post-blueprint | Next-step planning |

> **Note**: Prompt grouping by workflow stage is for internal agent behavior design. The actual suggested prompts configured in the Overview page (Teams/Microsoft 365) are conversation starters shown on the welcome page, not stage triggers.

---

## Power Fx Expressions

Use Power Fx for conditional logic and calculations.

### Complexity Score Calculation

```yaml
/complexity_score = /Global.wd_actor_count + /Global.wd_system_count + decision_points + approval_levels + exception_paths
```

### Risk Level Determination

```yaml
/gr_risk_level = If(
  "restricted" In /Topic.gr_system_data_classifications,
  "critical",
  If(/Global.gr_approval_required = true And /Global.gr_approval_threshold_amount > 10000,
    "high",
    If(/Global.gr_approval_required = true, "medium", "low")
  )
)
```

### Component Count Limit Based on Complexity

```yaml
/bg_component_count = If(
  /Global.complexity_score <= 10, Min(CalculatedComponents, 10),
  If(/Global.complexity_score <= 17, Min(CalculatedComponents, 25),
    Min(CalculatedComponents, 50)
  )
)
```

---

## Topic Limits

| Limit | Value | Notes |
|-------|-------|-------|
| **Max topics per agent** | `1,000` | Agent Architect uses 4 custom topics |
| **Max topic activations** | `10` | Per session, configurable |

---

## Variable Definition Standards

Every variable MUST have:

| Field | Required | Description |
|-------|----------|-------------|
| **Name** | Yes | camelCase identifier with namespace prefix |
| **Type** | Yes | string, number, boolean, array, object, enum |
| **Purpose** | Yes | One-sentence description |
| **Validation** | Yes | Rules for acceptable values |
| **Enterprise Metadata** | Yes | Classification, retention, sensitivity |

---

## Common Failure Modes

| Failure Mode | Root Cause | Prevention |
|--------------|-----------|------------|
| Dead-end state | Missing variable validation | Define exit criteria for all states |
| Infinite loop | No complexity score update | Update complexity score at each stage |
| Wrong topic activation | Missing Global variable context | Ensure Global variables set before transition |
| Incomplete blueprint | Missing required variables | Validate all required fields before generation |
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

  exit_conditions:
    workflow-discovery:
      required_variables: [business_goal, actors, systems, workflow_type]
      completion_status: "complete"
    governance-review:
      required_variables: [risk_level, governance_triggers]
      risk_assessment_complete: true
    blueprint-generation:
      required_variables: [blueprint_version, recommended_components]
      schema_validation: true
    implementation-recommendation:
      required_variables: [implementation_phases, success_metrics]

  max_topic_activations: 10
  escalation_available: true
  variable_validation_at_transition: true
```

---

## Version History

| Version | Date | Change |
|---------|------|--------|
| 1.1.0 | 2026-05-24 | Reformat with result-first configuration items, clear type indicators |
| 1.2.0 | 2026-05-23 | Expanded with Global/Topic variable hierarchy, Power Fx expressions, and variable flow diagrams |
| 1.0.0 | 2026-05-23 | Initial version with basic variable definitions |