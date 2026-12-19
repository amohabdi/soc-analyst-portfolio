# B2: SOC L1 Alert Reporting

**Status:** Completed

**Module:** B. SOC Team Internals

**Prerequisite:** SOC L1 Alert Triage

**Platform:** TryHackMe

## Objective
Learn how an L1 analyst documents alert investigations, escalates them to L2 when needed, and communicates during serious incidents.

## Key Concepts

### Alert Reporting
- Before closing an alert or passing it to L2, the investigation is documented in detail, not just a short comment. This matters most for True Positives.
- A good report serves three purposes:
  - **Context for escalation:** it saves L2 time and shows them what happened.
  - **Records:** raw SIEM logs are kept for a few months, but alerts are kept indefinitely, so the context belongs inside the alert.
  - **Skill building:** if you can't explain an alert simply, you don't understand it well enough yet.
- Reports follow the **Five Ws**:
  - **Who:** the user who logged in, ran the command, or downloaded the file.
  - **What:** the exact action or sequence of events.
  - **When:** when the suspicious activity started and ended.
  - **Where:** the device, IP address, or website involved.
  - **Why:** the reasoning behind the verdict. This is the most important W.

### Alert Escalation
- Escalate a True Positive to L2 when it:
  1. Indicates a major attack that needs deeper investigation or DFIR.
  2. Requires remediation, such as malware removal, host isolation, or a password reset.
  3. Requires communication with customers, partners, management, or law enforcement.
  4. Is beyond your understanding and needs senior help.
- To escalate, reassign the alert to the L2 on shift and tell them through corporate chat or in person. Some teams require a formal written request.
- Asking for help is normal, especially in your first months. Discussing an unclear alert is better than closing one you don't understand.
- Dashboard steps:
  1. Move the alert to In Progress and complete the analysis.
  2. Write the alert report and set the verdict.
  3. If needed, assign the alert to the L2 on shift.
  4. L2 is notified and starts from your report.

### Communication
- Crisis communication procedures guide teams through critical situations.
- Common cases and how to handle them:
  - **Urgent alert with no L2 response for 30 minutes:** escalate up the chain, L2, then L3, then the manager. Know where emergency contacts are.
  - **Possible account compromise in a chat tool:** verify the login with the user through a separate channel, not the compromised account.
  - **Many alerts at once, some critical:** prioritise by workflow and tell the L2 on shift.
  - **A missed malicious action found later:** contact L2 immediately. Threat actors can stay silent for weeks.
  - **SIEM logs that can't be parsed or searched:** don't skip the alert. Investigate what you can and report the problem to L2 or the SOC engineer.
- In a serious case, L2 contacts legal, PR, and managers, and starts incident response with the DFIR team.

## Practical Exercise: Phishing Alert Report
- **Scenario:** Work a phishing alert in the SOC dashboard, as an L1 analyst who needs to write a report and close the alert.
- **Approach:** I began by assigning the alert to myself and moving it into the In Progress state. I reviewed the alert details, including the email subject, sender information, delivery status, and authentication results. The email was titled "Teams Pricing Increase". I checked the SPF and DKIM authentication results, which both failed. These failures raised suspicion about the legitimacy of the email. I documented the findings and assessed the alert as a potential true positive. Since the phishing email had already been delivered, further investigation and possible remediation were necessary, so escalation to L2 was appropriate.
- **Five Ws summary:** I structured the report using the Five Ws framework. I documented what happened, who was involved, when the suspicious activity occurred, where the activity was observed, and why the email was considered suspicious. This provided the next analyst with a clear understanding of the incident, supporting evidence, and recommended next steps.
- **Outcome:** The investigation identified suspicious email authentication results and characteristics consistent with a potential phishing attempt. The incident required further investigation and remediation by L2 because the email had already been delivered. I learned the importance of examining email authentication, documenting evidence, and escalating incidents that require actions beyond L1 responsibilities.
## Key Takeaways
- A report is for the next analyst: write it so L2 can start from your context, not from scratch.
- Escalate when an alert is major, needs remediation, involves outside communication, or is beyond your understanding.
- In a crisis, reach L2 first, verify through a safe channel, and never skip an alert you can't finish.

## Lessons Learned
- I learned that failed SPF and DKIM checks are important indicators when investigating phishing emails, but they should not independently determine the final verdict. Writing the Why section helped me connect the technical evidence to the potential threat and justify my assessment. I also learned that an email being delivered makes remediation an important consideration, rather than simply marking the alert as investigated and closing it.
## Questions
- How can I distinguish between a genuine phishing email and a legitimate email that fails SPF or DKIM authentication?

- What evidence should an L1 analyst collect before escalating a phishing incident to L2?

- When is it appropriate to close a phishing alert, and when should it remain open for further investigation or remediation?
