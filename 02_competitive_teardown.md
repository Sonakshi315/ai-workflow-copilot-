# Competitive Teardown — Intercom Fin vs Zendesk AI

## 1. Objective

Evaluate how existing customer-support AI tools handle missing information, policy-based decisions, conflicting information and human review.

## 2. Tools Tested

- **Intercom Fin:** Tested using its Advanced trial workspace and AI Agent Preview.
- **Zendesk AI Agent:** Tested using a Suite Professional trial workspace branded for KIIT Deemed to be University.

## 3. Research Method

Both tools were explored through their trial environments. We used test scenarios and did not connect real customer-support channels.

Intercom was tested with a fictional AcmeCloud refund policy uploaded as a knowledge source.

Zendesk was tested using its existing KIIT knowledge articles. We did not upload the same fictional refund policy to Zendesk. Therefore, the refund tests are not a direct policy-to-policy comparison.

## 4. Intercom Fin — Findings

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

## 5. Zendesk AI Agent — Findings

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

### Zendesk observations

- Acknowledged when relevant knowledge was missing.
- Provided useful answers when matching knowledge was available.
- Repeated general instructions instead of investigating conflicting information.
- This was an AI Agent Preview test, not a full live-agent Copilot evaluation.

## 6. Comparative Analysis

| Evaluation area | Intercom Fin | Zendesk AI Agent |
|---|---|---|
| Missing information | Asked for missing policy context | Acknowledged insufficient information |
| Knowledge-based answers | Followed uploaded refund policy | Used available KIIT knowledge |
| Conflicting information | Not tested in the same way | Repeated standard guidance |
| Human approval | Recognised billing approval requirement | Not tested in a configured refund workflow |
| Evidence visibility | No clear citation visible in Preview | Claim-level evidence trail not established |

## 7. Product Opportunities for TrustFlow

Based on these exploratory tests, TrustFlow should focus on:

1. **Evidence visibility:** Show the exact records and policies supporting every recommendation.
2. **Missing information detection:** Clearly identify what information is unavailable.
3. **Conflict detection:** Flag contradictory records and ask targeted follow-up questions.
4. **Human approval:** Prevent high-impact actions from being completed without authorised approval.
5. **Safe next steps:** Provide neutral customer responses and a defined human-review path when AI cannot decide.

## 8. Screenshots

### Intercom Fin

- [Refund scenario response](assets/Refund%20scenario%20response.png)
- [Service-credit scenario response](assets/Service-credit%20scenario%20response.png)

### Zendesk AI Agent

- [Missing refund policy test](assets/zendesk_missing_policy.png.png)
- [OTP knowledge test](assets/zendesk_otp_test.png.png)
- [Conflicting information test](assets/zendesk_conflicting_information.png.png)

## 9. Conclusion

Both tools demonstrated useful caution when information was missing. Zendesk also provided relevant answers using its existing knowledge articles, while Intercom correctly applied the fictional refund policy supplied during testing.

However, our tests revealed opportunities around evidence visibility, targeted clarification and handling contradictory information.

TrustFlow will focus on making evidence, uncertainty, approval requirements and the next human action visible within one review workflow.
