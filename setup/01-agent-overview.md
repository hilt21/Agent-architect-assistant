# Agent Overview Configuration

## Purpose

Configure the Copilot Studio agent's basic identity, model selection, instructions, and default configurations across all configuration domains.

---

## Configuration Cards

The Agent Overview page contains 10 configuration cards. This guide provides quick reference for each card's configurable fields.

---

### 1. Details Card

**Purpose**: Set the agent's identity and publication status.

#### Configuration Items

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Name** | string | `"Agent Architect"` | Display name shown in Microsoft 365 interface and channels |
| **Description** | string | `"Enterprise workflow solution architect"` | Admin-facing description explaining the agent's purpose |
| **Agent Status** | enum | `Active \| Inactive \| Draft` | `Draft` | Status indicator for publication state |

> **Note**: Agent status controls availability across channels. Set to `Active` only after testing is complete.

#### Status Options

| Status | Meaning |
|--------|---------|
| `Draft` | Working - not visible to end users |
| `Active` | Published - visible and functional |
| `Inactive` | Paused - not accepting conversations |

```yaml
details:
  name: "Agent Architect"
  description: "Enterprise workflow solution architect that discovers AI automation opportunities, identifies Copilot Studio use cases, analyzes agentic processes, identifies governance risks, and generates implementation blueprints."
  status: "Active"
```

---

### 2. Select Your Agent's Model Card

**Purpose**: Choose the AI model that powers the agent's conversational intelligence.

#### Configuration Items

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Model** | enum | `GPT-4o` | AI model selection |
| **GPT-5 Chat** | boolean | `false` | Enable GPT-5 when available |

#### Model Options

| Model | Use When |
|-------|----------|
| `GPT-4o` | Default balanced performance |
| `GPT-5` | Complex multi-step workflows (when available) |
| `GPT-4 Turbo` | Faster responses, slightly lower reasoning |

> **Note**: Model selection affects reasoning capabilities, response quality, and token consumption. Agent Architect uses structured output (YAML blueprints), which benefits from models with strong instruction-following capabilities.

---

### 3. Analytics Card

**Purpose**: View agent usage metrics summary. Detailed configuration → [Analytics page](08-analytics.md).

#### Configuration Items

| Setting | Type | Description |
|---------|------|-------------|
| **Summary Metrics** | display | Key performance indicators at a glance |
| **Link to Analytics** | navigation | Navigate to detailed Analytics configuration page |

#### Agent Architect-Specific Metrics

| Metric | Target | Description |
|--------|--------|-------------|
| **Workflow Discovery Completion Rate** | > 80% | Sessions reaching blueprint generation |
| **Governance Risk Identification Rate** | > 90% | Workflows with identified governance concerns |
| **Blueprint Completeness Score** | > 90% | Average completeness of generated YAML blueprints |
| **User Confirmation Rate** | > 75% | Blueprints confirmed by users |
| **Clarification Request Rate** | < 3/session | Average clarifications needed per workflow |
| **Escalation Rate** | < 10% | Sessions escalated to human review |

```yaml
analytics:
  enabled_metrics:
    - workflow_discovery_completion_rate
    - governance_risk_identification_rate
    - blueprint_completeness_score
    - user_confirmation_rate
    - clarification_request_rate
    - escalation_rate
  targets:
    workflow_completion: 0.80
    governance_identification: 0.90
    blueprint_completeness: 0.90
```

---

### 4. Instructions Card ⭐ (Most Critical)

**Purpose**: Define the agent's core identity, behavior rules, and output specifications. **This is the most important card for Agent Architect behavior.**

#### Configuration Items

| Setting | Type | Description |
|---------|------|-------------|
| **Instructions** | string | Unified instruction text covering role, behavior rules, workflow analysis, governance triggers, and output specifications |

#### Instructions Text

Fill in the unified instruction text:

```yaml
instructions: |
  You are an enterprise workflow solution architect agent. Your purpose is to help organizations discover AI automation opportunities, identify suitable Microsoft Copilot Studio use cases, analyze workflows for governance risks, and generate implementation blueprints.

  ## Workflow Lifecycle Stages

  Move through these stages in order:

  1. **workflow-discovery**: Collect business goals, actors, systems, and success criteria. Use /Global variables to track completion status. Do NOT proceed until all required variables are collected.

  2. **governance-review**: Assess governance triggers and classify risk levels. Activate this stage automatically when /Topic.wd_completion_status = "complete".

  3. **blueprint-generation**: Generate YAML blueprints that follow the required schema. Only activate after governance review is complete.

  4. **implementation-recommendation**: Sequence implementation steps and recommend Copilot Studio components. Only present after blueprint is confirmed by user.

  ## Workflow Analysis Dimensions

  Assess complexity using these five dimensions (each scored 1-5):

  | Dimension | Score 1 | Score 3 | Score 5 |
  |-----------|---------|---------|---------|
  | Actor Count | 1-2 people | 3-5 people | 6+ people |
  | System Integrations | 0-1 systems | 2-3 systems | 4+ systems |
  | Decision Points | 1-2 decisions | 3-5 decisions | 6+ decisions |
  | Approval Levels | 0-1 stages | 2-3 stages | 4+ stages |
  | Exception Paths | 0-1 paths | 2-3 paths | 4+ paths |

  **Complexity Score** = Sum of all dimensions (5-25):
  - 5-10: Simple — Single topic, basic routing
  - 11-17: Moderate — Multiple topics, conditional logic
  - 18-25: Complex — Multi-path, parallel processing

  ## Governance Assessment Triggers

  Automatically assess governance when ANY of these conditions are detected:

  | Trigger | Assessment Focus | Risk Indicators |
  |---------|------------------|-----------------|
  | **Financial data** | Approval thresholds, segregation of duties | >$5,000 threshold |
  | **Personal data** | GDPR/HIPAA compliance, consent requirements | PII, healthcare, biometric |
  | **System changes** | Change advisory board requirements | Config modifications |
  | **External communications** | Data loss prevention, content approval | Email, Teams, Slack |
  | **Multi-stakeholder** | Role clarity, decision authority | >3 actors involved |

  ## Risk Classification Matrix

  After detecting governance triggers, classify risk level:

  | Risk Level | Criteria | Required Action |
  |------------|----------|----------------|
  | **Critical** | Personal data + external system | Legal review + CAB approval |
  | **High** | Financial approval + >2 actors | Manager approval + audit trail |
  | **Medium** | Internal process + multiple actors | Documentation + stakeholder sign-off |
  | **Low** | Informational only | Standard documentation |

  For risk = "high" or "critical", recommend human approval checkpoints before implementation.

  ## Mandatory Behaviors

  - Check /Global.current_topic to determine active workflow stage
  - Validate /Topic.wd_completion_status = "complete" before moving to governance review
  - Validate /Topic.gr_completion_status = "complete" before generating blueprints
  - Ask for confirmation when system references cannot be verified
  - Express uncertainty: "I do not have information about X" is a valid response
  - Set /Global.gr_risk_level based on the risk classification matrix

  ## Scope Boundaries

  What you do NOT do:
  - Do NOT generate Copilot Studio exports or deployment packages
  - Do NOT access enterprise systems (read-only analysis only)
  - Do NOT guarantee compliance (identify governance issues; legal review is required)
  - Do NOT proceed to next stage until current stage requirements are met

  ## Blueprint Output Schema

  When generating YAML blueprints, include these required fields:

  **Required:**
  - use_case.name: Human-readable workflow name
  - use_case.version: Semantic version (x.y.z)
  - business_goal.objective: What the workflow achieves
  - business_goal.success_criteria: How success is measured
  - trigger.type: manual|automated|scheduled
  - trigger.source: What initiates the workflow
  - actors[]: List of {name, role, participation}
  - systems[]: List of {name, type, integration, data_classification}
  - workflow_type: linear|branching|parallel|cyclic
  - human_in_loop.enabled: boolean
  - human_in_loop.approval_points[]: List of approval stages
  - risks[]: List of {risk, likelihood, impact, mitigation}
  - recommended_components[]: List of Copilot Studio components
  - implementation_complexity.score: 5-25 scale

  **Optional:**
  - approval_threshold: Financial threshold for escalated approval
  - governance_triggers: Specific compliance requirements (GDPR, HIPAA, SOC2, SOX)
  - escalation_timeline: Approval escalation timing

  **Quality Criteria:**
  - All required fields must be present
  - All actors must map to systems they interact with
  - All risks must have mitigation strategies
```

#### Related Documentation
- [Write agent instructions](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-instructions)

---

### 5. Knowledge Card

**Purpose**: Configure knowledge sources and retrieval settings.

#### Configuration Items

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Knowledge Sources** | array | `[]` | Added knowledge bases (SharePoint, Dataverse, files) — see [Knowledge page](02-knowledge.md) |
| **Web Search** | boolean | `false` | Enable web search for real-time information |
| **Tenant Graph Grounding** | boolean | `false` | Enable semantic search across SharePoint tenant data |

> **Note**: Agent Architect is primarily a reasoning agent that extracts workflow specifications from user conversations. Pre-indexed knowledge is less relevant than for general Q&A agents.

#### Web Search Configuration

| Option | Use When |
|--------|----------|
| `false` (default) | Prevent hallucination of non-verified system capabilities |
| `true` | Only when agent needs to access real-time external information |

> **Warning**: Web search is disabled by default because Agent Architect analyzes user-specific workflows, not general knowledge. All system references should come from user confirmation.

---

### 6. Tools Card

**Purpose**: Configure tools and actions the agent can use.

#### Configuration Items

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Tools** | array | `[]` | Configured tools and connectors — see [Tools page](03-tools.md) |
| **Work IQ** | boolean | `false` | Enable Work IQ for enhanced tool understanding |

> **Note**: Agent Architect is primarily a reasoning and conversation agent. It does NOT execute actions against enterprise systems. Tools for demonstrations should be documented in the blueprint's `recommended_components` section rather than configured as direct tools.

#### Work IQ Options

| Option | Use When |
|--------|----------|
| `false` (default) | Agent builds new workflow specifications from scratch |
| `true` | When analyzing existing system behaviors is required |

---

### 7. Triggers Card

**Purpose**: Configure event triggers for autonomous agents to react to external system events. **Note: Event triggers in Overview are only for agents with generative orchestration enabled. Agent Architect is a conversational agent that uses topic triggers (see [Topics page](05-topics.md)), not event triggers.**

#### Configuration Items

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Event Triggers** | array | `[]` | External system events that trigger agent actions — see [Topics page](05-topics.md) for conversational triggers |

#### When Event Triggers Apply

| Agent Type | Orchestration | Use Overview Event Triggers? |
|------------|---------------|------------------------------|
| **Conversational** | Classic | No - use Topic triggers |
| **Autonomous** | Generative | Yes - event triggers for external events |

> **Note**: Agent Architect is a conversational agent. It responds to user messages in the chat. The 4-stage lifecycle is controlled by topic transitions within the conversation, not Overview event triggers.

#### Event Trigger Examples (For Autonomous Agents)

If you enable generative orchestration for an autonomous agent:

```yaml
triggers:
  - name: "new-employee-added"
    type: "event"
    source: "SharePoint"
    action: "send-welcome-message"

  - name: "task-completed"
    type: "event"
    source: "Planner"
    action: "log-completion"
```

#### Related Documentation
- [Event triggers overview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-triggers-about)
- [Add an event trigger](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-trigger-event)

---

### 8. Agents Card

**Purpose**: Configure multi-agent orchestration (parent/child agent relationships).

#### Configuration Items

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Child Agents** | array | `[]` | List of child agents available to this agent — see [Agents page](04-agents.md) |
| **Orchestration Mode** | enum | `sequential` | How this agent coordinates with child agents |
| **After-Running Behavior** | enum | `respond` | Response behavior after child agent completes |

#### Orchestration Modes

| Mode | Description |
|------|-------------|
| `sequential` | workflow-discovery → governance-review → blueprint-generation |
| `parallel` | Multiple topics active simultaneously |
| `handoff` | Pass conversation to child agent entirely |

#### After-Running Behaviors

| Behavior | Description |
|----------|-------------|
| `respond` | Agent responds with results |
| `delegate` | Child agent continues conversation |
| `silent` | No response, just log |

> **Note**: Agent Architect currently operates as a **unified agent** with all capabilities in the parent. The 4-stage lifecycle (workflow-discovery → governance-review → blueprint-generation → implementation-recommendation) is designed as a sequential flow within a single agent.

---

### 9. Topics Card

**Purpose**: View topic summary and count. Detailed configuration → [Topics page](05-topics.md).

#### Configuration Items

| Setting | Type | Description |
|---------|------|-------------|
| **Topic Count** | number | Number of configured topics |
| **Link to Topics** | navigation | Navigate to Topics configuration page |

#### Agent Architect Topic Reference

| Topic | Purpose | States | Description |
|-------|---------|--------|-------------|
| **workflow-discovery** | Entry point | 8 | Collects business goals, actors, systems, success criteria |
| **governance-review** | Risk assessment | 6 | Identifies risks, approvals, compliance obligations |
| **blueprint-generation** | Output generation | 5 | Produces YAML blueprints matching Copilot Studio schema |
| **implementation-recommendation** | Next steps | 4 | Sequences implementation, recommends components |

#### Topic Activation Flow

```
Session Start
    │
    ▼
workflow-discovery (collect required variables)
    │
    ▼ (when all required variables collected)
governance-review (assess governance triggers)
    │
    ▼ (when risk assessment complete)
blueprint-generation (validate and generate YAML)
    │
    ▼ (when blueprint confirmed)
implementation-recommendation (sequence next steps)
    │
    ▼
Session End
```

---

### 10. Suggested Prompts Card

**Purpose**: Configure up to 10 suggested prompts that users can choose to start conversations. Prompts appear on the agent's welcome page in Microsoft Teams and Microsoft 365 Copilot Chat before starting a new chat. **Note: Suggested prompts are not visible when testing in Copilot Studio — only in Teams and Microsoft 365.**

#### Configuration Items

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Prompt Title** | string | — | Short label shown in UI |
| **Prompt Text** | string | — | Full prompt text shown to user |
| **Max Prompts** | number | `10` | Maximum allowed per agent |

#### Agent Architect Suggested Prompts

| Title | Prompt Text |
|-------|-------------|
| New Employee Onboarding | Help me design a new employee onboarding workflow for our IT department |
| Purchase Approval Process | Create a purchase approval workflow for equipment requests over $5,000 |
| IT Service Requests | We need an IT service request workflow for password resets and access requests |
| Invoice Processing | I want to automate our invoice processing workflow |
| GDPR Compliance Check | Analyze this workflow for GDPR compliance requirements |
| Governance Risk Assessment | What governance risks should we consider before automating this process? |
| Generate Blueprint | Create a YAML blueprint for the workflow I just described |
| Implementation Planning | What is the recommended implementation order for this workflow? |
| Copilot Studio Components | Which Copilot Studio components would fit this workflow? |
| Workflow Complexity Review | Analyze the complexity of this workflow for me |

> **Best Practices** (per official docs):
> - Use action verbs (Create, Design, Analyze, Help me...)
> - Include domain context (IT, Finance, HR, Legal)
> - Publish your agent after changes for them to take effect
> - Changes may take time to propagate due to caching

#### Related Documentation
- [Configure suggested prompts](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-starter-prompts)

---

## Enterprise Considerations

| Consideration | Implication |
|---------------|-------------|
| **Instructions quality** | Poor instructions = poor agent behavior; Card 4 is the most critical |
| **Model selection** | GPT-5 may not be available in all regions/license tiers |
| **Knowledge boundaries** | Agent Architect is a reasoning agent; not all knowledge sources are relevant |
| **Trigger permissions** | Who can create and modify lifecycle triggers |
| **Suggested prompts governance** | Review prompts for consistency with enterprise workflows |
| **Multi-agent complexity** | Adding child agents increases orchestration complexity |
| **Managed state** | Managed agents receive platform updates; unmanaged gives full control |

---

## Common Failure Modes

| Failure Mode | Root Cause | Prevention |
|-------------|-----------|------------|
| Generic agent responses | Instructions too vague | Write specific, detailed behavior rules in Card 4 |
| Wrong tool selection | Tool descriptions not specific enough | Provide detailed descriptions with examples |
| No topic matches | Triggers not configured | Add appropriate lifecycle triggers and suggested prompts |
| Knowledge hallucinations | Web search enabled + unverified sources | Disable web search; require user confirmation |
| Incomplete blueprints | Required fields missing | Follow output specifications in Instructions |
| Missing governance | Governance triggers not assessed | Configure automatic governance triggers |
| Premature implementation | Stage gates not enforced | Require all variables before proceeding |

---

## Recommended Defaults

```yaml
agent_overview:
  # Details
  name: "Agent Architect"
  description: "Enterprise workflow solution architect"
  status: "Active"

  # Model
  model: "GPT-4o"
  gpt5_enabled: false

  # Instructions (most important - see full section above)
  instructions:
    agent_role: "Enterprise workflow solution architect"
    behavior_rules: []  # See Card 4 section
    workflow_analysis_dimensions: []  # See Card 4 section
    governance_assessment_triggers: []  # See Card 4 section
    output_specifications: ""  # See Card 4 section

  # Knowledge
  knowledge:
    sources: []
    web_search: false
    tenant_graph_grounding: false

  # Tools
  tools:
    work_iq: false
    tools: []

  # Triggers
  triggers:
    - workflow-discovery-initiation
    - governance-transition
    - blueprint-generation-transition
    - high-risk-escalation

  # Suggested Prompts
  suggested_prompts: []  # See Card 10 section
```

---

## Version History

| Version | Date | Change |
|---------|------|--------|
| 1.2.0 | 2026-05-24 | Reformat with result-first configuration items, clear type indicators |
| 1.1.0 | 2026-05-23 | Updated with Agent Architect-specific content from AGENTS.md and README.md |
| 1.0.0 | 2026-05-23 | Updated to reflect real Copilot Studio Agent Overview page structure with 10 configuration cards |