# C2: Introduction to SIEM

**Status:** Completed

**Platform:** TryHackMe

## Objective
Understand what a SIEM does, how logs reach it, how detection rules create alerts, and how an analyst investigates and classifies those alerts.

## Key Concepts

### What is a SIEM?
- **SIEM (Security Information and Event Management)** collects, centralises, analyses, and correlates logs from many sources to detect suspicious activity and generate alerts.
- It is one of the main tools SOC analysts use to monitor and investigate security events.

### Logs and Log Sources
- A **log** is a record of an activity on a device or system. Logs support investigation, detection, and troubleshooting.
- A device that generates logs is a **log source**.
- **Host-centric logs** record what happens inside a device or server: logins, file access, process execution, registry changes, and PowerShell execution.
- **Network-centric logs** record communication between devices or with external networks: SSH, FTP, web traffic, VPN connections, and file sharing.
- Shortcut: host is what happens inside a device; network is what happens between devices.

### Problems With Isolated Logs
- Too many log sources, with logs scattered across devices.
- Individual logs often lack context and rarely tell the full story.
- Manual analysis doesn't scale, and different devices produce different formats.
- A single event can look harmless. Correlating several events can reveal an attack, such as an unusual login followed by access to sensitive files and data leaving the network.

### Core SIEM Features
- **Centralised log collection:** gathers logs in one place.
- **Parsing:** breaks a raw log into individual fields.
- **Normalisation:** converts different log formats into a consistent structure.
- **Correlation:** connects related events from different sources to reveal patterns.
- **Real-time alerting:** raises alerts when detection rules match.
- **Dashboards and reporting:** shows security information visually and summarises findings.

### Detection Rules and Alerts
- A **detection rule** is a condition, or set of conditions, that identifies suspicious activity.
- An **alert** is the notification generated when a rule's conditions are met.
- Example rule types: repeated failed logins in a short window, a successful login after repeated failures, a cleared event log, or a large outbound data transfer.

### Log Ingestion Methods
- **Agent or forwarder:** lightweight software on endpoints that sends logs to the SIEM.
- **Syslog:** a protocol for sending logs from network devices and servers to a central point.
- **Manual upload:** an analyst loads log files into the SIEM.
- **Port forwarding:** devices send logs to a port the SIEM listens on.

### Windows and Linux Log References
- **Windows** logs are viewed in Event Viewer, and each event has an Event ID. Audit policies decide which events are recorded.
  - **Event ID 104:** the event log was cleared.
  - **Event ID 4688:** a new process was created.
- **Linux** logs include authentication logs (such as `/var/log/auth.log` on Debian and Ubuntu, and `/var/log/secure` on RHEL), cron activity (`/var/log/cron`), kernel events (`/var/log/kern`), and Apache logs (`/var/log/apache2/` or `/var/log/httpd/`).

### Investigating an Alert
1. Open the alert and identify the events linked to it.
2. Review the detection rule and the condition that matched.
3. Check the user, host, process, and timestamps.
4. Classify the alert as a True Positive or False Positive.
5. Take action, or escalate, and record your reasoning.

### Verdicts and Rule Tuning
- **True Positive (TP):** genuine suspicious or malicious activity. Investigate, contain, and escalate as needed.
- **False Positive (FP):** the alert fired, but the activity is harmless. Consider tuning the rule.
- **Rule tuning:** adjusting detection rules to reduce false positives without missing real threats.
- An indicator that matches a rule is not proof on its own. Check the origin, parent process, user context, and network connections before deciding.

## Practical Exercise: SIEM Alert Investigation
 **Scenario:** Investigate a SIEM alert triggered by a process-based detection rule, identify the event responsible, examine the rule, and classify the alert.

 **Approach:** I started by opening the SIEM dashboard and examining the generated alert. I then opened the associated event to identify what activity triggered it.
  I checked the following fields:
- Event ID: Identified the type of Windows event recorded.
- ProcessName: Identified the executable responsible for triggering the alert.
- UserName: Identified the account associated with the activity.
- HostName: Identified the affected computer.
- Log Source: Confirmed where the event originated.
- Next, I examined the detection rule and its conditions. I discovered that the rule monitored Windows process creation events (Event ID 4688) and searched for suspicious keywords in process names.
- The process matched one of the keywords specified in the rule. Based on the event details and the detection logic, I assessed the activity and determined the appropriate alert classification.

  **Outcome:** The investigation demonstrated how a SIEM detects suspicious process execution using Windows event logs and keyword-based detection rules. I learned how to trace an alert back to its originating event, identify the fields responsible for the detection and understand how detection rules generate alerts.

## Key Takeaways
- A SIEM turns scattered logs into correlated, actionable alerts.
- Parsing, normalisation, and correlation are what make logs usable at scale.
- Every alert needs investigation before a verdict, and the reasoning should be recorded.

## Lessons Learned
- The ProcessName field was particularly useful because it helped me identify the executable that triggered the detection rule. Comparing the process name against the rule's conditions helped me understand exactly why the SIEM generated the alert.

- I also learned that an alert should not automatically be considered malicious just because a process matches a suspicious keyword. Additional investigation is necessary to establish whether the activity is genuinely malicious or legitimate.
## Questions
- How can keyword-based detection rules be improved to reduce false positives?
- How can analysts verify whether a suspicious executable is actually malicious using its file hash, parent process and network connections?
- How do SOC analysts create and test their own SIEM detection rules?
