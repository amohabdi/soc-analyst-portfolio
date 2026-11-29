# A1: Junior Security Analyst Intro

## Objective
Understand the roles and responsibilities of a defensive security team and what a day in the life of a SOC Level 1 analyst looks like.

## Key Concepts
- SOC stands for Security Operations Center.
- A SOC is made up of four main roles:
  - **Security Analyst:** monitors for suspicious activity and investigates it.
  - **SOC Engineer:** keeps security tools running and set up correctly.
  - **SOC Manager:** runs the team day to day and reports to senior management.
  - **Incident Responder:** handles major incidents.
- Daily duties include spotting and stopping malware, investigating phishing campaigns, building detection rules with colleagues, training staff on good security practices, and responding to incidents.
- Analysts need to keep up with security news, because attack techniques change often.

## A Day in the Life of a Level 1 Analyst
1. After shift handover, catch up on what's happening, starting with security news.
2. Sort the task queue so the most important items are reviewed first.
3. Check suspicious activity and its reputation.
4. If the activity is real, escalate it with enough information for the next analyst.
5. If the alert is a false positive, close it as a false alarm.
6. At the end of the shift, write a log of everything that happened and hand over to the next person.

## Handling a Suspicious IP
- Check the IP's reputation and estimated location with lookup services such as AbuseIPDB, VirusTotal, and Cisco Talos before acting on the alert.
- If the IP is malicious, escalate it to a senior analyst.
- Block the malicious IP on the firewall.

## Tools and Commands
None in this room. It's conceptual. The IP reputation lookups above are the only tools mentioned.

## Key Takeaway
Most of a Level 1 analyst's day is deciding quickly whether an alert is real, then recording that decision clearly enough for the next person to act on it.

## Questions
- How do analysts decide when an IP reputation result is strong enough to justify blocking?
