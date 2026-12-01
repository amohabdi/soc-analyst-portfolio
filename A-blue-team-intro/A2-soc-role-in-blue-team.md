# A2: SOC Role in Blue Team

**Status:** Completed

**Prerequisite:** [SOC Fundamentals](./SOC-Fundamentals.md) and [Incident Response Fundamentals](./Incident_Response_Fundamentals.md)

**Platform:** TryHackMe

## Objective
Understand what the Blue Team is, where the SOC sits within a company's security structure, and what a career path from SOC L1 analyst can look like.

## Key Concepts

### Security Hierarchy
- Each company sets its own security priorities, and its security team structure follows from them. A law firm protects legal documents, a factory protects production availability, and a hospital protects patient safety.
- Executives (CEO, CFO) set business objectives and don't manage technical work.
- Security leadership (CISO, CTO, CIO) leads the company-wide security program.
- Security managers (team lead, SOC manager) run a single team or department.
- Technical staff (analysts, engineers, red teamers, penetration testers, GRC specialists) carry out hands-on tasks such as log analysis.
- Small companies often have one general information security team. Larger companies split security into specialized teams:
  - **Red Team:** offensive experts who look for security issues.
  - **GRC Team:** manages policies and compliance with regulations such as PCI DSS.
  - **Blue Team:** defensive experts, including SOC analysts, engineers, and incident responders.

### Blue Team
- Blue Team focuses on defensive security. It monitors constantly for attacks and responds to them quickly.
- Teams usually range from 3 to 50 members, depending on company size and sector.

### Security Operations Center (SOC)
- The SOC is the central hub for an organization's cyber security and is usually the first line of defense.
- It handles most attacks and works with a constant flow of alerts.
- Typical SOC roles:
  - **L1 analysts:** junior members who triage alerts and escalate complex cases to L2.
  - **L2 analysts:** experienced members who investigate more advanced attacks.
  - **Engineers:** experts in configuring security tools such as EDR and SIEM.
  - **Manager:** runs the whole SOC team.

### Cyber Incident Response Team (CIRT)
- Also called CSIRT or CERT, and informally the "firefighters."
- Called in when SOC expertise isn't enough or an incident gets out of control.
- Members need broad knowledge of cyber threats and must handle breaches without relying on specific tools such as EDR or SIEM.

### Specialized Defensive Roles
- **Digital forensics analyst:** uncovers hidden threats in disk and memory.
- **Threat intelligence analyst:** gathers data on emerging threat groups.
- **AppSec engineer:** keeps the software development lifecycle secure.
- **AI researcher:** studies AI-related threats and how to defend against them.

### Internal SOC vs MSSP
- **Internal SOC:** works for one organization and protects its own systems. Shifts tend to be calmer, with a few tools used in depth and fewer major incidents.
- **MSSP (Managed Security Service Provider):** a company that delivers outsourced security services, most commonly a SOC, to many clients. The pace is faster, with a queue of urgent alerts, many tools, and frequent incidents. It's a common way to build experience quickly.

### Career Path
- Steps to start a SOC career:
  1. Build core SOC skills. Related skills such as red teaming or general IT help too.
  2. Stay active: practice in CTFs, follow cyber news, and consider certifications such as SAL1.
  3. Prepare for interviews, and understand the difference between an internal SOC and an MSSP.
  4. After some time in a junior role, prepare to move into senior positions.
- The most natural next step after L1 is L2. Other paths include engineering, CIRT, management, or the CISO route.

## Practical Exercise: CISO Final Challenge
- **Scenario:** Act as the CISO of a multinational company that faces up to seven incidents at the same time. Assign the right security role to each incident.
- **Approach:** I completed the challenge by matching each incident to the role that owned it. The main lesson was that the right role depends on the incident's severity and scope, not just its type.


## Practical Outcomes (Role Summary)
- **L1 analyst:** alert triage.
- **SOC engineer:** configure and deploy security solutions.
- **Threat analyst:** analyze threat groups.
- **Pentester:** look for vulnerabilities in systems.
- **CERT lead:** immediate incident response.
- **SOC L2 analyst:** deep investigation and analysis.
- **GRC auditor:** governance, risk, and compliance practices, and audit reports for management.

## Key Takeaways
- Blue Team is defensive, and the SOC is its first line of defense.
- Roles and responsibilities differ by seniority, from L1 triage through L2 investigation to CIRT's incident response.
- Internal SOCs and MSSPs offer different pace and exposure, and both are valid starting points.

## Lessons Learned
- For you to become a better analyst you need to:
  - 1. Learn from every alert.
  - 2. Think like an attacker.
  - 3. Verify everything and never assume.
  - 4. Get involved in more incidents to get more experience.

## Questions
- Are you able to maintain your composure when encountering several alerts and incidents at the same time?
