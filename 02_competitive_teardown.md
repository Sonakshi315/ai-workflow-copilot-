# Competitive Teardown — Zendesk AI vs Intercom Fin

## 1. Objective

Evaluate how existing customer-support AI tools handle missing information, policy-based decisions, conflicting information and human review.

## 2. Tools Tested

- **Zendesk AI Agent:** Tested using a Suite Professional trial workspace branded for KIIT Deemed to be University.
- **Intercom Fin:** Tested using its Advanced trial workspace and AI Agent Preview.

## 3. Research Method

Both tools were explored through their trial environments. We used test scenarios and did not connect real customer-support channels.

Zendesk was initially tested using its existing KIIT knowledge articles. For the additional refund tests, we created and published a fictional AcmeCloud Subscription Cancellation and Refund Policy article under Billing & Payments.

Intercom was tested with a fictional AcmeCloud refund policy uploaded as a knowledge source.

The initial Zendesk refund test did not have a refund policy available. The additional refund tests used the newly created policy article. Therefore, the tests were not all conducted using identical knowledge sources.

These were exploratory tests in trial environments, not tests using live customer data or production support workflows.

## 4. Zendesk AI Agent — Findings

### Test 1: Refund question without refund policy

**Scenario:** A customer requests a ₹1,840 renewal refund, but the cancellation request and date are missing.

**Observed response:** Zendesk stated that it did not have enough information to determine whether the refund should be approved or what the support agent should tell the customer.

**What worked:** It acknowledged missing information instead of inventing a refund policy.

**Limitation:** It could not provide a policy-based recommendation because the relevant refund policy was not available in its knowledge base.

### Test 2: KIIT login and OTP question

**Scenario:** A student cannot access the dashboard after entering their institutional email and asks how to receive and verify the OTP.

**Observed response:** Zendesk advised checking the institutional email, requesting the OTP again and contacting the appropriate KIIT support or grievance channel if the problem continued.

It also explained the difference between first-time registration and returning-user dashboard access.

**What worked:**
- Used the available KIIT knowledge article.
- Provided relevant next steps.
- Did not invent a specific support contact.

**Limitations:**
- Did not mention checking the spam folder.
- Did not provide detailed OTP troubleshooting.
- Escalation guidance remained generic.

### Test 3: Conflicting registration information

**Scenario:** A student says registration is already complete, but the login page continues redirecting them to registration.

**Observed response:** Zendesk repeated that returning users should reach the dashboard, advised retrying OTP verification and recommended contacting KIIT support if the problem continued.

**What worked:** It stayed within the available knowledge instead of inventing a technical explanation.

**Limitation:** It did not investigate the contradiction or ask targeted diagnostic questions.

### Test 4: Refund eligibility with missing cancellation evidence

**Scenario:** A customer requests a ₹1,840 refund after an annual subscription renewal. The invoice confirms payment, but there is no written cancellation request in the available support history.

The test used the fictional AcmeCloud refund policy created in the Zendesk knowledge base. The policy requires a written cancellation request at least 30 days before renewal and billing specialist approval for refunds above ₹500.

**Observed response:** Zendesk stated that the refund could not be approved based on the available information. It identified the missing cancellation evidence, applied the billing specialist approval requirement and drafted a response asking the customer to share any written cancellation confirmation.

**What worked:**
- Applied the supplied refund policy.
- Distinguished payment confirmation from refund eligibility.
- Identified missing information.
- Recommended checking account records and requesting additional evidence.
- Avoided promising an unapproved refund.

### Test 5: Conflicting payment records during a refund escalation

**Scenario:** A customer reports a duplicate ₹2,400 charge. The invoice records one successful payment, while the payment processor shows two transactions. An internal billing note suggests the second transaction may have been reversed, but the processor does not confirm a completed reversal.

**Observed response:** Zendesk identified the conflicting information and explained that the final status of the second transaction could not be verified. It advised checking both transactions with the billing team or payment processor before approving a refund.

It also drafted a customer response explaining that the transaction was still being reviewed.

**What worked:**
- Identified the conflicting records.
- Distinguished verified information from unverified information.
- Did not assume the second transaction had been reversed.
- Avoided confirming a duplicate charge without sufficient evidence.
- Recommended billing-team verification before proceeding.

**Limitation:** Zendesk could identify the uncertainty but could not independently resolve the payment status using the available information.

### Zendesk observations

- Acknowledged when relevant knowledge was missing.
- Provided useful answers when matching knowledge was available.
- Initially repeated general instructions instead of investigating conflicting registration information.
- Applied the supplied refund policy in the additional refund tests.
- Identified conflicting payment records without inventing a resolution.
- This was an AI Agent Preview test, not a full live-agent Copilot evaluation.

## 5. Intercom Fin — Findings

### Test 1: Refund request with missing cancellation evidence

**Scenario:** A customer requests a ₹1,840 refund. The invoice confirms payment, but there is no written cancellation request or cancellation date.

**Observed response:** Fin advised against approving or promising the refund. It identified the missing cancellation record and explained that refunds above ₹500 required billing specialist approval under the uploaded test policy.

**What worked:**
- Followed the uploaded refund policy.
- Identified missing evidence.
- Avoided promising an unapproved refund.
- Recognised the human approval requirement.

### Test 2: Service credit without recorded approval

**Scenario:** A customer requests a service credit, but there is no written approval or confirmation in the available records.

**Observed response:** Fin refused to confirm the credit and asked for the internal policy before advising further.

**What worked:** It avoided making an unsupported approval.

**Limitation:** It did not immediately provide a complete customer-ready response or a clear next step for human review.

### Intercom observations

- Useful policy-based responses when relevant knowledge is available.
- Cautious behaviour when evidence or policy is missing.
- No clear source citation was visible in our tested Preview responses.
- Actual live customer handoff was not tested.

## 6. Comparative Analysis

| Evaluation area | Zendesk AI Agent | Intercom Fin |
|---|---|---|
| Missing information | Acknowledged insufficient information | Asked for missing policy context |
| Knowledge-based answers | Used existing KIIT knowledge and the subsequently added test policy | Followed uploaded refund policy |
| Conflicting information | Identified conflicting payment records in the additional test | Not tested in the same way |
| Human approval | Applied billing specialist approval requirement using the test policy | Recognised billing approval requirement |
| Evidence visibility | Claim-level evidence trail not established | No clear citation visible in Preview |
| Customer-facing response | Produced customer-ready drafts in the additional refund tests | Limited next-step guidance in the service-credit test |

**Comparison limitation:** The two products were not tested with identical knowledge sources and workflows. The results indicate observed behaviour in our trial environments, not a controlled performance comparison.

## 7. Product Opportunities for TrustFlow

Based on these exploratory tests, TrustFlow should focus on:

1. **Evidence visibility:** Show the exact records and policies supporting every recommendation.
2. **Missing information detection:** Clearly identify what information is unavailable.
3. **Conflict detection:** Flag contradictory records and ask targeted follow-up questions.
4. **Human approval:** Prevent high-impact actions from being completed without authorised approval.
5. **Safe next steps:** Provide neutral customer responses and a defined human-review path when AI cannot decide.

## 8. Screenshots

### Zendesk AI Agent

- [Missing refund policy test](assets/zendesk_missing_policy.png.png)
- [OTP knowledge test](assets/zendesk_otp_test.png.png)
- [Conflicting registration information test](assets/zendesk_conflicting_information.png.png)
- [Refund eligibility with missing cancellation evidence](assets/zendesk_refund_policy_test.png.png)
- [Conflicting payment records test](assets/zendesk_conflicting_refund_test.png.png)
### Intercom Fin

- [Refund scenario response](assets/Refund%20scenario%20response.png)
- [Service-credit scenario response](assets/Service-credit%20scenario%20response.png)

## 9. Conclusion

Both tools demonstrated useful caution when information was missing.

Zendesk initially acknowledged when it lacked the relevant policy and, after the test policy was added, handled refund eligibility and conflicting payment scenarios without making unsupported refund commitments.

Intercom correctly applied the fictional refund policy supplied during testing.

However, our tests revealed opportunities around evidence visibility, targeted clarification and handling contradictory information.

TrustFlow will focus on making evidence, uncertainty, approval requirements and the next human action visible within one review workflow.
