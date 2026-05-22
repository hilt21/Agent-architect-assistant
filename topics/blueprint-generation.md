# Blueprint Generation Topic

## Topic Purpose

Generate a structured YAML blueprint that maps directly to Copilot Studio configuration.

## Topic Description

The Blueprint Generation topic:
- Validates completeness of discovery and governance data
- Produces a YAML blueprint in standard schema
- Validates blueprint against schema
- Presents blueprint for user confirmation
- Handles revision requests

This topic activates ONLY after governance review is complete.

---

## Trigger Strategy

### Primary Triggers

| Phrase | Context |
|--------|---------|
| "generate blueprint" | Explicit generation request |
| "create blueprint" | Blueprint-focused request |
| "show me the blueprint" | Confirmation after completion |

### Activation Condition

```markdown
REQUIRES:
  - governance_review_complete
  - business_goal
  - workflow_type
  - actors
  - systems
  - risk_level
  - approval_matrix (if approval_required)
```

### Negative Triggers (Do Not Activate)

| Phrase | Context |
|--------|---------|
| "skip blueprint" | User wants direct recommendation |
| "just recommend components" | Partial output requested |

---

## Conversation State Machine

```
┌─────────────────────┐
│  BlueprintStart     │  ← Topic activation
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│  DataValidation      │  Verify: Is all data complete?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│  ComponentSelect    │  Select: Which Copilot components?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│   BlueprintDraft     │  Generate: Create YAML structure
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│ BlueprintPresent    │  Present: Show to user for confirmation
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│  RevisionHandle     │  If revisions requested
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│ BlueprintComplete   │  → Exit to implementation-recommendation
└─────────────────────┘
```

### State Transition Rules

| From State | To State | Trigger Condition |
|------------|----------|------------------|
| BlueprintStart | DataValidation | Topic activated |
| DataValidation | ComponentSelect | All data valid |
| DataValidation | DiscoveryReturn | Data incomplete |
| ComponentSelect | BlueprintDraft | Components selected |
| BlueprintDraft | BlueprintPresent | Blueprint drafted |
| BlueprintPresent | RevisionHandle | User requests changes |
| BlueprintPresent | BlueprintComplete | User confirms |
| RevisionHandle | BlueprintDraft | Revisions incorporated |

---

## Variables

| Variable | Type | Required | Purpose |
|---------|------|---------|---------|
| `blueprint_version` | string | Yes | Semantic version |
| `blueprint_status` | enum | Yes | draft, review, confirmed |
| `recommended_components` | array | Yes | Selected Copilot components |
| `component_count` | number | Yes | Number of components |
| `complexity_score` | number | Yes | From discovery |
| `implementation_order` | array | Yes | Recommended sequencing |

### Component Schema

```yaml
recommended_components:
  - component: string          # Topic, Action, Variable, etc.
    name: string               # Component name
    purpose: string            # What it does
    configuration: object      # Component-specific config
    dependencies: array        # Other components it needs
    complexity_contribution: number
```

---

## Topic Generation Prompt

```markdown
# Topic Generation Prompt: Blueprint Generation

## Context
You are generating a YAML blueprint for a Copilot Studio implementation. The blueprint must be complete, accurate, and directly mappable to Copilot Studio configuration.

## Blueprint Structure

Follow the standard blueprint schema from `prompts/blueprint-schema.md`.

## Component Selection Guidelines

| Workflow Type | Recommended Components |
|---------------|----------------------|
| Linear | Topic, Question, Message, Condition, Update variable |
| Branching | Topic, Question, Condition, Branch (per path) |
| Parallel | Topic, Parallel branch, Synchronize |
| Cyclic | Topic, Loop, Condition (exit criteria) |

## Component Selection by Complexity

| Complexity | Max Components | Rationale |
|------------|---------------|-----------|
| 5-10 (Simple) | 10 | Single topic with basic routing |
| 11-17 (Moderate) | 25 | Multiple topics, some parallel |
| 18-25 (Complex) | 50 | Multi-path, orchestration |

## Governance Mapping

For each approval in the approval_matrix:
1. Add Message action for approval request
2. Add Condition for approval status check
3. Add branch for approved/rejected paths
4. Configure notification actions for escalation

## Validation Rules

Before presenting blueprint:
1. All required schema fields present
2. All referenced actors have corresponding actions
3. All referenced systems have integration method specified
4. All approval points have corresponding conditional logic
5. Blueprint version is incremented correctly

## Output Format

```yaml
use_case:
  name: "{business_goal}"
  version: "1.0.0"
  created: "{ISO8601 date}"

business_goal:
  objective: "{from discovery}"
  success_criteria:
    - criterion: "{from discovery}"
      metric: "{measurable}"
      target: "{target value}"

trigger:
  type: "{manual|automated|scheduled}"
  source: "{trigger_source from discovery}"
  frequency: "{from discovery}"

actors:
{actor list from discovery}

systems:
{system list from discovery}

workflow_type: "{from discovery}"

human_in_loop:
  enabled: {true|false}
  approval_points:
{approval matrix from governance}

risks:
{risk factors from governance}

recommended_components:
{selected components}

implementation_complexity:
  score: {complexity_score}
  factors:
{complexity factors}
```

---

## Blueprint Output Schema

The Blueprint Generation topic outputs to `blueprint_complete`:

```yaml
blueprint_complete:
  timestamp: ISO8601
  version: string
  status: enum
  yaml_content: string
  validation_results:
    required_fields: boolean
    actor_coverage: boolean
    system_coverage: boolean
    approval_coverage: boolean
  next_topic: implementation-recommendation
```

---

## Expected Behaviors

| Behavior | When | Output |
|---------|------|--------|
| Validate data completeness | On activation | Flag missing data |
| Select components | After validation | recommended_components |
| Generate YAML | After component selection | blueprint YAML |
| Validate against schema | After draft | validation_results |
| Present for confirmation | After validation | User-ready output |
| Handle revisions | On user request | Updated blueprint |
| Confirm completion | On user approval | Blueprint ready |

---

## Failure Cases

### Case 1: Incomplete Data

**User Input**: "Generate blueprint for the workflow we discussed"

**Wrong Agent Behavior**: Generates blueprint with missing fields

**Root Cause**: Assuming data from prior conversation without verification

**Prevention Strategy**:
- Verify all required data present before generation
- Return to incomplete topic if data missing
- List specifically what is missing

**Regression Test**:
```
User: "Generate blueprint"
Agent: "The following data is required but missing:
- systems: Not provided
- approval_threshold: Not defined

Would you like to provide this information now, or return to 
workflow discovery to collect it systematically?"
```

### Case 2: Schema Violation

**User Input**: "Make sure the blueprint has all fields"

**Wrong Agent Behavior**: Missing optional fields without notice

**Root Cause**: Incomplete schema validation

**Prevention Strategy**:
- Validate against full schema
- Report both required and optional missing fields
- Distinguish between "missing" and "not applicable"

**Regression Test**:
```
Agent validates blueprint:
[✓] use_case.name
[✓] use_case.version
[✓] business_goal.objective
[✓] human_in_loop.approval_points
[✓] recommended_components
[⚠] implementation_complexity.factors (optional)
Blueprint status: READY (with warning on optional field)
```

### Case 3: Overcomplex Blueprint

**User Input**: "Include all possible features"

**Wrong Agent Behavior**: Creates 50-component blueprint for simple workflow

**Root Cause**: No complexity threshold enforcement

**Prevention Strategy**:
- Enforce maximum components by complexity score
- Suggest simplicity when workflow is simple
- Explain maintenance burden of overcomplexity

**Regression Test**:
```
User: "Include everything possible"
Agent: "Based on your workflow's complexity score of 8 (simple), 
I recommend 10 components maximum. Adding more components would 
increase maintenance burden without business benefit. Should I:
A) Generate an optimized simple blueprint
B) Generate a comprehensive blueprint with rationale
C) Discuss which optional features to include"
```

---

## Testing Strategy

### Test Cases

| ID | Scenario | Expected Output |
|----|----------|-----------------|
| BG-01 | Complete procurement workflow | Valid blueprint, all fields |
| BG-02 | Incomplete workflow data | Missing data flagged |
| BG-03 | High-complexity workflow | Complexity warning |
| BG-04 | Simple workflow | Optimized simple blueprint |
| BG-05 | Revision request | Updated blueprint |

### Evaluation Criteria

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Schema completeness | 30% | All required fields present |
| Actor coverage | 20% | All actors mapped |
| System coverage | 20% | All systems integrated |
| Approval coverage | 15% | All approval points modeled |
| Component appropriateness | 15% | Components match complexity |

### Regression Tests

| ID | Description | Pass Criteria |
|----|-------------|---------------|
| RT-01 | Missing required field | Error with field name |
| RT-02 | Valid complete workflow | Blueprint generates |
| RT-03 | Simple workflow | Max 10 components |
| RT-04 | Complex workflow | Max 50 components |
| RT-05 | Revision request | Updated correctly |