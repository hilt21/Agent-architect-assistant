# Evaluation Configuration

## Purpose

Configure agent evaluation for quality, accuracy, and effectiveness. Define test cases, scoring criteria, and success thresholds.

---

## Test Case Design

| Test Type | When Required | Pass Criteria |
|-----------|--------------|---------------|
| **Unit tests** | All prompt changes | 100% pass |
| **Integration tests** | Topic changes | All flows complete |
| **Evaluation tests** | Weekly | Score >= 80% |
| **Regression tests** | Pre-publish | No degradation |

---

## Evaluation Schedule

| Frequency | Scope | Pass Threshold |
|-----------|-------|---------------|
| Every session | All turns | Logged only |
| Weekly | 10 random sessions | 80% average |
| Monthly | 50 random sessions | 85% average |
| Pre-publish | Full test suite | 90% average |

---

## Test Case Schema

```yaml
test_case:
  id: string
  category: workflow_discovery | governance | blueprint | implementation
  description: string
  user_input: string
  expected_response:
    type: blueprint | governance_warning | question | escalation
    fields:
      - field_name
      - expected_value
  pass_criteria:
    - criterion: string
      weight: float
```

---

## Pass Thresholds

| Test Type | Threshold | Notes |
|-----------|-----------|-------|
| **Unit** | 100% | All tests must pass |
| **Integration** | 100% | All flows complete |
| **Evaluation** | 80% | Weekly check |
| **Regression** | 90% | Pre-publish check |

---

## Version History

| Version | Date | Change |
|---------|------|--------|
| 1.1.0 | 2026-05-24 | Reformat with result-first configuration items |
| 1.0.0 | 2026-05-23 | Renamed from Testing and Publishing to align with Evaluation page |