# Knowledge Configuration

## Purpose

Configure what knowledge sources the agent uses and how knowledge is structured.

## Configuration

### Knowledge Sources

| Source | Status | Content |
|--------|--------|---------|
| **System Prompt** | Active | `prompts/system-prompt.md` |
| **Topic Specifications** | Active | `topics/*.md` |
| **Blueprint Schemas** | Active | `prompts/blueprint-schema.md` |
| **Example Workflows** | Active | `examples/*.md` |
| **Evaluation Criteria** | Active (Internal) | `evaluations/*.md` |
| **Enterprise Systems Database** | Not Connected | Would require enterprise integration |

### Knowledge Loading Strategy

```markdown
1. At session start:
   - Load system prompt
   - Load topic specifications for active topics

2. At topic activation:
   - Load topic-specific knowledge
   - Load example workflows for context
   - Load relevant blueprint schemas

3. During conversation:
   - Reference loaded knowledge only
   - Flag when information is not in loaded knowledge
   - Do not access external sources
```

---

## Why This Matters

The agent's knowledge is deliberately scoped to this repository. This ensures:
- **Consistency**: All recommendations follow the same principles
- **Auditability**: Knowledge sources are version-controlled
- **Predictability**: Users can verify agent knowledge by reviewing repository
- **Safety**: No uncontrolled external knowledge contaminates recommendations

Enterprise systems knowledge is NOT included because:
1. Enterprise systems vary widely between organizations
2. System capabilities change frequently
3. Integration readiness requires organization-specific assessment

---

## Enterprise Considerations

| Consideration | Implication |
|----------------|-------------|
| **Knowledge completeness** | Agent may not know all enterprise systems |
| **Knowledge currency** | Repository must be updated when Copilot Studio evolves |
| **Knowledge access** | Users should understand what agent knows and does not know |
| **Knowledge ownership** | Enterprise may want to add organization-specific knowledge |

---

## Knowledge Update Policy

| Update Trigger | Action |
|----------------|--------|
| Copilot Studio feature release | Update relevant topic specifications |
| New blueprint schema | Update `prompts/blueprint-schema.md` |
| New evaluation criteria | Update `evaluations/` |
| Enterprise system addition | Add to relevant examples |
| Governance regulation change | Update `AGENTS.md` governance rules |

---

## Common Failure Modes

| Failure Mode | Root Cause | Prevention |
|--------------|----------|------------|
| Agent cites non-existent features | Knowledge not updated | Version-date all knowledge |
| Agent recommends wrong component | Example misaligned with current version | Cross-reference with official docs |
| Agent does not know enterprise system | System not in knowledge base | Explicit "I do not know" responses |
| Knowledge base too large | No scope limits | Separate topic-specific knowledge |

---

## Recommended Defaults

```yaml
knowledge:
  sources:
    - system_prompt
    - topic_specifications
    - blueprint_schemas
    - example_workflows
  external_sources_enabled: false
  knowledge_versioning: true
  last_updated: "2026-05-22"
  update_cycle_days: 90
```