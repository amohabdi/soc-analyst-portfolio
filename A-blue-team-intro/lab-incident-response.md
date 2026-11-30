# Lab: Incident Response Investigation

## Overview
A phishing email delivered a malicious attachment to users in the network. I started the incident by downloading the attachment, then investigated how far the file had spread and carried out the response steps on each affected host.

## Objectives
- Start the incident by downloading the attachment from the phishing email
- Identify how many hosts received the same file
- Separate hosts where the file was only downloaded from hosts where it was also executed
- Perform the response actions on every affected host
- Review the detailed timeline on an infected host
- Answer the investigation questions and complete the lab

## Environment and Tools
- **Platform:** TryHackMe lab (Incident Response Fundamentals, Task 6)
- **Tools:** The lab's incident response interface, including its email view, host list, and host timeline

## Investigation Steps

### 1. Starting the incident
I downloaded the attachment from the phishing email to begin the incident, as the scenario required. Once the file was downloaded, I treated the event as an active incident.

### 2. Identifying the scope
I checked how many hosts had the same file, because a phishing campaign often targets several employees at once.

### 3. Separating downloads from executions
I divided the affected hosts into two groups: those where the file was only downloaded, and those where it was also executed. Keeping these separate meant each group got the right response.
- I quarantined those who only downloaded the file while isolating the victim's account from the network and system so as to contain the impact of the malicious file.

### 4. Responding on each affected host
I performed the response actions the site listed, on every affected host, not only the most obvious ones.
- I quarantined those who only downloaded the file while isolating the victim's account from the network and system so as to contain the impact of the malicious file analyzed the timeline.


### 5. Reviewing the infected host timeline
I opened the timeline for an infected host and read the events in order, to understand how the file was used after it was executed.
- The timeline illustrates the sequence of events on user Smith's infected host. It begins with normal user activity, where explorer.exe launches chrome.exe. This leads to a File Downloaded, specifically identified as Payslip.pdf. After the PDF is downloaded, it is Executed. This execution acts as the initial compromise and branches into two malicious activities: it spawns a Powershell.exe process and triggers a Malicious DNS Query. This indicates that the seemingly benign "Payslip.pdf" was likely a weaponized document used to execute malicious code and establish communication with a command-and-control server.

### 6. Answering the investigation questions
I used the evidence from the earlier steps to answer the questions on the sender, the threat vector, and the device counts.
- **Sender:** I matched the sender details in the email view against what I had seen when I downloaded the attachment, and checked whether the sender matched the identity the message claimed.
- **Threat vector:** I traced how the file reached the users, starting with the email and the attachment, and confirmed the delivery method from the event sequence.
- **Device counts:** I counted the hosts in each group from the host list, keeping the downloaded-only hosts separate from the executed hosts, so each number matched its group.

## Lessons Learned
- A phishing email can reach several users at once, so the scope of an incident should be checked before responding to one host.
- Separating hosts that only downloaded a file from hosts that executed it changes how urgent each response is.
- Reading the timeline in order shows what happened and when, which supports a clear report.
- Critical severity incidents always need to be given higher priority.

## Next Steps
- _[A topic you want to explore further, such as analyzing email headers or building a phishing playbook]_
