# C1: Introduction to EDR

**Status:** Completed

**Module:** C. Core SOC Solutions

**Platform:** TryHackMe

## Objective
Understand what Endpoint Detection and Response (EDR) does, how it detects and responds to threats on endpoints, and how an analyst investigates an EDR detection.

## Key Concepts

### What EDR Is
- **EDR (Endpoint Detection and Response)** is a security solution that monitors endpoints such as laptops, desktops, and servers, and detects and responds to advanced threats at the endpoint level.
- It combines signature-based detection with behavioural and machine learning analysis, which helps it identify unexpected activity and deviations from a baseline.
- Common examples include CrowdStrike Falcon, Symantec EDR, SentinelOne EDR, and Microsoft Defender for Endpoint.

### EDR Detection
- EDR collects detailed data from endpoints, including process modifications, registry and folder changes, file modifications, and user actions.
- Detection techniques:
  - **Behavioural detection:** matches activity against known threat behaviour and flags suspicious patterns.
  - **Network connections:** monitors connections to C2 servers, data exfiltration, and lateral movement.
  - **Command-line activity:** captures command execution in CMD and PowerShell, which helps identify malicious commands.
  - **Files and folders:** detects data staging, ransomware file drops, and malicious file modifications.
  - **Registry modifications:** tracks changes to configurations that malware often uses for persistence.
  - **Anomaly detection:** finds unusual parent-child process relationships, such as Windows Word spawning PowerShell.
  - **IOC matching:** compares activity against known indicators of compromise.
- EDR can detect zero-day attacks that signature-based tools miss, because it looks at behaviour rather than only known signatures.

### EDR Response
- EDR lets analysts take action on detected threats, such as isolating a host, terminating a process, quarantining a malicious file, or blocking remote access.
- Response options also include collecting artefacts such as event logs, memory dumps, specific folder contents, and registry hives for later investigation.
- Some modern EDR solutions can take automated action within an endpoint.

### Investigating an EDR Alert
- Start from the detection and read its severity, time, host, and status.
- Review the process chain: which process started which, and what each process did.
- For each process, check its path, command line, parent process, digital signature, hash, user, start and end time, and any threat intelligence results.
- Check the behaviour described by the detection, such as a process spawned after opening a macro-enabled document.
- Use the MITRE ATT&CK mapping to see which tactics and techniques the activity matches.

### EDR vs Antivirus
- Antivirus detects known malicious programs, mainly by signature.
- EDR goes further, catching threats that evade normal detection by monitoring behaviour, and giving analysts detailed visibility for investigation.

### EDR Telemetry
- Telemetry is the endpoint data EDR collects, which works like a black box of endpoint activity.
- It records process executions and terminations, idle processes, suspicious parent-child relationships, and malware payloads.
- Telemetry lets analysts reconstruct what happened during an attack after the fact.

## Practical Exercise: EDR Dashboard Lab
- **Scenario:** Work through the EDR dashboard, review the detections, and answer the questions about what each detection shows.
- **Approach:** I opened the EDR dashboard and selected a detection from the recent detections list to open its details. From there I used the Process Info tab to view the process chain, clicked each process to read its details, and noted the path, command line, parent process, and user. I used the links and the process details to answer the questions about what each process led to and where the activity connected.
- **Outcome:** The process chain showed how one detection unfolded, with each process starting the next. Reading the parent process and command line for each step made it clear which process started the activity and what it did next. The lab's values aren't recorded here.

## Key Takeaways
- EDR watches the endpoint, detects threats through behaviour as well as signatures, and gives analysts the tools to respond.
- A process chain shows how an attack unfolded, from the initial document or script to the commands it ran.
- Antivirus catches known threats, while EDR adds the visibility needed to investigate the ones that get past it.

## Lessons Learned
- Reading the process chain step by step was more useful than looking at the alert alone, because each process showed where the activity came from and what it started.
- The parent process and command line were the fastest way to tell whether a step was expected or suspicious.
- Following a process from one detail to the next, rather than guessing, made the answers easier to justify.

## Questions
- How do EDR tools tune their behavioural rules to reduce false positives without missing real attacks?
- When a process chain is long, which fields should an analyst check first to decide whether to escalate?
