# Activity Configuration

## Purpose

Configure how the agent's conversation activity is tracked, monitored, and analyzed during runtime.

## Activity Monitoring Overview

### What Activity Tracks

| Metric | Description | Use Case |
|--------|-------------|----------|
| **Conversation starts** | When users initiate sessions | Volume monitoring |
| **Topic triggers** | Which topics activate and when | Coverage analysis |
| **Message exchange** | Turns per conversation | Engagement measurement |
| **Session outcomes** | Resolved, abandoned, escalated | Quality assessment |
| **User reactions** | Thumbs up/down feedback | Satisfaction tracking |

### Activity Map (Generative Orchestration)

For agents using generative orchestration, the **activity map** shows:
- Which topics, tools, and knowledge were selected
- The reasoning path for agent decisions
- How responses were synthesized

This helps understand how the agent handles multi-intent queries.

---

## Session State Tracking

### Session States

| State | Description | Transition |
|-------|-------------|------------|
| **Unengaged** | Initial state, conversation started | → Engaged when topic triggered |
| **Engaged** | Custom topic or system topic active | → Resolved, Abandoned, Escalated |
| **Resolved** | Conversation completed successfully | End state |
| **Abandoned** | User left without resolution | End state |
| **Escalated** | Transferred to human or other agent | End state |

### System Topics That Trigger Engagement

- **Conversational Boosting** - Knowledge search initiated
- **Escalate** - Human handoff requested
- **Fallback** - No topic matched user query

---

## User Feedback Collection

### Reaction Buttons

Users can provide feedback on any message via:
- 👍 Thumbs up (positive)
- 👎 Thumbs down (negative)

### Follow-up Comments

When a reaction is given, prompt for detailed feedback:
```
"It looks like there was an issue. Please share more details so we can improve."
```

### Feedback Review

| Feedback Type | Where to View | Retention |
|---------------|--------------|-----------|
| **Reactions** | Analytics tab | 28 days |
| **Comments** | Analytics tab | 28 days |
| **Transcripts** | Export on demand | Per policy |

---

## Activity Data for Agent Architect

### Key Metrics to Track

| Metric | Purpose | Target |
|--------|---------|--------|
| **Blueprint completion rate** | How many discoveries lead to blueprints | > 80% |
| **Governance flag rate** | Percentage requiring governance review | Variable |
| **Average session length** | Turns per workflow discovery | 15-30 turns |
| **Escalation rate** | Sessions requiring human help | < 10% |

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

## Enterprise Considerations

| Consideration | Implication |
|---------------|-------------|
| **Privacy** | Conversation transcripts contain sensitive data |
| **Retention** | Define how long to keep activity data |
| **Access control** | Limit who can view full transcripts |
| **GDPR** | User consent may be required for tracking |

---

## Common Failure Modes

| Failure Mode | Root Cause | Prevention |
|--------------|-----------|------------|
| Low engagement rate | Topic coverage gaps | Add topics for common queries |
| High abandonment | Unclear agent capabilities | Improve greeting and instructions |
| Missing reaction data | Feedback not prompted | Ask for feedback after key moments |

---

## Recommended Defaults

```yaml
activity:
  session_tracking: true
  topic_trigger_logging: true
  message_logging: true
  outcome_tracking: true
  reaction_collection: true
  comment_prompts: true
  activity_map_enabled: true  # For generative orchestration
  custom_metrics:
    workflows_discovered: true
    blueprints_generated: true
    governance_escalations: true
```