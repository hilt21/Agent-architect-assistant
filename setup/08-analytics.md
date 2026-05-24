# Analytics Configuration

## Purpose

Configure agent performance metrics measurement, reporting, and continuous improvement.

---

## Built-in Analytics Dashboard

| Category | Metrics | Description |
|----------|---------|-------------|
| **Conversation volume** | Sessions, messages, users | Basic usage tracking |
| **Session quality** | Resolution rate, abandonment rate | Outcome-focused |
| **Engagement** | Engagement rate, topic coverage | User interaction quality |
| **Topic performance** | Per-topic resolution rates | Individual topic health |

---

## Key Performance Indicators (KPIs)

| KPI | Formula | Target |
|-----|---------|--------|
| **Resolution rate** | Resolved sessions / Total sessions | > 75% |
| **Abandonment rate** | Abandoned sessions / Total sessions | < 15% |
| **Escalation rate** | Escalated sessions / Total sessions | < 10% |
| **Engagement rate** | Engaged sessions / Total sessions | > 60% |
| **Deflection rate** | Self-service / Total | Variable |

---

## Analytics Review Cadence

| Frequency | Focus |
|-----------|-------|
| **Weekly** | Volume trends, major issues |
| **Monthly** | KPI trends, topic performance |
| **Quarterly** | Comprehensive analysis |

### Monthly Review Items

1. **Deflection rate** - Are users finding answers without escalation?
2. **Resolution rate** - Are conversations ending successfully?
3. **Engagement rate** - Are users entering topics?
4. **Topics with low resolution** - Which topics underperform?
5. **Unrecognized utterances** - What phrases didn't match any topic?
6. **Channel analysis** - Performance differences across channels

---

## Theme Analysis

### AI-Generated Theme Grouping

Copilot Studio analyzes user questions that trigger generative AI responses and groups them into **themes**. This helps identify:
- Common question patterns
- Coverage gaps
- Areas for new topic development

### Theme Review Process

```
1. Review top 10 themes by volume
2. Check resolution rate per theme
3. Identify themes with low quality scores
4. Plan new topics or knowledge additions
5. Iterate agent design
```

---

## Custom Metrics for Agent Architect

| Metric | Type | Purpose |
|--------|------|---------|
| **workflows_discovered** | Counter | Discovery volume |
| **blueprints_generated** | Counter | Output volume |
| **governance_escalations** | Counter | Risk flag rate |
| **avg_complexity_score** | Gauge | Workflow complexity trends |
| **avg_blueprint_completion_time** | Timer | Efficiency measurement |

---

## Data Retention

| Data Type | Default | Enterprise Policy |
|-----------|---------|-------------------|
| **Session metadata** | 90 days | Per compliance |
| **Transcripts** | 30 days | Per privacy |
| **Aggregated metrics** | 2 years | For trends |
| **Custom metrics** | Per config | Variable |

---

## Performance Improvement Loop

```
Collect Data → Analyze → Plan Changes → Implement → Measure
```

---

## Version History

| Version | Date | Change |
|---------|------|--------|
| 1.1.0 | 2026-05-24 | Reformat with result-first configuration items |
| 1.0.0 | 2026-05-23 | Initial version |