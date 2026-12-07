# B1: SOC L1 Alert Triage

**Status:** In progress

**Module:** B. SOC Team Internals

**Prerequisites:** Common attacks on networks, Windows, and Linux; SOC roles and duties

**Platform:** TryHackMe

## Objective
Understand what a SOC alert is, how it's formed, and how an L1 analyst triages alerts from start to finish.

## Key Concepts

### From Events to Alerts
- An event occurs (a login, a process launch, a file download), the system logs it, and the logs are sent to a SIEM or EDR.
- The security tool raises an alert when an event or sequence of events looks suspicious.
- Alerts reduce millions of logs to a manageable queue, so analysts review dozens of alerts a day instead of raw logs.

### Alert Management Platforms
- **SIEM:** strong alert management and the best fit for most teams.
- **EDR / NDR:** have their own dashboards, but a SIEM or SOAR is preferred for central handling.
- **SOAR:** centralizes alerts from several tools in larger teams.
- **ITSM:** ticketing systems for custom setups.

### Roles in Alert Triage
- **L1 analysts:** review alerts, separate real threats from noise, and escalate real threats to L2.
- **L2 analysts:** take escalated alerts for deeper analysis and remediation.
- **Engineers:** make sure alerts contain enough information to triage efficiently.
- **Manager:** tracks triage speed and quality so real attacks aren't missed.

### Alert Properties
- **Alert time:** when the alert was created, usually a few minutes after the event.
- **Alert name:** a summary based on the detection rule.
- **Severity:** urgency, set by detection engineers and adjustable by analysts.
- **Status:** New, In Progress, or Closed, plus custom statuses.
- **Verdict:** True Positive (real threat) or False Positive (no threat).
- **Assignee:** the analyst responsible for the alert.
- **Description:** the rule's logic, why the activity may indicate an attack, and optionally how to triage it.
- **Fields:** the values that triggered the alert, such as the host, user, or command line.

### Alert Prioritisation
- Filter first: only take new alerts that nobody else is working on.
- Then sort by severity, and within each severity, by time.
- Assign the selected alert to yourself and set it to In Progress before investigating.

### Alert Triage Flow
1. **Initial actions:** take ownership, set In Progress, and read the name, description, and key indicators.
2. **Investigation:** identify who or what is affected, note the action described, review surrounding events, and verify with threat intelligence. Use a workbook or playbook if the team has one.
3. **Final actions:** decide True Positive or False Positive, write a comment explaining the steps and reasoning, then set the alert to Closed.

## Practical Exercise: Alert Triage Lab
I triaged three alerts in the SOC dashboard, working through the same process for each one.

### Method
For each alert, I:
1. Chose the alert by filtering out alerts already assigned or in progress, then sorting by severity and time.
2. Assigned it to myself and set it to In Progress.
3. Read the rule description and wrote down the claim in my own words.
4. Checked who or what was involved: the device, user, network, and destination or source.
5. Checked the destination or source against threat intelligence, and noted what the results showed, including when they were clean.
6. Compared the activity with the context: related alerts and events shortly before and after.
7. Recorded a verdict and the main reason for it, then wrote a comment and closed the alert.

### Alert Summaries

| # | Alert type | Key evidence I checked | Verdict | Main reasoning |
|---|---|---|---|---|
| 1 | Large Data volume to a single external service | Destination reputation, source context, traffic in both directions | False Positive | The alert was triggered by the device 192.168.45.66 sending 5.8 GB of data to a Zoom destination. The source network is identified as UK04/MEETINGROOM, suggesting that the traffic may be associated with legitimate video conferencing activity. The device also received 5.2 GB of data, indicating substantial two-way communication. No confirmed evidence of malicious data exfiltration has been established. Further verification of authorised Zoom usage is required before closure. |
| 2 | Double-extension file creation | File name, process, download source, file hash, mixed vendor results | True Positive | Investigated the Double-Extension File Creation alert on host LPT-HR-009. The activity involved chrome.exe under the user account S.Conway, creating/downloading a file named cats2025.mp4.exe. The double extension disguises a Windows executable (.exe) as a video file (.mp4), which is a common technique used in phishing and malware distribution. The file originated from freecatvideoshd.monster, and VirusTotal reported a suspicious detection from alphaMountain.ai, although Abusix reported the file as clean. These indicators collectively suggest a potentially malicious download. No evidence has yet established whether the executable was launched. Verdict: True Positive. Recommend escalation for further investigation and containment according to SOC procedures. |
| 3 | Download from a code repository | Repository URL, source network, reputation check | False Positive | Investigated the Download from GitHub Repository alert involving user G.Chandler on host LPT-IT-063. The accessed URL was https://github.com/facebook/react, which points to the legitimate React open-source repository on GitHub. The source network is VPN/DEVELOPERS, indicating that the activity is consistent with normal software development operations. The URL was also checked using VirusTotal, with no suspicious detections reported. No indicators of malicious activity were identified during the investigation. Verdict: False Positive. The activity appears to be legitimate developer-related access to an authorised open-source repository. |

### What I Learned
- A rule match is a reason to investigate, not proof of an attack. Each alert needs evidence before a verdict.
- Context changes the answer. The same activity can be expected on one network and suspicious on another.
- Clean results and suspicious results are both evidence. Record both, and say what they can't prove.
- A file being created or downloaded is not the same as it running. Check what the evidence shows before deciding how far an activity went.
- Good documentation records the reasoning, not only the verdict.

## Key Takeaways
- Alerts are the starting point of triage, and each one needs ownership, investigation, and a documented verdict before closing.
- Prioritise by severity first, then by age, and only take alerts nobody else is working on.
- Investigate context and evidence before deciding, and be clear about what remains unverified.

## Lessons Learned
- A good SOC analyst is not someone who never makes mistakes. A good SOC analyst is someone who investigates carefully, acknowledges mistakes, escalates appropriately and learns from them.

## Questions
- What do you do if you incorrectly dismissed a genuine security alert as a False Positive?
