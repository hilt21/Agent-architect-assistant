# Topic Generation Prompts

Reusable prompt templates for generating new topic specifications and conversation flows.

---

## Topic Generation Template

### Template Structure

```markdown
# Topic Generation: [Topic Name]

## Purpose Statement
One-sentence description of what this topic accomplishes.

## Trigger Strategy
### Primary Triggers
| Phrase | Context |
|--------|---------|
| "trigger phrase" | when activated |

### Activation Conditions
```markdown
REQUIRES:
  - variable_name (type)
  - other_variable (type)
```

### Negative Triggers
| Phrase | Why Excluded |
|--------|-------------|
| "phrase" | reason |

## Conversation State Machine
```
[StateName] → [NextState] (condition)
```

## Variables
| Variable | Type | Required | Purpose |
|---------|------|---------|---------|
| name | type | yes/no | description |

## Question Sequence
1. Question text
2. Follow-up question
3. Validation check

## Output Schema
```yaml
output_field:
  type: description
```

## Enterprise Considerations
- Compliance notes
- Audit requirements
- Data classification

## Failure Modes
| Mode | Prevention |
|------|------------|
| description | strategy |
```

---

## Topic Generation Patterns

### Pattern 1: Funnel (Broad to Narrow)

Use when: Starting with general information and narrowing to specific details.

```markdown
# Funnel Pattern

## States
BroadStart → CollectGeneral → NarrowSpecific → CollectDetails → Complete

## Question Flow
1. "What is your general area of interest?" (broad)
2. "Which specific aspect within [area]?" (narrowing)
3. "Tell me about [specific aspect]." (detailed)
4. "Can you provide specific examples?" (validation)

## Transition Logic
- BroadStart → CollectGeneral: trigger activated
- CollectGeneral → NarrowSpecific: general area collected
- NarrowSpecific → CollectDetails: specific aspect identified
- CollectDetails → Complete: all details validated
```

### Pattern 2: Diamond (Decision Branching)

Use when: Workflow branches based on workflow characteristics.

```markdown
# Diamond Pattern

## States
Start → AssessType → RouteA|RouteB|RouteC → Merge → Complete

## Question Flow
1. "Which type best describes your workflow?" (classification)
2. Route-specific questions based on selection
3. Common consolidation questions

## Transition Logic
- Start → AssessType: trigger activated
- AssessType → RouteA: type A selected
- AssessType → RouteB: type B selected
- AssessType → RouteC: type C selected
- RouteA|B|C → Merge: route complete
- Merge → Complete: all routes consolidated
```

### Pattern 3: Rectangle (Iteration/Loop)

Use when: Collecting until all items are identified or condition met.

```markdown
# Rectangle Pattern

## States
Start → CollectItem → ValidateComplete → MoreItems?|Yes → CollectItem
                                         → No → Complete

## Question Flow
1. "What is the first [item type]?" (collect)
2. "What is the next [item type]?" (iterate)
3. "Are there more [item type]s to include?" (validate)
4. Final confirmation when complete

## Transition Logic
- Start → CollectItem: trigger activated
- CollectItem → ValidateComplete: item collected
- ValidateComplete → CollectItem: more items = Yes
- ValidateComplete → Complete: more items = No
```

### Pattern 4: Trapezoid (Expand Scope)

Use when: Expanding to include additional stakeholders or considerations.

```markdown
# Trapezoid Pattern

## States
Start → CollectPrimary → ExpandScope → CollectSecondary → Consolidate → Complete

## Question Flow
1. "Let's start with the primary workflow." (core)
2. "Are there related workflows or considerations?" (expansion)
3. "Who else is involved?" (secondary stakeholders)
4. "How do these relate?" (consolidation)

## Transition Logic
- Start → CollectPrimary: trigger activated
- CollectPrimary → ExpandScope: primary collected
- ExpandScope → CollectSecondary: yes to expansion
- ExpandScope → Consolidate: no to expansion
- CollectSecondary → Consolidate: secondary collected
- Consolidate → Complete: all consolidated
```

---

## Reusable Question Templates

### Business Goal Questions

```markdown
## Business Goal Template

1. "What business outcome are you trying to achieve?"
   - Validate: Is this specific and measurable?
   - If vague: "What does success look like specifically?"

2. "Why is this a priority now?"
   - Validate: Is there a driving event or deadline?
   - If not: "What would make this a higher priority?"

3. "Who requested or mandated this workflow?"
   - Validate: Is this from leadership, compliance, or operational need?
```

### Actor Identification Questions

```markdown
## Actor Template

1. "Who initiates this workflow?"
   - Validate: Single initiator or multiple?

2. "Who participates in completing this workflow?"
   - Collect: Name, role, participation type

3. "Who makes decisions in this workflow?"
   - Validate: Decision authority documented?

4. "Who needs to approve outcomes?"
   - Collect: Approval role, threshold, escalation

5. "Are there observers or auditors?"
   - Validate: Read-only access requirements?
```

### System Identification Questions

```markdown
## System Template

1. "What systems contain the data for this workflow?"
   - Collect: System name, type, version

2. "What systems need updates from this workflow?"
   - Collect: Integration method (API, UI, database)

3. "Are there manual data transfers between systems?"
   - Validate: Automation opportunity identified?

4. "Which system is the source of truth?"
   - Collect: Primary system designation

5. "Are there system readiness concerns?"
   - Validate: API availability, access permissions
```

### Governance Assessment Questions

```markdown
## Governance Template

1. "Does this workflow process personal data (employee, customer, partner)?"
   - Trigger: GDPR, HIPAA considerations

2. "Are there financial amounts involved (payments, budgets, approvals)?"
   - Trigger: Approval thresholds, segregation of duties

3. "Does this workflow change system configurations or access?"
   - Trigger: Change advisory board review

4. "Does this workflow send external communications?"
   - Trigger: Data loss prevention review

5. "Are there regulatory requirements (healthcare, financial, privacy)?"
   - Trigger: Compliance documentation
```

---

## Conversation Design Constraints

| Constraint | Limit | Rationale |
|------------|-------|-----------|
| Max states per topic | 20 | Cognitive complexity |
| Min trigger phrase length | 3 words | Reduce false activations |
| Max questions per state | 5 | Avoid overwhelm |
| Required exit condition | Yes | No dead-end states |
| Fallback state required | Yes | Handle unknown cases |

---

## State Naming Conventions

```markdown
# Convention: [Verb][Noun]

Start States:
- DiscoveryStart
- AssessmentStart
- CollectionStart

Process States:
- BusinessGoalCollect
- ActorMapping
- SystemIdentification
- TriggerAnalysis

Decision States:
- RiskAssessment
- ComplianceAnalysis
- ApprovalMapping

End States:
- DiscoveryComplete
- GovernanceComplete
- BlueprintComplete
- ImplementationComplete
```

---

## Topic Generation Checklist

Before finalizing a new topic:

- [ ] Purpose statement is one sentence
- [ ] All triggers are documented
- [ ] Activation conditions are complete
- [ ] All states have transitions
- [ ] No dead-end states exist
- [ ] Variables have validation rules
- [ ] Output schema is defined
- [ ] Failure modes are identified
- [ ] Enterprise considerations are documented
- [ ] Testing strategy is specified