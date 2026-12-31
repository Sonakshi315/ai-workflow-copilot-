# TrustFlow — Usability Testing & Iteration

## 1. Objective

Evaluate whether a first-time user can navigate TrustFlow, understand AI-generated recommendations, distinguish verified evidence from missing or conflicting information, make review decisions and trace those decisions through the audit log.

**Prototype:** [https://trustflow-ticket-trail.lovable.app/](https://trustflow-ticket-trail.lovable.app/)

## 2. Testing Overview

- **Testing approach:** Usability inspection and functional walkthrough.
- **Environment:** Public prototype.
- **Date:** 31 December 2026.
- **Test data:** Fictional demonstration tickets.
- **Areas evaluated:** Onboarding, dashboard, ticket review, decision controls, audit history and settings.

The evaluation followed the primary user journey and covered high-confidence, low-confidence and conflicting-information scenarios.

## 3. User Journey Evaluation

| Journey                                  | Observation                                                                                                                | Result    |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | --------- |
| Onboarding                               | Three-step onboarding introduces the product, workflow selection and approval preferences.                                 | Completed |
| Dashboard                                | Overview displays ticket counts, pending reviews, recent decisions and navigation.                                         | Completed |
| High-confidence ticket (TF-4826)         | The 94% recommendation is separated from verified evidence and AI inference. A high-impact refund requires human approval. | Completed |
| Low-confidence ticket (TF-4821)          | The 41% recommendation displays three missing information items and separates verified records from AI inference.          | Completed |
| Conflicting-information ticket (TF-4817) | Conflicting CRM and billing records are explicitly identified.                                                             | Completed |
| Human decision workflow                  | Approval requires evidence acknowledgment. Override requires a decision and a reason.                                      | Completed |
| Audit history                            | Approval and override decisions appear with reviewer information, timestamps and final decisions.                          | Completed |
| Dashboard updates                        | Ticket statuses, review queue count and recent decisions update after human decisions.                                     | Completed |

## 4. Key Findings

### Finding 1 — Evidence-backed recommendations

The high-confidence ticket displayed:

- Confidence score of 94%.
- Two verified information records.
- One AI-generated inference.
- A warning that a high-impact refund requires a human decision.

The low-confidence ticket displayed:

- Confidence score of 41%.
- Three explicitly listed missing information items.
- Supporting billing, usage and policy records.
- A warning against proceeding without sufficient evidence.

**Finding:** The separation between verified evidence, AI inference and missing information makes the recommendation easier to evaluate.

### Finding 2 — Conflicting information

Ticket TF-4817 displayed conflicting CRM and billing information regarding the customer's subscription plan and applicable SLA.

The conflicting records were individually marked, with a warning explaining the disagreement.

**Finding:** The source of uncertainty is visible instead of being hidden behind a single AI recommendation.

### Finding 3 — Human decisions and auditability

Two demonstration decisions were completed:

| Ticket  | AI confidence | Human action | Final decision                         |
| ------- | ------------: | ------------ | -------------------------------------- |
| TF-4826 |           94% | Approved     | Refund duplicate charge                |
| TF-4821 |           41% | Overridden   | Request more information from customer |

Both decisions appeared in the audit log with reviewer information, timestamps and final decisions.

The dashboard's pending review count also decreased from four to two.

**Finding:** The workflow preserves the distinction between the original AI recommendation and the final human decision.

## 5. Usability Issues Identified

| Issue                                                | Location                          | Impact                                                       | Suggested improvement                                             |
| ---------------------------------------------------- | --------------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------- |
| Mascot overlaps the refund-limit section.            | Onboarding — Approval Preferences | Minor visual obstruction around a configuration control.     | Reposition or hide the mascot within the onboarding layout.       |
| Reviewer column is clipped.                          | Audit Log                         | Reviewer information is difficult to read completely.        | Adjust column widths or introduce horizontal scrolling.           |
| Intermittent error page after decision confirmation. | Approval and Override workflows   | Creates uncertainty despite successful decision persistence. | Investigate post-confirmation navigation and rendering behaviour. |

## 6. Improvement Priorities

| Priority | Improvement                      | Validation                                                                        |
| -------- | -------------------------------- | --------------------------------------------------------------------------------- |
| High     | Fix audit-log table overflow.    | Confirm full reviewer name and role are visible.                                  |
| Medium   | Reposition onboarding mascot.    | Confirm the refund-limit dropdown is unobstructed.                                |
| High     | Investigate post-decision error. | Repeat approval and override flows and confirm the success state remains visible. |

These are proposed improvements. Implementation and retesting remain pending.

## 7. Conclusion

The inspection confirmed that the central TrustFlow workflow is functional in the demonstration environment.

The prototype communicates AI confidence, supporting evidence, missing information and conflicting sources. It also enforces human review for high-impact actions and records approval and override decisions.

The main areas requiring improvement are audit-log readability, onboarding layout and post-decision navigation stability.

**Next step:** Validate these findings through moderated sessions with first-time users and retest the interface after implementing the identified improvements.

**Scope limitation:** The findings represent a prototype inspection and should not be treated as statistically representative user research.
