# User Research — TrustFlow

## 1. Research Objective

The objective of this research was to understand how people working in operational, business-facing and people-management roles handle repetitive tasks, verify information, manage mistakes and decide when human intervention is necessary.

The research explores the Week-3 AI Trust Cliff: why people may initially adopt AI tools but become reluctant to rely on them when outputs are incorrect, incomplete, misleading or difficult to verify.

**Primary product persona:** Customer Support Team Leads handling refund and escalation tickets.

**Research approach:** Semi-structured interviews and written interview responses from people involved in business operations, post-sales assistance, team coordination and human resource management.

**Research status:** Three interview responses collected. Findings are preliminary and directional, not representative of all customer support or operations teams.

---

## 2. Participant Overview

| ID  | Participant          | Role             | Organisation    | Research relevance                                                                      |
| --- | -------------------- | ---------------- | --------------- | --------------------------------------------------------------------------------------- |
| P01 | Zuber                | Founder’s Office | WarpBay         | Operations, post-sales assistance, lead generation and AI-assisted development          |
| P02 | Apeksha Kumari Patel | Co-founder       | OPM Corporation | Business operations, team coordination, approvals and AI-assisted workflows             |
| P03 | Jyothiranjan Barik    | HR Manager       | Startek         | Recruitment operations, internal coordination, reporting and trust in automated systems |

**Important:** None of the three participants was confirmed to be a Customer Support Team Lead. P01 discussed post-sales customer assistance, P02 discussed business operations, and P03 discussed internal HR operations. Their experiences provide adjacent evidence relevant to the product problem, rather than direct validation from the primary persona.

---

# 3. Interview Findings

## P01 — Founder’s Office, WarpBay

### Participant background

The participant described a broad role involving after-sales operations, customer training and assistance, revenue-related research, lead generation, marketing, deployment and some product development.

The participant also described interacting frequently with the development, marketing and sales teams and the founder.

### A. Role and responsibilities

**Question asked:**

Could you give me a brief description of your role?

**What was shared:**

The participant described the role as a broad operational position supporting the founder. Responsibilities included helping customers after sales, training event organisers to use the software, identifying potential markets, researching leads, planning outreach and contributing to product development.

**Relevant evidence:**

> "Once you've done the sales, then you have to give them the proper training, then you have to give them proper helping hand and assistance how you can run your event using the software."

### B. Repetitive tasks

**Question asked:**

What are the most repetitive tasks you handle regularly?

**What was shared:**

Lead generation and research were identified as repetitive activities. The process involved visiting event-service websites, reviewing available information, identifying suitable companies, developing an Ideal Customer Profile (ICP) and preparing outreach emails.

**Relevant evidence:**

> "We have to generate so many leads."

The participant further explained that information had to be reviewed across individual event-service websites before suitable leads could be identified.

### C. Use of AI tools

**Question asked:**

Do you use Codex?

**What was shared:**

The participant said Codex was used daily by developers. It was also used in product-related work, including user interface and user experience tasks.

A human design review was still performed before development began. The participant specifically mentioned checking design decisions against human interaction, including visual attention and colour choices.

**Relevant evidence:**

> "Every day. We use every day."

### D. Incorrect AI-generated output

**Question asked:**

Have you experienced a situation where Codex confidently completed a task but later you discovered that the output was incorrect? What exactly happened?

**What was shared:**

The participant described a development workflow involving two developers.

A complex backend feature had been developed manually, while another developer used Codex for frontend work. The resulting frontend and backend implementations did not align. Some frontend features had no corresponding backend functionality.

As a result, previously developed features stopped working as expected, and re-engineering was required.

**Relevant evidence:**

> "So many features that we had built started not working."

> "So then we have to re-engineer everything."

The participant also emphasised the need to review the generated code:

> "So you always need to review your entire code again."

**Research observation:**

AI-generated output can introduce integration problems when it is not aligned with existing system functionality. Reviewing the output itself may not be sufficient; compatibility with the surrounding system also needs to be checked.

### E. When human approval is necessary

**Question asked:**

When should an AI coding assistant stop and ask for human approval rather than continuing independently?

**What was shared:**

The participant identified deployment and making an application live as situations where the AI should seek human confirmation.

The participant also discussed how AI may rely on existing context or previously established patterns instead of producing fresh ideas. A clarification about whether an established pattern or a new approach was preferred was suggested.

**Relevant evidence:**

> "Does I make it live? Does I deploy it?"

The participant also said:

> "he was not giving me any fresh thing."

**Research observation:**

Deployment was identified as a decision point requiring human involvement. The discussion also highlighted the importance of clarifying whether an AI tool should follow existing preferences or explore alternatives.

### F. Verification before deployment

**Question asked:**

After getting a mistake, do you review everything it generates? What happens before deployment?

**What was shared:**

The participant described reviewing the application after it reaches staging. Frontend functionality and potential bugs are checked. If issues are identified, further corrections and testing are performed.

The application is made live only after the participant's testing is completed.

**Relevant evidence:**

> "So it's always a three-step process before we put anything live"

The participant explained that testing was important because software failures could affect business operations and reputation.

**Research observation:**

Human verification was described as a multi-stage process rather than a single approval at the end.

### G. Automation opportunities

**Question asked:**

What is one piece you would like to automate if AI could help in your daily workflow?

**What was shared:**

The participant described work on a separate internal marketing tool intended to reduce manual activities across lead generation and outreach.

The proposed workflow included:

- Maintaining a central database of potential leads.
- Preparing and sending outreach emails.
- Handling replies.
- Updating CRM records automatically.
- Maintaining outreach reports.
- Supporting content research and blog creation.

The participant explained that people should mainly review the results and make the required decisions rather than manually update every activity.

**Relevant evidence:**

> "So all we just have to check it and take the right decision that we need to require."

**Research observation:**

The desired automation was focused on repetitive execution and record-keeping, while human decision-making was retained.

**Evidence boundary:** This was described as a tool being developed, not as a fully deployed workflow.

### H. Impact if AI becomes unavailable

**Question asked:**

If the AI tool became unavailable for a day, which part of your work would be most affected?

**What was shared:**

The participant explained that work could still be completed without AI, but productivity would be affected.

A video-production example was given: a motion graphic or tutorial video that could take three days without the AI-assisted workflow could be produced more quickly using AI tools.

**Relevant evidence:**

> "So basically it doesn't change anything, but it will change the deadline for you."

**Research observation:**

The participant viewed AI primarily as a productivity and turnaround-time improvement rather than something that completely replaces the underlying work.

### I. Tasks not suitable for complete automation

**Question asked:**

What is one type of task you would never delegate entirely to AI, even if the tool became highly accurate?

**What was shared:**

The participant identified client service and after-sales support as areas where human involvement remained important.

The participant explained that customer queries can be highly specific and may involve technical issues or emotional frustration. Generic chatbot templates may not adequately address such situations.

**Relevant evidence:**

> "Template can't answer those queries. That's why human intervention needed."

**Research observation:**

The need for human intervention was connected not only to accuracy but also to the contextual and interpersonal nature of customer support.

### J. Additional observations about AI tools

**Question asked:**

Is there anything about working with AI tools like Codex that people generally overlook?

**What was shared:**

The participant discussed using dedicated projects for more context-specific outputs and suggested exploring APIs and lower-cost alternatives before committing to paid plans.

The participant also emphasised understanding the available tools and choosing an approach based on actual usage.

**Research observation:**

The participant's comments highlighted the importance of cost awareness, tool configuration and understanding the available capabilities.

---

## P02 — Co-founder, OPM Corporation

### Participant background

The participant is a co-founder involved in business operations across multiple areas, including technology and marketing.

The discussion covered team coordination, creative approvals, onboarding, client outreach tracking, AI-assisted workflows and the handling of business information.

### A. Repetitive operational tasks

**Question asked:**

As a co-founder, what are the most repetitive operational tasks that you or your team handle regularly?

**What was shared:**

The participant identified coordination and approvals as recurring activities.

These included reviewing creative work, providing feedback, approving deliverables and requesting further revisions. Team onboarding was also identified as an ongoing activity.

**Relevant evidence:**

> "So repetitive task I would be like coordinating and approvals."

**Research observation:**

Repeated review and approval activities form part of the participant's regular operational responsibilities.

### B. Communication gaps across teams

**Question asked:**

When a task involves multiple people or departments, where do you usually see delays or communication gaps?

**What was shared:**

Communication gaps were described as more common when team members were new to their responsibilities.

Even when documentation and initial instructions were provided, some confusion remained until the assigned work was actually executed.

The participant also mentioned that fewer project stand-up meetings could result in less shared understanding of ongoing work.

Another concern was that research tasks were sometimes approached only according to the instructions provided, rather than through independent exploration and additional ideas.

**Relevant evidence:**

> "Even if I brief them, even if I give them a documentation, it is still, you know, kind of like a level of confusion that they have until they personally execute that particular thing that I'm assigning them."

**Research observation:**

Written instructions alone may not be sufficient for effective onboarding. Practical execution, feedback and regular communication were also considered important.

### C. Incomplete information and operational confusion

**Question asked:**

Can you describe a recent situation where incomplete or incorrect information caused a delay or confusion?

**What was shared:**

The participant described situations in which assigned work was misunderstood even after a briefing or documentation had been provided.

The confusion was particularly noticeable during the initial exploration of a task. Better understanding was developed after the work had been independently attempted and feedback had been given.

A lack of regular stand-up meetings was also identified as a possible source of reduced team-wide awareness.

**Research observation:**

The difficulty described was primarily related to interpreting instructions and developing an independent understanding of the assigned task. It was not described as a specific incident involving incorrect customer or financial records.

### D. Existing automation opportunities

**Question asked:**

Does your team currently use AI tools or automation for operational tasks? What has your experience been?

**What was shared:**

The participant described several areas where automation could reduce manual tracking.

One example involved client outreach. Team members may contact multiple clients but fail to update the CRM consistently.

The participant suggested connecting communication activities with the relevant platform so that outreach and follow-ups could be tracked automatically.

Another example involved creative approvals. Once a creative was completed, its link could automatically be sent to a shared sheet or platform, with a notification informing the reviewer that it was ready for approval.

The participant also described the possibility of automatically checking creative work against predefined requirements before it reached the reviewer.

**Research observation:**

The opportunities identified involved reducing manual record-keeping, improving workflow visibility and performing preliminary checks before human review.

### E. Trust in AI-generated information

**Question asked:**

If an AI tool gives a confident answer but does not show where the information came from, would you trust it? What would you need to see before relying on it?

**What was shared:**

The participant said that AI-generated information would be independently researched before being trusted.

The possibility of hallucinations and misinformation was specifically mentioned.

**Relevant evidence:**

> "I wouldn't trust it entirely because it does hallucinate, it does give misinformation."

**Research observation:**

A confident answer alone was not considered sufficient. Independent verification was performed before relying on AI-generated information.

### F. Decisions requiring human approval

**Question asked:**

Which business decisions would you never allow an AI system to make independently without human approval?

**What was shared:**

The participant identified public-facing creative work and website or UI/UX changes as areas where a human approval barrier should remain.

The participant also raised concerns about sharing complete client datasets with AI tools.

The concern was related to the handling and potential exposure of confidential client information.

**Relevant evidence:**

> "I would have a barrier before it is there."

**Research observation:**

Human approval was considered necessary before public-facing work was released. Restrictions on sensitive client information were also identified as important.

### G. Opportunities to improve operational workflows

**Question asked:**

If you could automate or improve one operational process at OPM without compromising accuracy or control, which process would you choose?

**What was shared:**

The participant identified primary research as one area where AI could help reduce manual effort.

However, human involvement was preferred for secondary research, including reviewing business articles and interpreting information.

Another opportunity involved using AI to assess creative content from a potential customer's perspective and provide preliminary feedback or ratings.

**Research observation:**

The participant was open to using AI for preliminary research and evaluation, while retaining human involvement in interpreting information and reviewing important outputs.

---

## P03 — HR Manager, Startek

### Participant background

The participant works as an HR Manager at Startek. The written responses focused on recruitment operations, internal coordination, reporting, employee-related processes and the use of HR and recruitment management systems.

### A. Repetitive and time-consuming tasks

**Question asked:**

What are the most repetitive or time-consuming tasks you handle in your HR role?

**Participant response:**

> As an HR Manager, some of the most time-consuming activities include monitoring recruitment performance, reviewing daily hiring reports, managing team productivity, coordinating with business stakeholders, resolving escalations and ensuring hiring targets are achieved. A significant amount of time also goes into reviewing data and preparing management updates.

**Research observation:**

The participant identified reporting, recruitment performance monitoring, stakeholder coordination and management updates as recurring responsibilities.

### B. Manual coordination

**Question asked:**

Which internal processes require the most manual coordination?

**Participant response:**

> Recruitment operations require considerable coordination, especially candidate pipeline management, interview scheduling, feedback collection, offer approvals, joining follow-ups and coordination between recruitment teams and business stakeholders. Managing team performance and ensuring data accuracy across recruitment trackers also involve manual effort.

**Research observation:**

Recruitment involves multiple hand-offs and follow-ups across teams. Candidate tracking, interview scheduling, approvals and data accuracy were identified as areas requiring considerable coordination.

### C. Existing software and automation

**Question asked:**

Does your organisation use any software, automation or AI tools to support these processes? If yes, what has your experience been like?

**Participant response:**

> Yes, we use different HR and recruitment management systems, reporting tools and platforms such as Oracle to manage employee and recruitment-related activities. These tools help us track performance, maintain records and generate reports. However, there is still scope for more automation, particularly in reporting, candidate screening, follow-ups and operational monitoring.

**Research observation:**

Existing systems support record management and reporting, but the participant identified further opportunities for automation in repetitive operational activities.

**Evidence boundary:** The participant mentioned HR and recruitment management systems and Oracle. The response does not establish that the organisation currently uses AI for these processes.

### D. Errors and unreliable system information

**Question asked:**

Have you ever encountered errors, incomplete information or unreliable recommendations from automated systems? How were they handled?

**Participant response:**

> Yes, there have been instances where reports contained incorrect or incomplete information, or system updates were delayed. We generally validate the data with the respective teams, cross-check it against actual records and take corrective action. For critical decisions, we never rely entirely on system-generated information without proper verification.

**Research observation:**

The participant described data validation and cross-checking as necessary steps when system-generated reports contain errors or delayed updates.

This suggests that trust depends not only on the availability of automated information but also on the ability to verify it against reliable records.

### E. Concerns about trusting AI

**Question asked:**

What would make you hesitant to trust an AI tool with an internal HR task or decision?

**Participant response:**

> My primary concerns would be data confidentiality, accuracy, transparency and the possibility of biased recommendations. HR decisions directly impact employees and business operations, so I would not want AI to make decisions without understanding the business context. Accountability and human involvement are extremely important.

**Research observation:**

The participant identified confidentiality, accuracy, transparency and bias as important barriers to AI adoption in HR.

The potential impact of HR decisions makes context and accountability particularly important.

### F. Required checks and human approval

**Question asked:**

If an AI tool could assist with repetitive HR work, what information, checks or human approval would you need before relying on its output?

**Participant response:**

> I would expect the tool to provide accurate, updated and measurable information, along with clear insights and recommendations. It should have proper data validation, access controls and audit trails. I would also want the flexibility to review and challenge its recommendations. AI can support operational activities and improve efficiency, but final decisions related to hiring, employee performance and people management should remain with the responsible manager.

**Research observation:**

The participant identified data validation, access controls, audit trails and the ability to challenge recommendations as requirements for trusting AI-assisted workflows.

The participant explicitly preferred human ownership of consequential hiring and employee-management decisions.

---

# 4. Cross-Interview Findings

The interviews revealed recurring themes across different operational environments.

| Theme                  | P01 — WarpBay                                    | P02 — OPM Corporation                                  | P03 — Startek                                             |
| ---------------------- | ------------------------------------------------ | ------------------------------------------------------ | --------------------------------------------------------- |
| Repetitive work        | Lead generation and outreach                     | Coordination, approvals and revisions                  | Recruitment reports, scheduling and follow-ups            |
| Information gaps       | Frontend and backend misalignment                | Initial task misunderstanding and incomplete tracking  | Incorrect reports and delayed system updates              |
| Verification           | Code review, staging and testing                 | Independent research and preliminary checks            | Cross-checking system data against actual records         |
| AI limitations         | Integration issues and generic support responses | Hallucinations and lack of source visibility           | Concerns about accuracy, transparency and bias            |
| Human intervention     | Deployment and complex after-sales support       | Public-facing approvals and sensitive client data      | Hiring and employee-related decisions                     |
| Automation opportunity | Outreach, CRM updates and content workflows      | CRM tracking, creative checks and preliminary research | Reporting, candidate screening and operational monitoring |

## Key insights

### 1. Confidence does not guarantee correctness

The interviews highlighted the importance of checking information before acting on it.

- P01 described integration problems in AI-assisted development.
- P02 explicitly described independently researching AI-generated information because of hallucinations and misinformation.
- P03 described incorrect reports and delayed system updates that required validation against actual records.

**Product implication:** TrustFlow should make supporting evidence and verification requirements visible rather than relying on confidence scores alone.

### 2. Human review needs to happen at meaningful decision points

- P01 described testing and reviewing before deployment.
- P02 preferred a human approval barrier before public-facing work was released.
- P03 wanted hiring and employee-management decisions to remain with responsible managers.

**Product implication:** Important or consequential actions should require explicit human review before execution.

### 3. Automation should reduce repetitive work without removing accountability

- P01 described automating outreach and CRM updates.
- P02 described automating client activity tracking and creative submission notifications.
- P03 identified opportunities in recruitment reporting, candidate screening, follow-ups and operational monitoring.

**Product implication:** Automate routine assistance and administrative work while preserving human control over consequential decisions.

### 4. Context matters when handling customer interactions

P01 specifically discussed the limitations of template-based customer support for technical, specific or emotionally sensitive queries.

This is relevant to the customer-support persona because a generic answer may not resolve every customer situation.

**Product implication:** Unclear or context-dependent customer cases should be routed for human review.

### 5. Auditability and transparency support trust

P02 raised concerns about source visibility and misinformation. P03 specifically identified audit trails, data validation and the ability to challenge AI recommendations as important.

**Product implication:** TrustFlow should record human decisions and make the reasoning and evidence behind recommendations accessible.

### 6. Data quality is as important as the recommendation

P03 described incorrect or incomplete reports and delayed system updates. P01 described mismatches between frontend and backend functionality.

**Product implication:** TrustFlow should identify missing, inconsistent or outdated information before presenting a recommendation as ready for action.

---

# 5. Assumptions Invalidated

The following were working assumptions explored during the research. They are product-level interpretations of the conversations, not direct participant statements.

| Initial working assumption                                                                                       | What the interviews revealed                                                                                                                                                                           | How the product direction changed                                                                                                     |
| ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| A final human review is sufficient to establish trust in AI-generated output.                                    | P01 described the need to review code and test functionality before deployment. P02 independently verifies AI-generated information. P03 cross-checks system-generated reports against actual records. | TrustFlow should make evidence and verification visible throughout the workflow, rather than relying only on a final approval button. |
| Repetitive workflows should be automated as completely as possible to maximise efficiency.                       | P01 emphasised human involvement in complex after-sales support and deployment. P02 preferred approval barriers for public-facing work. P03 wanted human ownership of consequential HR decisions.      | TrustFlow should automate routine assistance while preserving human control over uncertain, sensitive or consequential decisions.     |
| A system-generated report or recommendation can be treated as reliable if it comes from an established platform. | P03 described incorrect reports and delayed system updates that required manual validation.                                                                                                            | TrustFlow should distinguish between available information and information that has actually been verified.                           |

---

# 6. Implications for TrustFlow

The interviews informed the following product considerations:

1. **Evidence visibility:** Recommendations should show the information and sources supporting them so that users can verify the basis of an AI response.

2. **Explicit uncertainty:** Missing information and conflicting evidence should be clearly identified rather than hidden behind a confident recommendation.

3. **Human approval boundaries:** Important actions should require explicit human review before execution.

4. **Auditability:** Human corrections, approvals and overrides should be recorded so that decisions can be traced.

5. **Reduced manual checking:** Routine preliminary checks should be automated where appropriate, without removing human accountability.

6. **Context-sensitive escalation:** Cases involving unclear information or complex customer circumstances should be routed for human review.

7. **Data validation:** Outdated, incomplete or inconsistent records should be identified before they are used to support an AI recommendation.

These are product implications derived from the research, not claims that all participants explicitly requested TrustFlow.

---

# 7. Research Limitations

- Three interview responses have been collected and documented.
- None of the three participants was confirmed to be a Customer Support Team Lead.
- P01 provided adjacent evidence from post-sales operations and AI-assisted development.
- P02 provided adjacent evidence from business operations and team coordination.
- P03 provided adjacent evidence from internal HR and recruitment operations.
- P03's responses were collected in writing; the interview duration was not recorded.
- The findings are based on individual experiences and cannot be generalised to all B2B operations or customer support teams.
- No quantitative estimates of time saved, error frequency or operational costs were established.
- No production-level AI failure rates were measured.
- Direct validation with customer support professionals remains necessary.

**Participant identification note:** The original P01 transcript contains an interviewer question mentioning OPM, while the participant was identified by the interviewer as being from WarpBay. WarpBay is used as the participant's organisation in this document based on that identification. The original wording of the question has not been silently changed.

---

# 8. Conclusion

The three interviews indicate that trust in AI-assisted workflows depends on more than the apparent quality or confidence of an output.

Participants described the importance of verification, reliable information, contextual understanding, transparency and human accountability. They also identified repetitive operational activities where automation could reduce manual effort.

These findings support TrustFlow's direction: make AI recommendations easier to inspect, identify uncertainty and missing evidence, and preserve human control over important decisions.
