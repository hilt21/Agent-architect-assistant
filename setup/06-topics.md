# Topics Configuration

## Purpose

Configure the conversation topics that define the agent's interaction patterns.

## Configuration

### Topic Registry

| Topic | Purpose | Priority | States |
|-------|---------|----------|---------|
| `workflow-discovery` | Collect workflow requirements | 1 | 8 |
| `governance-review` | Assess governance risks | 2 | 6 |
| `blueprint-generation` | Produce YAML blueprint | 3 | 5 |
| `implementation-recommendation` | Recommend next steps | 4 | 4 |

### Topic Activation Rules

```markdown
1. workflow-discovery:
   - ACTIVATES on: Session start
   - REQUIRES: None
   - EXITS to: governance-review (when all required variables collected)

2. governance-review:
   - ACTIVATES on: workflow-discovery complete
   - REQUIRES: business_goal, actors, systems, workflow_type
   - EXITS to: blueprint-generation (when risk assessment complete)

3. blueprint-generation:
   - ACTIVATES on: governance-review complete
   - REQUIRES: risk_level, governance_triggers, approval_matrix
   - EXITS to: implementation-recommendation (when blueprint validated)

4. implementation-recommendation:
   - ACTIVATES on: blueprint-generation complete
   - REQUIRES: blueprint_version
   - EXITS to: Session end (when recommendation delivered)
```

---

## Why This Matters

Topics define the conversation structure. Each topic is a specification document that describes:
- What information the topic collects
- How the topic processes that information
- What output the topic produces
- What failure modes exist

Topics are NOT manually constructed UI flows — they are generated from structured specifications that ensure consistency and completeness.

---

## Topic Design Principles

| Principle | Implementation |
|-----------|----------------|
| **Single responsibility** | Each topic has one clear purpose |
| **Complete states** | All states have defined transitions |
| **Explicit triggers** | Every transition has named trigger conditions |
| **Named outputs** | Each topic outputs to a specific schema |

---

## Enterprise Considerations

| Consideration | Implication |
|----------------|-------------|
| **Topic versioning** | Changes to topics require regression testing |
| **Topic approval** | New topics require solution architect approval |
| **Topic auditing** | Topic usage should be logged for optimization |
| **Topic localization** | Topics may need translation for global users |

---

## Common Failure Modes

| Failure Mode | Root Cause | Prevention |
|--------------|----------|------------|
| Dead-end state | Missing transition | All states must have transitions |
| Infinite loop | No exit condition | Define max iterations per state |
| Wrong topic activation | Trigger too broad | Trigger phrases >= 3 words |
| Topic escalation missing | No human fallback | User can request human at any point |

---

## Recommended Defaults

```yaml
topics:
  default_activation: "workflow-discovery"
  topic_completion_required: true
  exit_conditions:
    workflow-discovery:
      required_variables:
        - business_goal
        - actors
        - systems
        - workflow_type
    governance-review:
      required_variables:
        - risk_level
        - governance_triggers
    blueprint-generation:
      required_variables:
        - blueprint_version
  max_topic_activations: 10
  escalation_available: true
```