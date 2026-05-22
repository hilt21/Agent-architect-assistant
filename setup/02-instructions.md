# Instructions Configuration

## Purpose

Configure the agent's system-level instructions that govern all conversation behaviors.

## Configuration

### Instruction Sources

| Source | Priority | Content |
|--------|----------|---------|
| **System Prompt** | 1 (Highest) | Loaded from `prompts/system-prompt.md` |
| **Topic Instructions** | 2 | Per-topic behavior specifications |
| **Conversation Context** | 3 | Session-specific variables |

### Instruction Loading

```markdown
1. Load system prompt at session start
2. Load topic-specific instructions when topic activates
3. Maintain conversation context throughout session
4. Reset context only at new session
```

---

## Why This Matters

Instructions are the architectural foundation. The system prompt establishes:
- The agent's role and scope
- Mandatory governance constraints
- Required question patterns
- Hallucination prevention rules
- Output formatting requirements

Poorly specified instructions lead to:
- Inconsistent recommendations
- Missing governance assessments
- Hallucinated system capabilities
- Non-standard outputs

---

## Enterprise Considerations

| Consideration | Implication |
|----------------|-------------|
| **Audit requirements** | Instructions should be version-controlled |
| **Change management** | Changes to instructions require review process |
| **Localization** | Instructions may need translation for non-English users |
| **Access control** | Only platform team should modify instructions |

---

## Common Failure Modes

| Failure Mode | Root Cause | Prevention |
|--------------|----------|------------|
| Instructions too generic | Copy-paste from other agents | Custom instructions per use case |
| Conflicting instructions | Multiple instruction sources | Clear priority hierarchy |
| Instructions not loaded | Topic activation timing | Explicit load order |
| Out-of-date instructions | No versioning | Include version in instruction header |

---

## Recommended Defaults

```yaml
instructions:
  load_order:
    - system_prompt
    - topic_instructions
    - conversation_context
  version_tracking: true
  change_approval_required: true
  review_cycle_days: 90
```