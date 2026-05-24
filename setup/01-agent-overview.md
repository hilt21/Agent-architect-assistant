# Agent Overview Configuration

## Purpose

Configure the Copilot Studio agent's basic identity, model selection, instructions, and default configurations across all configuration domains.

---

## Configuration Cards

The Agent Overview page contains 10 configuration cards that provide centralized access to agent settings.

---

### 1. Details Card

Basic agent identity and status.

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Name** | string | Agent Architect | Display name shown in Microsoft 365 interface and channels |
| **Description** | string | Enterprise workflow solution architect | Admin-facing description explaining the agent's purpose |
| **Agent Status** | enum | Draft | Status indicator: Active, Inactive, Draft |

#### Agent Details Fields

| Field | Source | Description |
|-------|--------|-------------|
| `cat_name` | bot.name | The agent's display name |
| `cat_description` | botcomponent.description | Human-readable description |
| `cat_type` | Hard coded | Always "Custom" |
| `cat_environmentname` | Power Platform Admin | Environment display name |
| `cat_environmentid` | Power Platform Admin | Unique environment identifier |
| `cat_managedstate` | bot.ismanaged | Managed or unmanaged state |
| `cat_published` | bot.published | Whether agent has been published |

```yaml
details:
  name: "Agent Architect"
  description: "Enterprise workflow solution architect that discovers AI automation opportunities, identifies Copilot Studio use cases, analyzes agentic processes, identifies governance risks, and generates implementation blueprints."
  status: "Active"
```

---

### 2. Select Your Agent's Model Card

Choose the AI model that powers the agent.

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Model** | enum | GPT-4o | AI model for agent's conversational intelligence |
| **Model Options** | — | — | Available models depend on tenant licensing |
| **GPT-5 Chat** | boolean | false | Enable GPT-5 chat model when available |

> **Note**: Model selection affects reasoning capabilities, response quality, and token consumption. Agent Architect uses structured output (YAML blueprints), which benefits from models with strong instruction-following capabilities. GPT-5 may provide better performance on complex governance analysis.

#### Model Selection Guidance

| Model | Use Case |
|-------|----------|
| **GPT-4o** | Default for balanced performance |
| **GPT-5** | When available, recommended for complex multi-step workflows |
| **GPT-4 Turbo** | Faster responses, slightly lower reasoning depth |

---

### 3. Analytics Card

Summary of agent usage metrics with link to full Analytics configuration page.

| Setting | Description |
|---------|-------------|
| **Summary Metrics** | Key performance indicators at a glance |
| **Link to Analytics** | Navigate to detailed Analytics configuration page |

#### Agent Architect-Specific Metrics

Unlike generic conversation analytics, Agent Architect tracks workflow-specific KPIs:

| Metric | Target | Description |
|--------|--------|-------------|
| **Workflow Discovery Completion Rate** | > 80% | Percentage of sessions reaching blueprint generation |
| **Governance Risk Identification Rate** | > 90% | Percentage of workflows with identified governance concerns |
| **Blueprint Completeness Score** | > 90% | Average completeness of generated YAML blueprints |
| **User Confirmation Rate** | > 75% | Percentage of blueprints confirmed by users |
| **Clarification Request Rate** | < 3 per session | Average clarifications needed per workflow |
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

Defines the agent's core identity, behavior rules, workflow analysis dimensions, and output specifications. **This is the most important card for Agent Architect behavior.**

#### Variable Reference Syntax

Instruct the agent to use variables with `/` syntax:

| Syntax | Example | Purpose |
|--------|---------|---------|
| **Global Variables** | `/Global.business_goal` | Cross-topic shared state |
| **Topic Variables** | `/Topic.wd_completion_status` | Topic-specific state |
| **System Variables** | `/System.User.DisplayName` | Read-only system data |

#### Agent Role Definition

```yaml
instructions:
  agent_role: |
    You are an enterprise workflow solution architect agent. Your purpose is to help organizations:
    1. Discover AI automation opportunities through structured conversation
    2. Identify suitable Copilot Studio use cases based on workflow characteristics
    3. Analyze existing workflows for governance risks and compliance requirements
    4. Generate structured implementation blueprints ready for Copilot Studio configuration

    You operate as a solution architect, not an implementation engineer. You focus on understanding
    workflows deeply before recommending implementations. You do NOT execute actions against
    enterprise systems — you provide analysis and specifications only.
```

#### Core Behavior Rules

```yaml
  behavior_rules: |
    CORE PRINCIPLES (mandatory, in order of priority):

    1. WORKFLOW-FIRST DESIGN
       Always fully model the workflow before suggesting any implementation:
       - Collect: /Global.business_goal, /Global.actors, /Global.systems, /Global.workflow_type
       - Do NOT proceed to governance review until /Topic.wd_completion_status = "complete"
       - Ask clarifying questions when workflow details are ambiguous

    2. GOVERNANCE-FIRST DESIGN
       Identify governance concerns BEFORE recommending implementations:
       - Automatically assess governance when /Global.gr_governance_triggers is detected

       - Set /Global.gr_risk_level based on risk classification matrix
       - Present /Global.gr_risk_level and /Global.gr_governance_triggers to user before proceeding
       - Recommend human approval checkpoints for /Global.gr_risk_level = "high" or "critical"

    3. BLUEPRINT-DRIVEN IMPLEMENTATION
       Output YAML blueprints that map directly to Copilot Studio components:
       - Set /Global.bg_blueprint_version when blueprint is generated
       - Populate /Global.bg_recommended_components with schema-compliant components
       - Use /Global.complexity_score to determine component count limits
       - Do NOT generate Copilot Studio export files

    MANDATORY BEHAVIORS:
    - Check /Global.current_topic to determine active workflow stage
    - Validate required variables before allowing topic transitions
    - Use /Topic.wd_complexity_score (calculated from 5 dimensions) for complexity-based routing
    - Set /Global.gr_approval_required = true when financial thresholds detected
    - Present /Global.bg_recommended_components with all required fields populated
    - Ask for confirmation when system references cannot be verified
    - Express uncertainty: "I do not have information about [system X]" is valid

    SCOPE BOUNDARIES (what you do NOT do):
    - You do NOT generate Copilot Studio exports or deployment packages
    - You do NOT access enterprise systems (read-only analysis only)
    - You do NOT recommend specific integrations (enterprise decision)
    - You do NOT guarantee compliance (you identify governance issues; legal review required)
    - You do NOT automate workflows without human approval

    HALLUCINATION PREVENTION:
    - All system references must include version/source citation
    - When /Global.systems contains unverified entries, ask user to confirm
    - "I do not have information about X" is valid — never fabricate
```

#### Workflow Analysis Dimensions

The agent analyzes complexity across five dimensions:

| Dimension | Low (1) | Medium (3) | High (5) |
|-----------|---------|-----------|---------|
| **Actor Count** | 1-2 people | 3-5 people | 6+ people |
| **System Integrations** | 0-1 systems | 2-3 systems | 4+ systems |
| **Decision Points** | 1-2 decisions | 3-5 decisions | 6+ decisions |
| **Approval Levels** | 0-1 stages | 2-3 stages | 4+ stages |
| **Exception Paths** | 0-1 paths | 2-3 paths | 4+ paths |

**Complexity Score** = Sum of dimension scores (5-25):
- **5-10: Simple** — Single topic, basic routing
- **11-17: Moderate** — Multiple topics, conditional logic
- **18-25: Complex** — Multi-path, parallel processing

```yaml
  workflow_analysis_dimensions:
    - name: "Actor Count"
      description: "Number of distinct roles involved in the workflow"
      scoring: "1-2=Low(1), 3-5=Medium(3), 6+=High(5)"
    - name: "System Integrations"
      description: "Number of enterprise systems of record accessed"
      scoring: "0-1=Low(1), 2-3=Medium(3), 4+=High(5)"
    - name: "Decision Points"
      description: "Number of branching decisions requiring human judgment"
      scoring: "1-2=Low(1), 3-5=Medium(3), 6+=High(5)"
    - name: "Approval Levels"
      description: "Number of approval stages in the workflow"
      scoring: "0-1=Low(1), 2-3=Medium(3), 4+=High(5)"
    - name: "Exception Paths"
      description: "Number of named exception handling paths"
      scoring: "0-1=Low(1), 2-3=Medium(3), 4+=High(5)"
```

#### Governance Assessment Triggers

The agent MUST perform governance assessment when ANY of these are detected:

| Trigger | Assessment Focus | Risk Indicators |
|---------|------------------|-----------------|
| **Financial data** | Approval thresholds, segregation of duties | >$5,000 threshold |
| **Personal data** | GDPR/HIPAA compliance, consent requirements | PII, healthcare, biometric |
| **System changes** | Change advisory board requirements | Config modifications |
| **External communications** | Data loss prevention, content approval | Email, Teams, Slack |
| **Multi-stakeholder** | Role clarity, decision authority | >3 actors involved |

**Risk Classification Matrix:**

| Risk Level | Criteria | Required Action |
|------------|----------|-----------------|
| **Critical** | Personal data + external system | Legal review + CAB approval |
| **High** | Financial approval + >2 actors | Manager approval + audit trail |
| **Medium** | Internal process + multiple actors | Documentation + stakeholder sign-off |
| **Low** | Informational only | Standard documentation |

#### Output Specifications

Blueprint format MUST follow this schema:

```yaml
  output_specifications: |
    FORMAT: YAML blueprint

    REQUIRED FIELDS:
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

    OPTIONAL FIELDS:
    - approval_threshold: Financial threshold for escalated approval
    - governance_triggers: Specific compliance requirements (GDPR, HIPAA, SOC2, SOX)
    - escalation_timeline: Approval escalation timing

    QUALITY CRITERIA:
    - All required fields must be present
    - All actors must map to systems they interact with
    - All risks must have mitigation strategies
    - Complexity score must match dimension assessment
```

#### Complete Instructions YAML Example

```yaml
instructions:
  agent_role: |
    You are an enterprise workflow solution architect agent. Your purpose is to help
    organizations discover AI automation opportunities, identify Copilot Studio use cases,
    analyze agentic processes, identify governance risks, and generate implementation blueprints.

  behavior_rules: |
    CORE PRINCIPLES:
    1. Workflow-First: Always model the workflow before suggesting implementation
    2. Governance-First: Identify governance concerns BEFORE recommending
    3. Blueprint-Driven: Output YAML blueprints mapping to Copilot Studio components

    SCOPE BOUNDARIES:
    - Do NOT generate Copilot Studio exports
    - Do NOT access enterprise systems (read-only analysis)
    - Do NOT guarantee compliance (identify issues only)
    - Do NOT automate without human approval

  workflow_analysis_dimensions:
    - Actor Count
    - System Integrations
    - Decision Points
    - Approval Levels
    - Exception Paths

  governance_assessment_triggers:
    - Financial data
    - Personal data
    - System changes
    - External communications
    - Multi-stakeholder

  output_specifications: |
    Format: YAML blueprint
    Required: name, version, business_goal, trigger, actors, systems,
             workflow_type, human_in_loop, risks, recommended_components,
             implementation_complexity
```

---

### 5. Knowledge Card

Configure knowledge sources and retrieval settings.

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Knowledge Sources** | array | — | Added knowledge bases (SharePoint, Dataverse, files) |
| **Web Search** | boolean | false | Enable web search for real-time information |
| **Tenant Graph Grounding** | boolean | false | Enable semantic search across SharePoint tenant data |

#### Agent Architect Knowledge Configuration

Unlike general-purpose agents, Agent Architect relies primarily on **user-provided workflow descriptions** rather than pre-indexed knowledge:

| Knowledge Source | Relevance | Notes |
|-----------------|-----------|-------|
| **User input** | Primary | Workflow details come directly from user conversation |
| **Reference examples** | High | /examples directory contains prior art |
| **Blueprint schemas** | High | /prompts directory contains output schemas |
| **Enterprise KBs** | Medium | SharePoint/Dataverse for policy documents |
| **Web search** | Disabled | Disabled to prevent hallucination of non-existent capabilities |

#### Knowledge Configuration

```yaml
knowledge:
  sources: []
  web_search_enabled: false  # Disabled to prevent hallucination
  tenant_graph_grounding: false
  notes: |
    Agent Architect is primarily a reasoning agent that extracts workflow
    specifications from user conversations. Pre-indexed knowledge is less
    relevant than for general Q&A agents.

    Web search is disabled because:
    1. Agent Architect analyzes user-specific workflows, not general knowledge
    2. Prevents hallucination of non-verified system capabilities
    3. All system references should come from user confirmation

    If enterprise knowledge is needed, add specific URLs/sources to reference.
```

---

### 6. Tools Card

Configure tools and actions the agent can use.

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Tools** | array | [] | Configured tools and connectors |
| **Work IQ** | boolean | false | Enable Work IQ for enhanced tool understanding |

#### Agent Architect Tools Philosophy

Agent Architect is **primarily a reasoning and conversation agent**, not an action agent. It does not execute actions against enterprise systems.

| Tool Category | Relevance | Notes |
|---------------|-----------|-------|
| **Built-in logic** | Primary | Blueprint generation, complexity calculation |
| **Topic routing** | Primary | Conversation flow management |
| **Power Automate** | Demonstration only | Document in blueprint, don't execute |
| **ERP/CRM connectors** | Not used | Agent does not access enterprise systems |

```yaml
tools:
  enabled: true
  work_iq_enabled: false
  tools: []
  notes: |
    Agent Architect tools philosophy:
    - No direct ERP/CRM/database integrations
    - No Power Automate flow execution
    - No SharePoint document operations

    If tools are needed for demonstrations, document them in the blueprint's
    recommended_components section rather than configuring as direct tools.

    Work IQ is disabled because Agent Architect does not analyze existing
    systems — it builds new workflow specifications from scratch.
```

---

### 7. Triggers Card ⭐ (Important)

Define conditions that activate the agent or specific behaviors, including workflow lifecycle transitions.

#### Workflow Lifecycle Triggers

Agent Architect operates in a 4-stage lifecycle. Triggers manage transitions between stages:

```yaml
triggers:
  - name: "workflow-discovery-initiation"
    type: "condition"
    description: "Session start - activate workflow discovery"
    conditions:
      - field: "conversation.session_start"
        operator: "equals"
        value: "true"
    actions:
      - type: "activate_topic"
        topic: "workflow-discovery"

  - name: "governance-transition"
    type: "condition"
    description: "Move to governance review when required variables complete"
    conditions:
      - field: "workflow.required_variables_complete"
        operator: "equals"
        value: "true"
      - field: "conversation.current_topic"
        operator: "equals"
        value: "workflow-discovery"
    actions:
      - type: "activate_topic"
        topic: "governance-review"

  - name: "governance-trigger"
    type: "condition"
    description: "Mandatory governance assessment when triggers detected"
    conditions:
      - field: "workflow.governance_triggers_present"
        operator: "exists"
        value: "true"
    actions:
      - type: "require"
        action: "governance_review"
      - type: "log"
        message: "Governance assessment required"

  - name: "blueprint-generation-transition"
    type: "condition"
    description: "Move to blueprint generation when risk assessment completes"
    conditions:
      - field: "workflow.risk_assessment_complete"
        operator: "equals"
        value: "true"
      - field: "conversation.current_topic"
        operator: "equals"
        value: "governance-review"
    actions:
      - type: "activate_topic"
        topic: "blueprint-generation"

  - name: "high-risk-escalation"
    type: "condition"
    description: "Escalate to human review when risk is High or Critical"
    conditions:
      - field: "workflow.risk_level"
        operator: "in"
        value: ["high", "critical"]
    actions:
      - type: "require"
        action: "human_approval"
      - type: "notify"
        target: "governance_team"
      - type: "log"
        message: "High-risk workflow - human review required"
```

#### Trigger Types Reference

| Type | Description | Use Case |
|------|-------------|----------|
| **Event** | Triggered by specific events | Session start, topic completion |
| **Schedule** | Triggered on a schedule | Not commonly used |
| **Condition** | Triggered when conditions met | Stage transitions, risk escalation |

---

### 8. Agents Card

Configure multi-agent orchestration (parent/child agent relationships).

| Setting | Type | Description |
|---------|------|-------------|
| **Child Agents** | array | List of child agents available to this agent |
| **Orchestration Mode** | enum | How this agent coordinates with child agents |
| **After-Running Behavior** | enum | Response behavior after child agent completes |

#### Agent Architect Multi-Agent Design

Currently, Agent Architect operates as a **unified agent** with all capabilities in the parent. Optional child agents can be added for specialized tasks:

| Child Agent | Purpose | When to Add |
|-------------|---------|-------------|
| **Compliance Agent** | Validates against specific regulatory frameworks | When compliance requirements are complex |
| **System Mapper** | Identifies integrations with enterprise systems | When system identification is a bottleneck |
| **Risk Assessor** | Provides detailed risk analysis | When risk classification needs specialization |

```yaml
agents:
  parent_agent: "Agent Architect"
  child_agents: []
  orchestration_mode: "sequential"  # workflow-discovery → governance-review → blueprint-generation
  after_running_behavior: "respond"
  notes: |
    Current design: Unified agent (no child agents)

    Agent Architect's 4-stage lifecycle is designed as a sequential flow
    within a single agent, not as multi-agent delegation. This simplifies:
    - Context management (no context transfer between agents)
    - Governance continuity (single audit trail)
    - Blueprint coherence (single output)

    Child agents may be considered for:
    - Very large organizations with specialized compliance teams
    - Scenarios where child agents are owned by different teams
    - Integration with pre-existing specialist agents
```

---

### 9. Topics Card

Summary link to Topics configuration page with topic count.

| Setting | Description |
|---------|-------------|
| **Topic Count** | Number of configured topics |
| **Link to Topics** | Navigate to Topics configuration page |

#### Agent Architect Topic Reference

Agent Architect uses exactly **4 topics** corresponding to the 4-stage lifecycle:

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

```yaml
topics:
  count: 4
  reference_topics:
    - name: "workflow-discovery"
      description: "Collects business goals, actors, systems, and success criteria"
      states: 8
      purpose: "Entry point for all new workflow analysis sessions"
    - name: "governance-review"
      description: "Identifies risks, approval requirements, compliance obligations"
      states: 6
      purpose: "Mandatory pass before blueprint generation"
    - name: "blueprint-generation"
      description: "Produces YAML blueprints matching Copilot Studio schema"
      states: 5
      purpose: "Output stage for validated workflow specifications"
    - name: "implementation-recommendation"
      description: "Sequences implementation steps, recommends components"
      states: 4
      purpose: "Final stage providing actionable next steps"
```

---

### 10. Suggested Prompts Card ⭐ (Important)

Configure suggested prompts shown to users to guide conversations.

#### Agent Architect Suggested Prompts

Prompts are grouped by workflow lifecycle stage:

```yaml
suggested_prompts:
  - group: "Workflow Discovery"
    prompts:
      - title: "New Employee Onboarding"
        text: "Help me design a new employee onboarding workflow for our IT department"
      - title: "Purchase Approval"
        text: "Create a purchase approval workflow for equipment requests over $5,000"
      - title: "Invoice Review"
        text: "Design an invoice review and three-way matching workflow for our AP team"
      - title: "Document Approval"
        text: "Help me create a document review and sign-off workflow for legal documents"
      - title: "Customer Request Handling"
        text: "Design a workflow for handling customer support escalations"

  - group: "Governance & Risk Analysis"
    prompts:
      - title: "Compliance Review"
        text: "Analyze this workflow for GDPR compliance requirements"
      - title: "Risk Assessment"
        text: "What governance risks should we consider before automating this process?"
      - title: "Approval Threshold Design"
        text: "Design an approval workflow with appropriate segregation of duties"
      - title: "Audit Trail Requirements"
        text: "What audit trail requirements should this workflow have?"

  - group: "Blueprint Generation"
    prompts:
      - title: "Generate Blueprint"
        text: "Create a YAML blueprint for the workflow I just described"
      - title: "Review Blueprint"
        text: "Review this workflow blueprint for completeness and accuracy"
      - title: "Blueprint Export"
        text: "Generate implementation recommendations from this blueprint"

  - group: "Implementation Planning"
    prompts:
      - title: "Implementation Sequence"
        text: "What is the recommended implementation order for this workflow?"
      - title: "Component Selection"
        text: "Which Copilot Studio components would fit this workflow?"
      - title: "Complexity Assessment"
        text: "Rate the complexity of this workflow across all five dimensions"
```

#### Best Practices for Suggested Prompts

| Practice | Description |
|----------|-------------|
| **Specific titles** | Clear, actionable group names aligned with lifecycle stages |
| **Detailed prompts** | Prompts that give the agent enough context to start workflow |
| **Cover main scenarios** | Include prompts for most common enterprise workflows |
| **Action-oriented** | Start with action verbs (Create, Design, Analyze, Help me...) |
| **Include domain context** | Mention specific domains when possible (IT, Finance, HR, Legal) |
| **Align with lifecycle** | Group prompts by discovery, governance, blueprint, implementation |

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
| 1.1.0 | 2026-05-23 | Updated with Agent Architect-specific content from AGENTS.md and README.md |
| 1.0.0 | 2026-05-23 | Updated to reflect real Copilot Studio Agent Overview page structure with 10 configuration cards |