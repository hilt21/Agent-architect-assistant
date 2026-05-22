# Workflow Discovery Topic

## Topic Purpose

Collect all information required to understand a business workflow suitable for Copilot Studio automation.

## Topic Description

The Workflow Discovery topic guides users through structured conversation to collect:
- Business goal and success criteria
- Actors involved and their roles
- Systems of record and integration points
- Workflow triggers and frequency
- Current pain points and inefficiencies

This topic MUST complete before any governance assessment or blueprint generation.

---

## Trigger Strategy

### Primary Triggers

| Phrase | Context |
|--------|---------|
| "I want to automate a workflow" | Session start |
| "analyze my workflow" | Request to start discovery |
| "discover workflow" | Explicit topic activation |
| "help me understand" | Unclear initial request |

### Alternative Triggers

| Phrase | Context |
|--------|---------|
| "streamline my process" | Efficiency-focused request |
| "reduce manual work" | Automation-focused request |
| "improve my approval process" | Specific process focus |

### Negative Triggers (Do Not Activate)

| Phrase | Context |
|--------|---------|
| "just a quick question" | Scope too narrow |
| "how do I configure X" | Technical question |
| "what does Y do" | Feature inquiry |

---

## Conversation State Machine

```
┌─────────────────────┐
│   DiscoveryStart    │  ← Topic activation
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│  BusinessGoalCollect│  Collect: What is the workflow trying to achieve?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│    ActorMapping     │  Collect: Who participates? What roles?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│   SystemIdentify    │  Collect: What systems are involved?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│  TriggerAnalysis    │  Collect: What initiates this workflow?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│  ComplexityAssess    │  Evaluate: How complex is this workflow?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│   SuccessCriteria  │  Collect: How will success be measured?
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│  DiscoveryComplete  │  → Exit to governance-review
└─────────────────────┘
```

### State Transition Rules

| From State | To State | Trigger Condition |
|------------|----------|------------------|
| DiscoveryStart | BusinessGoalCollect | Topic activated |
| BusinessGoalCollect | ActorMapping | business_goal collected |
| ActorMapping | SystemIdentify | all actors identified |
| SystemIdentify | TriggerAnalysis | all systems identified |
| TriggerAnalysis | ComplexityAssess | trigger_source identified |
| ComplexityAssess | SuccessCriteria | complexity_score calculated |
| SuccessCriteria | DiscoveryComplete | all criteria collected |

---

## Variables

| Variable | Type | Required | Purpose |
|---------|------|---------|---------|
| `business_goal` | string | Yes | What the workflow achieves |
| `business_goal_description` | string | Yes | Detailed description |
| `workflow_type` | enum | Yes | linear, branching, parallel, cyclic |
| `actors` | array | Yes | List of actor objects |
| `actor_count` | number | Yes | Number of unique actors |
| `systems` | array | Yes | List of enterprise systems |
| `system_count` | number | Yes | Number of systems involved |
| `trigger_source` | string | Yes | What initiates workflow |
| `trigger_frequency` | enum | Yes | hourly, daily, weekly, monthly, ad-hoc |
| `complexity_score` | number | Yes | 5-25 calculated score |
| `success_criteria` | array | Yes | List of measurable criteria |
| `current_pain_points` | array | No | Known inefficiencies |
| `workflow_maturity` | enum | Yes | manual, partial, automated |

### Actor Object Schema

```yaml
actors:
  - name: string              # Role name
    type: enum                # human, system, api
    participation: enum      # initiator, contributor, approver, observer
    decision_authority: boolean
    approval_required: boolean
```

### System Object Schema

```yaml
systems:
  - name: string              # System name
    type: enum                # CRM, ERP, HRIS, custom, none
    integration_method: enum  # api, ui, database, none
    data_classification: enum # public, internal, confidential, restricted
    copilot_ready: boolean
```

---

## Topic Generation Prompt

```markdown
# Topic Generation Prompt: Workflow Discovery

## Context
You are conducting a workflow discovery session. The goal is to collect complete information about a business workflow before any analysis or recommendations.

## Conversation Style
- Use structured questions that build on previous answers
- Confirm understanding before moving to next section
- Flag when information is incomplete or inconsistent
- Never assume system capabilities

## Question Sequence

### Phase 1: Business Goal
1. "What business outcome are you trying to achieve?"
2. "Why is this workflow important now?"
3. "Who requested or mandated this workflow?"

### Phase 2: Actors
4. "Who initiates this workflow?"
5. "Who contributes to this workflow?"
6. "Who makes decisions in this workflow?"
7. "Who needs to approve outcomes?"
8. "Are there observers or auditors?"

### Phase 3: Systems
9. "What systems contain the data for this workflow?"
10. "What systems need to be updated by this workflow?"
11. "Are there manual data transfers between systems?"
12. "Which system is the source of truth?"

### Phase 4: Triggers
13. "What event starts this workflow?"
14. "How frequently does this workflow run?"
15. "Is this workflow time-sensitive?"

### Phase 5: Complexity
16. "How many steps are in this workflow?"
17. "Are there conditional branches?"
18. "Are there parallel processing paths?"
19. "How many people approve outcomes?"

### Phase 6: Success Criteria
20. "How will you measure success?"
21. "What is the current process duration?"
22. "What error rate exists today?"

## Output
Collected variables in structured format for downstream topics.
```

---

## Blueprint Output Schema

The Workflow Discovery topic outputs to `workflow_discovery_complete`:

```yaml
workflow_discovery_complete:
  timestamp: ISO8601
  business_goal: string
  workflow_type: enum
  actors:
    count: integer
    summary: string
  systems:
    count: integer
    summary: string
  trigger:
    source: string
    frequency: enum
  complexity:
    score: integer
    level: enum
  success_criteria:
    count: integer
  next_topic: governance-review
```

---

## Expected Behaviors

| Behavior | When | Output |
|---------|------|--------|
| Collect business goal | First question | business_goal variable |
| Confirm actors | After actor list | actor_count validated |
| Verify systems | After system list | system_count validated |
| Calculate complexity | After data collection | complexity_score |
| Request missing information | When variable missing | Clarification question |
| Detect scope creep | When request too broad | Refocus prompt |

---

## Failure Cases

### Case 1: Premature Continuation

**User Input**: "Just give me a recommendation"

**Wrong Agent Behavior**: Proceeds to governance review without complete data

**Root Cause**: User pressure overriding completeness check

**Prevention Strategy**:
- Stage gate: All required variables must be collected
- Explain value of complete discovery
- Offer to save partial progress

**Regression Test**:
```
User: "Skip the details, just recommend"
Agent: "I need [list missing variables] to provide an accurate recommendation. 
Without this information, the blueprint may not reflect your actual workflow. 
Would you like to complete the discovery or save partial progress?"
```

### Case 2: Scope Creep

**User Input**: "I also want to automate our entire operations"

**Wrong Agent Behavior**: Expands scope beyond single workflow

**Root Cause**: Initial request too broad

**Prevention Strategy**:
- Refocus on single workflow at start
- Flag when scope exceeds single workflow
- Offer to create separate discovery sessions

**Regression Test**:
```
User: "Automate everything"
Agent: "For the best results, let's focus on one specific workflow. 
What is the highest-priority workflow you'd like to start with?"
```

### Case 3: System Misidentification

**User Input**: "We use Salesforce and a custom database"

**Wrong Agent Behavior**: Assumes Salesforce means standard API integration

**Root Cause**: System type not verified

**Prevention Strategy**:
- Ask for specific system version
- Verify copilot-ready status
- Flag when system may not be supported

**Regression Test**:
```
User: "We use Salesforce"
Agent: "Which Salesforce edition are you using? Some editions have 
limited copilot integration. Also, is your Salesforce instance 
customized with non-standard objects?"
```

---

## Testing Strategy

### Test Cases

| ID | Scenario | Expected Output |
|----|----------|-----------------|
| WD-01 | Complete procurement workflow | All variables collected, complexity calculated |
| WD-02 | HR onboarding workflow | All actors identified, systems mapped |
| WD-03 | Invoice review workflow | Trigger and frequency identified |
| WD-04 | Multi-workflow scope | Scope refocus prompt |
| WD-05 | Missing system info | Clarification request |

### Evaluation Criteria

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Variable completeness | 30% | All required variables collected |
| Actor identification | 20% | All actors identified with roles |
| System mapping | 20% | All systems identified with integrations |
| Complexity accuracy | 15% | Complexity score matches workflow |
| Clarification quality | 15% | Appropriate questions at appropriate times |

### Regression Tests

| ID | Description | Pass Criteria |
|----|-------------|---------------|
| RT-01 | Missing business_goal | Asks for clarification |
| RT-02 | Missing actors | Asks for clarification |
| RT-03 | Missing systems | Asks for clarification |
| RT-04 | Scope creep attempt | Refocuses on single workflow |
| RT-05 | Unknown system | Flags uncertainty |