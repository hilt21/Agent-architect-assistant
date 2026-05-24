# Agents Configuration (Multi-Agent)

## Purpose

Configure how the agent can interact with other agents, enabling coordinated problem-solving across multiple specialized agents.

## Microsoft Copilot Studio Multi-Agent Architecture

### Agent Hierarchy

| Level | Description | Example |
|-------|-------------|---------|
| **Parent agent** | Top-level agent that coordinates sub-agents | Copilot Agent Architect |
| **Child agents** | Specialized agents called by parent | HR Agent, Finance Agent |
| **Connected agents** | Peer agents for handoff or consultation | Other team's agents |

### Agent Selection in Generative Orchestration

With generative orchestration, the parent agent can:
1. Automatically select the most appropriate child agent based on description
2. Delegate tasks to specialized agents
3. Synthesize responses from multiple agents
4. Handle multi-intent queries across agents

---

## Agent Connection Configuration

### Connection Properties

| Property | Required | Description |
|----------|----------|-------------|
| **Agent name** | Yes | Name of the connected agent |
| **Description** | Yes | Purpose and capabilities; critical for selection |
| **Direction** | Yes | Direction: Parent→Child, Child→Parent, or Peer |
| **Conversation style** | No | Match connected agent's style |

### Agent Description Best Practices

```markdown
# Good Description Example
"HR-specific agent for employee benefits questions. Handles PTO requests,
 health insurance inquiries, and retirement plan information. Returns
 structured benefit data but does not process transactions."

# Poor Description Example
"HR Agent"  ← Too vague for proper delegation
```

---

## Use Cases for Multi-Agent

### When to Create Child Agents

| Scenario | Benefit | Example |
|---------|---------|---------|
| **Domain specialization** | Experts handle specific areas | Separate HR, Finance, IT agents |
| **Scale** | Distribute load across agents | Customer service vs technical support |
| **Security boundary** | Different access controls | Finance agent with restricted data |
| **Complexity management** | Decompose large agents | Approval agent + inquiry agent |

### When to Connect Agents (Peer)

| Scenario | Benefit | Example |
|---------|---------|---------|
| **Handoff** | Transfer conversation to specialist | General → Technical support |
| **Consultation** | Get expert input without transfer | Sales agent consulting inventory agent |
| **Escalation** | Route to appropriate team | Customer service → Account manager |

---

## Agent Architect Multi-Agent Design

### Current Architecture

The Agent Architect agent operates as a **single specialized agent** focused on workflow discovery and blueprint generation. It does not require child agents for its primary function.

### Potential Child Agents (Future)

| Agent | Purpose | When to Add |
|-------|---------|-------------|
| **Compliance Advisor** | Dedicated governance analysis | When governance needs grow |
| **Integration Selector** | Recommends specific system integrations | When integration咨询需求增加 |
| **Test Generator** | Creates test cases for blueprints | When testing requirements formalize |

### Integration with Enterprise Agents

| Connection | Purpose | Configuration |
|------------|---------|---------------|
| **Power Platform agents** | Corporate policy agents | Peer connection for consultation |
| **IT Service Management** | ITSM agents for ticket creation | Tool-based integration |

---

## Enterprise Considerations

| Consideration | Implication |
|---------------|-------------|
| **Agent governance** | Each agent needs its own access control |
| **Conversation continuity** | Handoffs must preserve context |
| **Agent discovery** | Agents must be findable by other agents |
| **Security boundaries** | Data access differs per agent |

---

## Common Failure Modes

| Failure Mode | Root Cause | Prevention |
|--------------|-----------|------------|
| Wrong agent selected | Vague description | Write detailed capability descriptions |
| Context lost on handoff | No context preservation | Use input/output parameters |
| Circular delegation | Agents calling each other | Define clear escalation limits |
| Agent unavailable | Connection broken | Monitor agent health |

---

## Recommended Defaults

```yaml
agents:
  orchestration_mode: generative
  multi_agent_enabled: false  # Current: single agent
  connections: []
  child_agents: []
  agent_selection: automatic
  context_preservation: true
  max_delegation_depth: 1  # Prevent circular delegation
```

---

## Version History

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-05-23 | Initial specification for multi-agent configuration |