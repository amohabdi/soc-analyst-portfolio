# Prerequisite: SOC Fundamentals

## Status
Complete

## Objective
Understand what a Security Operations Centre does and how people, process, and technology work together to detect and respond to threats.

## Key Concepts

### Purpose of the SOC
- The SOC keeps detection and response working by monitoring the whole company's network and systems from one central place.
- **Detection** covers vulnerabilities, unauthorized activity, policy violations, and intrusions.
- **Response** includes supporting incident response by limiting damage and finding the root cause.
- A mature SOC rests on three pillars: **People, Process, and Technology.**

### People (SOC Team)
- Security tools generate many alerts, so people are needed to separate real threats from noise.
- **Tier 1** analysts do first-level alert triage and report what they find.
- **Tier 2** analysts investigate deeper and connect data from multiple sources.
- **Tier 3** analysts are experienced. They hunt for threats proactively and lead serious incident response.
- **Security Engineers** deploy and configure tools. **Detection Engineers** write the detection rules.
- The **SOC Manager** runs the team's processes and reports to the CISO.

### Process
- **Alert triage** is the first response to any alert. It answers the 5 Ws (What, When, Where, Who, Why) to judge severity and priority.
- **Reporting** escalates confirmed threats as tickets, with the 5 Ws, a full analysis, and screenshots as evidence.
- **Incident response and forensics** take over for critical cases. Forensics finds the root cause from system or network artifacts.

### Technology (Security Solutions)
- Security tools centralize data from devices and applications and automate detection and response, which reduces manual effort.
- **SIEM** collects logs from log sources and uses correlation rules to raise alerts. It mainly handles detection.
- **EDR** gives real-time and historical visibility into endpoints and can automate responses on them.
- **Firewall** sits between internal and external networks, monitors traffic, and blocks unauthorized connections.
- Other tools, such as antivirus, IDS/IPS, XDR, and SOAR, also play roles. The right mix depends on the organization's threats and resources.

## Key Takeaway
A SOC works because people, process, and technology support each other. Security tools generate far more alerts than a team can handle manually, so Tier 1 analysts triage alerts quickly, decide what's real, and escalate what needs deeper investigation.

## Practical Exercise: Level 1 Port Scan Triage

### Scenario and Goal
As a Level 1 analyst, I received a port scanning alert and needed to answer the 5 Ws and close it. The vulnerability assessment team had told the SOC in advance that they would run a port scan from a specific internal host, so I checked the alert against that notice.

### Alert Details
- **Alert type:** Port scan
- **Source of alert:** SIEM
- **Time window:** The period when the suspicious activity started and ended

### Methodology
1. Reviewed the alert details in the SIEM.
2. Opened the associated logs and read the fields.
3. Filtered the logs by source and destination.
4. Compared the findings with the prior notice from the vulnerability team.
5. Checked for response traffic in the reverse direction.

### 5 Ws Analysis

| Question | How I checked it |
|---|---|
| **What:** Activity that triggered the alert | I reviewed the alert type and the pattern of events, and checked whether the activity matched a scan rather than a single connection attempt. |
| **When:** Time of the activity | I used the timestamps on the first and last events to define the window of the activity. |
| **Where:** Destination host | I followed the destination field across the events to see whether the activity targeted one host or several. |
| **Who:** Source host | I matched the source address to its host name in the logs, then compared it with the host the vulnerability team had named. |
| **Why:** Intended or malicious | I compared the source and timing with the prior notice, and checked whether anything in the logs contradicted it. |

### Additional Investigation
- **Response sent back to the scanner:** I checked the reverse direction for replies from the target to the source.
- **Reasoning:** Replies on the ports the scan reached would show the scanner received answers. I checked for those before deciding how far the activity went.

### Lessons Learned
- An approved activity can look like an attack, so I checked it against the prior notice and the logs before deciding.
- Working through the 5 Ws in order kept the triage organized.
- Writing down how I reached a conclusion matters as much as the conclusion itself, because it lets someone else review the decision.

## Used In
- [A2: SOC Role in Blue Team](./A2-soc-role-in-blue-team.md) (not started)
