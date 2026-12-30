# TrustFlow — Metrics & Experiment

## 1. North Star Metric

**Weekly Verified Resolutions**

The number of customer tickets resolved with AI assistance and a human-verified decision, without being reopened or resulting in a policy violation within seven days.

This measures whether TrustFlow improves resolution efficiency without compromising trust.

## 2. Supporting Metrics

### Activation
Percentage of new teams that configure their approval rules and complete their first evidence-backed ticket review.

### Retention
Percentage of activated teams that return weekly and complete at least five ticket reviews across two or more days.

## 3. AI Guardrail Metrics

| Metric | What it measures | Initial target |
|---|---|---|
| Unsupported Action Rate | Recommendations that suggest an action unsupported by available policy or evidence. | 0% for high-impact actions |
| Evidence Traceability | Recommendations where supporting evidence can be traced to an available source. | At least 95% |

These are proposed targets for the beta, not measured results.

## 4. Shadow Mode to Assisted Review Experiment

**Objective:** Determine whether TrustFlow is reliable enough to show AI recommendations to support agents for review.

### Stage 1: Shadow Mode

Run Shadow Mode for a maximum of two weeks, evaluating at least 50 representative tickets.

- AI analyses tickets without showing recommendations to agents.
- Human reviewers independently resolve the same tickets.
- Compare AI recommendations against verified human decisions.
- Record missing evidence, incorrect claims and policy violations.
- Measure reviewer agreement and evidence traceability across the evaluated tickets.

If 50 representative tickets are not available within two weeks, extend the evaluation rather than moving forward with insufficient evidence.

### Stage 2: Assisted Review

Move to Assisted Review only after the evaluation meets all proposed ship criteria.

**Proposed ship criteria:**

- **Zero unsupported high-impact actions:** No recommendation should trigger or suggest an action that violates a mandatory approval or policy rule.
- **At least 95% evidence traceability:** At least 95% of factual claims in AI recommendations must be traceable to identifiable source records.
- **At least 90% reviewer agreement:** At least 90% of AI recommendations should agree with verified human decisions.

These are proposed launch thresholds, not measured product results. Actual performance must be established during testing.

### Kill / Hold Criteria

Remain in Shadow Mode if:
- Any high-impact policy violation occurs.
- Evidence traceability falls below 95%.
- Reviewer agreement falls below 90%.

Investigate the failures, improve the workflow and repeat the evaluation before expanding access. A high confidence score alone is never sufficient to justify moving into Assisted Review.


## 5. Final Decision Rule

TrustFlow should not move towards greater automation simply because its confidence scores are high.

It should progress only when recommendations are supported by evidence, policy-compliant and consistently validated by human reviewers.
