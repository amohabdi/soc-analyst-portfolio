# B3: SOC Workbooks and Lookups

**Status:** Completed

**Module:** B. SOC Team Internals

**Prerequisites:** SOC L1 Alert Reporting, Intro to Detection Engineering, Cyber Defence Frameworks, Intro to SOAR

**Platform:** TryHackMe

## Objective
Understand how SOC workbooks and playbooks structure an investigation, and how lookups such as asset and identity inventories speed up alert triage.

## Key Concepts

### Lookups: Asset and Identity Inventories
- A **lookup** is a quick way to retrieve context about a resource, so analysts don't have to search for it by hand during triage.
- **Asset inventory:** a list of all computing resources in an organization, including servers and workstations. It answers what a device is and who uses it.
- **Identity inventory:** a catalogue of corporate user accounts and their details, such as privileges and contacts. It answers who an account belongs to and what it's allowed to do.
- Common sources of assets:
  - **Solutions:** an asset inventory database, an SIEM or EDR, or a CMDB.
  - **Examples:** on-premises Active Directory, Elastic, CrowdStrike, MS Intune, and Jamf.
- Common sources of identities:
  - **Solutions:** Active Directory, Entra ID, Okta, HR systems, and MDM.
  - **Examples:** Google Workspace, Bamboo HR, SAP, and HiBob.
- Where no dedicated tool exists, CSV or Excel sheets are a common way to maintain asset and identity data, often managed by IT or security teams.

### Workbooks and Playbooks
- A **workbook** (also called a playbook or runbook) is a structured document that defines the steps required for an investigation.
- Workbooks make investigations consistent and faster, especially for L1 analysts.
- Workbooks follow stages: **enrichment**, **investigation**, and **escalation**.

### Unusual Login Location Workbook
- **Enrichment:**
  - Receive the alert.
  - Look up the login IP in threat intelligence.
  - Check whether the IP is anonymisation or detection service.
  - Use a lookup to find the user's expected location.
- **Investigation:**
  - Run a Splunk search on the login to build a timeline.
  - Check whether the login was from a typical location, or from a VPN.
  - If it's unusual, check whether the user has done any suspicious action.
- **Escalation:**
  - If the login looks like a false positive, close the alert as FP.
  - If the activity is suspicious, contact the user and act depending on their response, then escalate and report to L2.

### Using Threat Intelligence and Gathered Data
- The enrichment stage uses threat intelligence and the identity inventory to understand the login.
- The investigation stage uses the gathered data and SIEM logs to build a timeline.
- Escalate to L2 or communicate with others when needed. Make your verdict clear before doing either.

## Practical Exercise: Unusual Login Location
- **Scenario:** Work an unusual login location alert using a workbook, from enrichment through investigation to escalation or closure.
- **Approach:** I followed the workbook's three investigation stages; Enrichment, Investigation and finally Escalation.
- **Outcome:** I learned how to use a structured workbook to investigate unusual login alerts systematically. The exercise demonstrated how threat intelligence, identity lookups, and SIEM logs provide the context needed to distinguish legitimate login activity from potentially compromised accounts. I also learned the importance of documenting the investigation and making a clear verdict before closing or escalating an alert.

## Key Takeaways
- A workbook turns an investigation into a repeatable process, which makes L1 triage faster and more consistent.
- Lookups supply context about assets and identities, so the question "is this expected?" can be answered quickly.
- Enrich, then investigate, then escalate or close, and record the reasoning at each stage.

## Lessons Learned
- I learned that context is essential when investigating unusual login alerts. An IP address from an unfamiliar location does not necessarily mean an account has been compromised because the user could be travelling or using a VPN. Checking the identity inventory and comparing login activity with historical SIEM records helps establish whether the activity is expected. I also learned that following a workbook prevents important investigation steps from being overlooked.
## Questions
- How can an analyst distinguish between a legitimate VPN login and an attacker using a VPN?

- How frequently should asset and identity inventories be updated to ensure accurate investigations?

- What additional indicators should an L1 analyst investigate when an unusual login is followed by suspicious account activity?

- When should an unusual login alert be escalated to L2 instead of being closed as a False Positive?
