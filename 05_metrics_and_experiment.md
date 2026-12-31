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

## 4. Staged Rollout: Shadow → Assisted Review → Selective Auto-Approve

### Hypothesis

If TrustFlow provides supporting evidence, confidence levels and clear warnings before asking teams to act, reviewers will be able to validate AI recommendations more efficiently without increasing unsupported or policy-violating actions.

Automation should expand only after the system demonstrates reliable performance on representative tickets.

### Stage 1: Shadow Mode

**Purpose:** Evaluate AI recommendations without showing them to agents or allowing AI to influence their decisions.

**Duration:** Up to two weeks.

**Process:**
- Collect at least 50 representative tickets.
- Include routine, missing-data, conflicting-source, low-confidence and high-impact cases.
- Let human reviewers independently resolve the tickets.
- Compare AI recommendations against verified human decisions.
- Record missing evidence, incorrect claims and policy violations.
- Measure reviewer agreement and evidence traceability.

**Proposed exit criteria:**
- Zero unsupported high-impact actions.
- At least 95% evidence traceability.
- At least 90% agreement with verified human decisions.

If 50 representative tickets are not available within two weeks, extend the evaluation rather than reducing the sample requirement.

### Stage 2: Assisted Review

**Purpose:** Show AI recommendations to agents while keeping consequential decisions under human control.

**Process:**
- Display AI recommendations, confidence scores and supporting evidence.
- Highlight missing or conflicting information.
- Require human approval for refunds, credits and escalations.
- Record human edits, overrides and approvals in the audit log.
- Compare AI recommendations with final human decisions.

**Proposed monitoring criteria:**
- Unsupported action rate.
- Evidence traceability.
- Reviewer agreement.
- Override frequency.
- Time to resolution.

**Pause expansion if:**
- An unsupported high-impact action or policy violation occurs.
- Evidence traceability falls below 95%.
- Reviewer agreement falls below 90%.

Investigate the failure, correct the underlying issue and repeat the evaluation before proceeding.

### Stage 3: Selective Auto-Approve

**Purpose:** Automate only a narrow category of low-risk, reversible actions after sufficient validation.

An action can become eligible only when:
- It is explicitly allow-listed by the customer.
- All required evidence is available and consistent.
- It meets a separately calibrated confidence threshold.
- It falls within configured monetary and risk limits.
- It has a documented recovery path.

High-value refunds, disputed payments, policy exceptions, missing-data cases and conflicting-source cases must remain under human review.

**Rollout approach:**
- Start with a small monitored cohort.
- Keep human review available.
- Monitor automated actions and their outcomes.
- Maintain an immediate kill switch.
- Expand only after the results remain within the agreed guardrails.

Selective Auto-Approve is a future rollout stage, not a claim that TrustFlow currently executes automated transactions.

## 5. Sample-Size Logic

The initial 50-ticket Shadow Mode evaluation is intended for feasibility testing and identifying common failure patterns. It is not sufficient by itself to establish a very low failure rate.

The rollout should use the following approach:

| Stage | Sample-size approach | Purpose |
|---|---|---|
| Shadow Mode | At least 50 representative tickets | Initial comparison of AI recommendations with human decisions. |
| Assisted Review | Continue collecting reviewed tickets across different case types. | Monitor reviewer agreement, overrides and evidence quality. |
| Selective Auto-Approve | Build a larger validation set, with approximately 300 independent eligible cases as an initial statistical reference. | Evaluate whether the observed failure rate is sufficiently low for the proposed action category. |

**Why approximately 300 cases?**

As a statistical planning reference, observing zero failures in approximately 300 independent cases gives an approximate 95% upper confidence bound of 1% on the true failure rate. This is commonly described using the rule of three.

This is not a guarantee of safety. The estimate depends on the observations being sufficiently independent and representative. Different action categories and high-impact cases must also be evaluated separately.

The sample size should be increased if the risk level, case diversity or observed failure patterns require it.

## 6. Kill / Rollback Criteria

Immediately disable Selective Auto-Approve for the affected action if:

- An unsupported or policy-violating action is executed.
- Required evidence is missing or contradictory.
- An action exceeds its configured approval limit.
- Audit logging or monitoring fails.

Return the affected workflow to Assisted Review or Shadow Mode.

Investigate the cause, fix the issue and require a fresh evaluation before enabling automation again.

## 7. Final Decision Rule

TrustFlow should not move towards greater automation simply because its confidence scores are high.

It should progress only when recommendations are supported by evidence, policy-compliant and consistently validated by human reviewers.

**The goal is not maximum automation. The goal is reliable automation with clear human accountability.**
