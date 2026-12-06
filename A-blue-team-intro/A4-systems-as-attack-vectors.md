# A4: Systems as Attack Vectors

**Status:** Completed

**Prerequisites:** Junior Security Analyst Intro, Humans as Attack Vectors

**Platform:** TryHackMe

## Objective
Understand what systems are, how threat groups attack them, and what a SOC analyst can do to reduce that risk.

## Key Concepts

### Definition of a System
- A system is any physical or cloud platform that stores data or runs services, such as a server, a lab machine, a laptop, or a cloud service like Microsoft 365.
- Compromising a system can be far more damaging than compromising one user. A breached mailbox exposes one account, but a breached mail server controls every mailbox.
- Systems differ in value to attackers. A personal laptop can be recruited into a botnet, while an IT administrator's laptop can open the way into internal banking systems.

### Attacks on Systems
- Most serious attacks begin by gaining **access** to the target. What comes next depends on the attacker's goal: stealing data, deploying ransomware, or destroying information.
- Three common routes into systems:
  - **Human-led attacks:** users insert unknown USB drives, download malware from pirated sources, or reuse weak passwords. Stolen or breached passwords are involved in a large share of breaches.
  - **Vulnerabilities:** software flaws that attackers can exploit. Thousands are published every year, and hundreds are actively exploited.
  - **Supply chain attacks:** attackers compromise an app or library that many others depend on, then push the compromised update to all its users. SolarWinds and 3CX are well-known examples.
- Supply chain attacks are hard to prevent, because you can't always control every piece of software on your devices.

### Vulnerabilities
- A **zero-day** is a vulnerability that attackers discover before the vendor or the public does. Detecting zero-day activity depends on SOC skills.
- Once a vulnerability is published, it's assigned a **CVE** number. From then on, attackers develop exploits while defenders race to update.
- Responding to vulnerabilities:
  - The main fix is a **patch**, an update from the software vendor.
  - For zero-days, while waiting for a patch, restrict access to trusted IP addresses, apply temporary measures from the vendor, and block known attack patterns on an IPS or WAF.

### Misconfigurations
- A misconfiguration isn't a bug in the software. It's a mistake in how a system was set up, often by the IT team.
- Patching doesn't fix misconfigurations. They need a better setup.
- Ways to find them proactively:
  - **Penetration testing:** authorized ethical hackers simulate an attack and report the flaws they find.
  - **Vulnerability scans:** tools that detect default passwords or outdated software.
  - **Configuration audits:** manual reviews against best practices such as CIS benchmarks.

### Defending Systems
- Defence combines **mitigation** (reducing the chance and impact of attacks) with **detection** (finding attacks that get through).
- Systems can't be trained the way people can, but IT staff can be trained to configure systems correctly.
- Common mitigations:
  - **Patch management:** a process for tracking and patching vulnerable systems.
  - **Training for IT:** staff who understand misconfiguration risks are less likely to leave systems exposed.
  - **Network protection:** restrict access to systems to trusted people or IP addresses.
  - **Antivirus protection:** detects or stops many different attacks.

## Practical Exercise: Systems at Risk Lab
- **Scenario:** Continue as a SOC analyst. Review the systems at risk and choose the best remediation measures in the security dashboard.
- **Approach:** I navigated to the "Systems at Risk" section of the dashboard and addressed each alert by focusing on root-cause remediation. First, I handled an alert for an internet-exposed Exchange mail server (HQ-MAIL-02) affected by a known CVE; I chose to apply the necessary patch to fix the vulnerability rather than just changing passwords. Next, for a corporate WordPress website that had been brute-forced and defaced, I prioritized changing the breached admin credentials to a stronger password. I then reviewed a threat intelligence alert regarding a neighbor's ransomware attack originating from an old Cisco firewall; I ensured our own corporate firewalls were patched and audited for CVEs. Finally, I investigated an endpoint alert (LPT-01518) where a trusted 3D design application began executing malicious CMD commands after a recent update, correctly identifying this as a supply chain attack.
- **Outcome:** I successfully resolved four critical system-level alerts. By prioritizing patching, updating credentials, and auditing firewall configurations, I mitigated the immediate risks and addressed the root causes of the vulnerabilities. I also successfully detected a sophisticated supply chain attack on an employee's laptop, demonstrating the importance of monitoring trusted applications for anomalous behavior.
## Key Takeaways
- Attackers target systems for their value, and a single breach can be disastrous.
- Vulnerabilities are fixed by patching, while misconfigurations are fixed by better setup.
- Mitigation reduces the number of successful attacks, and detection catches the ones that get through, for both systems and people.

## Lessons Learned
- Not all incidents are caused by user error; system vulnerabilities and supply chain compromises (like the 3D design app update) can introduce severe risks. Always investigate the root cause of an alert (e.g., patching a CVE instead of just resetting a password) to prevent the attacker from re-entering the network.

## Questions
- How do organizations effectively balance the need for frequent software updates and third-party integrations with the growing risk of supply chain attacks, where a trusted vendor's update becomes the attack vector?
