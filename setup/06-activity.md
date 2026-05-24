# Activity Configuration

## Purpose

Configure how conversation activity is tracked, monitored, and analyzed during runtime.

---

## Activity Tracking

| Metric | Description | Use Case |
|--------|-------------|----------|
| **Conversation starts** | Session initiations | Volume monitoring |
| **Topic triggers** | Topics activated and when | Coverage analysis |
| **Message exchange** | Turns per conversation | Engagement measurement |
| **Session outcomes** | Resolved, abandoned, escalated | Quality assessment |
| **User reactions** | Thumbs up/down feedback | Satisfaction tracking |

---

## Session States

| State | Description | Transition |
|-------|-------------|------------|
| **Unengaged** | Initial state | → Engaged when topic triggered |
| **Engaged** | Custom or system topic active | → Resolved, Abandoned, Escalated |
| **Resolved** | Completed successfully | End state |
| **Abandoned** | User left without resolution | End state |
| **Escalated** | Transferred to human/other agent | End state |

### System Topics That Trigger Engagement

- **Conversational Boosting** - Knowledge search initiated
- **Escalate** - Human handoff requested
- **Fallback** - No topic matched user query

---

## User Feedback Collection

### Reaction Buttons

| Reaction | Meaning |
|----------|---------|
| 👍 Thumbs up | Positive feedback |
| 👎 Thumbs down | Negative feedback |

### Follow-up Prompts

When reaction is given:
```
"It looks like there was an issue. Please share more details so we can improve."
```

### Feedback Retention

| Type | Where to View | Retention |
|------|--------------|-----------|
| **Reactions** | Analytics tab | 28 days |
| **Comments** | Analytics tab | 28 days |
| **Transcripts** | Export on demand | Per policy |

---

## Activity Map (Generative Orchestration)

For generative orchestration agents, the activity map shows:
- Which topics, tools, and knowledge were selected
- Reasoning path for agent decisions
- How responses were synthesized

This helps understand multi-intent query handling.

---

## Custom Metrics for Agent Architect

| Metric | Type | Target | Purpose |
|--------|------|--------|---------|
| **Blueprint completion rate** | gauge | > 80% | Discovery to blueprint ratio |
| **Governance flag rate** | gauge | Variable | Sessions requiring governance review |
| **Average session length** | gauge | 15-30 turns | Workflow discovery efficiency |
| **Escalation rate** | gauge | < 10% | Sessions requiring human help |

### Custom Activity Variables

```yaml
activity:
  custom_metrics:
    - name: "workflows_discovered"
      type: counter
      description: "Number of workflows fully discovered"
    - name: "blueprints_generated"
      type: counter
      description: "Number of blueprints created"
    - name: "governance_escalations"
      type: counter
      description: "Sessions escalated for governance review"
    - name: "average_complexity_score"
      type: gauge
      description: "Average complexity of discovered workflows"
```

---

## Version History

| Version | Date | Change |
|---------|------|--------|
| 1.1.0 | 2026-05-24 | Reformat with result-first configuration items |
| 1.0.0 | 2026-05-23 | Initial version |