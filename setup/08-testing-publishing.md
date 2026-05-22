# Testing and Publishing Configuration

## Purpose

Configure testing requirements and publishing process for agent updates.

## Configuration

### Testing Requirements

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

### Publishing Process

```markdown
1. Authoring:
   - Edit topic specification or prompt
   - Document change rationale

2. Testing:
   - Run unit tests
   - Run integration tests
   - Score with evaluation rubric

3. Review:
   - Solution architect review
   - Governance review (if applicable)
   - Platform team approval

4. Publishing:
   - Merge to main branch
   - Deploy to staging
   - Smoke test
   - Promote to production
```

---

## Why This Matters

Agent behavior changes over time as:
- New topics are added
- Prompt engineering improvements
- Evaluation reveals weaknesses
- Enterprise requirements evolve

Without rigorous testing, changes may:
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
testing_publishing:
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
  publishing_process:
    steps:
      - authoring
      - testing
      - review
      - staging_deployment
      - smoke_test
      - production_promotion
    approval_required:
      - solution_architect
      - platform_team
    rollback_available: true
  evaluation_schedule:
    weekly_sessions: 10
    monthly_sessions: 50
    pass_threshold: "80%"
```