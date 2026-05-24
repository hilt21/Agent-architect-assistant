# Knowledge Configuration

## Purpose

Configure knowledge sources and loading strategy for the agent. Knowledge determines what information the agent can draw upon during conversations.

---

## Knowledge Sources Configuration

| Source | Status | Content |
|--------|--------|---------|
| **System Prompt** | Active | `prompts/system-prompt.md` |
| **Topic Specifications** | Active | `topics/*.md` |
| **Blueprint Schemas** | Active | `prompts/blueprint-schema.md` |
| **Example Workflows** | Active | `examples/*.md` |
| **Evaluation Criteria** | Active | `evaluations/*.md` |
| **Enterprise Systems** | Not Connected | Requires enterprise integration |

---

## Knowledge Loading Strategy

### Phase 1: Session Start

| Load | Content |
|------|---------|
| System prompt | `prompts/system-prompt.md` |
| Topic specifications | Active topics for this session |

### Phase 2: Topic Activation

| Load | Content |
|------|---------|
| Topic-specific knowledge | Current topic's behavior spec |
| Example workflows | Relevant prior art for context |
| Blueprint schemas | Output format for generation |

### Phase 3: During Conversation

| Action | Behavior |
|--------|----------|
| Reference loaded knowledge | Only use loaded sources |
| Flag unknown information | "I do not have information about X" |
| No external access | Web search disabled by default |

---

## Agent Architect Knowledge Configuration

| Setting | Value | Reason |
|---------|-------|--------|
| **External sources** | Disabled | Prevent hallucination of non-verified capabilities |
| **Web search** | `false` | User provides all workflow details |
| **Tenant graph** | `false` | Not needed for reasoning-focused agent |

> **Note**: Agent Architect is primarily a reasoning agent that extracts workflow specifications from user conversations. Pre-indexed knowledge is less relevant than for general Q&A agents. All system references should come from user confirmation.

---

## Knowledge Update Triggers

| Trigger | Action |
|---------|--------|
| Copilot Studio feature release | Update relevant topic specifications |
| New blueprint schema | Update `prompts/blueprint-schema.md` |
| New evaluation criteria | Update `evaluations/` |
| Enterprise system addition | Add to relevant examples |
| Governance regulation change | Update `AGENTS.md` governance rules |

---

## Version History

| Version | Date | Change |
|---------|------|--------|
| 1.1.0 | 2026-05-24 | Reformat with result-first configuration items |
| 1.0.0 | 2026-05-23 | Initial version |