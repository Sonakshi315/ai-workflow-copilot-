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

**Objective:** Determine whether TrustFlow is reliable enough to show recommendations to support agents for review.

### Stage 1: Shadow Mode
- AI analyses tickets without showing recommendations to agents.
- Human reviewers independently resolve the same tickets.
- Compare AI recommendations against verified human decisions.
- Record missing evidence, incorrect claims and policy violations.

### Stage 2: Assisted Review
Move to Assisted Review only after evaluating at least 50 representative tickets.

**Proposed ship criteria:**
- Zero unsupported high-impact actions.
- At least 95% evidence traceability.
- At least 90% agreement between AI recommendations and verified human decisions.

### Kill / Hold Criteria
Remain in Shadow Mode if any high-impact policy violation occurs, evidence traceability falls below 95%, or reviewer agreement falls below 90%.

Investigate failures, improve the workflow and repeat the evaluation before expanding access.

## 5. Final Decision Rule

TrustFlow should not move towards greater automation simply because its confidence scores are high.

It should progress only when recommendations are supported by evidence, policy-compliant and consistently validated by human reviewers.
