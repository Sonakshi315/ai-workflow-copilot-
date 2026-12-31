# TrustFlow — PRD & Product Strategy

## 1. Product Overview

**Product:** TrustFlow — AI Workflow Copilot

**Target users:** Customer Support Team Leads at mid-sized B2B companies.

TrustFlow helps support teams handle customer tickets using AI while keeping humans involved in important decisions.

The problem is not that AI cannot generate responses. The problem is that users often don't know whether those responses are correct. They end up checking everything manually, which defeats the purpose of automation.

Our goal is to make AI recommendations easier to understand and verify, rather than simply automating more tasks.

## 2. Target User & Core JTBD

**Primary persona:** Customer Support Team Lead handling refunds and escalations.

Their responsibilities include reviewing customer complaints, resolving difficult tickets, following company policies and ensuring that responses are accurate.

**Core Job to Be Done:**

When a customer raises a complaint or refund request, I want AI to analyse the available information and suggest the next step with supporting evidence, so I can resolve the issue faster without blindly trusting its recommendation.

**What this user needs:**
- Clear reasons behind AI recommendations.
- Access to the records used by AI.
- Warnings when information is missing or conflicting.
- The ability to correct or override AI decisions.
- A record of important decisions.

## 3. Three Features We Will Build

Considering that we have one AI Engineer, one Full-Stack Engineer and only four weeks, we should focus on three features.

### Feature 1: Evidence-backed recommendations

Every AI recommendation should show:
- Suggested action and confidence score.
- Supporting records and their sources.
- Information inferred by AI.
- Missing or conflicting evidence.

**Example:** A customer requests a $1,840 refund for unused seats. The invoice confirms the number of seats billed, and usage records show inactive seats. However, the original cancellation request is missing.

Instead of treating the refund as confirmed, TrustFlow should explain what is still unknown.

### Feature 2: Smart Review Queue

Not every ticket needs the same level of attention. TrustFlow should bring uncertain and high-risk tickets to the top of the review queue.

Tickets requiring review include:
- Low-confidence recommendations.
- Missing or conflicting evidence.
- High-value refunds or credits.
- Important customer escalations.

Refunds or credits above the configured threshold must always require human approval, regardless of AI confidence.

### Feature 3: Human Decisions & Audit Log

Users should be able to:
- Approve an AI recommendation.
- Edit the suggested response.
- Override the recommendation.
- Reject it with a reason.

Every action should be recorded with the original AI recommendation, the human decision, the reason and the timestamp.

This helps teams understand what AI suggested and what was ultimately decided.

## 4. Anti-Roadmap — What We Won't Build Yet

With a four-week timeline, trying to build everything would be a mistake.

| Feature | Why we're leaving it out |
|---|---|
| Fully automated refund processing | Financial decisions need human approval. |
| Custom AI model training | Too much development effort for the first release. |
| Integration with every CRM and ticketing platform | We should validate the core workflow before expanding integrations. |
| Voice and omnichannel support | Not necessary for testing our main product idea. |

We can reconsider these features after validating the initial product.

## 5. AI Failure Matrix

AI can fail in different ways, so TrustFlow should respond based on the type and impact of the failure. The goal is to make uncertainty visible and prevent unsupported decisions.

| Scenario | UX pattern | Exact microcopy | Fallback | Feedback signal captured |
|---|---|---|---|---|
| **Low confidence / unclear input** | Show a warning beside the recommendation and highlight missing information. Move the ticket to the review queue. | "We couldn't verify the cancellation date. Please check the customer's account history before deciding." | Ask the reviewer to check the account history or request the missing information. Do not recommend an automatic refund. | Whether the reviewer requests more information, edits the recommendation, or overrides it. |
| **Conflicting sources** | Display both conflicting records side by side and mark the recommendation as requiring review. | "The billing record shows a payment, but another record shows a reversal. We couldn't confirm the final payment status." | Pause the recommendation and ask the reviewer to verify the records with the billing team. | Which source the reviewer considers correct and whether the conflict is resolved. |
| **User overrides AI** | Keep the original AI recommendation visible and open a reason field when the reviewer selects Override. | "You're changing the AI recommendation. Add a reason so this decision can be reviewed later." | Save the human decision separately from the AI recommendation. Preserve both in the audit log. | Original recommendation, final decision, override reason, reviewer and timestamp. |
| **High-impact action** | Show a prominent approval warning and disable automatic execution, regardless of confidence score. | "This action exceeds your approval threshold. Human approval is required before proceeding." | Keep the action pending until an authorised reviewer approves or rejects it. Do not send a customer-facing promise or execute the action automatically. | Approval or rejection, reviewer identity, decision time and any policy exception. |
| **Response takes longer than 8 seconds** | Show a processing state. After 8 seconds, offer the option to keep waiting or switch to manual review. | "This is taking longer than expected. You can keep waiting or continue with a manual review. No action has been taken." | Allow the reviewer to inspect the ticket and continue manually. Prevent duplicate requests and require fresh confirmation before any delayed result can trigger an action. | Response time, timeout rate, retry rate and manual fallback rate. |
| **Required data is missing** | Highlight the unavailable fields and distinguish missing information from a negative finding. | "We couldn't find the account's cancellation date. This doesn't confirm that no cancellation was made. Please check the account history or request the record." | Ask the reviewer to retrieve the missing record. Keep the decision pending instead of guessing or filling in missing information. | Missing-field frequency, source retrieval failures, resolution path and time to obtain the data. |

**Additional safety rules:**
- AI-generated assumptions must never be presented as verified facts.
- Customer-facing responses must not promise refunds, credits or other outcomes before approval.
- Confidence scores alone must never override policy rules or mandatory human approval.
- Every override and high-impact decision must remain traceable in the audit log.
- A timeout must not trigger an automatic retry of an irreversible action.
- Missing information must not be treated as proof that an event did not happen.

## 6. Four-Week Execution Plan

| Week | Work |
|---|---|
| Week 1 | Finalise ticket workflows, data structure and review rules. |
| Week 2 | Build AI recommendations and evidence display. |
| Week 3 | Develop the review queue, decision controls and audit log. |
| Week 4 | Test failure cases, collect feedback and fix issues. |

**Team responsibilities:**

- **AI Engineer:** Recommendation generation, evidence extraction and confidence handling.
- **Full-Stack Engineer:** Dashboard, ticket management, review queue and audit log.

Both will work together on testing.

## 7. Risks to Consider

| Risk | How we can handle it |
|---|---|
| AI gives an incorrect recommendation. | Show evidence and require review in uncertain cases. |
| Important records are missing. | Clearly identify missing information instead of guessing. |
| Users trust AI too much. | Keep confidence and evidence visible. |
| Too many tickets enter the review queue. | Prioritise tickets based on risk and impact. |
| AI promises an unapproved refund. | Prevent drafts from making unsupported commitments. |

## 8. What Success Looks Like

TrustFlow should help support teams spend less time checking routine recommendations and more time handling cases that genuinely need human attention.

The product should make three things easier:

1. Understanding why AI suggested something.
2. Knowing when AI should not be trusted.
3. Correcting AI decisions without losing track of what happened.

**Our focus is not to replace customer support teams. It is to help them use AI more confidently, while keeping important decisions in human hands.**
