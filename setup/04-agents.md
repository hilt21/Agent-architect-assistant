# Agents Configuration (Multi-Agent)

## Purpose

Configure multi-agent orchestration for coordinated problem-solving across specialized agents.

---

## Agent Hierarchy

| Level | Description | Example |
|-------|-------------|---------|
| **Parent agent** | Top-level coordinator | Copilot Agent Architect |
| **Child agents** | Specialized agents called by parent | HR Agent, Finance Agent |
| **Connected agents** | Peer agents for handoff/consultation | Other team's agents |

---

## Agent Connection Configuration

| Property | Required | Description |
|----------|----------|-------------|
| **Agent name** | Yes | Name of the connected agent |
| **Description** | Yes | Purpose and capabilities (critical for selection) |
| **Direction** | Yes | `Parent→Child`, `Child→Parent`, or `Peer` |
| **Conversation style** | No | Match connected agent's style |

### Agent Description Examples

| Quality | Example |
|---------|---------|
| **Good** | `"HR-specific agent for employee benefits. Handles PTO requests, health insurance inquiries, and retirement plans. Returns structured data, does not process transactions."` |
| **Bad** | `"HR Agent"` ← Too vague for proper delegation |

---

## Orchestration Modes

| Mode | Description | Use When |
|------|-------------|----------|
| **Generative** | Parent auto-selects best child based on description | Multi-domain agents |
| **Classic** | Explicit tool calls to child agents | Sequential specialist tasks |

---

## When to Use Child Agents

| Scenario | Benefit | Example |
|---------|---------|---------|
| **Domain specialization** | Experts handle specific areas | Separate HR, Finance, IT agents |
| **Scale** | Distribute load | Customer service vs technical support |
| **Security boundary** | Different access controls | Finance agent with restricted data |
| **Complexity management** | Decompose large agents | Approval agent + inquiry agent |

---

## When to Connect Peer Agents

| Scenario | Benefit | Example |
|---------|---------|---------|
| **Handoff** | Transfer to specialist | General → Technical support |
| **Consultation** | Expert input without transfer | Sales agent consulting inventory |
| **Escalation** | Route to appropriate team | Customer service → Account manager |

---

## Agent Architect Multi-Agent Design

### Current Architecture

| Setting | Value | Notes |
|---------|-------|-------|
| **Orchestration mode** | `generative` | Auto-selects based on description |
| **Multi-agent enabled** | `false` | Single unified agent |
| **Child agents** | `[]` | Not required for core function |
| **Max delegation depth** | `1` | Prevents circular delegation |

> **Note**: Agent Architect operates as a **single specialized agent** focused on workflow discovery and blueprint generation. The 4-stage lifecycle is designed as sequential flow within one agent.

### Optional Future Child Agents

| Agent | Purpose | When to Add |
|-------|---------|-------------|
| **Compliance Advisor** | Dedicated governance analysis | When governance needs grow |
| **Integration Selector** | Recommends system integrations | When integration needs increase |
| **Test Generator** | Creates test cases for blueprints | When testing formalizes |

---

## Version History

| Version | Date | Change |
|---------|------|--------|
| 1.1.0 | 2026-05-24 | Reformat with result-first configuration items |
| 1.0.0 | 2026-05-23 | Initial specification for multi-agent configuration |