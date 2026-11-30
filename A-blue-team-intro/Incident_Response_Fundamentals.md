# Prerequisite: Incident Response Fundamentals

**Platform:** TryHackMe
**Status:** Complete

## Objective
Learn the core concepts of incident response, from identifying incidents to the frameworks and documents that guide the response.

## Key Concepts

### Task 1: Introduction
- Incident response covers an incident from start to finish.
- Planning before an attack matters as much as responding to it.

### Task 2: What Are Incidents?
- Systems generate events, which are ingested as logs.
- A security solution raises an **alert** when events point to possible harmful activity.
- **False positive:** the alert is raised, but the activity is harmless.
- **True positive:** the alert correctly identifies harmful activity. Confirmed true positives become **incidents**.
- Incidents are given a **severity** (low, medium, high, critical) based on impact, so the most serious ones are handled first.

### Task 3: Types of Incidents
- **Malware infection:** a malicious program damages or compromises a system, often through a file.
- **Security breach:** unauthorized access to confidential data.
- **Data leak:** confidential data is exposed, sometimes through human error or misconfiguration.
- **Insider attack:** someone inside the organization causes harm intentionally.
- **Denial of Service (DoS):** a system is flooded until legitimate users can't use it. It targets availability.

### Task 4: Incident Response Process
Two frameworks give incident response a structure: **SANS** and **NIST**.

**SANS (six phases, remembered as PICERL):**
1. **Preparation:** build the team, plan, and tools before incidents happen.
2. **Identification:** spot abnormal behavior that may be an incident.
3. **Containment:** limit the damage and stop the attack from spreading.
4. **Eradication:** remove the threat from the environment.
5. **Recovery:** restore systems and return them to normal use.
6. **Lessons Learned:** review what happened and improve future response.

**NIST (four phases):** similar to SANS, with fewer phases. Comparing the two phase by phase shows how they map to each other.

**Incident Response Plan:** a formal, senior-approved document covering procedures before, during, and after an incident. Key parts:
- Roles and responsibilities
- Incident response methodology
- Communication plan, including law enforcement
- Escalation path

### Task 5: Incident Response Techniques
- **Detection and analysis** is where incidents are identified. It's hard to do manually at scale.
- **SIEM:** collects logs in one place and correlates them to find incidents.
- **Antivirus (AV):** detects known malicious programs and scans systems regularly.
- **EDR:** runs on each system, detects advanced threats, and can contain and eradicate them.
- **Playbook:** step-by-step guidelines for a type of incident, such as a phishing email.
- **Runbook:** detailed, step-by-step execution of specific actions, which can vary with the resources available.

## Key Takeaways
- Incident response is a planned process, and frameworks like PICERL and NIST give it structure.
- A playbook says what to do. A runbook says how to do it.
- Detection tools like SIEM, AV, and EDR find incidents, and EDR can also help with containment.

## Practical
See [Lab: Incident Response Investigation](./lab-incident-response.md).
