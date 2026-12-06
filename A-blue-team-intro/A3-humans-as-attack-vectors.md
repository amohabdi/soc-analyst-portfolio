# A3: Humans as Attack Vectors

**Status:** Completed

**Prerequisite:** Junior Security Analyst Intro

**Platform:** TryHackMe

## Objective
Understand why and how people are targeted in cyber attacks, and how the SOC helps detect and mitigate those attacks.

## Key Concepts

### The Human Element
- Humans are often the weakest link in cyber security. Attackers may skip technical defenses by tricking a person into giving them access.
- People are targeted for the access they provide: websites, mailboxes, and databases.
- Some attackers hunt for a specific access, while others breach as many accounts as they can and decide how to use them later.
- Example chains of attack:
  - Breaching an HR manager's email account, then stealing the employee database.
  - Tricking a wealthy person into running malware, then hijacking their banking session.
  - Breaching an IT administrator's VPN account, then reaching the core of a corporate network.

### Social Engineering
- Social engineering manipulates a victim into helping the attacker, knowingly or not.
- It exploits human psychology rather than technical flaws.
- To succeed, an attack must appear **trustworthy** and trigger an **emotional** response such as urgency, fear, or curiosity.

### Common Attacks on Humans
- **Phishing:** the most common form of social engineering. Victims are sent to a fake login page or given a malicious attachment.
- **Malware downloads:** fake CAPTCHAs, malicious QR codes, and SEO poisoning lead people to install malware.
- **Deepfakes:** AI-generated video or audio used to impersonate colleagues, family members, or executives.
- **Impersonation:** attackers pose as someone else, such as a corporate IT department, often by phone. Many ransomware attacks start this way.
- **Other attacks:** USB drop campaigns, physical attacks, insider threats, and fake job offers.

### Defending Humans
- Defence has two parts:
  - **Mitigation:** preventing attacks or reducing their chance and impact.
  - **Detection:** finding and investigating attacks that get past mitigation.
- Mitigation reduces the SOC's workload, so proposals should be approved by IT and management.
- Example mitigations:
  - **Anti-phishing solution:** blocks phishing emails before users see them.
  - **Antivirus / EDR:** stops users from running malware on corporate hosts.
  - **"Trust but verify" principle:** staff check suspicious requests from executives or IT, and learn to spot deepfakes.
  - **Security awareness training:** teaches staff to recognize phishing, reinforced by phishing simulations.

### The Analyst's Role
- SOC involvement varies by team. Some analysts only monitor alerts, while others work with IT and HR, propose security improvements, run company-wide training, or answer hotline calls from employees who suspect an attack.

## Practical Exercise: Security Dashboard Lab
- **Scenario:** Act as a SOC analyst at TryHackMe. Review employees at risk and update the security policy in the lab dashboard.
- **Approach:**  I navigated through the TryHackMe Security Dashboard, addressing the pending tasks one by one. First, I investigated a quarantined Setup.exe file downloaded by an employee from a suspicious freeware site, identifying it as a data stealer. Next, I analyzed a SIEM alert regarding a suspicious email claiming to be a Stripe invoice with a password-protected .rar attachment, correctly identifying and blocking it as a phishing attempt. I then handled an IT support chat where the CEO requested a late-night password reset from a hidden number; I chose to temporarily disable his account to verify his identity, which turned out to be a deepfake attack. Finally, I reviewed a SIEM alert for an anomalous login, analyzed the user's recently visited URLs, recognized a fake Microsoft 365 login page, and disabled the affected account. To conclude the lab, I reviewed the available security policies and selected the most effective combination to defend the organization.
- **Outcome:** I successfully mitigated four separate security incidents involving various social engineering tactics, including malicious downloads, phishing emails, deepfakes, and credential harvesting. By applying the correct verdicts, I protected the employees and prevented potential data breaches. For the final task, I updated the corporate security policy by implementing an Antivirus Solution, Anti-Phishing Solution, Access Management Policy, and a Security Awareness Program to proactively defend against future attacks.
## Key Takeaways
- Humans are targeted for access, so attacks rely on trust and emotion.
- Phishing, malware downloads, deepfakes, and impersonation are the main social engineering methods.
- Mitigation reduces the number of attacks, and SOC detection catches the ones that get through.

## Lessons Learned
- Attackers frequently exploit authority and urgency (such as the fake CEO deepfake call and the urgent request for 7-Zip) to bypass a victim's critical thinking. Always verify unusual requests through a separate, trusted communication channel before taking action.

## Questions
- How do organizations effectively measure the long-term success and ROI of their Security Awareness Programs beyond just tracking the initial click-rate of phishing simulations?
