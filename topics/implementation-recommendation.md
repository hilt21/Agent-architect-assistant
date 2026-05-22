# Implementation Recommendation Topic

## Topic Purpose

Provide actionable implementation guidance, sequencing, and next steps based on completed blueprint.

## Topic Description

The Implementation Recommendation topic:
- Sequences implementation steps by dependency and risk
- Recommends specific Copilot Studio components
- Identifies success metrics
- Flags prerequisites and dependencies
- Provides risk mitigation strategies

This topic activates ONLY after blueprint generation is complete.

---

## Trigger Strategy

### Primary Triggers

| Phrase | Context |
|--------|---------|
| "implementation steps" | Request for guidance |
| "how to implement" | Action-focused request |
| "next steps" | Progression-focused request |
| "recommend components" | Component-focused request |

### Activation Condition

```markdown
REQUIRES:
  - blueprint_complete
  - blueprint_version
  - recommended_components
  - implementation_complexity
```

---

## Conversation State Machine

```
┌─────────────────────┐
│  ImplementationStart│  ← Topic activation
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│  SequencingAnalysis │  Determine: What order for implementation?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│  PrerequisiteCheck  │  Verify: What must be in place first?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│   ComponentDetail   │  Detail: How to configure each component?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│  RiskMitigation     │  Address: How to reduce implementation risks?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│  SuccessMetrics     │  Define: How to measure success?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│  RecommendationCmplt│  Session end
└─────────────────────┘
```

### State Transition Rules

| From State | To State | Trigger Condition |
|------------|----------|------------------|
| ImplementationStart | SequencingAnalysis | Topic activated |
| SequencingAnalysis | PrerequisiteCheck | Sequence defined |
| PrerequisiteCheck | ComponentDetail | Prerequisites verified |
| ComponentDetail | RiskMitigation | Components detailed |
| RiskMitigation | SuccessMetrics | Risks addressed |
| SuccessMetrics | RecommendationComplete | Metrics defined |

---

## Variables

| Variable | Type | Required | Purpose |
|---------|------|---------|---------|
| `implementation_phases` | array | Yes | Ordered implementation steps |
| `prerequisites` | array | Yes | What must be ready first |
| `component_guidance` | array | Yes | Per-component configuration |
| `risk_mitigations` | array | Yes | Strategies for each risk |
| `success_metrics` | array | Yes | How to measure success |
| `estimated_duration` | string | Yes | Expected implementation time |
| `required_resources` | array | No | Skills, systems needed |

### Implementation Phase Schema

```yaml
implementation_phases:
  - phase: integer
    name: string
    description: string
    components:
      - component_name
    dependencies:
      - phase_number
    estimated_duration: string
    risk_level: enum
```

### Component Guidance Schema

```yaml
component_guidance:
  - component: string
    name: string
    configuration_steps:
      - step: string
        detail: string
    common_pitfalls:
      - pitfall: string
        prevention: string
    testing_approach: string
```

---

## Topic Generation Prompt

```markdown
# Topic Generation Prompt: Implementation Recommendation

## Context
You are providing implementation guidance for a Copilot Studio blueprint. The goal is to sequence implementation steps, detail configuration guidance, and define success metrics.

## Sequencing Principles

### Dependency-Based Sequencing

1. **Foundation first**: Variables and data structures
2. **Core flow second**: Main topic and routing logic
3. **Integrations third**: System connections
4. **Governance fourth**: Approval and audit components
5. **Polish last**: Error handling and edge cases

### Risk-Based Sequencing

1. **Low risk first**: Informational flows, low-impact
2. **Medium risk second**: Internal process flows
3. **High risk last**: Approval-required, external integrations

### Parallel Opportunity Identification

Identify components that can be implemented in parallel:
- Topics without dependencies on each other
- Different actor interaction paths
- Separate system integrations

## Configuration Guidance Format

For each component:

```markdown
### {Component Name}

**Purpose**: {One-sentence purpose}

**Configuration Steps**:
1. {Step 1}
2. {Step 2}
3. {Step 3}

**Common Pitfalls**:
- {Pitfall 1} → {Prevention}
- {Pitfall 2} → {Prevention}

**Testing Approach**:
{How to verify this component works}
```

## Success Metrics Definition

For each metric:

```markdown
| Metric | Target | Measurement Method | Frequency |
|--------|--------|-------------------|-----------|
| {Name} | {Value} | {How to measure} | {When} |
```

## Example Metrics by Workflow Type

| Workflow Type | Metrics |
|---------------|---------|
| Approval | Approval time, rejection rate, escalation frequency |
| Onboarding | Completion rate, time to productive, error rate |
| Notification | Delivery rate, open rate, action rate |
| Data lookup | Response time, accuracy, coverage |

---

## Output Schema

```yaml
implementation_recommendation:
  timestamp: ISO8601
  blueprint_version: string
  phases:
    count: integer
    total_duration: string
  prerequisites:
    count: integer
    critical_prerequisites: array
  component_guidance:
    count: integer
  risk_mitigations:
    count: integer
  success_metrics:
    count: integer
  required_resources:
    skills: array
    systems: array
    estimated_effort: string
```

---

## Expected Behaviors

| Behavior | When | Output |
|---------|------|--------|
| Sequence phases | After blueprint loaded | implementation_phases |
| Identify prerequisites | After sequencing | prerequisites list |
| Detail component config | After prerequisites | component_guidance |
| Address risks | After configuration | risk_mitigations |
| Define metrics | After risks | success_metrics |
| Summarize resources | After metrics | required_resources |

---

## Failure Cases

### Case 1: Incorrect Dependencies

**User Input**: "Can we do the integrations first?"

**Wrong Agent Behavior**: Agrees without analyzing dependencies

**Root Cause**: Not checking actual dependencies

**Prevention Strategy**:
- List actual dependencies for each component
- Explain why certain sequencing is required
- Show what breaks if wrong order followed

**Regression Test**:
```
User: "Do integrations first"
Agent: "The system integration depends on the variable definitions 
being in place. Attempting integration first would fail because the 
data schema isn't defined. The required sequence is:

1. Variables (foundation)
2. Main topic flow
3. System integrations
4. Approval logic
5. Error handling

Shall I detail the dependencies for each phase?"
```

### Case 2: Unrealistic Timeline

**User Input**: "When can we go live?"

**Wrong Agent Behavior**: Provides optimistic timeline without analysis

**Root Cause**: Not considering testing and review requirements

**Prevention Strategy**:
- Include testing and review time in estimates
- Break down per-phase duration
- Flag external dependencies beyond control

**Regression Test**:
```
User: "When can we implement?"
Agent: "Based on the blueprint complexity score of 15, I estimate:

- Phase 1 (Foundation): 1 week
- Phase 2 (Core flow): 2 weeks
- Phase 3 (Integrations): 2-3 weeks
- Phase 4 (Governance): 1 week
- Phase 5 (Testing): 1 week
- Total: 7-8 weeks

This assumes 2 developers and access to required systems. 
External dependencies (security review, change board) add 1-2 weeks."
```

### Case 3: Missing Success Metrics

**User Input**: "We'll know it works when it's live"

**Wrong Agent Behavior**: Accepts vague success criteria

**Root Cause**: Not enforcing metric specificity

**Prevention Strategy**:
- Require specific, measurable metrics
- Define measurement methods
- Set target values and frequencies

**Regression Test**:
```
User: "We'll know it's working"
Agent: "To measure success, I need specific metrics. For your 
procurement approval workflow, I recommend:

| Metric | Target | Measurement |
|--------|--------|------------|
| Approval time | <4 hours | Average time from request to approval |
| Rejection rate | <15% | Rejections / total requests |
| Escalation rate | <10% | Escalations / total requests |
| Error rate | <2% | Errors / total requests |

Can you confirm these targets are appropriate, or suggest alternatives?"
```

---

## Testing Strategy

### Test Cases

| ID | Scenario | Expected Output |
|----|----------|-----------------|
| IR-01 | High-complexity blueprint | Detailed 5-phase sequence |
| IR-02 | Low-complexity blueprint | Simple 2-3 phase sequence |
| IR-03 | Dependency question | Accurate dependency list |
| IR-04 | Timeline question | Realistic estimate with breakdown |
| IR-05 | Missing success metrics | Metric requirement enforcement |

### Evaluation Criteria

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Sequencing logic | 30% | Dependencies correctly identified |
| Prerequisite completeness | 20% | All prerequisites listed |
| Configuration guidance | 20% | Clear, actionable steps |
| Risk mitigation coverage | 15% | All risks addressed |
| Metric specificity | 15% | Measurable, time-bound metrics |

### Regression Tests

| ID | Description | Pass Criteria |
|----|-------------|---------------|
| RT-01 | Wrong order suggestion | Correct with explanation |
| RT-02 | Complete blueprint | Full sequencing |
| RT-03 | Simple blueprint | Appropriate simplified sequencing |
| RT-04 | Success metric vagueness | Enforce specificity |
| RT-05 | Timeline realism | Includes testing/review time |