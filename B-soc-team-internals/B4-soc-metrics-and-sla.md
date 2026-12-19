# B4: SOC Metrics and SLA

**Status:** Completed

**Module:** B. SOC Team Internals

**Platform:** TryHackMe

## Objective
Understand how a SOC measures its performance, what a Service Level Agreement (SLA) requires, and how metrics can be used to improve triage speed and quality.

## Key Concepts

### SOC Goal
- The main goal of a SOC is to protect the confidentiality, integrity, and availability of the organization's digital assets.

### Service Level Agreement (SLA)
- An SLA is a document signed between the internal SOC team or its management, or between a managed security service provider (MSSP) and its customers.
- It sets the level of service the SOC must deliver, including how quickly threats are detected, acknowledged, and responded to.
- SLAs usually require quick threat detection, timely alert acknowledgement, and prompt response to a threat, such as isolating the affected device.

### Core Metrics
| Metric | Formula | Meaning |
|---|---|---|
| Alert Count (AC) | Total count of alerts received | Overall workload for the SOC |
| False Positive Rate (FPR) | False positives ÷ total alerts | Level of noise in the alert queue |
| Alert Escalation Rate (AER) | Escalated alerts ÷ total alerts | Share of alerts that need L2 |
| Threat Detection Rate (TDR) | Detected threats ÷ total threats | How many real threats the SOC catches |

- **Alert Count** shows how heavy the workload is for L1 analysts.
- **False Positive Rate** shows how much noise analysts have to sift through.
- **Alert Escalation Rate** shows how much work moves up to L2, and how well L1 triage is working.
- **Threat Detection Rate** shows how many real threats the SOC catches, which is the most important measure of protection.

### Time-Based Metrics
| Metric | Full name | Meaning |
|---|---|---|
| MTTD | Mean Time to Detect | Average time between an attack starting and the SOC detecting it |
| MTTA | Mean Time to Acknowledge | Average time between an alert being raised and an analyst acknowledging it |
| MTTR | Mean Time to Respond | Average time between an alert and the response to it |

- Time-based metrics show whether the SOC is fast enough to limit damage.
- The three work together: detection plus acknowledgement plus response gives the total time an attack can run.

### Reference Table
| Metric | Common SLA | Description |
|---|---|---|
| SOC team availability | 24/7 | The SOC is staffed around the clock |
| MTTD | 5 minutes | Average time to detect an attack |
| MTTA | 10 minutes | Average time for L1 analysts to begin triage of a new alert |
| MTTR | 60 minutes | Average time from the alert to responding to it |

- These are common reference values. The actual targets depend on the organization's SLA.

### Triage Metrics
- Timely alert triage matters, because it determines how quickly the SOC can respond and contain an attack.
- Metrics are used to make the SOC more efficient and to show whether its processes are working.
- Metrics also help evaluate analyst performance, which supports good performance and career growth.

### Improving Metrics: Example Scenario
- **Scenario:** a Redline Stealer C2 alert is raised on an employee's workstation after the connection to the command-and-control server.
- **Recommendations for a high false positive rate:**
  - Exclude trusted activity such as system updates from the alerts.
  - Consider automating alert triage with SOAR or custom scripts for common alerts.
  - Make the detection rules more accurate.
- **Recommendations for high MTTD, MTTA, and MTTR:**
  - Contact SOC engineers to make the detection rules better and more sensitive.
  - Ensure L1 analysts start alert triage quickly, and that analysts are notified in real time when new alerts appear.
  - Try to evenly distribute alerts across the analysts on shift.
  - Check whether SIEM logs are collected in real time, and reduce any delay in ingestion.
  - Try to escalate quickly, and make sure the team has documented what to do in different attack scenarios.
- **Key lesson:** the SOC can't stop a breach in time if its detection and response times are too slow, so each metric should be checked against the SLA.

## Practical Exercise: SOC Metrics Scenario
- **Scenario:** Calculate the time metrics for an alert timeline, and recommend improvements where the SLA isn't met.
- **Approach:**  I examined the alert timeline and identified the incident detection time, alert acknowledgement time, escalation time, and response completion time. I calculated Mean Time to Detect (MTTD) as the time between the attack starting and the SOC detecting it. I calculated Mean Time to Acknowledge (MTTA) as the time between the alert being raised and an analyst starting the investigation. I calculated Mean Time to Respond (MTTR) as the time between the alert being raised and the response being carried out. I then compared the results against the reference SLA targets of 5 minutes for MTTD, 10 minutes for MTTA, and 60 minutes for MTTR to identify any delays.
- **Outcome:** I learned how SOC metrics help measure the effectiveness and efficiency of security operations. Comparing actual performance against SLA targets helps identify weaknesses in detection, acknowledgement, and response processes. I also learned that improvements may involve refining detection rules, reducing SIEM log ingestion delays, introducing real-time notifications, distributing alerts evenly among analysts, and automating repetitive triage tasks.

## Key Takeaways
- Metrics show whether the SOC is doing its job, and SLAs set the standard it has to meet.
- Detection, acknowledgement, and response times together determine how long an attack can run.
- A high false positive rate and slow triage are both fixable, and the metrics show where to start.

## Lessons Learned
- I learned that a SOC can receive and investigate many alerts without necessarily providing effective security if its detection and response processes are too slow. MTTD, MTTA, and MTTR help identify where delays occur and which processes need improvement. I also learned that reducing false positives is important because excessive alert noise can distract analysts from genuine security threats. Meeting an SLA requires cooperation between L1 analysts, L2 analysts, and SOC engineers.

## Questions
- How should an organization establish realistic SLA targets for a small SOC team?

- Can a SOC have a low MTTD but a high MTTR, and what would this indicate about its response process?

- How can SOAR automation reduce MTTA and MTTR without compromising investigation quality?

- How should SOC managers balance analyst performance metrics with investigation accuracy?

- Can a very high alert escalation rate indicate weaknesses in L1 training or detection rules?
