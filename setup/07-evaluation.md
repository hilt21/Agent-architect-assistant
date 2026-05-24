# Evaluation Configuration

## Purpose

Configure how the agent is evaluated for quality, accuracy, and effectiveness. Define test cases, scoring criteria, and success thresholds.

## Microsoft Copilot Studio Evaluation Page

The Evaluation page in Copilot Studio provides tools to:
- Create and run test cases
- Score agent responses
- Track performance over time
- Identify failure modes

## Configuration

### Test Case Design

| Test Type | When Required | Criteria |
|-----------|--------------|----------|
| **Unit tests** | All prompt changes | All tests pass |
| **Integration tests** | Topic changes | All flows complete |
| **Evaluation tests** | Weekly | Score >= 80% |
| **Regression tests** | Pre-publish | No degradation |

### Evaluation Schedule

```markdown
| Frequency | Scope | Pass Threshold |
|-----------|-------|---------------|
| Every session | All turns | N/A (logged only) |
| Weekly | 10 random sessions | 80% average |
| Monthly | 50 random sessions | 85% average |
| Pre-publish | Full test suite | 90% average |
```

### Test Case Schema

```yaml
test_case:
  id: string
  category: workflow_discovery|governance|blueprint|implementation
  description: string
  user_input: string
  expected_response:
    type: blueprint|governance_warning|question|escalation
    fields:
      - field_name
      - expected_value
  pass_criteria:
    - criterion: string
      weight: float
```

---

## Why This Matters

Agent behavior changes over time as:
- New topics are added
- Prompt engineering improvements
- Evaluation reveals weaknesses
- Enterprise requirements evolve

Without rigorous evaluation, changes may:
- Introduce regressions
- Degrade conversation quality
- Remove intended behaviors
- Create new failure modes

---

## Enterprise Considerations

| Consideration | Implication |
|----------------|-------------|
| **Change management** | All changes require approval process |
| **Audit trail** | Publishing must be logged |
| **Rollback capability** | Previous versions must be restorable |
| **Staging deployment** | Changes tested before production |

---

## Common Failure Modes

| Failure Mode | Root Cause | Prevention |
|--------------|----------|------------|
| Regression not detected | Testing not comprehensive | Full test suite before publish |
| Evaluation score gaming | Wrong optimization target | Multiple evaluation dimensions |
| Rollback not possible | No version history | Version control everything |
| Hotfix bypassing testing | Urgency overriding rigor | Mandatory testing even for hotfixes |

---

## Recommended Defaults

```yaml
evaluation:
  test_types:
    unit: required
    integration: required
    evaluation: weekly
    regression: pre_publish
  pass_thresholds:
    unit: "100%"
    integration: "100%"
    evaluation: "80%"
    regression: "90%"
  evaluation_schedule:
    weekly_sessions: 10
    monthly_sessions: 50
    pass_threshold: "80%"
```

---

## Version History

| Version | Date | Change |
|---------|------|--------|
| 1.0.0 | 2026-05-23 | Renamed from Testing and Publishing to align with Evaluation page |