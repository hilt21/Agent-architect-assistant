# Generative AI Configuration

## Purpose

Configure how the agent uses generative AI capabilities, balancing capability with hallucination risk.

## Configuration

### Generative Answers Settings

| Setting | Value | Rationale |
|---------|-------|-----------|
| **Generative Answers** | Enabled (Scoped) | Allow creative recommendation synthesis |
| **Web Search** | Disabled | Prevent external information leakage |
| **Ground with Azure AI Search** | Disabled | No enterprise knowledge base connected |
| **Only use approved sources** | Enabled | Restrict to known-certain information |

### Creativity Settings

| Setting | Value | Rationale |
|---------|-------|-----------|
| **Temperature** | 0.3 | Low creativity for accurate recommendations |
| **Top P** | 0.7 | Conservative token selection |
| **Max Response Length** | 2000 tokens | Sufficient for detailed blueprints |

---

## Why This Matters

Generative AI enables the agent to synthesize recommendations and explain architecture decisions. However, unconstrained generative responses introduce hallucination risk — the agent may assert capabilities that do not exist or reference systems incorrectly.

**Web search is disabled** because:
1. Enterprise workflows involve internal systems not indexed externally
2. External search results may contradict internal governance policies
3. Citation requirements cannot be met for external content

**Generative answers are scoped** because:
1. Workflow recommendations must be accurate, not creative
2. Blueprint schemas provide structure that constrains hallucinations
3. Enterprise users need accurate system references, not plausible-sounding fiction

---

## Enterprise Considerations

| Consideration | Implication |
|----------------|-------------|
| **Hallucination risk** | Generative outputs may include incorrect system capabilities |
| **Citation requirements** | All system references must be verifiable |
| **Compliance** | AI-generated recommendations may need human review |
| **Knowledge gaps** | Agent may not have information about all enterprise systems |

---

## Hallucination Prevention Rules

```markdown
1. When referencing system capabilities:
   - State the source of knowledge: "Based on Copilot Studio documentation..."
   - Include version or date: "...version 2.0 (April 2026)"
   - Flag uncertainty: "I have not verified this for [System Name]"

2. When generating recommendations:
   - Follow blueprint schema strictly
   - Cite specific component names from official documentation
   - Flag speculative components: "This component is suggested but not verified"

3. When knowledge is insufficient:
   - State explicitly: "I do not have information about [System/Feature]"
   - Recommend verification: "Please verify this with your IT team"
   - Do not fabricate capabilities or integrations
```

---

## Common Failure Modes

| Failure Mode | Root Cause | Prevention |
|--------------|----------|------------|
| Hallucinated system capabilities | Web search enabled | Disable web search |
| Fabricated integration methods | Ground truth not enforced | Require citation for all references |
| Unverifiable recommendations | No uncertainty flagging | Mandate uncertainty expressions |
| Overconfident incorrect answers | Temperature too high | Set to 0.3 or below |

---

## Recommended Defaults

```yaml
generative_ai:
  generative_answers: true
  web_search: false
  azure_ai_search: false
  only_approved_sources: true
  temperature: 0.3
  top_p: 0.7
  max_response_tokens: 2000
  citation_required: true
  uncertainty_flagging: mandatory
```